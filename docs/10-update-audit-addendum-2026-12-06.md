# 10 — Addendum: `v0.23.6`, OmniRoute Routing, R0 Protocol & Live Audit Fixes (2026-12-06)

This addendum records the **2026-12-06** runtime delta since [docs/09](09-update-optimizations-2026-12-02.md) (`2026-12-02`), along with the live configuration audit and verified remediation fixes applied on the host.

## 1. Runtime & Config Delta (`2026-12-02 → 2026-12-06`)

| Property | `2026-12-02` | `2026-12-06` (Post-Fix) |
|---|---|---|
| **Hermes Agent** | `v0.23.5` (`a428f5344f77`) | **`v0.23.6`** (`2026.9.24`, git `a6d60eda2aa6`) |
| **`config.yaml`** | `v54` · `4,734` lines (`160,828` B) | **`v56` · `3,226` lines (`101,046` B, `-37.2%`)** |
| **Default provider / model** | `vertex` / `deepseek-v4.1-flash-maas` | **`omniroute` / `hermes-verified-free`** (`:20128`, `131k` ctx) |
| **Fallback routes** | `84` | **`63`** across `10` providers |
| **Delegation** | `omniroute/hermes-free` | **`omniroute/hermes-verified-free` + 4-tier `model_map`** (`fast`, `anon`, `vision`, `deep`) |
| **MCP Servers** | `8` active / `70` off (`78`) | **`6` active / `73` off (`79`)** (`+nous-portal`; `-apify`, `-craft-anything`, `-desktopcommander`) |
| **Cron jobs** | `11` enabled | **`12` enabled** (`+job-search-weekly`, Mon 19:00) |
| **Sessions (`state.db`)** | `584` (`516` arch.) · `148,481` msgs | **`624` (`591` arch.) · `152,986` msgs** (`1.16 GiB`) |
| **Lifetime tokens** | `838.9M` non-cache | **`851.7M` non-cache + `1.064B` cache-read** |
| **Identity contract** | Pre-R0 | **R0 ZERO-LIE** added to `SOUL.md` & `MASTER-PROMPT.md` (`2026-12-03`) |

## 2. Routing Evolution — OmniRoute + `model_map`

- Primary inference moved from direct `vertex` to local **OmniRoute** (`http://127.0.0.1:20128/v1`), backed by **63 ordered fallback routes** (`omniroute` 4, `vertex` 17, `openrouter` 9, `kilo` 9, `cloudflare` 8, `nvidia` 7, `gemini` 4, `groq` 3, `mistral-custom` 1, `nous` 1).
- Subagent delegation adopted a structured 4-tier **`model_map`** escalation policy (`fast → anon → vision → deep`), keeping all tiers strictly `$0`:
  - `fast` / `vision`: `nvidia/nemotron-3.5-super-vl-120b-a12b`
  - `anon`: `kilo/nvidia/nemotron-3.5-super-vl:free` (262k ctx)
  - `deep`: `nvidia/mistralai/mistral-large-4-1t-a52b` (`reasoning_effort: high`)

## 3. R0 ZERO-LIE Verification Protocol (`2026-12-03`)

Both `SOUL.md` and `MASTER-PROMPT.md` were tightened on `2026-12-03` with the **R0 ZERO-LIE** rule:
- Never guess or fabricate paths, flags, commands, URLs, APIs, metrics, or statuses.
- Verify by direct runtime proof (file read, command output, HTTP code) before asserting.
- Unknown facts must be reported explicitly as `NON VÉRIFIÉ`; no task is claimed complete without runtime verification (`TEST`).

## 4. Live Audit & Fixes Applied (`2026-12-06`)

A full read-only audit followed by targeted `hermes config set` remediation resolved **6 live issues** (full ledger in [Annex D](../annexes/D-config-audit-2026-12-06.md)):

1. **Fixed 3 failing cron jobs (`24k < 64k` context error):** Switched `model.default` and `delegation.model` from `hermes-free` (`24,000` ctx) to `hermes-verified-free` (`131,072` native ctx). Verified live via `hermes.exe chat -Q --oneshot` → `HERMES_OK` (exit `0`).
2. **Stopped mounting frozen profiles:** Set `gateway.multiplex_profiles: false` so frozen `coder` and `researcher` profiles remain unmounted.
3. **Eliminated `hermes config check` warnings (`2 → 0`):** Removed stale `crystallize` and `hermes-connector` entries from `platform_toolsets.cli`.
4. **Removed unrecognized root `reasoning_effort` key:** Unset top-level `reasoning_effort`, keeping canonical `agent.reasoning_effort: high`.
5. **Restored missing Qdrant memory collection:** Created `hermes_qwen3_memory` (`2560`-dim, `Distance.EUCLID`, `Status: green`) on `127.0.0.1:16333`. Verified via `hermes_qdrant_mcp.py` (`HTTP 200 OK`).
6. **Disabled retired `loom` in legacy `~/.hermes/config.yaml`:** Flipped `loom.enabled` to `false` and updated legacy `model.default` to `hermes-verified-free`.

## 5. Observed Efficiency Trend (`state.db`)

- Average non-cache tokens/session dropped again: **`1.62M` (`2026-11-02`) → `1.44M` (`2026-12-02`) → `1.36M` (`2026-12-06`)**.
- Average messages/session dropped: **`329 → 254 → 245`**.
- Native prompt caching (`cache_ttl: 1h`) reached **`1,063,958,574` cache-read tokens** (`1.064B`).
