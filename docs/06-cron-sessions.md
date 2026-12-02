# Chapter 6 — Cron Jobs & Sessions

> Verified from live host: **2026-12-02** (`cron/jobs.json` + read-only SQL on `state.db`).

## 6.1 Cron Jobs (11 Active)

The Hermes installation runs **11 cron jobs** defined in `cron/jobs.json` — **all 11 enabled** (up from 7 total / 6 enabled in November).

### Job Inventory

| # | Name | Schedule | Enabled | State | Last Status |
|---|---|---|---|---|---|
| 1 | `Daily AI & Models Intelligence Brief` | `0 7 * * *` (daily 07:00) | Yes | `scheduled` | *(pending next run)* |
| 2 | `model-sentinel` | `0 7,19 * * *` (07:00 & 19:00) | Yes | `scheduled` | `ok` |
| 3 | `Morning briefing` | `0 8 * * *` (daily 08:00) | Yes | `scheduled` | *(pending next run)* |
| 4 | `Daily summary` | `15 8 * * *` (daily 08:15) | Yes | `scheduled` | `ok` |
| 5 | `nous-expiry-watch` | `30 9 * * *` (daily 09:30) | Yes | `scheduled` | `ok` |
| 6 | `ai-events-montreal-free` | `30 10 * * *` (daily 10:30) | Yes | `scheduled` | `ok` |
| 7 | `Quota check` | `0 * * * *` (hourly) | Yes | `scheduled` | `ok` |
| 8 | `Gateway liveness watchdog` | `*/10 * * * *` (every 10 min) | Yes | `scheduled` | `ok` |
| 9 | `Nous OAuth probe (6h)` | `0 */6 * * *` (every 6 hours) | Yes | `scheduled` | `ok` |
| 10 | `Dream nocturne` | `30 3 * * *` (daily 03:30) | Yes | `scheduled` | *(pending next run)* |
| 11 | `Optimisation hebdo` | `0 4 * * 0` (Sunday 04:00) | Yes | `scheduled` | *(pending next run)* |

### Cron Policy & Evolution
- **Unpinned routing**: Cron jobs use gateway default routing + fallback chain rather than hardcoded single models, avoiding silent failures when free-tier models rotate out.
- **Staggered schedules**: Morning jobs were staggered (`07:00`, `08:00`, `08:15`, `09:30`, `10:30`) to avoid simultaneous RAM/CPU spikes on the Latitude 5420.
- **Self-maintenance**: Added `Dream nocturne` (nightly memory/maintenance consolidation) and `Optimisation hebdo` (weekly Sunday optimization pass), plus `model-sentinel` and `Nous OAuth probe (6h)`.

## 6.2 Sessions (`state.db`)

### Overview

The `state.db` database (`1,196,097,536` bytes / `~1.19 GB`) contains **584 sessions** (`516` archived, `68` active) and **148,481 messages** spanning **`2026-10-03 → 2026-12-02`** (60 days of active use).

### Sessions by Source

| Source | Count | Share |
|---|---|---|
| `local` | 242 | 41.4% |
| `cron` | 166 | 28.4% |
| `oneshot` | 72 | 12.3% |
| `subagent` | 25 | 4.3% |
| `telegram` | 24 | 4.1% |
| `gui` | 21 | 3.6% |
| `api_server` | 18 | 3.1% |
| `kanban` | 12 | 2.1% |
| `cli` | 2 | 0.3% |
| `desktop` | 2 | 0.3% |
| **Total** | **584** | **100%** |

### Token Consumption (Lifetime)

| Metric | Value (`2026-11-02`) | Value (`2026-12-02`) |
|---|---|---|
| Total tokens | 287,216,338 | **838,861,205** |
| Input tokens | 276,999,011 | **809,185,301** |
| Output tokens | 9,383,612 | **26,418,749** |
| Reasoning tokens | 833,715 | **3,257,155** |
| Avg tokens / session | 1,622,805 | **1,436,406** |
| Avg messages / session | 329 | **254** |

> Notice the drop in average tokens/session (`1.62M → 1.44M`) and messages/session (`329 → 254`) as context compression (`micro_compact`), MCP pruning (`8/78`), and session archiving took effect.

## 6.3 Gateway Status

| Property | Value |
|---|---|
| Task name | `Hermes_Gateway` |
| Status | `Ready` / Process running (PID `18048` at inspection) |
| Last run time | `2026-12-02 00:57:47` |
| Last run result | `0` (success) |
| Shared listener | `http://127.0.0.1:8642` |
