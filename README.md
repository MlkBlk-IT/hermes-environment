> **Hermes Environment — living technical record of a CPU-only Hermes Agent (v0.23.6) runtime: 624 sessions, 851.7M tokens (+1.06B cache), 63 fallbacks, MCP routing, Qdrant memory, Windows 11.**

<div align="center"><a href="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/mlkblk-banner-current.svg"><img src="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/mlkblk-banner-current.svg" width="100%" alt="MLKBLK — AI Systems Architect · Hermes Environment" /></a></div>

<h1 align="center" style="color: #16233A;">Hermes Environment</h1>

<p align="center" style="font-size: 1.1rem; color: #17A398; font-weight: 500;">
  Part of the <a href="https://github.com/MlkBlk-IT">MLKBLK-IT ecosystem</a> — local-first AI infrastructure, documented live.
</p>

<p align="center">
  <a href="https://img.shields.io/badge/Hermes-v0.23.6-4285f4?style=for-the-badge&logo=github&labelColor=0b1f4d"><img src="https://img.shields.io/badge/Hermes-v0.23.6-4285f4?style=for-the-badge&logo=github&labelColor=0b1f4d" alt="Hermes Agent v0.23.6"/></a>
  <a href="https://img.shields.io/badge/Status-Living_Project-17A398?style=for-the-badge&labelColor=0b1f4d"><img src="https://img.shields.io/badge/Status-Living_Project-17A398?style=for-the-badge&labelColor=0b1f4d" alt="Living Project"/></a>
  <a href="https://img.shields.io/badge/Windows-11_Build_26300-0078D4?style=for-the-badge&logo=windows&labelColor=0b1f4d"><img src="https://img.shields.io/badge/Windows-11_Build_26300-0078D4?style=for-the-badge&logo=windows&labelColor=0b1f4d" alt="Windows 11"/></a>
  <a href="https://img.shields.io/badge/Local_Inference-CPU_Only-ea4335?style=for-the-badge&labelColor=0b1f4d"><img src="https://img.shields.io/badge/Local_Inference-CPU_Only-ea4335?style=for-the-badge&labelColor=0b1f4d" alt="CPU Only"/></a>
  <a href="https://img.shields.io/badge/Providers-15-34a853?style=for-the-badge&labelColor=0b1f4d"><img src="https://img.shields.io/badge/Providers-15-34a853?style=for-the-badge&labelColor=0b1f4d" alt="15 Providers"/></a>
  <a href="https://img.shields.io/badge/MCP_Servers-6_Active_/_79-17A398?style=for-the-badge&labelColor=0b1f4d"><img src="https://img.shields.io/badge/MCP_Servers-6_Active_/_79-17A398?style=for-the-badge&labelColor=0b1f4d" alt="6 Active of 79 MCP Servers"/></a>
  <a href="https://img.shields.io/badge/Skills-961-4285f4?style=for-the-badge&labelColor=0b1f4d"><img src="https://img.shields.io/badge/Skills-961-4285f4?style=for-the-badge&labelColor=0b1f4d" alt="961 Skills"/></a>
  <a href="https://img.shields.io/badge/Plugins-34_Active-fbbc04?style=for-the-badge&labelColor=0b1f4d"><img src="https://img.shields.io/badge/Plugins-34_Active-fbbc04?style=for-the-badge&labelColor=0b1f4d" alt="34 Active Plugins"/></a>
  <a href="https://github.com/MlkBlk-IT/hermes-environment/releases"><img src="https://img.shields.io/github/downloads/MlkBlk-IT/hermes-environment/total?style=for-the-badge&logo=github&label=Downloads&labelColor=0b1f4d&color=34a853" alt="Downloads" /></a>
  <a href="https://github.com/MlkBlk-IT/hermes-environment"><img src="https://komarev.com/ghpvc/?username=MlkBlk-IT-hermes-environment&style=for-the-badge&color=4285f4&label=PAGE+VIEWS&labelColor=0b1f4d" alt="Page Views" /></a>
