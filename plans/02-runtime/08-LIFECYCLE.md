# 08 — Lifecycle

End-to-end walkthrough of a single user request from arrival to retro. The example uses generic role names (`<schema-team>`, `<editor-role>`) — no project-specific names — to keep the doc team-agnostic.

## Step-by-step

### 1. User → L1

```
User: Add a validation rule rejecting <thing> matching <pattern>.
```

The Orchestrator session receives this. The orchestrator skill calls `list_teams` (which scans `~/.pi/agent/teams/*/team.yaml`). One team's mission entry covers schema/validation work for the relevant area. Match.

### 2. L1 dispatches

The orchestrator skill calls `spawn_team_lead(team, briefing)`. No inbox file is written — the brief rides the spawn call as the Lead process's initial prompt. The team-lead extension writes `runs/<runId>/task.md` for the audit trail.

The Orchestrator awaits the Lead's exit and the appearance of `outbox/<runId>.md`, returning control to the user with a status line: *"Dispatched to `<team-name>`."*

### 3. L2 Lead boots

The Lead's process starts. Its system prompt is composed by the team-lead extension at spawn:

- The role's `agents/lead/system-prompt.md` body (~600 tokens).
- Auto-appended: the team's `knowledge/essentials.md` (≤200 words).

`team.yaml` is not in context; the extension reads it from disk to pick the model, thinking level, tools, and skill list. The team's on-demand skills are exposed via `--skill <path>` (skill names + descriptions appear in startup context; full text loads on demand).

Total Lead startup context: roughly 1,200 tokens.

Its initial prompt is the briefing the Orchestrator passed (also persisted to `runs/<runId>/task.md`).

### 4. L2 plans

The Lead reads the briefing. It does not yet know which file holds the target validation. It invokes the `domain-map` skill (Pi loads the full file on demand):

```
- src/<area>/types/schema.ts — primary input zod schema
- src/<area>/handlers/create.ts — creation handler
- src/<area>/lib/validate-uniqueness.ts — cross-service uniqueness checks
```

The relevant file is `src/<area>/types/schema.ts`. The Lead grounds its plan by reading the file (it has `read`/`grep` on the codebase, no `edit`). The Lead writes `runs/<runId>/plan.md` directly via its `write_plan` tool:

```markdown
# Plan <runId>
Steps:
1. <editor-role>: add a refine() to <SchemaName> rejecting the pattern. Write target: src/<area>/types/schema.ts.
2. <editor-role>: add a unit test verifying the rejection. Write target: src/<area>/types/__tests__/schema.test.ts.
```

### 5. L2 writes assignment #1

The Lead writes `runs/<runId>/assignments/<editor-role>.md` directly via `write_assignment`:

```yaml
---
assignment_id: <runId>-step-1
role: <editor-role>
title: Add refine() to <SchemaName>
step_by_step:
  - 1. Open src/<area>/types/schema.ts.
  - 2. Locate the <SchemaName> declaration.
  - 3. After the existing .object(...) call, add a .refine(...) that rejects the agreed-upon pattern.
  - 4. Save the file.
  - 5. Call deliver_result with files_changed=['src/<area>/types/schema.ts'] and patch_summary='added refine for <pattern>'.
do_not:
  - Do not modify any other file.
  - Do not edit other refine() rules in this schema.
  - Do not add tests — that is step 2's worker's job.
definition_of_done:
  must_match_regex: ".refine\\(.*<pattern>"
  files_changed_exact: ["src/<area>/types/schema.ts"]
scope:
  read: ["src/<area>/types/schema.ts"]
  write: ["src/<area>/types/schema.ts"]
  forbid: ["**/*.test.ts", "src/<other-area>/**"]
tool_allowlist: [read, edit]
max_turns: 8
injected_knowledge: [glossary.md]
---
```

### 6. L2 spawns worker #1

The Lead calls `spawn_worker('<editor-role>', '<assignment path>')`. A new Pi subprocess starts. Its system prompt is `agents/<editor-role>/system-prompt.md` + `essentials.md`. Its initial prompt is the assignment file's contents.

The worker's startup context is roughly 1,500 tokens: role prompt + essentials + assignment.

### 7. L3 worker #1 works

The worker reads `schema.ts`, locates `<SchemaName>`, adds the `.refine(...)` clause, writes the file. If it observed something worth keeping, it calls `append_self_note` to append one line to `agents/<editor-role>/notes.md`. Then it calls `deliver_result`:

```yaml
# runs/<runId>/results/<editor-role>.md
---
confidence: PERFECT
output:
  patch_summary: Added refine() with <pattern> rule
  lines_changed: 4
files_changed: [src/<area>/types/schema.ts]
tokens_used: 2104
turns_used: 4
---
```

The subprocess exits.

### 8. L2 reviews

