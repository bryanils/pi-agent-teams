# 05 — The Hiring Team

The Hiring Team is the team that builds other teams. It is the leverage point of the entire system. Every other team is a product of this team's work; therefore every improvement to the Hiring Team multiplies across every team it will ever produce.

It is the only team that comes pre-built. Everything else is created by it.

## Mission

> Given a description of a problem domain, produce a complete, validated, well-seeded team directory under `~/.pi/agent/teams/<name>/` (filesystem IS the registry; any dir with a `team.yaml` is registered). Improve the team-design process over time by learning from every team's retros.

## Members

Current roster: **spec-writer**, **knowledge-seeder**, **assembler**, **scribe**. Four workers. No simulator. No packager. No install ceremony. No `_registry.json` file — the filesystem is the registry (any directory under `~/.pi/agent/teams/` with a `team.yaml` is a registered team).

```mermaid
flowchart LR
    Lead[Hiring Lead<br/>thinks + delegates<br/>never writes]
    SW[spec-writer]
    KS[knowledge-seeder]
    AS[assembler]
    SC[scribe]

    Lead --> SW
    Lead --> KS
    Lead --> AS
    Lead --> SC

    SW -->|writes prompts + team.yaml| Live[(~/.pi/agent/teams/&lt;name&gt;/)]
    KS -->|writes knowledge/| Live
    AS -->|validates in-place| Live
    AS -->|writes state/version.json| Live
    SC -->|writes| Hiring[(_hiring/knowledge/*.md<br/>_hiring/runs/&lt;id&gt;/*)]
```

### spec-writer

**Job.** Turn user description into the new team's `team.yaml`, `lead.md`, `members/<role>.md`.

**Inputs.** User description, `_hiring/knowledge/schema.md`, `_hiring/knowledge/successful-teams.md` (always-on; small).

**Writes.** Directly to `~/.pi/agent/teams/<name>/` (the team's real location). Writes prompt files + `team.yaml`. `team.yaml` is written **last** as the "this team is ready" signal — the team-orchestrator only treats a directory as a team if `team.yaml` exists.

**Tools.** `read`, `grep`. `write_atomic` scoped to `~/.pi/agent/teams/<name>/`.

**Model.** Opus, thinking high. Most consequential output — drafts shape every future team.

### knowledge-seeder

**Job.** Read the codebase to fill the new team's starting knowledge files.

**Inputs.** `~/.pi/agent/teams/<name>/team.yaml` (already written by spec-writer; owner-files locked). Project root path. User request text. Optionally a similar existing team's knowledge dir for reference.

**Writes.** Only `~/.pi/agent/teams/<name>/knowledge/`:
- `domain-map.md` — one file per line, one-line summary each
- `glossary.md` — only terms verifiable via `grep -r` in codebase
- `conventions.md` — only patterns seen 3+ times across files
- empty `per-role/<role>.md` stubs

**Hard rules.** Read-only outside team's knowledge dir. Cannot widen `owner-files` — escalates via `message_lead`. Glossary terms grep-verifiable; no invented vocabulary. Conventions = observed 3+ times.

**Tools.** `read`, `grep`, `find`, `ls` (project-wide read). `write_atomic` scoped to team's knowledge dir. `message_lead`.

**Model.** Sonnet, thinking medium.

### assembler

**Job.** Validate the team after spec-writer + knowledge-seeder finish. Check structure against schema. Check pattern conformance against `successful-teams.md` and `anti-patterns.md`. Pass/fail only — no writes to team files, no installs (files are already in place).

**Inputs.** `~/.pi/agent/teams/<name>/` (already written). `_hiring/knowledge/schema.md`. `_hiring/knowledge/successful-teams.md`. `_hiring/knowledge/anti-patterns.md`. Every other team's `team.yaml` (for owner-files non-overlap check).

**Writes.** Only `state/version.json` inside the new team's directory (records sha256 hashes of prompt files for tamper detection). Never project code. Never anywhere outside the team it just validated.

**Validation gates (all must pass):**

1. `team.yaml` parses + conforms to `_hiring/knowledge/schema.md`.
2. `owner-files` globs do not overlap any other team's `owner-files`.
3. Required members declared (scribe + at least one worker).
4. Every member's `scope-defaults.write` ⊆ team's `owner-files`.
5. `damage-control-rules.yaml` no looser than `_global-damage-control.yaml` (if either exists).
6. Pattern conformance: team's structure does not match any entry in `anti-patterns.md`; preferably matches one or more in `successful-teams.md`.
7. Records sha256 of `lead.md` + every `members/*.md` in `state/version.json`.

**Tools.** `read`, `grep`, `find`, `ls` (scoped to `~/.pi/agent/teams/`). `write_atomic` scoped to the team's `state/version.json` only.

**Model.** Sonnet, thinking medium. Gates 1–5 + 7 are deterministic; gate 6 is fuzzy LLM judgment against accumulated patterns.

**On gate fail.** Returns `confidence: FAILED` with specific gate name. Hiring Lead deletes the team's directory (so it cannot be discovered) and respawns spec-writer with the failure reason.

**No install concept.** Files were written directly to the live location by spec-writer + knowledge-seeder. Validation happens in-place. If validation fails, the team dir is deleted, not "rolled back".

**After validation passes.** The team is discoverable. User runs `/reload` to make Pi re-scan extensions/teams if running. Hiring Lead's DELIVER notes whether `/reload` is needed.

### scribe

**Job.** Hiring Team's writer-of-record. Multiple payload kinds.

**Payload kinds:**

| Kind | What it writes |
|------|----------------|
| `plan` | `_hiring/runs/<id>/plan.json` |
| `retro` | `_hiring/runs/<id>/retro.md` |
| `lesson` | append to `_hiring/knowledge/lessons.md` |
| `domain_map_entry` | append/update `_hiring/knowledge/domain-map.md` |
| `delivery` | `_hiring/outbox/<runId>.json` |
| `cross_team_scan` | reads all teams' retros, finds patterns, writes proposals to `_hiring/knowledge/anti-patterns.md` + `successful-teams.md` (this is the absorbed archivist function) |

**Inputs.** Hiring Lead's structured payload + target path (or, for `cross_team_scan`, current contents of own pattern files + read access to all teams' retros).

