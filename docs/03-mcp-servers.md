# Chapter 3 — MCP Servers

> Verified from live host: **2026-12-06** (`config.yaml` v56).

## 3.1 Declared vs active (pruning optimization)

The `mcp_servers:` block in `config.yaml` declares **79 named MCP servers** (up from 78 on `2026-12-02` after adding `nous-portal`). Keeping dozens of MCP servers active simultaneously inflates tool schemas in every prompt and consumes RAM on a 32 GB CPU-only host.

Following a second pruning pass (`2026-12-02 → 2026-12-06`), **73 servers are disabled** and only **6 high-value servers remain active** at runtime (with strict `tools.include` whitelists on `ai_stack_github`, `pwsh`, and `qwen-chroma`). Disabled entries remain in `config.yaml` so they can be toggled on demand.

## 3.2 Active MCP servers (6)

| # | MCP Server | Role | Hosting / Scope |
|---|---|---|---|
| 1 | `ai_stack_github` | GitHub repo, PR, issue & code ops (`10` whitelisted tools) | Local stdio (`github-mcp-server.exe` v2.0.2) |
| 2 | `context7` | Up-to-date library & framework documentation (parallel calls) | Remote HTTP (`https://mcp.context7.com/mcp`) |
| 3 | `nous-portal` | Nous Research Portal MCP integration (added post-Dec 2) | Remote HTTP (`https://portal.nousresearch.com/mcp`, OAuth) |
| 4 | `pwsh` | PowerShell 7 execution (`run_command` only) | Local stdio (`uvx pwsh-exec@1.0.1`) |
| 5 | `qwen-chroma` | Vector memory (`memory_search_tool`, `memory_add_tool` → Qdrant `:16333`) | Local stdio (`C:\AI\EmbeddingDB\hermes_qdrant_mcp.py`) |
| 6 | `windows-mcp` | Native Windows UI & OS automation | Local stdio (`uvx windows-mcp@0.8.8 serve`) |

> **Delta since 2026-12-02:** Added & enabled `nous-portal`; disabled `apify`, `craft-anything`, and `desktopcommander` to further reduce active tool-schema footprint (`8 → 6` active).

## 3.3 Disabled MCP servers (73)

Kept in `config.yaml` with `enabled: false` to preserve zero-friction re-activation without paying constant token/RAM overhead:

`access-mcp`, `agentic-tools`, `agentled`, `ai_stack_chrome_devtools`, `ai_stack_git`, `apify`, `arxiv-mcp`, `aws-knowledge`, `browser-use`, `chrome-mcp-server`, `claude-mem`, `clirank`, `cloudflare`, `codebase-memory-mcp`, `codex-mcp`, `context-mode`, `corpus-cloud-pricing`, `craft-anything`, `dak-bigquery`, `dak-gcs`, `dak-notebook`, `dak-spanner`, `dak-viz`, `darknet`, `deepwiki`, `desktopcommander`, `duckduckgo-search`, `fastmcp`, `fetch`, `filesystem`, `firecrawl`, `free-proxy`, `free-search-mcp`, `gcloud`, `git`, `git-mcp`, `github`, `gitlab`, `globalping`, `hackernews`, `hexstrike-ai`, `hugging_face`, `hyperv`, `markitdown`, `mcp-linker`, `mcpproxy`, `memory-graph`, `microsoft-learn`, `mitre-attack`, `ms365`, `neon`, `omniroute`, `parallel-search`, `pdf-mcp`, `penthera`, `playwright`, `postman`, `rea`, `security-detections`, `semgrep`, `sentry`, `sequential-thinking`, `serena`, `skylos`, `sqlite`, `supabase`, `terraform-mcp`, `time`, `todoist`, `toragents`, `torbrowser`, `vercel`, `word-document-server`.

> Note: Legacy `loom` and `icycache` MCP servers were completely removed from the main `config.yaml` when that stack was retired. On `2026-12-06`, a stale `loom: enabled: true` entry discovered in the legacy `~/.hermes/config.yaml` was disabled (`enabled: false`).

## 3.4 Categories (all 79 declared)

| Category | Active (6) | Disabled (73, on-demand) |
|---|---|---|
| **Context & memory** | `qwen-chroma`, `context7` | `claude-mem`, `codebase-memory-mcp`, `context-mode`, `deepwiki`, `memory-graph` |
| **Windows & OS automation** | `pwsh`, `windows-mcp` | `desktopcommander`, `filesystem`, `hyperv`, `sqlite`, `time`, `markitdown`, `pdf-mcp`, `word-document-server` |
| **Dev & CI** | `ai_stack_github` | `ai_stack_git`, `codex-mcp`, `fastmcp`, `git`, `git-mcp`, `github`, `gitlab`, `postman`, `semgrep`, `sentry`, `serena`, `skylos`, `terraform-mcp`, `vercel` |
| **Platform & orchestration** | `nous-portal` | `access-mcp`, `agentic-tools`, `agentled`, `clirank`, `hugging_face`, `mcp-linker`, `mcpproxy`, `omniroute`, `sequential-thinking`, `todoist` |
| **Research, web & scraping** | — | `apify`, `arxiv-mcp`, `duckduckgo-search`, `fetch`, `firecrawl`, `free-search-mcp`, `hackernews`, `parallel-search` |
| **Security & RE** | — | `craft-anything`, `darknet`, `free-proxy`, `globalping`, `hexstrike-ai`, `mitre-attack`, `penthera`, `rea`, `security-detections` |
| **Browser** | — | `ai_stack_chrome_devtools`, `browser-use`, `chrome-mcp-server`, `playwright`, `toragents`, `torbrowser` |
| **Cloud & data** | — | `aws-knowledge`, `cloudflare`, `corpus-cloud-pricing`, `dak-bigquery`, `dak-gcs`, `dak-notebook`, `dak-spanner`, `dak-viz`, `gcloud`, `microsoft-learn`, `ms365`, `neon`, `supabase` |
