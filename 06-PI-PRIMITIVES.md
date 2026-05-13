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
| The Orchestrator (L1) | The user's main interactive Pi session | Loads the **team-orchestrator** extension |
| Team list | Built at skill load by scanning `~/.pi/agent/teams/*/team.yaml` | Mounted as Tier-2 system prompt via `getSystemPrompt` augmentation |
| `dispatch_team` tool | Custom tool registered by the orchestrator extension | Internally spawns `pi --mode rpc` with the Lead's prompt |
| A Team Lead (L2) | A Pi subprocess running in RPC mode | Spawned by the orchestrator's `dispatch_team` tool |
| The Lead's role prompt | Loaded via `--prompt-template <path>` or composed into a system prompt skill | One of the team's `lead.md` |
| The Lead's always-on knowledge | Loaded via `--skill <path>` repeated for each file | Pi expands skill content into system prompt at startup |
| `spawn_member` tool (Lead's) | Custom tool registered by the **team-lead** extension | Spawns another `pi --mode rpc` for the L3, with `--tools <allowlist>` and per-role skill files |
| A Member (L3) | A short-lived Pi RPC subprocess | Lives only until it writes its result file |
| `inbox/` / `outbox/` | Plain JSON files on the filesystem | Polled by parent extensions on a short interval |
| `messages/` | Plain JSON files | Mailbox per run-dir, atomic-rename for safety |
| `load_knowledge` (Lead) | Custom tool that injects file content as a synthetic user message | Implemented by appending to the Lead's session messages |
| `forget_knowledge` (Lead) | Splices an earlier synthetic message out of the message history | Uses the `context` event hook to rebuild messages before next LLM call |
| Per-member tool allowlist | `pi --mode rpc --no-tools` + extension registers wrappers | Built-ins disabled; only extension-registered tools exist for that process. See [`10-SCOPE-ENFORCEMENT.md`](./10-SCOPE-ENFORCEMENT.md) |
| Per-member path scope | Wrapper tools in `team-member` extension | Every wrapper rejects paths outside `assignment.scope.{read,write}` via picomatch; layered with worktree isolation + post-run diff validation |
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

Three extensions, one per layer. They are loaded into the appropriate Pi process at spawn time via `-e`. The team's role-specific behaviour is in the `lead.md` / `members/*.md` files (Pi prompt templates and skills), not in the extension code. The extensions are **role-agnostic**; they implement the layer's contract and nothing else.

## The spawn call, end to end

When the Orchestrator calls `dispatch_team('vici-onboarding', task)`:

```ts
// inside team-orchestrator extension
import { spawn } from "node:child_process";

const runId = newRunId();
const teamDir = registry.lookup("vici-onboarding").dir;
const inboxPath = path.join(teamDir, "inbox", `${runId}.json`);
await fs.writeFile(inboxPath, JSON.stringify(task));

const leadArgs = [
  "--mode", "rpc",
  "--no-session",
  "--cwd", projectRoot,
  "-e", path.join(extensionsDir, "team-lead"),
  "--prompt-template", path.join(teamDir, "lead.md"),
  ...alwaysOnKnowledge(teamDir).flatMap(k => ["--skill", k]),
  "--model", team.yaml.lead.model,
  "--thinking", team.yaml.lead.thinking,
  "--tools", team.yaml.lead.tools.join(","),
];

const lead = spawn("pi", leadArgs, { stdio: ["pipe", "pipe", "inherit"] });
lead.stdin.write(JSON.stringify({
  type: "prompt",
  message: `New run ${runId}. Read inbox/${runId}.json and proceed.`
}) + "\n");

// orchestrator now polls outbox/<runId>.json
```

This is the entire spawn primitive: write a task file, launch a Pi subprocess with the right prompt, knowledge, model, and tool allowlist, send it one `prompt` message pointing at the task file, then poll for the result.

The Team Lead's `spawn_member` tool does the same thing one layer down, with the member's prompt file, knowledge files, and tighter tool allowlist.

## Knowledge injection at startup

Pi's skill system is the cheapest way to inject Tier-2 (always-on) knowledge. Skills are markdown files with frontmatter; Pi expands their content into the system prompt when they are loaded.

```bash
pi --mode rpc \
  --skill ~/.pi/agent/teams/vici-onboarding/knowledge/glossary.md \
  --skill ~/.pi/agent/teams/vici-onboarding/knowledge/conventions.md
```

Pi will refuse a skill file that lacks frontmatter, so each knowledge file used as a Tier-2 skill needs at least:

```markdown
---
name: vici-glossary
description: Vici domain vocabulary loaded as always-on context for the vici-onboarding team.
---

<content>
```

## Tier-3 (lazy) knowledge via a tool

For Tier-3 knowledge, we don't want it in the startup skills — that would defeat the laziness. Instead the **team-lead** extension registers a `load_knowledge` tool:

```ts
pi.registerTool({
  name: "load_knowledge",
  description: "Load a knowledge file from this team's knowledge/ directory into your context. Use sparingly.",
  parameters: Type.Object({ file: Type.String() }),
  async execute(_id, { file }, _signal, _onUpdate, ctx) {
    const teamDir = process.env.PI_TEAM_DIR;
    const full = path.join(teamDir, "knowledge", file);
    const text = await fs.readFile(full, "utf8");
    return {
      content: [{ type: "text", text }],
      details: { file, bytes: text.length },
    };
  },
});
```

The tool's return value is added to the session as a `tool_result` message, which is exactly the same shape Pi uses for any other tool. The Lead's prompt instructs it to call this tool only when needed and to call a paired `forget_knowledge` tool when done. `forget_knowledge` is harder — see next section.

## `forget_knowledge` via the context event

Pi's extension API includes a `context` event hook that fires before every LLM call, allowing the extension to rewrite the messages array. We use this to splice out forgotten knowledge:

```ts
const forgotten = new Set<string>();

pi.registerTool({
  name: "forget_knowledge",
  description: "Remove a previously-loaded knowledge file from context.",
  parameters: Type.Object({ file: Type.String() }),
  async execute(_id, { file }) {
    forgotten.add(file);
    return { content: [{ type: "text", text: `Marked ${file} for removal.` }] };
  },
});

pi.on("context", async (event, _ctx) => {
  if (forgotten.size === 0) return;
  event.messages = event.messages.filter((m) => {
    if (m.role !== "tool" || m.toolName !== "load_knowledge") return true;
    const file = m.details?.file;
    return !forgotten.has(file);
  });
});
```

This is the most surgical part of the design. It depends on Pi exposing message-rewriting in the `context` event — verify against the current extension API version before relying on it. If the event signature differs, the same effect can be achieved by issuing a `set_messages` RPC call after each `forget_knowledge`.

## Sessions and run isolation

Use `--no-session` for every spawned subprocess. We do not want Pi's automatic session-file management — our `runs/<runId>/transcripts/` is the authoritative record. The Pi session file would be a redundant second copy and would accumulate in `~/.pi/agent/sessions/` forever.

For the L1 Orchestrator, you do want a session, since it runs as a skill loaded into the user's existing main pi session — the orchestrator does not own a new process.

## Models per layer

A reasonable default per [02-CONTEXT-ENGINEERING.md](./02-CONTEXT-ENGINEERING.md):

- L1 Orchestrator (skill) — runs on whatever model the user's main pi session is using; the skill itself does not pin a model. The skill does cross-team planning (which team handles which slice, dependency ordering, briefing), so it benefits from `sonnet` or `opus` with `thinking: medium`. It does not read code, so flagship models are wasted here.
- L2 Team Lead — `opus` with `thinking: high`. Planning and review benefit from the larger model.
- L3 Member — `haiku` or `sonnet` with `thinking: medium`. Members do tightly scoped work and don't need a flagship.

These are defaults; `team.yaml` per role lets you override. The Hiring Team's spec-writer should probably also be `opus` because spec-writing is the team's most consequential output.

## Things Pi already does that you should not duplicate

- **Tool definitions for read/grep/edit/etc.** Just allowlist them.
- **JSONL transcript writing.** Use `--mode json` or `--mode rpc` and store the stream directly into `runs/<runId>/transcripts/`.
- **Auto-discovery of skills.** As long as your team's knowledge files have valid skill frontmatter, Pi finds them via `--skill`.
- **Prompt-template substitution.** `team.yaml` can embed `$1`-style placeholders that Pi expands when a template is invoked.

Lean on what Pi gives you; the team-system extensions should be small.
