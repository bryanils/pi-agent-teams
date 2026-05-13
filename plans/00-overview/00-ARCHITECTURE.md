# 00 — Architecture

## The three-layer model (system overview)

```mermaid
flowchart TD
    User([User])
    ORCH[L1 Orchestrator<br/>skill loaded into main pi<br/>routes only]

    subgraph TeamHiring[Hiring Team]
        HL[Lead]
        HSC[scribe<br/>+cross_team_scan mode<br/>post-MVP]
        HAS[assembler]
        HW[spec-writer / seeder]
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

    HL -->|spawn| HW
    HL -->|promote to knowledge| HSC

    AL -->|spawn| AW
    AL -->|promote to knowledge| ASC

    BL -->|spawn| BW
    BL -->|promote to knowledge| BSC

    HSC -. cross_team_scan read-only<br/>post-MVP .-> TeamA
    HSC -. cross_team_scan read-only<br/>post-MVP .-> TeamB
```

## Single-team anatomy (zoomed in)

```mermaid
flowchart LR
    UserMsg[task from L1<br/>rides spawn prompt]

    subgraph Team[any team]
        Lead[Lead<br/>thinks + writes plan/assignments/retro/outbox<br/>NEVER writes code]
        Scribe[scribe<br/>sole writer of team-level knowledge]
        Worker1[worker A]
        Worker2[worker B]
    end

    subgraph Knowledge[team knowledge dir]
        Essentials[(essentials.md<br/>≤200 words, always-on)]
        TeamLevel[(domain-map / conventions<br/>lessons / glossary<br/>on-demand skills)]
        NotesA[(agents/A/notes.md)]
        NotesB[(agents/B/notes.md)]
        NotesLead[(agents/lead/notes.md)]
        Refs[(refs/ on-demand)]
    end

    SrcA[/source files A scope/]
    SrcB[/source files B scope/]
    Plan[/runs/&lt;id&gt;/plan.md/]
    Assigns[/runs/&lt;id&gt;/assignments/*.md/]
    Retro[/runs/&lt;id&gt;/retro.md/]
    Outbox[/outbox/&lt;runId&gt;.md/]
    Results[/runs/&lt;id&gt;/results/*.md/]

    UserMsg --> Lead

    Lead -->|writes directly| Plan
    Lead -->|writes directly| Assigns
    Lead -->|writes directly| Retro
    Lead -->|writes directly| Outbox
    Lead -->|append-only| NotesLead

    Lead -->|spawn w/ assignment as prompt| Worker1
    Lead -->|spawn w/ assignment as prompt| Worker2
    Lead -->|promotion dispatch| Scribe

    Worker1 -->|edit scoped| SrcA
    Worker2 -->|edit scoped| SrcB
    Worker1 -->|deliver| Results
    Worker2 -->|deliver| Results
    Worker1 -. own append-only .-> NotesA
    Worker2 -. own append-only .-> NotesB

    Scribe -->|atomic write| Essentials
    Scribe -->|atomic write| TeamLevel

    Essentials -. tier-1 always-on .-> Lead
    Essentials -. tier-1 always-on .-> Worker1
    Essentials -. tier-1 always-on .-> Worker2
    TeamLevel -. tier-2 on-demand skill .-> Lead
    Refs -. tier-2 on-demand skill .-> Lead
    NotesA -. tier-2 on-demand for role A .-> Worker1
    NotesB -. tier-2 on-demand for role B .-> Worker2
```

## Single-write-owner rule (the central invariant)

Every file has exactly one role-owner. No file has two writers. No role writes outside its named domain.

```mermaid
flowchart LR
    Lead[Lead]
    Worker[worker]
    Scribe[scribe]
    ScribeCT[scribe in cross_team_scan mode<br/>Hiring only, post-MVP]

    Lead -. NEVER writes code .- NoCode[(source files)]
    Lead -->|writes coord| Coord[(plan.md / assignments/*.md<br/>retro.md / outbox/&lt;id&gt;.md)]
    Lead -->|own append-only| LeadNotes[(agents/lead/notes.md)]
    Worker -->|writes| Src[(source files in own scope.write)]
    Worker -->|writes| Results[(runs/&lt;id&gt;/results/&lt;own-role&gt;.md)]
    Worker -->|own append-only| WorkerNotes[(agents/&lt;own-role&gt;/notes.md)]
    Scribe -->|writes| Team[(knowledge: essentials.md / lessons.md<br/>domain-map.md / conventions.md / glossary.md)]
    ScribeCT -->|writes| Hiring[(_hiring/knowledge/<br/>anti-patterns.md<br/>successful-teams.md)]

    style Lead fill:#fee
    style Worker fill:#efe
    style Scribe fill:#efe
    style ScribeCT fill:#efe
```

