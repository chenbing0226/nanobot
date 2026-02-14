# nanobot Core Content Map

This file is a compact, implementation-oriented overview of the repository.
Use it as a quick entry point before reading the full README.

## 1) What the project is

nanobot is an ultra-lightweight personal AI assistant centered on one loop:

- receive message
- build context
- call LLM
- execute tools
- send response

The architecture is intentionally small and modular, so each subsystem can be understood independently.

## 2) Runtime flow (end to end)

### A. CLI mode (`nanobot agent`)

1. `nanobot/cli/commands.py` loads config and creates `AgentLoop`.
2. `AgentLoop.process_direct()` converts input into `InboundMessage`.
3. `_process_message()` loads session history from `SessionManager`.
4. `ContextBuilder` builds system prompt from workspace files, memory, and skills.
5. Provider (`LiteLLMProvider`) calls the model with tool schemas.
6. If model returns tool calls, `ToolRegistry` executes tools and feeds results back.
7. Final answer is saved to session and returned to CLI.

### B. Gateway mode (`nanobot gateway`)

1. Start `MessageBus`, `AgentLoop`, `ChannelManager`, `CronService`, and `HeartbeatService`.
2. Channels publish inbound messages to the bus.
3. `AgentLoop.run()` consumes inbound events and produces outbound events.
4. `ChannelManager` dispatches outbound events back to the target channel.
5. Cron/heartbeat triggers route through the same agent path for consistency.

## 3) Core module map

| Area | Key files | Responsibility |
|---|---|---|
| Entry / CLI | `nanobot/__main__.py`, `nanobot/cli/commands.py` | User commands, startup wiring, interactive mode |
| Agent core | `nanobot/agent/loop.py` | Main reasoning/tool loop and message processing |
| Prompt/context | `nanobot/agent/context.py` | Builds system prompt from workspace + memory + skills |
| Tools | `nanobot/agent/tools/*` | File, shell, web, message, spawn, cron capabilities |
| Skills | `nanobot/agent/skills.py`, `nanobot/skills/*` | Skill discovery, metadata parsing, progressive loading |
| Providers | `nanobot/providers/litellm_provider.py`, `nanobot/providers/registry.py` | Model routing, env setup, provider metadata |
| Channels | `nanobot/channels/base.py`, `nanobot/channels/manager.py`, `nanobot/channels/*` | Platform adapters and outbound routing |
| Messaging bus | `nanobot/bus/events.py`, `nanobot/bus/queue.py` | Inbound/outbound event decoupling |
| Sessions | `nanobot/session/manager.py` | Conversation persistence in JSONL |
| Memory | `nanobot/agent/memory.py` | Long-term facts (`MEMORY.md`) + event log (`HISTORY.md`) |
| Scheduling | `nanobot/cron/service.py`, `nanobot/heartbeat/service.py` | Timed jobs and periodic workspace task checks |
| Config | `nanobot/config/schema.py`, `nanobot/config/loader.py` | Typed config model + file load/save/migration |

## 4) Workspace contract (prompt inputs)

The agent context is shaped by files under workspace (default `~/.nanobot/workspace`):

- `AGENTS.md`: operating instructions
- `SOUL.md`: persona and values
- `USER.md`: user profile/preferences
- `TOOLS.md`: tool descriptions
- `IDENTITY.md` (optional): additional identity constraints
- `memory/MEMORY.md`: long-term facts
- `memory/HISTORY.md`: append-only searchable event log
- `HEARTBEAT.md`: periodic tasks checked every 30 minutes
- `skills/<name>/SKILL.md`: custom local skills

## 5) Configuration spine

Main config file: `~/.nanobot/config.json`

Important groups:

- `agents.defaults.*`: model, temperature, token limits, memory window, workspace path
- `providers.*`: API keys/base URLs for LLM providers
- `channels.*`: per-channel enablement and credentials
- `tools.exec.timeout`: shell tool timeout
- `tools.restrictToWorkspace`: global path sandbox switch

## 6) Primary extension points

### Add a new provider

1. Add `ProviderSpec` in `nanobot/providers/registry.py`
2. Add provider field in `ProvidersConfig` in `nanobot/config/schema.py`

### Add a new tool

1. Implement a `Tool` subclass in `nanobot/agent/tools/`
2. Register it in `AgentLoop._register_default_tools()`

### Add a new channel

1. Implement `BaseChannel` subclass in `nanobot/channels/`
2. Initialize it in `ChannelManager._init_channels()`
3. Add config model fields in `schema.py`

### Add a new skill

1. Create `skills/<skill-name>/SKILL.md`
2. Include frontmatter metadata and instructions
3. Let `SkillsLoader` discover it automatically

## 7) Security-critical defaults to verify early

- `channels.*.allowFrom`: empty means open access for that channel
- `tools.restrictToWorkspace`: defaults to false (set true for production hardening)
- API keys are local config values; do not commit them

## 8) Recommended read order for contributors

1. `README.md` (install + quick start + supported capabilities)
2. `nanobot/cli/commands.py` (runtime composition)
3. `nanobot/agent/loop.py` (core control flow)
4. `nanobot/agent/context.py` and `nanobot/agent/tools/*` (prompt + actions)
5. `nanobot/channels/manager.py` and `nanobot/channels/*` (integration edges)
6. `nanobot/providers/registry.py` and `litellm_provider.py` (model routing)
