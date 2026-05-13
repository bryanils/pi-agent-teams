# 04 — Self-Improvement

A team that does not learn from its runs is a team you have to babysit forever. This system has three reinforcing learning loops: the **per-run retro**, the **knowledge rotation**, and the **scribe (cross_team_scan) cross-team distillation**. Together they make each team strictly more competent at its domain over time without ballooning context.

## Loop 1 — The per-run retro

At the end of every run, the Team Lead writes `runs/<runId>/retro.md`. The retro answers a fixed checklist:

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

There are two layers of knowledge accumulation in each team, with two distinct writers:

| Layer | File | Who writes | When |
|-------|------|------------|------|
| Team-level mental model | `knowledge/lessons.md`, `domain-map.md`, `conventions.md`, `glossary.md` | The team's `scribe` Member (delegated by Lead) | After each run, during retro |
| Per-worker self-improvement | `knowledge/per-role/<role>.md` | The worker itself, before delivery | Each time the worker finishes a task |

The per-worker file is the worker's own private notebook for that role. The worker is the only writer of its own file, so there is no contention. It records things like "in this codebase, the convention is X" or "when I touch file Y, also check Z" — observations the worker accumulates from doing the work itself.

The team-level files are the team's shared mental model. Only the scribe writes them. The Lead decides what is durable enough to be promoted into the shared model and dispatches the scribe with the payload. This separation keeps team-level knowledge clean (one writer, one bar for promotion) while letting workers learn at their own pace.

**Workers self-update at end of task.** Before calling `deliver_result`, a worker's protocol includes:

> If anything you learned in this task is worth remembering for your next task in this role — a pattern, a pitfall, a useful grep — write one line to `knowledge/per-role/<your-role>.md`.

The worker's `team-member` extension exposes `append_role_note(text)` — a write scoped to a single path (`knowledge/per-role/<own-role>.md`) and append-only. The worker cannot write any other knowledge file.

**Cross-pollination via Lead.** The Lead reads each worker's `per-role/<role>.md` (always-on Tier-2 for that role) when injecting context for the next spawn of that role. Over time, a role's notes become its evolving self-prompt. If a note in `per-role/<role>.md` is broadly applicable (not just for that role), the Lead can promote it: it gets included in the retro payload to the scribe, who writes it into team-level `conventions.md` and the per-role line can then be removed.

## Who writes what

**The Lead never writes any file in this system.** All writes for retros, lessons, and domain-map updates are performed by the team's `scribe` Member, which is the single owner of writes to `knowledge/*.md` and `runs/<id>/*.md`. This rule eliminates the concurrent-writer-race class entirely: only one scribe spawn exists per run; only the scribe writes; no file has two simultaneous writers.

The Lead's role in self-improvement is to:

1. Decide what should be captured (which lessons are durable, which files belong in the domain-map).
2. Spawn the scribe with a structured payload.
3. Move on.

The scribe holds the file-write monopoly. If a team needs to split knowledge writes across multiple files for organizational reasons, the scribe handles all of them; the Lead does not.

## Loop 2 — Knowledge maintenance

After the retro is written, the Lead invokes two delegation tools that hand structured payloads to the scribe. The scribe performs the actual file edit; the Lead never touches disk.

### 2a. `submit_lesson(text)` → scribe writes

Appends a one-line lesson to `knowledge/lessons.md`. Lessons are accumulating. Format:

```markdown
- 2026-05-12 [extension-allocator] When an extension is already in use by an active session, prefer the next available slot in the same hundreds-block to keep call-routing predictable.
```

Each entry has a date, the originating member role, and the lesson body. Date and role let the Hiring scribe (cross_team_scan) (Loop 4) detect duplicates across teams.

### 2b. `submit_domain_map_entry(file, summary)` → scribe writes

Appends or updates an entry in `knowledge/domain-map.md`:

```markdown
- `src/server/vici/allocate-extension.ts` — picks the next free 4-digit extension from the active hundreds-block; depends on `viciDb.users` table.
```

This is how a team builds up an index of *its slice of the codebase* without anyone ever writing one by hand. Over time the domain map becomes the team's most valuable artifact: a navigation map written by the agents that actually did the work.

