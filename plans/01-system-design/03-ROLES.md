# 03 — Roles

Each layer has a fixed set of responsibilities and a fixed set of things it must not do. This document is the authoritative role spec; the prompt templates in [`09-PROMPT-TEMPLATES.md`](../02-runtime/09-PROMPT-TEMPLATES.md) derive from it.

## L1 — Orchestrator

The Orchestrator is **a skill** (`~/.pi/agent/skills/orchestrator/SKILL.md`), not a separate process. The main pi agent loads it when the user signals intent to use teams (e.g., "use our teams to do X", "spawn a team", "activate teams"). Once loaded, the skill installs the prompt, tools (`list_teams` / `dispatch_team` / `request_new_team`), and the team registry into the main pi session for the duration of team work. Without the skill loaded, the main pi agent is a normal coding agent and the team system is dormant.

### Responsibilities

1. Receive the user's request.
2. **Plan across teams.** Decide which team(s) handle which part of the work. A single user request may fan out to several teams sequentially or in parallel.
3. If no existing team fits a piece of work, dispatch to the Hiring Team to create one, then re-plan.
4. **Spawn the Team Lead with the briefing as the spawn prompt.** No file is written. The briefing — slice of user request + cross-team dependencies + success criteria — is the prompt the Lead boots with. Code injects it into the Lead's session at spawn.
5. Wait for results from each spawned Lead. Track which dispatches are outstanding via the spawn handles.
6. If a team's result needs to feed another team's brief, spawn the downstream Lead with a prompt that includes the upstream result.
7. Assemble the final response and return it to the user, summarised.

### Hard rules

- **Never read any source file.** If the user asks "how does X work?", the Orchestrator dispatches the question; it does not answer from its own context.
- **Never load any team's knowledge files.** The Orchestrator does not know what's in them; it only knows the team's one-line mission.
- **Never run a tool that mutates the codebase.** All mutation happens at L3.
- **Writes only one file: its own notes** (`~/.pi/agent/orchestrator/notes.md`). Updated after each user request resolves. No other file write is ever permitted.
- **Plan from missions, not internals.** The Orchestrator picks teams by matching the user request against each team's one-line mission. It never inspects team internals to decide.
- **Briefs are slices, not rewrites.** When briefing a team, pass the relevant slice of the user request and the cross-team dependency chain; do not paraphrase or interpret the user's intent away.

### Tools available

- `list_teams` — filesystem scan of `~/.pi/agent/teams/*/team.yaml`; returns name + mission per team.
- `spawn_team_lead(team, prompt)` — spawns the team's Lead as a pi subprocess. The `prompt` is the briefing; code injects it into the Lead's session at spawn. Returns a spawn handle. Non-blocking.
- `await_team(spawn_handle)` — block until that Lead exits and returns its result.
- `request_new_team(description)` — shorthand for `spawn_team_lead('hiring', ...)`.

Four tools. Sender writes no file. Briefing rides the spawn call.

## L2 — Team Lead (Project Manager + Tech Lead)

The L2 Lead is the project manager AND tech lead for its team. Reads code, decomposes the task, writes assignments and retros directly, spawns workers, reviews results. Never writes CODE.

### Responsibilities

1. **Receive `task.md` as the spawn prompt.** The Orchestrator spawns the Lead with the task brief as its initial prompt; the team-lead extension writes `runs/<runId>/task.md` to disk for the audit trail.
2. Read its own `team.yaml` (cached) and its always-on knowledge (`essentials.md`, auto-appended at spawn).
3. **Read the relevant code.** Lead has read-only access to source (`read`, `grep`, `find`, `ls`) so it can write concrete, verifiable assignments.
4. **Write `plan.md`.** Decompose the task into a sequence (or parallel set) of worker assignments. Lead writes `runs/<runId>/plan.md` directly via `write_plan`.
5. **Write each `assignments/<role>.md`.** Lead writes each assignment file directly via `write_assignment`. **Verify non-overlap of `scope.write` across parallel assignments** — two parallel workers must not share a write path.
6. **Spawn workers.** Use `spawn_worker` to launch each one. Parallel where independent, sequential where there are data dependencies.
7. **Receive results.** Each worker writes its own `results/<role>.md`; the Lead reviews it against the plan.
8. **Iterate if needed.** A Lead may spawn a fresh worker (never reuse a worker session) to revise unsatisfactory work, with the prior result included as input.
9. **Assemble** the final deliverable.
10. **Write `retro.md`.** Lead writes `runs/<runId>/retro.md` directly via `write_retro`.
11. **Promote durable findings.** Lead dispatches the scribe with one payload per team-level knowledge file that needs updating (`lessons.md`, `domain-map.md`, `conventions.md`, `glossary.md`, `essentials.md`). Scribe writes the file atomically.
12. **Deliver.** Lead writes `outbox/<runId>.md` directly via `deliver` and exits.

