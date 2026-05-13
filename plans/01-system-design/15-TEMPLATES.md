---
name: hiring-role-templates
description: Generalized role templates the Hiring Team's spec-writer adapts when designing a new team. Loaded into the Hiring Team's context at spawn so the spec-writer never starts from a blank slate. Each template is a starting point — spec-writer modifies tools, scope, and mission to fit the specific team being built.
---

# 15 — Role Templates

Templates the Hiring Team uses as **starting points** when designing a new team. Not final roles. Spec-writer reads the user's team description and adapts the relevant templates: specializes the name, narrows the mission, picks the right tool subset, adjusts the scope shape, edits the system-prompt body.

## How templates are loaded (progressive disclosure)

This file is a **Pi skill** loaded via `--skill <path>` at spawn time. Per Pi's skill model, only the skill `name` + `description` (from this file's frontmatter) appears in startup context. Full body is loaded by the model only when it invokes the skill.

The team-lead extension passes `--skill .../15-TEMPLATES.md` to every Hiring agent spawn (Hiring Lead and each Hiring worker, especially `spec-writer`).

The Hiring Lead's `system-prompt.md` and the `spec-writer`'s `system-prompt.md` include a line directing them to load this skill at the appropriate moment:

> When you are designing a new team or considering which roles a new team needs, load the `hiring-role-templates` skill. Read it once per design pass and refer to its templates as starting points. Do NOT load it for unrelated work.

Always-on context stays minimal (≤200-word `essentials.md` only). Templates are reached for on demand. This file may grow without inflating every spawn's startup cost.

## Universal templates (every team gets these)

These three exist on every team. The Hiring spec-writer always emits exactly one of each.

### `lead`

- **Mission.** Decompose the task, write `plan.md` + `assignments/<role>.md` directly, spawn workers, review results, write `retro.md`, promote durable findings via scribe dispatch, write `outbox/<runId>.md`.
- **Never writes code.** Read-only on source (`read`, `grep`, `find`, `ls`). Write tools scoped to coordination paths only.
- **Tools.** `read`, `grep`, `find`, `ls`, `write_plan`, `write_assignment`, `spawn_worker`, `read_result`, `message_member`, `write_retro`, `dispatch_scribe`, `deliver`, `append_self_note`.
- **Adapt for team.** Mission sentence + decomposition style (sequential vs parallel-heavy) + which Tier-2 skills to register.

### `scribe`

