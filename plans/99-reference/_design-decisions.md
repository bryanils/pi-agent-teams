---
name: project-pi-agent-teams
description: Multi-session design of 3-layer agent team system on Pi Coding Agent. Docs in repo at pi-agent-teams/. Handoff slug save-research-agent-teams.
metadata: 
  node_type: memory
  type: project
  originSessionId: b6da7962-f339-403d-81d0-0a809133878f
---

3-layer agent team system on top of Pi Coding Agent (`@earendil-works/pi-coding-agent`, repo `github.com/earendil-works/pi`).

**Why:** User designing reusable agent team framework. Pi ships no sub-agents by design — build via extensions + RPC. User drives role-by-role; do NOT spawn broad-search agents.

**How to apply:** All design lives in `pi-agent-teams/` (17 files: 00-14 + critiques.md + README.md). Resume via `/resume-handoff save-research-agent-teams`. Never recreate work captured there.

## Locked decisions (do not redebate without reason)

- **Layers:** L1 Orchestrator (main pi session) → L2 Team Lead → L3 workers (incl. scribe).
- **Lead never writes CODE.** Lead writes its own coordination artifacts directly: `runs/<id>/plan.md`, `assignments/<role>.md`, `retro.md`, `outbox/<runId>.md`, and `agents/lead/notes.md`. Lead has no `edit` on source. (Older rule "Lead never writes anything ever" was overreach; the real invariant is "no code".)
- **Single writer per file.** Every file has exactly one role-owner.
- **Each agent owns its own `agents/<role>/notes.md`.** Append-only, single-writer-per-file = the agent itself. Notes are never co-written; sharing across roles or runs flows through scribe → team-level knowledge.
- **Per-agent dir layout:** `agents/<role>/system-prompt.md` (locked) + `agents/<role>/notes.md` (agent's own self-improvement). NOT `members/<role>.md`, NOT `knowledge/per-role/<role>.md` (dead naming).
- **`system-prompt.md` is write-once at team creation** by Hiring spec-writer OR by user when bootstrapping. After creation, only the user edits these. No agent — Hiring or otherwise — modifies a `system-prompt.md` at runtime.
- **Scribe** is sole writer of team-level knowledge files only: `essentials.md`, `lessons.md`, `domain-map.md`, `conventions.md`, `glossary.md`, `refs/*`. NOT `plan.md`, NOT `retro.md`, NOT `outbox/*` — those are Lead's.
- **5-file team knowledge with two-tier progressive disclosure.**
  - Tier-1 always-on: `knowledge/essentials.md` (≤200 words), auto-appended by team-lead extension to every spawn's system prompt.
  - Tier-2 on-demand (Pi skills): `domain-map.md`, `conventions.md`, `lessons.md`, `glossary.md`, `refs/*`, plus each agent's own `notes.md`.
- **No separate archivist role.** Cross-team learning = Hiring scribe dispatched in `cross_team_scan` payload mode. Reads every team's retros + lessons; writes only `_hiring/knowledge/anti-patterns.md` + `successful-teams.md`. **Deferred to post-MVP.**
- **Hiring Team = lead + 4 workers:** spec-writer, knowledge-seeder, assembler, scribe.
- **No install ceremony.** Files written directly to `~/.pi/agent/teams/<name>/`. `team.yaml` last = ready signal. `/reload` picks up.
- **No `_registry.json` file.** Filesystem IS registry. `ls ~/.pi/agent/teams/*/team.yaml`.
- **5-layer scope enforcement** (10-SCOPE-ENFORCEMENT.md): process / no-builtin-tools / picomatch path-glob / opt-in worktree / post-run git diff.
- **Coordination:** unix socket presence at `~/.pi/agent/presence/`. Claims w/ TTL. File-based fallback.
- **Cut from Hiring:** simulator (token waste), packager (no install).
- **L1 Orchestrator = SKILL, not extension.** Lives at `~/.pi/agent/skills/orchestrator/SKILL.md`. Main pi agent invokes skill when user signals team intent ("use our teams", "spawn a team", etc.). Skill injects prompt + tools (`list_teams`, `spawn_team_lead`, `await_team`, `request_new_team`) + registry lines into active session. Without skill loaded, main pi = regular coding agent. (Live setup at `/home/bryan/.pi/agent/extensions/agent-teams/` uses an extension form combining skill + tools — either packaging works.)
- **ChatGPT-only.** No Anthropic models in any doc or template (Anthropic ToS forbids using a paid Claude subscription in a non-Anthropic agent harness). Build targets ChatGPT variants only.
- **No model IDs in design docs.** At team creation the Hiring assembler prompts the user (via extension UI) to pick from Pi's available models per agent; selections land in `team.yaml`. A `team-config <team-name>` command reopens the picker post-creation. Default heuristic: workers smaller, Leads larger; user is free to override.
- **No `_registry.json` file.** Filesystem IS registry. `ls ~/.pi/agent/teams/*/team.yaml`.
- **Pi primitives (verified against live setup at `/home/bryan/.pi/agent/extensions/agent-teams/index.ts`):**
  - Spawn isolation: `--no-context-files --no-extensions --no-skills --no-prompt-templates --no-builtin-tools`.
  - System prompt: `--system-prompt <text>` (read role + append `essentials.md` before spawn).
  - On-demand knowledge: `--skill <path>` repeated per knowledge file.
  - Tool allowlist: `--tools <wrapper-csv>` after registering extension wrappers.
  - Session: use Pi's normal session system. Spawned agents write a lightweight `runs/<runId>/session-refs/<role>.json` pointing at `ctx.sessionManager.getSessionFile()`. Do not duplicate sessions under `.pi/project`.
  - Brief: `-p <prompt>` (no inbox file; brief rides the spawn call).
  - Earlier docs said `--no-tools` and `--prompt-template`; both wrong for this purpose. Locked.
- **NOT modeling on `disler/pi-vs-claude-code`.** Borrowed primitives (CONFIDENCE grades, damage-control-rules, chains, verifier sibling, coms) live in `11-COMPARISON-AND-EXTENSIONS.md` as standalone extension specs, post-MVP. Do not compare/contrast our design with disler's flat dispatcher pattern in any doc.

## Open question (current session entry point)

Orchestrator-level "company docs" role. 5 candidate docs:
1. Master team index — auto-gen from `team.yaml` scan, no LLM
2. System-wide changelog — LLM synthesis, periodic
3. User-facing README — "what can system do," LLM on team-add events
4. Cross-team retros digest — weekly LLM summary
5. Onboarding doc — rare LLM

Three options:
- A) Orchestrator extension auto-gen index (1 only). No LLM. No role.
- B) Hiring scribe new payload `kind: "company_docs_refresh"` covers 2–4. No new role.
- C) Dedicated `company-docs` Member at L1.

