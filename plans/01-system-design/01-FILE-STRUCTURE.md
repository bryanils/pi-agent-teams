# 01 — File Structure

All team state lives on the local filesystem. Files are the source of truth; an agent that crashes mid-run can be resumed by a fresh agent reading the same directory. No daemon, no database.

## Root locations

Two distinct trees. Different lifetimes, different ownership, different git policies.

| Path | Scope | Holds | Lifetime |
|------|-------|-------|----------|
| `~/.pi/agent/teams/` | **Global** | Reusable team definitions (roles, system-prompts, skills, RUNTIME) | Survives all projects — these are the "people you've hired" |
| `<project>/.pi/teams/` | **Project — team overrides** | Project-specific teams or overrides of globals | Lives with the repo |
| `<project>/.pi/project/` | **Project — accumulated context** | Domain map, project knowledge, run artifacts, state | Lives with the repo |

**Rule:** project location wins over global on name collision (matches Pi's discovery rule for extensions/skills).

**Git tracking is the user's call, not ours.** Neither tree is auto-committed and neither is auto-gitignored. The user decides per project what stays in version control and what doesn't. Suggested defaults (NOT enforced — copy into your project's `.gitignore` if you want them):

```gitignore
# typical: keep durable team truth, drop noisy per-run output
.pi/project/runs/
# Pi session JSONL is not copied here; it stays in ~/.pi/agent/sessions/.
# typical: keep
# .pi/project/domain-map.md     ← team-shared truth
# .pi/project/knowledge/         ← team-shared truth
# .pi/teams/                     ← project-specific team overrides
```

Some teams will want full transcripts in git for audit. Others want everything ignored. The code does not assume.

### What lives where — the split

**Global (`~/.pi/agent/teams/<team>/`)** — answers "who do we have?"
- Role definitions (`agents/<role>/system-prompt.md`, `RUNTIME.json`)
- Team skills (`knowledge/essentials.md` and team-level skills)
- Per-role skills (`agents/<role>/skills/<skill>/SKILL.md`)
- Self-improvement notes the role writes about ITSELF (`agents/<role>/notes.md`) — these describe the role's general patterns, not a single project

**Project (`<project>/.pi/project/`)** — answers "what do we know about THIS codebase?"
- `domain-map.md` — which paths belong to which team in THIS repo (different repos have different layouts)
- `knowledge/<topic>.md` — project-specific facts (stack, conventions, gotchas, ADRs)
- `runs/<runId>/` — per-run artifacts (assignments, results, retros, transcripts)
- `state/` — cross-run project memory (active members, run history index, sessions)
- `outbox/<runId>.md` — lead's delivery envelope read by orchestrator

**Project (`<project>/.pi/teams/<team>/`)** — answers "do we want a custom team just for this project?" (optional, usually empty)
- Same shape as global team dir
- Overrides global on name collision

### Why split this way

Currently the live extension at `~/.pi/agent/extensions/agent-teams/index.ts` writes ALL per-project artifacts to `~/.pi/agent/agent-teams/company/projects/<cwd-slug>/`. That is a **global tree pretending to be per-project** by hashing the cwd. Three problems:

1. **Moves break it.** Rename or relocate the project → slug changes → context orphaned.
2. **Multi-dev breaks it.** Two devs working the same repo each get a separate slug bucket; project knowledge never merges.
3. **Git can't see it.** The user can't choose to version the domain map, knowledge, or retros even if they want to.

Splitting `~/.pi/agent/teams/` (global, who we have) from `<project>/.pi/project/` (per-project, what we know) fixes all three. The orchestrator skill resolves "where do I write run artifacts for this task?" by looking at `ctx.cwd`, not by hashing it.

## Full tree

### Tree 1 — Global (`~/.pi/agent/`)

Reusable across projects. "Who do we have?" Survives across machines via dotfiles / sync if desired. Never contains project-specific facts.

```
~/.pi/agent/
├── orchestrator/                  # L1 level (above teams)
│   ├── system-prompt.md           # L1 role definition (locked, user-edited)
│   └── notes.md                   # L1's evolving improvement notes     [L1 writes]
│
# Note: no teams-index file. Code scans ~/.pi/agent/teams/*/team.yaml at
# orchestrator skill load and injects (name + mission) lines into the system
# prompt. Filesystem IS the registry.
│
└── teams/
├── _config.yaml                   # global defaults (model, max parallel members, etc.) [Hiring writes]
├── _hiring/                       # meta-team (see 05-HIRING-TEAM.md)
│   ├── team.yaml                  # code-read spawn config              [Hiring writes once at bootstrap]
│   ├── agents/
│   │   ├── lead/
│   │   │   ├── system-prompt.md   # role definition (locked)
│   │   │   └── notes.md           # Lead's own improvement doc          [Lead writes]
│   │   ├── spec-writer/
│   │   │   ├── system-prompt.md
│   │   │   └── notes.md           [spec-writer writes own]
│   │   ├── knowledge-seeder/
│   │   │   ├── system-prompt.md
│   │   │   └── notes.md
│   │   ├── assembler/
│   │   │   ├── system-prompt.md
│   │   │   └── notes.md
│   │   └── scribe/
│   │       ├── system-prompt.md
│   │       └── notes.md
│   ├── knowledge/                                                       [scribe writes]
│   │   ├── principles.md          # immutable design rules
│   │   ├── anti-patterns.md       # what has failed before
│   │   ├── successful-teams.md    # condensed wins
│   │   ├── schema.md              # team.yaml schema definition
│   │   └── glossary.md
│   └── runs/<runId>/              # one dir per hiring engagement
│
└── <team-name>/                   # one directory per team
    ├── team.yaml                  # code-read spawn config              [Hiring writes once at team creation]
    ├── agents/                    # one dir per agent role in this team
    │   ├── lead/
    │   │   ├── system-prompt.md   # locked at team creation             [Hiring writes once]
    │   │   └── notes.md           # Lead's own improvement doc          [Lead writes]
    │   ├── <role-a>/
    │   │   ├── system-prompt.md   # locked at team creation             [Hiring writes once]
    │   │   └── notes.md           # role-a's own improvement doc        [role-a writes — single-writer = self]
    │   ├── <role-b>/
    │   │   ├── system-prompt.md
    │   │   └── notes.md
    │   └── scribe/
    │       ├── system-prompt.md
    │       └── notes.md
    ├── knowledge/                 # team-level shared docs (GLOBAL — domain-agnostic)  [scribe writes]
    │   ├── essentials.md          # ≤200 words. always-on, appended to every spawn's system prompt
    │   ├── conventions.md         # team-specific coding patterns          (on-demand skill)
    │   ├── lessons.md             # retro-derived durable lessons          (on-demand skill, append-only)
    │   ├── glossary.md            # domain vocabulary                      (on-demand skill)
    │   └── refs/                  # large reference docs loaded only on demand
    │       └── <topic>.md
    # NOTE: domain-map.md is NOT here — it lives per-project (see Tree 2).
    # A team is reusable; what "this team owns" is project-specific.
    └── version.json               # team version + last-modified
```

Note: `runs/`, `outbox/`, `state/active-members.json` are NOT under the global team dir. Per-run artifacts and live state belong to the project being worked on — see Tree 2 below.

### Tree 2 — Project (`<project>/.pi/`)

Per-codebase. "What do we know about THIS project, what has THIS team done here?" Lives in the repo. User decides what gets committed.

```
<project>/.pi/
├── teams/                              # OPTIONAL project-specific team overrides
│   └── <team-name>/                    # same shape as global team dir; wins on name collision
│       ├── team.yaml
│       ├── agents/<role>/system-prompt.md
│       └── knowledge/essentials.md
│
└── project/                            # per-project accumulated context
    ├── domain-map.md                   # which paths belong to which team IN THIS REPO   [scribe writes, user edits]
    ├── knowledge/                      # project-specific facts                          [scribe writes]
    │   ├── stack.md                    # what this codebase is built on
    │   ├── conventions.md              # project conventions (separate from team conventions)
    │   ├── gotchas.md                  # known traps in this codebase
    │   ├── decisions/                  # ADR-style decision log
    │   │   └── <date>-<topic>.md
    │   └── refs/<topic>.md             # deeper docs, on-demand only
    │
    ├── runs/                           # one dir per run, scoped to this project
    │   └── <runId>/
    │       ├── team.txt                # which team was dispatched (one line)
    │       ├── task.md                 # envelope from L1                                [orchestrator writes]
    │       ├── plan.md                 # Lead's decomposition                            [Lead writes]
    │       ├── status.md               # live per-member state                           [team-lead extension writes]
    │       ├── coord.sock              # intra-team unix socket (code-only)
    │       ├── assignments/<role>.md   # brief handed to that member                     [Lead writes]
    │       ├── messages/<seq>-<from>-<to>.md
    │       ├── results/<role>.md       # structured result                               [that member writes]
    │       ├── session-refs/<role>.json # pointer to Pi's real saved session JSONL        [extension writes]
    │       └── retro.md                # end-of-run retro                                [Lead writes]
    │
    ├── outbox/<runId>.md               # Lead's final delivery envelope, read by orchestrator on Lead exit
    │
    └── state/
        ├── active-members.json         # currently running spawns FOR THIS PROJECT
        └── runs-index.json             # rolling index of completed runs (id, team, date, retro path)
```

## Resolution rules (how the orchestrator finds files at spawn time)

Every spawn has a `ctx.cwd` (the project Pi was launched in). The team-lead extension resolves paths in this order:

1. **Team definition** for `<team-name>`:
   - First check `<ctx.cwd>/.pi/teams/<team-name>/` — project override wins.
   - Fall back to `~/.pi/agent/teams/<team-name>/` — global definition.
2. **Domain map**: always `<ctx.cwd>/.pi/project/domain-map.md`. If missing, create a stub on first spawn (same as live code does today, but write to project not global).
3. **Project knowledge**: `<ctx.cwd>/.pi/project/knowledge/**/*.md`. Loaded per role via `--skill <path>` (progressive disclosure — name+desc in startup ctx, body on demand).
4. **Run artifacts**: write everything under `<ctx.cwd>/.pi/project/runs/<runId>/`. Never under global.
5. **Outbox**: `<ctx.cwd>/.pi/project/outbox/<runId>.md`.

`projectSlug(cwd)` from the live code is **deleted** under this model. The actual cwd is the project's own home directory; no hashing required.

## Git tracking — user decides, system stays neutral

The system writes both trees with normal permissions. It does NOT:
- Create `.gitignore` entries
- Add a pre-commit hook
- Refuse to write to a tracked path
- Strip secrets from transcripts

What the user CAN do:
- Commit `<project>/.pi/project/domain-map.md` so a teammate clones it with the repo.
- Commit `<project>/.pi/project/knowledge/` to share project context across the team.
- Commit `<project>/.pi/project/runs/<runId>/retro.md` for an audit trail of decisions.
- Gitignore noisy run artifacts if desired. Pi session JSONL is not copied here; it stays in Pi's normal session store and is referenced by `runs/<runId>/session-refs/<role>.json`.
- Or gitignore the whole `<project>/.pi/` if this is a solo workflow.

Whatever the choice, the system behaves the same way. No coupling between the orchestrator and git.

## Migration note — live code vs this design

The live extension at `~/.pi/agent/extensions/agent-teams/index.ts` (constants at lines 9–12) currently uses:

```
~/.pi/agent/agent-teams/company/teams/<team>/...
~/.pi/agent/agent-teams/company/projects/<cwd-slug>/...
```

That is a single global tree with `projectSlug(cwd)` standing in for "project". Migration to the design above:

| Live (today) | Target |
|---|---|
| `~/.pi/agent/agent-teams/company/teams/<team>/` | `~/.pi/agent/teams/<team>/` |
| `~/.pi/agent/agent-teams/company/projects/<slug>/domain-map.md` | `<project>/.pi/project/domain-map.md` |
| `~/.pi/agent/agent-teams/company/projects/<slug>/tasks/<id>/` | `<project>/.pi/project/runs/<id>/` |
| `<team>/runs/<id>/` (live, also under global) | `<project>/.pi/project/runs/<id>/` (run is project-scoped, not team-scoped) |
| `<team>/outbox/<runId>.json` | `<project>/.pi/project/outbox/<runId>.md` |
| `projectSlug(cwd)` | DELETED — use `ctx.cwd` directly |

Code changes needed in `agent-teams/index.ts`:
- Drop the `COMPANY` constant entirely.
- `ensureProjectDomainMap(cwd)` → write to `<cwd>/.pi/project/domain-map.md`.
- `delegate()` path builders → root every run/outbox/assignment path at `<cwd>/.pi/project/`.
- `loadRegistry()` → walk `~/.pi/agent/teams/` for globals, then walk `<cwd>/.pi/teams/` for overrides, merge (project wins).
- Migration script: one-shot mover that reads existing `~/.pi/agent/agent-teams/company/projects/<slug>/` dirs and copies them into each matching project's `.pi/project/` (slug → cwd lookup table required, or interactive prompt per slug).

## File-by-file purpose

### Team list (filesystem-scanned)

There is no registry file. The orchestrator skill's code scans `~/.pi/agent/teams/*/team.yaml` at load. Each manifest's `name`, `mission`, and version come from the YAML itself. The scan output is built in memory and injected into the orchestrator's system prompt as the team list. Creating a team = writing its dir; deleting = removing its dir. Atomic, no separate index to keep in sync.

The Orchestrator's context grows by one line per team. A hundred teams costs roughly one hundred lines of system prompt — flat scaling.

### `team.yaml`

The manifest a Team Lead loads to know what it is. Frontmatter-style but full YAML so it can hold structured nested fields.

```yaml
name: <team-name>
version: 0.1.0
mission: <one-line mission>
owner-files:
  - <glob-1>
  - <glob-2>
lead:
  prompt: ./agents/lead/system-prompt.md
  model: <selected-at-creation>     # extension UI picks from Pi's available models
  thinking: <user-set>
  max_turns: 40
  tools: [read, grep, find, ls, write_plan, write_assignment, write_retro, deliver]
  knowledge:
    skills: [domain-map.md, conventions.md, lessons.md, glossary.md]
    # essentials.md is auto-appended to every agent's system prompt — not listed here
members:
  - role: <role-a>
    prompt: ./agents/<role-a>/system-prompt.md
    model: <selected-at-creation>
    thinking: <user-set>
    tools: [read, grep, edit, message_lead, deliver_result]
    knowledge:
      skills: [domain-map.md, glossary.md]
    isolation: none
  - role: <role-b>
    prompt: ./agents/<role-b>/system-prompt.md
    model: <selected-at-creation>
    thinking: <user-set>
    tools: [read, grep, message_lead, deliver_result]
    knowledge:
      skills: [conventions.md]
```

Model and thinking fields are placeholders here. At team creation time the Hiring assembler prompts the user (via extension UI) to pick from the Pi coding agent's available models for each agent. Resulting selection is written into `team.yaml`. No model IDs are hardcoded anywhere in the design docs.

Models are also editable after creation. A dedicated config extension command (e.g. `team-config <team-name>`) reopens the same picker and rewrites `model:` / `thinking:` fields in `team.yaml`. Restart-free: Pi reads `team.yaml` on each Lead spawn, so a model change takes effect on the next run.

### `agents/<role>/system-prompt.md`

The system-prompt body for that agent. Contains the role definition and the protocol contract — deliberately does not contain domain knowledge. Domain knowledge is in `knowledge/` (team-level) or `agents/<role>/notes.md` (agent-level), loaded by reference. Keeps prompts diffable and re-usable across teams.

**Locked.** Written exactly once: by the Hiring Team at team creation (or by the user when bootstrapping). After creation, only the user edits these files. No agent — Hiring or otherwise — modifies a `system-prompt.md` at runtime.

### `agents/<role>/notes.md`

Per-agent self-improvement working doc. Single-writer = that agent (append-only). The agent reads its own `notes.md` as Tier-2 always-on context on each spawn, so a role gets sharper over time as it accumulates pattern observations and pitfall warnings.

This is **separate from the system prompt by design** so the role definition stays clean and immutable while the self-improvement layer is mutable and self-authored.

See [`09-PROMPT-TEMPLATES.md`](../02-runtime/09-PROMPT-TEMPLATES.md) for skeletons.

### `knowledge/`

The team's accumulated memory. Five canonical files plus a `refs/` directory. Loaded in two tiers:

- **`essentials.md`** — **Tier-1, always-on.** ≤200 words. Mission pitch + 3–5 must-know facts (critical invariants, hard rules, terminology that has no synonym). Appended verbatim to every spawned agent's system prompt by the team-lead extension at spawn time. Single source of "hardest-hitting" context for every member of this team.
- **`domain-map.md`** — files/modules the team is responsible for, one line each. Loaded on-demand as a Pi skill.
- **`conventions.md`** — patterns and idioms specific to this team's domain. On-demand skill.
- **`lessons.md`** — durable lessons distilled from retros (append-only until rotated; see [`04-SELF-IMPROVEMENT.md`](../01-system-design/04-SELF-IMPROVEMENT.md)). On-demand skill.
- **`glossary.md`** — domain vocabulary. On-demand skill.
- **`refs/<topic>.md`** — deeper docs, never loaded by default, only fetched when the agent explicitly asks for them.

All five team-level files are written by the **scribe** when the Lead promotes durable findings (see [`03-ROLES.md`](../01-system-design/03-ROLES.md)). Agents never write team-level files directly.

### `runs/<runId>/`

Every dispatch from L1 to L2 creates a fresh run directory. It is the audit trail; nothing in here is needed for future runs except `retro.md`, which gets distilled into `knowledge/lessons.md`.

### `outbox/`

Finished result envelopes, read by the spawning parent on Lead exit. The Lead writes `outbox/<runId>.md` directly (single-writer = Lead) just before exiting. The Orchestrator reads it once the spawn closes.

No `inbox/` directory. Briefings ride the spawn call itself — the Orchestrator spawns the Lead process with the briefing as the initial prompt; the Lead spawns each Member with that member's assignment as its initial prompt. Same pattern at both layers. The on-disk record for a briefing lives in `runs/<runId>/task.md` (Orchestrator → Lead) and `runs/<runId>/assignments/<role>.md` (Lead → Member).

### `state/active-members.json`

Updated by the Lead each time it spawns or reaps a member. Used to detect orphans on Lead restart.

## Why this layout

- **One team per directory.** Easy to copy, share, delete, version-control.
- **Global / project split.** Team definitions are reusable across projects (global). Project knowledge and run artifacts live with the project (per-project). Neither tree contaminates the other.
- **User owns git policy.** The system writes files; the user decides what gets committed. No magic gitignores, no hooks.
- **Knowledge separated from prompts.** Prompts describe role; knowledge describes domain. Either can change without touching the other.
- **Runs are project-scoped, not team-scoped.** A retro from `<project>/.pi/project/runs/<id>/retro.md` describes what that team did IN THIS REPO — directly useful for the next dev who clones it.
- **Runs are disposable in principle.** Durable learning gets distilled into `knowledge/` (project or team). Raw run dirs can be pruned on a schedule.
- **No cross-team paths.** A member cannot accidentally read another team's knowledge — there is no convention path that crosses team boundaries.
- **Plain text and JSON.** Anything goes wrong, you `cat` the file.
