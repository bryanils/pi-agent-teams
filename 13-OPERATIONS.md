# 13 — Operations

Operational concerns that none of the earlier docs covered: how runs are garbage-collected, how the orchestrator scales past a few teams, telemetry, abort plumbing, token budgets, schema migrations, model selection rationale, and the cost honesty around the Verifier sibling pattern. These are the missing gaps that surfaced after the original critique was written.

## 1. Runs directory garbage collection

`runs/<runId>/` is disposable but unbounded by default. Disk fills.

### Retention policy

```yaml
# in _config.json
runs_retention:
  keep_latest: 30                # always keep N most recent regardless of age
  keep_for_days: 14              # also keep anything younger than N days
  archive_after_days: 60         # move to .runs-archive/ after N days
  delete_after_days: 365         # delete from archive after N days
```

Applied per-team. The Orchestrator runs a daily GC sweep at session start: walks every team's `runs/`, applies policy. Anything moved to `.runs-archive/` is gzipped tar of the run dir, named `<runId>.tar.gz`.

### Forensic preservation

Any run where the retro contains a SCOPE_VIOLATION, FAILED CONFIDENCE, or a damage-rules trigger is **never auto-deleted** — pinned via `keep: true` in `retro.md` frontmatter. The team Lead instructs its scribe to set the flag when writing the retro. Forensic runs survive GC indefinitely; users delete by hand when no longer needed.

### Knowledge files are never GC'd

Only `runs/` is subject to retention. `knowledge/*.md` is the team's accumulated brain and lives forever (rotated, never deleted — see [`04-SELF-IMPROVEMENT.md`](./04-SELF-IMPROVEMENT.md)).

## 2. Registry growth bounds

The Orchestrator's system prompt includes `team list (filesystem scan)` as Tier-2 always-on context. At 1000 teams, that's 1000 lines, real context cost.

### Active-vs-cold split

```json
// team list (filesystem scan)
{
  "active": [<team>, ...],         // recently used; loaded into system prompt
  "cold": [<team>, ...]            // not loaded; visible via list_teams tool only
}
```

A team is `active` if it has had a dispatch in the last 30 days. The Orchestrator's prompt embeds only the `active` list. When the user requests a team not in active, the Orchestrator calls `list_teams(cold: true)` to retrieve the cold list and re-routes.

Result: active list stays small (typically 5–15 teams for a working developer). Cold teams are still discoverable but cost zero baseline tokens.

### Pagination

If even the active list grows past 50 teams, switch to tag-based filtering: registry entries carry `tags: [<tag>, ...]`, Orchestrator embeds tag groups and queries the full list per-tag on demand. Out of scope until 50+ active teams; not a near-term problem.

## 3. Telemetry

Retros are post-hoc. For a sick team mid-run, you need live signal.

### Event stream

Every Lead and Member subprocess emits a JSONL event stream to `~/.pi/agent/telemetry/<date>/<team>-<runId>.jsonl`. Events are a superset of the Pi RPC event protocol with team-level fields added:

```json
{"ts": "...", "kind": "lead_started", "team": "...", "runId": "..."}
{"ts": "...", "kind": "member_spawned", "team": "...", "role": "...", "tools": [...]}
{"ts": "...", "kind": "tool_called", "team": "...", "role": "...", "tool": "...", "args_redacted": "..."}
{"ts": "...", "kind": "scope_violation", "team": "...", "role": "...", "tool": "...", "path": "..."}
{"ts": "...", "kind": "member_delivered", "confidence": "PERFECT", "tokens": 4218}
{"ts": "...", "kind": "lead_delivered", "confidence": "PERFECT"}
```

### Live tail

A bundled command:

```bash
pi-teams watch [<team>]
```

Tails the current day's telemetry, prints a compressed live view: which teams are running, which Members are in flight, last confidence grade per Member, scope violation count, token spend.

### Aggregation

Daily rollup (run by Orchestrator startup): summarise per-team daily metrics into `~/.pi/agent/telemetry/_summary/<team>/<date>.json`:

```json
{
  "team": "vici-onboarding",
  "date": "2026-05-12",
  "runs": 7,
  "confidence_distribution": { "PERFECT": 4, "VERIFIED": 2, "PARTIAL": 1, "FAILED": 0 },
  "scope_violations": 0,
  "tokens_total": 142000,
  "avg_wall_seconds": 87
}
```

This is the data the scribe (cross_team_scan) uses to spot trends across teams. A team whose PERFECT-rate is trending down across two weeks gets flagged.