Prior-session recommendation: **B if want >index** (reuses scribe, no new role).

## Stale-refs sweep DONE (2026-05-13 session)

The doc sweep applied user's clarifications across 00, 01, 02, 03, 04, 05, 06, 09, 11, 13, 14. Verifications:
- `grep -rn -i "opus\|sonnet\|haiku\|claude-\|anthropic" pi-agent-teams/` → empty.
- `grep -rn "members/<role\|per-role/" pi-agent-teams/` → empty.
- `grep -rn "vici-onboarding\|workspace-onboarding" pi-agent-teams/` → empty.
- Lead tools include `write_plan` / `write_assignment` / `write_retro` / `deliver` in 03 + 14.
- CONFIDENCE 5-grade adopted everywhere; old `status: success|partial|failed` removed.
- Per-agent dir layout `agents/<role>/{system-prompt.md, notes.md}` canonical in 00, 01, 03, 04, 05, 09, 14.
- Pi primitives corrected in 06: `--no-builtin-tools` + `--system-prompt <text>` + `--skill <path>` for on-demand + `--no-context-files --no-extensions --no-skills --no-prompt-templates` isolation.
- "This doc wins" anti-pattern removed from 11.

## Resolved (no more open items)

- Worker role names (builder / scout / reviewer / refactorer / tester / designer) in `14-ROLES-DETAILED.md` are illustrative only. Hiring spec-writer picks the actual roster per team from the user's description. No fixed global roster.
- Notes are never co-written. MVP rule: Lead does not spawn two workers of the same role concurrently — preserves single-writer per `agents/<role>/notes.md`. Sharing across roles or across runs flows through scribe → team-level knowledge.
- `cross_team_scan` deferred to post-MVP. Locked.

## Model tiering (heuristic only — actual IDs are user-selected via extension UI)

No model IDs locked anywhere. The picker UI may display this as a hint:

| Role | Suggested tier | Suggested thinking |
|------|----------------|--------------------|
| L1 Orchestrator | n/a (runs in user's main Pi session) | n/a |
| L2 Lead | largest | high |
| Hiring spec-writer | largest | high |
| Hiring knowledge-seeder | medium | medium |
| Hiring assembler | medium | medium |
| Scribe (any team) | smallest | off |
| Scribe in cross_team_scan mode (Hiring, post-MVP) | medium | medium |
| Generic worker (write) | medium | medium |
| Generic worker (read-only) | smallest | medium |
| Verifier sibling | smallest | medium |

User picks the actual Pi model per agent at team creation; selection is written into `team.yaml`. Hard rule of thumb: workers smaller than Lead; Lead smaller than spec-writer is fine.

## User-rejected approaches (do not re-propose)

- Honor-system path scope (must be code-enforced)
- Mandatory worktree for all writers (opt-in only)
- Simulator role
- Packager role + install ceremony
- Separate archivist role
- "Why X not Y" justification prose in docs

## Working preferences for this design

- Caveman mode active
- Write decisions to docs as they happen — don't wait for explicit "write it down"
- Stop creating new docs unless asked
- Role by role, position by position; Hiring Team in progress
- No backwards-compat shims

See also [[reference-pi-primitives]] for Pi CLI/RPC facts captured.
