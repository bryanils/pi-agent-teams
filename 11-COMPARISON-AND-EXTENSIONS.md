# 11 — Comparison and Extensions

Side-by-side review of this design against IndyDevDan's published Pi patterns (`disler/pi-vs-claude-code`, `disler/the-verifier-agent`, `disler/the-library`), plus full integration sketches for every pattern worth lifting.

This doc patches earlier docs. Where it disagrees with anything in 00–10, this doc wins.

## Source material

The patterns below are extracted from these repos:

- `disler/pi-vs-claude-code` — `.pi/agents/`, `teams.yaml`, `agent-chain.yaml`, `damage-control-rules.yaml`, three orchestration modes (`/sub`, `/team`, `/chain`), `coms` + `coms-net` extensions.
- `disler/the-verifier-agent` — sibling-Verifier observer pattern, unix-socket lifecycle ticks, CONFIDENCE grades, read-only persona, tmux dual-window setup.
- `disler/the-library` — meta-skill catalog for distributing skills/agents/prompts across teams and devices.

URLs at the end.

## Side-by-side

| Topic | This design (00–10) | Dan's pattern | Action |
|------|---------------------|---------------|--------|
| Team layout | Per-team folder w/ `team.yaml` + `knowledge/` + `runs/` | Single `teams.yaml` listing role names + `.md` personas in flat `.pi/agents/` | Keep mine; richer for self-improvement |
| Knowledge | Separate `knowledge/*.md`, tier-2/tier-3, lazy-load | Inlined in persona `.md` prompts | Keep mine; Dan can't lazy-load |
| Self-improvement | Retro → lessons.md → rotation → scribe (cross_team_scan) | Not explicit | Keep mine |
| Three modes | One mode (orchestrator routes to team) | `/sub`, `/team`, `/chain` | **Lift `/chain`**; add as a third dispatch mode |
| IPC | File mailbox (atomic write+rename) | Unix socket `coms` / HTTP `coms-net` | **Lift `coms` as optional fast-path**; files remain durable truth |
| Scope enforcement | Five code layers (process / no-tools / path-glob / opt-worktree / diff) | Declarative `damage-control-rules.yaml` | **Lift damage-rules**; complement, do not replace, code layers |
| Verification | Lead reviews delivery + Layer 5 diff check at run-end | Sibling Verifier Pi tails session.jsonl, mid-run feedback loop, CONFIDENCE grades | **Lift Verifier as optional safety layer**; lift CONFIDENCE grades wholesale |
| Result grades | `success` / `partial` / `failed` | PERFECT / VERIFIED / PARTIAL / FEEDBACK / FAILED | **Lift CONFIDENCE 5-grade** |
| Meta-agent | Hiring Team (5 members) | `pi-pi/` expert group (7 experts: ext, theme, skill, config, tui, prompt, agent) | Different naming, same idea; mine more workflow-explicit |
| Skill/agent distribution | Local files only | `the-library` catalog of refs (github URLs, ssh-key pulls, private-first) | **Optional lift** for shared distribution across machines |
| Justfile orchestration | None | `justfile` as one-command-runs-everything layer | **Optional lift** for ergonomics |

## Lift 1 — `/chain` mode as a third team type

Right now the design has one team type: "Lead decomposes and spawns Members." That works for parallel/branching work. Sequential pipelines (e.g. scout → plan → build → review) become awkward — the Lead has to manage each step manually in its planning prompt.

A chain is declarative. The Lead reads a chain definition, runs steps in order, passes each step's result as the next step's input.

### `chain.yaml` schema (canonical)

```yaml
# <teamDir>/chains/<chain-name>.yaml
name: plan-build-review
description: Plan a change, build it, then independently review.
steps:
  - role: planner
    prompt: |
      Original user request: $ORIGINAL
      Produce a step-by-step implementation plan.
    expected_output_schema: { plan: "string" }

  - role: builder
    prompt: |
      Plan from previous step: $INPUT
      Original request: $ORIGINAL
      Implement the plan.
    expected_output_schema: { files_changed: "string[]", patch_summary: "string" }

  - role: reviewer
    prompt: |
      Original request: $ORIGINAL
      Build output: $INPUT
      Review for correctness and convention adherence. Grade with CONFIDENCE.
    expected_output_schema: { confidence: "string", findings: "object[]" }
```

Two placeholders, matching Dan's convention:

