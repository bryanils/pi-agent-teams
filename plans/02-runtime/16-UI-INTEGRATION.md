# 16 — Pi UI Integration

Live progress display inside the Pi coding agent UI while a team runs. Built on the existing Pi extension UI API (`ctx.ui.*`) plus a filesystem watcher on `<ctx.cwd>/.pi/project/runs/<runId>/` (per-project) and `~/.pi/agent/presence/` (global). No new Pi primitive needed.

## Pi UI primitives the team-orchestrator skill uses

| Pi UI call | Purpose | Where used |
|------------|---------|------------|
| `ctx.ui.setStatus(key, text)` | One-line footer entry; clear with `undefined` | Active team count, current run's worker tally |
| `ctx.ui.setWidget(key, lines, placement)` | Multi-line block above/below editor | Teams dashboard: in-flight runs, workers, status, scope claims |
| `ctx.ui.notify(text, "info"\|"warning"\|"error")` | Non-blocking toast | Spawn start/end, worker delivery, scope violations, gate prompts |
| `ctx.ui.setTitle(text)` | Window/tab title | Current dispatch summary |
| `ctx.ui.confirm(text)` | Modal yes/no | Human approval gates (`team.overwrite`, `bash.grant`, etc.) |
| `ctx.ui.custom(...)` | Full TUI component | Model picker at team creation; gate-decision dialog |
| Tool `onUpdate({content})` | Streams text into running tool's result block | Per-step progress while a `spawn_team_lead` tool is running |

`setWidget` is the load-bearing primitive. `hud.ts` and `session-viewer` in the live setup both use it for persistent panels — we use the same pattern for a teams dashboard.

## What the dashboard widget shows

Widget key: `teams-dashboard`. Placement: `aboveEditor`. Refresh cadence: every filesystem change under `~/.pi/agent/presence/claims/` (global), every `<ctx.cwd>/.pi/project/runs/<id>/status.md` mtime change (per-project), and every per-project outbox arrival.

```
┌─ teams ────────────────────────────────────────────────────────┐
│ <team-name>   run <runId>   3m12s   [lead] writing assignments │
│   ├─ <role-a>  in-progress  scope=src/<area>/**                │
│   ├─ <role-b>  done         confidence=PERFECT                 │
│   └─ <role-c>  claimed                                         │
│                                                                │
│ <other-team>  run <runId>   queued                             │
└────────────────────────────────────────────────────────────────┘
```

Lines are computed by reading:

- `~/.pi/agent/presence/claims/*.json` — global; in-flight team + worker + scope, across ALL projects.
- `<ctx.cwd>/.pi/project/runs/<runId>/status.md` — per-project; each worker's last state (`claimed | in-progress | done | failed`). Written by the team-lead extension (code, not LLM) on each spawn/reap.
- `<ctx.cwd>/.pi/project/outbox/<runId>.md` — per-project; once a run delivers, the widget collapses that team's lines and shows the final confidence grade.

## What the status footer shows

| Key | Text shape |
|-----|-----------|
| `teams.active` | `teams: 2 running, 1 queued` |
| `teams.workers` | `workers: 5 in-flight` |
| `teams.scope_violations` | (only when >0) `⚠ scope violations: 2` |

Status footer entries cleared when the count drops to zero.

## Notifications

Fired by the team-orchestrator skill on filesystem events:

| Event | Notification | Level |
|-------|--------------|-------|
| Lead spawn | `[<team>] dispatched, run <runId>` | info |
| Worker spawn | `[<team>] spawned <role>` | info |
| Worker delivery | `[<team>/<role>] <confidence>` | info on PERFECT/VERIFIED, warning on PARTIAL, error on FAILED |
| Scope violation | `[<team>/<role>] write rejected: <path>` | warning |
| Damage rule trigger | `[<team>/<role>] paused on damage rule <name>` | warning + confirm dialog |
| Run delivery | `[<team>] run <runId> delivered: <summary>` | info |
| Token budget warning | `[<team>] approaching budget (90%)` | warning |
| Token budget exceeded | `[<team>] aborted: token budget` | error |

## Approval gates via `ctx.ui.confirm` / `ctx.ui.custom`

Damage-rule `ask: true` patterns, `team.overwrite`, `schema.evolve`, `bash.grant`, `scope.broad`, `team.cross_repo`, `runtime.destructive` (see `05-HIRING-TEAM.md`) all pause the run and emit a confirm dialog. The Lead's run sits in `state/paused/<runId>.md` until the dialog returns.

Custom panel via `ctx.ui.custom` is used for richer gates:

- **Model picker at team creation.** Hiring assembler emits a `payload: pick-models` request; orchestrator skill renders a per-agent picker over Pi's available models; user selections are written back into the new `team.yaml`.
- **Schema-evolve diff viewer.** Shows the proposed schema diff with accept/reject.

