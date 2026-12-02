<div align="center"><img src="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/mlkblk-banner-v5.svg" width="100%" alt="MLKBLK — AI infrastructure & agent-platform builder" /></div>

<h1 align="center" style="color: #16233A;">Hermes Environment</h1>

<p align="center" style="font-size: 1.1rem; color: #17A398; font-weight: 500;">
  Part of the <a href="https://github.com/MlkBlk-IT">MLKBLK-IT ecosystem</a> — local-first AI infrastructure, documented live.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hermes-v0.23.5-16233A?style=for-the-badge&logo=github" alt="Hermes Agent v0.23.5"/>
  <img src="https://img.shields.io/badge/Status-Living_Project-17A398?style=for-the-badge" alt="Living Project"/>
  <img src="https://img.shields.io/badge/Windows-11_Build_26300-0078D4?style=for-the-badge&logo=windows" alt="Windows 11"/>
  <img src="https://img.shields.io/badge/Local_Inference-CPU_Only-FF6B35?style=for-the-badge" alt="CPU Only"/>
  <img src="https://img.shields.io/badge/Providers-15-34a853?style=for-the-badge&labelColor=0b1f4d" alt="15 Providers"/>
  <img src="https://img.shields.io/badge/MCP_Servers-8_Active_/_78-4AAEA0?style=for-the-badge" alt="8 Active of 78 MCP Servers"/>
  <img src="https://img.shields.io/badge/Skills-961-16233A?style=for-the-badge&labelColor=0b1f4d" alt="961 Skills"/>
  <img src="https://img.shields.io/badge/Plugins-34_Active-fbbc04?style=for-the-badge&labelColor=0b1f4d" alt="34 Active Plugins"/>
</p>

---

> [!NOTE]
> ### 🌱 Living Project — Evolving in Public
> **This repository is a living engineering logbook, not a frozen tutorial.**
> I use this Hermes environment every day — I update it, optimize it, experiment with new patterns, retire tools that no longer earn their keep, break things, measure the impact, and document what actually works.
> Follow the commit history and `docs/08–09+` operational logs to see how a real, `$0`-budget, CPU-only AI agent setup evolves over time as we learn by doing.

---

## At a glance

| | |
|---|---|
| **What it is** | The **live, empirically verified technical record** of a Hermes Agent (`v0.23.5`) install on a Dell Latitude 5420 (Windows 11 build 26300, 32 GB RAM, Iris Xe, **0 VRAM** — CPU-only inference). |
| **What it covers** | 15 providers · 84 fallback routes · 78 MCP servers (**8 active** / 70 disabled) · 961 skills · 34 active plugins · 11 cron jobs · 584 sessions (`838.9M` tokens) · 40+ dirs on `D:`. |
| **What it is not** | Not an installer, not a runtime, not a static spec. Every metric is read from the live machine with **read-only inspection**, then redacted ([Annex B](annexes/B-redacted-secrets.md)). |
| **Latest verification** | **2026-12-02** (`Hermes Agent v0.23.5`, `config.yaml` v54 / 4,734 lines). Counts evolve continuously as the setup is iterated on. |
| **Layout** | `00-PREFACE` · `01-TABLE-OF-CONTENTS` · `02-GLOSSARY` · `docs/01→09` · `annexes/A→C` · `assets/figures/` |

---

## What's new — 2026-12-02 — `v0.23.5` Update, Legacy Retirement & Context Optimizations

| Tag | Change | Evidence |
|---|---|---|
| 🚀 upgrade | Upgraded to **Hermes Agent `v0.23.5`** (`a428f5344f77`), Python `3.14.9`, OpenAI SDK `2.54.0` | `hermes.exe --version` |
| 🧹 simplify | **Retired** `IcyCache`, `IcyLoom`, and `Osiris` from the active runtime chain | Direct `vertex` + 84-entry `fallback_providers` |
| ⚡ optimize | Pruned active MCP footprint to **8 enabled / 70 disabled** (78 declared) to cut prompt/RAM overhead | `config.yaml` v54 (4,734 lines) |
| 🧠 context | Enabled `micro_compact` (every 2 turns), `prepare_ahead`, `tail_mode: lean`, `prompt_caching: 1h`, `tool_budget` (`8,000` chars), `tool_loop_guardrails` | `config.yaml` v54 |
| ⏱️ ops | Expanded cron to **11 active jobs** (added `Dream nocturne`, `Optimisation hebdo`, `model-sentinel`, `Nous OAuth probe`, `Gateway liveness watchdog`, `ai-events-montreal-free`) | `cron/jobs.json` |
| 🧊 safety | Froze `coder` & `researcher` profiles (`2026-11-27`) due to legacy memory references | `profiles/FROZEN-PROFILES-NOTE.md` |
| 📖 full log | Detailed breakdown of the update & optimizations | [docs/09-update-optimizations-2026-12-02.md](docs/09-update-optimizations-2026-12-02.md) |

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

