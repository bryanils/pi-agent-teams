# 00 — Architecture

## The three-layer model (system overview)

```mermaid
flowchart TD
    User([User])
    ORCH[L1 Orchestrator<br/>skill loaded into main pi<br/>routes only]

    subgraph TeamHiring[Hiring Team]
        HL[Lead]
        HSC[scribe]
        HAS[assembler]
        HW[spec-writer / seeder /<br/>simulator / packager]
    end

    subgraph TeamA[Team A — domain]
        AL[Lead]
        ASC[scribe]
        AW[workers]
    end

    subgraph TeamB[Team B — domain]
        BL[Lead]
        BSC[scribe]
        BW[workers]
    end

    User -->|task| ORCH
    ORCH -->|dispatch| HL
    ORCH -->|dispatch| AL
    ORCH -->|dispatch| BL

    HL -->|delegate| HW
    HL -->|delegate writes| HSC
    HL -->|delegate cross-team scan| HARC
    HARC -.->|proposals| HL

    AL -->|delegate work| AW
    AL -->|delegate writes| ASC

    BL -->|delegate work| BW
    BL -->|delegate writes| BSC

    HARC -. read-only .-> TeamA
    HARC -. read-only .-> TeamB
```

## Single-team anatomy (zoomed in)

```mermaid
flowchart LR
    UserMsg[task from L1]

    subgraph Team[any team]
        Lead[Lead<br/>thinks + delegates<br/>never writes]
        Scribe[scribe<br/>sole writer of team files]
        Worker1[worker A]
        Worker2[worker B]
    end

    subgraph Knowledge[team knowledge dir]
        TeamLevel[(lessons / domain-map<br/>conventions / glossary)]
        PerRoleA[(per-role/A.md)]
        PerRoleB[(per-role/B.md)]
        Refs[(refs/ on-request)]
    end

    SrcA[/source files A scope/]
    SrcB[/source files B scope/]
    Outbox[/outbox &lt;runId&gt;.md/]
    Retro[/runs/&lt;id&gt;/retro.md/]

    UserMsg --> Lead

    Lead -->|spawn w/ assignment| Worker1
    Lead -->|spawn w/ assignment| Worker2
    Lead -->|spawn w/ payload| Scribe

    Worker1 -->|edit scoped| SrcA
    Worker2 -->|edit scoped| SrcB
    Worker1 -. own writes only .-> PerRoleA
    Worker2 -. own writes only .-> PerRoleB

    Scribe -->|atomic write| TeamLevel
    Scribe -->|atomic write| Retro
    Scribe -->|atomic write| Outbox

    TeamLevel -. tier-2 always-on .-> Lead
    Refs -. tier-3 on-request .-> Lead
    PerRoleA -. tier-2 for role A .-> Worker1
    PerRoleB -. tier-2 for role B .-> Worker2
```

## Single-write-owner rule (the central invariant)

Every file has exactly one role-owner. No file has two writers. No role writes outside its named domain.

```mermaid
flowchart LR
    Lead[Lead]
    Planner[planner]
    Worker[worker]
    Scribe[scribe]
    ScribeCT[scribe in cross_team_scan mode<br/>Hiring only]

    Lead -. NEVER writes .- X[(no files)]
    Planner -->|writes| Assignments[(runs/&lt;id&gt;/assignments/*.md)]
    Worker -->|writes| Src[(source files in own scope.write)]
    Worker -->|own notes| PerRole[(knowledge/per-role/&lt;role&gt;.md<br/>only its own)]
    Scribe -->|writes| Team[(knowledge: lessons<br/>domain-map / conventions / glossary<br/>retro / plan / outbox)]
    Archivist -->|writes| Hiring[(_hiring/knowledge/<br/>anti-patterns.md<br/>successful-teams.md)]

    style Lead fill:#fee
    style Planner fill:#efe
    style Worker fill:#efe
    style Scribe fill:#efe
    style Archivist fill:#efe
```

| Role | Owns writes to | Reads from |
|------|----------------|------------|
| L1 Orchestrator | `~/.pi/agent/orchestrator/mental-model.md` (its only write) | filesystem-scanned team list (injected by code) + team outboxes |
| L2 Lead | nothing | own knowledge dir, in-flight results |
| L3 planner | `runs/<id>/assignments/*.md` (one per Member) | team's `lead.md`, knowledge, prior retros |
| L3 worker | source files in own assignment `scope.write`; own `per-role/<own-role>.md` | own assignment, injected knowledge |
| L3 scribe | team knowledge files (lessons / domain-map / conventions / glossary), retros, plans, outbox | Lead-supplied payload only |
| L3 scribe in `cross_team_scan` mode (Hiring only) | `_hiring/knowledge/anti-patterns.md`, `_hiring/knowledge/successful-teams.md` | cross-team retros (read-only exception, scoped to this payload kind) |
| L3 verifier (optional) | nothing | observed Member's session.jsonl |

Five writer classes plus two non-writers (Lead, verifier). Concurrent-writer races are impossible by construction — each file's owner is unique.

## What each layer is and is not

| Layer | Knows | Does not know | Survives between runs? |
|------|-------|---------------|------------------------|
| **L1 Orchestrator** | The user's current request, list of teams, each team's one-line mission | Anything about how a team does its work, any source file, any tool list | Yes — orchestrator skill stays loaded in the user's main pi session for the duration of team work |
| **L2 Team Lead** | Its team mission, member roster, full path to its own knowledge dir, last N retros | Other teams' internals, files outside its declared domain | Yes — one session per active team |
| **L3 Member** | Exactly one task brief, the knowledge slice the Lead chose to inject, an allowlist of tools | The team's full knowledge base, other members' work, prior tasks | No — spawned per task, killed after delivery |

## Data and control flow at a glance

1. **Request enters at L1.** Orchestrator classifies it: which team, or do we need a new team?
2. **If no team fits → Hiring Team is dispatched.** It produces a new team's files and registers it. Control returns to L1.
3. **L1 hands the task to the right L2.** It passes a structured task envelope, nothing more.
4. **L2 plans.** Reads its own knowledge, decomposes task into member assignments.
5. **L2 spawns L3 members in parallel where independent, sequential where dependent.** Each member gets only its slice.
6. **Members deliver structured results.** L2 reviews, may iterate, may spawn a fresh member for revision.
7. **L2 assembles the deliverable, writes a retro,** and returns the result to L1.
8. **L1 returns to the user.**
9. **Asynchronously, the Hiring Lead dispatches the scribe in `cross_team_scan` mode** to read cross-team retros and write distilled patterns into `_hiring/knowledge/anti-patterns.md` + `successful-teams.md`. Future teams the Hiring Team builds are seeded with what previous teams learned. Same single-writer invariant: the scribe is still the only writer; cross-team read access is a payload-scoped exception.

The whole system has one global invariant: **a layer never reads from a layer below it; a layer only reads from itself and from its own knowledge files**. Information flows up through delivery envelopes, never by direct inspection.

## The Hiring Team

Every other team is built by the Hiring Team. Sloppy Hiring Team → sloppy downstream teams. The Hiring Team is also the only team allowed to evolve the team-design schema itself. See [`05-HIRING-TEAM.md`](./05-HIRING-TEAM.md).
