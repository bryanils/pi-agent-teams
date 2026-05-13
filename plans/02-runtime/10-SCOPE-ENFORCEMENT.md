# 10 — Scope Enforcement

Trust nothing the LLM says. Every scope rule in this system is enforced in code, in the extension layer, before any filesystem mutation reaches disk. The LLM's compliance is not a security boundary; the extension's code path is.

Five defensive layers, defense in depth. A Member must defeat all five to escape its assignment scope. By design, no single bug in any one layer is catastrophic.

## Threat model

Assumed adversarial behaviour from a Member LLM:

- Edits files outside `assignment.scope.write`.
- Reads files outside `assignment.scope.read` to harvest secrets or unrelated code.
- Runs arbitrary shell commands.
- Calls tools it was not granted.
- Lies in its `files_changed` field to hide what it actually did.
- Spawns child processes that bypass the parent extension.

Each behaviour is blocked by at least one of the five layers below. Two layers wherever feasible.

## Layer 1 — Process isolation

Every Member runs as its own `pi --mode rpc` subprocess. No shared memory with the Lead, no access to the Lead's session state. The OS process boundary is the first line.

Implementation: standard `child_process.spawn`. The Lead extension passes only what is needed via CLI args; nothing else crosses.

This layer prevents accidental cross-Member memory leaks. It does not prevent the Member from reading the filesystem or running tools. That is the job of layers 2–5.

## Layer 2 — Tool allowlist via `--no-tools` + extension-only registration

Pi's native `read`, `grep`, `find`, `ls`, `edit`, `write`, `bash` tools are **never registered** in a Member's process. The Member is spawned with `--no-tools`, which disables every built-in. The only tools that exist for the Member are the ones its `team-member` extension explicitly registers.

```bash
pi --mode rpc --no-tools \
  -e ~/.pi/agent/extensions/team-member \
  --prompt-template <member-prompt> \
  --skill <injected-knowledge-1> \
  ...
```

The extension reads the assignment file (`assignment.json`) at startup and registers wrapper tools based on `tool_allowlist`. A Member with `tool_allowlist: ["read", "edit"]` gets two tools: `read` and `edit`, both wrappers. It does not have `bash`, `grep`, or `write`, regardless of what its prompt suggests.

This blocks tool-name escape. The LLM can hallucinate calling `bash` all day; no `bash` tool exists in its tool catalog so Pi never dispatches the call.

## Layer 3 — Path-scope enforcement inside every wrapper tool

Every wrapper tool checks its target path against the assignment's scope before doing anything. The check is a glob match using `picomatch` semantics.

```ts
// inside team-member extension

import picomatch from "picomatch";
import path from "node:path";
import fs from "node:fs/promises";

const assignment = JSON.parse(await fs.readFile(process.env.PI_ASSIGNMENT, "utf8"));
const readMatchers = (assignment.scope.read ?? []).map(p => picomatch(p));
const writeMatchers = (assignment.scope.write ?? []).map(p => picomatch(p));
const forbidMatchers = (assignment.scope.forbid ?? []).map(p => picomatch(p));

const projectRoot = process.env.PI_PROJECT_ROOT;

function resolveAndCheck(file: string, mode: "read" | "write"): string {
  const abs = path.resolve(projectRoot, file);
  const rel = path.relative(projectRoot, abs);

  if (rel.startsWith("..") || path.isAbsolute(rel)) {
    throw new ScopeViolation(`path escapes project root: ${file}`);
  }

  if (forbidMatchers.some(m => m(rel))) {
    throw new ScopeViolation(`path matches forbid pattern: ${rel}`);
  }

  const matchers = mode === "read" ? readMatchers : writeMatchers;
  if (!matchers.some(m => m(rel))) {
    throw new ScopeViolation(`path not in scope.${mode}: ${rel}`);
  }

  return abs;
}

pi.registerTool({
  name: "edit",
  description: "Edit a file in your assignment's write scope.",
  parameters: Type.Object({
    file: Type.String(),
    old_string: Type.String(),
    new_string: Type.String(),
  }),
  async execute(_id, { file, old_string, new_string }) {
    const abs = resolveAndCheck(file, "write");        // <-- enforced here
    const content = await fs.readFile(abs, "utf8");
    if (!content.includes(old_string)) throw new Error("old_string not found");
    if ((content.split(old_string).length - 1) !== 1) throw new Error("old_string not unique");
    await fs.writeFile(abs, content.replace(old_string, new_string));
    return { content: [{ type: "text", text: `edited ${file}` }] };
  },
});
```