## Tool-level streaming with `onUpdate` (FIXES the current "Working..." blackout)

**Problem this solves.** The current live extension at `/home/bryan/.pi/agent/extensions/agent-teams/index.ts` spawns the Lead with `execFile("pi", args)` and `await`s the full child. It calls `onUpdate` exactly **once** before the spawn (`"Delegating to <team>/<agent>..."`), then nothing for the entire run. From the user's chat, all that's visible is a generic spinner for ~15 minutes. There is no indication of which agents are running, which assignments are in flight, or whether anything is happening at all.

**Fix.** Spawn Pi with a streaming mode (`--mode json` or `--mode rpc`) and read child stdout line by line as it arrives, parsing each JSONL event and forwarding to the parent's `onUpdate` callback:

```ts
import { spawn } from "node:child_process";
import readline from "node:readline";

async function runPiStreaming(args: string[], onUpdate: (u: { content: [{ type: "text"; text: string }] }) => void): Promise<string> {
  const child = spawn("pi", ["--mode", "json", ...args], { stdio: ["pipe", "pipe", "inherit"] });
  let finalOutput = "";
  const rl = readline.createInterface({ input: child.stdout });
  rl.on("line", (line) => {
    if (!line.trim()) return;
    let evt: any;
    try { evt = JSON.parse(line); } catch { return; }
    switch (evt.kind) {
      case "agent_start":   onUpdate({ content: [{ type: "text", text: `▶ ${evt.role} started`         }] }); break;
      case "tool_call":     onUpdate({ content: [{ type: "text", text: `  · ${evt.role} → ${evt.tool}` }] }); break;
      case "tool_result":   if (evt.tool === "spawn_worker") onUpdate({ content: [{ type: "text", text: `  ↳ spawned ${evt.params?.role}` }] }); break;
      case "turn_end":      if (evt.usage) onUpdate({ content: [{ type: "text", text: `  ⋯ turn ${evt.turn}: ${evt.usage.total_tokens}t` }] }); break;
      case "agent_end":     onUpdate({ content: [{ type: "text", text: `■ ${evt.role} done (${evt.confidence ?? "?"})` }] }); break;
      case "assistant_message": finalOutput += evt.delta ?? ""; break;
    }
  });
  await new Promise<void>((resolve, reject) =>
    child.on("exit", (code) => code === 0 ? resolve() : reject(new Error(`pi exited ${code}`)))
  );
  return finalOutput.trim();
}
```

While the long-running `spawn_team_lead` tool is alive, the chat-side tool block updates in real time on every event. The exact event names (`agent_start`, `tool_call`, `turn_end`, etc.) must be verified against the current Pi `--mode json` event protocol — treat the switch above as the contract; align field names to whatever Pi emits today (see `_pi-primitives-reference.md` for the verified event list).

In parallel with the streaming output, the **dashboard widget** (described above) is updated by the filesystem watcher whenever a claim file or `status.md` changes. The two surfaces complement each other: streaming text in the chat block, persistent dashboard above the editor.

## Implementation sketch

```ts
// team-orchestrator skill (or extension), session_start handler
pi.on("session_start", async (_event, ctx) => {
  if (!await teamsExist()) return;
  ctx.ui.setStatus("teams.active", "teams: idle");
  ctx.ui.setWidget("teams-dashboard", ["(no active runs)"], "aboveEditor");

  // Watch presence + runs + outbox dirs
  const watcher = watchPresence();
  watcher.on("change", async () => {
    const snapshot = await readPresenceSnapshot();
    ctx.ui.setStatus("teams.active",
      `teams: ${snapshot.running} running, ${snapshot.queued} queued`);
    ctx.ui.setStatus("teams.workers",
      snapshot.workers > 0 ? `workers: ${snapshot.workers} in-flight` : undefined);
    ctx.ui.setStatus("teams.scope_violations",
      snapshot.violations > 0 ? `⚠ scope violations: ${snapshot.violations}` : undefined);
    ctx.ui.setWidget("teams-dashboard", renderDashboard(snapshot), "aboveEditor");
  });
});
```

The watcher is a single `fs.watch` (or `chokidar`) tree-watch rooted at:
- `~/.pi/agent/presence/` — global presence claims (cross-project concurrency)
- `<ctx.cwd>/.pi/project/runs/*/status.md` — per-project run state (see [`../01-system-design/01-FILE-STRUCTURE.md`](../01-system-design/01-FILE-STRUCTURE.md))

All UI state derives from the filesystem — same source of truth as everything else in the design. No in-memory state to lose on crash. The dashboard only shows runs for the CURRENT project (whatever Pi was launched in); presence claims may reveal another project's spawn holds a scope you also want, but the dashboard does not show that other run's contents.

