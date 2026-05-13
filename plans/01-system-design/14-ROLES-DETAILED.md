# 14 — Roles Detailed (Role-by-Role)

Source-of-truth role spec. Each role gets: enterprise analogue, single-sentence mission, files it owns (writes), files it reads, context tiers, tools, when spawned, when retired.

Where this conflicts with earlier docs, **this doc wins** for role definitions (the file-ownership matrix from this doc supersedes anything earlier).

## Enterprise mapping at a glance

| Agent role | Enterprise analogue | Cares about |
|------------|---------------------|-------------|
| L1 Orchestrator | Chief of Staff / Founder's EA | WHO should handle this |
| L2 Lead | Engineering Manager | Decisions, hiring, accountability |
| L3 planner | Product Manager / Tech Lead | WHAT and HOW (writes tickets) |
| L3 worker — builder | IC Engineer | Building the thing |
| L3 worker — scout | Solutions Engineer / Code Archaeologist | Discovery, mapping, "what's there" |
| L3 worker — reviewer | Code Reviewer / Tech Lead in review mode | Catching errors |
| L3 verifier | QA / Independent Auditor | Independent validation, runs alongside |
| L3 scribe | Technical Writer / Documentation Manager | Writing it down |
| L3 scribe (cross_team_scan) (Hiring) | Internal Knowledge Manager / Process Engineer | Learning from many projects |
| L3 worker — refactorer | Refactoring Specialist / Migrations Engineer | Mass mechanical changes |
| L3 worker — designer (read-only) | Architect | Producing designs, not code |

A real engineering team this size would be 6–10 people. Our agent equivalent is 4–7 spawned subprocesses per run, each cheap, none full-time.

## L1 — Orchestrator (Skill Loaded into Main Pi)

**Enterprise analogue.** Chief of Staff. Routes everything; commits nothing technical.

**Mission.** Receive user requests; plan the work across one or more teams; brief each team with its slice of the work and any cross-team dependencies; assemble and return results.

**Pattern.** Magentic orchestration (Azure AI Agent design pattern, 2026). The Orchestrator maintains a **task ledger** for each user request: list of `{ team, slice, depends_on, status, result }` entries. After each team result arrives, the Orchestrator evaluates the goal: satisfied → deliver; not satisfied → refine ledger (add/reorder/remove dispatches) and continue. Audit trail = the ledger itself, written to `runs/<requestId>/ledger.json` by the orchestrator skill.

**Activation.** The Orchestrator is a skill (`~/.pi/agent/skills/orchestrator/SKILL.md`), not a separate agent or process. The main pi agent invokes the skill when the user signals team intent. Without the skill loaded, the main pi agent is a regular coding agent.

**Writes.** Exactly one file: `~/.pi/agent/orchestrator/mental-model.md` (its own evolving model of the codebase, team→domain map, user preferences, dispatch patterns). Reads: filesystem team registry (`~/.pi/agent/teams/*/team.yaml`), team `outbox/`, and own `mental-model.md` at skill load.

**Context.** ~400 tokens system prompt + registry lines (one per team), injected by the skill at load time. Never grows.

