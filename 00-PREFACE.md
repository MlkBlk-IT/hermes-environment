# Preface

## Why this document exists

This Hermes installation is a living, daily-driver AI agent system that has grown through continuous iteration: **961 skills**, **79 declared MCP servers** (pruned to **6 active**), **15 model providers** with an OmniRoute default (`hermes-verified-free`) and a **63-route fallback chain**, **34 active plugins**, **12 cron jobs**, **624 sessions**, and more than **851.7 million non-cache tokens** (+ **1.064 billion cache-read tokens**) processed.

Instead of letting knowledge stay scattered across configs and terminal history, this repository is the single, evolving record of what is installed, how it is configured, how traffic is routed, what optimizations were applied, what was retired, what broke in production, and how we fixed and verified it.

## Living documentation philosophy

This is **not** a static blueprint. The environment is actively used, updated, optimized, audited, and experimented on. Each verification pass updates the core chapters and adds a dated operational log (`docs/08`, `docs/09`, `docs/10`, …) and audit annexes so anyone reading can see how a `$0`-budget, CPU-only agent setup evolves in real life.

## Scope

In scope: the installation layout under `%LOCALAPPDATA%\hermes`; `config.yaml` structure, optimizations, and health audits; MCP servers (active vs disabled); model providers, OmniRoute default routing, `model_map` delegation, and fallback chains; skills and plugins; cron jobs and sessions (`state.db`); Windows scheduled tasks; the external projects on `D:` that build on Hermes.

Out of scope: credential values (redacted by policy); third-party services unrelated to Hermes; automated modification of the running system from this repo.

## Method

Everything here came from direct inspection and runtime verification on the live host (latest pass: **2026-12-06**):

| Source | What it gave |
|---|---|
| `config.yaml` (`3,226` lines, v56, post-fix) | MCP servers (`6/79`), `15` providers, `63` fallback routes, plugins, skills, compression, guardrails, security |
| `cron/jobs.json` + `hermes cron doctor` | `12` cron job definitions, schedules, and incident diagnostics |
| `state.db` (read-only SQL) | `624` sessions, `152,986` messages, `851.7M` non-cache + `1.064B` cache-read tokens, model usage |
| `plugins/`, `desktop-plugins/`, `skills/`, `profiles/`, `bin/` | Filesystem inventory |
| `hermes.exe --version`, `config check`, `gateway status` | Runtime version (`v0.23.6`), Python (`3.14.9`), config validity (`0` warnings), gateway state |
| Localhost probes (`:8642`, `:20128`, `:16333`, `:1234`) & `Get-ScheduledTask` | Live service health and Windows scheduled task target validation |

## Conventions

- Prose in English; commands, paths, and identifiers in their native form.
- Figures are measurements taken directly from the live host, never guessed.
- Anything uncertain or historical (e.g., baseline PNG charts from `2026-11-01`) is labelled as such.
- `[REDACTED]` marks a removed secret or private identifier.
