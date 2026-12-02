# Annex A — Full Inventory

> Verified from live host: **2026-12-02** (`Hermes Agent v0.23.5`, `config.yaml` v54).

## A.1 Configuration File

| Property | Value |
|---|---|
| Path | `C:\Users\Tech\AppData\Local\hermes\config.yaml` |
| Lines | `4,734` |
| Size | `160,828` bytes |
| Config version | `54` |
| Top-level sections | `50` |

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
12. `omniroute`
13. `openrouter`
14. `ovhcloud`
15. `vertex`

## A.3 MCP Servers (`8` Active / `70` Disabled — `78` Declared)

- **Active (8):** `ai_stack_github`, `apify`, `context7`, `craft-anything`, `desktopcommander`, `pwsh`, `qwen-chroma`, `windows-mcp`
- **Disabled (70):** See [Chapter 3](../docs/03-mcp-servers.md) for the complete list.

## A.4 Plugins (`34` Enabled / `48` Disabled)

- **Enabled (34):** `advanced-delegation`, `advisor`, `agent-checkpoint`, `agent-run-debugger`, `agent-station`, `antigravity-subscription-directsdk`, `apify`, `aux-ledger`, `chrome-profiles`, `context-audit`, `crew`, `disk-cleanup`, `escalation-governor`, `foreman`, `github-copilot`, `hermes-connector/hermes-plugin`, `hermes-security-audit`, `hermes-windows-eventlog`, `homeassistant`, `mcp-serve`, `memory-wiki`, `quota`, `rtk-rewrite`, `security-guidance`, `shodan`, `skill-integrity`, `skill-retrieval`, `telegram_dashboard_probe`, `tokenwatch`, `toolrecall-light`, `turn-usage`, `vaultknox`, `vt-check`, `web/ddgs`
- **Plugin entries (5):** `.hermes-connector-previous-...`, `qwen-chroma-auto`, `qwen-chroma-auto@user`, `turn-usage`, `advisor`
- **Disabled (48):** See [Chapter 5](../docs/05-skills-plugins.md).

## A.5 Cron Jobs (11 — All Enabled)

| # | Name | Schedule | Enabled | State |
|---|---|---|---|---|
| 1 | `Daily AI & Models Intelligence Brief` | `0 7 * * *` | Yes | `scheduled` |
| 2 | `model-sentinel` | `0 7,19 * * *` | Yes | `scheduled` |
| 3 | `Morning briefing` | `0 8 * * *` | Yes | `scheduled` |
| 4 | `Daily summary` | `15 8 * * *` | Yes | `scheduled` |
| 5 | `nous-expiry-watch` | `30 9 * * *` | Yes | `scheduled` |
| 6 | `ai-events-montreal-free` | `30 10 * * *` | Yes | `scheduled` |
| 7 | `Quota check` | `0 * * * *` | Yes | `scheduled` |
| 8 | `Gateway liveness watchdog` | `*/10 * * * *` | Yes | `scheduled` |
| 9 | `Nous OAuth probe (6h)` | `0 */6 * * *` | Yes | `scheduled` |
| 10 | `Dream nocturne` | `30 3 * * *` | Yes | `scheduled` |
| 11 | `Optimisation hebdo` | `0 4 * * 0` | Yes | `scheduled` |

## A.6 Skills

| Property | Value |
|---|---|
| Total `SKILL.md` files | `961` (`257` top-level dirs) |
| Skills directory | `C:\Users\Tech\AppData\Local\hermes\skills` |
| Auto-load skills | `master-prompt`, `always-on` |

## A.7 Sessions (`state.db`)

| Property | Value |
|---|---|
| Total sessions | `584` (`516` archived, `68` active) |
| Total messages | `148,481` |
| Total tokens | `838,861,205` (`809.2M` in / `26.4M` out / `3.3M` reasoning) |
| Span | `2026-10-03 → 2026-12-02` |
| `state.db` size | `1,196,097,536` bytes (`~1.19 GB`) |

## A.8 Gateway & Scheduled Tasks

| Property | Value |
|---|---|
| Runtime | `Hermes Agent v0.23.5` (Python `3.14.9`) |
| Main task | `Hermes_Gateway` (`Ready`, running on `:8642`) |
| Supporting tasks | `Hermes-Liveness`, `Hermes-Weekly-Backup`, `HermesChromeOrphanReaper`, `Hermes_Gateway_RestartOnce` |
| Profiles | `coder` & `researcher` **FROZEN** (`2026-11-27`) |

## A.9 Model Routing, Compression & Guardrails

| Property | Value |
|---|---|
| Default model / provider | `deepseek-ai/deepseek-v4.1-flash-maas` via `vertex` (`chat_completions`) |
| Fallback chain | `84` ordered `fallback_providers` (`min_switch_reset_seconds: 60`) |
| Prompt caching | `cache_ttl: 1h` |
| Compression | `micro_compact: true` (every 2 turns), `prepare_ahead: true`, `tail_mode: lean`, `target_ratio: 0.25`, `threshold: 0.7`, `proactive_prune_min_result_chars: 6000` |
| Delegation | `hermes-free` via `omniroute` (`max_concurrent_children: 4`, `max_spawn_depth: 2`) |
| Agent limits | `max_turns: 90`, `reasoning_effort: high`, `api_max_retries: 3`, `agent_cache.idle_ttl_secs: 7200` |
| Guardrails | `tool_budget.mcp_result_size_chars: 8000`, `tool_loop_guardrails.hard_stop_enabled: true`, `empty_response_guard: 0.25 USD` |
| Local runtime | `enabled: false` (LM Studio `:1234` reserved for embeddings & last fallback) |
| Hooks | `on_session_end`: `~/.hermes/agent-hooks/budget_alert.py` |
| Security | `allow_private_urls: true`, `protected_instruction_files: true`, `redact_secrets: ***`, telemetry disabled |
