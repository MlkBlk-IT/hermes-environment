# Chapter 5 — Skills & Plugins

> Verified from live host: **2026-12-02** (`config.yaml` v54 + filesystem traversal).

## 5.1 Skills

### Overview

The Hermes installation contains **961 `SKILL.md` files** across **257 top-level directories** under `C:\Users\Tech\AppData\Local\hermes\skills` (up from `876` on `2026-11-02`).

### Auto-Load Skills

Two skills are configured for automatic loading at session start via `skills.auto_load` in `config.yaml`:

| Skill | Purpose |
|---|---|
| `master-prompt` | Execution-mode contract; defines rules, verification discipline, security policy, and output style |
| `always-on` | Core always-on operational rules (replaced retired `loom-context-cache`) |

### Skills Index & Retrieval

The `skill-retrieval` plugin performs BM25 retrieval so the agent discovers relevant skills per turn without injecting the full 961-skill catalog into every prompt. Full skill instructions and supporting references are loaded on demand via `skill_view`.

## 5.2 Plugins

### Overview

The `plugins/` directory contains **51 entries** (plugin folders + install metadata). In `config.yaml` (`plugins.auto_apply: true`), **34 plugins are enabled** and **48 are explicitly disabled** (including unused platform adapters and legacy/noisy plugins).

### Enabled Plugins (34)

| Category | Enabled Plugins |
|---|---|
| **Orchestration & Execution** | `advanced-delegation`, `advisor`, `agent-checkpoint`, `agent-run-debugger`, `agent-station`, `crew`, `escalation-governor`, `foreman` |
| **Context, Memory & Retrieval** | `context-audit`, `memory-wiki`, `rtk-rewrite`, `skill-retrieval`, `toolrecall-light` *(+ `qwen-chroma-auto` configured as `memory.provider` & plugin entry)* |
| **Observability & Budget** | `aux-ledger`, `quota`, `telegram_dashboard_probe`, `tokenwatch`, `turn-usage` |
| **Security & Integrity** | `hermes-security-audit`, `hermes-windows-eventlog`, `security-guidance`, `shodan`, `skill-integrity`, `vaultknox`, `vt-check` |
| **Integrations & Utilities** | `antigravity-subscription-directsdk`, `apify`, `chrome-profiles`, `disk-cleanup`, `github-copilot`, `hermes-connector/hermes-plugin`, `homeassistant`, `mcp-serve`, `web/ddgs` |

### Disabled Plugins (48)

Disabled in `config.yaml` to keep startup fast and RAM/context clean:

- **Unused platform adapters (26):** `platforms/a2a`, `bluebubbles`, `buzz`, `dingtalk`, `discord`, `email`, `feishu`, `google_chat`, `irc`, `line`, `matrix`, `mattermost`, `ntfy`, `photon`, `qqbot`, `raft`, `signal`, `simplex`, `slack`, `sms`, `teams`, `wecom`, `weixin`, `whatsapp`, `whatsapp_cloud`, `teams_pipeline`
- **Unused web/browser/image providers (11):** `browser/browserbase`, `browser/firecrawl`, `image_gen/krea`, `image_gen/meta-ai`, `web/brave_free`, `web/exa`, `web/keenable`, `web/openai_native`, `web/parallel`, `web/perplexity`, `web/searxng`, `web/xai`
- **Other disabled plugins (10):** `.hermes-connector-previous-1793374530-3267ce/hermes-plugin`, `cron_providers/chronos`, `crystallize`, `hermes-memory-ui`, `hermes-resetwatch`, `hermes-rss`, `hermes-tailscale`, `prompt-optimizer`, `rea`, `subagent-viewer`

## 5.3 Skill-Plugin Interaction

- **`skill-retrieval` + `toolrecall-light`**: Surfaces relevant skills and tool recall hints without bloating the base prompt.
- **`rtk-rewrite`**: Rewrites verbose shell/CLI invocations into token-efficient forms.
- **`qwen-chroma-auto`**: Automatic long-term vector memory backed by Qdrant (`hermes_qwen3_memory`, 2560-dim) and LM Studio (`text-embedding-qwen3-embedding-4b`).
- **`escalation-governor` + `tokenwatch` + `quota`**: Enforces free-tier/budget discipline and tracks turn-level usage.

## 5.4 Skills Index Optimization History (2026-10-31)

Baseline optimization preserved for reference:
- **Descriptions truncated:** 694 files to ≤60 chars at sentence boundaries
- **Index tokens:** `70,234 → ~22,000` (`−69%`)
- **Corrupted skills restored:** 7 ZIP-corrupted skills restored from `D:\Fichier SKILL\`