- `$INPUT` — the previous step's full delivered result (JSON-stringified into the prompt).
- `$ORIGINAL` — the original `task.json.body.user_request` from L1.

### Chain semantics

- **Sequential by default.** A chain step starts only after the previous step's `DELIVER`.
- **Branching allowed.** A step may declare `on_fail: <step-name>` to route to a recovery step instead of aborting the chain.
- **Conditional skip.** A step may declare `if: "$INPUT.confidence == 'PERFECT'"` to skip when the previous step is already gold.
- **Parallel groups via lists.** Replace `role:` with `parallel: [<step>, <step>, ...]` — the Lead spawns all in parallel and the next step's `$INPUT` is an array of results.

```yaml
steps:
  - parallel:
      - role: scout-types
        prompt: "Map type usage. Original: $ORIGINAL"
      - role: scout-callers
        prompt: "Map callers. Original: $ORIGINAL"
  - role: planner
    prompt: "Type map: $INPUT[0]. Caller map: $INPUT[1]. Plan a safe refactor."
```

### How the Lead executes a chain

The Lead's extension registers a tool `run_chain(name)`:

```ts
pi.registerTool({
  name: "run_chain",
  parameters: Type.Object({ name: Type.String() }),
  async execute(_id, { name }, _signal, _onUpdate, ctx) {
    const chain = await loadChain(name);                  // reads chains/<name>.yaml
    const original = await readTask();                    // from inbox
    let lastResult: unknown = null;
    for (const step of chain.steps) {
      if (step.if && !evalCondition(step.if, lastResult, original)) continue;
      if ("parallel" in step) {
        const results = await Promise.all(
          step.parallel.map(s => spawnStep(s, lastResult, original)),
        );
        lastResult = results;
      } else {
        try {
          lastResult = await spawnStep(step, lastResult, original);
        } catch (err) {
          if (step.on_fail) {
            lastResult = await runChainFrom(chain, step.on_fail, lastResult, original);
            break;
          }
          throw err;
        }
      }
    }
    return { content: [{ type: "text", text: JSON.stringify(lastResult) }] };
  },
});
```

`spawnStep` is `spawn_member` under the hood — same five enforcement layers apply per step.

### When to use chain vs the existing Lead-decomposed pattern

- **Use a chain** when the work has a fixed, declarative shape that repeats across tasks (plan → build → review is a chain pattern, not a planning decision).
- **Use Lead-decomposition** when the work shape is task-dependent and the Lead's intelligence is what decides decomposition.

Chains compose. A Lead can run a chain, then decompose its result into Members, then run another chain on the assembled output. Chains are a tool, not a replacement.

### Pre-built chain library

