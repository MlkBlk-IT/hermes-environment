# Table of Contents

- [Preface](00-PREFACE.md)
- [Glossary](02-GLOSSARY.md)

## [Chapter 1 — Installation and Environment](docs/01-installation.md)
1.1 Host hardware and OS  
1.2 Hermes runtime & root layout (`v0.23.6`)  
1.3 Binaries  
1.4 Gateway service & Windows scheduled tasks  
1.5 Specialist profiles status  

## [Chapter 2 — Configuration](docs/02-configuration.md)
2.1 `config.yaml` at a glance (`v56`, 3,226 lines)  
2.2 Top-level sections  
2.3 Agent, guardrails, and budgets  
2.4 Context compression & prompt caching  
2.5 Security & telemetry settings  
2.6 Model, delegation (`model_map`), MoA, and hooks  

## [Chapter 3 — MCP Servers](docs/03-mcp-servers.md)
3.1 What is declared vs active (pruning optimization)  
3.2 Active MCP servers (6)  
3.3 Disabled MCP servers (73)  
3.4 Categories & locally hosted servers  

## [Chapter 4 — Providers and Models](docs/04-providers-models.md)
4.1 Provider inventory (15)  
4.2 Model routing (`omniroute/hermes-verified-free`), 63-route fallback chain & `model_map`  
4.3 Measured model usage (`851.7M` non-cache + `1.064B` cache-read tokens)  
4.4 Retired proxy layer note  

## [Chapter 5 — Skills and Plugins](docs/05-skills-plugins.md)
5.1 Skills inventory (961) & auto-load (`R0 ZERO-LIE`)  
5.2 Plugins inventory (34 active / 48 disabled + 13 desktop plugins)  
5.3 Skill-plugin interaction  
5.4 Skills index optimization history  

## [Chapter 6 — Cron Jobs and Sessions](docs/06-cron-sessions.md)
6.1 Cron jobs (12 active)  
6.2 Sessions & token consumption (`state.db`, 1.16 GiB)  
6.3 Gateway status  

## [Chapter 7 — Projects and Ecosystem](docs/07-projects-ecosystem.md)
7.1 `D:` drive project inventory (`52` dirs)  
7.2 Active core infrastructure  
7.3 Retired infrastructure (`IcyCache`, `IcyLoom`, `Osiris`)  
7.4 Active flagship projects built on Hermes  

## Operational Logs & Addenda (Living History)
- [08 — Setup Operations Update (2026-11-04)](docs/08-setup-ops-2026-11-04.md)
- [09 — Update v0.23.5 & Optimizations (2026-12-02)](docs/09-update-optimizations-2026-12-02.md)
- [10 — Addendum: v0.23.6, OmniRoute Routing, R0 Protocol & Live Audit Fixes (2026-12-06)](docs/10-update-audit-addendum-2026-12-06.md)

## Annexes
- [Annex A — Full Inventory](annexes/A-full-inventory.md)
- [Annex B — Redacted Secrets Policy](annexes/B-redacted-secrets.md)
- [Annex C — Personal Notes & Lessons Learned](annexes/C-personal-notes.md)
- [Annex D — Live Config Health Audit & Remediation Ledger (2026-12-06)](annexes/D-config-audit-2026-12-06.md)
