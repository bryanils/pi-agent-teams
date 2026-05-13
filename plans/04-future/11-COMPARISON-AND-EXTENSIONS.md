# 11 — Post-MVP Extensions

Optional capabilities considered for later iterations. Specified here so the MVP can be intentionally narrow and so each extension lands with a written contract instead of ad-hoc additions.

**Defer all of this until MVP works.** MVP scope: filesystem discovery + Hiring Team seed files + L1 dispatch to L2 (correct Pi primitives, see [`06-PI-PRIMITIVES.md`](../02-runtime/06-PI-PRIMITIVES.md)) + L2 spawn L3 with `--no-builtin-tools` wrappers + path scope + atomic message files + result delivery + scribe for team-knowledge writes. Build that first. Add extensions one at a time, each with a working MVP behind it.

## CONFIDENCE 5-grade scale (adopted as MVP)

This is not deferred — it's the canonical result enum used everywhere in this doc set.

```
PERFECT | VERIFIED | PARTIAL | FEEDBACK | FAILED
```

| Grade | Meaning | Who emits |
|-------|---------|-----------|
| `PERFECT` | Output matches expected schema exactly + intent satisfied | worker or Lead at deliver |
| `VERIFIED` | Output satisfies intent but with minor formatting deltas | worker or Lead |
| `PARTIAL` | Some objectives met, others not | worker; Lead reads during review |
| `FEEDBACK` | Recoverable issue, needs another turn | **Verifier only**; never in a delivery envelope |
| `FAILED` | Irrecoverable | any agent on terminal failure |

Why 5 grades:

- `PERFECT` vs `VERIFIED` distinguishes "passes schema test" from "actually nailed intent." A role with high `VERIFIED` but low `PERFECT` is shipping correct work that doesn't fit the requested shape — fix the prompt.
- `PARTIAL` is action-required-by-Lead. `FAILED` is action-required-by-user. Distinct semantics, distinct grade.
- `FEEDBACK` is a Verifier mid-run grade only.

The Hiring scribe (cross_team_scan, post-MVP) groups retros by `confidence` distribution per role; PERFECT-rate is a learnable signal.

## Extension 1 — Declarative chains

The MVP has one team type: Lead reads code, decomposes, writes assignments. That covers branching/parallel work. Sequential pipelines (scout → plan → build → review) become awkward because the Lead has to re-decide the shape every run.

A chain is a declarative pipeline. The Lead reads a chain definition, runs steps in order, passes each step's result as the next step's input.

### `chain.yaml` schema

```yaml
# <teamDir>/chains/<chain-name>.yaml
name: plan-build-review
description: Plan a change, build it, then independently review.
steps:
  - role: <planner-role-in-team>
    prompt: |
      Original user request: $ORIGINAL
      Produce a step-by-step implementation plan.
    expected_output:
      plan: string

  - role: <builder-role-in-team>
    prompt: |
      Plan from previous step: $INPUT
      Original request: $ORIGINAL
      Implement the plan.
    expected_output:
      files_changed: string[]
      patch_summary: string

  - role: <reviewer-role-in-team>
    prompt: |
      Original request: $ORIGINAL
      Build output: $INPUT
      Review for correctness and convention adherence. Grade with CONFIDENCE.
    expected_output:
      confidence: string
      findings: object[]
```

Placeholders:

- `$INPUT` — previous step's full delivered result.
- `$ORIGINAL` — the original `task.md` body from L1.

### Chain semantics

- **Sequential by default.** Step N starts after step N-1 delivers.
- **Branching allowed.** A step may declare `on_fail: <step-name>` to route to a recovery step instead of aborting.
- **Conditional skip.** A step may declare `if: "$INPUT.confidence == 'PERFECT'"` to skip when the previous step is already gold.
- **Parallel groups via lists.** Replace `role:` with `parallel: [<step>, <step>, ...]` — Lead spawns all in parallel, next step's `$INPUT` is an array.

### When to use chain vs Lead-decomposition

- **Use a chain** when the work has a fixed, declarative shape that repeats across tasks (plan → build → review is a chain pattern, not a planning decision the Lead should re-make every run).
- **Use Lead-decomposition** when the work shape is task-dependent and the Lead's intelligence is what decides decomposition.

Chains compose. A Lead can run a chain, decompose its result into workers, then run another chain on the assembled output. Chains are a tool, not a replacement.

### Pre-built chain library (seeded by Hiring assembler on team creation if applicable)

Stock chains every team may opt into:

- `plan-build-review` — three-step classic.
- `plan-build` — skip review for low-risk tasks.
- `scout-plan-build-review` — adds explicit discovery before planning.
- `plan-review-plan` — plan, critique plan, revise; for tricky designs.
- `full-review` — scout, plan, build, review, verify, document.

