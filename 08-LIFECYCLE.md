# 08 — Lifecycle

End-to-end walkthrough of a single user request from arrival to retro. Concrete example: a user types "Add a new validation rule to Vici user creation that rejects extensions ending in 00."

## Step-by-step

### 1. User → L1

```
User: Add a validation rule rejecting Vici extensions ending in 00.
```

The Orchestrator session receives this. Its extension intercepts and calls `list_teams` (which scans `~/.pi/agent/teams/*/team.yaml`). The mission entry for `vici-onboarding` reads: *"Manage Vici user and extension provisioning workflows."* Match.

### 2. L1 dispatches

The Orchestrator calls its `dispatch_team` tool:

```json
{
  "team": "vici-onboarding",
  "task": {
    "kind": "execute_task",
    "user_request": "Add a validation rule rejecting Vici extensions ending in 00.",
    "constraints": { "allow_destructive": false }
  }
}
```

Effect: a new `runId` is generated, `~/.pi/agent/teams/vici-onboarding/inbox/<runId>.json` is written, a Pi RPC subprocess is spawned with the Lead's prompt and tools. The Orchestrator sets a polling watch on `outbox/<runId>.json` and returns control to the user with a status line: *"Dispatched to vici-onboarding team."*

### 3. L2 Lead boots

The Lead's process starts. Its system prompt is composed of:

- The `lead.md` body (role definition, ~600 tokens).
- `team.yaml` (member roster, tool allowlists, ~300 tokens).
- Always-on knowledge: `glossary.md`, `conventions.md` (~1,500 tokens).

Total Lead startup context: roughly 2,400 tokens.

Its first message is the cue from the Orchestrator: *"New run \<runId\>. Read inbox/\<runId\>.json and proceed."*

### 4. L2 plans

The Lead reads the inbox file. It does not yet know which file holds extension validation. It calls `load_knowledge('domain-map.md')`. The map says:

```
- src/types/forms/vici.ts — Vici user input zod schema
- src/server/vici/create-user.ts — Vici user creation handler
- src/server/vici/allocate-extension.ts — extension allocator
- src/lib/validate-uniqueness.ts — cross-service uniqueness checks
```

The relevant file is `src/types/forms/vici.ts`. The Lead writes its plan:

```json
{
  "runId": "<runId>",
  "steps": [
    {
      "order": 1,
      "member": "schema-validator",
      "objective": "Add a refine() to ViciUserInputSchema rejecting extensions where ext % 100 === 0.",
      "scope": { "read": ["src/types/forms/vici.ts"], "write": ["src/types/forms/vici.ts"] }
    },
    {
      "order": 2,
      "member": "schema-validator",
      "objective": "Add a unit test verifying the rejection.",
      "scope": { "read": ["src/types/forms/vici.ts"], "write": ["src/types/forms/__tests__/vici.test.ts"] }
    }
  ]
}
```

### 5. L2 spawns Member #1

```json
{
  "type": "ASSIGN",
  "body": {
    "role": "schema-validator",
    "objective": "Add a refine() to ViciUserInputSchema rejecting extensions where extension % 100 === 0. The error message should be 'Extensions ending in 00 are reserved'.",
    "inputs": { "rule": "extension % 100 !== 0" },
    "scope": {
      "read": ["src/types/forms/vici.ts"],
      "write": ["src/types/forms/vici.ts"]
    },
    "expected_output_schema": { "patch_summary": "string", "lines_changed": "number" },
    "injected_knowledge": ["glossary.md"],
    "tool_allowlist": ["read", "grep", "edit"],
    "max_turns": 10
  }
}
```

A new Pi RPC subprocess is spawned with the member prompt, glossary skill, and a tools allowlist of just `read,grep,edit`. The Member's startup context is roughly 1,800 tokens: role prompt + glossary + assignment.

### 6. L3 Member #1 works

The Member reads `vici.ts`, finds `ViciUserInputSchema`, adds the `.refine(...)` clause, and writes the file. It calls `deliver_result`:

```json
{
  "type": "DELIVER",
  "body": {
    "status": "success",
    "output": { "patch_summary": "Added refine() with reserved-extension rule", "lines_changed": 4 },
    "files_changed": ["src/types/forms/vici.ts"],
    "tokens_used": 2104,
    "turns_used": 4
  }
}
```

The subprocess exits. The result file appears in `runs/<runId>/results/schema-validator.json`.

### 7. L2 reviews

The Lead's polling loop sees the result. It reads it, validates `files_changed` matches `scope.write`, and proceeds to step 2.

### 8. L2 spawns Member #2

