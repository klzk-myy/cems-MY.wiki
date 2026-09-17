# Teller Daily Workflow

This guide walks you through a complete day as a CEMS-MY teller — from requesting stock to closing your counter.

---

## Before Your First Shift

Make sure your administrator has:
- Created your user account with the `teller` role
- Assigned you to a branch
- Given you MFA credentials

---

## Step 1: Request Stock

Before you can serve customers, you need foreign currency to sell. You request this from your branch pool.

### When
At the start of your shift, or whenever your current balance runs low.

### How
1. Navigate to **My Allocations** in the sidebar.
2. Click **Request Stock**.
3. Select a currency (USD, EUR, GBP, etc.).
4. Enter the amount you want (e.g., `10000.00`).
5. Submit.

### What Happens Next
- Your request enters **Pending** status.
- Your manager reviews and either approves or rejects it.
- You will see the status update on your allocations list.

### Tips
- Request slightly more than you expect to sell — you can always return unspent float.
- Your manager may approve a different amount than you requested. The approved amount is what you can work with.
- You can have one active allocation per currency per day.

---

## Step 2: Accept Your Allocation

Once your manager approves, you must **accept** the allocation to activate it.

### How
1. Go to **My Allocations**.
2. Find the approved allocation.
3. Click **Accept**.

### What Happens
- The allocation status changes from `Approved` to `Active`.
- Your `current_balance` is set to the approved amount.
- You can now sell this currency to customers.

---

## Step 3: Open Your Counter

With an active allocation, you can open your counter for the day.

### Prerequisites
- You have an active allocation for at least one currency.
- The branch has a MYR till balance (your manager sets this up).
- No other teller is currently using your assigned counter.

### How
1. Navigate to **Counters** in the sidebar.
2. Find your counter (e.g., "Counter 1").
3. Click **Open**.
4. Verify the opening floats for each currency match what you physically have.
5. Submit.

### What Happens
- A `CounterSession` is created linking you to this counter for today.
- `TillBalance` rows are created for each currency with your opening amounts.
- You can now process transactions at this counter.

### Important
- You can only open one counter per day.
- The opening float should match your first allocation's current balance.
- If you see `TillBalanceMissingException`, the branch has not set up its MYR till — contact your manager.

---

## Step 4: Serve Customers

Now you are ready to transact.

### Buying FX from a Customer

A customer wants to sell you USD 1,000. Your branch buys at rate 4.19.

1. Navigate to **Transactions** → **New Transaction**.
2. Select **Buy** as the transaction type.
3. Select the customer (or walk-in).
4. Select USD as the currency.
5. Enter `1000.00` as the foreign amount.
6. The system calculates the MYR amount (1000 × 4.19 = 4,190.00).
7. Submit.

**Behind the scenes:**
- A `StockReservation` locks 1,000 USD so no other teller can sell it.
- The transaction enters `PendingApproval` (if above auto-approve threshold) or `Completed` (if below).
- Once approved, your till balance increases by 1,000 USD and decreases by 4,190.00 MYR.

### Selling FX to a Customer

A customer wants to buy USD 500. Your branch sells at rate 4.21.

1. Navigate to **Transactions** → **New Transaction**.
2. Select **Sell** as the transaction type.
3. Select the customer.
4. Select USD as the currency.
5. Enter `500.00` as the foreign amount.
6. The system calculates the MYR amount (500 × 4.21 = 2,105.00).
7. Submit.

**Behind the scenes:**
- The system checks your allocation has sufficient USD balance.
- Your till balance decreases by 500 USD and increases by 2,105.00 MYR.
- Your `daily_used_myr` increases by 2,105.00.

### Daily Limit Check

Every sell transaction checks your `daily_limit_myr`. If a transaction would exceed it, you must ask your manager to increase your limit.

---

## Step 5: Monitor Your Position

During your shift, keep an eye on:

| Metric | Where to Find It | What It Means |
|--------|------------------|---------------|
| Current balance | My Allocations | How much FX you still hold |
| Daily used | My Allocations | How much MYR volume you've sold today |
| Till balance | Stock Cash → Till Report | What's physically in your till |

### Running Low on Stock?

If your balance is running low:
1. Request additional allocation from your manager.
2. Or hand over to a colleague who has stock (see [[Counter Operations]]).

---

## Step 6: End of Day

You have two options: **close** your counter or **handover** to the next shift.

### Option A: Close Counter

Use this when your shift is done and no one is taking over.

1. Navigate to **Counters**.
2. Click **Close** on your counter.
3. Enter the **closing float** for each currency — count your physical cash carefully.
4. Submit.

**Variance check:**
- **Green (zero variance)**: Closing matches expected. Done.
- **Yellow (≥ RM 100)**: Small discrepancy. You can acknowledge and close.
- **Red (≥ RM 500)**: Large discrepancy. A supervisor must approve the close.

After closing:
- Your allocation status changes to `Returned`.
- Unspent float returns to the branch pool.
- You cannot open another counter today.

### Option B: Handover

Use this when another teller is taking over your counter.

1. Navigate to **Counters**.
2. Click **Handover** on your counter.
3. Select the incoming teller from the dropdown.
4. Select a supervisor to witness.
5. Enter **physical counts** for each currency — both tellers verify together.
6. Submit.

**What happens:**
- Your session closes.
- Your allocation returns to the pool.
- The incoming teller opens a new session with the verified opening floats.
- The physical counts become the new till opening balances.

---

## Quick Reference

| I Want To... | Go To... | Click... |
|--------------|----------|----------|
| Request stock | My Allocations | Request Stock |
| See my balance | My Allocations | (view list) |
| Open counter | Counters | Open on your counter |
| Buy FX from customer | Transactions | New Transaction → Buy |
| Sell FX to customer | Transactions | New Transaction → Sell |
| Check till balance | Stock Cash | Till Report |
| Close counter | Counters | Close |
| Handover counter | Counters | Handover |

---

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| "Insufficient pool balance" | Branch pool too low | Ask manager to fund the pool |
| "Insufficient allocation" | You sold your entire allocation | Request more from manager |
| "Daily limit exceeded" | You hit your MYR cap | Ask manager to increase limit |
| "Till balance missing" | No MYR till set up | Contact manager |
| "Counter already open" | Someone else has this counter | Choose a different counter |
| "Stock reservation expired" | Customer took too long | Start a new transaction |