</p>

---

> [!NOTE]
> ### 🌱 Living Project — Evolving in Public
> **This repository is a living engineering logbook, not a frozen tutorial.**
> I use this Hermes environment every day — I update it, optimize it, experiment with new patterns, retire tools that no longer earn their keep, break things, audit & fix live config issues, measure the impact, and document what actually works.
> Follow the commit history and `docs/08–10+` operational logs to see how a real, `$0`-budget, CPU-only AI agent setup evolves over time as we learn by doing.

---

## At a glance

| | |
|---|---|
| **What it is** | The **live, empirically verified technical record** of a Hermes Agent (`v0.23.6`) install on a Dell Latitude 5420 (Windows 11 build 26300, 32 GB RAM, Iris Xe, **0 VRAM** — CPU-only inference). |
| **What it covers** | 15 providers · OmniRoute default (`hermes-verified-free`) + 63 fallback routes · 79 MCP servers (**6 active** / 73 disabled) · 961 skills · 34 active plugins (+ 13 desktop plugins) · 12 cron jobs · 624 sessions (`851.7M` non-cache + `1.064B` cache-read tokens) · 52 dirs on `D:`. |
| **What it is not** | Not an installer, not a runtime, not a static spec. Every metric is verified directly from the live machine, then redacted ([Annex B](annexes/B-redacted-secrets.md)). |
| **Latest verification** | **2026-12-06** (`Hermes Agent v0.23.6`, `config.yaml` v56 / 3,226 lines, `hermes config check`: `0` warnings). Counts evolve continuously as the setup is iterated on. |
| **Layout** | `00-PREFACE` · `01-TABLE-OF-CONTENTS` · `02-GLOSSARY` · `docs/01→10` · `annexes/A→D` · `assets/figures/` |

---

## What's new — 2026-12-06 — `v0.23.6` Upgrade, OmniRoute Routing, R0 Protocol & Live Audit Fixes

| Tag | Change | Evidence |
|---|---|---|
| 🚀 upgrade | Upgraded to **Hermes Agent `v0.23.6`** (`a6d60eda2aa6`), `config.yaml` `v56` slimmed `-37%` (`4,734 → 3,226` lines) | `hermes.exe --version`, `config.yaml` |
| 🔀 routing | Default routed through local **OmniRoute** (`:<ROUTER_PORT>`) + **`63` fallback routes** + 4-tier delegation **`model_map`** (`fast`/`anon`/`vision`/`deep`) | `config.yaml` v56 |
| 🛠️ fix | Fixed 3 failing crons (`hermes-free` 24k ctx < 64k min) by switching default & delegation to **`hermes-verified-free`** (`131k` ctx); disabled `gateway.multiplex_profiles`; unset stale root `reasoning_effort`; cleaned `platform_toolsets.cli` (`0` warnings); recreated Qdrant `hermes_qwen3_memory` (`2560d` EUCLID, `green`); disabled retired `loom` in `~/.hermes/config.yaml` | `hermes config check`, Qdrant `:<QDRANT_PORT>` |
| ⚡ mcp | Further pruned active MCP servers to **`6` active / `73` disabled (`79` declared)** — added `nous-portal`, disabled `apify`, `craft-anything`, `desktopcommander` | `config.yaml` v56 |
| 🛡️ contract | Adopted **R0 ZERO-LIE** verification protocol in `SOUL.md` & `MASTER-PROMPT.md` (`2026-12-03`) | `SOUL.md`, `MASTER-PROMPT.md` |
| ⏱️ ops | Added 12th cron job (`job-search-weekly`); audited Windows scheduled tasks & logged missing `<WORKSPACE_ROOT>/Hermes-Setup` targets | `cron/jobs.json`, `Get-ScheduledTask` |
| 📖 addenda | Full `2026-12-06` operational addendum + config health remediation ledger | [docs/10](docs/10-update-audit-addendum-2026-12-06.md) · [Annex D](annexes/D-config-audit-2026-12-06.md) |

