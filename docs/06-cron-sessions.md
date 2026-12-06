# Chapter 6 — Cron Jobs & Sessions

> Verified from live host: **2026-12-06** (`cron/jobs.json` + read-only SQL on `state.db`).

## 6.1 Cron Jobs (12 Active)

The Hermes installation runs **12 cron jobs** defined in `cron/jobs.json` — **all 12 enabled** (up from 11 on `2026-12-02` after adding `job-search-weekly`).

### Job Inventory

| # | Name | Schedule | Enabled | Model Pin | Last Status (`2026-12-06`) |
|---|---|---|---|---|---|
| 1 | `Daily AI & Models Intelligence Brief` | `0 7 * * *` (daily 07:00) | Yes | *(unpinned)* | `error` *(24k ctx bug — root cause fixed `14:31`)* |
| 2 | `model-sentinel` | `0 7,19 * * *` (07:00 & 19:00) | Yes | *(unpinned)* | `ok` |
| 3 | `Morning briefing` | `0 8 * * *` (daily 08:00) | Yes | *(unpinned)* | `error` *(24k ctx bug — root cause fixed `14:31`)* |
| 4 | `Daily summary` | `15 8 * * *` (daily 08:15) | Yes | *(unpinned)* | `ok` |
| 5 | `nous-expiry-watch` | `30 9 * * *` (daily 09:30) | Yes | *(unpinned)* | `ok` |
| 6 | `ai-events-montreal-free` | `30 10 * * *` (daily 10:30) | Yes | *(unpinned)* | `error` *(24k ctx bug — root cause fixed `14:31`)* |
| 7 | `Quota check` | `0 * * * *` (hourly) | Yes | *(unpinned)* | `ok` |
| 8 | `Gateway liveness watchdog` | `*/10 * * * *` (every 10 min) | Yes | *(unpinned)* | `ok` |
| 9 | `Nous OAuth probe (6h)` | `0 */6 * * *` (every 6 hours) | Yes | *(unpinned)* | `ok` |
| 10 | `Dream nocturne` | `30 3 * * *` (daily 03:30) | Yes | `deepseek-ai/deepseek-v4.1-flash-maas` | `ok` |
| 11 | `Optimisation hebdo` | `0 4 * * 0` (Sunday 04:00) | Yes | `deepseek-ai/deepseek-v4.1-flash-maas` | `ok` |
| 12 | `job-search-weekly` | `0 19 * * 1` (Monday 19:00) | Yes | *(unpinned)* | *(pending first run)* |

### Cron Policy & 2026-12-06 Incident Fix
- **Root cause of the 3 Dec 6 errors:** Unpinned jobs inherited `model.default = omniroute/hermes-free`, which OmniRoute reported as `context_length: 24000` (below Hermes Agent's `64,000` minimum). Switching `model.default` to `hermes-verified-free` (`131,072` native context) resolved the guardrail failure. See [Annex D](../annexes/D-config-audit-2026-12-06.md).
- **Staggered schedules:** Morning jobs remain staggered (`07:00`, `08:00`, `08:15`, `09:30`, `10:30`) to avoid RAM/CPU spikes on the Latitude 5420.
- **Self-maintenance:** `Dream nocturne` (nightly 03:30) and `Optimisation hebdo` (Sun 04:00) both ran cleanly on `2026-12-06` (`ok`).

## 6.2 Sessions (`state.db`)

### Overview

The `state.db` database (`1,246,621,696` bytes / `~1.16 GiB`) contains **624 sessions** (`591` archived, `33` active) and **152,986 messages** spanning **`2026-10-03 → 2026-12-06`** (64 days of active use).

### Sessions by Source

| Source | Count | Share |
|---|---|---|
| `local` | 251 | 40.2% |
| `cron` | 196 | 31.4% |
| `oneshot` | 73 | 11.7% |
| `subagent` | 25 | 4.0% |
| `telegram` | 24 | 3.8% |
| `gui` | 21 | 3.4% |
| `api_server` | 18 | 2.9% |
| `kanban` | 12 | 1.9% |
| `cli` | 2 | 0.3% |
| `desktop` | 2 | 0.3% |
| **Total** | **624** | **100%** |

### Token Consumption (Lifetime)

| Metric | `2026-11-02` | `2026-12-02` | `2026-12-06` |
|---|---|---|---|
| Non-cache tokens (`in + out + reasoning`) | 287,216,338 | 838,861,205 | **851,684,204** |
| Input tokens | 276,999,011 | 809,185,301 | **821,051,052** |
| Output tokens | 9,383,612 | 26,418,749 | **27,237,267** |
| Reasoning tokens | 833,715 | 3,257,155 | **3,395,885** |
| Cache read tokens | — | — | **1,063,958,574** |
| Avg non-cache tokens / session | 1,622,805 | 1,436,406 | **1,364,879** |
| Avg messages / session | 329 | 254 | **245** |

> Efficiency continues to improve: average non-cache tokens/session dropped from `1.62M` (`2026-11-02`) → `1.44M` (`2026-12-02`) → **`1.36M`** (`2026-12-06`), while prompt caching absorbed **`1.064B`** cache-read tokens.

## 6.3 Gateway Status

| Property | Value |
|---|---|
| Task name | `Hermes_Gateway` |
| Status | `Running` (`http://127.0.0.1:8642/health` → `200 OK`, `version: 0.23.6`) |
| Process PID | `11980` (at initial audit; see [docs/10](10-update-audit-addendum-2026-12-06.md) for post-fix status) |
| Profile multiplexing | `gateway.multiplex_profiles: false` *(fixed `2026-12-06` so frozen `coder`/`researcher` profiles are not mounted)* |
| Scale-to-zero | `idle_timeout_minutes: 5` |
