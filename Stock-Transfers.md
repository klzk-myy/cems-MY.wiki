# Stock Transfers

Inter-branch physical currency transfers — create, dispatch, receive, complete.

---

## What Is a Stock Transfer?

A stock transfer moves physical currency from one branch to another. It is a **maker/taker** pipeline:

| Role | Who | Responsibility |
|------|-----|----------------|
| **Maker** | Source branch manager | Creates the transfer request |
| **Taker** | Destination branch manager | Approves the transfer |
| **Dispatcher** | Source branch manager | Ships the physical stock |
| **Receiver** | Destination branch manager | Receives and completes |

---

## Transfer State Machine

```
Requested → BranchManagerApproved → InTransit → Completed
     ↓              ↓                  ↓
   Rejected      Cancelled          Cancelled
```

| State | Meaning |
|-------|---------|
| **Requested** | Maker created the transfer. Awaiting taker approval. |
| **BranchManagerApproved** | Taker approved. Awaiting dispatch from source. |
| **InTransit** | Source dispatched. Stock is physically moving. |
| **Completed** | Destination received. Transfer finished. |
| **Rejected** | Taker rejected the request. |
| **Cancelled** | Either party cancelled after approval. |

---

## Restrictions

- **Head office cannot participate.** HQ is non-trading and holds no foreign currency stock.
- Both source and destination must be **trading branches** (type = `branch` or `sub_branch`).

---

## For the Source Branch (Maker)

### Creating a Transfer Request

1. Navigate to **Stock Transfers**.
2. Click **New Transfer**.
3. Select the **destination branch**.
4. Add items — for each currency:
   - Select currency (USD, EUR, GBP, etc.)
   - Enter amount
5. Submit.

### After Taker Approves

Once the destination manager approves:
1. Navigate to **Stock Transfers**.
2. Find the approved transfer.
3. Click **Dispatch**.
4. The stock is now **InTransit**.
5. Your `branch_pool` and `currency_position` are debited.

### Cancelling

You can cancel at any point before the destination completes:
1. Navigate to **Stock Transfers**.
2. Find the transfer.
3. Click **Cancel**.
4. If already dispatched, the stock must be physically returned.

---

## For the Destination Branch (Taker)

### Approving an Incoming Request

1. Navigate to **Stock Transfers**.
2. Find the request from the source branch.
3. Review the items.
4. Click **Approve** (Branch Manager Approve).
5. The source can now dispatch.

### Rejecting

If you cannot accept the stock:
1. Navigate to **Stock Transfers**.
2. Find the request.
3. Click **Reject**.

### Receiving the Stock

Once the source dispatches:
1. Navigate to **Stock Transfers**.
2. Find the **InTransit** transfer.
3. Click **Receive**.
4. Verify the physical stock matches the transfer items.
5. Click **Complete**.
6. Your `branch_pool` and `currency_position` are credited.

---

## What Happens Behind the Scenes

### On Dispatch (Source)

```
1. Source branch_pool.debit(currency, amount)
   - available_balance decreases (clamped at zero)
2. Source currency_position.quantity decreases
3. Transfer status → InTransit
```

### On Complete (Destination)

```
1. Destination branch_pool.credit(currency, amount)
   - available_balance increases
2. Destination currency_position.quantity increases
3. Transfer status → Completed
```

---

## Transfer Items

Each transfer can contain multiple currencies:

| Currency | Amount |
|----------|--------|
| USD | 5,000.00 |
| EUR | 3,000.00 |
| GBP | 1,000.00 |

All items move together through the pipeline.

---

## Viewing Transfer History

1. Navigate to **Stock Transfers**.
2. See all transfers involving your branch (as source or destination).
3. Filter by status, date, or branch.
4. Click any transfer for full details including item breakdown.

---

## Key Concepts

### Maker/Taker vs HQ Approval

Older versions of CEMS-MY required HQ approval for transfers. This step has been **removed**. The destination branch manager's approval (`BranchManagerApproved`) is the only approval needed.

### Why HQ Cannot Participate

Head office is non-trading (`branches.is_main` or `type = head_office`). It has:
- No counters
- No foreign currency positions
- No trading transactions
- Only an MYR expense float

Moving **MYR capital** between a branch and HQ is a separate mechanism — pool remittance on the branch's MYR pool (see [[Branch Pool Management]]). Stock transfers remain strictly branch↔branch for foreign currency.

### Pool Debit Is Clamped

When dispatching, the source's `branch_pool` is debited but clamped at zero. If the pool doesn't cover the dispatched amount, the shortfall is logged but the transfer proceeds. The `currency_positions` table is the authoritative gate.