# 05 — The Hiring Team

The Hiring Team is the team that builds other teams. It is the leverage point of the entire system. Every other team is a product of this team's work; therefore every improvement to the Hiring Team multiplies across every team it will ever produce.

It is the only team that comes pre-built. Everything else is created by it.

## Mission

> Given a description of a problem domain, produce a complete, validated, well-seeded team directory under `~/.pi/agent/teams/<name>/` (filesystem IS the registry; any dir with a `team.yaml` is registered). Improve the team-design process over time by learning from every team's retros.

## Members

Current roster: **lead**, **spec-writer**, **knowledge-seeder**, **assembler**, **scribe**. Lead plus four workers. No simulator (token waste). No packager (no install ceremony). No `_registry.json` file — the filesystem is the registry (any directory under `~/.pi/agent/teams/` with a `team.yaml` is a registered team).

```mermaid
flowchart LR
    Lead[Hiring Lead<br/>writes plan/assignments/retro/outbox<br/>NEVER writes code]
    SW[spec-writer]
    KS[knowledge-seeder]
    AS[assembler]
    SC[scribe]

    Lead --> SW
    Lead --> KS
    Lead --> AS
    Lead -->|promotion dispatch| SC

    SW -->|writes prompts + team.yaml| Live[(~/.pi/agent/teams/&lt;name&gt;/)]
    KS -->|writes knowledge/| Live
    AS -->|validates in-place| Live
    AS -->|writes state/version.json| Live
    SC -->|writes| Hiring[(_hiring/knowledge/*.md)]
```

### spec-writer

**Job.** Turn user description into the new team's `team.yaml` and `agents/<role>/system-prompt.md` for each role.

**Inputs.** User description; `_hiring/knowledge/essentials.md` (auto-appended); `_hiring/knowledge/schema.md`, `_hiring/knowledge/successful-teams.md`, and **`15-TEMPLATES.md`** (the `hiring-role-templates` skill) as on-demand skills. Spec-writer is directed in its system prompt to load `hiring-role-templates` at the start of every design pass and use its templates as starting points (see [`15-TEMPLATES.md`](./15-TEMPLATES.md)).

