# Critiques

## Strong parts

- Three-layer split is good: L1 routes, L2 plans/reviews, L3 executes.
- Filesystem-first design is right for crash recovery and inspectability.
- Hiring Team as the first/most important team is the right leverage point.
- Progressive disclosure is the best part: small context, lazy knowledge, narrow member tasks.
- Retros + lessons + domain-map updates create real compounding value.

## Main critiques

### 1. `_registry.json` risks becoming source-of-truth again

The docs say filesystem is truth, but `_registry.json` is still described as the Orchestrator catalog. Keep it tiny only:

- name
- mission
- dir
- version

Do not put prompts, tools, models, members, knowledge paths, or runtime config in it. Those belong in each team folder.

### 2. Tool allowlists do not enforce path scope

`--tools read,grep,edit` limits tool names, not file paths. A member can still edit outside its assignment unless the tool layer enforces scope.

Need one of these:

- wrapper tools that reject paths outside assignment scope
- mandatory worktree/sandbox for any writer
- post-run diff validation plus rollback path

Reviewing `files_changed` after the fact is not enough. Damage may already be done.

### 3. Bash is dangerous for members

If a member has `bash`, path/tool restrictions are mostly bypassed. For most L3 members, avoid `bash`. If needed, give it only to special roles or run them in a worktree/sandbox.

### 4. L2 persistence conflicts with per-run isolation

Architecture says Team Leads survive between runs, but Pi primitives recommend `--no-session` for spawned Leads. Pick one clearly.

Best fit: Lead process is per run, knowledge persists through files only. No long-lived Lead context.

### 5. “Never read down” needs clearer exceptions

Docs say layers never read below, but L2 must read L3 result files and sometimes member notes. That is fine, but state the exact exception:

- L2 may read `results/` and assigned message files.
- L2 should not read raw transcripts unless debugging/recovery.

### 6. Archivist violates the global silo rule

The archivist is intentionally cross-team. Good idea, but make it a named exception everywhere the invariant is stated.

Otherwise the docs contradict themselves.

### 7. Knowledge-as-skills may blur concepts

Using `--skill knowledge/foo.md` works only if every knowledge file has valid skill frontmatter. But these are not really skills; they are knowledge packets.

This may be okay, but name/describe them carefully so Pi does not treat them like user-invoked skills.

### 8. Crash recovery needs ownership rules

If L1, L2, or L3 restarts, who owns stale inbox/outbox/active-members files? Need explicit lock/lease rules:

- run owner
- heartbeat or lease timeout
- orphan detection
- idempotent resume behavior

Without leases, two restarted leads could process the same run.

### 9. Atomic writes should include rename discipline everywhere

The `writeAtomic()` idea is good. Make it mandatory for every protocol file, including:

- inbox
- outbox
- assignments
- results
- active-members
- plan
- retro maybe via temp+rename too

Also ignore `.tmp` files in every poller.

### 10. Outbox should not be deleted

`08-LIFECYCLE.md` says L1 deletes or moves outbox results. Prefer move to `.done/`. Never destroy run evidence.

### 11. Project-local override needs exact merge rules

Docs say project teams override globals, but not how registry discovery merges:

- same team name: project wins
- `_hiring`: global only or project override allowed?
- retired teams ignored?
- version conflicts?

Spell this out before implementation.

### 12. Hiring Team packager can become too powerful

Packager writes final team folders and registry. It needs strong safety rules:

- never overwrite live team without archive
- move old version to `_archive/` or `_retired/`
- atomic rename for install
- validate team before register

### 13. Human approval gates are underspecified

Some actions need explicit user approval:

- schema evolution
- retiring teams
- destructive file operations
- granting `bash` or broad write tools
- replacing an existing team

Put these in the protocol, not just prose.

## Suggested implementation priority

1. Build thin filesystem discovery + tiny registry.
2. Bootstrap Hiring Team only.
3. Implement L1 dispatch to L2 Lead per run.
4. Implement L2 tools: load knowledge, write plan, spawn member, deliver.
5. Implement L3 deliver_result.
6. Add path-scope enforcement before allowing writer members.
7. Add retros/lessons/domain-map update after basic dispatch works.
8. Add archivist last.

## Bottom line

