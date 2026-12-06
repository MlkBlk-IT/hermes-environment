# Chapter 4 — Providers & Models

> Verified from live host: **2026-12-06** (`config.yaml` v56 + `state.db`).

## 4.1 Provider Inventory (15)

The Hermes installation is configured with **15 providers** in `config.yaml` (all `$0` / free-tier or local):

| # | Provider | Base URL | Key Environment Variable | Declared Models | Notes |
|---|---------|----------|--------------------------|-----------------|-------|
| 1 | `cloudflare` | `https://api.cloudflare.com/client/v4/accounts/[REDACTED]/ai/v1` | `HERMES_CUSTOM_CLOUDFLARE_API_KEY` | `5` | Workers AI (`@cf/openai/gpt-oss-120b`) |
| 2 | `copilot` | `https://api.githubcopilot.com` | (OAuth / `auth.json`) | dynamic | GitHub Copilot |
| 3 | `groq` | `https://api.groq.com/openai/v1` | `GROQ_API_KEY` | `4` | Fast inference (`openai/gpt-oss-120b`) |
| 4 | `huggingface` | `https://router.huggingface.co/v1` | `HF_TOKEN` | `9` | HF Router (`Qwen/Qwen3.8-27B`) |
| 5 | `kilo` | `https://ai-gateway.kilo.ai/api/v1` | (configured via auth/env) | `397` | Kilo gateway (`kilo-auto/free`) |
| 6 | `llm7io` | `https://api.llm7.io/v1` | `HERMES_CUSTOM_LLM7IO_API_KEY` | `65` | LLM7 free tier (`DeepSeek-V4-Flash-0731`) |
| 7 | `lmstudio` | `http://localhost:1234/v1` | `LM_API_KEY` (local) | `4` | Embeddings + last-resort CPU fallback |
| 8 | `mistral-custom` | `https://api.mistral.ai/v1` | `HERMES_CUSTOM_MISTRAL_CUSTOM_API_KEY` | `46` | Mistral API (`mistral-medium-3.5`) |
| 9 | `nous` | `https://inference-api.nousresearch.com/v1` | (OAuth / `auth.json`) | `6` | Nous Research inference |
| 10 | `nvidia` | `https://integrate.api.nvidia.com/v1` | `HERMES_CUSTOM_NVIDIA_API_KEY` | `8` | NVIDIA NIM (primary fallback & `model_map`) |
| 11 | `ollama` | `https://ollama.com/v1` | `HERMES_CUSTOM_OLLAMA_API_KEY` | `18` | Ollama Cloud (`kimi-k2.7-code`) |
| 12 | `omniroute` | `http://127.0.0.1:20128/v1` | `HERMES_CUSTOM_OMNIROUTE_API_KEY` | `45` | **Default local combo router** (`hermes-verified-free`) |
| 13 | `openrouter` | `https://openrouter.ai/api/v1` | `OPENROUTER_API_KEY` | `469` | OpenRouter (`:free` fallback routes) |
| 14 | `ovhcloud` | `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1` | (configured via auth/env) | `6` | OVHcloud AI Endpoints (`DeepSeek-V4.1-Flash-1017`) |
| 15 | `vertex` | Google Cloud Vertex AI (`region: global`, `project_id: [REDACTED]`) | (Google Cloud auth) | `18` | Vertex AI (`google/gemini-3.8-flash`, `deepseek-v4.1-flash-maas`) |

> **Security note:** All API key values and cloud project/account IDs are redacted. See [Annex B](../annexes/B-redacted-secrets.md).

## 4.2 Model Routing, 63-Route Fallback Chain & Delegation `model_map`

