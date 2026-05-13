# 12 — Cross-Team and Cross-worker Coordination

By design, this system minimises coordination — teams have non-overlapping `owner-files`, workers within a run have non-overlapping `scope.write`. Most of the time no agent is touching what another agent is touching, and no coordination is needed. The Hiring assembler rejects teams whose `owner-files` overlap with any registered team; the Lead rejects parallel worker plans with overlapping write scopes.

The remaining problem is the **edge case**: a task that legitimately spans a boundary. A refactor that touches both a backend module and the frontend bundle. A bug fix that requires changes in two teams' territories. A worker that needs a file inside another worker's scope as read-input.

For those, we have a presence channel. Lightweight, file-backed with a unix-socket fast-path, default-on, no extra setup.

## What coordination must answer

1. **"Is anyone else working on this file right now?"** — worker-level check before write.
2. **"Is another team's run in flight that overlaps mine?"** — Team-level check before spawn.
3. **"I need a file in another team's territory, what's the handoff?"** — Cross-team handoff request.
4. **"Two teams need to land changes together."** — Joint-run sequencing.

These four questions cover every legitimate cross-boundary case. Anything else is a packaging error: two teams own overlapping ground and the packager missed it.

## The presence channel

A single global directory acts as the source of truth for "what is currently being worked on":

```
~/.pi/agent/presence/
├── claims/                          # one file per active claim
│   └── <team>-<runId>-<member>.json
├── teams/                           # one file per team with active runs
│   └── <team>.json
└── presence.sock                    # unix socket for live notification
```

### Claim file format

```json
{
  "claim_id": "<uuid>",
  "team": "<team-a>",
  "runId": "<runId>",
  "role": "<role-name>",
  "scope_write": ["src/<area>/**"],
  "scope_read": ["src/<other-area>/**"],
  "started_at": "2026-05-13T14:08:31.452Z",
  "ttl_seconds": 1800,
  "pid": 31415,
  "status": "active"
}
```

Claims have a TTL (default 30 minutes). A crashed worker's claim expires automatically and is GC'd by the next Lead startup. No leader-election complexity, no heartbeat protocol.

### Claim lifecycle

1. **At worker spawn**, the team-lead extension writes a claim file with the worker's `scope.write` and `scope.read`. Notifies via socket.
2. **Other team-lead extensions subscribed to the socket** receive the notification and check their own in-flight workers for scope conflicts.
3. **At worker delivery**, the claim file is moved to `~/.pi/agent/presence/claims/.done/` and the socket emits a release event.
4. **At worker crash**, the file remains until TTL expires; on next claim attempt that overlaps the orphaned scope, the new Lead inspects PID liveness via `kill -0` and reaps if dead.

### The socket protocol

```
{"kind": "claim", "claim_id": "...", "team": "...", "scope_write": [...], "scope_read": [...]}
{"kind": "release", "claim_id": "..."}
{"kind": "query", "scope": [...], "reply_to": "<sock-path>"}
{"kind": "query_reply", "claim_id": "...", "matches": [<claim-summaries>]}
```

A Lead about to spawn a worker calls `query` with the planned `scope.write`. Replies arrive via a per-process reply socket. The Lead either:

- Sees no overlap → proceeds with the spawn.
- Sees an overlap → either waits (file-watch the overlapping claim until released), serializes after, or escalates to L1 if the overlapping claim is in another team and a handoff is required.

If the socket is unreachable (e.g. socket file removed, dir not present), every Lead falls back to scanning `claims/` directly. Files are truth; socket is acceleration.

## Intra-team coordination — per-run socket + status file

Inside a single run, the team needs faster + simpler coordination than the cross-team presence channel. Two artifacts per run:

Two concerns split:

**(a) Conflict prevention — code only, zero agent tokens.** At worker spawn the team-lead extension reserves the worker's `scope.write` paths. Overlap with another active worker → spawn blocked, Lead reschedules. Wrapper tools refuse any write outside scope (10-SCOPE-ENFORCEMENT, 5 layers). workers literally cannot collide.

**(b) Real-time info sharing between workers — agents call thin tools, code handles routing.**

