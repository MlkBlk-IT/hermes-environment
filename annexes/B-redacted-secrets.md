# Annex B — Redacted Secrets Policy

## B.1 Policy Statement

This repository adheres to a strict zero-secret policy. **No credential values appear anywhere in this documentation.** Every API key, OAuth token, secret, cloud project/account ID, Telegram chat ID, and connection string is replaced by `[REDACTED]`.

## B.2 Redacted Items

### API Key Environment Variables (Current 15-Provider Config)

| Variable Name | Provider | Status |
|---|---|---|
| `HERMES_CUSTOM_CLOUDFLARE_API_KEY` | `cloudflare` | `[REDACTED]` |
| `GROQ_API_KEY` | `groq` | `[REDACTED]` |
| `HF_TOKEN` | `huggingface` | `[REDACTED]` |
| `HERMES_CUSTOM_LLM7IO_API_KEY` | `llm7io` | `[REDACTED]` |
| `LM_API_KEY` | `lmstudio` | `[REDACTED]` |
| `HERMES_CUSTOM_MISTRAL_CUSTOM_API_KEY` | `mistral-custom` | `[REDACTED]` |
| `HERMES_CUSTOM_NVIDIA_API_KEY` | `nvidia` | `[REDACTED]` |
| `HERMES_CUSTOM_OLLAMA_API_KEY` | `ollama` | `[REDACTED]` |
| `HERMES_CUSTOM_OMNIROUTE_API_KEY` | `omniroute` | `[REDACTED]` |
| `OPENROUTER_API_KEY` | `openrouter` | `[REDACTED]` |
| OAuth / `auth.json` tokens | `copilot`, `nous`, `vertex`, `kilo`, `ovhcloud` | `[REDACTED]` |

### Private Identifiers & Local Tokens

| Item | Status |
|---|---|
| Google Cloud `project_id` (`vertex`) | `[REDACTED]` |
| Cloudflare `account_id` | `[REDACTED]` |
| Telegram bot token & chat IDs | `[REDACTED]` |
| Qdrant API key (if configured) | `[REDACTED]` |

## B.3 What Is NOT Redacted

The following items are non-sensitive technical metadata and are preserved in full:

- Provider names and public API base URLs (with account/project IDs replaced by `[REDACTED]`)
- Localhost port numbers (`8642`, `20128`, `1234`, `6333`, `16333`, `8767`)
- Public model identifiers and fallback routing order
- Configuration keys, section names, and non-secret tuning values
- Cron schedules and job names
- Aggregate session counts, message counts, and token totals
- Skill, plugin, and MCP server names

## B.4 Verification

Before every commit and push, the repository is scanned for common secret patterns (`sk-`, `ghp_`, `Bearer `, GCP project IDs, long hex/base64 tokens, `password=`/`token=`/`key=` assignments) alongside GitHub secret scanning and push protection.
