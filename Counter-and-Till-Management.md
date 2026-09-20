# Counter and Till Management

Counters (tills) have a full lifecycle: **open → operate → handover / close**, with float management and end-of-day reconciliation.

## Lifecycle

| Operation | Entry point | Notes |
|-----------|-------------|-------|
| Open | `POST /counters/{counter}/open` · API: `POST /api/v1/counters/{id}/opening-request`, `…/approve-and-open` | Opening floats; `TillAlreadyOpenException`, `UserAlreadyAtCounterException`, `TillBalanceMissingException` guard invalid states |
| Status | `GET /counters/{counter}/status` | Real-time counter status |
| Handover | `POST /counters/{counter}/handover` · API: `…/handover/{handoverId}/acknowledge` | Transfer custody between users with acknowledgement |
| Close | `POST /counters/{counter}/close` · API: `POST /api/v1/counters/{id}/close` | Closing floats, variance check |
| Emergency close | API: `POST /api/v1/counters/{id}/emergency-close`, `…/emergency/{closureId}/variance`, `…/acknowledge` | Manager-initiated, variance acknowledgement |

`CounterService` owns the lifecycle. Opening requires the MYR till balance (`TillBalanceMissingException`).

## Teller ↔ Counter Wiring

In normal operation, **1 teller = 1 counter** during a session. The system uses two join keys to connect them:

| Table | Join Key | Type | References |
|-------|----------|------|------------|
| `till_balances` | `till_id` | **string** | `counters.code` |
| `stock_reservations` | `till_id` | **string** | `counters.code` |
| `transactions` | `till_id` | **string** | `counters.code` |
| `teller_allocations` | `counter_id` | **integer FK** | `counters.id` |
| `counter_sessions` | `counter_id` | **integer FK** | `counters.id` |

**Why two strategies?**
- `till_id` (string) = human-readable counter code, survives soft-deletes (code is tombstoned, not reused)
- `counter_id` (integer) = proper FK constraint and indexing

### Wiring Diagram

```
Counter { id: 5, code: "T1", branch_id: 1 }
       │                    │
       │ (code as till_id)   │ (id as counter_id)
       ▼                    ▼
┌──────────────┐    ┌──────────────────┐
│ TillBalance  │    │ TellerAllocation  │
│ till_id="T1" │    │ counter_id=5      │
│ currency=USD │    | user_id=teller1   |
│ branch_id=1  │    | currency=USD      |
└──────────────┘    └──────────────────┘
       ▲                    ▲
       │ till_id            │ user_id
┌──────────────┐    ┌──────────────────┐
│StockReserv.  │    │ CounterSession    │
│ till_id="T1" │    │ counter_id=5      │
│ currency=USD |    | user_id=teller1   |
└──────────────┘    | teller_alloc_id   |
                    └──────────────────┘
```

## Counter Handover: Reassign Counter from Teller 1 to Teller 2

### Web Route Flow

1. **View counters:** `GET /counters` → CounterController@index
2. **Click Handover:** `GET /counters/{counter}/handover` → CounterController@showHandover
3. **Submit:** `POST /counters/{counter}/handover` → CounterController@handover

### Handover Form Payload

```json
{
    "from_user_id": 1,
    "to_user_id": 2,
    "supervisor_id": 3,
    "physical_counts": {
        "USD": "2500.00",
        "EUR": "1000.00",
        "MYR": "1500.00"
    }
}
```

### Behind the Scenes

```
CounterController@handover
    │
    ├── 1. Validate all users belong to counter's branch
    │
    ├── 2. CounterHandoverService::initiateHandover()
    │       ├── Close current session (teller1)
    │       │   → TillBalance.closing_balance calculated
    │       │   → Session status = HandedOver
    │       │
    │       ├── Create CounterHandover record
    │       │
    │       └── Return teller1's allocation to pool
    │           → branch_pool.available += teller1.current_balance
    │           → teller1_allocation.status = returned
    │
    └── 3. Redirect with success message
```

### After Handover: Teller 2 Opens Counter

1. teller2 requests allocation via `GET /my-allocations/request`
2. Manager approves via `POST /allocations/{id}/approve`
3. teller2 opens counter via `POST /counters/{counter}/open`

## Daily Branch Opening (manager-driven)

Before counters open for the day, the branch manager:

1. Sets/validates the day's rate card — see [[Rate Management]] (`areAllRatesSet()`)
2. Reviews teller allocation requests
3. Approves counter opening requests

## Branch Closing

Web (branch-closing users): `/closing` — merged Day Close page (inline recon → initiate/freeze → settle → finalize → audited reopen). API (`role:manage_branch_closing`, branch-scoped): `POST /api/v1/branches/{branchId}/closing/initiate`, `GET …/checklist`, `POST …/settle`, `POST …/finalize`, `GET …/`. Web mutations require `mfa.verified`; there is no API reopen endpoint. The business date is frozen when initiation succeeds, not only at finalization. See [[Branch Closing]].

## Variance Thresholds

Counter count variances are banded via `config/thresholds.php` → `variance`: `yellow` at RM 100.00, `red` at RM 500.00.

## EOD Reconciliation

`EodReconciliationService` reconciles expected vs counted balances per counter per date. On the web it is rendered **inline on the Day Close page**; the `/eod` dashboard is the read-only archive of generated records.

| Surface | Entry |
|---------|-------|
| Web | `/closing` (Day Reconciliation card) · `/eod` (archive) |
| API | `GET /api/v1/eod/reconciliation/{date}` |
| API | `GET /api/v1/eod/reconciliation/{date}/counters/{counterId}` |
| API | `GET /api/v1/eod/reconciliation/{date}/report` |
| CLI | `php artisan report:eod --date=YYYY-MM-DD` (scheduled daily 20:00 — fallback for unclosed branches) |

See [[Reporting]] for the full BNM report set.
