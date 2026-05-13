# 02 — Context Engineering: Progressive Disclosure

The single most important property of this system is that **no agent ever sees context it does not need**. Every token in an agent's context window is either (a) information it must have to do its job or (b) waste that degrades performance.

This document defines, for every layer, exactly what context is loaded, when, and from where.

## The four tiers of context

| Tier | What it is | When loaded | Lives where |
|------|-----------|-------------|-------------|
| **1. Role** | Who the agent is, its protocol contract | Every spawn, in the system prompt | `lead.md` / `members/<role>.md` |
| **2. Always-on knowledge** | Small files the role cannot function without | Every spawn, appended to system prompt | `knowledge/*.md` listed in `team.yaml` under `always:` |
| **3. On-request knowledge** | Larger files the agent may need | Loaded by an explicit tool call (`load_knowledge <topic>`) | `knowledge/*.md` listed under `on-request:` |
| **4. Task brief** | The specific work for this run | Passed in the first user message of the spawn | The `task.json` for L2, the `assignment.json` for L3 |

Tier 1 + Tier 2 are paid up-front. Tier 3 is lazy. Tier 4 is per-task.

## What each layer sees

### L1 Orchestrator

**Tier 1.** A short system prompt (~300 tokens) describing its role: receive user request, plan across the injected team list, dispatch task envelopes, return results.

**Tier 2.** The `_registry.json` flattened to a list of `name — one-line mission` pairs. One line per team.

**Tier 3.** None. The Orchestrator never loads anything beyond the injected team list and its own mental-model.

**Tier 4.** The current user message.

That is the entire context. With 50 teams, the Orchestrator's system prompt is roughly 400 tokens. It can run for thousands of turns without compaction.

### L2 Team Lead

**Tier 1.** Lead role definition (~600 tokens) — see [`09-PROMPT-TEMPLATES.md`](./09-PROMPT-TEMPLATES.md).

**Tier 2.** The team's `team.yaml` (so the Lead knows its members and their tools), plus `knowledge/glossary.md` and `knowledge/conventions.md`. Together these are the team's identity card.

**Tier 3.** `knowledge/domain-map.md`, `knowledge/lessons.md`, and anything under `knowledge/refs/` — loaded only when the Lead invokes a `load_knowledge` tool. The Lead is told in its system prompt: "If the task touches an unfamiliar module, call `load_knowledge('domain-map')` first."

**Tier 4.** The `task.json` envelope from L1.

A Team Lead at idle holds maybe 2,000 tokens of context. After decomposing a task and loading the domain map, it might hold 6,000–10,000 tokens. It rarely needs more.

### L3 Member

**Tier 1.** Member role definition. Narrow, role-specific. ~400 tokens.

**Tier 2.** Whatever the Lead chose to inject for this assignment. The Lead picks from `knowledge/*.md` and the relevant slice of `domain-map.md`. Often a single section of one file.

**Tier 3.** None by default. A Member that needs more must ask the Lead via a message; it cannot load knowledge unilaterally. This is a deliberate constraint: it forces the Lead to own context decisions for its members, which makes context bloat a coordination problem rather than a thousand-paper-cuts problem.

**Tier 4.** The `assignment.json` — one task, scoped files, expected output schema.

A Member's total context at spawn is typically under 3,000 tokens. It should be able to finish in two to ten turns.

## The `load_knowledge` tool (Lead-only)

The Lead's extension exposes a tool roughly:

```ts
{
  name: "load_knowledge",
  description: "Load a knowledge file from this team's knowledge directory into context. Use when the task requires information beyond the always-loaded files.",
  parameters: {
    file: "string — relative path under knowledge/, e.g. 'domain-map.md' or 'refs/vici-api.md'"
  }
}
```

It returns the file content. Two-line discipline: the Lead must say why it is loading before calling, and is told to unload (`forget_knowledge`) if the file turns out to be irrelevant. This is process discipline, not enforcement — but it's in the prompt.

## The `inject_knowledge` parameter (Lead → Member)

When the Lead spawns a Member, the assignment includes an `injected_knowledge` array of file paths. These get prepended to the Member's system prompt. The Lead is told: "Inject only what the Member must have. Default to nothing. A Member with too much context performs worse than a Member with too little, because too little can be remedied by asking."

## Why progressive disclosure matters more here than elsewhere

Three reinforcing reasons:

1. **Context is not free.** Every token in the prompt is a token the LLM has to attend over for every output token. A 30k-token prompt is meaningfully slower and noticeably worse at instruction-following than a 3k-token prompt, even on long-context models.

2. **Specificity beats coverage.** A Member told "here is the one convention you must follow" outperforms a Member told "here are forty conventions, the relevant one is probably in there." The Lead's job is to do the filtering.

3. **Memory rot is real.** Knowledge files grow. If every agent loads every file every time, knowledge growth degrades performance over time — the system gets worse the more it knows. With progressive disclosure, knowledge growth has no first-order cost on Member performance; only the Lead pays the indexing cost (and even then only at Tier 3).

## The unloading discipline

Pi sessions accumulate context across turns. A Lead that loads `refs/vici-api.md` and then handles three unrelated subtasks will be dragging 4k tokens of dead weight through every turn.

The Lead's system prompt mandates:

> After completing a subtask, if you loaded a reference file for that subtask, call `forget_knowledge('<file>')`. The system will splice it out of your context on the next turn. Do this proactively. Stale context degrades your performance.

The `forget_knowledge` tool is implemented in the team-lead extension by mutating message history before the next LLM call — see [`06-PI-PRIMITIVES.md`](./06-PI-PRIMITIVES.md) for the hook used.

## Summary table

```
                  Tier 1      Tier 2          Tier 3          Tier 4
                  (role)      (always)        (lazy)          (task)
                  --------    ------------    -----------     -----------
L1 Orchestrator   ~300 tok    team list (code-injected) + mental-model.md   never           user msg
L2 Team Lead      ~600 tok    yaml+gloss+conv on-demand       task.json
L3 Member         ~400 tok    Lead's pick     never (asks)    assignment.json
```

Keep these envelopes tight. The whole system's effectiveness rests on it.
