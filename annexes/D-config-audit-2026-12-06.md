# Annex D — Live Config Health Audit & Remediation Ledger (2026-12-06)

> Audit & verification date: **2026-12-06** (`Hermes Agent v0.23.6`, `config.yaml` v56).  
> All edits were preceded by timestamped `.bak` backups (`20261206-143038`) and applied via `hermes config set` / `unset` where applicable.

## D.1 Issues Found & Resolved (`2026-12-06`)

| # | Severity | Finding (Evidence) | Fix Applied | Post-Fix Verification |
|---|---|---|---|---|
| 1 | **CRITICAL** | 3 unpinned crons (`Morning briefing`, `Daily AI & Models Intelligence Brief`, `ai-events-montreal-free`) failed at `13:52–13:53` with `ValueError: Model hermes-free has a context window of 24,000 tokens, which is below the minimum 64,000 required by Hermes Agent.` (`OmniRoute /v1/models` reported `24000` for `hermes-free`, `131072` for `hermes-verified-free`) | `hermes config set model.default hermes-verified-free` & `hermes config set delegation.model hermes-verified-free` | `hermes.exe chat -Q --oneshot --max-turns 2 -q "Reply with exactly: HERMES_OK"` → **`HERMES_OK`** (exit `0`) |
| 2 | **HIGH** | Qdrant collection `hermes_qwen3_memory` expected by `C:\AI\EmbeddingDB\hermes_qdrant_mcp.py` (`127.0.0.1:16333`) was missing — only `hermes_skills_index` existed | Created `hermes_qwen3_memory` (`size=2560`, `Distance.EUCLID`) on `127.0.0.1:16333` | `GET /collections` returns `['hermes_qwen3_memory', 'hermes_skills_index']`; `hermes_qdrant_mcp.get_collection().count()` → `0` (`HTTP 200 OK`, `Status: green`) |
| 3 | **MEDIUM** | Frozen profiles `coder` & `researcher` (`FROZEN-PROFILES-NOTE.md`) were still exposed on gateway listener (`/p/coder/v1`, `/p/researcher/v1`) because `gateway.multiplex_profiles: true` | `hermes config set gateway.multiplex_profiles false` | `hermes config get gateway.multiplex_profiles` → `false` *(takes effect on next gateway restart)* |
| 4 | **MEDIUM** | `hermes config check` flagged 2 unknown toolsets in `platform_toolsets.cli`: `crystallize` (disabled plugin) and `hermes-connector` | Cleaned `platform_toolsets.cli` via `hermes config set` | `hermes config check` → **`Config version: 56 ✓` (`0` warnings)** |
| 5 | **LOW** | Dual `reasoning_effort`: unrecognized root `reasoning_effort: medium` vs canonical `agent.reasoning_effort: high` | `hermes config unset reasoning_effort` | Root key removed (`None`); `agent.reasoning_effort: high` preserved |
| 6 | **LOW** | Legacy `C:\Users\<user>\.hermes\config.yaml` still had retired `loom: enabled: true` and `default: hermes-free` | Disabled `loom` (`enabled: false`) and updated default to `hermes-verified-free` (backed up first) | Verified file contents cleanly updated |

## D.2 Open Operational Items (Tracked — Intentionally Not Auto-Deleted)

These items were verified during the `2026-12-06` audit and left intact pending explicit decision (rebuild vs delete):

| # | Item | Live Finding | Recommended Action |
|---|---|---|---|
| A | **Scheduled task `Hermes-Liveness`** | Target `D:\Hermes-Setup\scripts\hermes-liveness-hidden.vbs` does **not** exist (`D:\Hermes-Setup` removed) | Note: Hermes already runs internal cron `Gateway liveness watchdog` every 10 min (`ok`). Either recreate `D:\Hermes-Setup` scripts or unregister the orphaned Windows task. |
| B | **Scheduled task `Hermes-Weekly-Backup`** | Target `D:\Hermes-Setup\scripts\hermes-backup.ps1` does **not** exist | Recreate backup script under `C:\Users\<user>\AppData\Local\hermes\scripts\` (or `D:\Backups\`) and retarget the task. |
| C | **Scheduled task `Hermes_Gateway_RestartOnce`** | Target `...\cache\scratch\gwrestart.bat` does **not** exist (one-shot artifact) | Unregister orphaned helper task when convenient. |
| D | **Gateway restart for `multiplex_profiles: false`** | Running `Hermes_Gateway` process (PID `11980`, started `2026-12-04`) loads `multiplex_profiles` at startup | Restart externally via `schtasks /run /tn Hermes_Gateway` during a quiet window to unmount `/p/coder/v1` and `/p/researcher/v1`. |
| E | **2 pinned cron jobs** | `Dream nocturne` and `Optimisation hebdo` remain pinned to `deepseek-ai/deepseek-v4.1-flash-maas` (both succeeded `2026-12-06`) | Keep or `--unpin` once the 3 fixed unpinned crons confirm `ok` on their next scheduled runs. |
| F | **`model_catalog.excluded_providers`** | Excludes `openrouter`, while `fallback_providers` (9 routes) and `auxiliary` (4 slots) still reference `openrouter` | Confirm whether `openrouter` should stay excluded from catalog discovery only (current behavior) or be pruned from fallback chains. |
| G | **Leftover dot-dirs in `plugins/`** | `.hermes-connector-previous-1793374530-3267ce` and `.update-qqnouulc` | Safe to archive/remove during next maintenance window. |

## D.3 Local Service Health Snapshot (`2026-12-06`)

| Service | Probe Endpoint | Result |
|---|---|---|
| Hermes Gateway | `http://127.0.0.1:8642/health` | **UP `200`** (`hermes-agent` `0.23.6`) |
| OmniRoute | `http://127.0.0.1:20128/v1/models` | **UP `200`** (`hermes-verified-free` `131k` ctx) |
| Qdrant | `http://127.0.0.1:16333/collections` | **UP `200`** (`hermes_skills_index` + `hermes_qwen3_memory`) |
| LM Studio | `http://127.0.0.1:1234/v1/models` | **UP `200`** |

## D.4 Backups Created During Remediation

- `C:\Users\<user>\AppData\Local\hermes\config.yaml.bak.20261206-143038`
- `C:\Users\<user>\.hermes\config.yaml.bak.20261206-143038`
- `D:\Backups\hermes-environment-bak-20261206-143059\` (all 16 pre-edit documentation files)