**Writes.** Directly to `~/.pi/agent/teams/<name>/` (the team's real location). Writes each `agents/<role>/system-prompt.md` first, then `team.yaml` **last** as the "this team is ready" signal — Pi only treats a directory as a registered team once `team.yaml` exists.

The `model:` and `thinking:` fields in `team.yaml` are left as `<selected-at-creation>`; the Lead prompts the user to fill those in via the extension UI after assembler approval.

**Tools.** `read`, `grep`, `write_atomic` scoped to `~/.pi/agent/teams/<name>/`, `append_self_note`, `deliver_result`.

**Model.** Largest model the user has selected for this role in Hiring's `team.yaml`. Most consequential output — drafts shape every future team.

### knowledge-seeder

**Job.** Read the codebase to fill the new team's starting knowledge files.

**Inputs.** `~/.pi/agent/teams/<name>/team.yaml` (already written by spec-writer; owner-files locked). Project root path. User request text. Optionally a similar existing team's knowledge dir for reference.

**Writes.** Only `~/.pi/agent/teams/<name>/knowledge/`:
- `essentials.md` — ≤200 words. Mission pitch + 3–5 must-know facts. Always-on Tier-1.
- `domain-map.md` — one file per line, one-line summary each.
- `glossary.md` — only terms verifiable via `grep -r` in codebase.
- `conventions.md` — only patterns seen 3+ times across files.

Per-agent `notes.md` files are NOT seeded. Each agent creates and appends to its own `agents/<role>/notes.md` as it learns.

**Hard rules.** Read-only outside team's knowledge dir. Cannot widen `owner-files` — escalates via `message_lead`. Glossary terms grep-verifiable; no invented vocabulary. Conventions = observed 3+ times. `essentials.md` ≤200 words.

**Tools.** `read`, `grep`, `find`, `ls` (project-wide read); `write_atomic` scoped to team's knowledge dir; `message_lead`; `append_self_note`; `deliver_result`.

**Model.** User-selected at Hiring creation (extension UI). Default expectation: medium-tier.

### assembler

**Job.** Validate the team after spec-writer + knowledge-seeder finish. Check structure against schema. Check pattern conformance against `successful-teams.md` and `anti-patterns.md`. Pass/fail only — no writes to team files, no installs (files are already in place).

**Inputs.** `~/.pi/agent/teams/<name>/` (already written). `_hiring/knowledge/schema.md`. `_hiring/knowledge/successful-teams.md`. `_hiring/knowledge/anti-patterns.md`. Every other team's `team.yaml` (for owner-files non-overlap check).

**Writes.** Only `state/version.json` inside the new team's directory (records sha256 hashes of prompt files for tamper detection). Never project code. Never anywhere outside the team it just validated.

**Validation gates (all must pass):**

1. `team.yaml` parses + conforms to `_hiring/knowledge/schema.md`.
2. `owner-files` globs do not overlap any other team's `owner-files`.
3. Required agents declared (lead + scribe + at least one worker).
4. Every agent's `scope-defaults.write` ⊆ team's `owner-files`.
5. `knowledge/essentials.md` exists and is ≤200 words.
6. `damage-control-rules.yaml` no looser than `_global-damage-control.yaml` (if either exists).
7. Pattern conformance: team's structure does not match any entry in `anti-patterns.md`; preferably matches one or more in `successful-teams.md`.
8. Records sha256 of `agents/lead/system-prompt.md` + every `agents/<role>/system-prompt.md` in `state/version.json`.

**Tools.** `read`, `grep`, `find`, `ls` (scoped to `~/.pi/agent/teams/`); `write_atomic` scoped to the team's `state/version.json` only; `append_self_note`; `deliver_result`.

**Model.** User-selected at Hiring creation. Gates 1–6 + 8 are deterministic; gate 7 is fuzzy LLM judgment against accumulated patterns.

**On gate fail.** Returns `confidence: FAILED` with specific gate name. Hiring Lead deletes the team's directory (so it cannot be discovered) and respawns spec-writer with the failure reason.

**No install concept.** Files were written directly to the live location by spec-writer + knowledge-seeder. Validation happens in-place. If validation fails, the team dir is deleted, not "rolled back".

**After validation passes.** The team is discoverable. User runs `/reload` to make Pi re-scan teams if running. Hiring Lead's `deliver` envelope notes whether `/reload` is needed.

### scribe

**Job.** Hiring Team's writer-of-record for **team-level knowledge files only**. Same single-writer contract as any team scribe. The Hiring Lead writes its own coordination artifacts (`plan.md`, `assignments/*`, `retro.md`, `outbox/*`) directly — those do **not** go through the scribe.

**Payload kinds (default mode):**

| Kind / target | What it writes |
|---------------|----------------|
| `essentials.md` | full replace, ≤200 words enforced |
| `lessons.md` | append durable lesson |
| `domain-map.md` | append or update one entry |
| `conventions.md` | append a rule |
| `glossary.md` | append a term |
| `refs/<topic>.md` | write a refs file |

**Payload kind (post-MVP):**

| Kind | What it writes |
|------|----------------|
| `cross_team_scan` | reads all teams' retros + lessons; writes promoted patterns to `_hiring/knowledge/anti-patterns.md` + `successful-teams.md` |

**Inputs.** Hiring Lead's structured payload + target file (or, for `cross_team_scan`, current contents of own pattern files + cross-team read access granted by the assignment's `payload_mode: cross_team_scan` flag).

**Writes.** Only within `_hiring/knowledge/*.md`. The Hiring scribe does NOT write `_hiring/runs/<id>/plan.md`, `retro.md`, `assignments/*`, or `_hiring/outbox/*` — those are the Hiring Lead's.

**Tools.** `read` + `grep` + `find` (the latter two scoped to `_hiring/` in default mode; cross-team scope granted only when `payload_mode: cross_team_scan` is set). `write_atomic` scoped to `_hiring/knowledge/`. `append_self_note`, `deliver_result`.

**Model.** User-selected at Hiring creation. The simpler payload modes can run on the smallest tier; cross_team_scan needs synthesis and warrants a larger tier — the user picks both via the extension UI.

**On `cross_team_scan` (post-MVP).** Reads `~/.pi/agent/teams/*/runs/*/retro.md` + `~/.pi/agent/teams/*/knowledge/lessons.md`. Promotion rules:
- Pattern → `successful-teams.md` only if seen in ≥3 retros from ≥2 teams.
- Anti-pattern → `anti-patterns.md` only if failure mode seen in ≥2 retros from ≥2 teams.
- Existing entries updated with sighting count, not duplicated.

