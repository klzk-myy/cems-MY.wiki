# Stock, Positions and Transfers

## Currency Positions

`CurrencyPositionService` tracks per-branch foreign-currency positions in real time. Every buy/sell updates the position; `getAvailableBalance()` returns **balance minus pending reservations**.

### Position Hierarchy

```
Branch Position (currency_positions)
    │
    ├── Branch Pool (branch_pool)
    │       ├── available_balance  ← not yet assigned to tellers
    │       └── allocated_balance  ← assigned to tellers
    │
    └── Teller Allocations (teller_allocations)
            │
            ├── Till Balances (till_balances)  ← actual cash at counter
            │       ├── opening_balance
            │       ├── current float (derived)
            │       └── buy/sell totals
            │
            └── Stock Reservations (stock_reservations)
                    └── amount_foreign locked for pending txns
```

### Branch Position (`currency_positions`)

**Key:** Unique per `(currency_code, branch_id)`. Each branch holds its own row per currency:

| Column | Purpose |
|--------|---------|
| `quantity` | Total physical currency at the branch |
| `average_cost` | Branch's weighted-average cost basis |
| `total_cost` | `quantity × average_cost` in MYR |
| `current_rate` | Branch's revaluation rate |
| `current_value` | Mark-to-market value |
| `unrealized_gain_loss` | Unrealized P&L |

**Note:** `branch_id` stores the **branch code** (string) for branches, `'HQ'` for head office.

### Branch Pool (`branch_pool`)

**Key:** Unique per `(branch_id, currency_code)`. Sits between branch position and teller allocations:

| Column | Purpose |
|--------|---------|
| `available_balance` | Not yet assigned to any teller |
| `allocated_balance` | Assigned to tellers via allocations |
| `total_balance` | Sum of both |

### Teller Allocation (`teller_allocations`)

**Key:** Per `(user_id, currency_code, session_date)` — one active allocation per teller per currency per day:

| Column | Purpose |
|--------|---------|
| `allocated_amount` | Total approved for this teller this session |
| `current_balance` | Currently holds (after buys/sells) |
| `requested_amount` | What the teller asked for |
| `daily_limit_myr` | Max MYR volume allowed |
| `daily_used_myr` | MYR volume consumed so far |
| `status` | pending → approved → active → returned/closed |

### Till Balance (`till_balances`)

**Key:** Unique per `(till_id, currency_code)` where `till_id` = **counter code** (string, NOT counter id):

| Column | Purpose |
|--------|---------|
| `till_id` | Counter code (e.g., "T1", "T2") |
| `opening_balance` | Float at session open |
| `closing_balance` | Float at session close |
| `buy_total_foreign` | Cumulative buys this session |
| `sell_total_foreign` | Cumulative sells this session |
| `variance` | `closing_balance − expected_balance` |

### Stock Reservation (`stock_reservations`)

**Key:** Per `(till_id, currency_code)` for pending transactions:

| Column | Purpose |
|--------|---------|
| `till_id` | Counter code (string) |
| `amount_foreign` | Locked for a pending buy |
| `status` | pending → consumed/released/expired |
| `expires_at` | TTL — auto-expires if not consumed |

## Stock Reservation (Concurrency Control)

Reservations prevent two pending approvals from promising the same physical stock:

1. `StockReservation` created when a transaction enters `PendingApproval`
2. `getAvailableBalance()` excludes reserved stock
3. `consumeStockReservation()` at approval — fails with `StockReservationExpiredException` if stock is gone
4. `releaseStockReservation()` on cancel/reject/expire
5. `reservation:expire` (every 15 min) releases stale reservations — 24-hour expiry

## Teller Allocations

Tellers sell foreign currency from stock allocated to them by their branch manager:

| API | Actor |
|-----|-------|
| `GET /api/v1/allocations/my-active` | Teller |
| `POST /api/v1/allocations/request` | Teller requests stock |
| `POST /api/v1/allocations/{id}/accept` / `…/return` | Teller |
| `GET /api/v1/allocations/pending` / `…/active` | Manager |
| `POST /api/v1/allocations/{id}/approve` / `…/reject` / `…/modify` / `…/return-to-pool` | Manager |

## Stock Transfers (branch ↔ branch)

Maker/taker pipeline — the source branch manager creates, the destination branch manager approves; **no HQ approval step**:

```
create (source manager) → approve (destination manager) → dispatch → receive → complete
```

with cancel (manager) / reject paths. HQ holds no trading stock — branches source stock from customer buys, setup seed, and transfers.

## Branch Pools

`branch-pools/*` endpoints (manager/admin) handle branch fund/debit pool movements, including petty-cash MYR floats posted by the branch manager.

## Alerts

`LowStockAlertJob` runs daily at 06:00 and raises low-stock alerts to branch managers.
