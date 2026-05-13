# 04 — Self-Improvement

A team that does not learn from its runs is a team you have to babysit forever. This system has three reinforcing learning loops: the **per-run retro** (written by the Lead), the **knowledge rotation** (Lead promotes, scribe writes), and the **Hiring scribe in cross_team_scan mode** (post-MVP). Together they make each team strictly more competent at its domain over time without ballooning context.

## Loop 1 — The per-run retro

At the end of every run, the Team Lead writes `runs/<runId>/retro.md` directly (single-writer = Lead). The retro answers a fixed checklist:

```markdown
# Retro <runId>

## Outcome
- Status: success | partial | failed
- Member roster used: <names>
- Wall time: <minutes>
- Token spend: <approx>

## What worked
- [bullet]
- [bullet]

## What was missing
- Tools the team did not have: <list>
- Knowledge files I wished existed: <list>
- Knowledge files that were stale or wrong: <list>

## Files newly touched by this team
- <path>: <one-line summary>

## Durable lessons
- LESSON: <one sentence, action-oriented, falsifiable>
- LESSON: <...>

## Notes from members
- <member>: <one-line lift from their notes file>
```

The retro is a **structured artifact**, not a journal. The Lead's prompt mandates the headings. Anything outside this template is not a retro.

## Two layers of self-improvement

There are two layers of knowledge accumulation in each team, with three distinct writers (Lead, scribe, each worker), all single-writer-per-file:

