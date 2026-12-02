# Preface

## Why this document exists

This Hermes installation is a living, daily-driver AI agent system that has grown through continuous iteration: **961 skills**, **78 declared MCP servers** (pruned to **8 active**), **15 model providers** with an **84-route fallback chain**, **34 active plugins**, **11 cron jobs**, **584 sessions**, and more than **838 million tokens** processed.

Instead of letting knowledge stay scattered across configs and terminal history, this repository is the single, evolving record of what is installed, how it is configured, how traffic is routed, what optimizations were applied, what was retired, and what we learned along the way.

## Living documentation philosophy

This is **not** a static blueprint. The environment is actively used, updated, optimized, and experimented on. Each verification pass updates the core chapters and adds a dated operational log (`docs/08`, `docs/09`, …) so anyone reading can see how a `$0`-budget, CPU-only agent setup evolves in real life.

## Scope

In scope: the installation layout under `%LOCALAPPDATA%\hermes`; `config.yaml` structure and optimizations; MCP servers (active vs disabled); model providers and routing/fallback chains; skills and plugins; cron jobs and sessions (`state.db`); Windows scheduled tasks; the external projects on `D:` that build on Hermes.

Out of scope: credential values (redacted by policy); third-party services unrelated to Hermes; automated modification of the running system from this repo.

## Method

Everything here came from read-only inspection (latest pass: **2026-12-02**):

| Source | What it gave |
|---|---|
| `config.yaml` (4,734 lines, v54) | MCP servers, providers, 84 fallback routes, plugins, skills, compression, guardrails, security |
| `cron/jobs.json` | 11 cron job definitions and schedules |
| `state.db` (read-only SQL) | 584 sessions, 148,481 messages, 838.9M tokens, model usage |
| `plugins/`, `skills/`, `profiles/`, `bin/` | Filesystem inventory |
| `hermes.exe --version` & `gateway status` | Runtime version (`v0.23.5`), Python (`3.14.9`), gateway state |
| `schtasks /query` | Registered Windows scheduled tasks |

## Conventions

- Prose in English; commands, paths, and identifiers in their native form.
- Figures are measurements taken directly from the live host, never guessed.
- Anything uncertain or historical (e.g., baseline PNG charts from `2026-11-01`) is labelled as such.
- `[REDACTED]` marks a removed secret or private identifier.