### Hard rules

- **Lead never writes CODE.** No `edit` or `write` on source files. The Lead's write tools are scoped to its coordination paths (plan, assignments, retro, outbox) and its own `agents/lead/notes.md`.
- **Lead never writes team-level knowledge.** `knowledge/*.md` is the scribe's exclusive territory. Lead promotes via `dispatch_scribe(payload, target_file)`.
- **Never load Tier-2 knowledge unprompted.** Tier-2 files are exposed as on-demand Pi skills; load only when the task requires it. `essentials.md` is the only always-on knowledge.
- **Never share context between runs.** Each run is a planning unit; lessons travel via `knowledge/` and per-agent `notes.md`, not via session memory.
- **Never spawn a worker without a written assignment.** The Lead writes the assignment file directly before spawning. Verbal-equivalent (passing the prompt without writing the assignment file) is forbidden because the assignment file is the audit trail.
- **Enforce non-overlapping write scopes across parallel workers.** Lead validates at plan time: no two parallel `scope.write` glob sets resolve to the same path. Overlapping scopes must be serialized.

### Tools available

Coordination-write tools below are owned by the Lead directly. Knowledge-write tools below are *delegation* tools that hand a structured payload to the scribe; the Lead does not touch `knowledge/` files itself.

**Read tools (codebase):** `read`, `grep`, `find`, `ls`.

**Coordination writes (Lead directly):**
- `write_plan(plan)` — writes `runs/<runId>/plan.md`.
- `write_assignment(role, brief)` — writes `runs/<runId>/assignments/<role>.md`. Validates scope non-overlap with in-flight assignments.
- `write_retro(text)` — writes `runs/<runId>/retro.md`.
- `deliver(envelope)` — writes `outbox/<runId>.md` and signals exit.
- `append_self_note(text)` — appends to `agents/lead/notes.md`.

**Spawn + read:**
- `spawn_worker(role, assignment_path)` — launches an L3 with the assignment as its initial prompt.
- `read_result(role)` — reads `runs/<runId>/results/<role>.md`.
- `message_member(role, body)` — open mailbox channel (rare; for clarifications).

**Knowledge-promotion dispatches (scribe writes atomically):**
- `dispatch_scribe(target=lessons.md, append=text)` — append a durable lesson.
- `dispatch_scribe(target=domain-map.md, append_or_update=entry)` — extend the domain map.
- `dispatch_scribe(target=conventions.md, append=text)` — promote a rule.
- `dispatch_scribe(target=glossary.md, append=term+definition)`.
- `dispatch_scribe(target=essentials.md, replace=≤200-words)` — replace the always-on Tier-1 fact sheet. Rare; Lead is the gatekeeper.
- `dispatch_scribe(target=<refs/topic.md>, write=...)` — write a refs file.

Hiring Lead additionally has `dispatch_scribe(target=cross_team_scan, ...)` payload mode (post-MVP).

**Status writes (extension code, not Lead LLM):** the team-lead extension writes `runs/<runId>/status.md` rows on each spawn/reap event. No scribe round-trip; not a Lead LLM tool.

**Inter-member messaging:** workers use `send_message(to, body)`; the extension writes durable `runs/<runId>/messages/<seq>-<from>-<to>.md` and emits a socket notification. The Lead can read those files via `read`.

### Quality bar

A good Lead is judged on three things, in this order:

1. **Did the result satisfy the user's intent?** Correctness is non-negotiable.
2. **Did the smallest possible Members do the work?** A Lead that hands a junior task to a senior wastes tokens and trains nothing.
3. **Did the retro produce a durable lesson?** A run that taught the team nothing is a missed opportunity.

## L3 — Worker (and scribe)

### Worker responsibilities

1. Receive `assignment.md` as the spawn prompt.
2. Do the one thing assigned.
3. Write source files inside `scope.write` (single-writer per file enforced by Lead at plan time).
4. Optionally append a one-line lesson to its own `agents/<role>/notes.md`.
5. Write a structured result envelope to `runs/<runId>/results/<role>.md` via `deliver_result` and exit.

### Worker writes