## 4. Abort plumbing

User wants to kill a run.

### From the Orchestrator session

```
/abort <runId>
```

The team-orchestrator extension writes `<teamDir>/runs/<runId>/abort.flag`. The Lead's polling loop checks for this file every turn; if present:

1. Sends `BROADCAST` cancellation to every active Member via mailbox.
2. Waits up to 10 seconds for Members to acknowledge and exit.
3. After timeout, sends SIGTERM to each Member subprocess.
4. After another 5 seconds, SIGKILL.
5. Writes a synthetic retro with `confidence: FAILED, reason: user_aborted`.
6. Releases all presence claims.
7. Delivers `outbox/<runId>.json` with `confidence: FAILED, reason: user_aborted`.

### From outside any session

```bash
pi-teams abort <runId>
```

Same effect; writes the flag file directly. No Pi process required to be running.

### From the Lead's own decision

The Lead may abort its own run by calling its `abort_run(reason)` tool. Same cleanup path. Used when the Lead detects an impossible plan or persistent Member failures.

## 5. Token budget enforcement

Tasks carry `constraints.max_token_budget` in `task.json`. Today it's documented; nothing enforces it.

### Mechanism

Pi's RPC mode emits per-turn `usage` data in `session_stats` events. The team-lead extension subscribes:

```ts
let runTokenSpend = 0;

pi.on("session_stats", (event) => {
  runTokenSpend += event.delta_tokens;
  if (runTokenSpend > task.constraints.max_token_budget * 0.9) {
    notify(ctx, "Approaching token budget", "warn");
  }
  if (runTokenSpend > task.constraints.max_token_budget) {
    abortRun({ reason: "token_budget_exceeded", spent: runTokenSpend });
  }
});
```

Members also report their own `tokens_used` in DELIVER. Lead accumulates and gates.

### Per-Member sub-budget

A Member may carry `max_token_budget` in its assignment. Lead's wrapper for `spawn_member` enforces by killing the subprocess when the Member's reported usage exceeds. Useful for capping runaway Members without aborting the whole run.

### What happens at exhaustion

- Run aborts (see §4 path).
- DELIVER has `confidence: FAILED, reason: token_budget_exceeded` with `spent` and `budget` fields.
- Retro captures it; scribe (cross_team_scan) flags repeat offenders for re-design.

## 6. Schema migration

`team.yaml` schema evolves. Old teams break on schema changes.

### Schema versioning

Every `team.yaml` carries `schema_version: <semver>`. The Hiring Team's `_hiring/knowledge/schema.md` includes the current schema version and a changelog. The Lead extension reads the version at startup and either:

- Loads the team as-is if version matches current.
- Loads via a migration shim if version is older but supported.
- Refuses and surfaces to user if version is too old to migrate.

### Migration files

Stored in `_hiring/migrations/<from>-to-<to>.ts` (or `.yaml` if declarative):

```ts
// _hiring/migrations/1.0.0-to-1.1.0.ts
export default function migrate(team: TeamV1_0): TeamV1_1 {
  return {
    ...team,
    schema_version: "1.1.0",
    members: team.members.map(m => ({
      ...m,
      verify: m.verify ?? false,             // new field, default false
    })),
  };
}
```

Run by the Hiring Team's `packager` when re-registering a team after a schema bump. Migrations are forward-only; no downgrade path. Each migration must be reviewed by the user before applying (gated by `schema.evolve` from [`05-HIRING-TEAM.md`](./05-HIRING-TEAM.md#human-approval-gates)).

### Bulk migration

`pi-teams migrate-all` runs every migration on every registered team in order, transactionally per team (atomic install). On any failure, the team is rolled back to `_archive/<name>/<old-version>/`.

## 7. Model selection rationale

The earlier docs hand-wave "opus for Lead, haiku for Member". Concrete policy:

### Per-role defaults

| Role | Default model | Default thinking | Why |
|------|---------------|------------------|-----|
| L1 Orchestrator | `sonnet` | `low` | Routing; cheap, fast |
| L2 Team Lead | `opus` | `high` | Planning + review; correctness matters; multi-turn |
| L3 worker (read-only) | `haiku` | `medium` | Analysis tasks, narrow scope |
| L3 worker (write, narrow) | `sonnet` | `medium` | Most writers; balance |
| L3 worker (write, broad) | `opus` | `high` | Big refactors; correctness matters |
| L3 scribe | `haiku` | `off` | Deterministic file writes from structured payloads; no reasoning |
| L3 Verifier | `haiku` | `medium` | Independent read-only review |
| Hiring spec-writer | `opus` | `high` | Most consequential output in the system |
| Hiring simulator | `sonnet` | `medium` | Many calls; cost matters |
| Hiring scribe (cross_team_scan) | `sonnet` | `medium` | Pattern matching across files |

