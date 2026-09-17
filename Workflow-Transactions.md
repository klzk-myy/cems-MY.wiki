# Transaction Workflows

All workflows related to creating, approving, cancelling, and reversing transactions.

---

## 1. Transaction Creation

### Trigger
Teller submits a buy or sell transaction via web or API.

### Entry Points
- `POST /transactions` (web)
- `POST /api/v1/transactions` (API)
- `POST /api/v1/wizard/transactions/step3` (wizard)

### State Flow

```
[New]
  │
  ▼
Validate (form request)
  │
  ▼
Screen customer (sanctions, PEP, KYC)
  │
  ▼
Risk score customer
  │
  ▼
determineInitialStatus()
  │
  ├── amount_local < 10,000 AND risk ≠ High AND no hold
  │     │
  │     ▼
  │   Completed (auto-approve)
  │
  └── otherwise
        │
        ▼
      PendingApproval + StockReservation created
```

### Step-by-Step

1. **Form validation** — `TransactionValidationInterface` checks currency, customer, amount, till balance.
2. **Customer screening** — `SanctionsService` screens the customer. Match → flag or block.
3. **Risk scoring** — `CustomerRiskScoringService` evaluates the customer's current risk.
4. **Initial status determination** — `DeterminesTransactionStatus::determineInitialStatus()`:
   - Amount < RM 10,000 + risk ≠ High + no compliance hold → `Completed`
   - Otherwise → `PendingApproval` with `StockReservation`
5. **Event firing** — `TransactionCreated` event triggers:
   - Accounting listener (journal entry)
   - Monitoring listener (compliance checks)

### Error Conditions

| Error | Cause | Resolution |
|-------|-------|------------|
| KYC not verified | Customer KYC incomplete | Direct customer to compliance |
| Sanctions match | Customer on sanctions list | Blocked — compliance must investigate |
| PEP not approved | PEP without approval | Compliance must approve PEP first |
| Insufficient allocation | Teller has no stock | Request more allocation |
| Structuring detected | Multiple small txns to avoid threshold | Held for compliance review |

---

## 2. Transaction Approval

### Trigger
Compliance officer approves a pending transaction.

### Entry Points
- `POST /transactions/{id}/approve` (web)
- `POST /api/v1/transactions/{id}/approve` (API)

### State Flow

```
PendingApproval
  │
  ▼
Validate approver tier (must be compliance or admin)
  │
  ▼
Check not self-approval
  │
  ▼
Check no active compliance hold
  │
  ▼
Consume stock reservation
  │
  ▼
Post accounting journal entries
  │
  ▼
Update currency position
  │
  ▼
Completed
```

### Step-by-Step

1. **Load transaction** — Must be in `PendingApproval` status.
2. **Validate approver** — `validateApproverTier()`: must be compliance officer or admin.
3. **Self-approval check** — `SelfApprovalException` if approver = creator.
4. **Hold check** — If `compliance_cleared_at` is null and hold exists, block approval.
5. **Consume reservation** — `consumeStockReservation()`: removes the stock lock.
6. **Post accounting** — `TransactionAccountingService` creates journal entry:
   - Buy: Dr Cash-USD / Cr Cash-MYR / Cr Revenue (if gain)
   - Sell: Dr Cash-MYR / Cr Cash-USD / Dr/Cr Revenue (gain/loss)
7. **Update position** — `CurrencyPositionService::updatePosition()` adjusts quantity and average cost.
8. **Fire event** — `TransactionApproved` event.

### Error Conditions

| Error | Cause | Resolution |
|-------|-------|------------|
| `SelfApprovalException` | Approver = creator | Different compliance officer must approve |
| `StockReservationExpiredException` | Stock no longer available | Check if stock was sold to another customer |
| `InvalidStateException` | Transaction not in PendingApproval | Refresh — may have been already approved |

---

## 3. Transaction Cancellation

### Trigger
Teller requests cancellation of a pending transaction.

### State Flow

```
PendingApproval
  │
  ▼
Teller requests cancellation
  │
  ▼
PendingCancellation
  │
  ▼
Manager/Compliance approves (different user than requester)
  │
  ├── Approved → Cancelled
  │
  └── Rejected → PendingApproval (back to original state)
```

### Step-by-Step

1. **Request cancellation** — `TransactionCancellationService::requestCancellation()`.
2. **Segregation check** — Requester cannot be the approver (different user required).
3. **Approve/Reject** — Manager or compliance officer decides.
4. **On approve**:
   - Release stock reservation (`releaseStockReservation()`)
   - Mark transaction `Cancelled`
   - Fire `TransactionCancelled` event
5. **On reject** — Return to `PendingApproval`.

### Key Rule
**Segregation of duties**: The user who requested the cancellation cannot approve it.

---

## 4. Transaction Reversal

### Trigger
Compliance officer reverses a completed transaction.

### Entry Point
- `POST /transactions/{id}/reverse` (compliance only)

### State Flow

```
Completed
  │
  ▼
Compliance officer reverses
  │
  ▼
Reverse accounting journal (all lines flipped DR↔CR)
  │
  ▼
Restore currency position
  │
  ▼
Reversed
```

### Step-by-Step

1. **Validate** — Only compliance officers can reverse completed transactions.
2. **Reverse accounting** — All journal lines are flipped (debit becomes credit and vice versa).
3. **Restore position** — `CurrencyPositionService` reverses the quantity/cost change.
4. **Mark reversed** — Status set to `Reversed`. No further actions possible.

### Important
Reversal is **compliance-only** (segregation of duties). Managers cannot reverse completed transactions.

---

## 5. Stock Reservation (Concurrency Control)

### Trigger
Automatically created when a transaction enters `PendingApproval`.

### State Flow

```
[Created with PendingApproval]
  │
  ▼
StockReservation (status=Pending, expires_at = now + 24h)
  │
  ├── Transaction approved → Consumed
  │
  ├── Transaction cancelled → Released
  │
  └── Expires (24h) → Released by scheduler
```

### Purpose
Prevents two pending transactions from promising the same physical stock. Without reservations, two tellers could both sell USD 5,000 when only USD 8,000 is available.

### Step-by-Step

1. **On creation** — `StockReservation` created with `amount_foreign` and `expires_at`.
2. **Available balance** — `CurrencyPositionService::getAvailableBalance()` subtracts pending reservations.
3. **On approval** — `consumeStockReservation()` marks it consumed.
4. **On cancel/expire** — `releaseStockReservation()` removes the lock.
5. **Expiry job** — `reservation:expire` runs every 15 minutes, releases stale reservations.

### Error Conditions

| Error | Cause | Effect |
|-------|-------|--------|
| `StockReservationExpiredException` | Reservation expired before approval | Transaction cannot be approved — stock gone |
| `InsufficientStockException` | Not enough available stock | Transaction blocked at creation |