# Manager Daily Workflow

This guide walks you through a complete day as a CEMS-MY branch manager — from setting rates to finalizing branch closing.

---

## Step 1: Morning Setup

### Set Today's Rates

Before any teller can transact, you must publish today's exchange rates.

### How
1. Navigate to **Rates** in the sidebar.
2. For each active currency (USD, EUR, GBP, etc.):
   - Enter the **buy rate** (what you pay customers).
   - Enter the **sell rate** (what you charge customers).
3. Submit.

### Understanding the Spread

The difference between buy and sell is your **spread** — the branch's profit margin on each transaction.

| Currency | Buy Rate | Sell Rate | Spread |
|----------|----------|-----------|--------|
| USD | 4.1900 | 4.2100 | 0.0200 |
| EUR | 4.7900 | 4.8500 | 0.0600 |

### Tips
- Monitor competitor rates and interbank rates daily.
- Wider spread = more profit per transaction but less competitive.
- Rates apply to your entire branch — all tellers use the same card.

---

## Step 2: Review Allocation Requests

Tellers submit requests for stock. You decide how much to approve.

### How
1. Navigate to **Allocations** in the sidebar.
2. Each pending request shows: teller name, currency, requested amount.
3. Click **Approve** or **Reject**.

### When Approving
- Enter the **approved amount** (may differ from requested).
- Optionally set a **daily limit** (MYR volume cap for this teller).
- Submit.

### What to Consider
- **Branch pool level**: Don't approve more than you have in available balance.
- **Teller experience**: New tellers may need lower limits.
- **Expected demand**: Weekends and holidays may need more stock.
- **Daily limit**: Protects against a single teller exposing the branch to excessive risk.

### Best Practices
- Approve slightly less than requested if pool is constrained — tellers can request top-ups later.
- Set daily limits proportionally: experienced tellers get higher caps.

---

## Step 3: Open Counters

With rates set and allocations approved, tellers are ready to open their counters.

### Prerequisites
- Rates are set for today.
- Each teller has an active allocation.
- The branch has a MYR till balance (set via Stock Cash → Open Till).

### How
1. Navigate to **Counters** in the sidebar.
2. Each counter shows its status: Available or Open (with operator name).
3. Tellers open their own counters — you do not open them directly.

### MYR Till Setup
Before any counter can open, the branch must have an MYR till balance. If this is your first day:
1. Navigate to **Stock Cash**.
2. Click **Open Till**.
3. Enter the opening MYR amount for the branch.

---

## Step 4: Monitor Branch Operations

During the day, keep an eye on:

| What to Monitor | Where | What to Look For |
|-----------------|-------|------------------|
| **Alerts** | Dashboard / bell icon | Low stock, compliance flags |
| **Allocation levels** | Allocations | Which tellers are running low |
| **Pool balance** | Branch Pools | Available vs allocated |
| **Transactions** | Transaction list | Volume, any held transactions |

### Low Stock Alerts

`LowStockAlertJob` runs at 06:00 daily and alerts when stock falls below configured thresholds. When you receive one:
1. Check which currency is low.
2. Fund the pool (admin) or arrange a transfer from another branch.

### Funding the Pool

If you are an administrator, you can fund the branch pool:
1. Navigate to **Branch Pools**.
2. Click **Fund**.
3. Enter the amount and description.
4. Submit.

**Journal entry:** Dr petty cash (1050) / Cr MYR cash (1000). Increases the branch float.

---

## Step 5: Inter-Branch Transfers (As Needed)

When your branch needs more stock, request it from another branch.

### Requesting Stock (Taker)

1. Navigate to **Stock Transfers**.
2. Click **New Transfer**.
3. Select the source branch.
4. Add items (currency + amount).
5. Submit.

### Approving Incoming Requests (Maker)

When another branch requests stock from you:
1. Navigate to **Stock Transfers**.
2. Find the request.
3. Click **Approve** (Branch Manager Approve).
4. Dispatch the stock.
5. The receiving branch then receives and completes.