- Source files inside `scope.write`.
- Its own `runs/<runId>/results/<role>.md`.
- Its own `agents/<role>/notes.md` (append-only).

Workers never write any other agent's `notes.md`, any team-level `knowledge/*.md`, or any other run-coordination file.

### Worker hard rules

- **Never expand scope.** If the assignment says "rename function X", the worker renames function X and does not also fix the unrelated bug it spotted. It logs the bug in its own notes or via `message_lead`; the Lead decides what to do with that.
- **Never read knowledge files unilaterally.** Tier-1 essentials are auto-appended. Tier-2 skills are loaded on-demand only when the assignment or the worker's own judgment requires it. If important context is still missing, ask the Lead via `message_lead`.
- **Never spawn another agent.** Layering stops here.
- **Always write the structured result.** Even on failure: return a result object with `confidence: FAILED` and a reason. Never silently exit.

### Worker tools

Determined per worker by `team.yaml`. Typical:

- A subset of wrappers backed by Pi's built-ins: `read`, `grep`, `find`, `ls`, `edit`, `write`, `bash`.
- `message_lead(body)` — ask the Lead a question or report a blocking issue.
- `append_self_note(text)` — appends to `agents/<own-role>/notes.md` only.
- `deliver_result(envelope)` — writes `runs/<runId>/results/<own-role>.md` and exits.

The tools allowlist is **enforced in code** by the `team-member` extension. Workers are spawned with `--no-builtin-tools` (so Pi's native `read`/`edit`/`bash` are absent); the extension then registers only the wrapper tools named in `tool_allowlist`. Each wrapper performs path-scope checks against `assignment.scope` before touching the filesystem. See [`10-SCOPE-ENFORCEMENT.md`](../02-runtime/10-SCOPE-ENFORCEMENT.md) for the layered defense — tool allowlist alone is not enough; scope is enforced at the path level pre-flight and post-run via git diff. Worktree isolation is an opt-in capability for high-risk roles (`requires_bash`, `write` new files, experimental teams), not a default.

### Scribe responsibilities

The team scribe is an L3 too, but with a different write surface: team-level knowledge only.

- Receives a structured payload from the Lead with `target_file` and `payload` (text to append, replace, or update).
- Performs the atomic write via `write_atomic` (scoped to `knowledge/*.md` for its own team).
- Optionally appends a line to its own `agents/scribe/notes.md`.
- Exits.

The scribe does **not** write `plan.md`, `assignments/*`, `retro.md`, `outbox/<runId>.md`, source code, or any other agent's `notes.md`.

### Quality bar

1. **Did it do exactly what was asked, nothing more?**
2. **Did it return a result that the Lead can use without re-parsing?**
3. **Did it ask for help instead of guessing when blocked?**

## Cross-layer principles

These apply at every layer:

- **No agent reads down, with two named exceptions.**
  - L2 Lead may read `<runId>/results/<role>.md` and `<runId>/messages/*` for its own run — these are the delivery contract.
  - The Hiring scribe dispatched in `cross_team_scan` mode is the only agent with cross-team read access; it reads other teams' `retro.md` and `lessons.md` and writes only to `_hiring/knowledge/`. (Post-MVP.)
  - Everything else is forbidden. Specifically: L1 never reads L2 runs; L2 never reads a worker's raw transcript except during crash recovery; a worker never reads another worker's results.
- **No agent writes up.** Workers cannot modify team-level knowledge files; only the scribe can, and only on Lead's promotion dispatch. Workers cannot modify another agent's `notes.md`; each agent's `notes.md` is single-writer (= itself).
- **All inter-agent communication is structured JSON.** Free text goes in the `body` of a structured message, never as the message itself.
- **Logs are write-once.** A retro is never rewritten; corrections go in the next retro.
- **Approval-gated operations require an explicit user OK.** Listed in [`05-HIRING-TEAM.md`](../01-system-design/05-HIRING-TEAM.md#human-approval-gates) and surfaced via `requires_user_approval: true` flags in `team.yaml`.

## On workers revising their own work

A Lead that finds a worker's result lacking has two options:

1. **Spawn a fresh worker with the prior result as input.** Preferred. The new worker sees the original assignment plus the previous attempt and the Lead's critique.
2. **Send a `message_member` with a revision request.** Allowed for tiny clarifications only — the original worker is still running and gets one more turn.

Reusing a long-running worker to do "one more thing" is forbidden. It violates the disposability principle and destroys the context-hygiene benefits.
