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

Only `runs/` is subject to retention. `knowledge/*.md` is the team's accumulated brain and lives forever (rotated, never deleted — see [`04-SELF-IMPROVEMENT.md`](../01-system-design/04-SELF-IMPROVEMENT.md)).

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
  "team": "<team-name>",
  "date": "2026-05-13",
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

Tasks carry `constraints.max_token_budget` in `task.md` frontmatter. Today it's documented; nothing enforces it.

### Mechanism

Pi exposes per-message usage data in assistant message events and supports `get_session_stats` RPC polling. The team-lead extension polls between turns (or, if Pi exposes a stream event with usage in its payload, subscribes to that — verify against current Pi API before coding):

```ts
let runTokenSpend = 0;

async function checkBudget() {
  const stats = await pi.rpc("get_session_stats");
  runTokenSpend = stats.totalTokens;
  if (runTokenSpend > task.constraints.max_token_budget * 0.9) {
    notify(ctx, "Approaching token budget", "warn");
  }
  if (runTokenSpend > task.constraints.max_token_budget) {
    abortRun({ reason: "token_budget_exceeded", spent: runTokenSpend });
  }
}

pi.on("turn_end", checkBudget);
```

Workers also report their own `tokens_used` in their delivery envelope. Lead accumulates and gates.

### Per-worker sub-budget

A worker's assignment may carry `max_token_budget`. The Lead's wrapper for `spawn_worker` enforces by killing the subprocess when the worker's polled usage exceeds. Useful for capping runaway workers without aborting the whole run.

### What happens at exhaustion

- Run aborts (see §4 path).
- The outbox envelope has `confidence: FAILED, reason: token_budget_exceeded` with `spent` and `budget` fields.
- Retro captures it; the Hiring scribe (cross_team_scan, post-MVP) flags repeat offenders for re-design.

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

Run by the Hiring Team's `assembler` when re-validating a team after a schema bump. Migrations are forward-only; no downgrade path. Each migration must be reviewed by the user before applying (gated by `schema.evolve` from [`05-HIRING-TEAM.md`](../01-system-design/05-HIRING-TEAM.md#human-approval-gates)).

### Bulk migration

`pi-teams migrate-all` runs every migration on every registered team in order, transactionally per team (atomic install). On any failure, the team is rolled back to `_archive/<name>/<old-version>/`.

## 7. Model selection rationale

No model IDs are hardcoded anywhere in the design docs. At team creation, the user picks one of Pi's available models per agent via the extension UI; selections land in `team.yaml`. Post-creation, a `team-config <team-name>` command reopens the picker.

### Per-role tier heuristic (used by the picker as a hint, not a hard rule)

| Role | Suggested tier | Suggested thinking | Why |
|------|----------------|--------------------|-----|
| L1 Orchestrator | runs on the main Pi session's model; no separate pick | n/a | Routing; lives in user's session |
| L2 Team Lead | largest available | high | Planning + assignment-writing; correctness matters; multi-turn |
| L3 worker (read-only) | smallest | medium | Analysis tasks, narrow scope |
| L3 worker (write, narrow) | medium | medium | Most writers; balance |
| L3 worker (write, broad) | largest | high | Big refactors; correctness matters |
| L3 scribe | smallest | off | Deterministic file writes from structured payloads; no reasoning |
| L3 Verifier | smallest | medium | Independent read-only review |
| Hiring spec-writer | largest | high | Most consequential output in the system |
| Hiring scribe (cross_team_scan, post-MVP) | medium | medium | Pattern matching across files |

The picker UI may display these as defaults but the user is free to deviate.

### Override rules

The user is always free to override per role via the extension UI or by editing `team.yaml` directly. The Hiring assembler logs a warning (not a refusal) if a Lead role is configured with a strictly smaller tier than any of its workers — that combination is an anti-pattern.

### Cost dashboard

The daily telemetry rollup includes `cost_estimate_usd` per team per day, computed from token counts × current provider rates configured in `_config.yaml`. Surfaced in `pi-teams watch` and in `/teams cost` slash command in the Orchestrator session.

## 8. Verifier cost honesty

The Verifier sibling pattern doubles LLM round-trips for the verified worker. For every worker turn, the Verifier also runs a turn. The exact cost ratio depends on which model tier the user picks for each role, but the shape is:

| Mode | Approx token spend per verified worker |
|------|-----------------------------------------|
| No verify | 1× worker tokens |
| Verify on (small-tier verifier) | 1× worker tokens + ~0.3× Verifier tokens |
| Verify on (medium-tier verifier) | 1× worker tokens + ~0.6× Verifier tokens |

Use Verifier on roles where the cost is justified:

- Roles that have produced PARTIAL or FAILED in the last 5 runs.
- New roles in first 10 runs (training period).
- Roles with broad scope.
- High-stakes runs (e.g. migrations, schema edits).

Turn off when the worker has stabilised (5 consecutive PERFECT or VERIFIED). Track per-role via telemetry; the Hiring scribe (cross_team_scan, post-MVP) proposes turning verify on/off based on confidence trend.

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

- No worker may have `edit`, `write`, or `bash` in its tool allowlist.
- `scope.write` is rejected at validation; only `scope.read` is enforced.
- No worktree needed; `isolation: none` is universal.
- Deliverable is the Lead's outbox body, not filesystem changes. `files_changed` is always empty.
- No `damage-control-rules.yaml` required.

Common read-only flavours:

- `audit` teams (security review, perf review, dependency review)
- `explainer` teams (codebase Q&A)
- `planner` teams (produce a plan document but don't execute)

The Hiring Team must support both flavours. The spec-writer's template handles both; the assembler skips the worktree/write-scope checks for read-only teams.

## 10. Prompt integrity

`agents/<role>/system-prompt.md` files are plain markdown. Anyone with write access to the team dir controls agent behavior. For multi-user setups or shared machines, this is a real attack surface.

### Hash recording

At team creation, the assembler records sha256 of every `system-prompt.md` in `state/version.json`:

```json
{
  "team": "<team-name>",
  "version": "0.1.0",
  "created_at": "...",
  "prompt_hashes": {
    "agents/lead/system-prompt.md": "sha256:abc...",
    "agents/<role-a>/system-prompt.md": "sha256:def..."
  }
}
```

### Startup verification

The team-lead extension at startup computes hashes against the recorded values. Mismatch → halt with:

```
PROMPT TAMPERED: agents/lead/system-prompt.md hash mismatch.
Recorded: sha256:abc...
Current:  sha256:zzz...
This team's prompts have changed since creation. Re-validate via assembler to acknowledge.
```

User can then re-run the assembler (which re-records hashes after the user reviews diffs), or restore from backup.

### Knowledge files are NOT hashed

`knowledge/*.md` files mutate constantly (lessons, domain-map, etc). Hashing them would defeat the self-improvement loop. The trust model: `agents/<role>/system-prompt.md` is stable; `agents/<role>/notes.md` and `knowledge/*.md` are mutable. If a malicious actor wants to influence Lead behavior, they have to go through the scribe — which is itself an agent subject to all the same enforcement (no `edit` on source, scoped writes to its own files).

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