Same role (`schema-validator`), different assignment: add the test. New process, fresh context. ~1,800 tokens at startup.

### 9. L3 Member #2 works

Reads the existing test file (or creates it), writes the test, delivers.

### 10. L2 assembles and writes retro

The Lead writes the deliverable to `outbox/<runId>.json`:

```json
{
  "type": "RESULT",
  "body": {
    "status": "success",
    "summary": "Added refine() rule to ViciUserInputSchema rejecting extensions divisible by 100, plus a unit test.",
    "deliverable": {
      "files_changed": [
        "src/types/forms/vici.ts",
        "src/types/forms/__tests__/vici.test.ts"
      ]
    }
  }
}
```

It then writes `runs/<runId>/retro.md`:

```markdown
# Retro <runId>
## Outcome
- Status: success
- Members: schema-validator x2
- Wall time: 1m 14s
- Token spend: ~9k

## What worked
- Pre-existing test file made the second assignment trivial.
- Glossary's "extension" definition kept Member #2 from confusing extension number with file extension.

## What was missing
- A convention file entry about how to write refine() error messages. Member #2 had to mimic an existing one without an explicit rule.

## Files newly touched
- src/types/forms/__tests__/vici.test.ts: new test file

## Durable lessons
- LESSON: refine() error strings in vici.ts use the format "<thing> are reserved" — make explicit in conventions.md.
- LESSON: domain-map should include test files alongside source.
```

### 11. L2 updates knowledge

The Lead calls `append_lesson` twice and `update_domain_map` once. `lessons.md` grows by two lines; `domain-map.md` adds the new test file with its summary.

### 12. L1 picks up

The Orchestrator's poll sees `outbox/<runId>.json`. It reads it, deletes it (or moves it to `outbox/.done/`), and surfaces the summary to the user:

```
[vici-onboarding] success
Added refine() rule to ViciUserInputSchema rejecting extensions divisible by 100, plus a unit test.
Files changed:
  - src/types/forms/vici.ts
  - src/types/forms/__tests__/vici.test.ts
```

User sees the result.

### 13. Asynchronous scribe (cross_team_scan) tick

Later that night (or on demand), the Hiring Team Lead spawns the scribe (cross_team_scan). The scribe (cross_team_scan) scans every retro since the last scribe (cross_team_scan) run. It notices three retros across two teams that ended with a "domain-map should include test files" lesson. It returns a structured proposal in its DELIVER. The Hiring Lead accepts the proposal and dispatches the Hiring scribe, which writes the pattern into `_hiring/knowledge/successful-teams.md`:

> Teams that include test files in their `domain-map.md` complete test-modification tasks 25% faster. Recommend including `<owner-files>/__tests__/**` in `team.yaml.owner-files` by default.

The next time the spec-writer drafts a `team.yaml`, this pattern is in its always-on knowledge. New teams are born with the improvement baked in.

## Failure paths

### Member fails

Member returns `status: failed`. Lead either:
- Spawns a fresh member with the failed result attached as input ("here is what was attempted, fix it").
- Declares the step blocked and asks the user via `RESULT.status = partial` with `follow_ups`.

### Lead crashes

See [`07-MESSAGE-PROTOCOL.md`](./07-MESSAGE-PROTOCOL.md), "Crash recovery".

### Orchestrator crashes

Inbox/outbox files persist. On restart, the Orchestrator scans every team's `outbox/` for unclaimed results, surfaces them to the user with a `"recovered"` flag, and offers to resume any task whose inbox file exists with no matching outbox.

### Wrong team chosen

The Lead's plan-time review can detect mismatch (task touches files outside its `owner-files`). It returns `RESULT.status = failed` with `reason: "wrong team"` and the Orchestrator re-routes — possibly to the Hiring Team if no existing team fits.

## Timing model

For the example above on a local machine with a fast network to the model provider:

| Step | Approx wall time |
|------|------------------|
| L1 dispatch | <1s |
| L2 boot + plan | 10–15s |
| L3 spawn + work | 15–30s per member |
| L2 review + assemble + retro | 10–15s |
| L1 pickup | <1s |

A four-member, two-step run lands around 1–2 minutes. The bulk of wall time is LLM round-trips; filesystem overhead is negligible.

## End of life

When a team has not been dispatched to for 90 days, the Orchestrator's startup health-check flags it as cold. The user is asked whether to retain or retire. Retired teams are moved to `~/.pi/agent/teams/_retired/` so they no longer appear in the active filesystem scan. Their knowledge is preserved; the scribe (cross_team_scan) still reads from `_retired/` for cross-team learning.
