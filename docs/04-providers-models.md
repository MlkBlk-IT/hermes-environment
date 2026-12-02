# Chapter 4 — Providers & Models

> Verified from live host: **2026-12-02** (`config.yaml` v54 + `state.db`).

## 4.1 Provider Inventory (15)

The Hermes installation is configured with **15 providers** in `config.yaml` (down from 19 after retiring `icycache` and removing redundant `*-custom` / unused entries, while adding `ovhcloud` and `huggingface`).

| # | Provider | Base URL | Key Environment Variable | Notes |
|---|---------|----------|--------------------------|-------|
| 1 | `cloudflare` | `https://api.cloudflare.com/client/v4/accounts/[REDACTED]/ai/v1` | `HERMES_CUSTOM_CLOUDFLARE_API_KEY` | Workers AI |
| 2 | `copilot` | `https://api.githubcopilot.com` | (OAuth / `auth.json`) | GitHub Copilot |
| 3 | `groq` | `https://api.groq.com/openai/v1` | `GROQ_API_KEY` | Fast inference |
| 4 | `huggingface` | (HF router default) | `HF_TOKEN` | Hugging Face inference |
| 5 | `kilo` | `https://ai-gateway.kilo.ai/api/v1` | (configured via auth/env) | Kilo gateway (free routes) |
| 6 | `llm7io` | `https://api.llm7.io/v1` | `HERMES_CUSTOM_LLM7IO_API_KEY` | LLM7 free tier |
| 7 | `lmstudio` | `http://localhost:1234/v1` | `LM_API_KEY` (local) | Embeddings + last-resort CPU fallback |
| 8 | `mistral-custom` | `https://api.mistral.ai/v1` | `HERMES_CUSTOM_MISTRAL_CUSTOM_API_KEY` | Mistral API |
| 9 | `nous` | `https://inference-api.nousresearch.com/v1` | (OAuth / `auth.json`) | Nous Research inference |
| 10 | `nvidia` | `https://integrate.api.nvidia.com/v1` | `HERMES_CUSTOM_NVIDIA_API_KEY` | NVIDIA NIM (primary fallback pool) |
| 11 | `ollama` | `https://ollama.com/v1` | `HERMES_CUSTOM_OLLAMA_API_KEY` | Ollama endpoint |
| 12 | `omniroute` | `http://127.0.0.1:20128/v1` | `HERMES_CUSTOM_OMNIROUTE_API_KEY` | Local router for delegation (`hermes-free`) |
| 13 | `openrouter` | `https://openrouter.ai/api/v1` | `OPENROUTER_API_KEY` | OpenRouter (`:free` + fallback routes) |
| 14 | `ovhcloud` | `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1` | (configured via auth/env) | OVHcloud AI Endpoints |
| 15 | `vertex` | `https://aiplatform.googleapis.com/v1beta1/projects/[REDACTED]/locations/global/endpoints/openapi` | (Google Cloud auth) | Default primary provider |

> **Security note:** All API key values and cloud project/account IDs are redacted. See [Annex B](../annexes/B-redacted-secrets.md).

## 4.2 Model Routing & 84-Route Fallback Chain

- **API mode:** `chat_completions`
- **Default provider & model:** `vertex` → `deepseek-ai/deepseek-v4.1-flash-maas`
- **Prompt caching:** `1h` TTL
- **Model aliases:** `17` configured aliases
- **Fallback reset window:** `fallback.min_switch_reset_seconds: 60`
- **Fallback chain (`fallback_providers`):** **84 ordered routes** spanning `nvidia`, `gemini`, `openrouter`, `kilo`, `cloudflare`, `groq`, and `vertex` (starting with `nvidia/nemotron-3-ultra-550b-a55b`, `gemini-3.6-flash`, `nvidia/nemotron-3.5-super-vl:free`, `recursive/flint-v1.0:free`, `mistralai/mistral-large-4-1t-a52b`, etc.).
- **Delegation:** Subagents route to `hermes-free` via local `omniroute` (`:20128`), `max_concurrent_children: 4`, `max_spawn_depth: 2`.
- **Auxiliary tasks:** `auxiliary.free_only: true` (`nvidia/nemotron-3.5-lightning:free`).
- **Last resort:** `LM Studio` (`:1234`, CPU-only, `local_runtime: false`).

```text
Request → Default: vertex (deepseek-v4.1-flash-maas, prompt_caching 1h)
            ↓ (on error / rate-limit)
          fallback_providers [84 ordered routes: nvidia → gemini → openrouter → kilo → cloudflare → groq → vertex]
            ↓ (if all cloud routes fail)
          LM Studio (:1234, CPU-only last resort)
```

## 4.3 Measured Model Usage (`state.db`, Lifetime)

Extracted read-only from `state.db` (`2026-10-03 → 2026-12-02`):

### Aggregate Totals

| Metric | Value (`2026-11-02`) | Value (`2026-12-02`) |
|--------|----------------------|----------------------|
| Total sessions | 177 | **584** (`516` archived) |
| Total messages | 58,242 | **148,481** |
| Total tokens | 287,216,338 | **838,861,205** |
| Input tokens | 276,999,011 | **809,185,301** |
| Output tokens | 9,383,612 | **26,418,749** |
| Reasoning tokens | 833,715 | **3,257,155** |

### Top 10 Models by Recorded Usage Rows

| Rank | Model | Usage Rows | Input Tokens | Output Tokens |
|------|-------|------------|--------------|---------------|
| 1 | `nvidia/nemotron-3-ultra-550b-a55b` | 623 | 70,825,858 | 6,285,707 |
| 2 | `hermes-free` | 224 | 83,720,510 | 2,141,970 |
| 3 | `nvidia/nemotron-3-ultra-550b-a55b:free` | 133 | 53,846,412 | 2,233,976 |
| 4 | `deepseek-ai/deepseek-v4.1-flash-maas` | 104 | 343,863,852 | 3,997,762 |
| 5 | `zai-org/glm-5.2-maas` | 91 | 119,477,601 | 3,694,928 |
| 6 | `openai/gpt-oss-120b` | 51 | 486,530 | 210,547 |
| 7 | `upstage/solar-mini4:free` | 47 | 4,605,732 | 2,887,549 |
| 8 | `stealth/crouton-alpha` | 38 | 89,161,196 | 382,009 |
| 9 | `nvidia/nemotron-3.5-lightning:free` | 35 | 629,025 | 127,125 |
| 10 | `nvidia/nemotron-3.5-super-vl:free` | 33 | 278,145 | 292,880 |

## 4.4 Retired Proxy Layer Note

The earlier `IcyCache (:8080)` local response cache proxy was **retired** from the routing chain. Native `prompt_caching` (`1h` TTL), `compression` (`micro_compact` + `prepare_ahead`), and the direct 84-entry `fallback_providers` chain replaced it with fewer moving parts and zero 502/stale-state proxy issues.