<details>
<summary>Previous update — 2026-12-02 — v0.23.5 Update, Legacy Retirement & Context Optimizations</summary>

| Tag | Change | Evidence |
|---|---|---|
| 🚀 upgrade | Upgraded to **Hermes Agent `v0.23.5`** (`a428f5344f77`), Python `3.14.9`, OpenAI SDK `2.54.0` | `hermes.exe --version` |
| 🧹 simplify | **Retired** `IcyCache`, `IcyLoom`, and `Osiris` from the active runtime chain | Direct routing + `fallback_providers` |
| ⚡ optimize | Pruned active MCP footprint to **8 enabled / 70 disabled** (78 declared) | `config.yaml` v54 (4,734 lines) |
| 🧠 context | Enabled `micro_compact` (every 2 turns), `prepare_ahead`, `tail_mode: lean`, `prompt_caching: 1h`, `tool_budget` (`8,000` chars), `tool_loop_guardrails` | `config.yaml` v54 |
| 🧊 safety | Froze `coder` & `researcher` profiles (`2026-11-27`) due to legacy memory references | `profiles/FROZEN-PROFILES-NOTE.md` |
| 📖 full log | Detailed breakdown of the update & optimizations | [docs/09-update-optimizations-2026-12-02.md](docs/09-update-optimizations-2026-12-02.md) |

</details>

<details>
<summary>Previous update — 2026-11-28 — Repository hygiene & unified visuals</summary>

| Tag | Change | Evidence |
|---|---|---|
| 🔐 security | Full-history secret scan | gitleaks 8.30.1 · all branches · 0 findings |
| 🧹 privacy | Git history sanitised: author identity → GitHub noreply; local network details redacted | verified on a fresh clone: 0 occurrences |
| 🛡️ hardening | GitHub secret scanning + push protection enabled | repository settings |
| 🎨 visuals | Unified MLKBLK banner v5 (same design system as the profile) | `assets/mlkblk-banner-v5.svg` |

</details>

---

## 🎯 Purpose

This repository documents the **complete, empirically verified state** of a daily-driver Hermes Agent installation on a Dell Latitude 5420 (Windows 11, build 26300, 32 GB RAM, Intel Iris Xe — **no GPU, CPU-only inference**).

Every metric, figure, and configuration detail comes from **direct inspection and runtime verification of the live installation** — files, SQLite databases, running services, and runtime probes. No assumptions, no memory recalls.

---

## 🏗️ Architecture Overview

<p align="center">
  <a href="https://github.com/MlkBlk-IT/hermes-environment/blob/main/assets/figures/fig_architecture.png"><img src="assets/figures/fig_architecture.png" alt="System Architecture (2026-11-01 baseline)" width="900"/></a>
</p>
<p align="center"><sub><i>Note: Static PNG figures in <code>assets/figures/</code> reflect the 2026-11-01 baseline snapshot. The current 2026-12-06 routing chain is shown below.</i></sub></p>

The active routing chain verified on **2026-12-06** stays strictly `$0` / free-tier first (with `IcyCache` / `IcyLoom` / `Osiris` retired):

```text
Hermes Agent v0.23.6 (Gateway :<API_PORT>, multiplex_profiles: false)
  ├─ Default: omniroute (:<ROUTER_PORT>, hermes-verified-free, 131k ctx) + prompt_caching (1h)
  ├─ Fallback chain: 63 ordered routes across omniroute, nvidia, vertex, openrouter, kilo, cloudflare, gemini, groq, mistral-custom, nous
  ├─ Delegation: omniroute (hermes-verified-free) + model_map (fast / anon / vision / deep) — max 4 concurrent, depth 2
  ├─ Memory: qwen-chroma-auto → Qdrant (:<QDRANT_PORT>, hermes_qwen3_memory 2560d EUCLID + hermes_skills_index) + LM Studio (:<LLM_PORT>)
  └─ Last resort: LM Studio (:<LLM_PORT>, CPU-only, local_runtime: false)
```