### Override rules

`team.yaml` can override per-role. Hiring spec-writer should rarely accept an override that downgrades a Lead to a smaller model — that's an anti-pattern.

### Cost dashboard

The daily telemetry rollup includes `cost_estimate_usd` per team per day, computed from token counts × current provider rates. Surfaced in `pi-teams watch` and in `/teams cost` slash command in the Orchestrator session.

## 8. Verifier cost honesty

The Verifier sibling pattern doubles LLM round-trips for the verified Member. For every Member turn, the Verifier also runs a turn. Concrete:

| Mode | Approx token spend per verified Member |
|------|----------------------------------------|
| No verify | 1× Member tokens |
| Verify on (haiku verifier) | 1× Member tokens + 0.3× Verifier tokens (haiku is cheap) |
| Verify on (sonnet verifier) | 1× Member tokens + 0.6× Verifier tokens |

Use Verifier on roles where the cost is justified:

- Roles that have produced PARTIAL or FAILED in the last 5 runs.
- New roles in first 10 runs (training period).
- Roles with broad scope.
- High-stakes runs (e.g. migrations, schema edits).

Turn off when the Member has stabilised (5 consecutive PERFECT or VERIFIED). Track per-role via telemetry; the scribe (cross_team_scan) proposes turning verify on/off based on confidence trend.

### Per-task verify override

The Orchestrator can force `verify: true` for a specific task even if the team's defaults are off:

```
/task <description> --verify
```

Useful for high-stakes user requests. Costs more; user opts in.

## 9. Non-coding task shape

The design assumes filesystem mutation as the work. For analysis-only, Q&A, planning, or audit tasks, no `scope.write` is needed.

### Read-only team flavour

A team's `team.yaml` may declare:

```yaml
flavour: read_only
```

Effect:

- No Member may have `edit`, `write`, or `bash` in tool allowlist.
- `scope.write` is rejected at validation; only `scope.read` is enforced.
- No worktree needed; `isolation: none` is universal.
- Deliverable is the Lead's RESULT body, not filesystem changes. `files_changed` is always empty.
- No `damage-control-rules.yaml` required.

Common read-only flavours:

- `audit` teams (security review, perf review, dependency review)
- `explainer` teams (codebase Q&A)
- `planner` teams (produce a plan document but don't execute)

The Hiring Team must support both flavours. The spec-writer's template handles both; the packager skips the worktree/write-scope checks for read-only teams.

## 10. Prompt integrity

`lead.md` and `members/*.md` are plain markdown. Anyone with write access to the team dir controls Lead behavior. For multi-user setups or shared machines, this is a real attack surface.

### Hash recording

At team install, the packager records sha256 of every prompt file in `state/version.json`:

```json
{
  "team": "vici-onboarding",
  "version": "0.4.2",
  "installed_at": "...",
  "prompt_hashes": {
    "lead.md": "sha256:abc...",
    "members/schema-validator.md": "sha256:def..."
  }
}
```

### Startup verification

Lead extension at startup computes hashes against the recorded values. Mismatch → halt with:

```
PROMPT TAMPERED: lead.md hash mismatch.
Recorded: sha256:abc...
Current:  sha256:zzz...
This team's prompts have changed since install. Re-install via packager to acknowledge.
```

User can then re-run packager (which re-records hashes after the user reviews diffs), or restore from backup.

### Knowledge files are NOT hashed

Knowledge files mutate constantly (lessons, domain-map). Hashing them would defeat the self-improvement loop. The trust model: prompts are stable, knowledge is mutable. If a malicious actor wants to influence Lead behavior, they have to go through scribe — which is itself a Member subject to all the same enforcement.

## Summary

The earlier docs (00–11) describe a working system in steady state. This doc covers the operational tail:

- Disk fills → retention policy
- Registry grows → active/cold split
- Sick mid-run → telemetry + live tail
- User wants to kill → abort flag + signals
- Budget exhausted → enforced kill
- Schema changes → versioned migrations
- Model picks → table of defaults + override rules
- Verifier costs money → opt-in rules + telemetry-driven toggling
- Not all work is code → `read_only` team flavour
- Prompt tampering → sha256 verification at startup

None of this is glamorous. All of it is the difference between a design that runs for a week and one that runs for a year.