| Role | Owns writes to | Reads from |
|------|----------------|------------|
| L1 Orchestrator | `~/.pi/agent/orchestrator/notes.md` (its only write) | filesystem-scanned team list (injected by code) + team outboxes |
| L2 Lead | `runs/<id>/plan.md`, `runs/<id>/assignments/<role>.md`, `runs/<id>/retro.md`, `outbox/<runId>.md`, own `agents/lead/notes.md` (never code, never `knowledge/`) | own team's `essentials.md` (auto-appended) + on-demand knowledge skills + in-flight results |
| L3 worker | source files in own `assignment.scope.write`; own `runs/<id>/results/<role>.md`; own `agents/<role>/notes.md` | own assignment, `essentials.md`, on-demand skills listed in `injected_knowledge` |
| L3 scribe | team knowledge files (`essentials.md` / `lessons.md` / `domain-map.md` / `conventions.md` / `glossary.md` / `refs/*`), own `agents/scribe/notes.md` | Lead-supplied payload + current contents of target file |
| L3 scribe in `cross_team_scan` mode (Hiring only, post-MVP) | `_hiring/knowledge/anti-patterns.md`, `_hiring/knowledge/successful-teams.md` | cross-team `retro.md` + `lessons.md` (read-only exception, scoped to this payload kind) |
| L3 verifier (optional) | nothing | observed worker's transcript stream |

Four writer classes plus one non-writer (verifier). Per-agent `notes.md` are single-writer (the agent itself). Concurrent-writer races are impossible by construction — each file's owner is unique.

## What each layer is and is not

| Layer | Knows | Does not know | Survives between runs? |
|------|-------|---------------|------------------------|
| **L1 Orchestrator** | The user's current request, list of teams, each team's one-line mission | Anything about how a team does its work, any source file, any tool list | Yes — orchestrator skill stays loaded in the user's main pi session for the duration of team work |
| **L2 Team Lead** | Its team mission, member roster, full path to its own knowledge dir, last N retros | Other teams' internals, files outside its declared domain | Yes — one session per active team |
| **L3 Member** | Exactly one task brief, the knowledge slice the Lead chose to inject, an allowlist of tools | The team's full knowledge base, other members' work, prior tasks | No — spawned per task, killed after delivery |

## Data and control flow at a glance

1. **Request enters at L1.** Orchestrator classifies it: which team, or do we need a new team?
2. **If no team fits → Hiring Team is dispatched.** It produces a new team's files and registers it. Control returns to L1.
3. **L1 hands the task to the right L2 as the spawn prompt.** No inbox file is written by L1 — the task brief rides the spawn call. The team-lead extension writes `runs/<runId>/task.md` for the audit trail.
4. **L2 plans.** Reads its always-on `essentials.md`, optionally loads on-demand knowledge skills, reads the relevant source, then writes `plan.md` and one `assignments/<role>.md` per planned worker — all directly.
5. **L2 spawns L3 workers in parallel where independent, sequential where dependent.** Each worker gets only its slice as the spawn prompt.
6. **Workers deliver structured results.** L2 reviews, may iterate, may spawn a fresh worker for revision.
7. **L2 assembles the deliverable, writes `retro.md` directly, dispatches the scribe for any team-knowledge promotions, then writes `outbox/<runId>.md` directly and exits.**
8. **L1 reads the outbox and returns to the user.**
9. **Post-MVP: the Hiring Lead dispatches its scribe in `cross_team_scan` mode** to read cross-team retros and write distilled patterns into `_hiring/knowledge/anti-patterns.md` + `successful-teams.md`. Future teams the Hiring Team builds are seeded with what previous teams learned. Same single-writer invariant: the scribe is still the only writer of its own files; cross-team read access is a payload-scoped exception.

The whole system has one global invariant: **a layer never reads from a layer below it; a layer only reads from itself and from its own knowledge files**. Information flows up through delivery envelopes, never by direct inspection.

## The Hiring Team

Every other team is built by the Hiring Team. Sloppy Hiring Team → sloppy downstream teams. The Hiring Team is also the only team allowed to evolve the team-design schema itself. See [`05-HIRING-TEAM.md`](../01-system-design/05-HIRING-TEAM.md).