## Roster + drill-down (focus on one agent)

Two views, both inside the same Pi UI:

### View 1 — Roster (`teams-dashboard` widget, always visible)

Multi-line `setWidget` above the editor. Shows EVERY in-flight agent across EVERY team in one block. Lines are clickable/selectable; pressing Enter on a row opens View 2 for that agent.

```
┌─ teams ─────────────────────────────────────────────────────────────────┐
│ ▼ <team-a>   run 7c3f   3m12s   [lead] writing assignments              │
│     <role-a>  in-progress  3 tool-calls  scope=src/<area>/**            │
│   ▸ <role-b>  in-progress  7 tool-calls  scope=src/<other>/**     ← sel │
│     <role-c>  claimed                                                   │
│ ▶ <team-b>   run 9a01   queued                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

Each agent line carries: role · state · tool-call count · scope.write summary · last event timestamp · current confidence (if delivered).

State source: `~/.pi/agent/presence/claims/*.json` (global) + `<ctx.cwd>/.pi/project/runs/<runId>/status.md` (per-project). The roster shows only this project's runs; presence claims surface cross-project scope holders as advisory entries only.

### View 2 — Drill-down detail panel (focused agent)

When the user selects an agent in the roster, a detail panel opens (via `ctx.ui.custom(...)` for a TUI panel, or `ctx.ui.setWidget` below the editor for a persistent secondary block). Pulls live data from Pi's normal session store via the per-run `session-refs/<role>.json` pointer written by the spawned agent at `session_start`.

```
┌─ <team-a> / <role-b> ───── run 7c3f ─── live ─────────────────────────────┐
│ assignment: runs/7c3f/assignments/<role-b>.md                             │
│ scope.write: src/<other>/**                                               │
│ scope.read:  src/<other>/**, src/<shared>/lib/**                          │
│ tokens: 4,218   turns: 7   wall: 2m08s                                    │
│                                                                           │
│ recent activity:                                                          │
│   14:31:02  tool_call    read('src/<other>/foo.ts')                       │
│   14:31:04  tool_result  (file content 1.2k)                              │
│   14:31:09  tool_call    edit('src/<other>/foo.ts')                       │
│   14:31:09  scope_check  OK                                               │
│   14:31:12  tool_result  edit success                                     │
│   14:31:13  assistant    "Now adding the test..."                         │
│                                                                           │
│ [q close] [t open full transcript] [a abort agent] [m message_lead]       │
└───────────────────────────────────────────────────────────────────────────┘
```

Detail panel data sources (all per-project, rooted at `<ctx.cwd>/.pi/project/`):
- Static fields: `runs/<runId>/assignments/<role>.md` frontmatter (scope, role, assignment_id).
- Live activity: read/tail the Pi session JSONL pointed to by `runs/<runId>/session-refs/<role>.json`. Parsed line by line; rendered newest-on-bottom.
- Counts: rolling sum of events seen (no separate stats file).

The `t` action launches the existing `session-viewer` extension (which already runs a local web server with rich per-session UI). The selected row carries the Pi session file path from `session-refs/<role>.json`, so the viewer can deep-link/filter without us reimplementing transcript browsing. The roster widget stays in-TUI for at-a-glance; the deep dive opens in the browser.

### Roster ↔ detail wiring

Single keyboard model: the orchestrator skill registers a small key handler via `pi.registerKeyboardAction` (or whatever Pi's current keybinding API exposes — verify locally) that:

- Arrow keys move selection in the roster widget.
- `Enter` opens detail panel for selected row.
- `t` opens session-viewer for selected row.
- `a` writes `runs/<runId>/abort.flag` for selected row (worker-level abort).
- `Esc` closes detail, returns to roster.

The roster widget re-renders on each filesystem change. The detail panel re-renders when the selected agent's Pi session JSONL changes.

## What this does NOT do (out of scope for MVP)

- No graphical scope diff (CLI `pi-teams watch` is enough).
- No live cost dashboard (post-MVP; see `13-OPERATIONS.md` §7).
- No mobile / web client of its own (the existing `session-viewer` extension already runs a web server for per-session deep dives; we link out to it from the detail panel rather than reimplement).

## Verify against current Pi UI API before coding

The exact shape of `ctx.ui.setWidget`, `setStatus`, `confirm`, and `custom` should be verified against the version of `@earendil-works/pi-coding-agent` installed locally (the live setup already uses `setStatus`, `setWidget`, `notify`, `setEditorText`, `setTitle`, `setFooter`, and `custom`). Treat this doc as the integration contract; ship the wrapper layer behind a small adapter so a Pi UI API change can be patched in one file.

Sources:
- [pi/packages/coding-agent/docs/extensions.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)
- [Pi Coding Agent docs](https://pi.dev/docs/latest/extensions)