The Lead's polling loop sees the result file. It reads it, validates `files_changed` matches `scope.write` and `definition_of_done.must_match_regex` actually matches the file, and proceeds to step 2.

### 9. L2 writes assignment #2 + spawns worker #2

Same role, different assignment file: add the test. New process, fresh context.

### 10. L3 worker #2 works

Reads or creates the test file, writes the test, delivers.

### 11. L2 writes retro

The Lead writes `runs/<runId>/retro.md` directly via `write_retro`:

```markdown
# Retro <runId>
## Outcome
- Confidence: PERFECT
- Worker roster: <editor-role> x2
- Wall time: 1m 14s
- Token spend: ~9k

## What worked
- Pre-existing test file made the second assignment trivial.
- Glossary's definitions kept worker #2 oriented.

## What was missing
- A conventions entry about how to write refine() error messages. Worker #2 mimicked an existing one without an explicit rule.

## Files newly touched
- src/<area>/types/__tests__/schema.test.ts: new test file

## Durable lessons
- LESSON: refine() error strings in <area>/types use the format "<thing> are <state>" — make explicit in conventions.md.
- LESSON: domain-map should include test files alongside source.

## Notes from workers
- <editor-role>: added a line to agents/<editor-role>/notes.md about the refine convention.
```

### 12. L2 promotes durable findings

The Lead dispatches the scribe twice via `dispatch_scribe`:
- `target=conventions.md, append=<rule about refine() error strings>`
- `target=domain-map.md, append=<test file path + summary>`

Each dispatch spawns a fresh scribe process that writes atomically and exits.

### 13. L2 delivers

The Lead writes `outbox/<runId>.md` directly via `deliver`:

```yaml
---
confidence: PERFECT
summary: Added refine() rule to <SchemaName> rejecting the agreed-upon pattern, plus a unit test.
files_changed:
  - src/<area>/types/schema.ts
  - src/<area>/types/__tests__/schema.test.ts
---
```

Lead exits.

### 14. L1 picks up

The Orchestrator reads `outbox/<runId>.md`, moves it to `outbox/.done/<runId>.md` (never destroyed), and surfaces the summary to the user:

```
[<team-name>] PERFECT
Added refine() rule to <SchemaName>, plus a unit test.
Files changed:
  - src/<area>/types/schema.ts
  - src/<area>/types/__tests__/schema.test.ts
```

### 15. Asynchronous cross_team_scan tick (post-MVP)

Later, the Hiring Lead dispatches its scribe in `cross_team_scan` payload mode. The scribe scans every retro since the last scan. It notices three retros across two teams that ended with a "domain-map should include test files" lesson and writes the promoted pattern into `_hiring/knowledge/successful-teams.md`. The next time the spec-writer drafts a `team.yaml`, this pattern is available as an on-demand skill.

## Failure paths

### Worker fails

Worker returns `confidence: FAILED`. Lead either:
- Spawns a fresh worker with the failed result attached as input ("here is what was attempted, fix it").
- Declares the step blocked and surfaces via `outbox/<runId>.md` with `confidence: PARTIAL` plus `follow_ups`.

### Lead crashes

See [`07-MESSAGE-PROTOCOL.md`](../02-runtime/07-MESSAGE-PROTOCOL.md), "Crash recovery". `runs/<runId>/` files persist; a fresh Lead spawn can resume from `task.md` + already-written `plan.md` + any `results/*.md` already on disk.

### Orchestrator crashes

`outbox/` files persist. On restart, the Orchestrator scans every team's `outbox/` for unread results, surfaces them to the user with a `"recovered"` flag, and offers to resume any task whose `runs/<runId>/task.md` exists with no matching `outbox/<runId>.md`.

### Wrong team chosen

The Lead's plan-time review can detect mismatch (task touches files outside its `owner-files`). It writes a retro with `confidence: FAILED, reason: "wrong team"` and delivers via outbox. The Orchestrator re-routes — possibly to the Hiring Team if no existing team fits.

## Timing model

For the example above on a local machine with a fast network to the model provider:

| Step | Approx wall time |
|------|------------------|
| L1 dispatch | <1s |
| L2 boot + plan + write assignments | 10–20s |
| L3 spawn + work | 15–30s per worker |
| L2 review + assemble + retro + scribe dispatches | 10–20s |
| L1 pickup | <1s |

A two-worker run lands around 1–2 minutes. The bulk of wall time is LLM round-trips; filesystem overhead is negligible.

## End of life

When a team has not been dispatched to for 90 days, the Orchestrator's startup health-check flags it as cold. The user is asked whether to retain or retire. Retired teams are moved to `~/.pi/agent/teams/_retired/` so they no longer appear in the active filesystem scan. Their knowledge is preserved; the Hiring scribe in `cross_team_scan` mode (post-MVP) still reads from `_retired/` for cross-team learning.
