# Accounting

Full **double-entry accounting** with BCMath precision (`MathService` — never cast money to `float`).

## Core Services

| Service | Purpose |
|---------|---------|
| `AccountingService` | Journal entry creation and reversal (`postToLedger`) |
| `LedgerService` | Running balances, trial balance, P&L, balance sheet |
| `RevaluationService` | Monthly currency revaluation |
| `EodReconciliationService` | End-of-day reconciliation (see [[Counter and Till Management]]) |

Account codes come from the `AccountCode` enum (e.g. `AccountCode::CASH_MYR->value`).

## Workflows

| Workflow | Entry points | Notes |
|----------|--------------|-------|
| Journal entries | `accounting/journal*` | Create → pending → posted; reversible. Journal entries post directly (no approval step); branch-scoped for managers, company-wide for admin/accountant |
| Ledger & statements | `accounting/ledger`, `trial-balance`, `profit-loss`, `balance-sheet`, `cash-flow`, `ratios` | `whereDate` boundaries (SQLite/MariaDB portable) |
| Chart of accounts | `accounting/chart-of-accounts` | Admin/compliance read-only |
| Period close | `POST /accounting/periods/{p}/close` | |
| Fiscal year | `fiscal-years` list/store/close | Closing entries via `postToLedger`; year-end 31 Dec (configurable) |
| Month-end close | `accounting:month-end` (monthly 1st 01:00) · API `POST /api/v1/accounting/month-end/close`, `GET …/status/{date}` | Manager |
| Revaluation | `revaluation:run` (last day of month 23:59) · `accounting/revaluation*` | Monthly FX revaluation |
| Bank reconciliation | `accounting/reconciliation*` | Import statement → auto/manual match → exceptions → export |
| Budgets | `accounting/budget*` | |
| Deferred accounting | `ReconcileDeferredAccountingJob` (daily 21:00) | Journal entries for Enhanced-CDD transactions |

## CLI

```bash
php artisan report:trial-balance --date=2026-03-31   # weekly Sun 01:00 scheduled
php artisan revaluation:run                         # monthly revaluation
php artisan accounting:month-end                    # month-end close
```

See [[Artisan Commands]] for the full scheduler map and [[Reporting]] for regulatory outputs.
