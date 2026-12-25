# Annex A — Full Inventory

> Verified from live host: **2026-12-06** (`Hermes Agent v0.23.6`, `config.yaml` v56 post-fix).

## A.1 Configuration File

| Property | Value |
|---|---|
| Path | `C:\Users\<user>\AppData\Local\hermes\config.yaml` |
| Lines | `3,226` *(down from `4,734` on `2026-12-02`)* |
| Size | `101,046` bytes *(down from `160,828` bytes)* |
| Config version | `56` |
| Top-level sections | `50` (`hermes config check`: `0` warnings) |

## A.2 Providers (15)

1. `cloudflare`
2. `copilot`
3. `groq`
4. `huggingface`
5. `kilo`
6. `llm7io`
7. `lmstudio`
8. `mistral-custom`
9. `nous`
10. `nvidia`
11. `ollama`
12. `omniroute` *(default)*
13. `openrouter`
14. `ovhcloud`
15. `vertex`

## A.3 MCP Servers (`6` Active / `73` Disabled — `79` Declared)

- **Active (6):** `ai_stack_github`, `context7`, `nous-portal`, `pwsh`, `qwen-chroma`, `windows-mcp`
- **Disabled (73):** See [Chapter 3](../docs/03-mcp-servers.md) for the complete list.

## A.4 Plugins (`34` Enabled / `48` Disabled + `13` Desktop Plugins)

- **Enabled (34):** `advanced-delegation`, `advisor`, `agent-checkpoint`, `agent-run-debugger`, `agent-station`, `antigravity-subscription-directsdk`, `apify`, `aux-ledger`, `chrome-profiles`, `context-audit`, `crew`, `disk-cleanup`, `escalation-governor`, `foreman`, `github-copilot`, `hermes-connector/hermes-plugin`, `hermes-security-audit`, `hermes-windows-eventlog`, `homeassistant`, `mcp-serve`, `memory-wiki`, `quota`, `rtk-rewrite`, `security-guidance`, `shodan`, `skill-integrity`, `skill-retrieval`, `telegram_dashboard_probe`, `tokenwatch`, `toolrecall-light`, `turn-usage`, `vaultknox`, `vt-check`, `web/ddgs`
- **Desktop plugins (13):** `accent-picker`, `agent-station`, `crew`, `crystallize`, `foreman`, `hermes-memory-ui`, `hermes-newswire`, `hermes-resetwatch`, `hermes-rss`, `hermes-tailscale`, `memory-wiki`, `quota`, `subagent-viewer`
- **Disabled (48):** See [Chapter 5](../docs/05-skills-plugins.md).

## A.5 Cron Jobs (12 — All Enabled)

| # | Name | Schedule | Enabled | Model Pin |
|---|---|---|---|---|
| 1 | `Daily AI & Models Intelligence Brief` | `0 7 * * *` | Yes | *(unpinned)* |
| 2 | `model-sentinel` | `0 7,19 * * *` | Yes | *(unpinned)* |
| 3 | `Morning briefing` | `0 8 * * *` | Yes | *(unpinned)* |
| 4 | `Daily summary` | `15 8 * * *` | Yes | *(unpinned)* |
| 5 | `nous-expiry-watch` | `30 9 * * *` | Yes | *(unpinned)* |
| 6 | `ai-events-montreal-free` | `30 10 * * *` | Yes | *(unpinned)* |
| 7 | `Quota check` | `0 * * * *` | Yes | *(unpinned)* |
| 8 | `Gateway liveness watchdog` | `*/10 * * * *` | Yes | *(unpinned)* |
| 9 | `Nous OAuth probe (6h)` | `0 */6 * * *` | Yes | *(unpinned)* |
| 10 | `Dream nocturne` | `30 3 * * *` | Yes | `deepseek-ai/deepseek-v4.1-flash-maas` |
| 11 | `Optimisation hebdo` | `0 4 * * 0` | Yes | `deepseek-ai/deepseek-v4.1-flash-maas` |
| 12 | `job-search-weekly` | `0 19 * * 1` | Yes | *(unpinned)* |

## A.6 Skills

| Property | Value |
|---|---|
| Total `SKILL.md` files | `961` (`257` top-level dirs) |
| Skills directory | `C:\Users\<user>\AppData\Local\hermes\skills` |
| Auto-load skills | `master-prompt`, `always-on` (`R0 ZERO-LIE`) |

## A.7 Sessions (`state.db`)

| Property | Value |
|---|---|
| Total sessions | `624` (`591` archived, `33` active) |
| Total messages | `152,986` |
| Non-cache tokens | `851,684,204` (`821.1M` in / `27.2M` out / `3.4M` reasoning) |
| Cache-read tokens | `1,063,958,574` (`1.064B`) |
| Span | `2026-10-03 → 2026-12-06` |
| `state.db` size | `1,246,621,696` bytes (`~1.16 GiB`) |

## A.8 Gateway, Services & Scheduled Tasks

| Property | Value |
|---|---|
| Runtime | `Hermes Agent v0.23.6` (`a6d60eda2aa6`, Python `3.14.9`) |
| Main task | `Hermes_Gateway` (`Running` on `:8642`, `multiplex_profiles: false`) |
| Active local services | OmniRoute `:20128` (`/v1/models` `200`), Qdrant `:16333` (`hermes_skills_index` + `hermes_qwen3_memory`), LM Studio `:1234` (`/v1/models` `200`) |
| Supporting tasks | `HermesChromeOrphanReaper` (valid); `Hermes-Liveness`, `Hermes-Weekly-Backup`, `Hermes_Gateway_RestartOnce` (missing target scripts — see [Annex D](D-config-audit-2026-12-06.md)) |
| Profiles | `coder` & `researcher` **FROZEN** (`2026-11-27`) |

## A.9 Model Routing, Compression & Guardrails

| Property | Value |
|---|---|
| Default model / provider | `hermes-verified-free` (`131k` ctx) via `omniroute` (`http://127.0.0.1:20128/v1`, `chat_completions`) |
| Fallback chain | `63` ordered `fallback_providers` across `10` providers (`min_switch_reset_seconds: 60`) |
| Prompt caching | `cache_ttl: 1h` |
| Compression | `micro_compact: true` (every 2 turns), `prepare_ahead: true`, `tail_mode: lean`, `target_ratio: 0.25`, `threshold: 0.7`, `proactive_prune_min_result_chars: 6000` |
| Delegation | `hermes-verified-free` via `omniroute` + `model_map` (`fast`, `anon`, `vision`, `deep`), `max_concurrent_children: 4`, `max_spawn_depth: 2` |
| Agent limits | `max_turns: 90`, `agent.reasoning_effort: high`, `api_max_retries: 3`, `agent_cache.idle_ttl_secs: 7200` |
| Guardrails | `tool_budget.mcp_result_size_chars: 8000`, `tool_loop_guardrails.hard_stop_enabled: true`, `empty_response_guard: 0.25 USD` |
| Local runtime | `enabled: false` (LM Studio `:1234` reserved for embeddings & last fallback) |
| Hooks | `on_session_end`: `~/.hermes/agent-hooks/budget_alert.py` |
| Security | `allow_private_urls: true`, `protected_instruction_files: true`, `redact_secrets: true`, telemetry disabled |