**Writes.** Only within `_hiring/`:
- `_hiring/knowledge/*.md`
- `_hiring/runs/<runId>/*`
- `_hiring/outbox/`

**Tools.** `read` + `grep` + `find` (the latter two used only for `cross_team_scan` kind, which gets temporary cross-team read access). `write_atomic` scoped to `_hiring/`.

**Model.** Haiku for `plan`/`retro`/`lesson`/`domain_map_entry`/`delivery` — dumb writes. Sonnet for `cross_team_scan` — needs synthesis. Lead picks model at spawn based on kind.

**On `cross_team_scan`.** Reads `~/.pi/agent/teams/*/runs/*/retro.md` + `~/.pi/agent/teams/*/knowledge/lessons.md`. Promotion rules:
- Pattern → `successful-teams.md` only if seen in ≥3 retros from ≥2 teams.
- Anti-pattern → `anti-patterns.md` only if failure mode seen in ≥2 retros from ≥2 teams.
- Existing entries updated with sighting count, not duplicated.

Writes the result via its normal `write_atomic` capability.

## Lead's planning algorithm

When the Hiring Lead receives `task.json` with `kind: "create_team"`:

1. **Validate the request.** Reject if mission is vague or scope is undefined. Ask for clarification once via the result envelope.
2. **Load context.** `principles.md` + `schema.md` always-on. `successful-teams.md` + `anti-patterns.md` on-demand.
3. **Dispatch spec-writer.** Output goes directly to `~/.pi/agent/teams/<name>/` (writes prompts + `team.yaml` last).
4. **Review the spec.** Read `~/.pi/agent/teams/<name>/team.yaml`. Accept, reject, or respawn spec-writer w/ notes. If rejected, dispatch a deletion of partial team dir before respawn.
5. **Dispatch knowledge-seeder.** Input: locked team.yaml + project root. Output goes to `~/.pi/agent/teams/<name>/knowledge/`.
6. **Dispatch assembler.** Validates structure + patterns in-place. No install ceremony.
7. **Gate on assembler result.**
   - PERFECT/VERIFIED → continue. Team is now discoverable.
   - FAILED → delete team dir; loop back to spec-writer or knowledge-seeder with the failing gate name.
8. **Dispatch scribe (kind=retro).** Standard retro format.
9. **Dispatch scribe (kind=delivery).** Notes whether user should `/reload` to pick up the new team in active Pi sessions.

When the Hiring Lead receives `task.json` with `kind: "cross_team_scan"`:

1. **Dispatch scribe (kind=cross_team_scan).** Scribe reads + analyzes + writes.
2. **Dispatch scribe (kind=retro).**
3. **Dispatch scribe (kind=delivery).**

## Schema for `team.yaml` (canonical)

This lives in `_hiring/knowledge/schema.md`. The spec-writer's prompt cites it directly. Any change to the schema must update `schema.md`; the assembler's validation gate catches mismatches at install time.

