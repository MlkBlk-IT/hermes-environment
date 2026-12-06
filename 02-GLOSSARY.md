# Glossary

| Term | Meaning |
|---|---|
| Hermes | The agent runtime (`v0.23.6`) installed at `%LOCALAPPDATA%\hermes`. |
| Gateway | Background service (`Hermes_Gateway` scheduled task, port `8642`) serving requests, API callbacks, and cron jobs. |
| MCP | Model Context Protocol — standard by which the agent calls external tool servers. |
| MCP server | A process (local or remote) exposing tools over MCP; declared under `mcp_servers:` in `config.yaml` (`79` declared, `6` active). |
| Provider | An LLM backend declared under `providers:` in `config.yaml` (`15` configured). |
| Fallback chain | Ordered `fallback_providers` list (`63` routes across `10` providers) automatically traversed when the default provider/model fails or hits quota. |
| OmniRoute | Local multi-provider combo router on port `20128`, serving as default Hermes provider (`hermes-verified-free`, 131k ctx) and fallback combos (`GET /v1/models` → `200 OK`). |
| `model_map` | 4-tier delegation escalation backend (`fast`, `anon`, `vision`, `deep`) routing subagents across `$0` cloud models. |
| LM Studio | Local inference server on port `1234`; CPU-only on this host, used for Qdrant embeddings and last-resort fallback. |
| Qdrant | Local vector database on port `16333` (`HermesQdrantTray.exe`; ports `6333`/`6334` blocked) backing `hermes_skills_index` and `hermes_qwen3_memory` (2560-dim EUCLID). |
| Skill | A `SKILL.md` procedure file loaded into context on demand (`961` installed). |
| Plugin | A Python package under `plugins/` that hooks into the agent runtime (`34` enabled, `48` disabled, plus `13` desktop UI plugins). |
| Micro-compact | Periodic context compaction (`micro_compact: true`, every 2 turns) to keep prompt size lean. |
| R0 ZERO-LIE | Strict verification rule added to `SOUL.md` & `MASTER-PROMPT.md` (`2026-12-03`): verify by runtime proof before asserting; unknown ⇒ `NON VÉRIFIÉ`. |
| Cron job | A scheduled task defined in `cron/jobs.json` (`12` active), executed by the gateway. |
| Session | A conversation record stored in `state.db` (`624` total, `591` archived). |
| Retired stack | Legacy components (`IcyCache`, `IcyLoom`, `Osiris`) removed from active runtime in favor of native Hermes features. |
| Redaction | Replacement of a secret value or private identifier with `[REDACTED]`. |
