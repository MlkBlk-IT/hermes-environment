# Glossary

| Term | Meaning |
|---|---|
| Hermes | The agent runtime (`v0.23.5`) installed at `%LOCALAPPDATA%\hermes`. |
| Gateway | Background service (`Hermes_Gateway` scheduled task, port `8642`) serving requests, API callbacks, and cron jobs. |
| MCP | Model Context Protocol — standard by which the agent calls external tool servers. |
| MCP server | A process (local or remote) exposing tools over MCP; declared under `mcp_servers:` in `config.yaml` (`78` declared, `8` active). |
| Provider | An LLM backend declared under `providers:` in `config.yaml` (`15` configured). |
| Fallback chain | Ordered `fallback_providers` list (`84` routes) automatically traversed when the default provider/model fails or hits quota. |
| OmniRoute | Local multi-provider router on port `20128`, currently used for subagent delegation (`hermes-free`). |
| LM Studio | Local inference server on port `1234`; CPU-only on this host, used for Qdrant embeddings and last-resort fallback. |
| Qdrant | Local vector database (`:6333` / `:16333`) backing long-term semantic memory (`hermes_qwen3_memory`, 2560-dim). |
| Skill | A `SKILL.md` procedure file loaded into context on demand (`961` installed). |
| Plugin | A Python package under `plugins/` that hooks into the agent runtime (`34` enabled, `48` disabled). |
| Micro-compact | Periodic context compaction (`micro_compact: true`, every 2 turns) to keep prompt size lean. |
| Cron job | A scheduled task defined in `cron/jobs.json` (`11` active), executed by the gateway. |
| Session | A conversation record stored in `state.db` (`584` total, `516` archived). |
| Retired stack | Legacy components (`IcyCache`, `IcyLoom`, `Osiris`) removed from active runtime in favor of native Hermes features. |
| Redaction | Replacement of a secret value or private identifier with `[REDACTED]`. |