| Layer | File | Who writes | When |
|-------|------|------------|------|
| Run coordination | `runs/<runId>/plan.md`, `assignments/<role>.md`, `retro.md`, `outbox/<runId>.md` | Lead (directly) | During and at end of run |
| Team-level knowledge | `knowledge/essentials.md`, `lessons.md`, `domain-map.md`, `conventions.md`, `glossary.md` | Scribe (only on Lead's promotion dispatch) | When Lead promotes a durable finding |
| Per-agent self-improvement | `agents/<role>/notes.md` | The agent of that role itself | Before delivery, when worth recording |

The per-agent `notes.md` is each role's private notebook. The role itself is its only writer. It records things like "in this codebase, the convention is X" or "when I touch file Y, also check Z" — observations the worker accumulates from doing the work itself.

The team-level files are the team's shared mental model. Only the scribe writes them. The Lead decides what is durable enough for promotion and dispatches the scribe with the payload + target file. This keeps team-level knowledge clean (one writer, one bar for promotion) while letting each agent learn at its own pace.

**Workers self-update at end of task.** Before calling `deliver_result`, a worker's protocol includes:

> If anything you learned in this task is worth remembering for your next task in this role — a pattern, a pitfall, a useful grep — write one line to your own `agents/<your-role>/notes.md`.

The worker's `team-member` extension exposes `append_self_note(text)` — a write scoped to a single path (`agents/<own-role>/notes.md`) and append-only. The worker cannot write any other agent's notes or any team-level knowledge file.

**Notes are never co-written.** A worker writes only its own `notes.md`. If a note would be useful for other roles or other spawns, the Lead reads it during retro and promotes it to a team-level file via the scribe. That promotion is the only path by which a per-agent observation reaches another agent.

**Lead reads role notes during planning.** When the Lead is about to spawn a worker, it loads that role's `agents/<role>/notes.md` (as an on-demand Pi skill) so the spawn briefing can reference what the role already knows. The Lead never writes another role's `notes.md`.

## Who writes what

**The Lead never writes CODE.** Lead does write its own coordination artifacts (`plan.md`, `assignments/<role>.md`, `retro.md`, `outbox/<runId>.md`) and its own `agents/lead/notes.md`. Lead cannot mutate source files (no `edit` tool) and cannot write into `knowledge/` (scribe's territory).

**The scribe holds the team-knowledge write monopoly.** All writes to `knowledge/*.md` go through one scribe spawn per promotion dispatch. No file in `knowledge/` has two simultaneous writers.

**Each agent owns its own `notes.md`.** Single-writer-per-file is preserved across the board.

The Lead's role in self-improvement is to:

1. Decide what should be captured (which lessons are durable, which files belong in the domain-map, which terms belong in the glossary, which fact is essential enough to live in `essentials.md`).
2. Spawn the scribe with a structured payload + target file path.
3. Move on. The scribe writes atomically and exits.

## Loop 2 — Knowledge maintenance

After the retro is written, the Lead invokes promotion dispatches that hand structured payloads to the scribe. The scribe performs the actual file write; the Lead never touches `knowledge/` directly.

### 2a. `dispatch_scribe(target=lessons.md, append=...)` → scribe writes

Appends a one-line lesson to `knowledge/lessons.md`. Lessons accumulate. Format:

```markdown
- 2026-05-13 [<role>] <one-sentence, action-oriented, falsifiable lesson>
```

Each entry has a date, the originating role, and the lesson body. Date and role let the Hiring scribe (cross_team_scan, Loop 4) detect duplicates across teams.

### 2b. `dispatch_scribe(target=domain-map.md, append_or_update=...)` → scribe writes

Appends or updates an entry in `knowledge/domain-map.md`:

```markdown
- `<path/to/module>` — <one-line summary of role + key dependencies>
```

This is how a team builds up an index of *its slice of the codebase* without anyone ever writing one by hand. Over time the domain map becomes the team's most valuable artifact: a navigation map written by the agents that actually did the work.

### 2c. `dispatch_scribe(target=essentials.md, replace=...)` → scribe writes

Replaces the ≤200-word `knowledge/essentials.md`. Used rarely — only when a hard fact changes that every spawn in this team must know on Tier-1. The Lead is the gatekeeper for what crosses this bar.

### 2d. `dispatch_scribe(target=conventions.md|glossary.md, append=...)` → scribe writes

Same pattern. Lead promotes; scribe writes atomically.

## Loop 3 — Rotation

`lessons.md` grows monotonically. On its own it would eventually become heavy enough to slow on-demand loads. Rotation runs whenever `lessons.md` exceeds a configured threshold (default: 200 lines or 6,000 tokens).

When the Lead notices the threshold, it spawns a one-off `scout` (or other read-only worker the team has) with this assignment:

> Read `knowledge/lessons.md`. Group lessons into themes. Identify any lesson confirmed by three or more independent retros — those should be promoted to `knowledge/conventions.md` as a rule. Identify any lesson superseded by a later one — those should be dropped. Return: (a) the proposed new `lessons.md` contents containing only unique, recent, not-yet-promoted lessons; (b) the proposed `conventions.md` additions. Do not write any files.

The Lead reviews the rotator's structured output, then dispatches the scribe twice: once to replace `lessons.md`, once to append the new entries to `conventions.md`. Old content is preserved at `knowledge/refs/lessons-archive-<date>.md` (the Lead dispatches scribe one more time for the archive write).

Three things to notice about this design:

1. **Promotion is conservative.** A lesson must be confirmed three times before becoming a rule. This prevents one-off coincidences from hardening into dogma.
2. **Rotation is itself a team's task.** No external cron, no manual process. The team owns its own knowledge hygiene.
3. **Nothing is deleted, only archived.** If a rotated lesson turns out to have been load-bearing, the archive file is one on-demand skill load away.

## Loop 4 — Cross-team learning (Hiring scribe in cross_team_scan mode) — POST-MVP

> **Named exception to the global silo rule.** In this dispatch mode, the Hiring scribe is the only agent in the entire system with cross-team read access. Every other agent is silo'd to its own team's directory. This dispatch's exception is enforced narrowly: read everywhere, write only inside `_hiring/knowledge/`.

The Hiring Team's existing scribe is dispatched in a special `cross_team_scan` payload mode. Once per day, or on demand, the Hiring Lead invokes it with this assignment:

> Read every team's `knowledge/lessons.md` and `runs/*/retro.md`. Find patterns that appear across multiple teams. Update the Hiring Team's own knowledge: append cross-team anti-patterns to `_hiring/knowledge/anti-patterns.md`, append cross-team successful patterns to `_hiring/knowledge/successful-teams.md`. Do not modify any team's own knowledge.

This is how the Hiring Team gets smarter over time. When it builds a new team next week, it has a pile of anti-patterns ("teams that gave their workers write access to `domain-map.md` consistently produced bad maps") and successful patterns ("teams that always-loaded a glossary completed tasks 30% faster") to apply to the new team's design.

The cross_team_scan dispatch is the only path in the system that crosses team boundaries on read, and even then only read — it cannot write into other teams. This contained boundary-crossing is the price of cross-team learning; everything else stays strictly siloed.

**MVP status.** Deferred. The Hiring scribe ships with normal team-scribe duties only. Cross_team_scan is enabled in a post-MVP iteration once enough teams have shipped retros to make scanning worthwhile.

## Loop 5 — User-triggered curator (`/curate`)

The loops above are passive: they happen on natural events (retro write, threshold hit, daily scan). Loop 5 is **explicit**: the user noticed something went wrong, points at it, and asks the system to fix itself.

Based on the **Trajectory-Informed Memory** pattern ([arxiv 2603.10600](https://arxiv.org/abs/2603.10600)): a curator agent reads pointed-at trajectories, attributes root cause, generates a fix proposal, checks against existing global knowledge, then stages a diff for user approval. Nothing global is written without the user seeing the diff.

### Command

```
/curate <pointer> [--what "<complaint>"]
```

**Pointer types**

| Pointer | Meaning |
|---------|---------|
| `<runId>` | Analyze one run, all roles |
| `<team>` | Last N runs for this team |
| `<team>/<role>` | Narrow to one role across recent runs |
| `<runId>:<role>` | One role in one run |
| `--retro <path>` | Explicit retro file |

`--what` is optional steering text. When present, curator focuses analysis through that lens (e.g. `--what "kept editing files outside scope"`).

### Curator pipeline (single agent, four sub-jobs)

| Stage | Job | Mechanical or LLM? |
|-------|-----|--------------------|
| 1. Extract | Read pointed-at retros, transcripts, current target files (`system-prompt.md`, `essentials.md`, `lessons.md`, `notes.md`) | Mechanical |
| 2. Attribute | Identify root cause: scope rules wrong? tool missing? role mental-model wrong? lesson never recorded? | LLM, steered by `--what` |
| 3. Generate | Draft ONE fix proposal per root cause: target file + before/after diff | LLM |
| 4. Arbitrate | Check proposal vs existing global knowledge: merge / supersede / reject duplicate / reject contradiction | LLM |

Output lands at `~/.pi/agent/curator/pending/<id>.json` with the proposed diff. UI surfaces it via dashboard pending-queue.

### Blast-radius tiers

| Target | Diff approval flow |
|--------|--------------------|
| `<team>/knowledge/lessons.md` (append) | User sees one-line entry → accept = scribe appends |
| `<team>/knowledge/essentials.md`, `agents/<role>/notes.md` (edit) | User sees full diff → accept = scribe applies |
| `agents/<role>/system-prompt.md`, `team.yaml` (identity-defining) | User sees full diff + second confirmation dialog → accept = scribe applies |

Rejected proposals archive to `~/.pi/agent/curator/rejected/<id>.json` with the user's optional reason. Curator reads its own archive on future runs to avoid re-proposing the same dud.

### Why user-pointer beats background cron

- User already knows what fucked up. Curator skips the "find the pattern" step that cron-style passive aggregators need.
- No surprise edits to globals. Nothing global changes unless the user said `/curate` first.
- Tight scope per invocation = cheap, fast, focused.
- Background scanning still available via **Loop 4** (Hiring scribe `cross_team_scan`) once enough teams exist to make it worth the LLM spend.

### Project vs global writes

Curator can target either tree:

- `--target project` → writes propose against `<project>/.pi/project/knowledge/**`
- `--target global` (default for `<team>` and `<team>/<role>` pointers) → writes propose against `~/.pi/agent/teams/<team>/knowledge/**`

Per-project `knowledge/candidates/<id>.md` staging (from `01-FILE-STRUCTURE.md` resolution rules) is no longer needed under Loop 5 — `/curate` is the single front-door for promotion. Workers do not propose lessons directly; if a worker found something interesting it goes in its own `notes.md` (already covered by Loop 1) and the user can pull it up via `/curate <team>/<role>` later.

## What "self-improvement" actually buys you

- **Week 1.** A new team handles tasks with maybe 70% success. Retros are noisy.
- **Week 2.** `lessons.md` has 20 entries. The Lead occasionally references it during planning. Member assignments get more precise; success rate climbs.
- **Week 4.** Rotation has happened once. `conventions.md` now has five hard rules; `lessons.md` is short and current. Members are getting smaller because the Lead has learned which work to factor out.
- **Week 8.** Domain map covers 40 files with summaries. New tasks rarely require Tier 3 loads because the always-on knowledge contains the relevant rules. Tokens per task drop. Wall time per task drops.
- **Week 12.** Once cross_team_scan is enabled, the Hiring scribe has noticed that this team's "always-load the glossary" pattern is responsible for half its wins, and propagates it as a default in the Hiring Team's team-design template. Now every new team starts with that advantage.

The compounding here is real. The work cost of writing the system pays back across every team and every task they ever run.

## Anti-patterns to avoid

- **Lessons that are observations, not actions.** "The third-party API is slow." Not a lesson. Rewrite: "When calling the list endpoint, page in batches of 50; larger batches time out."
- **Lessons that are too specific.** "On 2026-05-13 record id 4137 was already used." Discard.
- **Lessons that contradict conventions.** A rotator should flag, not silently override.
- **Knowledge files edited by hand.** Allowed in emergencies but every edit should ideally come from a tool call so the audit trail stays complete.
- **Teams that never run the rotator.** A team whose `lessons.md` is 800 lines long has stopped learning; it's now drowning in its own notes.
