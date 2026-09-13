# Stock, Positions and Transfers

## Currency Positions

`CurrencyPositionService` tracks per-branch foreign-currency positions in real time. Every buy/sell updates the position; `getAvailableBalance()` returns **balance minus pending reservations**.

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
