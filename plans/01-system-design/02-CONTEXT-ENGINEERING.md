# 02 — Context Engineering: Progressive Disclosure

The single most important property of this system is that **no agent ever sees context it does not need**. Every token in an agent's context window is either (a) information it must have to do its job or (b) waste that degrades performance.

This document defines, for every layer, exactly what context is loaded, when, and from where.

## The four tiers of context

| Tier | What it is | When loaded | Lives where |
|------|-----------|-------------|-------------|
| **1. Role** | Who the agent is, its protocol contract | Every spawn, in the system prompt | `agents/<role>/system-prompt.md` |
| **1b. Team essentials** | ≤200 words. Mission pitch + must-know facts every agent of this team needs | Every spawn, appended to the system prompt by the team-lead extension | `knowledge/essentials.md` |
| **2. On-demand knowledge** | Larger files the agent may need | Loaded by Pi's skill system when the model invokes a skill by name | `knowledge/*.md` (other than essentials) and `agents/<role>/notes.md`, each registered via `--skill <path>` |
| **3. Task brief** | The specific work for this run | Passed as the spawn's initial prompt (`-p <brief>`) | The `task.md` for L2, the `assignments/<role>.md` for L3 |

Tier 1 + 1b are paid up-front on every spawn. Tier 2 is progressive — only the skill name + description sits in startup context, full text is loaded on demand. Tier 3 is per-task.

## What each layer sees

### L1 Orchestrator

**Tier 1.** A short system prompt (~300 tokens) describing its role: receive user request, plan across the injected team list, dispatch via spawn, assemble results.

**Tier 1b.** None — L1 lives in the user's main Pi session and is team-agnostic. The orchestrator skill's only injected context is the team list (one line per team, scanned from `~/.pi/agent/teams/*/team.yaml`).

**Tier 2.** Its own `~/.pi/agent/orchestrator/notes.md`, loaded as a skill (on-demand).

**Tier 3.** The current user message.

That is the entire context. With 50 teams, the orchestrator's injected lines add roughly 100 tokens. The skill can run for thousands of turns without compaction.

### L2 Team Lead

**Tier 1.** Lead role definition (~600 tokens) — see [`09-PROMPT-TEMPLATES.md`](../02-runtime/09-PROMPT-TEMPLATES.md).

**Tier 1b.** The team's `knowledge/essentials.md` (≤200 words) auto-appended to the system prompt by the team-lead extension at spawn. The team's identity card.

**Tier 2.** `knowledge/domain-map.md`, `knowledge/conventions.md`, `knowledge/lessons.md`, `knowledge/glossary.md`, anything under `knowledge/refs/`, and the Lead's own `agents/lead/notes.md` — each registered via `--skill <path>` at spawn. Skill names + descriptions appear in startup context; full text is loaded by the model on demand.

**Tier 3.** The `task.md` envelope from L1, passed as the initial prompt.

A Team Lead at idle holds maybe 1,200 tokens of context (role + essentials + skill descriptions). After decomposing a task and loading the domain map, it might hold 6,000–10,000 tokens. It rarely needs more.

### L3 Worker

**Tier 1.** Worker role definition. Narrow, role-specific. ~400 tokens.

**Tier 1b.** The team's `knowledge/essentials.md` auto-appended to the system prompt at spawn. Same content every worker sees.

**Tier 2.** The skills the assignment's `injected_knowledge` listed (passed via `--skill`), plus the worker's own `agents/<role>/notes.md`. Skill descriptions sit in startup context; full text is loaded on demand when the worker judges it relevant. Default `injected_knowledge` is empty or one file — workers should be near-context-free.

**Tier 3.** The `assignment.md` — one task, scoped files, expected output schema. Passed as the initial prompt.

A worker's total context at spawn is typically under 2,500 tokens. It should be able to finish in two to ten turns.

## On-demand loading via Pi's skill system

There is no custom `load_knowledge` tool. Knowledge files passed via `--skill <path>` are progressive-disclosure resources by default — Pi puts their `name` + `description` (from frontmatter) in startup context, and the model invokes a skill by its declared name when relevant. Full text is read into context only at that moment.

This means the Lead does not need to "decide to load" knowledge through tool calls. The model loads what it judges relevant from the skill names alone. The Lead's role prompt mentions which skills exist and when each is appropriate; the rest is judgment.

## The `injected_knowledge` parameter (Lead → Worker)

When the Lead writes an assignment, the assignment includes an `injected_knowledge` array of file paths. These get added to the worker's spawn as `--skill <path>` flags. The Lead is told: "Inject only what the worker needs to know exists. Default to nothing. A worker with too many skills loaded performs worse than a worker with too few, because too few can be remedied by `message_lead`."

Per-agent `notes.md` is always included as a skill for that role — workers always see "your own past lessons exist; load them if relevant."

## Why progressive disclosure matters more here than elsewhere

Three reinforcing reasons:

1. **Context is not free.** Every token in the prompt is a token the LLM has to attend over for every output token. A 30k-token prompt is meaningfully slower and noticeably worse at instruction-following than a 3k-token prompt, even on long-context models.

2. **Specificity beats coverage.** A Member told "here is the one convention you must follow" outperforms a Member told "here are forty conventions, the relevant one is probably in there." The Lead's job is to do the filtering.

3. **Memory rot is real.** Knowledge files grow. If every agent loads every file every time, knowledge growth degrades performance over time — the system gets worse the more it knows. With progressive disclosure, knowledge growth has no first-order cost on Member performance; only the Lead pays the indexing cost (and even then only at Tier 3).

## The unloading discipline

Pi sessions accumulate context across turns. A Lead that pulls in `refs/<topic>.md` via a skill load and then handles three unrelated subtasks will drag those tokens through every subsequent turn.

There is no custom `forget_knowledge` tool. Mitigations:

1. **Workers are disposable.** Most context bloat is bounded by the spawn lifetime. A worker is a fresh process per assignment; nothing accumulates across spawns.
2. **Lead per-run isolation.** The Lead is also per-run. Long contexts die when the run completes.
3. **Pi's compaction.** When context approaches the limit, Pi compacts according to its own rules. Skill content that hasn't been referenced in many turns is a natural compaction target.

If a future Pi extension API exposes message rewriting (`pi.on("context", ...)` or `set_messages` RPC), the team-lead extension can add a `forget_knowledge` tool. Treat that as a post-MVP optimization, not a required primitive.

## Summary table

```
                  Tier 1      Tier 1b           Tier 2                                 Tier 3
                  (role)      (essentials)      (on-demand skills)                     (task)
                  --------    ---------------   -------------------------------------  -----------
L1 Orchestrator   ~300 tok    n/a               own notes.md (on-demand)               user msg
L2 Team Lead      ~600 tok    ≤200 words        domain-map / conventions / lessons /   task.md
                                                glossary / refs/* / own notes
L3 Worker         ~400 tok    ≤200 words        Lead's injected_knowledge + own notes  assignment.md
```

Keep these envelopes tight. The whole system's effectiveness rests on it.
