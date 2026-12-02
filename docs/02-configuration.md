# Chapter 2 — Configuration

> Verified from live host: **2026-12-02** (`config.yaml` v54).

## 2.1 `config.yaml` at a glance

| Property | Value |
|---|---|
| Path | `C:\Users\Tech\AppData\Local\hermes\config.yaml` |
| Size | `160,828` bytes |
| Lines | `4,734` |
| Schema version | `_config_version: 54` |
| Top-level sections | `50` |

## 2.2 Top-level sections

The configuration expanded from `31` sections (`v51`) to **`50` top-level keys (`v54`)**, adding explicit tuning blocks for compression, fallback routing, prompt caching, tool budgets, loop guardrails, delegation, MoA, and hooks:

- **Core**: `_config_version`, `agent`, `agent_profiles`, `approvals`, `display`, `gateway`, `onboarding`, `sessions`, `terminal`, `timezone`
- **Models & Routing**: `model`, `model_catalog`, `model_overrides`, `providers`, `provider_routing`, `fallback`, `fallback_providers`, `auxiliary`, `delegation`, `delegate_task`, `moa`, `reasoning_effort`, `vertex`, `local_runtime`
- **Context & Guardrails**: `compression`, `prompt_caching`, `tool_budget`, `tool_loop_guardrails`, `memory`
- **Tools & Extensions**: `mcp`, `mcp_servers`, `plugins`, `skills`, `hooks`, `hooks_auto_accept`, `kanban`, `browser`, `web`, `image_gen`, `tts`, `voice`, `platforms`, `platform_toolsets`, `known_builtin_toolsets`, `known_plugin_toolsets`
- **Security**: `security`, `command_allowlist`, `telemetry`

## 2.3 Agent, guardrails, and budgets

| Setting | Value | Rationale |
|---|---|---|
| `agent.max_turns` | `90` | Up from `40` to support longer multi-step autonomous runs |
| `agent.reasoning_effort` | `high` | Deeper reasoning on default model |
| `agent.api_max_retries` | `3` | Retry transient upstream errors |
| `agent.auto_recovery_cycles` | `1` | Single automated recovery pass |
| `agent.agent_cache.idle_ttl_secs` | `7200` | 2-hour idle agent cache TTL |
| `agent.empty_response_guard` | `enabled: true`, `cost_threshold_usd: 0.25` | Prevents silent empty-response loops |
| `tool_budget.mcp_result_size_chars` | `8000` | Caps oversized MCP payloads before they bloat context |
| `tool_loop_guardrails.hard_stop_enabled` | `true` | Hard-stops runaway tool loops |
| `local_runtime.enabled` | `false` | Preserves RAM/CPU on 0-VRAM host |

## 2.4 Context compression & prompt caching

Major optimization area added between `v51` and `v54` to replace external proxy/context-cache layers with native runtime efficiency:

| Setting | Value | Effect |
|---|---|---|
| `compression.micro_compact` | `true` | Lightweight incremental compaction |
| `compression.micro_compact_every_n_turns` | `2` | Runs every 2 turns |
| `compression.prepare_ahead` | `true` | Pre-computes compaction ahead of context ceiling |
| `compression.tail_mode` | `lean` | Keeps recent tail concise |
| `compression.target_ratio` | `0.25` | Compacts down to 25% of budget |
| `compression.threshold` | `0.7` | Triggers at 70% context utilization |
| `compression.proactive_prune_min_result_chars` | `6000` | Prunes large tool results proactively |
| `compression.idle_compact_after_seconds` | `1800` | Compacts idle sessions after 30 min |
| `prompt_caching.cache_ttl` | `1h` | Native provider prompt caching TTL |
| `memory.provider` | `qwen-chroma-auto` | Semantic vector recall (`memory_char_limit: 10000`, `user_char_limit: 10000`) |

## 2.5 Security & telemetry settings

| Setting | Value |
|---|---|
| `security.allow_private_urls` | `true` (allows local OmniRoute, Qdrant, LM Studio) |
| `security.protected_instruction_files` | `true` (blocks external override of `SOUL.md` & rules) |
| `security.redact_secrets` | `***` (automatic secret masking in logs/output) |
| `skills.guard_agent_created` | `true` |
| `skills.inline_shell` | `false` |
| `skills.write_approval` | `false` |
| `memory.write_approval` | `false` |
| `telemetry.shared_metrics` | `enabled: false`, `send: false`, `offer_version: 2` |

## 2.6 Model, delegation, MoA, and hooks

- **Default model (`model:`)**: `deepseek-ai/deepseek-v4.1-flash-maas` via `vertex` (`api_mode: chat_completions`, `17` model aliases).
- **Fallback (`fallback_providers:`)**: `84` ordered provider/model routes (`fallback.min_switch_reset_seconds: 60`).
- **Delegation (`delegation:`)**: `hermes-free` via `omniroute`, `max_concurrent_children: 4`, `max_spawn_depth: 2`, `reasoning_effort: medium`, `backend: model_map`.
- **Auxiliary (`auxiliary:`)**: `free_only: true`, `openrouter_model: nvidia/nemotron-3.5-lightning:free`.
- **MoA (`moa:`)**: `enabled: false` by default, `default_preset: free-core` (aggregator `mistralai/mistral-large-4-1t-a52b` on `nvidia`, reference models on `nvidia` + `kilo`).
- **Skills auto-load (`skills.auto_load`)**: `master-prompt`, `always-on` (replaced legacy `loom-context-cache`).
- **Hooks (`hooks:`)**: `on_session_end` runs `~/.hermes/agent-hooks/budget_alert.py` (timeout `30s`). `post_tool_call` and `pre_llm_call` are empty (legacy IcyLoom/Loom hooks removed).