### Important
- Head office cannot be a transfer source or destination (non-trading).
- Both source and destination must be trading branches.

---

## Step 6: Handle Compliance Issues

Throughout the day, you may need to:

### Clear Transaction Holds

If a transaction is held for compliance review:
1. Navigate to the flagged transaction.
2. Review the hold reason.
3. If the transaction is legitimate, forward to compliance (you cannot clear compliance holds — only compliance officers can).

### Investigate Variances

If a teller reports a till variance:
1. Review the till report for that counter.
2. Determine if it's a counting error or a genuine discrepancy.
3. For red variances (≥ RM 500), you must supervise the close personally.

---

## Step 7: End of Day

### Verify All Counters Closed

1. Navigate to **Counters**.
2. Confirm every counter shows "Available" (no open sessions).
3. If any are still open, contact the assigned teller.

### Day Close (Recon + Closing, Merged)

The **Branch Closing** page is now a single Day Close: reconciliation is rendered inline above the workflow — no separate EOD step needed.

#### Phase 1: Initiate
1. Navigate to **Branch Closing**.
2. Click **Initiate Closure**.
3. The system locks the branch, rejects an existing active closure workflow or an already-frozen business date, and creates an `Initiated` workflow. The business date is frozen from this point.
4. Review the inline reconciliation and checklist:
   - All counters closed.
   - Teller allocations returned.
   - Documents finalized.

#### Phase 2: Reconcile + Settle
1. Review the **Day Reconciliation** card on the same page:
   - Sessions opened/closed.
   - Expected vs counted balances per counter and currency.
   - Variances — variances do not block the close.
2. Click **Settle** after confirming the counters are closed.
3. Custody is returned and stale requests cancelled. **No journals are posted and pool balances do not move** — your pool stays at the branch overnight.

#### Phase 3: Finalize
1. Click **Finalize**.
2. The branch's **business date is frozen as soon as the workflow is initiated**: no new sessions, transactions, journals, or expenses can be dated on or before it — for your branch only; other branches keep trading.
3. A recon snapshot is archived on the workflow record. The **End of Day** dashboard remains as the read-only archive.

#### Reopen (Corrections Only)
If a finalized day needs correction, a user with effective `canManageAllBranches` can click **Reopen** on the closing page — the action is audited (`branch_closure_reopened`).

### Remitting Funds to HQ (As Needed)

To move MYR surplus to head office (or receive capital from it):
1. Navigate to **Branch Pools** → your **MYR** pool.
2. Use **Remit Funds** — enter the amount and submit. Your pool is debited immediately; the value sits in inter-branch clearing (`2300`).
3. The receiving side sees it under **In-Transit Remittances** and clicks **Acknowledge Receipt** — only then is their pool credited.

---

## Quick Reference

| I Want To... | Go To... | Click... |
|--------------|----------|----------|
| Set today's rates | Rates | Edit rates |
| Approve allocation | Allocations | Approve on request |
| View branch pool | Branch Pools | (view list) |
| Fund pool | Branch Pools | Fund |
| Create transfer | Stock Transfers | New Transfer |
| View EOD reconciliation archive | End of Day | (view dashboard) |
| Close the day | Branch Closing | Initiate → Settle → Finalize |
| Remit MYR to/from HQ | Branch Pools → MYR pool | Remit Funds |
| Reopen a closed day (privileged cross-branch user) | Branch Closing | Reopen |

---

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| "All counters must be closed" | A teller still has an open session | Contact the teller to close |
| "Active teller allocations remain" | Tellers still have active custody | Ask tellers to return allocations or let settlement cancel pending/approved requests |
| "Insufficient pool balance" | Pool depleted | Fund pool or arrange transfer |
| "No MYR till balance" | Till not set up | Open till via Stock Cash |
| "Counter session too new" | Emergency close attempted too soon | Wait or use normal close |
| "Supervisor required" | Red variance on close | You must supervise the close |