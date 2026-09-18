# CEMS-MY Wiki

**CEMS-MY** is a Currency Exchange Management System for Malaysian Money Services Businesses (MSB), built on **Laravel 12 / PHP 8.3** and designed for compliance with **Bank Negara Malaysia (BNM) AML/CFT** requirements. It handles foreign currency trading, till/counter management, compliance reporting, and double-entry accounting.

## Wiki Contents

| Page | Description |
|------|-------------|
| [[Getting Started]] | Requirements, local installation, first-run setup wizard |
| [[Deployment]] | Production deployment on Ubuntu / AlmaLinux / Oracle Linux |
| [[Configuration]] | Environment variables and the centralized thresholds system |
| [[Architecture]] | Layer structure, key patterns, codebase statistics |
| [[User Roles and Permissions]] | Enum-based RBAC, organizational model, role matrix |
| [[Transaction Lifecycle]] | Status machine, approval tiers, holds, cancellations, reversals |
| [[Counter and Till Management]] | Counter lifecycle, floats, handover, EOD reconciliation |
| [[Stock and Positions]] | Currency positions, stock reservations, teller allocations, transfers |
| [[Rate Management]] | Daily rate workflow, spreads, overrides, validation |
| [[Compliance and AML]] | CDD/EDD, sanctions screening, monitors, alerts, cases, STR |
| [[Accounting]] | Double-entry ledger, revaluation, fiscal close, reconciliation |
| [[Reporting]] | BNM reports (MSB2, LMCA, QLVR, EOD) and scheduling |
| [[API Reference]] | REST API v1 endpoints by module |
| [[Security]] | MFA, rate limiting, IP blocking, audit hash chain, headers |
| [[Artisan Commands]] | CLI command reference and scheduler map |
| [[Development]] | Testing, code style, queues/Horizon, simulation harness, GitNexus |

## Key Facts

- **Stack:** Laravel 12.x, PHP 8.3, MariaDB 10.11 LTS, Redis, Laravel Horizon, Sanctum
- **Domain:** Foreign currency buy/sell with real-time position tracking and BCMath-precision money handling
- **Compliance:** BNM AML/CFT — CDD tiers, sanctions screening, structuring/velocity monitors, STR/EDD workflows
- **Org model:** Company → Branches → Counters → Tellers; HQ is non-trading. Branches operate standalone for daily ops/rates/P&L (`branch.scope` middleware enforces isolation); MYR capital moves branch↔HQ via two-step pool remittance
- **Schema:** Migration-free — `database/seeders/SchemaSeeder.php` is the single source of truth

## Repository

- Source: [github.com/klzk-myy/cems-MY](https://github.com/klzk-myy/cems-MY)
- In-repo docs: `README.md` (overview/setup), `CLAUDE.md` / `AGENTS.md` (architecture & conventions), `WORKFLOWS.md` (workflow inventory), `spec.md`, `pd-00.md` (BNM policy source)
