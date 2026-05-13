```mermaid
flowchart TD
    User([User])
    Main[Main pi session]

    Orch["L1 Orchestrator skill<br/>──────────────<br/>code injects: team list + own notes.md<br/>self-update: writes own notes.md<br/>thinks · plans<br/>spawns Team Leads w/ briefing as prompt"]

    subgraph TeamHiring[Hiring Team]
        HL["L2 Hiring Lead<br/>thinks · plans<br/>writes own plan / assignments / retro / outbox directly<br/>never writes code"]
        HSW["spec-writer<br/>writes new team's<br/>team.yaml + agents/&lt;role&gt;/system-prompt.md"]
        HSE["knowledge-seeder<br/>writes new team's<br/>knowledge/ dir"]
        HAS["assembler<br/>validates structure<br/>writes state/version.json"]
        HSC["scribe<br/>writes _hiring/knowledge/*<br/>cross_team_scan mode (post-MVP):<br/>distils patterns to<br/>anti-patterns.md + successful-teams.md"]
    end

    subgraph TeamA[Team A]
        LA["L2 Team A Lead<br/>thinks · plans<br/>writes own plan / assignments / retro / outbox directly<br/>never writes code"]
        MA1["worker A<br/>writes own scope<br/>+ agents/A/notes.md<br/>+ results/A.md"]
        MA2["worker B<br/>writes own scope<br/>+ agents/B/notes.md<br/>+ results/B.md"]
        MA3["worker C<br/>writes own scope<br/>+ agents/C/notes.md<br/>+ results/C.md"]
        SA["scribe<br/>writes team knowledge<br/>(essentials · domain-map<br/>conventions · lessons · glossary)"]
    end

    User -->|request| Main
    Main -->|team intent triggers| Orch

    Orch -->|spawn w/ briefing| HL
    Orch -->|spawn w/ briefing| LA

    HL -->|spawn w/ assignment| HSW
    HL -->|spawn w/ assignment| HSE
    HL -->|spawn w/ assignment| HAS
    HL -->|promotion dispatch| HSC

    LA -->|spawn w/ assignment| MA1
    LA -->|spawn w/ assignment| MA2
    LA -->|spawn w/ assignment| MA3
    LA -->|promotion dispatch| SA

    HSW -->|result| HL
    HSE -->|result| HL
    HAS -->|result| HL
    HSC -->|result| HL

    MA1 -->|result| LA
    MA2 -->|result| LA
    MA3 -->|result| LA

    HL -->|outbox| Orch
    LA -->|outbox| Orch
    Orch -->|summary| User

    HSW -.->|creates team dir + yaml| TeamA
    HSE -.->|fills knowledge| TeamA
```
