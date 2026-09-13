# Transaction Lifecycle

## Status Machine

`TransactionStatus` states: `PendingApproval → Approved → Processing → Completed → Finalized`, plus `Rejected`, `PendingCancellation → Cancelled`, `Failed`, `Reversed`. (`Draft`, `Pending`, `OnHold` are legacy read-only states.)

## Creation Paths

All paths converge on the same service pipeline (`TransactionCreationService`):

| Entry | Notes |
|-------|-------|
| `POST /transactions` (web) | `mfa.verified` |
| `POST /api/v1/transactions` | `mfa.verified`, `throttle:10,1` |
| Teller wizard `POST /api/v1/wizard/transactions/step1→step2→step3` | Step 3 creates; `mfa.verified` |
| Batch upload (manager) | `transactions/batch-upload` → `ProcessTransactionImportJob` |

## Creation Pipeline

1. Validation (form request; field-mapped errors via `MapsTransactionExceptionsToFields`)
2. Teller allocation check (`DeterminesTransactionStatus::determineTellerAllocation`)
3. **Risk evaluation at creation** — `CustomerRiskScoringService` + sanctions screening
4. Initial status via `determineInitialStatus` → `Completed` or `PendingApproval` (with `StockReservation`)
5. `TransactionCreated` event → listeners (accounting, monitoring triggers)

## Auto-Approve vs Pending Approval

A transaction auto-completes **only if all of these hold**:

- `amount_local < THRESHOLD_AUTO_APPROVE` (default **RM 10,000**)
- Customer risk rating is **not High**
- Risk rating is **not null** (null fails closed → `PendingApproval`)
- No required compliance hold

Everything else lands in `PendingApproval` and a `StockReservation` is created.

## Approval

- **All transaction approvals require a Compliance Officer (or Admin)** — enforced three ways: `role:compliance` on the routes, `TransactionPolicy::approve`, and `validateApproverTier()` in `TransactionApprovalService` (`$approver->role->canApproveTransactions()`).
- Approving your own transaction throws `SelfApprovalException`.
- Approval consumes the stock reservation (`consumeStockReservation()`) — fails with `StockReservationExpiredException` if stock is no longer available.

## Compliance Holds

A compliance hold sets `hold_reason` on a `PendingApproval` transaction. The transaction **cannot be approved** until a compliance officer clears it via `POST /transactions/{id}/clear-hold` (`compliance_cleared_at`/`compliance_cleared_by`). Clearing does not approve — the normal approval path still applies.

## Cancellations & Reversals

```
PendingApproval ──(request cancel)──> PendingCancellation ──(approve)──> Cancelled
Completed       ──(reverse)────────> Reversed                            (compliance only)
```

- Cancellation approval: same-branch **manager or compliance officer**, and **a different user** than the requester (segregation of duties).
- Approving the cancellation of a `Completed` transaction is a **reversal** — compliance-only.

## Other Post-Creation Flows

| Workflow | Entry | Actor |
|----------|-------|-------|
| Confirm | `GET/POST /transactions/{t}/confirm` | Stale confirmations expired every 15 min (`TransactionConfirmationService::expireStale`) |
| Receipt / verify | `receipt`, `print`; public `GET /verify/transaction/{ref}` (throttled) | QR-verifiable |
| Export | `transactions/export` | Manager/admin |
| Failed recovery | `transactions:recover` + `transactions:dlq-alert` (every 5 min) | Automatic |
| DLQ admin | `transactions/dlq`, `…/retry`, `…/purge` | Admin |
| Reservation expiry | `reservation:expire` (every 15 min) | Releases stale reservations |

## Duration Thresholds

Pending transactions are flagged at `warning_hours` (24 h) and `critical_hours` (48 h) — see [[Configuration]].
