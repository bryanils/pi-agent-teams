# pi-agent-teams

Design specification for a self-improving, three-layer agent team system built on top of the Pi coding agent (`@earendil-works/pi-coding-agent`).

This is a **design and operating manual**, not yet code. The goal is to describe an architecture so that each agent at every layer holds the minimum context required to do its job well, accumulates durable domain knowledge over time, and the system as a whole can grow new teams on demand.

## Read in this order

| # | File | Purpose |
|---|------|---------|
| 00 | [`00-ARCHITECTURE.md`](./00-ARCHITECTURE.md) | The three-layer model, mermaid diagram, the big picture |
| 01 | [`01-FILE-STRUCTURE.md`](./01-FILE-STRUCTURE.md) | On-disk layout for teams, members, knowledge, runs |
| 02 | [`02-CONTEXT-ENGINEERING.md`](./02-CONTEXT-ENGINEERING.md) | Progressive disclosure: what each layer sees and when |
| 03 | [`03-ROLES.md`](./03-ROLES.md) | L1 Orchestrator, L2 Team Lead, L3 Member — duties and limits |
| 04 | [`04-SELF-IMPROVEMENT.md`](./04-SELF-IMPROVEMENT.md) | Retro loop, lessons, domain map, knowledge rotation |
| 05 | [`05-HIRING-TEAM.md`](./05-HIRING-TEAM.md) | The meta-team that builds other teams |
| 06 | [`06-PI-PRIMITIVES.md`](./06-PI-PRIMITIVES.md) | How the design maps onto Pi extensions, RPC, skills |
| 07 | [`07-MESSAGE-PROTOCOL.md`](./07-MESSAGE-PROTOCOL.md) | File-based message contract between layers |
| 08 | [`08-LIFECYCLE.md`](./08-LIFECYCLE.md) | Spawn → plan → work → review → retro → retire |
| 09 | [`09-PROMPT-TEMPLATES.md`](./09-PROMPT-TEMPLATES.md) | Concrete system-prompt skeletons for every role |
| 10 | [`10-SCOPE-ENFORCEMENT.md`](./10-SCOPE-ENFORCEMENT.md) | Five-layer code-level enforcement of scope, tools, paths, isolation, diff |
| 11 | [`11-COMPARISON-AND-EXTENSIONS.md`](./11-COMPARISON-AND-EXTENSIONS.md) | Comparison vs IndyDevDan's published Pi patterns; chain mode, Verifier sibling, CONFIDENCE grades, `coms` sockets, damage-rules |
| 12 | [`12-COORDINATION.md`](./12-COORDINATION.md) | Cross-team and cross-Member presence channel; unix socket + claim files; handoffs and joint runs |
| 13 | [`13-OPERATIONS.md`](./13-OPERATIONS.md) | Runs GC, registry growth, telemetry, abort, token budget, schema migration, model rationale, Verifier cost, prompt integrity, read-only team flavour |
| 14 | [`14-ROLES-DETAILED.md`](./14-ROLES-DETAILED.md) | **Authoritative role-by-role spec.** Enterprise mapping, planner role (PM-equivalent), single-writer-per-file matrix, progressive disclosure cheat-sheet per role, default roster |

## Core ideas in one paragraph

A single **Orchestrator** sees only the user's request and a registry of teams. It hands work to a **Team Lead**, who sees only its team's mission and its own knowledge files. The Lead decomposes the task and spawns **Members**, each of which sees only one narrow job plus the slice of knowledge needed to do it. After every run, the Lead distills a retro into durable lessons. The first team is the **Hiring Team**: its job is to build new teams, which means if it is sharp, everything downstream inherits its sharpness. Every team owns a knowledge directory it reads from and writes to, so each team grows smarter at its own domain over time without polluting any other team's context.
