# Troubleshooting

Common error messages, their causes, and solutions.

---

## Counter Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `TillAlreadyOpenException` | The counter already has an open session today | Choose a different counter. If the previous session was not properly close, ask a manager to close it. |
| `UserAlreadyAtCounterException` | You already have an open session at another counter | Close your current counter before opening a new one. |
| `TillBalanceMissingException` | No MYR till balance has been set up for the branch | Ask your manager to open the MYR till via Stock Cash → Open Till. |
| `CounterSessionTooNewException` | Emergency close attempted on a session created within the last few minutes | Wait a few minutes before attempting emergency close, or use normal close. |
| `EmergencyCloseCooldownException` | An emergency closure was recently initiated for this counter | Wait for the cooldown period to expire before initiating another. |
| `SupervisorRequiredException` | Closing with a red variance (≥ RM 500) without a supervisor | Have a manager or admin supervise the close. |
| `InvalidStateException` | Attempting an action in the wrong state (e.g., opening an already-open counter) | Refresh the page and check the counter status. |

---

## Allocation Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `InsufficientPoolBalanceException` | Branch pool does not have enough available balance | Ask your manager to fund the pool or arrange an inter-branch transfer. |
| `InsufficientAllocationBalanceException` | You tried to sell more than your current allocation balance | Request an additional allocation from your manager. |
| `PendingAllocationNotFoundException` | No pending allocation found for the requested currency | Create a new allocation request. |
| `InvalidAllocationStateException` | Allocation is not in the expected state for the action | Check the allocation status (must be Pending to approve, Approved to accept, etc.). |
| `PoolAllocationException` | Failed to move funds between pool and allocation | Contact your administrator — may indicate a data inconsistency. |

---

## Transaction Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `StockReservationExpiredException` | The stock reservation expired before approval | Create a new transaction. The previous reservation was automatically released. |
| `InsufficientStockException` | Branch does not have enough stock to fulfill a buy | Wait for a customer sell transaction to replenish stock, or arrange a transfer. |
| `DuplicateTransactionException` | Same idempotency key used twice | This is intentional — your previous submission was already processed. Check the transaction list. |
| `DailyLimitExceededException` | Transaction would exceed your daily MYR limit | Ask your manager to increase your daily limit. |
| `TransactionValidationException` | Transaction data failed validation (missing fields, invalid customer) | Check the error details and correct the input. |
| `ClosedPeriodException` | Attempting to post to a closed accounting period | Contact your accountant — the period must be reopened. |

---

## Customer Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `KycNotVerifiedException` | Customer KYC is not verified | Direct the customer to complete KYC with a compliance officer. |
| `PepNotApprovedException` | Customer is a PEP without an approved PepApprovalRequest | A compliance officer must approve the PEP before they can transact. |
| `SanctionsMatchException` | Customer matches a sanctions list entry | Transaction is blocked. A compliance officer must investigate. |
| `CustomerFrozenException` | Customer account is frozen | A compliance officer must unfreeze the account. |
| `StructuringDetectedException` | Multiple small transactions detected to avoid reporting | Transaction is held for compliance review. |

---

## Authentication & Access Errors

| Error | Cause | Solution |
|-------|-------|----------|
| 403 Forbidden | You do not have permission for this action | Your role does not grant access to this feature. Contact your administrator. |
| 403 Forbidden on a branch page | Branch-scope guard | The page belongs to another branch, or your account has no branch assigned. Branch-role users need a `branch_id` — ask an administrator to assign one. |
| `BusinessDateFrozenException` (422) | Posting to a frozen business date | The branch's day is being closed or is finalized. Complete an active workflow, or have a user with effective `canManageAllBranches` reopen a finalized day through Branch Closing → Reopen. |
| Invalid credentials with a known-good password | Legacy password hash | Older accounts may hold foreign-format (e.g. bcrypt) hashes; the Argon2id driver fails closed. Ask an administrator to rehash/reset the password. |
| MFA not verified | Multi-factor authentication not completed | Complete MFA verification before proceeding. |
| Session expired | Your session timed out | Log in again. |

---

## System Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `ViteException: Unable to locate file in Vite manifest` | Frontend assets not built | Run `npm run dev` or `npm run build`. |
| `500 Internal Server Error` | Unexpected server error | Check `storage/logs/laravel.log` for details. Contact your administrator. |
| Redis connection error | Redis server unavailable | Check Redis is running. Contact your administrator. |

---

## How to Get Help

1. **Check the error message** — most errors include a description of what went wrong.
2. **Check the audit trail** — every action is logged with username and timestamp.
3. **Check the logs** — `storage/logs/laravel.log` contains detailed error traces.
4. **Contact your administrator** — for system-level issues or permission problems.