---

## 📊 Key Metrics (Live Verified — 2026-12-06)

| Component | Count | Detail |
|-----------|-------|--------|
| **Hermes Runtime** | `v0.23.6` | Git install (`a6d60eda2aa6`), Python `3.14.9`, OpenAI SDK `2.54.0` |
| **Config** | `v56` | `config.yaml`: `3,226` lines (`101,046` bytes), `50` top-level sections, `0` warnings |
| **LLM Providers** | `15` | `cloudflare`, `copilot`, `groq`, `huggingface`, `kilo`, `llm7io`, `lmstudio`, `mistral-custom`, `nous`, `nvidia`, `ollama`, `omniroute`, `openrouter`, `ovhcloud`, `vertex` |
| **Fallback Routes** | `63` | Ordered multi-provider fallback list across `10` providers (`min_switch_reset_seconds: 60`) |
| **MCP Servers** | `6` active / `79` declared | Active: `ai_stack_github`, `context7`, `nous-portal`, `pwsh`, `qwen-chroma`, `windows-mcp` (`73` disabled) |
| **Skills** | `961` | `961` `SKILL.md` files across `257` top-level dirs (`auto_load`: `master-prompt`, `always-on`) |
| **Plugins** | `34` active / `48` disabled | `47` plugin dirs + `13` `desktop-plugins/` — incl. `advisor`, `agent-checkpoint`, `crew`, `escalation-governor`, `foreman`, `memory-wiki`, `rtk-rewrite`, `skill-retrieval`, `tokenwatch`, `toolrecall-light`, `vaultknox`, `vt-check` |
| **Cron Jobs** | `12` (all enabled) | Briefings (7/8/8:15 AM), `nous-expiry-watch`, `Quota check` (hourly), `ai-events-montreal-free`, `Gateway liveness watchdog` (10 min), `Nous OAuth probe` (6h), `model-sentinel` (7/19h), `Dream nocturne` (3:30 AM), `Optimisation hebdo` (Sun 4 AM), `job-search-weekly` (Mon 19h) |
| **Sessions** | `624` (`591` archived) | `state.db` (`1.16 GiB`), `152,986` messages, **`851.7M` non-cache tokens** + **`1.064B` cache-read tokens** |
| **Projects on D:** | `52` dirs | Hermes ecosystem, labs, security tools, Android & Windows apps |

---

## 🌐 Ecosystem — Built on Hermes

<div align="center"><a href="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/projects-map-v4.svg"><img src="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/projects-map-v4.svg" width="100%" alt="MLKBLK-IT Ecosystem Map v4" /></a></div>

