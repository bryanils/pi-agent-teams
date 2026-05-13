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

- **Layers:** L1 Orchestrator (main pi session) → L2 Team Lead → L3 Members.
- **Lead never writes anything ever.** Pure thinker. Central invariant.
- **Single writer per file.** Each file has exactly one role-owner.
- **Worker writes own `knowledge/per-role/<own-role>.md`** (self single-writer).
- **Scribe** sole writer of team-level files (lessons, domain-map, conventions, glossary, retros, plans, outbox).
- **No separate archivist.** Scribe absorbed it via `cross_team_scan` payload (Hiring Team only).
- **Hiring Team = 4 workers:** spec-writer (opus high), knowledge-seeder (sonnet med), assembler (sonnet med), scribe (haiku/sonnet).
- **No install ceremony.** Files written directly to `~/.pi/agent/teams/<name>/`. `team.yaml` last = ready signal. `/reload` picks up.
- **No `_registry.json` file.** Filesystem IS registry. `ls ~/.pi/agent/teams/*/team.yaml`.
- **5-layer scope enforcement** (10-SCOPE-ENFORCEMENT.md): process / no-tools / picomatch path-glob / opt-in worktree / post-run git diff.
- **Coordination:** unix socket presence at `~/.pi/agent/presence/`. Claims w/ TTL. File-based fallback.
- **Cut from Hiring:** simulator (token waste), packager (no install).
- **L1 Orchestrator = SKILL, not extension.** Lives at `~/.pi/agent/skills/orchestrator/SKILL.md`. Main pi agent invokes skill when user signals team intent ("use our teams", "spawn a team", etc.). Skill injects prompt + tools (`list_teams`, `dispatch_team`, `request_new_team`) + registry lines into active session. Without skill loaded, main pi = regular coding agent. (User explicitly rejected "L1 = main pi session always-on" — wants on-demand skill activation.)
- **NOT modeling on `disler/pi-vs-claude-code`.** Different domain. Do not compare/contrast our design w/ disler's flat dispatcher pattern.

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

## Stale-refs sweep TODO (next session)

1. `14-ROLES-DETAILED.md`: remove `dispatch_archivist` Lead tool; absorb archivist into scribe `cross_team_scan`.
2. `_registry.json` refs in docs 02/03/08/13 → replace with "filesystem scan of `~/.pi/agent/teams/*/team.yaml`".
3. Critiques 2nd-pass A–E never addressed (Pi `--prompt-template` vs `--system-prompt`, `--skill` not always-on, `--no-tools` likely disables extension tools, CONFIDENCE/status enum split across docs, "this doc wins" anti-pattern).
4. Unify enum: `status: success|partial|failed` (03/04/07/08/09) vs `confidence: PERFECT|VERIFIED|PARTIAL|FEEDBACK|FAILED` (11). Doc 11 says CONFIDENCE wins.
5. Worker variants (builder/reviewer/scout/refactorer/tester/designer) only in 14-ROLES-DETAILED — user hasn't endorsed list.

## Models per role (locked)

| Role | Model | Thinking |
|------|-------|----------|
| L1 Orchestrator | sonnet | low |
| L2 Lead | opus | high |
| Hiring spec-writer | opus | high |
| Hiring knowledge-seeder | sonnet | medium |
| Hiring assembler | sonnet | medium |
| Scribe dumb writes | haiku | off |
| Scribe cross_team_scan | sonnet | medium |
| Generic worker write | sonnet | medium |
| Generic worker read-only | haiku | medium |
| Verifier sibling | haiku | medium |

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
