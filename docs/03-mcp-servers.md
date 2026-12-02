# Chapter 3 — MCP Servers

> Verified from live host: **2026-12-02** (`config.yaml` v54).

## 3.1 Declared vs active (pruning optimization)

The `mcp_servers:` block in `config.yaml` declares **78 named MCP servers**, up from 58 in November. However, keeping dozens of MCP servers active simultaneously inflates tool schemas in every prompt and consumes RAM on a 32 GB CPU-only host.

As part of the optimization pass, **70 servers are disabled** and only **8 high-value servers remain active** at runtime. Disabled entries remain in `config.yaml` so they can be toggled on demand when needed for a specific project.

## 3.2 Active MCP servers (8)

| # | MCP Server | Role | Hosting |
|---|---|---|---|
| 1 | `ai_stack_github` | GitHub repository, PR, issue & code operations | Local / stdio |
| 2 | `apify` | Web scraping & actor runs | Remote / API |
| 3 | `context7` | Up-to-date library & framework documentation | Remote / stdio |
| 4 | `craft-anything` | Evidence-backed shipped software & binary investigation | Local / stdio |
| 5 | `desktopcommander` | Local desktop & shell/file automation | Local / stdio |
| 6 | `pwsh` | PowerShell 7 execution | Local / stdio |
| 7 | `qwen-chroma` | Vector memory (Qdrant + Qwen3 embeddings via LM Studio) | Local / stdio |
| 8 | `windows-mcp` | Native Windows UI & OS automation | Local / stdio |

## 3.3 Disabled MCP servers (70)

Kept in `config.yaml` with `enabled: false` to preserve zero-friction re-activation without paying constant token/RAM overhead:

`access-mcp`, `agentic-tools`, `agentled`, `ai_stack_chrome_devtools`, `ai_stack_git`, `arxiv-mcp`, `aws-knowledge`, `browser-use`, `chrome-mcp-server`, `claude-mem`, `clirank`, `cloudflare`, `codebase-memory-mcp`, `codex-mcp`, `context-mode`, `corpus-cloud-pricing`, `dak-bigquery`, `dak-gcs`, `dak-notebook`, `dak-spanner`, `dak-viz`, `darknet`, `deepwiki`, `duckduckgo-search`, `fastmcp`, `fetch`, `filesystem`, `firecrawl`, `free-proxy`, `free-search-mcp`, `gcloud`, `git`, `git-mcp`, `github`, `gitlab`, `globalping`, `hackernews`, `hexstrike-ai`, `hugging_face`, `hyperv`, `markitdown`, `mcp-linker`, `mcpproxy`, `memory-graph`, `microsoft-learn`, `mitre-attack`, `ms365`, `neon`, `omniroute`, `parallel-search`, `pdf-mcp`, `penthera`, `playwright`, `postman`, `rea`, `security-detections`, `semgrep`, `sentry`, `sequential-thinking`, `serena`, `skylos`, `sqlite`, `supabase`, `terraform-mcp`, `time`, `todoist`, `toragents`, `torbrowser`, `vercel`, `word-document-server`.

> Note: Legacy `loom` and `icycache` MCP servers were completely removed when that stack was retired.

## 3.4 Categories (all 78 declared)

| Category | Active | Disabled (on-demand) |
|---|---|---|
| **Context & memory** | `qwen-chroma`, `context7` | `claude-mem`, `codebase-memory-mcp`, `context-mode`, `deepwiki`, `memory-graph` |
| **Windows & OS automation** | `desktopcommander`, `pwsh`, `windows-mcp` | `filesystem`, `hyperv`, `sqlite`, `time`, `markitdown`, `pdf-mcp`, `word-document-server` |
| **Dev & CI** | `ai_stack_github` | `ai_stack_git`, `codex-mcp`, `fastmcp`, `git`, `git-mcp`, `github`, `gitlab`, `postman`, `semgrep`, `sentry`, `serena`, `skylos`, `terraform-mcp`, `vercel` |
| **Research, web & scraping** | `apify` | `arxiv-mcp`, `duckduckgo-search`, `fetch`, `firecrawl`, `free-search-mcp`, `hackernews`, `parallel-search` |
| **Security & RE** | `craft-anything` | `darknet`, `free-proxy`, `globalping`, `hexstrike-ai`, `mitre-attack`, `penthera`, `rea`, `security-detections` |
| **Browser** | — | `ai_stack_chrome_devtools`, `browser-use`, `chrome-mcp-server`, `playwright`, `toragents`, `torbrowser` |
| **Cloud & data** | — | `aws-knowledge`, `cloudflare`, `corpus-cloud-pricing`, `dak-bigquery`, `dak-gcs`, `dak-notebook`, `dak-spanner`, `dak-viz`, `gcloud`, `microsoft-learn`, `ms365`, `neon`, `supabase` |
| **Orchestration & misc** | — | `access-mcp`, `agentic-tools`, `agentled`, `clirank`, `hugging_face`, `mcp-linker`, `mcpproxy`, `omniroute`, `sequential-thinking`, `todoist` |