**Tools.** `list_teams`, `spawn_team_lead(team, prompt)` (non-blocking; the prompt rides the spawn call into the Lead's session — no inbox file written), `await_team(spawn_handle)`, `request_new_team(description)`. Four tools, registered by the skill while it is active.

**Spawn lifetime.** Skill lives as long as the user's main pi session has it loaded. Multiple dispatches happen in a single load.

**Retire.** Skill is unloaded when the user signals end of team work, or when the main pi session ends.

**You-talk-to-this-one rule.** The user only ever sees and interacts with L1. L2/L3 are invisible to the user except through L1's summaries.

## L2 — Team Lead

**Enterprise analogue.** Engineering Manager. Decides who-does-what; never writes a line of code or a ticket.

**Mission.** Decompose incoming task at a high level; delegate writing of step-by-step assignments to the planner; spawn workers; review results; delegate writing of outputs to scribe.

**Writes.** Nothing. The most important constraint in the whole system.

**Reads.** Own team's `team.yaml`, `lead.md` (own prompt), `knowledge/glossary.md` + `knowledge/conventions.md` (Tier-2 always-on), Tier-3 knowledge on-demand, the run's `task.json`, the planner's draft `assignments/*.json`, each worker's `results/*.json`.

**Context.** ~600 token role prompt + Tier-2 knowledge (~1500 tokens). At idle ~2000 tokens. Peaks ~10k mid-run.

**Tools.** `read_task`, `load_knowledge`, `forget_knowledge`, `spawn_planner`, `review_assignments`, `spawn_worker`, `read_result`, `message_member`, `dispatch_scribe`, `dispatch_scribe (cross_team_scan)` (Hiring only). No file-write tools at all.

**Spawn lifetime.** Per-run. New subprocess each `task.json`. Dies after `outbox/<runId>.json` is delivered.

**Retire.** When run ends.

**Quality bar.** Lead's success is measured by:
1. Did its planner produce assignments narrow enough that workers couldn't deviate?
2. Did parallel workers have non-overlapping `scope.write`?
3. Did the scribe write durable lessons that show up in the next run?

## L3 — Planner (THE PROJECT MANAGER)

**Enterprise analogue.** Product Manager + Tech Lead. Translates the Lead's "we need X" into per-worker tickets that read like JIRA tickets a junior could complete in a single sitting.

**Mission.** Take Lead's high-level decomposition and write step-by-step assignment files, one per worker.

**Writes.** `runs/<runId>/assignments/*.json` (one file per planned worker).

**Reads.** `task.json`, Lead's plan summary, team's `lead.md` (for context on team norms), `conventions.md`, `domain-map.md` (always-on for planner — needs to know which files exist), prior retros.

**Context.** ~500 token role prompt + always-on knowledge + Lead's high-level plan + the task itself. ~5–8k tokens.

**Tools.** `read`, `grep`, `find`, `ls` (read-only on codebase, to make assignments concrete and verifiable). `write_assignment(role, brief)`. No edit/write to source.

**Assignment file format.** Each assignment is a fully-specified ticket:

```json
{
  "assignment_id": "<runId>-step-1",
  "role": "builder",
  "title": "Add refine() rule to ViciUserInputSchema",
  "step_by_step": [
    "1. Open src/types/forms/vici.ts",
    "2. Locate the `ViciUserInputSchema` declaration.",
    "3. After the existing .object(...) call, add: .refine((data) => data.extension % 100 !== 0, { message: 'Extensions ending in 00 are reserved', path: ['extension'] })",
    "4. Save the file.",
    "5. Call deliver_result with files_changed=['src/types/forms/vici.ts'] and patch_summary='Added refine for extension%100==0'."
  ],
  "do_not": [
    "Do not modify any other file.",
    "Do not edit other refine() rules in this schema.",
    "Do not add tests — that is step 2's worker's job."
  ],
  "definition_of_done": {
    "must_match_regex": ".refine\\(.*extension % 100 !== 0",
    "must_pass_grep": "Extensions ending in 00 are reserved",
    "files_changed_exact": ["src/types/forms/vici.ts"]
  },
  "scope": {
    "read": ["src/types/forms/vici.ts"],
    "write": ["src/types/forms/vici.ts"],
    "forbid": ["**/*.test.ts", "src/server/**"]
  },
  "tool_allowlist": ["read", "edit"],
  "max_turns": 8,
  "max_tokens": 5000,
  "injected_knowledge": ["glossary.md"]
}
```

**The whole point of the planner role.** Workers should be able to follow `step_by_step` literally and arrive at a correct result. Workers do not plan. Workers do not think about strategy. Workers are near-mechanical executors of step lists. This is what "workers almost dumb" means in practice — and it only works if the planner is sharp.

**Tools the planner has but workers don't.**
- `read` codebase: planner verifies its steps are runnable before writing them down.
- `grep` codebase: planner confirms the file/symbol referenced in step exists.

**Spawn lifetime.** Per-run-per-decomposition. Lead spawns one planner per round of assignment writing. If Lead changes its plan mid-run, it spawns a fresh planner.

**Retire.** When all assignments written and delivered.

**Quality bar.**
1. Did every worker complete without asking questions? (If yes, planner did its job.)
2. Did `definition_of_done` regex actually catch the work? (If yes, planner specified verifiable acceptance criteria.)
3. Did `do_not` list pre-empt the most likely worker deviations? (If yes, planner thought about failure modes.)

## L3 — Worker (specialty roles: builder, reviewer, scout, refactorer, etc.)

**Enterprise analogue.** IC Engineer (builder), Code Reviewer (reviewer), Solutions Engineer (scout), Migrations Engineer (refactorer).

**Mission.** Execute one assignment, deliver structured result.

### Worker variants

| Variant | Mission | Default tools |
|--------|---------|---------------|
| `builder` | Implement code from step-by-step assignment | `read`, `edit` |
| `reviewer` | Read code + assignment, return findings | `read`, `grep` |
| `scout` | Map an area of the codebase, return summary | `read`, `grep`, `find`, `ls` |
| `refactorer` | Apply mechanical change across N files | `read`, `edit` (broad write scope) |
| `tester` | Add/update tests for code under test | `read`, `edit`, `bash` (test runner only) |
| `designer` | Produce design doc, never write code | `read`, `grep` |

Each variant is just a `members/<variant>.md` file with a tight role prompt. The variant set is per-team; not every team needs every variant.

**Writes.**
- Source files inside `assignment.scope.write` (enforced by wrappers; see [`10-SCOPE-ENFORCEMENT.md`](../02-runtime/10-SCOPE-ENFORCEMENT.md)).
- Its own `knowledge/per-role/<own-role>.md` — append-only, single-writer (= itself).

**Reads.**
- Its `assignment.json` (system prompt augmentation, every spawn).
- Files in `assignment.scope.read`.
- `injected_knowledge` listed in the assignment.
- Its own `per-role/<own-role>.md` (Tier-2 always-on for this role).

**Context.** ~400 token role prompt + injected knowledge slice (often just one section of one file) + assignment.json + own per-role notes. Usually under 3000 tokens.

**Tools.** Wrapper-only. The exact set is `assignment.tool_allowlist`. No bash by default. No file-write unless explicitly granted.

**Spawn lifetime.** One assignment. Dies immediately after `deliver_result`.

**Retire.** When result is delivered or `max_turns` exceeded.

**Quality bar.** Did the worker follow `step_by_step` and meet `definition_of_done`? Nothing else.

**On `per-role/<role>.md` (clarification).**

This file is NOT team-level. It is **per-worker-role**, and the worker is its only writer.

- `per-role/builder.md` — the builder role's own accumulated notes.
- `per-role/reviewer.md` — the reviewer role's own notes.
- etc.

Purpose: when the next `builder` is spawned (could be hours, days, weeks later), it sees its own past notes as Tier-2 context. The role gets sharper over its career as a role, independently of the team's broader knowledge.

The Lead reads `per-role/*.md` (all roles, briefly) when planning, to know "the builder role has learned about pattern X." But the Lead does not write these files — only the worker of that role writes its own.

If a note in `per-role/<role>.md` proves broadly useful (other roles would benefit), the Lead asks the scribe to promote it to `knowledge/conventions.md`. That promotion is the only way per-role notes leave their silo.

## L3 — Scribe

**Enterprise analogue.** Technical Writer / Documentation Manager.

**Mission.** Sole writer of team-level knowledge and run artifacts. Receives structured payloads from the Lead, writes atomically. Does not interpret — writes verbatim (with house formatting).

**Writes.**
- `knowledge/lessons.md` (append)
- `knowledge/domain-map.md` (append or update one entry)
- `knowledge/conventions.md` (append; only Lead-promoted entries)
- `knowledge/glossary.md` (append)
- `runs/<runId>/plan.json` (write-once)
- `runs/<runId>/retro.md` (write-once)
- `outbox/<runId>.json` (write-once)

**Reads.** Its assignment (which contains the payload + target path).

**Context.** ~300 token role prompt + assignment payload. Tiny.

**Tools.** `write_atomic` (scoped to allowed paths only). `read` (scoped to own write paths, so it can append). Nothing else.

**Spawn lifetime.** Per write batch. The Lead may invoke the scribe multiple times per run — once for plan, again at end for retro+lessons+domain-map+delivery. Each invocation is a fresh spawn.

**Retire.** When the write is committed.

**Why "no interpretation".** If the scribe paraphrased or summarised what the Lead said, the Lead would have to read back and verify. By making the scribe a dumb file-writer, the Lead can dispatch and forget. The scribe's role prompt explicitly forbids transformation of payload content.

## L3 — Archivist (Hiring Team only)

**Enterprise analogue.** Internal Knowledge Manager / Process Improvement Engineer.

**Mission.** Read every team's retros and lessons; find cross-team patterns; write them to the Hiring Team's pattern files.

**Writes.**
- `_hiring/knowledge/anti-patterns.md`
- `_hiring/knowledge/successful-teams.md`

These are the scribe (cross_team_scan)'s **own** files. No other role writes them. No race; the scribe (cross_team_scan) is the sole writer.

**Reads.** All `~/.pi/agent/teams/*/runs/*/retro.md` and `~/.pi/agent/teams/*/knowledge/lessons.md`. This is the **only** role with cross-team read access. Named exception, enforced narrowly.

**Context.** ~500 token role prompt + the current contents of its own two output files (to avoid duplicates) + the cross-team retros it's analysing. Variable; can grow.

**Tools.** `read`, `grep`, `find` (cross-team). `write_atomic` scoped to its two output files only.

**Spawn lifetime.** On Hiring Lead's scribe (cross_team_scan) tick (typically once per day or on demand).

**Retire.** When tick complete.

**Quality bar.** Was a pattern promoted at least once after three retro-level confirmations? Was no pattern promoted prematurely (single-team observation)?

## L3 — Verifier (optional, opt-in per role)

**Enterprise analogue.** QA / Independent Auditor.

**Mission.** Watch an assigned worker's session in real time; emit CONFIDENCE grades and corrective feedback before next turn.

**Writes.** Nothing.

**Reads.** Observed worker's `runs/<runId>/transcripts/<worker>.jsonl` (live tail).

**Context.** ~400 token role prompt + assignment summary of the worker it watches + per-turn transcript slice.

**Tools.** `read`, `grep`, `find`, `ls` (read-only). `emit_grade(level, feedback)` for sending feedback through the team-lead's mid-run feedback channel.

**Spawn lifetime.** Same as the worker it observes. Spawned alongside; dies alongside.

**Retire.** Worker exit.

## Spawn order for a typical run

```mermaid
sequenceDiagram
    participant U as User
    participant O as L1 Orchestrator
    participant L as L2 Lead
    participant P as L3 Planner
    participant S as L3 Scribe
    participant W as L3 Worker
    participant V as L3 Verifier (optional)

    U->>O: task request
    O->>L: dispatch_team(task)
    L->>P: spawn_planner(task)
    P->>P: read codebase, write assignments/*.json
    P-->>L: deliver(assignment_paths)
    L->>S: dispatch(plan payload)
    S-->>L: plan.json written
    L->>W: spawn_worker(assignment.json)
    L->>V: spawn_verifier(observe W) [if verify:true]
    W->>W: do work
    V-->>W: FEEDBACK (mid-run, if needed)
    W-->>L: deliver(result)
    V-->>L: final CONFIDENCE
    L->>S: dispatch(retro + lessons + domain-map + delivery payload)
    S-->>L: all writes done
    L-->>O: result via outbox
    O-->>U: summary
```

Five active Members in the run (planner, scribe, worker, optional verifier, scribe again at end). Each spawns short-lived. Lead is the only orchestrating session, holds the run's reasoning thread.

## Progressive disclosure cheat-sheet (per role)

| Role | System prompt | Tier-2 always-on | Tier-3 lazy | Per-spawn task brief |
|------|---------------|------------------|-------------|----------------------|
| Orchestrator | role + protocol (~400t) | `_registry.json` (~50–500t) | none | user message |
| Lead | role + protocol (~600t) | glossary + conventions (~1500t) | domain-map, lessons, refs/ | `task.json` |
| Planner | role + protocol (~500t) | glossary + domain-map + conventions (~2000t) | lessons, refs/ | Lead's plan summary + task |
| Worker | role + protocol (~400t) | own `per-role/<role>.md` (~500t) + Lead's `injected_knowledge` (1 file slice) | none — asks Lead instead | `assignment.json` |
| Scribe | role + protocol (~300t) | none | none | payload + target paths |
| Archivist | role + protocol (~500t) | own `anti-patterns.md` + `successful-teams.md` (~1500t) | retros being scanned | tick parameters |
| Verifier | role + protocol (~400t) | observed worker's assignment summary (~400t) | none | per-turn transcript slice |

Read the right-most column. **Every per-spawn task brief is the smallest possible JSON object that fully specifies the work.** The planner's job is to make these task briefs maximally specific so the worker's Tier-2 and Tier-3 can stay maximally narrow.

## Hiring this team into your team.yaml

When the Hiring Team builds a new team, the default member roster is:

```yaml
members:
  - role: planner
    prompt: ./members/planner.md
    model: opus               # planner quality determines everything downstream
    thinking: high
    tools: [read, grep, find, ls, write_assignment]
  - role: scribe
    prompt: ./members/scribe.md
    model: haiku              # dumb writer; cheap
    thinking: off
    tools: [read, write_atomic]
  - role: builder             # most teams have a builder; many have several variants
    prompt: ./members/builder.md
    model: sonnet
    thinking: medium
    tools: [read, edit]
  # plus team-specific worker variants (scout, reviewer, refactorer, designer, tester...)
```

`planner` and `scribe` are required for every team. `builder` is required for any team that mutates source. Other variants are added per-team based on what the team needs to do. The Hiring Team's spec-writer is responsible for deciding which variants belong; its `successful-teams.md` accumulates which combos worked.

## Three things that distinguish this from "agentic swarm" designs

1. **Lead never writes.** No file in the system has the Lead as a writer. Eliminates accidental output by reasoning-burdened agents.
2. **Planner is its own role.** Decomposition is decoupled from delegation. The Lead decides *what* needs decomposing; the planner decides *how* to specify each step. Two different cognitive modes.
3. **Each file has exactly one role-writer.** No role-pair shares a file. Concurrent-writer races are structurally impossible.

References for the design choices: progressive context engineering ([Vellum](https://www.vellum.ai/blog/multi-agent-systems-building-with-context-engineering), [MindStudio](https://www.mindstudio.ai/blog/progressive-disclosure-ai-agents-context-management)), planner-worker hierarchy ([sparkco.ai](https://sparkco.ai/blog/deep-dive-into-agent-task-decomposition-techniques)), coordinator/specialist/verifier separation ([Augment Code](https://www.augmentcode.com/guides/how-do-enterprise-teams-build-agentic-workflows)), 17x error trap when these aren't separated ([Towards Data Science](https://towardsdatascience.com/why-your-multi-agent-system-is-failing-escaping-the-17x-error-trap-of-the-bag-of-agents/)).
