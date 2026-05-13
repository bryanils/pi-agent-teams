# 07 — Message Protocol

Every inter-agent communication is a JSON file on disk. There is no in-memory queue, no socket, no broker. Files survive crashes; sockets do not.

## File envelopes

All messages share an envelope:

```json
{
  "id": "<uuid>",
  "ts": "2026-05-12T14:08:31.452Z",
  "from": "<sender>",
  "to": "<recipient>",
  "runId": "<runId>",
  "type": "<MESSAGE_TYPE>",
  "body": { /* type-specific */ }
}
```

`from` and `to` are role identifiers, not session IDs. The recipient identifies messages addressed to it by `to` matching its role.

## Message types

| Type | Direction | Purpose |
|------|-----------|---------|
| `TASK` | L1 → L2 | The Orchestrator's task envelope handed to a Team Lead |
| `ASSIGN` | L2 → L3 | A Lead's assignment to a Member |
| `ASK` | L3 → L2 | A Member asks for clarification or more knowledge |
| `ANSWER` | L2 → L3 | The Lead responds to an ASK |
| `DELIVER` | L3 → L2 | A Member's structured result |
| `REVIEW` | L2 → L3 (optional) | A Lead requests revision; rare — usually a fresh spawn is preferred |
| `RESULT` | L2 → L1 | The Lead's final deliverable to the Orchestrator |
| `BROADCAST` | L2 → all L3 | Rare; used to tell members to abort because the run is being cancelled |

## File locations

| Type | Path |
|------|------|
| `TASK` | `<teamDir>/inbox/<runId>.json` |
| `ASSIGN` | `<teamDir>/runs/<runId>/assignments/<member>.json` |
| `ASK` | `<teamDir>/runs/<runId>/messages/<seq>-<member>-to-lead.json` |
| `ANSWER` | `<teamDir>/runs/<runId>/messages/<seq>-lead-to-<member>.json` |
| `DELIVER` | `<teamDir>/runs/<runId>/results/<member>.json` |
| `REVIEW` | `<teamDir>/runs/<runId>/messages/<seq>-lead-to-<member>.json` (same path as ANSWER, different type field) |
| `RESULT` | `<teamDir>/outbox/<runId>.json` |
| `BROADCAST` | `<teamDir>/runs/<runId>/messages/<seq>-lead-broadcast.json` |

`<seq>` is a zero-padded integer, monotonic within a run. The seq number plus role name makes the file order self-evident in `ls`.

## Body schemas

### TASK (L1 → L2)

```json
{
  "id": "...",
  "type": "TASK",
  "body": {
    "kind": "create_team" | "execute_task",
    "user_request": "Original user text, optionally summarised.",
    "constraints": {
      "deadline": null,
      "max_token_budget": 100000,
      "allow_destructive": false
    },
    "context_refs": []
  }
}
```

`context_refs` is a list of file paths the Orchestrator has decided to pre-share. Empty by default; the Lead is responsible for its own discovery.

### ASSIGN (L2 → L3)

```json
{
  "type": "ASSIGN",
  "body": {
    "role": "extension-allocator",
    "objective": "Pick the next free 4-digit extension in the 4100-block.",
    "inputs": {
      "block_start": 4100,
      "exclude": [4101, 4117]
    },
    "scope": {
      "read": ["src/server/vici/**"],
      "write": ["src/server/vici/allocate-extension.ts"],
      "forbid": ["src/server/vici/_legacy/**"]
    },
    "expected_output_schema": {
      "extension": "number",
      "reasoning": "string"
    },
    "injected_knowledge": ["glossary.md"],
    "tool_allowlist": ["read", "grep", "edit"],
    "max_turns": 20
  }
}
```

The schema is intentionally exhaustive. `scope` enforces a contract; a Member that writes outside its `write` set is failing the assignment regardless of correctness of the change. The Lead validates this at result time.

### ASK (L3 → L2)

```json
{
  "type": "ASK",
  "body": {
    "reason": "blocked" | "clarify" | "scope_concern",
    "question": "The 4100 block is full. The next free extension is in 4200. Do I expand the block?",
    "options": ["expand_block", "fail", "wait_for_lead_decision"]
  }
}
```

A Member uses `reason: scope_concern` when it notices an issue outside its scope and wants the Lead to decide. This is how scope-creep stays out of Members and inside the Lead's accountability.

### ANSWER (L2 → L3)

```json
{
  "type": "ANSWER",
  "body": {
    "decision": "expand_block",
    "rationale": "Block 4100 is saturated; per conventions, expand to 4200 when usage exceeds 90%.",
    "additional_knowledge": []
  }
}
```

`additional_knowledge` lets the Lead inject more knowledge mid-task without spawning a new Member. Use sparingly.

### DELIVER (L3 → L2)

```json
{
  "type": "DELIVER",
  "body": {
    "status": "success" | "partial" | "failed",
    "output": { /* matches expected_output_schema */ },
    "files_changed": ["src/server/vici/allocate-extension.ts"],
    "tokens_used": 4218,
    "turns_used": 6,
    "notes": "Touched the helper function in line 42; renamed local var to avoid shadowing.",
    "errors": []
  }
}
```

`files_changed` is required for the Lead to update `domain-map.md`. `notes` go into the retro.

### RESULT (L2 → L1)

```json
{
  "type": "RESULT",
  "body": {
    "status": "success" | "partial" | "failed",
    "summary": "One paragraph for the user.",
    "deliverable": { /* what the user actually asked for */ },
    "files_changed": ["..."],
    "follow_ups": ["Member spotted X outside scope; recommend a separate task."]
  }
}
```

`follow_ups` is how out-of-scope observations propagate to the user without being silently fixed.

## Write semantics

Every message file is written **atomically**: write to `<path>.tmp`, fsync, rename to `<path>`. Pollers ignore `.tmp` files. This guarantees a recipient never reads a half-written message.

```ts
async function writeAtomic(p: string, json: unknown) {
  const tmp = p + ".tmp";
  await fs.writeFile(tmp, JSON.stringify(json, null, 2));
  await fs.rename(tmp, p);
}
```

## Polling cadence

Pollers wait for `chokidar`-style filesystem events when available; fall back to a 250ms polling interval. A Member spawn returns almost immediately on small tasks, so faster polling adds latency for no token-cost benefit. 250ms is the sweet spot for a single-user local system.

## Backpressure

The Lead enforces backpressure by capping `max_parallel_members` in `_config.json`. If a plan calls for more parallel members than the cap, the Lead queues the extras and spawns them as earlier ones complete. This avoids saturating local CPU/memory and avoids hitting LLM provider rate limits.

## Error propagation

A Member that crashes (subprocess exits non-zero) generates a synthetic DELIVER with `status: failed` and `errors: [<stderr>]` written by the **team-lead** extension's `spawn-member` cleanup handler. The Lead sees the same shape for crash and for graceful failure.

## Crash recovery

If the Lead process itself dies mid-run:

1. On restart, the Lead's extension scans `<teamDir>/state/active-members.json` and `<teamDir>/runs/`.
2. Any run with a `plan.json` but no `outbox/<runId>.json` is incomplete.
3. The Lead's startup hook checks `results/` for what was already delivered.
4. Outstanding assignments are re-issued to fresh Members; previously delivered work is reused as-is.
5. A note is added to the eventual retro: `"recovered from lead crash at <ts>"`.

This works because every message is a durable file. Nothing is in memory that cannot be reconstructed from disk.
