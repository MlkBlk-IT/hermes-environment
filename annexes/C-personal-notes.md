# Annex C — Personal Notes, Rationale & Lessons Learned

## C.1 User Profile

- **Identity:** Malik, Montreal, student in DEP informatique at EMICA (graduation October 2027)
- **Role:** Freelance IT/Cloud Security
- **GitHub:** `mlkblk-it`
- **Approach:** Build, test, measure, break, optimize, and learn in public — keeping only what proves its value in real daily use.

## C.2 Hardware & Budget Constraints

- **Host:** Dell Latitude 5420, Intel i7-1185G7, 32 GB RAM, Intel Iris Xe (**0 VRAM**, CPU-only). Hard operational RAM target: ~35%.
- **Budget:** `$0` — OmniRoute default (`hermes-verified-free`) + 63-route multi-provider fallback chain + 4-tier `model_map` delegation + local LM Studio strictly as last resort and for embeddings.

## C.3 Evolution & Configuration Rationale

### Why `IcyCache`, `IcyLoom`, and `Osiris` Were Retired
Building custom local middleware (`IcyCache` proxy, `IcyLoom` context drawer, `Osiris` tracker) was an invaluable learning phase. Once Hermes `v0.23.5–v0.23.6` matured with native `prompt_caching` (`1h`, already delivering `1.064B` cache-read tokens), `compression` (`micro_compact`, `prepare_ahead`, `tail_mode: lean`), `tool_budget`, `tool_loop_guardrails`, and `agent-checkpoint`, retiring the custom proxy/MCP stack cut moving parts, eliminated 400→502 proxy stalls, and reduced RAM overhead.

### Why MCP Was Pruned (`79 → 6` Active)
Every active MCP server injects tool definitions into the context window and consumes local memory. Disabling 73 rarely-used servers while keeping their declarations in `config.yaml` and applying strict `tools.include` whitelists on `ai_stack_github`, `pwsh`, and `qwen-chroma` gives lean daily prompts and instant on-demand re-activation.

### Why `hermes-verified-free` Replaced `hermes-free` (`2026-12-06`)
OmniRoute computes a combo's advertised `context_length` as the minimum across its member models. Because `hermes-free` advertised `24,000` tokens (below Hermes Agent's `64,000` hard floor), 3 unpinned cron jobs failed on `2026-12-06`. Switching `model.default` and `delegation.model` to `hermes-verified-free` (`131,072` native context) fixed the issue cleanly without spoofing context limits.

### Why `coder` and `researcher` Profiles Are Frozen
On `2026-11-27`, an audit found 82 stale references to retired `IcyLoom`/`Osiris`/`IcyCache` tooling inside their `USER.md`/`MEMORY.md` files. On `2026-12-06`, we also disabled `gateway.multiplex_profiles` so the gateway does not mount `/p/coder/v1` or `/p/researcher/v1` while they remain frozen.

## C.4 Known Issues & Workarounds

- **`curl_cffi` on Python 3.14+:** Hermes runtime runs on Python `3.14.9`, but standalone scripts using `curl_cffi` or compiled `.exe` builds must explicitly use `py -3.12`.
- **OmniRoute Health Endpoint:** Probe `http://127.0.0.1:20128/v1/models` (`200 OK`); `/health` returns `404`.
- **Qdrant Ports & Collections:** Ports `6333`/`6334` are blocked on Windows; `HermesQdrantTray.exe` binds `127.0.0.1:16333` (`hermes_skills_index` + `hermes_qwen3_memory`, 2560-dim EUCLID).
- **LM Studio MCP Reload:** LM Studio only reloads MCP config at startup; restart after config changes.
- **Qdrant Embedding Dimension Mismatch:** `find_embedding_model()` in `hermes_qdrant_mcp.py` is patched to prefer `qwen3` (2560-dim) over smaller 384-dim models.
- **Orphaned Chrome Processes:** Automated via `HermesChromeOrphanReaper` Windows scheduled task.
- **Legacy Scheduled Tasks (`D:\Hermes-Setup`):** `Hermes-Liveness` and `Hermes-Weekly-Backup` point to a removed `D:\Hermes-Setup` folder — tracked for recreation or removal in [Annex D](D-config-audit-2026-12-06.md).

## C.5 Standing Operating Principles

1. **Truth > confidence** — Never invent commands, flags, paths, outputs, or metrics.
2. **Evidence > assumption** — Verify claims via live read-only inspection or execution.
3. **Safety > speed** — Backups before edits, zero leaked secrets, reversible changes.
4. **Iterate & simplify** — Measure what works, prune what adds bloat, document the delta.