Every metric, figure, and configuration detail comes from **read-only inspection of the live installation** — files, SQLite databases, running services, and runtime probes. No assumptions, no memory recalls.

---

## 🏗️ Architecture Overview

<p align="center">
  <img src="assets/figures/fig_architecture.png" alt="System Architecture (2026-11-01 baseline)" width="900"/>
</p>
<p align="center"><sub><i>Note: Static PNG figures in <code>assets/figures/</code> reflect the 2026-11-01 baseline snapshot. The current 2026-12-02 routing chain is shown below.</i></sub></p>

The routing chain was simplified on **2026-12-02** (removing the retired `IcyCache` / `IcyLoom` / `Osiris` layer) while staying strictly `$0` / free-tier first:

```text
Hermes Agent v0.23.5 (Gateway :8642)
  ├─ Default: vertex (deepseek-ai/deepseek-v4.1-flash-maas) + prompt_caching (1h)
  ├─ Fallback chain: 84 ordered routes across nvidia, gemini, openrouter, kilo, cloudflare, groq, vertex
  ├─ Delegation: hermes-free via OmniRoute (:20128) — max 4 concurrent children, depth 2
  ├─ Memory: qwen-chroma-auto → Qdrant (:6333 / :16333) + LM Studio embeddings (:1234)
  └─ Last resort: LM Studio (:1234, CPU-only, local_runtime: false)
```

---

## 📊 Key Metrics (Live Verified — 2026-12-02)

| Component | Count | Detail |
|-----------|-------|--------|
| **Hermes Runtime** | `v0.23.5` | Git install (`a428f5344f77`), Python `3.14.9`, OpenAI SDK `2.54.0` |
| **Config** | `v54` | `config.yaml`: `4,734` lines (`160,828` bytes), `50` top-level sections |
| **LLM Providers** | `15` | `cloudflare`, `copilot`, `groq`, `huggingface`, `kilo`, `llm7io`, `lmstudio`, `mistral-custom`, `nous`, `nvidia`, `ollama`, `omniroute`, `openrouter`, `ovhcloud`, `vertex` |
| **Fallback Routes** | `84` | Ordered multi-provider fallback list (`min_switch_reset_seconds: 60`) |
| **MCP Servers** | `8` active / `78` declared | Active: `ai_stack_github`, `apify`, `context7`, `craft-anything`, `desktopcommander`, `pwsh`, `qwen-chroma`, `windows-mcp` (`70` disabled to save tokens/RAM) |
| **Skills** | `961` | `961` `SKILL.md` files across `257` top-level dirs (`auto_load`: `master-prompt`, `always-on`) |
| **Plugins** | `34` active / `48` disabled | `51` entries in `plugins/` — incl. `advisor`, `agent-checkpoint`, `crew`, `escalation-governor`, `foreman`, `rtk-rewrite`, `skill-retrieval`, `tokenwatch`, `toolrecall-light`, `vaultknox`, `vt-check` |
| **Cron Jobs** | `11` (all enabled) | Briefings (7/8/8:15 AM), `nous-expiry-watch`, `Quota check` (hourly), `ai-events-montreal-free`, `Gateway liveness watchdog` (10 min), `Nous OAuth probe` (6h), `model-sentinel` (7/19h), `Dream nocturne` (3:30 AM), `Optimisation hebdo` (Sun 4 AM) |
| **Sessions** | `584` (`516` archived) | `state.db` (`1.19 GB`), `148,481` messages, **`838.9M` tokens** (`809.2M` in / `26.4M` out / `3.3M` reasoning) |
| **Projects on D:** | `40+` dirs | Hermes ecosystem, labs, security tools, Android & Windows apps |

