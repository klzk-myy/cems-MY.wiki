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

A merged **Day Close**: reconciliation, operational settle, and business-date freeze on one page. Pool balances stay at the branch — no HQ sweep, no settlement journals.

### Trigger
Manager initiates end-of-day closing for their branch's business date.

### Entry Points
- Web: `/closing` (resolves the user's branch, redirects to the per-branch page)
- Web: `/branches/{branch}/closing` (show)
- Web: `POST /branches/{branch}/closing/initiate`
- Web: `POST /branches/{branch}/closing/settle`
- Web: `POST /branches/{branch}/closing/finalize`
- Web: `POST /branches/{branch}/closing/reopen` (privileged, audited)
- API: `POST /api/v1/branches/{branchId}/closing/initiate`

All web routes are gated by `role:manage_branch_closing` + `branch.scope`.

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
Manager reviews Day Reconciliation (inline on the page):
  sessions, expected-vs-counted, variances per currency
        │
        ▼
Manager settles → custody returned, stale requests cancelled
        │          (NO journals, NO pool movement)
        ▼
Manager finalizes → business date FROZEN + recon snapshot archived
        │
        ▼
[Business Date Closed]  (branch-local; other branches keep trading)
        │
        ▼
Privileged user may Reopen → audited (branch_closure_reopened)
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

Initiation is rejected if the business date is already frozen.

#### Phase 2: Reconcile + Settle
1. Review the **Day Reconciliation** card (rendered inline via `EodReconciliationService`):
   - Sessions opened/closed.
   - Expected vs counted balances per currency.
   - Variances — variances do **not** block finalization.
2. Click Settle.
3. System returns teller custody and cancels stale allocation requests.
4. **No journals are posted and no pool balances move** — the pool stays at the branch overnight. Cash movement to HQ is a separate explicit action (pool remittance — see [[Branch Pool Management]]).

#### Phase 3: Finalize (Freeze)
1. Click Finalize.
2. System:
   - **Freezes the branch's business date** — new counter sessions, transactions, journal entries, and expenses dated on or before that date are rejected with `BusinessDateFrozenException` (HTTP 422).
   - **Archives a recon snapshot** into the workflow's `checklist` column (checklist state + reconciliation summary).
3. The freeze is **branch-local** — other branches continue trading normally.
4. Month-end/year-end accounting (period close, retained earnings) remains a separate accountant workflow; day close does not post period entries.

#### Reopen (Privileged)
- `POST /branches/{branch}/closing/reopen` — visible only to users with `canManageAllBranches` (admin/HQ-level).
- Unfreezes the business date and logs the audit event `branch_closure_reopened`.
- Use for corrections only; reopening is fully audited.

### Closing Checklist Details

| Check | What It Verifies |
|-------|------------------|
| All counters closed | No open `CounterSession` for today |
| All allocations returned | No `Active` or `Approved` allocations |
| No pending transactions | No `PendingApproval` or `PendingCancellation` |
| All till balances closed | No open `TillBalance` rows |

### After Closing
- The finalized business date is frozen: no sessions, transactions, journals, or expenses ≤ that date for that branch.
- Pool balances remain at the branch; foreign stock is unaffected.
- The recon snapshot is attached to the workflow record; the `/eod` dashboard serves as the read-only archive of generated records.
- Scheduled `report:eod` (20:00) remains as a fallback for branches that never manually close.