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

## Pool Remittance (Branch ↔ HQ)

Remittance moves **MYR capital** between a branch pool and head office — surplus to HQ, or capital out to a branch. It is a deliberate two-step transfer, not part of day close.

### Rules

- **MYR only** — HQ is non-trading and holds no foreign stock. Foreign currency moves between branches via [[Stock Transfers]].
- **Branch ↔ HQ only** — exactly one side must be head office; branch-to-branch cash is not supported (use stock transfers for inventory).
- **Two-step** — the sender initiates, the receiver acknowledges. Value sits in the inter-branch clearing account `2300` while in transit.

### Step-by-Step

#### 1. Initiate (Sender)
1. Navigate to **Branch Pools** → open the branch's **MYR** pool.
2. In the **Remit Funds** card, enter the amount and an optional note.
3. Submit. The system:
   - Debits the sender pool's `available_balance`.
   - Creates a `Pending` remittance (`REM-YYYYMMDD-NNNN`).
   - Posts the outbound journal on the **sender's** chain: `Dr 2300` (inter-branch clearing) / `Cr 1000` (cash).

#### 2. Acknowledge (Receiver)
1. Open the receiving branch's MYR pool — the in-transit remittance appears under **In-Transit Remittances**.
2. Click **Acknowledge Receipt**. The system:
   - Credits the receiver pool's `available_balance`.
   - Posts the receipt journal on the **receiver's** chain: `Dr 1000` / `Cr 2300`.
3. `2300` nets to zero — the clearing account only ever holds in-flight value.

#### Cancel (Sender, Optional)
- While `Pending`, the sender can cancel: the sender pool is restored and a reversing leg clears `2300`.

### GL Legs

| Step | Branch | Journal |
|------|--------|---------|
| Initiate | Sender | `Dr 2300` / `Cr 1000` |
| Acknowledge | Receiver | `Dr 1000` / `Cr 2300` |
| Cancel | Sender | reversing leg clearing `2300` |

### Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/branch-pools/{branchPool}/remit` | POST | Initiate a remittance |
| `/branch-pools/remittances/{poolRemittance}/acknowledge` | POST | Receiver acknowledges |
| `/branch-pools/remittances/{poolRemittance}/cancel` | POST | Sender cancels a pending remittance |

All remittance actions require `manage_stock` + `branch.scope`. Every step writes an audit event.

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
| Remit initiated (sender) | ↓ | — |
| Remit acknowledged (receiver) | ↑ | — |
| Remit cancelled (sender) | ↑ | — |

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