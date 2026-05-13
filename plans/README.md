# pi-agent-teams

Design specification for a self-improving, three-layer agent team system built on top of Pi coding agent (`@earendil-works/pi-coding-agent`).

This is a **design and operating manual**, not yet code.

## Plan map

### 00 — Overview

| # | File | Purpose |
|---|------|---------|
| 00 | [`00-ARCHITECTURE.md`](./00-overview/00-ARCHITECTURE.md) | Three-layer model and big picture |
| — | [`CHART.md`](./00-overview/CHART.md) | Mermaid architecture chart |

### 01 — System design

| # | File | Purpose |
|---|------|---------|
| 01 | [`01-FILE-STRUCTURE.md`](./01-system-design/01-FILE-STRUCTURE.md) | On-disk layout |
| 02 | [`02-CONTEXT-ENGINEERING.md`](./01-system-design/02-CONTEXT-ENGINEERING.md) | Progressive disclosure |
| 03 | [`03-ROLES.md`](./01-system-design/03-ROLES.md) | L1/L2/L3 duties and limits |
| 14 | [`14-ROLES-DETAILED.md`](./01-system-design/14-ROLES-DETAILED.md) | Role-by-role spec and ownership matrix |
| 04 | [`04-SELF-IMPROVEMENT.md`](./01-system-design/04-SELF-IMPROVEMENT.md) | Retro and knowledge loop |
| 05 | [`05-HIRING-TEAM.md`](./01-system-design/05-HIRING-TEAM.md) | Meta-team that builds teams |
| 15 | [`15-TEMPLATES.md`](./01-system-design/15-TEMPLATES.md) | Role templates Hiring picks from (Tier-2 skill) |

### 02 — Runtime design

| # | File | Purpose |
|---|------|---------|
| 06 | [`06-PI-PRIMITIVES.md`](./02-runtime/06-PI-PRIMITIVES.md) | Pi extension/RPC/skill mapping |
| 07 | [`07-MESSAGE-PROTOCOL.md`](./02-runtime/07-MESSAGE-PROTOCOL.md) | File-based message contract |
| 08 | [`08-LIFECYCLE.md`](./02-runtime/08-LIFECYCLE.md) | Spawn → plan → work → review → retro |
| 09 | [`09-PROMPT-TEMPLATES.md`](./02-runtime/09-PROMPT-TEMPLATES.md) | Prompt skeletons |
| 10 | [`10-SCOPE-ENFORCEMENT.md`](./02-runtime/10-SCOPE-ENFORCEMENT.md) | Tool/path/scope isolation |

### 03 — Operations

| # | File | Purpose |
|---|------|---------|
| 12 | [`12-COORDINATION.md`](./03-operations/12-COORDINATION.md) | Presence, claims, handoffs |
| 13 | [`13-OPERATIONS.md`](./03-operations/13-OPERATIONS.md) | GC, telemetry, abort, migrations |

### 04 — Future / post-MVP

| # | File | Purpose |
|---|------|---------|
| 11 | [`11-COMPARISON-AND-EXTENSIONS.md`](./04-future/11-COMPARISON-AND-EXTENSIONS.md) | Optional advanced modes |

### 99 — Reference

| File | Purpose |
|------|---------|
| [`_design-decisions.md`](./99-reference/_design-decisions.md) | Locked decisions and stale refs |
| [`_pi-primitives-reference.md`](./99-reference/_pi-primitives-reference.md) | Verified Pi primitive notes |
| [`critiques.md`](./99-reference/critiques.md) | Critiques and risk notes |

## Read order

Start with 00, then 01–10. Read 12–13 for ops. Read 11 only after MVP. Use 99-reference for decision history.

## Core idea

L1 Orchestrator routes user intent to L2 Team Leads. Leads plan/review only. L3 workers execute narrow scoped tasks. Knowledge persists in files, not shared chat context.