---

## 🌐 Ecosystem — Built on Hermes

<div align="center"><img src="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/project-grid-v7.svg" width="100%" alt="MLKBLK-IT portfolio — HERMES flagship" /></div>

Every project in [@MlkBlk-IT](https://github.com/MlkBlk-IT) is built, tested, and documented **on this Hermes environment**.

| Project | Repo | What it is |
|---------|------|------------|
| **HERMES environment** | [hermes-environment](https://github.com/MlkBlk-IT/hermes-environment) | This repo — living verified documentation of the runtime |
| **Lab-SRV1** | [MlkBlk-IT/Lab-SRV1](https://github.com/MlkBlk-IT/Lab-SRV1) | Hyper-V & Windows Server security lab — AD, GPO, hardening, detection |
| **Redmi HomeLab** | [MlkBlk-IT/Redmi-Note-10-HomeLab](https://github.com/MlkBlk-IT/Redmi-Note-10-HomeLab) | Android + Linux + eBPF + networking home lab |
| **FocusDopa** | [MlkBlk-IT/FocusDopa-Android](https://github.com/MlkBlk-IT/FocusDopa-Android) | Android focus assistant and reminders |
| **Smart RAM Booster** | [MlkBlk-IT/smart-ram-booster](https://github.com/MlkBlk-IT/smart-ram-booster) | Windows 11 RAM optimizer — native engine, real measurements |
| **ViaRoma** | private | Full AI gateway, built solo in 16h |
| **LoFT** | private | — |
| **Mcp-QadGraph** | [D:/](https://github.com/MlkBlk-IT) | MCP + Qdrant graph integration |
| **IcyCache / Icy-Loom / Osiris** | archived / retired | Earlier experiments (retired from active Hermes runtime in Nov/Dec 2026) |

---

## 🧪 Lab-SRV1

**Lab-SRV1** is the security lab that validates the Hermes environment: a Hyper-V host running Windows Server + Active Directory, used for defensive validation, detection engineering, and remediation drills.

- **[MlkBlk-IT/Lab-SRV1](https://github.com/MlkBlk-IT/Lab-SRV1)** — Hyper-V & Windows Server security lab
- Runs on the same Latitude 5420 documented here — CPU-only, free-tier, read-only evidence collection

---

## 🎨 Design System

| Token | Hex | Usage |
|-------|-----|-------|
| **NAVY** | `#16233A` | Primary headings, borders, code blocks |
| **TEAL** | `#17A398` | Primary accent, links, badges, highlights |
| **TEAL (asset)** | `#4AAEA0` | Figure accents, chart segments |
| **RED** | `#E53E3E` | Alerts, failures, critical metrics |
| **AMBER** | `#F6AD55` | Warnings, pending states, frozen/disabled |

All figures in `assets/figures/` use this palette consistently.

---

## 📁 Repository Structure

```text
hermes-environment/
├── README.md                              ← This file (living project overview)
├── 00-PREFACE.md                          ← Why this doc exists, scope, method
├── 01-TABLE-OF-CONTENTS.md                ← Full TOC with links
├── 02-GLOSSARY.md                         ← Vocabulary used throughout
├── docs/
│   ├── 01-installation.md                 ← Host, paths, binaries, v0.23.5 runtime, gateway
│   ├── 02-configuration.md                ← config.yaml (4,734 lines, v54) & optimizations
│   ├── 03-mcp-servers.md                  ← 78 declared MCP servers (8 active / 70 disabled)
│   ├── 04-providers-models.md             ← 15 providers, 84 fallback routes, 838.9M token usage
│   ├── 05-skills-plugins.md               ← 961 skills, 34 active / 48 disabled plugins
│   ├── 06-cron-sessions.md                ← 11 cron jobs, 584 sessions, state.db (1.19 GB)
│   ├── 07-projects-ecosystem.md           ← D:\ project inventory & active/retired infra
│   ├── 08-setup-ops-2026-11-04.md         ← Historical log: versioned setup, backup, profiles, liveness
│   └── 09-update-optimizations-2026-12-02.md ← Update v0.23.5, legacy retirement, context/MCP optimizations
├── annexes/
│   ├── A-full-inventory.md                ← Raw summary tables (live 2026-12-02)
│   ├── B-redacted-secrets.md              ← Secret handling policy (all values redacted)
│   └── C-personal-notes.md                ← Observations, rationale, known issues, lessons learned
└── assets/figures/                        ← Baseline visual charts (2026-11-01 snapshot)
```

---

## 🔐 Security Statement

> **No credential value appears in this documentation.** Every API key, token, secret, project ID, and connection string is replaced by `[REDACTED]`. See [Annex B](annexes/B-redacted-secrets.md) for the full redaction policy.

- `allow_private_urls: true` — permits local-only services (OmniRoute, Qdrant, LM Studio)
- `protected_instruction_files: true` — blocks external content from overriding `SOUL.md` and instruction files
- `redact_secrets: ***` — automatic redaction in logs and tool output
- Telemetry: `shared_metrics: {enabled: false, send: false}`

---

## 🚀 Quick Start (For Reference)

This is a **documentation repository** — not a runnable installer. To replicate the current architecture:

1. **Install Hermes** (Windows): `irm https://hermes.nousresearch.com/install.ps1 | iex` (or git install under `%LOCALAPPDATA%\hermes\hermes-agent`)
2. **Deploy active local services** (on demand):
   - `OmniRoute` → port `20128` (delegation / multi-provider router)
   - `Qdrant` → port `6333` / `16333` (`hermes_qwen3_memory` vector store)
   - `LM Studio` → port `1234` (`text-embedding-qwen3-embedding-4b` for Qdrant + last-resort CPU fallback)
3. **Configure `config.yaml` & `.env`** — set free-tier provider keys in `.env`, configure `fallback_providers`, keep MCP servers pruned to only what you actively need
4. **Enable auto-load skills**: `master-prompt`, `always-on`

---

## 📈 Live Dashboards & Monitoring

| Service | Endpoint / Command | Purpose |
|---------|--------------------|---------|
| Hermes Gateway | `http://127.0.0.1:8642/health` / `bin\hermes.exe gateway status` | Scheduled task `Hermes_Gateway` |
| OmniRoute | `http://127.0.0.1:20128/health` | Delegation router (`hermes-free`) |
| Qdrant | `http://127.0.0.1:16333` (or `:6333`) | Vector memory (`hermes_qwen3_memory`, 2560-dim) |
| LM Studio | `http://127.0.0.1:1234/v1` | Embeddings + last-resort local fallback |
| Windows Tasks | `Hermes_Gateway`, `Hermes-Liveness`, `Hermes-Weekly-Backup`, `HermesChromeOrphanReaper` | Background health, backup, orphan cleanup |

---

## 🔄 Maintenance Notes

- **Cron pins**: Prefer `--unpin` (gateway default routing). Pinned cloud models break silently when removed from free catalogs.
- **MCP hygiene**: Keep only actively used MCP servers enabled (`8/78`) to avoid bloating system prompts and RAM on a 32 GB CPU-only host.
- **Context discipline**: Rely on native `compression` (`micro_compact`, `prepare_ahead`, `tail_mode: lean`), `prompt_caching: 1h`, and `tool_budget` (`8,000` chars) instead of heavy external proxy stacks.
- **Python toolchain**: `curl_cffi` and compiled `.exe` scripts require `py -3.12` (Hermes runtime itself runs on Python `3.14.9`).
- **Config edits**: Prefer `hermes config set KEY VAL` over hand-editing `config.yaml`, and always keep a timestamped `.bak`.
- **Retired stack**: Do not re-enable `IcyCache`, `IcyLoom`, or `Osiris` (legacy profiles `coder` / `researcher` remain frozen until memory cleanup).

---

## 📝 Changelog

| Date | Change |
|------|--------|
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
  Living documentation • Verified from live installation (2026-12-02) • Read-only inspection only
</p>
<p align="center" style="color: #16233A;">
  <strong>Hermes Environment — Living Technical Documentation</strong>
</p>

---

<sub>Designed & orchestrated by **Malik Belkacemi ([MlkBlk-IT](https://github.com/MlkBlk-IT))** — IT student & hybrid AI systems/product builder in Montréal (CPU-only, `$0` budget, AI-assisted & runtime-verified).</sub>
