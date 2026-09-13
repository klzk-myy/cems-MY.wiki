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

## Daily Branch Opening (manager-driven)

Before counters open for the day, the branch manager:

1. Sets/validates the day's rate card — see [[Rate Management]] (`areAllRatesSet()`)
2. Reviews teller allocation requests
3. Approves counter opening requests

## Branch Closing

API (manager): `POST /api/v1/branches/{branchId}/closing/initiate`, `GET …/checklist`, `POST …/finalize`, `GET …/`.

## Variance Thresholds

Counter count variances are banded via `config/thresholds.php` → `variance`: `yellow` at RM 100.00, `red` at RM 500.00.

## EOD Reconciliation

`EodReconciliationService` reconciles expected vs counted balances per counter per date.

| Surface | Entry |
|---------|-------|
| API | `GET /api/v1/eod/reconciliation/{date}` |
| API | `GET /api/v1/eod/reconciliation/{date}/counters/{counterId}` |
| API | `GET /api/v1/eod/reconciliation/{date}/report` |
| CLI | `php artisan report:eod --date=YYYY-MM-DD` (scheduled daily 20:00) |

See [[Reporting]] for the full BNM report set.
