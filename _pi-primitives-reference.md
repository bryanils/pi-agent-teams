---
name: reference-pi-primitives
description: "Pi Coding Agent facts captured during agent-teams design research. CLI flags, RPC commands/events, extension/skill paths."
metadata: 
  node_type: memory
  type: reference
  originSessionId: b6da7962-f339-403d-81d0-0a809133878f
---

Pi Coding Agent (`@earendil-works/pi-coding-agent`, repo `github.com/earendil-works/pi`). Old name `@mariozechner/pi-coding-agent` deprecated.

## Paths

- Extensions: `~/.pi/agent/extensions/` — TypeScript, hot-reload via `/reload`
- Skills: `~/.pi/agent/skills/` — SKILL.md + frontmatter; user-invokable via `/skill:name`
- Package fields: `pi.extensions`, `pi.skills`, `pi.prompts`, `pi.themes` in `package.json`

## CLI

- `pi -e <ext>` — load extension
- `pi --mode rpc` — JSON-RPC over stdin/stdout
- `pi --mode json` — event stream
- `pi --system-prompt <file>` — sets system prompt (NOT `--prompt-template`, which is something else)
- `pi --skill <name>` — append skill (NOT always-on full text; need append-system-prompt for Tier-2)
- `pi --no-tools` — probably disables extension tools too (needs integration test)

## RPC commands

`prompt`, `steer`, `follow_up`, `abort`, `get_state`, `set_model`, `bash`, `compact`, `new_session`, `switch_session`

## RPC events

`agent_start/end`, `turn_start/end`, `message_update`, `tool_execution_*`, `session_stats`

## Design philosophy

Pi deliberately ships NO sub-agents — "build yourself via extensions + RPC."

Docs: https://pi.dev/docs/latest/extensions, https://pi.dev/docs/latest/rpc

## IndyDevDan / disler reference repos (reviewed)

- `disler/pi-vs-claude-code` — flat `.pi/agents/`, `teams.yaml`, `agent-chain.yaml`, `damage-control-rules.yaml`, `coms`/`coms-net` extensions, modes `/sub` `/team` `/chain`
- `disler/the-verifier-agent` — sibling Verifier Pi tails session.jsonl, CONFIDENCE grades, read-only, 3-loop retry then escalate
- `disler/the-library` — meta-skill catalog with github/private refs

Used by [[project-pi-agent-teams]].
