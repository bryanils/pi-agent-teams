# 01 — File Structure

All team state lives on the local filesystem. Files are the source of truth; an agent that crashes mid-run can be resumed by a fresh agent reading the same directory. No daemon, no database.

## Root locations

| Path | Scope | Purpose |
|------|-------|---------|
| `~/.pi/agent/teams/` | Global | Teams available to every Pi project on this machine |
| `<project>/.pi/teams/` | Project | Teams specific to this codebase; override globals of the same name |

The project location wins over global on name collision, matching Pi's standard discovery rule for extensions and skills.

## Full tree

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
    ├── knowledge/                 # team-level shared docs              [scribe writes]
    │   ├── domain-map.md          # files/modules this team owns
    │   ├── conventions.md         # team-specific coding patterns
    │   ├── lessons.md             # accumulated retro-derived lessons (append-only)
    │   ├── glossary.md            # domain vocabulary
    │   └── refs/                  # large reference docs loaded only on demand
    │       └── <topic>.md
    # no inbox/. Briefings ride the spawn call (orchestrator spawns Lead with
    # the briefing as the spawn prompt). Same pattern Lead → Member.
    ├── outbox/                    # finished results, read by the spawning parent on Lead exit
    │   └── <runId>.md             # delivery envelope                   [Lead writes]
    ├── runs/<runId>/              # one dir per run
    │   ├── task.md                # envelope from L1
    │   ├── plan.md                # Lead's decomposition                [Lead writes directly]
    │   ├── status.md              # live team task state per member     [team-lead extension writes — code, not Lead LLM]
    │   ├── coord.sock             # intra-team unix socket (code-only)
    │   ├── assignments/
    │   │   └── <role>.md          # brief handed to that member         [Lead writes directly]
    │   ├── messages/              # inter-member and lead-member traffic
    │   │   └── <seq>-<from>-<to>.md
    │   ├── results/
    │   │   └── <role>.md          # member's structured result          [that member writes]
    │   ├── transcripts/           # raw pi session log (machine)
    │   │   └── <role>.jsonl
    │   └── retro.md               # end-of-run retro                    [Lead writes directly]
    └── state/                     # machine state (code-only)
        ├── active-members.json    # currently running spawns
        └── version.json           # team version + last-modified
```

## File-by-file purpose

### Team list (filesystem-scanned)

There is no registry file. The orchestrator skill's code scans `~/.pi/agent/teams/*/team.yaml` at load. Each manifest's `name`, `mission`, and version come from the YAML itself. The scan output is built in memory and injected into the orchestrator's system prompt as the team list. Creating a team = writing its dir; deleting = removing its dir. Atomic, no separate index to keep in sync.

The Orchestrator's context grows by one line per team. A hundred teams costs roughly one hundred lines of system prompt — flat scaling.

### `team.yaml`

The manifest a Team Lead loads to know what it is. Frontmatter-style but full YAML so it can hold structured nested fields.

```yaml
name: vici-onboarding
version: 0.4.2
mission: Manage Vici user and extension provisioning workflows.
owner-files:
  - src/server/vici/**
  - src/types/forms/vici.ts
lead:
  prompt: ./lead.md
  model: anthropic/claude-opus-4-7
  thinking: high
  max_turns: 40
  tools: [read, grep, find, ls, bash]
  knowledge:
    always: [conventions.md, glossary.md]
    on-request: [lessons.md, domain-map.md, refs/*]
members:
  - role: extension-allocator
    prompt: ./members/extension-allocator.md
    model: sonnet
    thinking: medium
    tools: [read, grep, edit]
    knowledge:
      always: [glossary.md]
      on-request: [domain-map.md]
    isolation: none
  - role: schema-validator
    prompt: ./members/schema-validator.md
    model: haiku
    thinking: low
    tools: [read, grep]
    knowledge:
      always: [conventions.md]
```

### `agents/<role>/system-prompt.md`

The system-prompt body for that agent. Contains the role definition and the protocol contract — deliberately does not contain domain knowledge. Domain knowledge is in `knowledge/` (team-level) or `agents/<role>/notes.md` (agent-level), loaded by reference. Keeps prompts diffable and re-usable across teams.

**Locked.** Written exactly once: by the Hiring Team at team creation (or by the user when bootstrapping). After creation, only the user edits these files. No agent — Hiring or otherwise — modifies a `system-prompt.md` at runtime.

### `agents/<role>/notes.md`

Per-agent self-improvement working doc. Single-writer = that agent (append-only). The agent reads its own `notes.md` as Tier-2 always-on context on each spawn, so a role gets sharper over time as it accumulates pattern observations and pitfall warnings.

This is **separate from the system prompt by design** so the role definition stays clean and immutable while the self-improvement layer is mutable and self-authored.

See [`09-PROMPT-TEMPLATES.md`](./09-PROMPT-TEMPLATES.md) for skeletons.

### `knowledge/`

The team's accumulated memory. Four canonical files plus a `refs/` directory:

- **`domain-map.md`** — list of files/modules the team is responsible for, each with one line summarising its role. Auto-extended by the Lead after every run that touches a new file.
- **`conventions.md`** — patterns and idioms specific to this team's domain.
- **`lessons.md`** — durable lessons extracted from retros. Append-only until rotated (see [`04-SELF-IMPROVEMENT.md`](./04-SELF-IMPROVEMENT.md)).
- **`glossary.md`** — domain vocabulary.
- **`refs/<topic>.md`** — deeper docs, never loaded by default, only fetched when the agent explicitly asks for them.

### `runs/<runId>/`

Every dispatch from L1 to L2 creates a fresh run directory. It is the audit trail; nothing in here is needed for future runs except `retro.md`, which gets distilled into `knowledge/lessons.md`.

### `inbox/` and `outbox/`

File-based queues so the system tolerates the parent process being killed mid-run. The Orchestrator drops a request into the team's `inbox/`. The Team Lead picks it up. When done, the Lead drops the result into `outbox/`. The Orchestrator polls `outbox/` for completions. This is intentionally crash-resistant: a queue file is durable until acted on.

### `state/active-members.json`

Updated by the Lead each time it spawns or reaps a member. Used to detect orphans on Lead restart.

## Why this layout

- **One team per directory.** Easy to copy, share, delete, version-control.
- **Knowledge separated from prompts.** Prompts describe role; knowledge describes domain. Either can change without touching the other.
- **Runs are disposable.** All learning is extracted into `knowledge/`; runs are deleted on a schedule.
- **No cross-team paths.** A member cannot accidentally read another team's knowledge — there is no convention path that crosses team boundaries.
- **Plain text and JSON.** Anything goes wrong, you `cat` the file.