## Loop 3 — Rotation

`lessons.md` grows monotonically. Left alone it would eventually swamp the always-on context budget. Rotation runs whenever `lessons.md` exceeds a configured threshold (default: 200 lines or 6,000 tokens).

The Lead, when it notices the threshold, spawns a one-off `lesson-rotator` Member with a fixed assignment:

> Read `knowledge/lessons.md`. Group lessons into themes. Promote any lesson that has been confirmed by three or more independent retros into `knowledge/conventions.md` as a rule, not a lesson. Drop any lesson superseded by a later one. Return a proposed new `lessons.md` containing only unique, recent, not-yet-promoted lessons. Return a proposed `conventions.md` patch listing newly promoted rules.

The Lead reviews the rotator's output and writes the new files. Old content is kept in `knowledge/refs/lessons-archive-<date>.md` for forensics.

Three things to notice about this design:

1. **Promotion is conservative.** A lesson must be confirmed three times before becoming a rule. This prevents one-off coincidences from hardening into dogma.
2. **Rotation is itself a team's task.** No external cron, no manual process. The team owns its own knowledge hygiene.
3. **Nothing is deleted, only archived.** If a rotated lesson turns out to have been load-bearing, the archive is one `load_knowledge` away.

## Loop 4 — The scribe (cross_team_scan) (cross-team learning)

> **Named exception to the global silo rule.** The scribe (cross_team_scan) is the only Member in the entire system with cross-team read access. Every other agent is silo'd to its own team's directory. The scribe (cross_team_scan)'s exception is enforced narrowly: it can read but never write outside `_hiring/knowledge/`.

The Hiring Team includes a member called the **scribe (cross_team_scan)**. Once per day, or on demand, the Hiring Team Lead spawns the scribe (cross_team_scan) with the assignment:

> Read every team's `knowledge/lessons.md` and `runs/*/retro.md`. Find patterns that appear across multiple teams. Update the Hiring Team's own knowledge: append cross-team anti-patterns to `_hiring/knowledge/anti-patterns.md`, append cross-team successful patterns to `_hiring/knowledge/successful-teams.md`. Do not modify any team's own knowledge.

This is how the Hiring Team gets smarter over time. When it builds a new team next week, it has a pile of anti-patterns ("teams that gave their Members write access to `domain-map.md` consistently produced bad maps") and successful patterns ("teams that always-loaded a glossary completed tasks 30% faster") to apply to the new team's design.

The scribe (cross_team_scan) is the only L3 in the system allowed to read across team boundaries, and even then only read — it cannot write into other teams. This contained boundary-crossing is the price of cross-team learning; everything else stays strictly siloed.

## What "self-improvement" actually buys you

- **Week 1.** A new team handles tasks with maybe 70% success. Retros are noisy.
- **Week 2.** `lessons.md` has 20 entries. The Lead occasionally references it during planning. Member assignments get more precise; success rate climbs.
- **Week 4.** Rotation has happened once. `conventions.md` now has five hard rules; `lessons.md` is short and current. Members are getting smaller because the Lead has learned which work to factor out.
- **Week 8.** Domain map covers 40 files with summaries. New tasks rarely require Tier 3 loads because the always-on knowledge contains the relevant rules. Tokens per task drop. Wall time per task drops.
- **Week 12.** The scribe (cross_team_scan) has noticed that this team's "always-load the glossary" pattern is responsible for half its wins, and propagates it as a default in the Hiring Team's team-design template. Now every new team starts with that advantage.

The compounding here is real. The work cost of writing the system pays back across every team and every task they ever run.

## Anti-patterns to avoid

- **Lessons that are observations, not actions.** "The Vici API is slow." Not a lesson. Rewrite: "When calling the Vici list endpoint, page in batches of 50; larger batches time out."
- **Lessons that are too specific.** "On 2026-05-12 the extension 4137 was already used." Discard.
- **Lessons that contradict conventions.** A rotator should flag, not silently override.
- **Knowledge files edited by hand.** Allowed in emergencies but every edit should ideally come from a tool call so the audit trail stays complete.
- **Teams that never run the rotator.** A team whose `lessons.md` is 800 lines long has stopped learning; it's now drowning in its own notes.