Writes via its normal `write_atomic` capability into `_hiring/knowledge/`.

## Lead's planning algorithm

When the Hiring Lead receives `task.md` with `kind: "create_team"`:

1. **Validate the request.** Reject if mission is vague or scope is undefined. Ask for clarification once via the outbox envelope.
2. **Load context.** `essentials.md` is auto-appended. Load `schema.md`, `successful-teams.md`, `anti-patterns.md`, and `hiring-role-templates` (15-TEMPLATES.md) as on-demand skills. Templates are starting points; adapt names, tools, and scope to fit the team being built.
3. **Write `plan.md` directly** with the team shape sketch.
4. **`write_assignment` for spec-writer.** Output goes directly to `~/.pi/agent/teams/<name>/` (writes prompts + `team.yaml` last).
5. **`spawn_worker('spec-writer', ...)`.** Review the spec by reading `~/.pi/agent/teams/<name>/team.yaml` and the per-role system-prompts. Accept, reject, or respawn spec-writer with a revised assignment. If rejected, delete partial team dir before respawn.
6. **`write_assignment` for knowledge-seeder; `spawn_worker`.** Input: locked team.yaml + project root. Output goes to `~/.pi/agent/teams/<name>/knowledge/`.
7. **`write_assignment` for assembler; `spawn_worker`.** Validates structure + patterns in-place. No install ceremony.
8. **Gate on assembler result.**
   - PERFECT/VERIFIED → continue.
   - FAILED → delete team dir; loop back to spec-writer or knowledge-seeder with the failing gate name in a fresh assignment.
9. **Prompt user (via extension UI) to pick `model:` + `thinking:` for each agent.** The team-config extension writes selections into the new `team.yaml`. Team is now discoverable.
10. **`write_retro` directly** with the standard template.
11. **Promotion dispatches as appropriate** (e.g. if this team taught the Hiring Team something durable, `dispatch_scribe(target=lessons.md, ...)`).
12. **`deliver`** to L1 with the new team's name, version, and a one-paragraph user-facing onboarding note. Notes whether `/reload` is needed to pick up the new team in active Pi sessions.

When the Hiring Lead receives `task.md` with `kind: "cross_team_scan"` (post-MVP):

1. **`write_plan` + `write_assignment` for the scribe in `payload_mode: cross_team_scan`.**
2. **`spawn_worker('scribe', ...)`.** Scribe reads + analyzes + writes.
3. **`write_retro` directly.**
4. **`deliver`.**

## Schema for `team.yaml` (canonical)

This lives in `_hiring/knowledge/schema.md`. The spec-writer's prompt cites it directly. Any change to the schema must update `schema.md`; the assembler's validation gate catches mismatches at install time.

```yaml
# Required
name: <kebab-case, unique>
version: <semver>
mission: <one sentence, present tense, active voice>
owner-files: [<glob>, <glob>, ...]   # what this team is responsible for
lead:
  prompt: ./agents/lead/system-prompt.md
  model: <selected-at-creation>           # extension UI picks from Pi's available models
  thinking: <selected-at-creation>        # off|minimal|low|medium|high|xhigh
  max_turns: <int>
  tools: [<tool>, <tool>, ...]
  knowledge:
    # essentials.md is auto-appended to system-prompt at spawn — not listed here
    skills: [<file>, <file>]              # tier-2 on-demand skills
members:
  - role: <kebab-case, unique within team>
    prompt: ./agents/<role>/system-prompt.md
    model: <selected-at-creation>
    thinking: <selected-at-creation>
    tools: [<tool>, ...]
    knowledge:
      skills: [<file>, ...]
    isolation: none | worktree
    verify: true | false                  # opt-in Verifier sibling
    requires_bash: false
    requires_user_approval: false         # gate at install + at task time
    scope-defaults:
      read: [<glob>, ...]                 # must be ⊆ team owner-files (or refs/)
      write: [<glob>, ...]                # must be strict ⊆ team owner-files
      forbid: [<glob>, ...]
# Required: every team must include a scribe agent
# (the sole writer of team-level knowledge files)
# Required: every team must have knowledge/essentials.md (≤200 words)
# Required: every team must include damage-control-rules.yaml (or inherit global)
# Optional
description: <longer paragraph>
tags: [<tag>, ...]
schema_version: <semver>                  # team.yaml schema this conforms to
```