- **`runs/<runId>/coord.sock`** — unix socket. Code-only. Carries message delivery notifications. Agents never touch the socket directly.
- **`runs/<runId>/messages/<seq>-<from>-<to>.md`** — durable message content. File is truth; socket is notification.
- **`send_message(to, body)`** — worker tool. Extension writes the `.md` file and emits the socket event. Recipient's pi session gets injected `[msg from <role>]: <body>` on its next turn.
- **`runs/<runId>/status.md`** — code-written state table. **Team-lead extension is the writer, not the scribe** (no LLM cost). workers call `submit_status(state)` which the extension routes into the file.

Status file format (table by member row, code-written):

```markdown
| role         | state         | last_update           |
|--------------|---------------|-----------------------|
| spec-writer  | done          | 2026-05-12T14:31:22Z  |
| seeder       | in-progress   | 2026-05-12T14:31:55Z  |
| assembler    | claimed       | 2026-05-12T14:31:10Z  |
```

State enum: `claimed` (at spawn) → `in-progress` (after first tool call) → `done` / `failed`. Lead does not poll. Extension file-watches `status.md`; when every row ∈ `{done, failed}`, fires `run_complete` to Lead. Socket lost → file polling fallback; no work lost.

## Question 1 — worker-level "is anyone else working on this file?"

The team-lead extension's `spawn_member` wraps the claim protocol:

```ts
async function spawnworker(role, assignment, injectedKnowledge) {
  const overlap = await presence.query({
    write: assignment.scope.write,
    read: assignment.scope.read,
  });

  if (overlap.length > 0) {
    const sameTeam = overlap.filter(c => c.team === thisTeam);
    const otherTeam = overlap.filter(c => c.team !== thisTeam);

    if (sameTeam.length > 0) {
      // Cannot happen if Lead plan-validation worked. Bug.
      throw new Error(`Same-team scope overlap with ${sameTeam.map(c => c.member)}`);
    }

    if (otherTeam.length > 0) {
      // Cross-team overlap. Escalate to L1.
      return deliverPartial({
        confidence: "PARTIAL",
        reason: "cross_team_scope_overlap",
        overlapping_claims: otherTeam,
      });
    }
  }

  const claimId = await presence.claim({
    team: thisTeam, runId, member: role,
    scope_write: assignment.scope.write,
    scope_read: assignment.scope.read,
    ttl_seconds: assignment.max_wallclock_seconds ?? 1800,
  });

  try {
    return await actuallySpawnworkerSubprocess(role, assignment, injectedKnowledge);
  } finally {
    await presence.release(claimId);
  }
}
```

The wrapping happens at the Lead level, not the worker level. The worker doesn't know about claims — its scope is enforced by the wrappers in [`10-SCOPE-ENFORCEMENT.md`](../02-runtime/10-SCOPE-ENFORCEMENT.md), and the claim layer prevents two workers ever being granted write access to overlapping scopes simultaneously.

## Question 2 — Team-level run-in-flight check

When L1 dispatches to a team, the team-orchestrator skill first checks presence:

```ts
async function dispatch(team, briefing) {
  const teamFile = path.join(presenceDir, "teams", `${team}.json`);
  if (await fs.exists(teamFile)) {
    const existing = JSON.parse(await fs.readFile(teamFile));
    if (existing.status === "active") {
      // Team is already running. Queue the new task to disk.
      return queueForTeam(team, briefing);
    }
  }
  // proceed with normal spawn_team_lead
}
```

Queued tasks land in `<teamDir>/state/queued/<runId>.md`. When the current run delivers, the orchestrator skill picks the oldest queued file and spawns the next Lead with that brief. Single team processes one run at a time; eliminates intra-team claim contention.

If a user explicitly wants two parallel runs of the same team (e.g. two unrelated changes that happen to be in the same domain), they invoke `spawn_team_lead_parallel` which spawns a second Lead with a separate `runId` and accepts the risk; the per-worker claim layer still prevents file conflicts.

## Question 3 — Cross-team handoff

A team needs a file outside its `owner-files`. Two patterns:

### 3a. Read-only borrow

worker's `scope.read` includes a path inside another team's territory. Allowed always — reads do not conflict and do not need a claim. The claim file records the read scope only for observability; no enforcement.

