# Allocation Management

Complete reference to teller stock allocations — request, approve, accept, modify, return.

---

## What Is an Allocation?

An allocation is the amount of foreign currency that a manager has approved for a teller to sell during a session. It is drawn from the branch pool.

| Field | Meaning |
|-------|---------|
| `allocated_amount` | Total approved for this teller this session |
| `current_balance` | What the teller currently holds (increases on buys, decreases on sells) |
| `requested_amount` | What the teller originally asked for |
| `daily_limit_myr` | Max MYR sell volume allowed per day |
| `daily_used_myr` | MYR volume consumed so far today |
| `status` | pending → approved → active → returned/closed |

---

## Allocation State Machine

```
                    ┌──────────────┐
                    │   PENDING    │ ← Teller submits request
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              ▼            │            ▼
       ┌──────────┐       │     ┌──────────┐
       │ APPROVED │       │     │ REJECTED │
       └────┬─────┘       │     └──────────┘
            │             │
            │ Teller      │ Manager
            │ accepts     │ rejects
            ▼             │
       ┌──────────┐       │
       │  ACTIVE  │       │
       └────┬─────┘       │
            │             │
       ┌────┴────┐        │
       │         │        │
  Close/    Return        │
  Handover  early         │
       │         │        │
       ▼         ▼        │
  ┌────────┐ ┌────────┐   │
  │CLOSED  │ │RETURNED│◄──┘
  └────────┘ └────────┘
```

---

## For Tellers

### Requesting Stock

1. Navigate to **My Allocations**.
2. Click **Request Stock**.
3. Select a currency.
4. Enter the amount.
5. Submit.

### Accepting an Approved Allocation

1. Navigate to **My Allocations**.
2. Find the allocation with status **Approved**.
3. Click **Accept**.
4. Your `current_balance` is now set to the approved amount.
5. You can now sell this currency.

### Returning Allocation Early

If you know you will not need your remaining stock:
1. Navigate to **My Allocations**.
2. Click **Return**.
3. Your unspent balance returns to the branch pool immediately.

### Viewing Your Active Allocations

Navigate to **My Allocations** to see:
- Currency
- Allocated amount
- Current balance
- Daily limit / used
- Status

---

## For Managers

### Approving an Allocation

1. Navigate to **Allocations**.
2. Find the pending request.
3. Click **Approve**.
4. Enter the **approved amount** (may differ from requested).
5. Optionally set a **daily limit** in MYR.
6. Submit.

### Rejecting an Allocation

1. Navigate to **Allocations**.
2. Find the pending request.
3. Click **Reject**.
4. Optionally enter a rejection reason.
5. Submit.

### Modifying an Active Allocation

You can increase or decrease a teller's allocation while they are active.

1. Navigate to **Allocations**.
2. Find the active allocation.
3. Click **Modify**.
4. Enter the new amount.
5. Submit.

**Increase**: Additional funds are drawn from the branch pool.

**Decrease**: Only unspent funds return to the pool. Already-sold float was paid to customers and is NOT returned.

### Returning an Allocation to Pool

If a teller is away and you need to reclaim their stock:
1. Navigate to **Allocations**.
2. Find the allocation.
3. Click **Return to Pool**.
4. The teller's `current_balance` returns to the branch pool.

---

## How Allocations Interact with the Pool

```
Branch Pool (USD): available=5000, allocated=0

Teller1 requests 2000 USD
→ Allocation created: PENDING
→ Pool unchanged

Manager approves 2000 USD
→ Allocation: APPROVED
→ Pool: available=3000, allocated=2000

Teller1 accepts
→ Allocation: ACTIVE
→ Pool unchanged (funds already moved to allocated)

Teller1 sells 500 USD
→ Allocation current_balance: 2000 → 1500
→ Pool unchanged

Teller1 closes counter
→ Allocation: RETURNED
→ Pool: available=3000+1500=4500, allocated=2000-2000=0
```

---

## Daily Limit

The `daily_limit_myr` caps how much MYR volume a teller can sell in one day. This is set by the manager when approving the allocation.

### Why It Matters

- Prevents a single teller from exposing the branch to excessive risk.
- Can be adjusted mid-session by the manager if demand is high.

### What Happens When Exceeded

The system blocks any sell transaction that would push `daily_used_myr` over `daily_limit_myr`. The teller must request a limit increase from their manager.

---

## Key Concepts

### Current Balance vs Allocated Amount

- **`allocated_amount`**: Total approved for the session (bookkeeping). Does not change on sells.
- **`current_balance`**: Physical float the teller currently holds. Increases on buys, decreases on sells.

After partial sells, `current_balance` may be less than `allocated_amount`. This is normal and expected.

### Why Unspent Float Returns, Not Allocated

When a teller closes, only their `current_balance` returns to the pool. The difference between `allocated_amount` and `current_balance` was already sold to customers and paid out — returning it would create phantom funds.

### One Active Allocation Per Currency Per Day

A teller can have at most one active allocation for each currency on a given session date. If they need more, the manager must modify the existing allocation.