The Lead's role prompt names which stock chains exist for its team; `run_chain` is a Lead tool registered by the team-lead extension.

## Extension 2 — Verifier sibling

The MVP's Layer 5 (post-run diff validation) runs at the end of a run. A worker can spend ten turns going off the rails before Layer 5 notices. A Verifier sibling catches drift mid-run.

### Architecture

```
Worker subprocess (Pi)           Verifier subprocess (Pi, read-only wrappers)
  │                               │
  ├── reads assignment           ├── tails worker's Pi session JSONL via session-ref
  ├── writes session events       ├── after each turn_end event, runs verification
  ├── delivers result            ├── if FEEDBACK, emits corrective sentence
  └── exits                       ├── if FAILED, escalates to Lead and exits
                                 └── exits when worker exits
```

### Verifier persona (per team)

`<teamDir>/agents/<role>-verifier/system-prompt.md`

```markdown
---
name: <team>-<role>-verifier
description: Independent verifier for the <role> worker.
---

# Role

You are a read-only verifier watching the <role> worker. You see its session transcript turn by turn. After each `turn_end` event you must decide: is the work still on-track for its assignment?

# Hard rules

- You do not edit files.
- You only have `read`, `grep`, `find`, `ls`. No write/edit/bash.
- You return one CONFIDENCE grade and at most one corrective sentence per turn.

# CONFIDENCE grades

- **PERFECT** — work is exactly on-target; nothing to add.
- **VERIFIED** — work is correct, no changes needed.
- **PARTIAL** — partially correct; some detail off but recoverable.
- **FEEDBACK** — work is off-track; corrective feedback needed before next turn.
- **FAILED** — irrecoverable; escalate to Lead, abort worker.

# Protocol

Every turn: read the new session events, run read-only verification tools as needed, return:

{
  "confidence": "PERFECT" | "VERIFIED" | "PARTIAL" | "FEEDBACK" | "FAILED",
  "feedback": "<at most one sentence, only if FEEDBACK or PARTIAL>"
}
```

### Feedback loop

When the Verifier emits `FEEDBACK`, the team-lead extension injects a synthetic user message into the worker's session before its next turn:

```
[verifier]: <feedback sentence>
```

The worker sees this and can correct course. Max three `FEEDBACK` rounds; on the fourth, Lead aborts the worker and escalates.

`FAILED` aborts immediately. `PERFECT`/`VERIFIED` are no-ops. `PARTIAL` is logged but does not interrupt — the Lead reads `PARTIAL` grades during result review.

### Opt-in per role

```yaml
members:
  - role: builder
    tools: [read, edit]
    verify: true                # spawn a Verifier sibling
    verifier_role: builder-verifier
```

Routine roles default to `verify: false`. Turn on for:

- Roles that have produced `PARTIAL` or worse in the last 5 runs.
- New roles in their first 10 runs (training period).
- Roles with broad scope that benefit from mid-run drift detection.

### Cost honesty

