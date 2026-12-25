# Chapter 1 — Installation and Environment

> Verified from live host: **2026-12-06** (`Hermes Agent v0.23.6`).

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
| Version | `Hermes Agent v0.23.6` (`2026.9.24`, stable, local commit `a6d60eda2aa6`) |
| Install method | `git` |
| Install directory | `C:\Users\<user>\AppData\Local\hermes\hermes-agent` |
| Python (Hermes runtime) | `3.14.9` (note: `py -3.12` used separately for `curl_cffi` / compiled `.exe` scripts) |
| OpenAI SDK | `2.54.0` |

Root: `C:\Users\<user>\AppData\Local\hermes`

| Path | Role |
|---|---|
| `config.yaml` | Main configuration — `3,226` lines, `101,046` bytes, `_config_version: 56` *(post-fix `2026-12-06`)* |
| `state.db` | Sessions, messages, token accounting, FTS5 — `1,246,621,696` bytes (`~1.16 GiB`) |
| `kanban.db`, `shared-state.db`, `projects.db`, `response_store.db`, `runs_idempotency.db`, `verification_evidence.db` | Auxiliary SQLite stores |
| `.env` | Secrets file (`27,852` bytes) — contents not reproduced |
| `auth.json` | Authentication material (`17,856` bytes) — contents not reproduced |
| `SOUL.md`, `MASTER-PROMPT.md` | Agent identity and execution contract *(updated `2026-12-03` with **R0 ZERO-LIE** protocol)* |
| `memories/` | `MEMORY.md` (persistent agent notes), `USER.md` (user profile) |
| `skills/` | `961` `SKILL.md` files across `257` top-level directories |
| `plugins/` | `47` non-dot plugin dirs (+ `2` leftover dot-dirs + `2` metadata files; `34` enabled, `48` disabled in config) |
| `desktop-plugins/` | `13` desktop UI plugins |
| `profiles/` | `coder/`, `researcher/` (currently **FROZEN**), `FROZEN-PROFILES-NOTE.md` |
| `cron/jobs.json` | `12` scheduled job definitions |
| `tools/qdrant/` | Local Qdrant binary (`qdrant.exe`) + tray (`HermesQdrantTray.exe`) on `:16333` |
| `advisor/`, `agent-checkpoints/`, `crew/`, `tokenwatch/`, `scorecard/` | Runtime plugin data & checkpoints |
| `backups/`, `state-snapshots/` | Timestamped configuration and state backups |
| `bin/` | Executables (`9` files) |
| `cache/`, `audio_cache/`, `bootstrap-cache/` | Runtime caches |
| `~/.hermes/agent-hooks/` | External hook scripts (`budget_alert.py` active on `on_session_end`) |

## 1.3 Binaries

| Binary | Role |
|---|---|
| `hermes.exe` / `hermes.cmd` | Main CLI (gateway control, sessions, config, cron, updates) |
| `hermes-acp.exe` / `hermes-acp.cmd` | ACP entry point |
| `uv.exe`, `uvw.exe`, `uvx.exe` | Python toolchain (`uv`) |
| `geckodriver.exe` (`geckodriver.zip`) | WebDriver for browser automation |

## 1.4 Gateway service & Windows scheduled tasks

Command: `hermes.exe gateway status`

| Field | Value |
|---|---|
| Scheduled task | `Hermes_Gateway` — Running (`wscript.exe //B //Nologo "...\Hermes_Gateway.vbs"`) |
| Process state | Running (`http://127.0.0.1:8642/health` → `200 OK`, `version: 0.23.6`, PID `11980` at audit) |
| Listener | `http://127.0.0.1:8642` (shared listener) |
| Profile multiplexing | `gateway.multiplex_profiles: false` *(fixed `2026-12-06`)* |

Registered Hermes Windows Scheduled Tasks (audited `2026-12-06`):

| Task Name | Status | Target Exists? | Purpose |
|---|---|---|---|
| `Hermes_Gateway` | Running | Yes | Persistent gateway service (routing + cron execution) |
| `HermesChromeOrphanReaper` | Ready | Yes | Periodic cleanup of orphaned Chrome/browser automation processes |
| `Hermes-Liveness` | Ready | **Missing** (`D:\Hermes-Setup\scripts\hermes-liveness-hidden.vbs`) | Legacy liveness task — target folder absent (see [Annex D](../annexes/D-config-audit-2026-12-06.md)) |
| `Hermes-Weekly-Backup` | Ready | **Missing** (`D:\Hermes-Setup\scripts\hermes-backup.ps1`) | Legacy weekly backup task — target folder absent (see [Annex D](../annexes/D-config-audit-2026-12-06.md)) |
| `Hermes_Gateway_RestartOnce` | Ready | **Missing** (`...\cache\scratch\gwrestart.bat`) | One-shot restart helper — temporary script cleaned up |

## 1.5 Specialist profiles status

The `coder` and `researcher` profiles created on `2026-11-04` (see [docs/08](08-setup-ops-2026-11-04.md)) were **frozen on `2026-11-27`** (`profiles/FROZEN-PROFILES-NOTE.md`) after detecting 82 stale references to the retired `IcyLoom`/`Osiris`/`IcyCache` stack in their memory files. On `2026-12-06`, the live audit revealed `gateway.multiplex_profiles: true` was still mounting `/p/coder/v1` and `/p/researcher/v1`; this was corrected via `hermes config set gateway.multiplex_profiles false`.