The design is strong. The biggest risk is not the team model; it is enforcement. If path scope, tool scope, and registry minimalism are not enforced in code, the system will drift into a fat registry plus unsafe subagents. Keep the filesystem as truth and make every spawned agent smaller than feels comfortable.

## Second-pass critiques after 09–13

Several original critiques were addressed well: prompt templates now exist, path/tool scope is treated seriously, bash is gated, packager validation is stronger, human approval gates are listed, and coordination/ops got real docs. The system is stronger now.

The new risk is **spec sprawl and contradictions**. 09–13 add good ideas, but they also introduce multiple competing truths.

### A. Pi primitive mismatch: `--prompt-template` is not a system prompt

Docs use `--prompt-template <teamDir>/lead.md` as if it loads the Lead role prompt as the system prompt. Pi docs say prompt templates are slash-command snippets; loading a template path makes it available, it does not automatically become the subprocess system prompt.

Use one of these instead:

- `--system-prompt <rendered lead prompt text>`
- `--append-system-prompt <rendered role/knowledge text>`
- `before_agent_start` extension hook to set/replace system prompt

Also, the `{{placeholder}}` syntax is custom. Pi templates use `$1`, `$@`, etc. If `{{...}}` stays, the team extension must render it before passing to Pi.

### B. Pi primitive mismatch: skills are not always-on full text

06 says `--skill knowledge/glossary.md` injects Tier-2 knowledge into the startup system prompt. Pi skills are progressive-disclosure resources: startup includes skill names/descriptions; the model reads full skill content on demand. That is not the same as always-on knowledge.

If glossary/conventions must be always-on, append their full rendered text to the system prompt directly. Use skills only for on-demand behavior, not mandatory Tier-2 memory.

### C. `--no-tools` probably disables extension tools too

10 says spawn Members with `--no-tools` and then extension-register wrappers. Pi help says `--no-tools` disables built-in **and extension/custom** tools by default. The safer primitive is:

```bash
pi --mode rpc --no-builtin-tools -e team-member --tools read,edit,message_lead,deliver_result
```

If `--no-tools` is used, prove with an integration test that `--tools <wrapper names>` re-enables the extension wrappers. Do not assume.

### D. Old docs still contradict CONFIDENCE

11 replaces `status: success | partial | failed` with `confidence: PERFECT | VERIFIED | PARTIAL | FEEDBACK | FAILED`, but 03, 04, 07, 08, and 09 still show `status` in schemas/templates/examples.

Pick one enum. If CONFIDENCE wins, update every protocol, retro template, and example. Do not leave both.

### E. “This doc wins” is a bad spec pattern

11 says it patches earlier docs and wins. 13 says it covers gaps in 00–11. That creates hidden precedence rules. A builder will implement the wrong thing from 07 or 09 and miss an override in 11.

Better:

- keep an ADR/changelog for decisions
- fold accepted changes back into canonical docs
- mark old sections deprecated in-place
- maintain one machine-readable schema file for protocol/team.yaml

### F. Archivist vs scribe naming is confused

The docs use `archivist`, `scribe`, and `local archivist` interchangeably. 05 says “Scribe role present” but requires `archivist`. 13 has “L3 scribe”. 09 makes every team have an `archivist`, while Hiring also has a special cross-team `archivist`.

Split or rename clearly:

- `team-scribe` = per-team local atomic writer
- `hiring-archivist` = cross-team reader/pattern distiller

Do not make one role name mean both.

### G. Lead-never-writes is contradicted

03/04/09 now say the Lead never writes files, but old/current text still says:

- “Team Lead writes `runs/<runId>/retro.md`”
- “Lead reviews rotator output and writes the new files”
- “Lead writes outbox” in older protocol examples
- team-lead extension writes synthetic crash DELIVER

Clarify the real rule:

- LLM Lead never gets file mutation tools.
- Lead extension may write protocol/control files if explicitly owned by the runtime.
- Local scribe/archivist writes knowledge, retros, plans, outbox.
- Normal Members may only write assigned source files and their result envelope.

Without this split, “Lead never writes” is impossible to implement cleanly.

### H. Per-role self-improvement breaks the single-writer model

04 adds `knowledge/per-role/<role>.md` written directly by workers via `append_role_note`. This conflicts with the earlier invariant that L3 cannot modify team knowledge.

Problems:

- multiple same-role Members can run in parallel and append to the same file
- workers can poison their own future prompt with low-quality notes
- per-role notes become unreviewed always-on context bloat
- it bypasses the Lead/archivist promotion bar