## Human approval gates

A small set of operations require an explicit user OK before they execute. The gates are enumerated, machine-checkable, and surface to the Orchestrator at decision time. Each is keyed by a stable name:

| Gate | Triggers when | Surfaced where |
|------|---------------|----------------|
| `team.overwrite` | Assembler about to replace an existing registered team | Hiring Lead's outbox to L1, L1 prompts user |
| `team.retire` | A team has been cold for >90 days and is up for retirement | Orchestrator startup health check |
| `schema.evolve` | Hiring Team proposes a new `team.yaml` schema version | Hiring Lead's outbox to L1, L1 prompts user |
| `bash.grant` | A worker role requests `requires_bash: true` at team creation | Assembler validation |
| `scope.broad` | Any worker with `scope.write` covering >100 files | Assembler validation |
| `damage.violation` | Any `damage-control-rules.yaml` `ask: true` pattern matched at runtime | Worker spawn time, blocks until user OKs |
| `team.cross_repo` | A team's `owner-files` reaches outside the current repo | Assembler validation |
| `runtime.destructive` | A worker assignment includes `allow_destructive: true` in scope | At spawn |

Gate flags carry through the message protocol: any RESULT or DELIVER with a gate trigger has `gates_triggered: [<gate-name>]`. The Orchestrator's prompt template makes user approval an explicit step before proceeding past any gate.

Gate refusal is not a failure; it's a paused state. The run sits in the team's `state/paused/<runId>.md` until the user approves or rejects. Approval resumes; rejection terminates with `confidence: FAILED`.

## How the Hiring Team improves itself

The Hiring Team is subject to the same self-improvement loop as every other team. Its retros go in `_hiring/runs/*/retro.md` (written by the Hiring Lead directly). Its lessons go in `_hiring/knowledge/lessons.md` (written by the Hiring scribe on Lead's promotion dispatch). Once cross_team_scan is enabled post-MVP, the Hiring scribe reads its own team's retros along with everyone else's.

There is one extra mechanism specific to the Hiring Team: **schema evolution**. When the Hiring Lead (after reviewing cross-team patterns) notices a recurring pattern of team failure that traces back to a schema gap (e.g. teams keep needing a way to express "this agent should run in a git worktree"), the Lead drafts a proposal and dispatches the scribe to write `_hiring/knowledge/schema-proposals.md`. Schema changes are not auto-applied — they require the user to review and accept via a `schema.evolve` approval gate, because they change the contract every team obeys. This is the one place in the system where humans gate the loop.

## The first hiring run

The Hiring Team is bootstrapped from a hand-written set of files seeded at install time:

- `_hiring/team.yaml`, `_hiring/agents/lead/system-prompt.md`, and the four `_hiring/agents/<role>/system-prompt.md` files (spec-writer, knowledge-seeder, assembler, scribe) come from the templates in [`09-PROMPT-TEMPLATES.md`](../02-runtime/09-PROMPT-TEMPLATES.md).
- `_hiring/knowledge/essentials.md` is hand-written: ≤200 words covering hiring principles + schema invariants. Always-on for every Hiring agent.
- `_hiring/knowledge/principles.md` is hand-written and contains the design rules from this document set.
- `_hiring/knowledge/schema.md` is hand-written and contains the schema above.
- `15-TEMPLATES.md` is hand-written and ships as the `hiring-role-templates` on-demand skill; loaded by Hiring Lead + spec-writer on every design pass.
- `_hiring/knowledge/anti-patterns.md` and `_hiring/knowledge/successful-teams.md` start empty; the scribe in `cross_team_scan` mode fills them over time (post-MVP).
- Filesystem starts with one team dir: `_hiring/`. Orchestrator scan finds it.

From that minimal seed, the system can build every other team. The first task you give the Orchestrator should be a team-creation task, just to validate the loop end-to-end.

## Why this team gets disproportionate care

Four agents (lead + spec-writer + knowledge-seeder + assembler + scribe — the lead is included in the count) is a lot for a single team. The reason: every defect in the Hiring Team replicates into every team it builds. A spec-writer that produces bloated `team.yaml`s creates bloated teams. A knowledge-seeder that hallucinates conventions seeds every team with a lie. An assembler that rubber-stamps creates a system that fails silently for weeks. The cost of getting this team right is paid once; the cost of getting it wrong is paid forever.
