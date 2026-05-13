```mermaid
flowchart TD
    User([User])
    Main[Main pi session]

    Orch["L1 Orchestrator skill<br/>──────────────<br/>code injects: team list + mental-model.md<br/>self-update: writes mental-model.md<br/>thinks · plans<br/>spawns Team Leads w/ briefing as prompt"]

    subgraph TeamHiring[Hiring Team]
        HL["L2 Hiring Lead<br/>thinks · plans<br/>spawns members w/ assignment as prompt<br/>only Lead allowed to write YAML (via members)"]
        HSW["spec-writer<br/>writes new team's<br/>team.yaml · team.md<br/>lead.md · members/*.md"]
        HSE["knowledge-seeder<br/>writes new team's<br/>knowledge/ dir"]
        HAS["assembler<br/>validates structure<br/>writes state/version.json"]
        HSC["scribe<br/>writes Hiring's retro<br/>+ outbox<br/>cross_team_scan: distils<br/>patterns to _hiring/knowledge"]
    end

    subgraph TeamA[Team A]
        LA["L2 Team A Lead<br/>thinks · plans<br/>spawns members w/ assignment as prompt"]
        MA1["worker A<br/>writes own scope<br/>+ per-role/A.md<br/>+ result"]
        MA2["worker B<br/>writes own scope<br/>+ per-role/B.md<br/>+ result"]
        MA3["worker C<br/>writes own scope<br/>+ per-role/C.md<br/>+ result"]
        SA["scribe<br/>writes plan · retro<br/>knowledge (lessons<br/>insights · conventions<br/>domain-map · glossary)"]
    end

    User -->|request| Main
    Main -->|team intent triggers| Orch

    Orch -->|spawn w/ briefing| HL
    Orch -->|spawn w/ briefing| LA

    HL -->|spawn w/ assignment| HSW
    HL -->|spawn w/ assignment| HSE
    HL -->|spawn w/ assignment| HAS
    HL -->|spawn w/ assignment| HSC

    LA -->|spawn w/ assignment| MA1
    LA -->|spawn w/ assignment| MA2
    LA -->|spawn w/ assignment| MA3
    LA -->|payloads to write| SA

    HSW -->|result| HL
    HSE -->|result| HL
    HAS -->|result| HL
    HSC -->|result| HL

    MA1 -->|result| LA
    MA2 -->|result| LA
    MA3 -->|result| LA

    HL -->|result| Orch
    LA -->|result| Orch
    Orch -->|summary| User

    HSW -.->|creates team dir + yaml| TeamA
    HSE -.->|fills knowledge| TeamA
```