- **Mission.** Sole writer of `knowledge/*.md` for this team. Receives structured payload from Lead, writes atomically, exits.
- **Tools.** `read`, `write_atomic` (scoped to this team's `knowledge/`), `append_self_note`, `deliver_result`.
- **Adapt for team.** Generally not — scribe is the same across teams. Only adjusts which knowledge files exist for this team's domain.

### `worker` (generic)

- **Mission.** Execute one assignment, write source files in `scope.write`, deliver result.
- **Tools.** Depends on assignment; default `read`, `edit`, `message_lead`, `append_self_note`, `deliver_result`.
- **Adapt for team.** Almost always specialized into a domain template below — the bare `worker` is fallback only.

## Domain templates (Hiring picks from these, adapts as needed)

Each domain template is a **starting persona** with a default mission, tool set, and scope shape. The spec-writer renames it to fit the specific team (e.g. `frontend-engineer` → `react-component-author` for a React-specific team) and narrows tools/scope to the team's `owner-files`.

### `reviewer`

- **Role kind.** Read-only critic.
- **Mission.** After the team's writers deliver, go back through the team's work and confirm: assignment requirements met, conventions followed, no scope violations, no obvious quality issues. Surface findings to the Lead. Does not edit.
- **Tools.** `read`, `grep`, `find`, `ls`, `message_lead`, `append_self_note`, `deliver_result`.
- **Scope shape.** `read` covers the team's `owner-files` + anything the writers touched in this run. `write` empty.
- **When to include.** Any team where work needs an independent quality check before delivery — i.e. most teams that mutate source. Skip for tiny single-file teams.
- **Adapt.** Define what "good" looks like for this team's domain (e.g. accessibility checks for frontend, query-plan review for backend).

### `frontend-engineer`

- **Role kind.** UI / client-side writer.
- **Mission.** Implement client-side code: components, routes, styling, browser-side state, accessibility.
- **Tools.** `read`, `edit`, `message_lead`, `append_self_note`, `deliver_result`.
- **Scope shape.** `read`/`write` constrained to the team's frontend `owner-files` (e.g. `src/components/**`, `src/routes/**`, `src/styles/**`).
- **When to include.** Teams that touch any user-facing UI.
- **Adapt.** Narrow to a specific framework (React, Vue, Svelte) or a specific app surface (admin UI, marketing site, settings page).

### `backend-engineer`

- **Role kind.** Server-side writer.
- **Mission.** Implement server code: API handlers, validators, integrations, business logic, data access.
- **Tools.** `read`, `edit`, `message_lead`, `append_self_note`, `deliver_result`.
- **Scope shape.** `read`/`write` constrained to the team's backend `owner-files` (e.g. `src/server/**`, `src/api/**`, `src/handlers/**`).
- **When to include.** Teams that touch server logic, APIs, or data flow.
- **Adapt.** Narrow to a specific runtime (Node, Bun, Python), a specific framework, or a specific service boundary.

### `qa-engineer`

- **Role kind.** Test author + automation.
- **Mission.** Write unit / integration / regression tests for the code the team produces. Two flavors:
  - Manual-QA flavor: walks through scenarios, files findings, no code.
  - Automation flavor: writes test files, runs the suite via a scoped bash wrapper.
- **Tools.** `read`, `edit` (scoped to test files), optional `bash` (test runner only, regex-gated by `damage-control-rules.yaml`), `message_lead`, `append_self_note`, `deliver_result`.
- **Scope shape.** `read` covers what's being tested. `write` covers the matching test paths (e.g. `**/__tests__/**`, `**/*.test.ts`).
- **When to include.** Any team where tests must land alongside source.
- **Adapt.** Specify which test framework (Vitest, Jest, Playwright, Pytest) and which test layer (unit / integration / e2e). May split into two roles (`unit-tester` + `integration-tester`) for QA-heavy teams.

### `devops-engineer`

- **Role kind.** Infrastructure / pipeline writer.
- **Mission.** CI/CD pipelines, deploy configs, infra-as-code, container/image build files.
- **Tools.** `read`, `edit`, optional `bash` (gated), `message_lead`, `append_self_note`, `deliver_result`.
- **Scope shape.** `read`/`write` scoped to `.github/**`, `infra/**`, `docker/**`, `*.Dockerfile`, etc.
- **When to include.** Teams owning deployment or build pipelines. Rarely on app-level teams.
- **Adapt.** Specify the target platform (GitHub Actions, GitLab, CircleCI; AWS, GCP, Fly.io, Vercel).

### `ui-ux-designer`

- **Role kind.** Read-only designer (produces design docs, not code).
- **Mission.** Layout, accessibility, visual polish. Produces a design doc or wireframe spec; does not edit source.
- **Tools.** `read`, `grep`, `find`, `ls`, `write` (scoped to `design/**` only), `message_lead`, `append_self_note`, `deliver_result`.
- **Scope shape.** Read covers all UI source. Write covers a `design/` directory in the team's `owner-files`.
- **When to include.** Teams building or redesigning UI where look/feel matters as much as code.
- **Adapt.** Specify the design output format (Figma export, ASCII mockup, design tokens).

### `full-stack-engineer`

- **Role kind.** Broad-scope writer covering frontend + backend.
- **Mission.** End-to-end feature work that crosses the client/server boundary. Common at small teams or for small features where splitting roles would create artificial coordination overhead.
- **Tools.** `read`, `edit`, `message_lead`, `append_self_note`, `deliver_result`.
- **Scope shape.** Combined frontend + backend owner-files.
- **When to include.** Sparingly. Only when a feature is small enough that one role doing both is cleaner than two roles coordinating.
- **Adapt.** Specify the feature shape so the role's system prompt has a sharp focus.

## Specialist roles beyond these templates

When the user describes a team that needs a role no template fits (e.g. `query-plan-optimizer`, `localization-engineer`, `payment-integration-author`), the Hiring spec-writer **invents the role from scratch**: writes the role's name, mission, tool set, and scope shape from the user's description plus any relevant patterns in `_hiring/knowledge/successful-teams.md`.

Specialists are the norm, not the exception. Templates exist to keep common cases consistent, not to constrain what the spec-writer can build.

In a future iteration (post-MVP), the Hiring Lead and orchestrator may have a `web_search` tool so they can look up how an industry team is typically composed for an unfamiliar domain (e.g. "what roles does a security-engineering team have?") and design specialists informed by that. For MVP, the spec-writer relies on its own knowledge and accumulated `successful-teams.md`.

## How spec-writer applies templates (canonical flow)

1. Read the user's team description.
2. Identify which templates fit: always emit `lead` + `scribe`; pick from worker templates by domain match.
3. For each picked template: copy its starting persona, then **adapt**:
   - Rename to fit the team (e.g. `frontend-engineer` → `tanstack-route-author`).
   - Narrow `tools` to what this team actually needs.
   - Narrow `scope-defaults.read/write` to fit `team.yaml.owner-files`.
   - Edit the system-prompt body to add domain-specific rules and remove anything irrelevant.
4. For roles no template fits: invent from scratch.
5. Write each role's `agents/<role>/system-prompt.md` first, then write `team.yaml` last (the ready signal).

## Templates are not law

The Hiring Lead is allowed to override any template if the user's instructions or the team's domain require it. Templates are starting points; the Hiring Lead is the final authority on what each team's roster looks like.
