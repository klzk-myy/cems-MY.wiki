# Accounting Workflows

Workflows for currency revaluation and period close.

---

## 1. Currency Revaluation

### Trigger
Monthly scheduled job (last day of month, 23:59) or manual trigger.

### Entry Points
- CLI: `php artisan revaluation:run`
- Web: `/accounting/revaluation`
- Scheduled: Last day of month, 23:59

### State Flow

```
[Scheduled trigger]
  │
  ▼
For each branch + currency position:
  │
  ▼
Get current market rate (live API → branch card → company card)
  │
  ▼
Calculate unrealized gain/loss:
  current_value = quantity × current_rate
  unrealized_gain_loss = current_value - total_cost
  │
  ▼
Update position:
  - current_rate = market rate
  - current_value = new value
  - unrealized_gain_loss = new gain/loss
  - last_revalued_at = now
  │
  ▼
Post journal entry (branch-scoped):
  Dr/Cr: Foreign Currency Inventory (2000)
  Cr/Dr: Revaluation Gain (5100) or Revaluation Loss (6100)
  │
  ▼
[Revaluation complete]
```

### Step-by-Step

1. **Identify positions** — All active `currency_positions` across all branches.
2. **Get market rate** — `RevaluationService::getCurrentRate()`:
   - Try live rate API first.
   - Fall back to branch rate card.
   - Fall back to company-wide rate card.
3. **Calculate** — New `current_value` and `unrealized_gain_loss`.
4. **Update position** — Set `current_rate`, `current_value`, `unrealized_gain_loss`, `last_revalued_at`.
5. **Post journal** — Branch-scoped journal entry:
   - Gain: Dr Inventory (2000) / Cr Revaluation Gain (5100)
   - Loss: Dr Revaluation Loss (6100) / Cr Inventory (2000)

### Branch Scoping
Each position's revaluation journal is stamped with the branch_id. This ensures gains and losses appear on the correct branch's P&L.

### When to Run
- Monthly (scheduled, last day).
- After significant market movements.
- Before period close.

---

## 2. Period Close

### Trigger
End of month or end of fiscal year.

### Entry Points
- Web: `POST /accounting/periods/{period}/close`
- CLI: `php artisan accounting:month-end` (monthly, 1st 01:00)
- Web: `/fiscal-years/{year}/close`

### State Flow

```
[Period Operating]
  │
  ▼
Accountant verifies all transactions posted
  │
  ▼
Run revaluation (if month-end)
  │
  ▼
Close period → No further postings allowed
  │
  ▼
If fiscal year-end:
  │
  ▼
Sweep revenue/expense to Income Summary (4201)
  │
  ▼
Transfer net income to Retained Earnings (4100)
  │
  ▼
[Period Closed]
```

### Step-by-Step

#### Month-End Close
1. Verify all transactions for the month are posted.
2. Run currency revaluation.
3. Navigate to **Accounting** → **Periods**.
4. Select the period.
5. Click **Close**.
6. System:
   - Verifies period is open.
   - Creates closing journal entries.
   - Sets period status to `Closed`.
   - Prevents further postings to that period.

#### Fiscal Year-End Close
1. Complete month-end close for the final month.
2. Navigate to **Fiscal Years**.
3. Select the fiscal year.
4. Click **Close**.
5. System:
   - Sweeps all revenue accounts to Income Summary (4201).
   - Sweeps all expense accounts to Income Summary (4201).
   - Transfers net income to Retained Earnings (4100).
   - Sets fiscal year status to `Closed`.

### Period Statuses

| Status | Meaning |
|--------|---------|
| Open | Postings allowed |
| Closed | No postings allowed |
| Archived | Read-only, retained for audit |

### Fiscal Year Configuration

Default year-end: 31 December. Configurable via `.env`:
```
FISCAL_YEAR_END_MONTH=12
FISCAL_YEAR_END_DAY=31
```

---

## 3. Journal Entry Posting

### Trigger
Accountant posts a manual journal entry.

### Entry Point
- Web: `POST /accounting/journal`
- API: `POST /api/v1/accounting/journal`

### Step-by-Step

1. Navigate to **Accounting** → **Journals** → **New**.
2. Select branch (or blank for company-wide).
3. Enter entry date.
4. Add at least two lines (one debit, one credit).
5. System validates total debits = total credits.
6. Submit.

### What Happens
- `JournalEntry` created with status=`Posted`.
- `JournalLine` rows created.
- `AccountLedger` rows created with `branch_id`.
- Cache invalidated for affected accounts.

### Reversal
1. Navigate to the journal entry.
2. Click **Reverse**.
3. New entry created with all lines flipped (DR↔CR).
4. Both original and reversing entries retained for audit.