Example: a `<team-a>` worker needs to read `src/lib/<some-helper>.ts` (owned by another team) as reference. No handoff required.

### 3b. Write handoff

worker's task requires writing to a path inside another team's `owner-files`. Not allowed by Layer 3 (path scope wrapper) regardless of claim state. worker returns `confidence: PARTIAL` with `reason: requires_cross_team_handoff` and `target_team: <other>`. The Lead's DELIVER bubbles this to L1.

The Orchestrator sees the handoff request and either:

- **Dispatches a sub-task to the target team** with the proposed change as the task body. Target team's Lead plans and executes within its own scope. Result returns to L1, which composes both teams' outputs into the user-facing result.
- **Refuses and asks the user** whether the boundary should be redrawn (the Hiring Team can rebuild the team with adjusted `owner-files` if cross-team writes are recurring — that's a signal of bad team boundaries, not a feature to embrace).

No team ever writes outside its `owner-files`. No exceptions.

## Question 4 — Joint runs (two teams together)

For tasks that genuinely require coordinated changes across two teams' territories (rare; usually a sign of bad team design), the Orchestrator can run a **joint run**:

```ts
// L1 tool
dispatch_joint([
  { team: "<team-a>", task: <task-a> },
  { team: "<team-b>", task: <task-b> },
], coordination: "sequential" | "parallel-then-merge");
```

`sequential`: teams run in declared order, each sees the prior's deliverable as input. Simple.

`parallel-then-merge`: both teams run in parallel against separate worktrees (mandatory in joint runs). After both deliver, a Hiring-Team-supplied `merger` worker composes the diffs and verifies no conflict. If conflict, joint run returns `FAILED`; user resolves.

Joint runs are heavy. Default to dispatching to one team and using the cross-team-handoff pattern. Reach for joint runs only when the two changes must land atomically.

## What you get without coordination

The system works fine if every team has perfectly non-overlapping `owner-files` and every run is single-team. In that mode, the presence channel is observability-only — it logs what's happening but never blocks anything. The mechanisms above are insurance for edge cases.

The Hiring assembler's job is to keep teams cleanly partitioned so this insurance rarely fires. Cross-team handoffs and joint runs that fire frequently are a signal to redesign team boundaries — surfaced via the Hiring scribe in `cross_team_scan` mode (post-MVP), which adds the pattern to `_hiring/knowledge/anti-patterns.md`.

## Observability

The presence directory is a free dashboard:

```
ls ~/.pi/agent/presence/claims/
```

Shows everything in flight. A single shell loop with `inotifywait` (Linux) or `fswatch` (mac/WSL) gives a real-time view:

```bash
fswatch -0 ~/.pi/agent/presence/claims/ | while read -d '' f; do
  echo "$(date +%H:%M:%S) $(basename $f)"
done
```

A future debug TUI can subscribe to the presence socket directly for live spans, member status, and scope conflicts — out of scope for the design doc but trivial to add.

## Failure modes and recoveries

| Failure | Behaviour |
|---------|-----------|
| Socket file missing | Leads scan `claims/` directly each spawn; correctness preserved, latency higher |
| Claim file orphaned (worker crash) | Next Lead detects via `kill -0 <pid>` failing; reaps after TTL or aggressively if scope conflict |
| Two Leads claim same scope in race | TOCTOU: both call `query`, both see no overlap, both write claim. Resolution: claim write is `O_EXCL` create against a path that includes `scope_write[0]` hash; second writer fails and retries |
| Claims dir wiped manually | Leads recreate on next spawn; in-flight runs unaffected; observability gap until next claim |
| Presence dir on different filesystem from team dirs | Claim TTL still works; no functional impact |

## Configuration

Default config in `_config.json`:

```json
{
  "presence": {
    "enabled": true,
    "dir": "~/.pi/agent/presence",
    "socket": "~/.pi/agent/presence/presence.sock",
    "claim_ttl_seconds": 1800,
    "query_timeout_ms": 250,
    "fallback_to_filesystem_scan": true
  }
}
```

Disable presence entirely by setting `enabled: false`. Useful for single-team scenarios where the overhead is pure waste. Default-on because the cost is negligible and the safety is meaningful.
