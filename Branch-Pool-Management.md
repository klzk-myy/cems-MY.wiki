# Branch Pool Management

How to view, fund, and debit branch currency pools.

---

## What Is a Branch Pool?

Each branch maintains a **pool** for every currency it trades. The pool tracks:

| Field | Meaning |
|-------|---------|
| `available_balance` | Currency not yet assigned to any teller |
| `allocated_balance` | Currency assigned to tellers via active allocations |
| `total_balance` | Available + allocated |

```
┌─────────────────────────────────────────────────────┐
│                   Branch Pool (USD)                  │
├─────────────────────────────────────────────────────┤
│  Available:  3,000 USD   ← free for allocation     │
│  Allocated:  2,000 USD   ← assigned to tellers     │
│  ─────────────────────────────────                  │
│  Total:      5,000 USD   ← total pool balance      │
└─────────────────────────────────────────────────────┘
```

---

## Viewing Pools

### For Managers

1. Navigate to **Branch Pools** in the sidebar.
2. See all currencies with their available and allocated balances.
3. Click any currency for detailed history.

### For Administrators

Administrators can view pools across all branches.

---

## Funding the Pool (Admin Only)

Funding moves company money into the branch's float. This increases the available balance.

### When to Fund
- Initial branch setup.
- Branch runs low on a currency.
- Expected high-demand period.

### Step-by-Step

1. Navigate to **Branch Pools**.
2. Find the currency to fund.
3. Click **Fund**.
4. Enter the amount.
5. Enter a description (e.g., "Initial USD float setup").
6. Submit.

### What Happens

```
Journal Entry:
  Dr  Petty Cash (1050)     ← branch float increases
      Cr  Cash - MYR (1000) ← company cash decreases

Branch Pool:
  available_balance += amount
```

---

## Debiting the Pool

Debiting reduces the pool's available balance. This is used when:
- Moving float back to head office.
- Correcting an over-funding.

### Step-by-Step

1. Navigate to **Branch Pools**.
2. Find the currency to debit.
3. Click **Debit**.
4. Enter the amount.
5. Enter a description.
6. Submit.

### Important Caveat

The debit is **clamped at zero**. If you try to debit more than the available balance, only the available amount is debited. The shortfall is logged for reconciliation but does not block the operation.

This is by design: `branch_pool` predates transfer-driven tracking and may not reflect the full picture. The `currency_positions` table is the authoritative stock gate.

---

## Pool Position vs Currency Position

| Table | What It Tracks | Authoritative? |
|-------|----------------|----------------|
| `branch_pool` | Available vs allocated per branch per currency | Approximate |
| `currency_positions` | Actual quantity, cost, valuation per branch per currency | **Authoritative** |

The pool is a bookkeeping convenience for managing teller allocations. The currency position is the real inventory record updated on every transaction.

---

## How the Pool Changes

| Action | Available | Allocated |
|--------|-----------|-----------|
| Fund pool | ↑ | — |
| Approve allocation | ↓ | ↑ |
| Teller accepts allocation | — | — |
| Teller buys FX | — | — |
| Teller sells FX | — | — |
| Teller returns allocation (close) | ↑ | ↓ |
| Teller handover | — | — |
| Debit pool | ↓ | — |

Note: Buying and selling FX does **not** change the pool directly. The pool only changes when allocations are approved or returned. The `currency_positions` table is updated on every buy/sell.

---

## Low Stock Alerts

`LowStockAlertJob` runs daily at 06:00 and alerts branch managers when stock falls below configured thresholds. When you receive an alert:
1. Check which currency is low.
2. Fund the pool (admin) or arrange a transfer from another branch.

---

## Petty Cash Float

Each branch also holds a `petty_cash_float` (MYR) for small expenses. This is separate from the currency pools and is managed via the **Expenses** module.

| Action | Effect on Petty Cash Float |
|--------|---------------------------|
| Post expense | ↓ Decreases |
| Fund petty cash | ↑ Increases |