Every project in [@MlkBlk-IT](https://github.com/MlkBlk-IT) is built, tested, and documented **on this Hermes environment**.

| Project | Repo | What it is |
|---------|------|------------|
| **HERMES environment** | [hermes-environment](https://github.com/MlkBlk-IT/hermes-environment) | This repo — living verified documentation of the runtime |
| **Lab-SRV1** | [MlkBlk-IT/Lab-SRV1](https://github.com/MlkBlk-IT/Lab-SRV1) | Hyper-V & Windows Server security lab — AD, GPO, hardening, detection |
| **Redmi HomeLab** | [MlkBlk-IT/Redmi-Note-10-HomeLab](https://github.com/MlkBlk-IT/Redmi-Note-10-HomeLab) | Android + Linux + eBPF + networking home lab |
| **FocusDopa** | private | Android focus assistant and reminders |
| **Smart RAM Booster** | [MlkBlk-IT/smart-ram-booster](https://github.com/MlkBlk-IT/smart-ram-booster) | Windows 11 RAM optimizer — native engine, real measurements |
| **ViaRoma** | private | Full AI gateway, built solo in 16h |
| **LoFT** | [MlkBlk-IT/LoFT](https://github.com/MlkBlk-IT/LoFT) | CPU-only LoRA fine-tuning lab (MIT) |
| **Mcp-QadGraph** | [MlkBlk-IT](https://github.com/MlkBlk-IT) | MCP + Qdrant graph integration |
| **IcyCache / Icy-Loom / Osiris** | archived / retired | Earlier experiments (retired from active Hermes runtime in Nov/Dec 2026) |

---

## 🧪 Lab-SRV1

**Lab-SRV1** is the security lab that validates the Hermes environment: a Hyper-V host running Windows Server + Active Directory, used for defensive validation, detection engineering, and remediation drills.

- **[MlkBlk-IT/Lab-SRV1](https://github.com/MlkBlk-IT/Lab-SRV1)** — Hyper-V & Windows Server security lab
- Runs on the same Latitude 5420 documented here — CPU-only, free-tier, read-only evidence collection

---

## 🎨 Design System (MLKBLK-IT v8 Unified Palette)

| Token | Hex | Usage |
|---|---|---|
| **NAVY (Brand)** | `#0b1f4d` | Unified banner canvas, SVG backgrounds, badge `labelColor` |
| **BLUE** | `#4285f4` | Primary accent, Page Views telemetry, MCP & infra highlights |
| **GREEN** | `#34a853` | Verified runtime status, Downloads telemetry, labs |
| **AMBER** | `#fbbc04` | Flagship launches, warnings, pending/frozen states |
| **RED** | `#ea4335` | Alerts, security boundaries, critical metrics |
| **TEAL (Hermes)** | `#17A398` | Hermes runtime accent & baseline charts (`assets/figures/`) |

---

## 📁 Repository Structure

```text
hermes-environment/
├── README.md                                  ← This file (living project overview)
├── 00-PREFACE.md                              ← Why this doc exists, scope, method
├── 01-TABLE-OF-CONTENTS.md                    ← Full TOC with links
├── 02-GLOSSARY.md                             ← Vocabulary used throughout
├── docs/
│   ├── 01-installation.md                     ← Host, paths, binaries, v0.23.6 runtime, gateway
│   ├── 02-configuration.md                    ← config.yaml (3,226 lines, v56) & optimizations
│   ├── 03-mcp-servers.md                      ← 79 declared MCP servers (6 active / 73 disabled)
│   ├── 04-providers-models.md                 ← 15 providers, OmniRoute default, 63 fallbacks, 851.7M + 1.064B cache tokens
│   ├── 05-skills-plugins.md                   ← 961 skills, 34 active / 48 disabled plugins + 13 desktop plugins
│   ├── 06-cron-sessions.md                    ← 12 cron jobs, 624 sessions, state.db (1.16 GiB)
│   ├── 07-projects-ecosystem.md               ← local project inventory (52 dirs) & active/retired infra
│   ├── 08-setup-ops-2026-11-04.md             ← Historical log: versioned setup, backup, profiles, liveness
│   ├── 09-update-optimizations-2026-12-02.md  ← Update v0.23.5, legacy retirement, context/MCP optimizations
│   └── 10-update-audit-addendum-2026-12-06.md ← Addendum: v0.23.6, OmniRoute routing, model_map, R0 protocol & fixes
├── annexes/
│   ├── A-full-inventory.md                    ← Raw summary tables (live 2026-12-06)
│   ├── B-redacted-secrets.md                  ← Secret handling policy (all values redacted)
│   ├── C-personal-notes.md                    ← Observations, rationale, known issues, lessons learned
│   └── D-config-audit-2026-12-06.md           ← Addendum: live config health audit & remediation ledger
└── assets/figures/                            ← Baseline visual charts (2026-11-01 snapshot)
```

---

## 🔐 Security Statement

> **No credential value appears in this documentation.** Every API key, token, secret, project ID, and connection string is replaced by `[REDACTED]`. See [Annex B](annexes/B-redacted-secrets.md) for the full redaction policy.

- `allow_private_urls: true` — permits local-only services (OmniRoute, Qdrant, LM Studio)
- `protected_instruction_files: true` — blocks external content from overriding `SOUL.md` and instruction files
- `redact_secrets: true` — automatic redaction in logs and tool output
- `gateway.multiplex_profiles: false` — frozen legacy profiles remain unmounted
- Telemetry: `shared_metrics: {enabled: false, send: false}`

---

## 🚀 Quick Start (For Reference)

This is a **documentation repository** — not a runnable installer. To replicate the current architecture:

1. **Install Hermes** (Windows): `irm https://hermes.nousresearch.com/install.ps1 | iex` (or git install under `%LOCALAPPDATA%\hermes\hermes-agent`)
2. **Deploy active local services** (on demand):
   - `OmniRoute` → port `20128` (default combo router: `hermes-verified-free`, 131k ctx; probe `/v1/models`)
   - `Qdrant` → port `16333` (`HermesQdrantTray.exe`: `hermes_skills_index` + `hermes_qwen3_memory` 2560-dim EUCLID)
   - `LM Studio` → port `1234` (`text-embedding-qwen3-embedding-4b` for Qdrant + last-resort CPU fallback)
3. **Configure `config.yaml` & `.env`** — set free-tier provider keys in `.env`, configure `fallback_providers`, keep MCP servers pruned to only what you actively need (`6/79`)
4. **Enable auto-load skills**: `master-prompt`, `always-on` (`R0 ZERO-LIE`)

---

## 📈 Live Dashboards & Monitoring

| Service | Endpoint / Command | Purpose |
|---------|--------------------|---------|
| Hermes Gateway | `http://localhost:<API_PORT>/health` / `bin\hermes.exe gateway status` | Scheduled task `Hermes_Gateway` (`200 OK`) |
| OmniRoute | `http://localhost:<ROUTER_PORT>/v1/models` *(note: `/health` is `404`)* | Default & delegation router (`hermes-verified-free`) |
| Qdrant | `http://localhost:<QDRANT_PORT>/collections` | Vector stores (`hermes_skills_index` + `hermes_qwen3_memory`) |
| LM Studio | `http://localhost:<LLM_PORT>/v1/models` | Embeddings + last-resort local fallback |
| Windows Tasks | `Hermes_Gateway`, `HermesChromeOrphanReaper` *(+ legacy `Hermes-Liveness` / `Hermes-Weekly-Backup` audited in Annex D)* | Background health & orphan cleanup |

---

## 🔄 Maintenance Notes

- **Context floor guardrail:** Hermes Agent `v0.23.6` enforces a `64,000`-token minimum context window. Keep `model.default` and `delegation.model` on combos advertising `≥64k` (e.g. `hermes-verified-free`, `131,072`).
- **MCP hygiene:** Keep only actively used MCP servers enabled (`6/79`) with `tools.include` whitelists to keep prompts and RAM lean on a 32 GB CPU-only host.
- **Context discipline:** Rely on native `compression` (`micro_compact`, `prepare_ahead`, `tail_mode: lean`), `prompt_caching: 1h` (`1.064B` cache-read tokens), and `tool_budget` (`8,000` chars).
- **Python toolchain:** `curl_cffi` and compiled `.exe` scripts require `py -3.12` (Hermes runtime itself runs on Python `3.14.9`).
- **Config edits:** Always use `hermes config set KEY VAL` (never hand-edit `config.yaml`), verify with `hermes config check`, and keep a timestamped `.bak`.
- **Retired stack:** Do not re-enable `IcyCache`, `IcyLoom`, or `Osiris` (legacy profiles `coder` / `researcher` remain frozen with `gateway.multiplex_profiles: false`).

---

## 📝 Changelog

| Date | Change |
|------|--------|
| 2026-12-06 | **Addendum & Live Audit (`v0.23.6`)**: synced `config.yaml` v56 (`3,226` lines), OmniRoute default (`hermes-verified-free`, fixing 3 cron 24k-ctx failures), 63 fallbacks, `model_map` delegation, MCP pruned `6/79` (`+nous-portal`), R0 ZERO-LIE protocol, `12` crons, `624` sessions (`851.7M` + `1.064B` cache-read tokens), recreated Qdrant `hermes_qwen3_memory`, `hermes config check` `0` warnings — see [docs/10](docs/10-update-audit-addendum-2026-12-06.md) & [Annex D](annexes/D-config-audit-2026-12-06.md) |
| 2026-12-02 | **Living project refresh (`v0.23.5`)**: retired `IcyCache`/`IcyLoom`/`Osiris`, pruned MCP to `8/78` active, documented `config.yaml` v54 context/guardrail optimizations, `11` cron jobs, `584` sessions (`838.9M` tokens) — see [docs/09](docs/09-update-optimizations-2026-12-02.md) |
| 2026-11-28 | Repository hygiene (full gitleaks scan, history sanitisation, push protection) & unified MLKBLK banner v5 |
| 2026-11-04 | Setup operations: versioned setup (redacted), weekly backup (Mon 03:00), 3 profiles + Kanban, 5-min liveness alert — see [docs/08](docs/08-setup-ops-2026-11-04.md) |
| 2026-11-03 | README refreshed: `At a glance` summary on top, snapshot date made explicit |
| 2026-11-01 | Repository created, baseline figures verified |
| 2026-10-31 | Skills index optimized: 70,234 → ~22,000 tokens; memory hygiene consolidated |

---

## 👤 Author

**Malik** (MlkBlk-IT) — Montreal, DEP Informatique EMICA (Oct 2027), freelance IT/Cloud Security.

- GitHub: [@MlkBlk-IT](https://github.com/MlkBlk-IT)
- Primary channel: Telegram
- Budget: `$0` (free tiers only, LM Studio strictly last fallback)

---

## 📄 License

Documentation: CC-BY-4.0 — share freely with attribution.  
Code/Config snippets: MIT — use, adapt, deploy.

---

<p align="center" style="color: #17A398; font-size: 0.9rem;">
  Living documentation • Verified from live installation (2026-12-06) • Runtime-verified & redacted
</p>
<p align="center" style="color: #16233A;">
  <strong>Hermes Environment — Living Technical Documentation</strong>
</p>

---

<sub>Designed & orchestrated by **Malik Belkacemi ([MlkBlk-IT](https://github.com/MlkBlk-IT))** — IT student & hybrid AI systems/product builder in Montréal (CPU-only, `$0` budget, AI-assisted & runtime-verified).</sub>

---

## Ecosystem & Topics

Part of the **[MlkBlk-IT local-first AI stack](https://github.com/MlkBlk-IT)** — CPU-only, 0 GPU, verified runtime numbers.

- **[SlabLLM](https://github.com/MlkBlk-IT/SlabLLM)** `v5.1.0` — bounded-RAM NVMe MoE engine (`+30.6%` prefill, `75.90%` hit rate)
- **[SlabStudio](https://github.com/MlkBlk-IT/AVX512-Studio)** `v6.4.1` — CPU-first Windows LLM workstation & gateway
- **[Smart-MCP-Router](https://github.com/MlkBlk-IT/Smart-MCP-Router)** `v3.5.0` — `99.1%` MCP token savings
- **[Unified-Memory-MCP](https://github.com/MlkBlk-IT/Unified-Memory-MCP)** `v1.0.0` — shared memory bus (`SQLite FTS5` + `Qdrant 384D`)
- **[ACT-AI](https://github.com/MlkBlk-IT/ACT-AI)** `v3.0.0-preview` — `3,066` open-weights catalog & supply-chain audit

Topics: `#local-llm` `#cpu-inference` `#zero-gpu` `#model-context-protocol` `#ai-agents` `#rag` `#open-source` `#windows` `#llama-cpp` `#gguf`
