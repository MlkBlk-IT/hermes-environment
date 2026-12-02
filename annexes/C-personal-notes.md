# Annex C — Personal Notes, Rationale & Lessons Learned

## C.1 User Profile

- **Identity:** Malik, Montreal, student in DEP informatique at EMICA (graduation October 2027)
- **Role:** Freelance IT/Cloud Security
- **GitHub:** `mlkblk-it`
- **Approach:** Build, test, measure, break, optimize, and learn in public — keeping only what proves its value in real daily use.

## C.2 Hardware & Budget Constraints

- **Host:** Dell Latitude 5420, Intel i7-1185G7, 32 GB RAM, Intel Iris Xe (**0 VRAM**, CPU-only). Hard operational RAM target: ~35%.
- **Budget:** `$0` — free-tier cloud providers + ordered 84-route fallback chain + local LM Studio strictly as last resort and for embeddings.

## C.3 Evolution & Configuration Rationale

### Why `IcyCache`, `IcyLoom`, and `Osiris` Were Retired
Building custom local middleware (`IcyCache` proxy, `IcyLoom` context drawer, `Osiris` tracker) was an invaluable learning phase. Once Hermes `v0.23.5` matured with native `prompt_caching` (`1h`), `compression` (`micro_compact`, `prepare_ahead`, `tail_mode: lean`), `tool_budget`, `tool_loop_guardrails`, and `agent-checkpoint`, retiring the custom proxy/MCP stack cut moving parts, eliminated 400→502 proxy stalls, and reduced RAM overhead.

### Why MCP Was Pruned (`78 → 8` Active)
Every active MCP server injects tool definitions into the context window and consumes local memory. Disabling 70 rarely-used servers while keeping their declarations in `config.yaml` gives the best of both worlds: lean daily prompts and instant re-activation when a specific task needs them.

### Why Unpinned Cron Models & Staggered Schedules
Pinned cloud models fail silently when free catalogs rotate. Unpinned gateway routing + the 84-route fallback chain keeps the 11 cron jobs resilient, while staggering morning jobs prevents CPU/RAM spikes.

### Why `coder` and `researcher` Profiles Are Frozen
On `2026-11-27`, an audit found 82 stale references to retired `IcyLoom`/`Osiris`/`IcyCache` tooling inside their `USER.md`/`MEMORY.md` files. Freezing them prevents legacy instructions from polluting active sessions until they are cleanly rebuilt.

## C.4 Known Issues & Workarounds

- **`curl_cffi` on Python 3.14+:** Hermes runtime runs on Python `3.14.9`, but standalone scripts using `curl_cffi` or compiled `.exe` builds must explicitly use `py -3.12`.
- **LM Studio MCP Reload:** LM Studio only reloads MCP config at startup; restart after config changes.
- **Qdrant Embedding Dimension Mismatch:** `find_embedding_model()` in `hermes_qdrant_mcp.py` is patched to prefer `qwen3` (2560-dim) over smaller 384-dim models.
- **Orphaned Chrome Processes:** Automated via `HermesChromeOrphanReaper` Windows scheduled task.

## C.5 Standing Operating Principles

1. **Truth > confidence** — Never invent commands, flags, paths, outputs, or metrics.
2. **Evidence > assumption** — Verify claims via live read-only inspection or execution.
3. **Safety > speed** — Backups before edits, zero leaked secrets, reversible changes.
4. **Iterate & simplify** — Measure what works, prune what adds bloat, document the delta.
