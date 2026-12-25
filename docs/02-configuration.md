# Chapter 2 — Configuration

> Verified from live host: **2026-12-06** (`config.yaml` v56, post-fix).

## 2.1 `config.yaml` at a glance

| Property | Value (`2026-12-02`) | Value (`2026-12-06`, post-fix) |
|---|---|---|
| Path | `C:\Users\<user>\AppData\Local\hermes\config.yaml` | `C:\Users\<user>\AppData\Local\hermes\config.yaml` |
| Size | `160,828` bytes | **`101,046` bytes** (`-37.2%`) |
| Lines | `4,734` | **`3,226`** (`-1,508` lines) |
| Schema version | `_config_version: 54` | **`_config_version: 56`** |
| Top-level sections | `50` | **`50`** (`hermes config check`: `0` warnings) |

## 2.2 Top-level sections

The `v56` configuration contains **`50` top-level keys** (after removing the unrecognized root `reasoning_effort` key on `2026-12-06` and retaining `agent.reasoning_effort: high`):

- **Core**: `_config_version`, `_left_core_installed`, `_left_core_scoped`, `agent`, `agent_profiles` (`code`, `research`, `review`, `ops`), `approvals`, `display`, `gateway`, `onboarding`, `sessions`, `terminal`, `timezone`
- **Models & Routing**: `model`, `model_catalog`, `model_overrides`, `providers`, `provider_routing`, `fallback`, `fallback_providers`, `auxiliary`, `delegation`, `delegate_task`, `moa`, `vertex`, `local_runtime`
- **Context & Guardrails**: `compression`, `prompt_caching`, `tool_budget`, `tool_loop_guardrails`, `memory`
- **Tools & Extensions**: `mcp`, `mcp_servers`, `plugins`, `skills`, `hooks`, `hooks_auto_accept`, `kanban`, `browser`, `web`, `image_gen`, `tts`, `stt`, `voice`, `platforms`, `platform_toolsets`, `known_builtin_toolsets`, `known_plugin_toolsets`
- **Security**: `security`, `command_allowlist`, `telemetry`

## 2.3 Agent, guardrails, and budgets

| Setting | Value | Rationale |
|---|---|---|
| `agent.max_turns` | `90` | Supports longer multi-step autonomous runs |
| `agent.reasoning_effort` | `high` | Canonical reasoning setting (stale root `reasoning_effort` unset `2026-12-06`) |
| `agent.api_max_retries` | `3` | Retry transient upstream errors |
| `agent.auto_recovery_cycles` | `1` | Single automated recovery pass |
| `agent.agent_cache.idle_ttl_secs` | `7200` | 2-hour idle agent cache TTL |
| `agent.empty_response_guard` | `enabled: true`, `cost_threshold_usd: 0.25` | Prevents silent empty-response loops |
| `tool_budget.mcp_result_size_chars` | `8000` | Caps oversized MCP payloads before they bloat context |
| `tool_loop_guardrails.hard_stop_enabled` | `true` | Hard-stops runaway tool loops |
| `gateway.multiplex_profiles` | `false` *(fixed `2026-12-06`)* | Keeps frozen `coder`/`researcher` profiles unmounted |
| `gateway.scale_to_zero.idle_timeout_minutes` | `5` | Reclaims idle gateway resources |
| `local_runtime.enabled` | `false` | Preserves RAM/CPU on 0-VRAM host |

## 2.4 Context compression & prompt caching

Native runtime efficiency settings (`v54 → v56`):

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
| `prompt_caching.cache_ttl` | `1h` | Native provider prompt caching (`1.064B` cache-read tokens lifetime) |
| `memory.provider` | `qwen-chroma-auto` | Semantic vector recall (`memory_char_limit: 10000`, `user_char_limit: 10000`) |

## 2.5 Security & telemetry settings

| Setting | Value |
|---|---|
| `security.allow_private_urls` | `true` (allows local OmniRoute, Qdrant, LM Studio) |
| `security.protected_instruction_files` | `true` (blocks external override of `SOUL.md` & rules) |
| `security.redact_secrets` | `true` (automatic secret masking in logs/output) |
| `browser.restrict_evaluate` | `true` (`use_real_profile: false`) |
| `skills.guard_agent_created` | `true` |
| `skills.inline_shell` | `false` |
| `skills.write_approval` | `false` |
| `memory.write_approval` | `false` |
| `telemetry.shared_metrics` | `enabled: false`, `send: false`, `offer_version: 2` |

## 2.6 Model, delegation, MoA, and hooks

- **Default model (`model:`)**: `hermes-verified-free` via local `omniroute` (`http://127.0.0.1:20128/v1`, `api_mode: chat_completions`, `ollama_num_ctx: 131072`, `14` aliases). *Fixed `2026-12-06` from `hermes-free` (24k ctx) → `hermes-verified-free` (131k ctx).*
- **Fallback (`fallback_providers:`)**: `63` ordered provider/model routes across `10` providers (`fallback.min_switch_reset_seconds: 60`).
- **Delegation (`delegation:`)**: `hermes-verified-free` via `omniroute`, `max_concurrent_children: 4`, `max_spawn_depth: 2`, `reasoning_effort: medium`, `backend: model_map` (`fast`, `anon`, `vision`, `deep`).
- **Auxiliary (`auxiliary:`)**: `free_only: true`, `22` task slots with `7–8` fallbacks each, `openrouter_model: nvidia/nemotron-3.5-lightning:free`.
- **MoA (`moa:`)**: `enabled: false` by default, `default_preset: free-core` (aggregator `mistralai/mistral-large-4-1t-a52b` on `nvidia`, reference models on `nvidia` + `kilo`).
- **Skills auto-load (`skills.auto_load`)**: `master-prompt`, `always-on` (enforcing **R0 ZERO-LIE** protocol added `2026-12-03`).
- **Hooks (`hooks:`)**: `on_session_end` runs `~/.hermes/agent-hooks/budget_alert.py` (timeout `30s`). `post_tool_call` and `pre_llm_call` are empty.
- **Voice / Web**: `web.backend: nous`, `web.search_backend: ddgs`, `tts.provider: nous`, `stt.enabled: false`, `voice.auto_tts: false`.