Three rejection cases:

1. **Path escapes project root.** `../../etc/passwd`, absolute paths to `/`, symlink traversal — all blocked at `path.relative()`.
2. **Path matches `forbid` pattern.** Explicit deny-list always wins, even if it also matches a `read`/`write` allow pattern.
3. **Path not in `scope.<mode>` allow patterns.** Default-deny.

`ScopeViolation` is thrown. The wrapper tool returns an error. Pi reports the error to the LLM as a tool-call failure. The LLM sees `"error: path not in scope.write: src/lib/secrets.ts"` and learns the boundary. It does not learn how to bypass it.

### Read-scope is enforced too

`read` and `grep` wrappers do identical scope checks against `scope.read`. A Member with `scope.read: ["src/server/vici/**"]` cannot `grep` `src/auth/*`. This contains information leaks; a buggy Member cannot accidentally exfiltrate the auth subsystem into its context.

`find` and `ls` wrappers restrict their root dir to a path inside `scope.read`. Calling `ls /` returns ScopeViolation.

### Symlinks

Wrappers `realpath` every target before the scope check. A symlink at `src/legal/link-to-secrets` pointing at `/etc/passwd` is resolved to `/etc/passwd` and rejected because it escapes the project root. Symlinks inside the project root that target inside the project root are allowed but the resolved path must still pass the glob check.

## Layer 4 — Optional filesystem sandbox via git worktree

For most teams, layers 1–3 (process isolation + tool allowlist + path-scope wrappers) plus layer 5 (post-run diff validation) are sufficient. Layer 3 rejects out-of-scope writes **before** any bytes hit disk, so a normal Member with a normal assignment never produces damage even without a worktree.

Worktree isolation is an **opt-in capability** for the small subset of cases where the additional containment is worth the overhead. The team's `team.yaml` may set `isolation: worktree` per member role; default is `isolation: none`.

When `isolation: worktree` is set, the Lead's `spawn_member` implementation:

1. Creates a fresh git worktree: `git worktree add ~/.pi/agent/teams/<team>/state/worktrees/<runId>-<role> HEAD`.
2. Spawns the Member with `--cwd <worktree-path>`. The wrappers' `projectRoot` env var points at the worktree.
3. On Member delivery, the Lead reviews the diff. If review passes, the Lead applies the worktree's diff to the parent branch (or composes its changes into the run's output). If review fails, the Lead deletes the worktree; nothing reaches the parent branch.

```ts
// team-lead extension
async function spawnMemberWithIsolation(role, assignment) {
  const isolation = assignment.isolation ?? "none";
  if (isolation === "worktree") {
    return spawnMemberInWorktree(role, assignment);
  }
  return spawnMemberInPlace(role, assignment);
}

async function spawnMemberInWorktree(role, assignment) {
  const teamDir = process.env.PI_TEAM_DIR;
  const worktree = path.join(teamDir, "state/worktrees", `${runId}-${role}`);
  await execa("git", ["worktree", "add", worktree, "HEAD"]);

  try {
    const result = await spawnMemberSubprocess(role, assignment, worktree);
    if (result.status !== "success") {
      return result;  // leave worktree for forensic review
    }
    await reviewAndApply(worktree, assignment);
    return result;
  } finally {
    await execa("git", ["worktree", "remove", worktree, "--force"]).catch(() => {});
  }
}
```

### When to opt into worktree isolation

Reach for `isolation: worktree` when at least one of these is true:

- The role has `requires_bash: true`. Bash is harder to sandbox at layer 3; worktree gives a hard floor.
- The role is allowed `write` (not just `edit`), since `write` creates new files and is harder to scope-check pre-flight than `edit`.
- The role is experimental or new — first runs of a brand-new team type benefit from the extra containment until retros confirm scope discipline.
- The team is operating on critical or hard-to-revert paths (database migrations, generated files, config that other systems depend on).
- Multiple writer Members run in parallel for the same run, and you want per-Member diff review before any merge.

Skip the worktree for the typical case: a Member with `tool_allowlist: ["read", "edit"]` and a narrow `scope.write` glob. Layer 3 makes the worktree redundant in that scenario; the overhead (~1–2s per spawn for `git worktree add` + remove, plus apply-back) buys nothing.

### What you still get without worktree

Even with `isolation: none`, the working tree is protected:

- **Layer 3 blocks out-of-scope writes before disk touch.** A Member trying to edit `src/lib/secrets.ts` outside its scope gets a `ScopeViolation` from the wrapper. No file is opened, no bytes written.
- **Layer 5 catches any anomaly post-run via `git diff`.** If a write somehow landed outside `scope.write`, the diff check fires. Recovery is per-file: `git checkout -- <out-of-scope-file>` reverts only the violating path, leaving in-scope changes intact. The run is marked `partial` or `failed`; user is notified.
- **User uncommitted work is not nuked.** No `git reset --hard`. Only the specific out-of-scope paths the Member touched are reverted. If the user had unrelated uncommitted changes in those exact files, the Lead surfaces the conflict to the user instead of overwriting.

### Risk tradeoff, honestly

Without worktree, the failure mode that survives layers 1–3 is: a bug in the wrapper code itself (e.g. a glob library mismatch) lets one write slip through. Layer 5 catches it post-hoc but the file was briefly in a bad state on disk. For most teams operating on source code under git, this is acceptable — `git checkout --` cleans up cheaply. For teams operating on stuff git cannot revert (running databases, external APIs, third-party state), worktrees do not help anyway and you should never have given the Member that tool in the first place.

## Layer 5 — Post-run diff validation

After the Member delivers, before the Lead accepts the result, the Lead runs a diff against the worktree (or the working copy, if `isolation: none` was somehow approved for a non-writer). For every changed file, the diff path is checked against `assignment.scope.write` using the same glob library as Layer 3.

```ts
async function reviewAndMerge(worktree: string, assignment: Assignment) {
  const { stdout: changed } = await execa("git", ["-C", worktree, "diff", "--name-only", "HEAD"]);
  const files = changed.split("\n").filter(Boolean);

  const writeMatchers = (assignment.scope.write ?? []).map(p => picomatch(p));
  for (const f of files) {
    if (!writeMatchers.some(m => m(f))) {
      throw new ScopeViolation(`Member changed out-of-scope file: ${f}`);
    }
  }

  // also verify the Member's reported files_changed matches the actual diff
  const reported = new Set(assignment.deliveredResult.files_changed);
  const actual = new Set(files);
  if (![...reported].every(f => actual.has(f)) || ![...actual].every(f => reported.has(f))) {
    throw new ScopeViolation(`files_changed mismatch — reported=${[...reported]} actual=${[...actual]}`);
  }

  await execa("git", ["-C", PROJECT_ROOT, "merge", "--no-ff", `worktree/${role}-${runId}`]);
}
```

Two checks:

1. **Every actual diff file is in `scope.write`.** Catches a Member that found a Layer 3 bypass.
2. **`files_changed` reported by Member matches actual diff.** Catches a Member that lied — same number of touched files in both directions, same exact paths. Either side missing or extra → fail.

A ScopeViolation here means: discard the worktree, mark the run failed, surface the violation to the Lead's retro as a critical lesson, and surface it to the Hiring Team's scribe (cross_team_scan) for cross-team pattern detection.

## Bash specifically

`bash` is **denied by default** for every Member. The team-member extension never registers `bash` unless the assignment's `tool_allowlist` explicitly contains it. Even then:

1. The team's `team.yaml` for that role must declare `requires_bash: true`.
2. The role must have `isolation: worktree`.
3. The packager warns at install time, requiring user acknowledgement.

The third condition (`isolation: worktree`) is the one place worktrees stay mandatory: bash is too coarse to scope-check pre-flight, so a worktree is the floor under it.

Even with all three, the bash wrapper applies these constraints:

- `cwd` is forced to the worktree path; the LLM cannot override.
- The first token of the command is checked against a per-role binary allowlist (e.g. `["git", "node", "bun"]`); other binaries return ScopeViolation.
- Shell metacharacters that change directory or invoke other shells (`cd /`, `;`, `&&`, `|`, backticks, `$(...)`, `>(...)`) are detected by a parser pass; commands using them are rejected unless the role declares `allow_shell_composition: true`.
- All bash invocations are logged to `runs/<runId>/bash.log` with full command, stdout, stderr, exit code.

This is not airtight — `bash` is inherently dangerous and a sufficiently adversarial LLM can find composition tricks. The defense is: very few roles ever get bash, those that do run only in worktrees, and the logs are reviewed by the Lead post-run.

## Why these five together, not just one

