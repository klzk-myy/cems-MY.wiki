# Accounting

Full **double-entry accounting** with BCMath precision (`MathService` — never cast money to `float`).

## Core Services

| Service | Purpose |
|---------|---------|
| `AccountingService` | Journal entry creation and reversal (`postToLedger`) |
| `LedgerService` | Running balances, trial balance, P&L, balance sheet |
| `RevaluationService` | Monthly currency revaluation |
| `EodReconciliationService` | End-of-day reconciliation (see [[Counter and Till Management]]) |
| `ExpenseService` | Branch petty-cash expense posting |

Account codes come from the `AccountCode` enum (e.g. `AccountCode::CASH_MYR->value`).

## Branch P&L Determination

The `LedgerService::getProfitAndLoss(fromDate, toDate, branchId)` method:

1. Queries `AccountLedger` aggregated by `account_code` for the date range, filtered by `branchId` (nullable)
2. **Revenue accounts** (credit-normal): net = credits − debits, then negated to show positive revenue
3. **Expense accounts** (debit-normal): net = debits − credits (shown as-is)
4. **Net profit** = total revenue − total expenses

All calculations use `MathService` (high-precision BCmath) to avoid float drift.

**Branch-scoped P&L:** Pass a `branchId` → only journal lines stamped with that branch contribute.
**Consolidated P&L:** Pass `branchId: null` → all branches combined.

## USD Account Types

For USD, 2 dedicated accounts + 8 shared accounts:

| Mapping Key | Account Code | Name | Type |
|-------------|-------------|------|------|
| `cash.USD` | **1001** | Cash - USD | Asset |
| `inventory.USD` | **2001** | Forex Inventory (USD) | Asset |
| `cash.myr` | **1000** | Cash - MYR | Asset |
| `revenue.forex` | **5000** | Forex Trading Revenue | Revenue |
| `loss.forex` | **6001** | Forex Loss | Expense |
| `revaluation.gain` | **5100** | Revaluation Gain | Revenue |
| `revaluation.loss` | **6100** | Revaluation Loss | Expense |

See [[Currency Positions]] for full details.

## Branch Expense Posting

Petty-cash expenses post a balanced branch journal:

```
Dr  expense account (e.g., 5000 Travel)
    Cr  petty cash (1050)
```

- Journal stamped with `branch_id`
- Decrements `branches.petty_cash_float`
- **Funding** (admin-only): Dr petty cash (1050) / Cr MYR cash (1000), increments float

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
