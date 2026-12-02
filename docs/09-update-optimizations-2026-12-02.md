# 09 — Update `v0.23.5` & Runtime Optimizations (2026-12-02)

This operational log records the major upgrade and optimization cycle verified on the live Hermes host on **2026-12-02** (read-only inspection, all secrets redacted).

## 1. Runtime Upgrade — `Hermes Agent v0.23.5`

| Property | Previous (`2026-11-02`) | Current (`2026-12-02`) |
|---|---|---|
| Hermes version | Pre-v0.23 baseline | **`v0.23.5`** (`2026.9.24`, git `a428f5344f77`) |
| Python (Hermes runtime) | — | **`3.14.9`** |
| OpenAI SDK | — | **`2.54.0`** |
| `config.yaml` | `3,318` lines (`v51`, 31 sections) | **`4,734` lines (`v54`, 50 sections)** |

## 2. Architecture Simplification — Retiring Legacy Middleware

- **Retired:** `IcyCache` (`:8080`), `IcyLoom` / `Loom`, and `Osiris` are no longer part of the active runtime, MCP config, or auto-load skills.
- **Replaced by native Hermes primitives:**
  - Direct `vertex` default (`deepseek-ai/deepseek-v4.1-flash-maas`) + **`84` ordered `fallback_providers`**
  - Native `prompt_caching` (`1h` TTL)
  - Native `compression` (`micro_compact` every 2 turns, `prepare_ahead`, `tail_mode: lean`, `target_ratio: 0.25`, `threshold: 0.7`, `proactive_prune_min_result_chars: 6000`)
  - `skills.auto_load` updated to `master-prompt` + `always-on`
  - Hooks simplified to `on_session_end` → `budget_alert.py` only

## 3. MCP Footprint Pruning (`78` declared → `8` active)

Keeping 50+ MCP servers enabled bloated every prompt's tool schema and wasted RAM on a 32 GB CPU-only laptop.
- **Enabled (8):** `ai_stack_github`, `apify`, `context7`, `craft-anything`, `desktopcommander`, `pwsh`, `qwen-chroma`, `windows-mcp`
- **Disabled (70):** Kept in `config.yaml` (`enabled: false`) for instant on-demand re-activation.

## 4. Guardrails, Delegation & Self-Maintenance

- **Guardrails:** `tool_budget.mcp_result_size_chars: 8000`, `tool_loop_guardrails.hard_stop_enabled: true`, `empty_response_guard` (`0.25 USD`), `max_turns: 90`, `local_runtime.enabled: false`.
- **Delegation:** `hermes-free` via `omniroute`, `max_concurrent_children: 4`, `max_spawn_depth: 2`, `auxiliary.free_only: true`.
- **Cron expansion (`7 → 11` active):** Added `Dream nocturne` (daily 03:30), `Optimisation hebdo` (Sun 04:00), `model-sentinel` (07:00 & 19:00), `Nous OAuth probe (6h)`, `Gateway liveness watchdog` (10 min), `ai-events-montreal-free` (10:30), and re-enabled hourly `Quota check`.
- **Windows maintenance:** Added `HermesChromeOrphanReaper` scheduled task to clean up orphaned browser processes.

## 5. Profile Hygiene (`2026-11-27`)

- `coder` and `researcher` profiles were **frozen** (`profiles/FROZEN-PROFILES-NOTE.md`) after finding 82 stale references to `IcyLoom`/`Osiris`/`IcyCache` in their memory files. They remain unloaded until cleaned.

## 6. Observed Impact (`state.db`)

- **Scale:** `584` sessions (`516` archived), `148,481` messages, **`838.9M` tokens** (`2026-10-03 → 2026-12-02`).
- **Efficiency trend:** Average tokens/session dropped from `1.62M` (`2026-11-02`) to **`1.44M`** (`2026-12-02`), and average messages/session dropped from `329` to **`254`**.
