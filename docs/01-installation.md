# Chapter 1 — Installation and Environment

> Verified from live host: **2026-12-02** (`Hermes Agent v0.23.5`).

## 1.1 Host hardware and OS

| Item | Value |
|---|---|
| Machine | Dell Latitude 5420 |
| CPU | Intel Core i7-1185G7 |
| RAM | 32 GB (hard operational ceiling: ~35% RAM target) |
| GPU | Intel Iris Xe, 0 GB dedicated VRAM |
| Inference | CPU only, no CUDA |
| OS | Windows 11 build 26300 |
| Shells | PowerShell 7 (`pwsh`), Git-Bash (MSYS) |
| User | Tech |
| Timezone | America/Montreal |

Because there is no GPU, all local inference runs on CPU. `local_runtime` is kept `false` and LM Studio is reserved for Qdrant embeddings and last-resort fallback to preserve RAM and CPU for interactive work.

## 1.2 Hermes runtime & root layout

| Runtime Property | Value |
|---|---|
| Version | `Hermes Agent v0.23.5` (`2026.9.24`, stable, local commit `a428f5344f77`) |
| Install method | `git` |
| Install directory | `C:\Users\Tech\AppData\Local\hermes\hermes-agent` |
| Python (Hermes runtime) | `3.14.9` (note: `py -3.12` used separately for `curl_cffi` / compiled `.exe` scripts) |
| OpenAI SDK | `2.54.0` |

Root: `C:\Users\Tech\AppData\Local\hermes`

| Path | Role |
|---|---|
| `config.yaml` | Main configuration — `4,734` lines, `160,828` bytes, `_config_version: 54` |
| `state.db` | Sessions, messages, token accounting, FTS5 — `1,196,097,536` bytes (`~1.19 GB`) |
| `kanban.db`, `shared-state.db`, `projects.db`, `response_store.db`, `runs_idempotency.db`, `verification_evidence.db` | Auxiliary SQLite stores |
| `.env` | Secrets file (`27,782` bytes) — contents not reproduced |
| `auth.json` | Authentication material (`17,602` bytes) — contents not reproduced |
| `SOUL.md`, `MASTER-PROMPT.md` | Agent identity and execution contract |
| `memories/` | `MEMORY.md` (persistent agent notes), `USER.md` (user profile) |
| `skills/` | `961` `SKILL.md` files across `257` top-level directories |
| `plugins/` | `51` entries (`34` enabled, `48` disabled in config) |
| `profiles/` | `coder/`, `researcher/` (currently **FROZEN**), `FROZEN-PROFILES-NOTE.md` |
| `cron/jobs.json` | `11` scheduled job definitions |
| `advisor/`, `agent-checkpoints/`, `crew/`, `tokenwatch/`, `scorecard/` | Runtime plugin data & checkpoints |
| `backups/`, `state-snapshots/` | Timestamped configuration and state backups |
| `bin/` | Executables (`9` files) |
| `cache/`, `audio_cache/`, `bootstrap-cache/` | Runtime caches |
| `~/.hermes/agent-hooks/` | External hook scripts (`budget_alert.py` active on `on_session_end`) |

## 1.3 Binaries

| Binary | Role |
|---|---|
| `hermes.exe` / `hermes.cmd` | Main CLI (gateway control, sessions, config, updates) |
| `hermes-acp.exe` / `hermes-acp.cmd` | ACP entry point |
| `uv.exe`, `uvw.exe`, `uvx.exe` | Python toolchain (`uv`) |
| `geckodriver.exe` (`geckodriver.zip`) | WebDriver for browser automation |

## 1.4 Gateway service & Windows scheduled tasks

Command: `hermes.exe gateway status`

| Field | Value |
|---|---|
| Scheduled task | `Hermes_Gateway` — Ready (`wscript.exe //B //Nologo "...\Hermes_Gateway.vbs"`) |
| Process state | Running (PID `18048` at inspection) |
| Listener | `http://127.0.0.1:8642` (shared listener) |
| Last run | `2026-12-02 00:57:47` — Result `0` (success) |

Registered Hermes Windows Scheduled Tasks:

| Task Name | Status | Purpose |
|---|---|---|
| `Hermes_Gateway` | Ready | Persistent gateway service (routing + cron execution) |
| `Hermes-Liveness` | Ready | Periodic TCP liveness check on `:8642` + Telegram alert on outage |
| `Hermes-Weekly-Backup` | Ready | Weekly backup (Mondays 03:00) with SHA-256 manifest |
| `HermesChromeOrphanReaper` | Ready | Periodic cleanup of orphaned Chrome/browser automation processes |
| `Hermes_Gateway_RestartOnce` | Ready | One-shot helper task for clean external gateway restarts |

## 1.5 Specialist profiles status

The `coder` and `researcher` profiles created on `2026-11-04` (see [docs/08](08-setup-ops-2026-11-04.md)) were **frozen on `2026-11-27`** (`profiles/FROZEN-PROFILES-NOTE.md`) after detecting 82 stale references to the retired `IcyLoom`/`Osiris`/`IcyCache` stack in their memory files. They are not loaded at runtime until their `USER.md` and `MEMORY.md` files are fully cleaned.