```yaml
# Required
name: <kebab-case, unique>
version: <semver>
mission: <one sentence, present tense, active voice>
owner-files: [<glob>, <glob>, ...]   # what this team is responsible for
lead:
  prompt: ./lead.md
  model: <provider/id or 'sonnet'/'opus'/'haiku'>
  thinking: off|minimal|low|medium|high|xhigh
  max_turns: <int>
  tools: [<tool>, <tool>, ...]
  knowledge:
    always: [<file>, <file>]          # tier-2 knowledge
    on-request: [<file>, <file>]      # tier-3 knowledge
members:
  - role: <kebab-case, unique within team>
    prompt: ./members/<role>.md
    model: <as above>
    thinking: <as above>
    tools: [<tool>, ...]
    knowledge:
      always: [<file>, ...]
      on-request: [<file>, ...]
    isolation: none | worktree
    verify: true | false                  # opt-in Verifier sibling
    requires_bash: false
    requires_user_approval: false         # gate at install + at task time
    scope-defaults:
      read: [<glob>, ...]                 # must be ⊆ team owner-files (or refs/)
      write: [<glob>, ...]                # must be strict ⊆ team owner-files
      forbid: [<glob>, ...]
# Required: every team must include a scribe Member
# (the only Member that writes knowledge/, retros, and outbox/)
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
| `team.overwrite` | Packager about to replace an existing registered team | Hiring Lead RESULT to L1, L1 prompts user |
| `team.retire` | A team has been cold for >90 days and is up for retirement | Orchestrator startup health check |
| `schema.evolve` | Hiring Team proposes a new `team.yaml` schema version | Archivist RESULT to L1, L1 prompts user |
| `bash.grant` | A Member role requests `requires_bash: true` at install | Packager pre-install |
| `scope.broad` | Any Member with `scope.write` covering >100 files | Packager pre-install |
| `damage.violation` | Any `damage-control-rules.yaml` `ask: true` pattern matched at runtime | Member spawn time, blocks until user OKs |
| `team.cross_repo` | A team's `owner-files` reaches outside the current repo | Packager pre-install |
| `runtime.destructive` | A Member assignment includes `allow_destructive: true` in scope | At spawn |

Gate flags carry through the message protocol: any RESULT or DELIVER with a gate trigger has `gates_triggered: [<gate-name>]`. The Orchestrator's prompt template makes user approval an explicit step before proceeding past any gate.

Gate refusal is not a failure; it's a paused state. The run sits in the team's `inbox/.paused/` until the user approves or rejects. Approval resumes; rejection terminates with `FAILED`.

## How the Hiring Team improves itself

The Hiring Team is subject to the same self-improvement loop as every other team. Its retros go in `_hiring/runs/*/retro.md`. Its lessons go in `_hiring/knowledge/lessons.md`. The scribe in `cross_team_scan` mode reads its own team's retros along with everyone else's.

There is one extra mechanism specific to the Hiring Team: **schema evolution**. When the scribe (in `cross_team_scan` mode) or the Lead notices that a recurring pattern of team failure traces back to a schema gap (e.g. teams keep needing a way to express "this member should run in a git worktree"), the scribe writes a proposal to `_hiring/knowledge/schema-proposals.md`. Schema changes are not auto-applied — they require the user to review and accept, because they change the contract every team obeys. This is the one place in the system where humans gate the loop.

## The first hiring run

The Hiring Team is bootstrapped from a hand-written set of files seeded at install time:

- `_hiring/team.yaml`, `_hiring/lead.md`, and the five `_hiring/members/*.md` files come from the templates in [`09-PROMPT-TEMPLATES.md`](./09-PROMPT-TEMPLATES.md).
- `_hiring/knowledge/principles.md` is hand-written and contains the design rules from this document set.
- `_hiring/knowledge/schema.md` is hand-written and contains the schema above.
- `_hiring/knowledge/anti-patterns.md` and `_hiring/knowledge/successful-teams.md` start empty; the scribe in `cross_team_scan` mode fills them over time.
- Filesystem starts with one team dir: `_hiring/`. Orchestrator scan finds it.

From that minimal seed, the system can build every other team. The first task you give the Orchestrator should be a team-creation task, just to validate the loop end-to-end.

## Why this team gets disproportionate care

Five members instead of two or three is a lot for a single team. The reason: every defect in the Hiring Team replicates into every team it builds. A spec-writer that produces bloated `team.yaml`s creates bloated teams. A knowledge-seeder that hallucinates conventions seeds every team with a lie. A simulator that rubber-stamps creates a system that fails silently for weeks. The cost of getting this team right is paid once; the cost of getting it wrong is paid forever.
