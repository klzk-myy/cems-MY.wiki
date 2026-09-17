# Accounting Operations

Guide for accountants — journals, reports, period close, bank reconciliation.

---

## Your Role

As an accountant, you:
- Post journal entries for non-transaction financial events.
- Run financial reports (trial balance, P&L, balance sheet).
- Close accounting periods (month-end, fiscal year-end).
- Reconcile bank statements against ledger entries.
- Manage the chart of accounts.

---

## Posting Journal Entries

Journal entries in CEMS-MY post **directly** — there is no approval workflow. Accountants post own-branch journals; admins and accountants post company-wide.

### Step-by-Step

1. Navigate to **Accounting** → **Journals** → **New Journal**.
2. Select the **branch** (or leave blank for company-wide).
3. Enter the **entry date**.
4. Add **lines** — at least two (one debit, one credit):
   - Account code (e.g., 5000 Travel)
   - Debit amount
   - Credit amount
   - Description
5. The system validates that **total debits = total credits**.
6. Submit.

### Behind the Scenes

```
JournalEntry created with status = Posted
JournalLine rows created
AccountLedger rows created with branch_id
Cache invalidated for affected accounts
```

### Important Rules

- **Balanced**: Total debits must equal total credits.
- **No negatives**: Individual line amounts must be positive.
- **Open period**: Cannot post to a closed accounting period.
- **Branch scope**: Your branch_id is stamped on every line.

### Reversing a Journal Entry

1. Navigate to the journal entry.
2. Click **Reverse**.
3. A new journal entry is created with all lines flipped (DR↔CR).
4. Both the original and reversing entries are retained for audit.

---

## Financial Reports

### Trial Balance

Lists all accounts with their debit/credit balances as of a date. Verifies that total debits = total credits.

**URL**: `/accounting/trial-balance`

Parameters:
- `as_of_date` (defaults to today)
- `branch_id` (optional — null = consolidated)

### Profit & Loss (Income Statement)

Shows revenue and expense activity for a period, then computes net profit.

**URL**: `/accounting/profit-loss`

Parameters:
- `from_date`
- `to_date`
- `branch_id` (optional — null = consolidated)

### Balance Sheet

Lists assets, liabilities, and equity as of a date. Verifies Assets = Liabilities + Equity.

**URL**: `/accounting/balance-sheet`

Parameters:
- `as_of_date`
- `branch_id` (optional — null = consolidated)

### Cash Flow Statement

Shows cash inflows and outflows categorized by operating, investing, and financing activities.

### Financial Ratios

Calculates key ratios:
- Current ratio
- Quick ratio
- Debt-to-equity
- Net profit margin
- Return on assets

---

## Period Close

### Month-End Close

1. Verify all transactions for the month are posted.
2. Run revaluation (last day of month).
3. Navigate to **Accounting** → **Periods**.
4. Select the period.
5. Click **Close**.
6. The system creates closing entries and prevents further postings to that period.

### Fiscal Year-End Close

1. Complete month-end close for the final month.
2. Navigate to **Fiscal Years**.
3. Select the fiscal year.
4. Click **Close**.
5. Net income is transferred to Retained Earnings.
6. The fiscal year is sealed.

### Fiscal Year End Configuration

Default: 31 December. Configurable via `.env`:
```
FISCAL_YEAR_END_MONTH=12
FISCAL_YEAR_END_DAY=31
```

---

## Bank Reconciliation

Match bank statement entries to ledger transactions.

### Step-by-Step

1. Navigate to **Accounting** → **Reconciliation**.
2. Select the bank account.
3. Import the bank statement (CSV/OFX).
4. The system auto-matches by amount and date.
5. Manually match remaining items.
6. Review exceptions.
7. Export the reconciliation report.

---

## Chart of Accounts

The chart of accounts is read-only for accountants. Key accounts:

| Code | Name | Type |
|------|------|------|
| 1000 | Cash - MYR | Asset |
| 1001 | Cash - USD | Asset |
| 1050 | Petty Cash | Asset |
| 2000 | Foreign Currency Inventory | Asset |
| 2001 | Forex Inventory (USD) | Asset |
| 2300 | Inter-Branch Clearing | Asset |
| 3000 | Accounts Payable | Liability |
| 4000 | Capital | Equity |
| 4100 | Retained Earnings | Equity |
| 5000 | Forex Trading Revenue | Revenue |
| 6001 | Forex Loss | Expense |

See [[Currency Positions]] for the full mapping of account codes to business functions.

---

## Revaluation

Monthly FX revaluation marks currency positions to market:

1. `RevaluationService` runs (last day of month, 23:59).
2. Each position is revalued at the current market rate.
3. Unrealized gains/losses are posted as journal entries.
4. Journal entries are stamped with the branch_id.

---

## Deferred Accounting

Enhanced-CDD transactions generate deferred journal entries. `ReconcileDeferredAccountingJob` runs daily at 21:00 to post them.