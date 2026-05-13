# 06 — Pi Primitives

Pi deliberately ships **no built-in sub-agent system**. From the official docs:

> Pi maintains minimalist core functionality while supporting extensibility through extensions, skills, prompt templates, and packages — deliberately omitting built-in MCP, sub-agents, or permission dialogs to keep spawning simple.

That's the whole reason this design exists. We build the team system on top of three Pi primitives:

1. **Extensions** — TypeScript modules that register tools and commands, intercept events, and call out to other processes.
2. **RPC mode** — Pi can be spawned as a subprocess that speaks line-delimited JSON-RPC over stdin/stdout.
3. **Skills + prompt templates** — file-based context that gets injected into a Pi session at startup.

This document maps each part of the team design onto these primitives.

## Mapping

| Team concept | Pi primitive | Mechanism |
|--------------|--------------|-----------|
| The Orchestrator (L1) | The user's main interactive Pi session | Loads the **team-orchestrator** skill (`SKILL.md`) on demand |
| Team list | Built at skill load by scanning `~/.pi/agent/teams/*/team.yaml` | Injected into the active session's system prompt by the skill |
| `spawn_team_lead` tool | Custom tool registered by the orchestrator skill | Spawns `pi -p <briefing> ...` with the Lead's system prompt baked in |
| A Team Lead (L2) | A Pi subprocess running in one-shot prompt mode | Spawned by `spawn_team_lead` via `execFile("pi", args)` |
| The Lead's role prompt | Passed via `--system-prompt <text>` (the file's contents are read and inlined) | Read from `agents/lead/system-prompt.md` + `knowledge/essentials.md` appended |
| The Lead's Tier-1 always-on knowledge | `knowledge/essentials.md` appended to `--system-prompt` text | The team-lead extension reads `essentials.md` and concatenates it before spawn |
| The Lead's Tier-2 on-demand knowledge | Loaded via `--skill <path>` per file | Pi places skill names + descriptions in startup context; the model reads full content on demand |
| `spawn_worker` tool (Lead's) | Custom tool registered by the **team-lead** extension | Spawns another `pi` subprocess for the L3 worker, with `--tools <allowlist>` and per-role skills |
| A Worker (L3) | A short-lived Pi subprocess | Lives only until it writes its result file and exits |
| `outbox/` | Plain markdown file on the filesystem | Read once by the spawning parent after the Lead exits |
| Briefings (no `inbox/`) | Spawn prompt itself | The task brief is passed via `-p <prompt>`; team-lead extension also writes `runs/<runId>/task.md` for the audit trail |
| `messages/` | Plain markdown files | Mailbox per run-dir, atomic-rename for safety |
| `load_knowledge` (Lead) | Built-in Pi skill loading | The model invokes a skill by name; full text is read into context |
| Per-worker tool allowlist | `pi --no-builtin-tools` + extension registers wrappers + `--tools <wrapper csv>` | Built-ins disabled; only extension-registered wrappers exist. See [`10-SCOPE-ENFORCEMENT.md`](../02-runtime/10-SCOPE-ENFORCEMENT.md) |
| Per-worker isolation | `--no-context-files --no-extensions --no-skills --no-prompt-templates` plus explicit `--skill <path>` for that role's local skills | Each spawn loads only what the team-lead extension hands it |
| Per-worker path scope | Wrapper tools in `team-member` extension | Every wrapper rejects paths outside `assignment.scope.{read,write}` via picomatch; layered with worktree isolation + post-run diff validation |
| Isolation: worktree (opt-in) | `git worktree add` from the spawn tool before launching | Opt-in per role in `team.yaml`; required for `requires_bash: true`. Default: none — Layer 3 + 5 protect routine writers |

Nothing here requires forking Pi. Everything is composed of the public surface area.

## The three extensions you actually need to write

```
~/.pi/agent/extensions/
├── team-orchestrator/        # loaded by the main user session (L1)
│   ├── package.json
│   ├── src/
│   │   ├── index.ts
│   │   ├── registry.ts       # scan ~/.pi/agent/teams/*/team.yaml at load
│   │   ├── dispatch.ts       # spawn a Lead RPC subprocess
│   │   └── poll.ts           # watch outbox/
│   └── README.md
├── team-lead/                # loaded by every Lead subprocess
│   ├── package.json
│   ├── src/
│   │   ├── index.ts
│   │   ├── spawn-member.ts   # spawn an L3 RPC subprocess
│   │   ├── knowledge.ts      # load_knowledge, forget_knowledge
│   │   ├── plan.ts           # write_plan, write_retro
│   │   ├── mailbox.ts        # message_member
│   │   └── deliver.ts        # write outbox/
│   └── README.md
└── team-member/              # loaded by every Member subprocess
    ├── package.json
    ├── src/
    │   ├── index.ts
    │   ├── deliver.ts        # deliver_result, write results/
    │   └── mailbox.ts        # message_lead
    └── README.md
```

Three extensions, one per layer. They are loaded into the appropriate Pi process at spawn time via `-e <extension-dir>`. The team's role-specific behaviour is in the `agents/<role>/system-prompt.md` files (Pi system prompts) and `knowledge/*.md` files (Pi skills), not in the extension code. The extensions are **role-agnostic**; they implement the layer's contract and nothing else.

Note that the team-orchestrator may be implemented as a **skill** (`~/.pi/agent/skills/orchestrator/SKILL.md`) rather than an extension, since L1 lives inside the user's main Pi session rather than spawning a dedicated process. The skill registers the orchestrator's tools (`list_teams`, `spawn_team_lead`, `await_team`, `request_new_team`) while loaded. The reference live setup at `/home/bryan/.pi/agent/` uses an extension form (`extensions/agent-teams/`) that combines orchestration with a skill — either packaging works.

## The spawn call, end to end

When the Orchestrator calls `spawn_team_lead('<team-name>', briefing)`:

```ts
// inside team-orchestrator skill/extension
import { execFile } from "node:child_process";
import { readFile } from "node:fs/promises";
import path from "node:path";

const runId = newRunId();
const team = registry.lookup("<team-name>");
const teamDir = team.dir;
const teamYaml = team.yaml;

// Compose the Lead's system prompt: role definition + always-on essentials.
const systemPromptText = [
  await readFile(path.join(teamDir, "agents/lead/system-prompt.md"), "utf8"),
  "",
  "# Team essentials (Tier-1, always-on)",
  await readFile(path.join(teamDir, "knowledge/essentials.md"), "utf8"),
].join("\n");

// Persist the task brief for the audit trail (Lead can also re-read it).
await fs.mkdir(path.join(teamDir, "runs", runId), { recursive: true });
await fs.writeFile(path.join(teamDir, "runs", runId, "task.md"), briefing);

const leadArgs = [
  "-p", briefing,                              // initial prompt = the brief itself
  "--no-context-files",                        // isolation: no global CLAUDE.md / SYSTEM.md
  "--no-extensions",                           // no auto-loaded extensions
  "--no-skills",                               // no auto-loaded skills
  "--no-prompt-templates",                     // no auto-loaded templates
  "--no-builtin-tools",                        // disable Pi's read/edit/bash etc.
  "-e", path.join(extensionsDir, "team-lead"), // load only the team-lead extension
  "--system-prompt", systemPromptText,
  "--tools", teamYaml.lead.tools.join(","),    // wrapper tool names registered by team-lead ext
  ...onDemandSkills(teamDir, teamYaml.lead.knowledge.skills)
       .flatMap(s => ["--skill", s]),
];
if (teamYaml.lead.model) leadArgs.push("--model", teamYaml.lead.model);
if (teamYaml.lead.thinking) leadArgs.push("--thinking", teamYaml.lead.thinking);

const stdout = await new Promise<string>((resolve, reject) =>
  execFile("pi", leadArgs, { cwd: projectRoot, timeout: 15 * 60 * 1000 }, (err, out, _err) =>
    err ? reject(err) : resolve(out)
  )
);

// Lead writes outbox/<runId>.md on exit. Orchestrator reads it directly.
const outbox = await readFile(path.join(teamDir, "outbox", `${runId}.md`), "utf8");
return outbox;
```

This is the entire spawn primitive: render the system prompt (role + essentials), launch a Pi subprocess with the briefing as its initial prompt, model, tool allowlist, and on-demand skills, then read the Lead's project-local `outbox/<runId>.md` once the process exits. Do not pass a custom `--session-dir`; spawned agents use Pi's normal session store and write a lightweight session-ref into the run dir at startup.

The Team Lead's `spawn_worker` tool does the same thing one layer down, with the worker's `agents/<role>/system-prompt.md` plus `essentials.md` as the system prompt, the assignment file path as the prompt argument, and a tighter `--tools` allowlist.

This pattern is **identical to the live setup** at `/home/bryan/.pi/agent/extensions/agent-teams/index.ts`, modulo the file-naming convention (live uses `SYSTEM.md` + `RUNTIME.json` + `MODEL.md`; the cleaner design here uses `agents/<role>/system-prompt.md` + `agents/<role>/notes.md` + `team.yaml`).

## Knowledge injection at startup

Two-tier injection:

### Tier-1 — always-on (`essentials.md` only)

Pi's `--system-prompt <text>` flag inlines text into the spawned agent's system prompt. The team-lead extension reads `knowledge/essentials.md` and appends it to the role's `system-prompt.md` before spawning. This puts the team's hardest-hitting context in every agent's startup window unconditionally.

`essentials.md` is capped at ≤200 words — the always-on budget is paid by every spawn forever, so keep it tight.

### Tier-2 — on-demand (everything else)

Pi's skill system is **progressive disclosure**: at session startup, only the skill's `name` and `description` (from frontmatter) appear in context. The model invokes a skill by name when it judges the topic relevant; only then is the full file content read into context.

```bash
pi -p "<briefing>" \
  --skill ~/.pi/agent/teams/<team-name>/knowledge/glossary.md \
  --skill ~/.pi/agent/teams/<team-name>/knowledge/conventions.md
```

Every knowledge file passed via `--skill` needs frontmatter:

```markdown
---
name: <team-name>-glossary
description: Domain vocabulary for the <team-name> team. Load when an unfamiliar term appears.
---

<content>
```

Per-agent `notes.md` files use the same mechanism (loaded as a skill scoped to that agent's directory). The model reads its own notes only when it judges them relevant.

This means **the skill system is not a replacement for `essentials.md`**. Skill content is not always-on. If a fact must be in every spawn unconditionally, put it in `essentials.md`. If it is only sometimes needed, ship it as a skill.

## Sessions and run isolation

Do **not** duplicate Pi sessions into `.pi/project`. Spawned agents use Pi's normal session store (`~/.pi/agent/sessions/...`). At `session_start`, the scoped team extension records a small pointer at `<project>/.pi/project/runs/<runId>/session-refs/<role>.json` with `sessionFile`, `cwd`, team, role, and run id. UI and session-viewer use that pointer to deep-link into the real Pi session data.

For the L1 Orchestrator, you do not spawn a new Pi process — the orchestrator runs as a skill loaded into the user's existing main Pi session.

## Models per layer

Models are **never hardcoded in design docs**. At team creation, the Hiring assembler prompts the user (via extension UI) to pick one of Pi's available models for each agent role and writes the selection into `team.yaml`. Post-creation, a `team-config <team-name>` command reopens the picker; changes take effect on the next Lead spawn.

Default heuristic (used by the picker UI as a hint, never as a hard rule):

- L1 Orchestrator (skill in main Pi) — runs on whatever model the user's main Pi session is using; the skill does not pin a model.
- L2 Team Lead — largest available reasoning model. Planning and assignment-writing benefit most from the upgrade.
- L3 worker — medium tier. Tightly scoped work; doesn't need the flagship.
- L3 scribe — smallest tier. Dumb writes.
- L3 verifier — smallest tier. Per-turn pattern matching.

The Hiring Team's spec-writer should probably match the L2 tier because spec-writing is the team's most consequential output.

## Pi primitive verification gate (do this before any MVP code)

Before building, verify these Pi behaviours against the current extension API. The earlier draft of this doc made assumptions that turned out wrong:

1. **`--system-prompt <text>` accepts a long string and uses it as the spawn's system prompt.** (Verified via `/home/bryan/.pi/agent/extensions/agent-teams/index.ts` line 113.)
2. **`--no-builtin-tools` disables Pi's native read/edit/bash AND lets `--tools <wrapper-names>` re-enable extension-registered wrappers.** Earlier wording around `--no-tools` was wrong — confirm the exact flag name. The live extension uses `--no-builtin-tools` plus a `--tools <csv>` allowlist of extension wrapper names.
3. **`--no-context-files --no-extensions --no-skills --no-prompt-templates` give clean isolation per spawn.** No global SYSTEM.md / CLAUDE.md leak in.
4. **`--skill <path>` puts skill name + description in startup context, with full text loaded on demand by the model.** (Standard Pi skill behaviour. Do not assume always-on text injection.)
5. **Normal Pi session persistence works in `--print` spawned agents.** Confirm `ctx.sessionManager.getSessionFile()` is present in the scoped extension's `session_start` and that session-viewer can scan/open the referenced JSONL.
6. **Custom mutating tools should use Pi's `withFileMutationQueue()`** (or an equivalent per-file lock) — a single assistant turn can emit parallel tool calls against the same file.

If any of these diverge from current Pi behaviour, fix the design before writing wrappers.

## Things Pi already does that you should not duplicate

- **Tool definitions for read/grep/edit/etc.** Wrap them via extension wrappers; do not reimplement.
- **Session JSONL.** Pi writes it in its normal session store; consume it through `session-refs/<role>.json`, do not copy it.
- **Auto-discovery of skills.** As long as your knowledge files have valid skill frontmatter, Pi loads them via `--skill <path>`.

Lean on what Pi gives you; the team-system extensions should be small.