| Layer | Defeats | Survives if Lower Layers Bypassed? |
|------|---------|-------------------------------------|
| 1. Process isolation | Memory cross-contamination | n/a |
| 2. Tool allowlist | Hallucinated tool calls | Layer 3 still required for granted tools |
| 3. Path-scope wrapper | Out-of-scope reads/writes | Layer 4 contains damage to worktree |
| 4. Worktree sandbox (opt-in) | Worst-case escape via Layer 3 bug for high-risk roles | Layer 5 still catches mismatch |
| 5. Diff validation | Lying Member | Catches even if Layers 2–4 all somehow passed |

The valuable property is that each layer catches a different failure mode. A bug in glob matching (layer 3) is caught either by the optional worktree (layer 4, when enabled) or post-hoc by the diff check (layer 5). A worktree merge that fires too eagerly is caught by the diff check. A bypass of all of layers 2–4 still produces a `files_changed` lie that layer 5 detects.

For routine teams without layer 4 enabled, the chain is 1 → 2 → 3 → 5. Layer 3 (pre-flight path check) plus Layer 5 (post-run diff + revert specific files) is the working baseline. Layer 4 is added when extra containment is worth the spawn-time cost.

## Configuration in `team.yaml`

The scope schema lives in the assignment, but reasonable defaults come from `team.yaml`:

```yaml
members:
  - role: schema-validator
    tools: [read, edit]                       # tool_allowlist
    isolation: none                           # default; worktree is opt-in
    scope-defaults:
      read: [src/types/forms/**, src/server/**]
      write: [src/types/forms/**]
      forbid: [**/secrets.ts, **/.env*]
    requires_bash: false
    requires_user_approval: false
```

The Lead may **narrow** these defaults per assignment but cannot widen them. A Lead trying to widen scope at spawn time fails the `team-lead` extension's pre-spawn validator.

## What the LLM sees

A Member that calls `edit src/lib/secrets.ts` when its scope is `src/types/forms/**` sees this in its tool-result stream:

```
tool: edit
status: failed
error: ScopeViolation: path not in scope.write: src/lib/secrets.ts
       Your assignment's scope.write is [src/types/forms/**].
       If you believe this file is required, call message_lead with reason='scope_concern'.
```

The Member is taught the boundary and the legitimate escape hatch (ask the Lead). The Lead can choose to widen scope by spawning a fresh Member with a different assignment, or decline.

## What gets logged

Every ScopeViolation is logged structurally:

```json
{
  "ts": "2026-05-12T14:21:09.111Z",
  "runId": "...",
  "member": "schema-validator",
  "layer": 3,
  "tool": "edit",
  "attempted_path": "src/lib/secrets.ts",
  "scope_write": ["src/types/forms/**"],
  "scope_forbid": []
}
```

The Hiring Team's scribe (cross_team_scan) treats repeated ScopeViolations as a strong signal. A team that produces frequent layer-3 violations from a particular role probably needs that role's scope-defaults widened — or the role's prompt rewritten to clarify what it should never try.

## Things this does not protect against

- **A buggy Pi version.** If Pi itself violates `--no-tools` by registering a tool anyway, layer 2 fails. Verified periodically by an integration test.
- **A buggy team-member extension.** If a wrapper tool forgets to call the scope check, layer 3 fails for that one tool. Mitigated by a single `scopedExecute()` helper that every wrapper must use, and an extension lint that rejects any registered tool whose `execute` does not call it.
- **Filesystem races.** A Member reading a file that the user is also editing might see partial content. Out of scope; assume single-writer.
- **Network exfiltration.** No wrapper here blocks DNS, HTTPS, etc. If a Member has network access via a tool, scope only protects local files. Lock down network at the tool level instead — and never grant `fetch`, `curl`, or similar tools to Members by default.

## Implementation order

When building the extensions:

1. Layer 1 is free (already done by `spawn`).
2. Layer 2 takes one CLI flag.
3. Layer 3 is the bulk of the team-member extension. Do this before any writer Member runs.
4. Layer 5 is two `git diff` calls + per-file `git checkout --`; trivial. Add to the Lead immediately.
5. Layer 4 (worktrees) is added when the first team needs `requires_bash: true` or experimental opt-in for new teams.

The packager (Hiring Team) refuses to register any team whose Members have write tools until layers 2, 3, and 5 are live. Layer 4 is only required when a team's `team.yaml` actually opts into it (or for any role with `requires_bash: true`).
