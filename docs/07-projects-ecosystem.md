# Chapter 7 — Projects & Ecosystem

> Verified from live host: **2026-12-02**.

## 7.1 `D:` Drive Project Inventory

The `D:\` drive hosts the local project ecosystem (40+ top-level directories at inspection, excluding restricted secret stores):

- **Hermes & AI Infrastructure:** `hermes-environment`, `Docu-Hermes`, `AI`, `AI-OPT`, `AI-Stack`, `AI-Tools`, `AgentTools`, `ACT-AI`, `ARTEX`, `AURORA`, `Aurora-Relay`, `KYRX`, `OpenClaw`, `ViaRoma`, `via-roma-reserve`, `Roma_private`, `LoFT`, `LoFT-Git`, `Skills-AI`, `Skills-Unified`
- **Labs, Security & System Tools:** `Lab-SRV1`, `Redmi-Note-10-HomeLab`, `FocusDopa-Android`, `smart-ram-booster`, `RAMBooster`, `adguard`, `hyperv-console-mcp`, `VM`, `MlkBlk-IT`
- **MCP & Collections:** `MCP`, `MCP_TEST`, `Mcp-QadGraph`, `awesome-mcp-servers`, `EXTERNAL_REPOS`
- **Backups & Quarantine:** `Backups`, `_Quarantine`, `tmp`
- **Retired / Archived Experiments:** `IcyCache`, `Icy-Loom`, `Loom`, `mcp-loom-mcp`, `MCP-Osiris`, `osiris`, `CacheForge`

## 7.2 Active Core Infrastructure

### OmniRoute (Port `20128`)
Local multi-provider router used on demand for subagent delegation (`hermes-free`).

### Qdrant Vector Database (Ports `6333` / `16333`)
Stores 2560-dimensional semantic embeddings in collection `hermes_qwen3_memory`, backing the `qwen-chroma` MCP server and `qwen-chroma-auto` memory provider.

### LM Studio (Port `1234`)
CPU-only local inference server (0 VRAM on Intel Iris Xe). Hosts `text-embedding-qwen3-embedding-4b` for Qdrant embeddings and serves strictly as last-resort text generation fallback (`local_runtime.enabled: false`).

## 7.3 Retired Infrastructure (`IcyCache`, `IcyLoom`, `Osiris`)

Earlier iterations of this environment relied on three custom local middleware layers:
- **`IcyCache` (`:8080`)** — SHA256 exact-match LLM response proxy
- **`IcyLoom` / `Loom`** — external MCP context-offloading drawer
- **`Osiris`** — MCP task/progress tracking server

**Why they were retired (Nov/Dec 2026):**
- Native Hermes `v0.23.5` features (`prompt_caching: 1h`, `compression.micro_compact`, `prepare_ahead`, `tool_budget`, `tool_loop_guardrails`, `agent-checkpoint`, `tokenwatch`) solved the same problems directly inside the runtime with less latency, lower RAM overhead, and zero proxy-state bugs (such as upstream 400 → 502 stalls).
- Lesson learned: **building custom middleware taught us exactly what bottlenecks mattered — retiring it once native runtime primitives matured made the stack cleaner and more reliable.**

## 7.4 Active Flagship Projects Built on Hermes

| Project | Purpose |
|---|---|
| **hermes-environment** | Living technical documentation of this runtime |
| **Lab-SRV1** | Hyper-V & Windows Server Active Directory security lab |
| **Redmi-Note-10-HomeLab** | Android + Linux + eBPF + networking home lab |
| **FocusDopa-Android** | Android focus assistant and reminders |
| **smart-ram-booster** | Windows 11 native RAM optimizer with real telemetry |
| **ViaRoma** | Full AI gateway built solo in ~16 hours (private) |