Two Pi subprocesses per verified worker, double tokens. The Verifier is the second most expensive optional capability after worktrees. Spend it where it pays. See [`13-OPERATIONS.md`](../03-operations/13-OPERATIONS.md#8-verifier-cost-honesty) for the tier-aware cost ratios.

### Implementation note

This extension depends on the worker's normal Pi session JSONL being discoverable via `runs/<runId>/session-refs/<role>.json`. Verify the exact saved event shape against current Pi before coding (part of the gate in [`06-PI-PRIMITIVES.md`](../02-runtime/06-PI-PRIMITIVES.md)).

## Extension 3 — `coms` socket layer for fast notification

File polling at 250ms is fine for correctness but adds 100–200ms latency per message hop. For low-latency cases (chain steps with tiny payloads, Verifier ticks), unix sockets cut latency to <5ms.

### Hybrid design: files are truth, sockets are notification

Every message is **still written atomically to a file** — durability backbone unchanged. The socket carries only `{kind: "msg", path: "<path>"}` notifications. A subscriber that misses a socket event recovers by polling on next tick.

```ts
// team-coms extension (extends team-lead and team-member)

import net from "node:net";

const sockPath = `/tmp/pi-team/${teamName}/${runId}.sock`;

// Lead listens
const server = net.createServer((conn) => {
  conn.on("data", (buf) => {
    const msg = JSON.parse(buf.toString());
    if (msg.kind === "msg") {
      handleMessageFile(msg.path);  // reads the file the protocol writes
    }
  });
});
server.listen(sockPath);

// Worker writes file + notifies
async function notifyLead(filePath: string) {
  await writeAtomic(filePath, payload);
  const client = net.createConnection(sockPath);
  client.end(JSON.stringify({ kind: "msg", path: filePath }) + "\n");
}
```

### When to use

- **Always-on for chains** — chain step latency adds up fast.
- **Always-on for Verifiers** — mid-run feedback wants to be fast.
- **Optional for Lead↔worker messages** — file polling is fine in normal mode.
- **Never for `outbox/`** — that is the L1↔L2 boundary; long-lived; file polling is correct.

### Crash recovery still works

On Lead restart, the socket file is rebuilt and a poller scans `runs/<runId>/messages/` for any messages that arrived during the gap. Files are the source of truth; sockets are an optimization.

## Extension 4 — `damage-control-rules.yaml` for declarative safety

Defense-in-depth addition to the code layers in [`10-SCOPE-ENFORCEMENT.md`](../02-runtime/10-SCOPE-ENFORCEMENT.md). Mounted in each team's directory:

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
| Layer 2 (no-builtin-tools + wrappers) | `bashToolPatterns` | If `bash` wrapper is granted, it regex-matches commands before exec |
| Layer 3 (path scope) | `zeroAccessPaths` | Additional default-deny check ANDed onto assignment scope |
| Layer 3 (path scope) | `readOnlyPaths` | Wrapper rejects writes regardless of `scope.write` |
| Layer 5 (diff check) | `noDeletePaths` | Lead's post-run diff rejects any file in `noDeletePaths` that was deleted |

**Damage rules are additional default-deny.** They do not widen scope. A team that lists `src/**` in `scope.write` and `src/secrets.ts` in `zeroAccessPaths` still cannot write `src/secrets.ts`.

### Two layers of rules

```
<teamDir>/damage-control-rules.yaml             ← team-specific
~/.pi/agent/teams/_global-damage-control.yaml   ← applies to every team
```

Global wins on conflict where global is more restrictive. Team rules can be stricter than global. Team rules cannot loosen global rules. The Hiring assembler validates this at team creation; a team file looser than global is rejected.

## Extension 5 — `dispatch_sub` (read-only single-worker shortcut)

A direct orchestrator-to-worker shortcut that bypasses the team Lead. Useful for quick read-only queries against a team's expertise without spinning up the full team machinery.

**Rule: `dispatch_sub` is read-only.** A worker spawned via `dispatch_sub` has no `edit`/`write`/`bash` in its tool allowlist regardless of the team's defaults. If the question turns out to need mutation, the orchestrator must dispatch the full team. This preserves the Lead's audit trail and review gate for anything that touches the filesystem.

Orchestrator tools become:

| Verb | Use when | What happens |
|------|----------|--------------|
| `spawn_team_lead(team, prompt)` | Task-shape is unknown; Lead decides decomposition | Lead reads prompt, plans, writes assignments, spawns workers |
| `dispatch_chain(team, chain, prompt)` | Task fits a known declarative pipeline | Lead loads `chains/<chain>.yaml`, runs steps in order |
| `dispatch_sub(team, role, prompt)` | One-shot read-only single worker | Orchestrator spawns the worker directly, read-only allowlist |

## Combined `team.yaml` schema (incorporating all post-MVP extensions)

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
  prompt: ./agents/lead/system-prompt.md
  model: <selected-at-creation>      # extension UI picks
  thinking: <selected-at-creation>
  max_turns: <int>
  tools: [<tool>, ...]
  knowledge:
    # essentials.md is auto-appended; not listed
    skills: [<file>, ...]

members:
  - role: <kebab-case>
    prompt: ./agents/<role>/system-prompt.md
    model: <selected-at-creation>
    thinking: <selected-at-creation>
    tools: [<tool>, ...]
    isolation: none | worktree         # default none
    verify: true | false               # spawn Verifier sibling; default false
    verifier_role: <role-name>         # required if verify: true
    knowledge:
      skills: [<file>, ...]
    scope-defaults:
      read: [<glob>, ...]
      write: [<glob>, ...]
      forbid: [<glob>, ...]
    requires_bash: false
    requires_user_approval: false

# Optional Verifier definitions
verifiers:
  - role: <verifier-role>
    prompt: ./agents/<role>-verifier/system-prompt.md
    model: <selected-at-creation>      # verifier can be smaller tier
    tools: [read, grep, find, ls]
```

## Extension order (suggested, after MVP works)

1. **damage-control-rules.yaml** — additive, pre-validation, low risk.
2. **`coms` socket layer** — swap in only where polling latency hurts.
3. **`dispatch_sub` mode** — small extension addition.
4. **`/chain` mode** — new YAML schema + new Lead tool.
5. **Verifier sibling** — second subprocess pattern, more code; depends on Pi's session event stream shape.
6. **cross_team_scan tick** — Hiring scribe in cross_team_scan payload mode; depends on enough team retros existing to be worth scanning.

None of these change the single-writer-per-file invariant, the Lead-writes-coordination-but-not-code rule, or the agents-own-their-own-notes invariant. Every extension here either adds a new opt-in capability or hardens an existing defense.