Stock chains every team gets for free (drop in `<teamDir>/chains/` at install time, generated by Hiring Team's packager):

- `plan-build-review` — three-step Dan-classic.
- `plan-build` — skip review for low-risk tasks.
- `scout-plan-build-review` — adds an explicit discovery step before planning.
- `plan-review-plan` — produce plan, critique plan, revise plan; for tricky designs.
- `full-review` — scout, plan, build, review, verify, document.

Lead's prompt is told which stock chains exist; can also be told "you may invoke `run_chain('plan-build-review')` when the task fits."

## Lift 2 — Verifier sibling pattern

Layer 5 (post-run diff validation) runs at the end of a run. A Member can spend ten LLM turns going off the rails before Layer 5 notices. A Verifier sibling catches drift mid-run.

### Architecture

```
Member subprocess (Pi --mode rpc)         Verifier subprocess (Pi --mode rpc, --no-tools-except read)
  │                                         │
  ├── reads assignment                      ├── connects to /tmp/pi-verifier/<runId>-<member>.sock
  ├── writes session events to JSONL         ├── tails member's session JSONL
  │                                         ├── on each agent_end event, runs verification
  ├── delivers result                       ├── if FAIL, sends verifier_prompt back via socket
  └── exits                                 ├── if PASS, idles for next turn
                                            └── exits when member exits
```

### Verifier persona (per team)

`<teamDir>/verifiers/<role>.md`

```markdown
---
name: <team>-<role>-verifier
description: Independent verifier for the <role> member.
---

# Role

You are a read-only verifier watching the <role> member. You see its session transcript turn by turn. After each agent_end event you must decide: is the work still on-track for its assignment?

# Hard rules

- You do not edit files.
- You only have `read`, `grep`, `find`, `ls`. No write/edit/bash.
- You return one CONFIDENCE grade and at most one corrective sentence per turn.

# CONFIDENCE grades

- **PERFECT** — work is exactly on-target; nothing to add.
- **VERIFIED** — work is correct, no changes needed.
- **PARTIAL** — partially correct; some detail off but recoverable.
- **FEEDBACK** — work is off-track; corrective feedback needed before next turn.
- **FAILED** — irrecoverable; escalate to Lead, abort member.

# Protocol

Every turn: read the new session events, run read-only verification tools as needed, return:

{
  "confidence": "PERFECT" | "VERIFIED" | "PARTIAL" | "FEEDBACK" | "FAILED",
  "feedback": "<at most one sentence, only if FEEDBACK or PARTIAL>"
}
```

### Feedback loop

When the Verifier emits `FEEDBACK`, the team-lead extension injects a synthetic user message into the Member's session before its next turn:

```
[verifier]: <feedback sentence>
```

The Member sees this on the next turn and can correct course. Max three FEEDBACK rounds; on the fourth, Lead aborts the Member and escalates.

`FAILED` aborts immediately. `PERFECT`/`VERIFIED` are no-ops. `PARTIAL` is logged but does not interrupt — the Lead reads PARTIAL grades during result review.

### Opt-in per role

Like worktree isolation, the Verifier is opt-in. Add to `team.yaml`:

```yaml
members:
  - role: builder
    tools: [read, edit]
    verify: true                # spawn a Verifier sibling
    verifier_role: builder-verifier
```

Routine roles default to `verify: false`. Turn on for:

- Roles that have produced PARTIAL or worse in last 5 runs.
- New roles in their first 10 runs (training period).
- Roles with broad scope that benefit from mid-run drift detection.

### Cost honesty

Two Pi subprocesses per verified Member, double tokens. The Verifier is the second most expensive optional capability after worktrees. Spend it where it pays.

## Lift 3 — CONFIDENCE 5-grade scale

Replace `status: success | partial | failed` with `confidence: PERFECT | VERIFIED | PARTIAL | FEEDBACK | FAILED` everywhere in the message protocol.

### Mapping

| Old | New | Meaning |
|-----|-----|---------|
| `success` | `PERFECT` or `VERIFIED` | Lead picks PERFECT when output matches expected schema exactly; VERIFIED when it satisfies intent but with minor formatting deltas |
| `partial` | `PARTIAL` | Some objectives met, others not |
| (n/a) | `FEEDBACK` | Recoverable issue, needs another turn (Verifier-only, never in DELIVER) |
| `failed` | `FAILED` | Irrecoverable |

### Updates to protocol

`DELIVER.body.status` → `DELIVER.body.confidence`. Same field everywhere it appeared in `07-MESSAGE-PROTOCOL.md`. CONFIDENCE is also the field the scribe (cross_team_scan) groups retros by — PERFECT-rate per role is a learnable signal.

### Why 5 grades

- PERFECT vs VERIFIED distinguishes "passes the schema test" from "actually nailed the intent." Useful for retros: a team with high VERIFIED but low PERFECT is shipping correct work that doesn't fit the requested shape — fix the prompt.
- PARTIAL is action-required-by-Lead. FAILED is action-required-by-user. Distinct semantics, distinct grade.
- FEEDBACK is a Verifier-mid-run grade, never reaches DELIVER. Keeping it in the same enum keeps the vocabulary consistent.

## Lift 4 — `coms` socket layer for fast notification

File polling at 250ms is fine for correctness but adds 100–200ms latency per message hop. For low-latency cases (chain steps with tiny payloads, Verifier ticks), unix sockets cut latency to <5ms.

### Hybrid design: files are truth, sockets are notification

Every message is **still written atomically to a file** — this stays the durability backbone. The socket carries only `{kind: "msg", path: "<path>"}` notifications. A subscriber that misses a socket event recovers by polling on next tick.

```ts
// team-coms extension (extends team-lead and team-member)

import net from "node:net";

const sockPath = `/tmp/pi-team/${teamName}/${runId}.sock`;

// Lead listens
const server = net.createServer((conn) => {
  conn.on("data", (buf) => {
    const msg = JSON.parse(buf.toString());
    if (msg.kind === "msg") {
      handleMessageFile(msg.path);  // reads the file pi-team protocol writes
    }
  });
});
server.listen(sockPath);

// Member writes file + notifies
async function notifyLead(filePath: string) {
  await writeAtomic(filePath, payload);
  const client = net.createConnection(sockPath);
  client.end(JSON.stringify({ kind: "msg", path: filePath }) + "\n");
}
```

### When to use

- **Always-on for chains** — chain step latency adds up fast.
- **Always-on for Verifiers** — mid-run feedback wants to be fast.
- **Optional for Lead↔Member messages** — file polling is fine in normal mode.
- **Never for `inbox/`/`outbox/`** — those are the L1↔L2 boundary; long-lived; file polling is correct.

### Crash recovery still works

On Lead restart, the socket file is rebuilt and a poller scans `runs/<runId>/messages/` for any messages that arrived during the gap. Files are the source of truth; sockets are only an optimisation.

## Lift 5 — `damage-control-rules.yaml` for declarative safety

Dan's format has three sections. Adopt verbatim shape; mount in each team's directory.

```yaml
# <teamDir>/damage-control-rules.yaml
bashToolPatterns:
  - pattern: "rm\\s+-rf\\s+/"
    reason: "Recursive root delete"
    ask: false          # block outright
  - pattern: "git\\s+reset\\s+--hard"
    reason: "Discards uncommitted work"
    ask: true           # require user confirmation
  - pattern: "DROP\\s+(TABLE|DATABASE)"
    reason: "Destructive SQL"
    ask: true

zeroAccessPaths:
  - "**/.env*"
  - "**/*.pem"
  - "**/.ssh/**"
  - "**/secrets.*"
  - "**/*credentials*"

readOnlyPaths:
  - "drizzle/**"          # never edit generated migrations
  - "bun.lock"
  - "package-lock.json"
  - "**/*.generated.ts"

noDeletePaths:
  - "src/**"              # may edit, never delete
  - "CLAUDE.md"
```

### How rules complement code layers

| Code layer | Damage rules section | Relationship |
|------------|----------------------|--------------|
| Layer 2 (no-tools) | bashToolPatterns | If `bash` is in allowlist, wrapper regex-matches command before exec |
| Layer 3 (path scope) | zeroAccessPaths | zeroAccessPaths is an additional default-deny check ANDed onto assignment scope |
| Layer 3 (path scope) | readOnlyPaths | Wrapper rejects writes to these paths regardless of `scope.write` |
| Layer 5 (diff check) | noDeletePaths | Lead's post-run diff rejects any file in noDeletePaths that was deleted |

**Damage rules are an additional default-deny.** They do not widen scope. A team that lists `src/**` in `scope.write` and `src/secrets.ts` in `zeroAccessPaths` still cannot write `src/secrets.ts`. Defense adds; never subtracts.

### Two layers of rules

```
<teamDir>/damage-control-rules.yaml     ← team-specific
~/.pi/agent/teams/_global-damage-control.yaml   ← applies to every team
```

Global wins on conflict where global is more restrictive. Team rules can be stricter than global. Team rules cannot loosen global rules.

### Hiring Team's role

The Hiring Team's packager validates a new team's `damage-control-rules.yaml` against the global file at install time. A team that ships a rules file looser than global is rejected.

## Lift 6 (optional) — `the-library` catalog for sharing

Useful when multiple machines need the same teams. Each machine has a thin local catalog pointing at github/private-repo sources; teams are pulled on demand.

```yaml
# ~/.pi/agent/teams/library.yaml
teams:
  - name: vici-onboarding
    source: https://github.com/<org>/pi-teams/tree/main/vici-onboarding
    ref: v0.4.2
  - name: lms-provisioning
    source: git@github.com:<org>/pi-teams-private.git#lms-provisioning
    ref: main
```

`pi team:install vici-onboarding` (a custom command in the orchestrator extension) clones the source into `~/.pi/agent/teams/<name>/`.

Skip this for a single-machine setup. Add when there is a second machine or a teammate.

## Lift 7 (optional) — Justfile for ergonomics

Single-file entrypoint for everything:

```justfile
# justfile at repo root

# Install hiring team and start orchestrator
init:
    pi -e ~/.pi/agent/extensions/team-orchestrator

# Dispatch a one-shot task
task TASK:
    pi -e ~/.pi/agent/extensions/team-orchestrator -p "{{TASK}}"

# Spawn a team manually for testing
spawn TEAM:
    pi -e ~/.pi/agent/extensions/team-lead --prompt-template ~/.pi/agent/teams/{{TEAM}}/lead.md

# Run scribe (cross_team_scan) tick
archive:
    pi -e ~/.pi/agent/extensions/team-orchestrator -p "/archive"

# Show all teams and their stats
status:
    @ls ~/.pi/agent/teams | grep -v '^_' | xargs -I{} echo "Team: {}"
```

Optional ergonomic layer. Doesn't change the architecture.

## NOT lifted, with reasons

- **Single `teams.yaml` flat roster.** Doesn't scale to per-team knowledge dirs and runs. Mine wins for self-improvement.
- **Knowledge inlined in personas.** Kills progressive disclosure. Cannot lazy-load.
- **tmux-required dual window.** Couples to tmux. Verifier should work headless with optional tmux UI.
- **Input-disabled Verifier via Pi CLI flag.** Use `--no-tools` + read-only wrappers instead — same effect, more portable.

## Updated team.yaml schema (incorporating all lifts)

```yaml
name: <kebab-case>
version: <semver>
mission: <one sentence>
owner-files: [<glob>, ...]

# Optional chain library
chains: [./chains/<name>.yaml, ...]

# Damage control (additional default-deny)
damage-control: ./damage-control-rules.yaml

# Optional fast IPC
coms:
  enabled: true              # use unix socket alongside files
  socket-dir: /tmp/pi-team

lead:
  prompt: ./lead.md
  model: <provider/id>
  thinking: <level>
  max_turns: <int>
  tools: [<tool>, ...]
  knowledge:
    always: [<file>, ...]
    on-request: [<file>, ...]

members:
  - role: <kebab-case>
    prompt: ./members/<role>.md
    model: <provider/id>
    thinking: <level>
    tools: [<tool>, ...]
    isolation: none | worktree     # default none
    verify: true | false           # spawn Verifier sibling; default false
    verifier_role: <role-name>     # required if verify: true
    knowledge:
      always: [<file>, ...]
      on-request: [<file>, ...]
    scope-defaults:
      read: [<glob>, ...]
      write: [<glob>, ...]
      forbid: [<glob>, ...]
    requires_bash: false
    requires_user_approval: false

# Optional Verifier definitions
verifiers:
  - role: <verifier-role>
    prompt: ./verifiers/<role>.md
    model: <smaller-model>         # verifiers can be cheaper
    tools: [read, grep, find, ls]
```

## Combined dispatch matrix

The Orchestrator now has three dispatch verbs:

| Verb | Use when | L2 extension does what |
|------|----------|------------------------|
| `dispatch_team(team, task)` | Task-shape is unknown; Lead decides decomposition | Lead reads task, plans, spawns Members as planned |
| `dispatch_chain(team, chain, task)` | Task fits a known declarative pipeline | Lead loads `chains/<chain>.yaml`, runs steps in order |
| `dispatch_sub(role, task)` | One-shot single Member; no team coordination needed | Lead is bypassed; orchestrator spawns the Member directly |

`dispatch_sub` is the cheapest and most narrow: single subprocess, no Lead overhead, no retro. Useful for quick read-only queries against a team's expertise without spinning up the full team machinery.

## Migration plan

If the existing 00–10 docs are already implemented in code (they aren't yet), apply in this order:

1. **CONFIDENCE grades** — straight rename of an enum. Day 1.
2. **damage-control-rules.yaml** — additive; pre-validation, easy. Day 1.
3. **`coms` socket layer** — optional, swap in where polling latency hurts. Week 1.
4. **`dispatch_sub` mode** — small extension addition. Week 1.
5. **`/chain` mode** — new YAML schema + new Lead tool. Week 2.
6. **Verifier sibling** — second subprocess pattern, more code. Week 2.
7. **`the-library` distribution** — defer until there's a second machine. Indefinite.
8. **Justfile** — pure ergonomics. Whenever.

## References

- `disler/pi-vs-claude-code` — https://github.com/disler/pi-vs-claude-code
- `disler/the-verifier-agent` — https://github.com/disler/the-verifier-agent
- `disler/the-library` — https://github.com/disler/the-library
- IndyDevDan YouTube — https://www.youtube.com/@indydevdan/videos
- Pi extensions docs — https://pi.dev/docs/latest/extensions
- Pi RPC mode — https://pi.dev/docs/latest/rpc