Safer design: workers write `runs/<runId>/member-notes/<role>.md`; Lead reviews; local scribe promotes approved notes into `knowledge/per-role/<role>.md`.

### I. `dispatch_sub` breaks the architecture if it can mutate

11 adds `dispatch_sub` that bypasses the Lead and has no retro. This is okay only for read-only one-shot questions. If it can edit files, it bypasses:

- Lead planning
- assignment audit trail
- scope non-overlap check
- retro/lesson loop
- review gate

Rule should be: `dispatch_sub` is read-only unless a Lead-approved assignment file exists.

### J. Verifier design conflicts with `--no-session`

11 says Verifier tails the Member’s `session.jsonl`, but 06 says every spawned subprocess uses `--no-session`. No session file exists.

Use the RPC event stream/transcript file instead:

- parent captures Member stdout JSON events
- writes `runs/<runId>/transcripts/<member>.jsonl`
- Verifier tails that file or receives forwarded events

Also `--no-tools-except read` is not a Pi flag. Use `--no-builtin-tools` plus wrapper read tools.

### K. Token-budget events are probably wrong

13 says Pi RPC emits `session_stats` events. Pi docs show a `get_session_stats` RPC command and usage fields in messages/events, not a `session_stats` stream event.

Budget enforcement should be based on:

- `get_session_stats` polling, or
- assistant message `usage`, or
- `agent_end` / `turn_end` event payloads if usage is present

Do not code against a non-existent event name.

### L. Custom wrappers must use Pi’s mutation queue

Pi docs warn custom mutating tools should use `withFileMutationQueue()`. The scope wrapper examples do read-modify-write directly. Even with per-Member scope, a single assistant turn can emit parallel tool calls against the same file.

Every custom `edit`, `write`, `append_role_note`, `write_atomic`, and scribe write should use the mutation queue or a stronger per-file lock.

### M. Presence claim locking is underspecified

12 says race resolution uses `O_EXCL` against a path including `scope_write[0]` hash. That does not catch overlapping glob patterns or multiple-file scopes.

Need a canonical lock strategy:

- expand globs to concrete files when possible
- use sorted normalized path list hash, not first pattern only
- handle new files whose paths do not exist yet
- store lock acquisition atomically
- define wait/retry behavior

Otherwise two Leads can both claim overlapping broad scopes.

### N. Owner-file non-overlap is harder than stated

Packager resolves `owner-files` globs against the current codebase and rejects overlaps. That misses future files. Example: two teams own `src/**/forms/**` and `src/types/**`; a future file may match both even if no current file does.

Need static glob-overlap detection or conservative rules that reject ambiguous glob sets even before files exist.

### O. Worktree merge sketch is not executable as written

10 shows `git merge --no-ff worktree/<role>-<runId>`, but `git worktree add <path> HEAD` does not create a branch named `worktree/...` by default.

Implementation should use one of:

- create a real branch per worktree and merge that branch
- generate/apply a patch from the worktree diff
- use `git diff --binary` + `git apply --index`

### P. GC still deletes work

13 has `delete_after_days: 365`. That is operationally normal, but it violates the “do not destroy useful work” instinct this system otherwise has. Default should be archive-only, with deletion disabled unless user opts in.

### Q. Human approval in RPC needs a broker

Gates rely on user approval, but L2/L3 are RPC subprocesses. Pi RPC can emit extension UI requests, but some parent process must forward them to the interactive L1 session and route the answer back.

Specify the approval broker:

- L2 emits gate request
- L1 displays confirmation
- L1 writes approval/denial file or RPC response
- L2 resumes paused run

Without this, gates may hang or auto-timeout.

### R. Build order is now too ambitious

Chains, verifier sibling, coms sockets, presence, telemetry, GC, schema migration, prompt hashing, and distribution are all good ideas — but they are not MVP.

MVP should be brutally small:

1. filesystem discovery + tiny registry
2. Hiring Team seed files
3. L1 dispatch to L2 using correct Pi primitives
4. L2 spawn L3 with `--no-builtin-tools` wrapper tools
5. path scope + atomic message files + result delivery
6. local scribe for plan/retro/outbox
7. only then add presence, chains, verifier, telemetry

The system should prove one team can safely do one narrow task before adding Dan-style advanced modes.
