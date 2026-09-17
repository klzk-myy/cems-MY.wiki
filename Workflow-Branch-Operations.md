# Branch Operations Workflows

Workflows for rate setting and branch closing (end-of-day).

---

## 1. Rate Setting

### Trigger
Manager sets daily exchange rates for the branch.

### Entry Points
- Web: `/rates` (web UI)
- API: `PUT /api/v1/rates/{currencyCode}` (manual override)
- API: `POST /api/v1/rates/fetch` (from external API)
- API: `POST /api/v1/rates/copy-previous` (copy yesterday's card)

### State Flow

```
[No rates set]
  │
  ▼
Manager fetches or copies or manually enters rates
  │
  ▼
Rates validated (spread, deviation vs market)
  │
  ▼
Rates saved → Counters can now open
  │
  ▼
Rates updated during day (if needed)
```

### Step-by-Step

1. **Choose method**:
   - **Fetch from API** — Pull live rates from external provider.
   - **Copy previous** — Clone yesterday's rate card as starting point.
   - **Manual override** — Enter buy and sell rates directly.
2. **Validate** — System checks:
   - Spread is within configured limits.
   - Deviation from market rate is within `max_deviation_percent`.
3. **Save** — Rates written to `exchange_rates` table with `branch_id`.
4. **Gate** — `areAllRatesSet()` must return true before any counter can open.

### Rate Resolution Hierarchy

When a transaction uses a rate:
1. Branch-specific rate (exchange_rates.branch_id = branch.id)
2. Company-wide rate (exchange_rates.branch_id = NULL)
3. Live API fallback

### Configuration

| Setting | Default | Meaning |
|---------|---------|---------|
| `spread` | 0.02 (2%) | Expected buy/sell spread |
| `max_deviation_percent` | 0.05 (5%) | Max deviation from market |
| `precision` | 4 | Decimal places for rates |

---

## 2. Branch Closing (End-of-Day)

### Trigger
Manager initiates end-of-day branch closing.

### Entry Points
- Web: `/branch-closing/{branch}` (show)
- Web: `POST /branch-closing/{branch}/initiate`
- Web: `POST /branch-closing/{branch}/settle`
- Web: `POST /branch-closing/{branch}/finalize`
- API: `POST /api/v1/branches/{branchId}/closing/initiate`

### State Flow

```
[Branch Operating]
  │
  ▼
Manager initiates closure
  │
  ▼
System checks checklist:
  - All counters closed?
  - All allocations returned?
  - No pending transactions?
  │
  ├── Checklist fails → Error with details
  │
  └── Checklist passes → Initiated
        │
        ▼
Manager reviews settlement
  │
        ▼
Manager settles → Revenue/expense journals posted
        │
        ▼
Manager finalizes → Period close entries created
        │
        ▼
[Branch Closed]
```

### Step-by-Step

#### Phase 1: Initiate
1. Navigate to Branch Closing.
2. Click Initiate.
3. System runs closing checklist:
   - All counters must be `Available` (no open sessions).
   - All allocations must be `Returned` or `Closed`.
   - No `PendingApproval` transactions.
4. If checklist fails, fix the issues and retry.
5. On success, closure is `Initiated`.

#### Phase 2: Settle
1. Review the settlement summary:
   - Total buys and sells per currency.
   - Revenue and expense totals.
   - Net position change.
2. Click Settle.
3. System posts settlement journals to the general ledger.

#### Phase 3: Finalize
1. Review the finalized state.
2. Click Finalize.
3. System:
   - Creates period close entries.
   - Transfers net income to Retained Earnings (year-end only).
   - Marks the day as officially closed.

### Closing Checklist Details

| Check | What It Verifies |
|-------|------------------|
| All counters closed | No open `CounterSession` for today |
| All allocations returned | No `Active` or `Approved` allocations |
| No pending transactions | No `PendingApproval` or `PendingCancellation` |
| All till balances closed | No open `TillBalance` rows |

### After Closing
- No further transactions can be created for that date.
- Tellers cannot open counters for that date.
- Run EOD reconciliation reports.