- **API mode:** `chat_completions` (`ollama_num_ctx: 131072`)
- **Default provider & model:** `omniroute` (`http://127.0.0.1:20128/v1`) → **`hermes-verified-free`** (`131,072` context / `32,768` max output, `$0`)
  - *2026-12-06 fix:* Switched from `hermes-free` (`24,000` reported context, which failed Hermes Agent's `64,000`-token minimum on 3 cron jobs) to `hermes-verified-free` (`131,072` native context).
- **Prompt caching:** `1h` TTL
- **Model aliases:** `14` configured aliases (`ultra-free`, `ernie-free`, `nemo-vl-free`, `nemo-fast`, `or-free`, `nv-ultra`, `groq-qwen`, `free`, `coding`, `reasoning`, `verified`, `best-free`, `vx-deepseek`, `vx-flash`)
- **Fallback reset window:** `fallback.min_switch_reset_seconds: 60`
- **Fallback chain (`fallback_providers`):** **63 ordered routes** spanning `10` providers:
  - `omniroute` (`4`: `hermes-verified-free`, `hermes-coding`, `hermes-reasoning`, `auto/best-free`)
  - `vertex` (`17`), `openrouter` (`9`), `kilo` (`9`), `cloudflare` (`8`), `nvidia` (`7`), `gemini` (`4`, built-in), `groq` (`3`), `mistral-custom` (`1`), `nous` (`1`)
- **Delegation (`model_map` 4-tier escalation):**
  - Default delegation model: `omniroute` / `hermes-verified-free` (`max_concurrent_children: 4`, `max_spawn_depth: 2`, `reasoning_effort: medium`)
  - `fast` (default tier): `nvidia` / `nvidia/nemotron-3.5-super-vl-120b-a12b`
  - `anon` (independent fallback, 262k ctx): `kilo` / `nvidia/nemotron-3.5-super-vl:free`
  - `vision` (multimodal): `nvidia` / `nvidia/nemotron-3.5-super-vl-120b-a12b`
  - `deep` (frontier 1T, `reasoning_effort: high`): `nvidia` / `mistralai/mistral-large-4-1t-a52b`
- **Auxiliary tasks:** `auxiliary.free_only: true`, `22` specialized task slots (`approval`, `background_review`, `compression`, `curator`, `flush_memories`, `goal_judge`, `kanban_decomposer`, `mcp`, `memory_query_rewrite`, `moa_aggregator`, `moa_reference`, `monitor`, `profile_describer`, `review`, `session_search`, `skills_hub`, `title_generation`, `triage_specifier`, `tts_audio_tags`, `vision`, `voice_chat`, `web_extract`), each with `7–8` fallback routes.
- **Last resort:** `LM Studio` (`:1234`, CPU-only, `local_runtime: false`).

```text
Request → Default: omniroute (:20128, hermes-verified-free, 131k ctx, prompt_caching 1h)
            ↓ (on error / rate-limit)
          fallback_providers [63 ordered routes: omniroute → nvidia → vertex → openrouter → kilo → cloudflare → gemini → groq → mistral-custom → nous]
            ↓ (if all cloud routes fail)
          LM Studio (:1234, CPU-only last resort)
```

## 4.3 Measured Model Usage (`state.db`, Lifetime)

Extracted read-only from `state.db` (`2026-10-03 → 2026-12-06`):

### Aggregate Totals (`session_model_usage` + `sessions`)

| Metric | `2026-11-02` | `2026-12-02` | `2026-12-06` |
|--------|--------------|--------------|--------------|
| Total sessions | 177 | 584 (`516` arch.) | **624** (`591` archived, `33` active) |
| Total messages | 58,242 | 148,481 | **152,986** |
| Non-cache tokens (`in + out + reasoning`) | 287,216,338 | 838,861,205 | **851,684,204** |
| Input tokens | 276,999,011 | 809,185,301 | **821,051,052** |
| Output tokens | 9,383,612 | 26,418,749 | **27,237,267** |
| Reasoning tokens | 833,715 | 3,257,155 | **3,395,885** |
| Cache read tokens *(tracked in `session_model_usage`)* | — | — | **1,063,958,574** (`1.06B`) |
| Cache write tokens | — | — | **539,467** |

### Top 10 Models by Recorded Usage Rows (`session_model_usage`, 1,695 rows)

| Rank | Model | Usage Rows | Input Tokens | Output Tokens |
|------|-------|------------|--------------|---------------|
| 1 | `nvidia/nemotron-3-ultra-550b-a55b` | 634 | 71,756,672 | 6,458,625 |
| 2 | `hermes-free` | 226 | 83,882,509 | 2,147,259 |
| 3 | `nvidia/nemotron-3-ultra-550b-a55b:free` | 137 | 55,412,673 | 2,287,609 |
| 4 | `deepseek-ai/deepseek-v4.1-flash-maas` | 117 | 348,805,352 | 4,395,779 |
| 5 | `zai-org/glm-5.2-maas` | 91 | 119,477,601 | 3,694,928 |
| 6 | `openai/gpt-oss-120b` | 56 | 513,232 | 223,796 |
| 7 | `upstage/solar-mini4:free` | 47 | 4,605,732 | 2,887,549 |
| 8 | `stealth/crouton-alpha` | 38 | 89,161,196 | 382,009 |
| 9 | `nvidia/nemotron-3.5-lightning:free` | 37 | 640,911 | 134,341 |
| 10 | `nvidia/nemotron-3.5-super-vl:free` | 33 | 278,145 | 292,880 |

## 4.4 Retired Proxy Layer Note

The earlier `IcyCache (:8080)` local response cache proxy remains **retired**. Native `prompt_caching` (`1h` TTL — already delivering **`1.064B` cache-read tokens**), `compression` (`micro_compact` + `prepare_ahead`), and OmniRoute + the 63-route `fallback_providers` chain replaced it cleanly.
