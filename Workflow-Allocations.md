# Allocation & Stock Workflows

Workflows for managing teller allocations and inter-branch stock transfers.

---

## 1. Allocation Lifecycle

### Trigger
Teller requests stock; manager approves; teller activates.

### Entry Points
- Teller: `POST /my-allocations/request`
- Manager: `POST /allocations/{id}/approve`
- Teller: `POST /my-allocations/{id}/accept`

### State Flow

```
[None]
  │
  ▼
Teller requests → Pending
  │
  ├── Manager rejects → Rejected
  │
  └── Manager approves → Approved
        │
        ├── Pool: available ↓, allocated ↑
        │
        └── Teller accepts → Active
              │
              ├── Buys: current_balance ↑
              │
              ├── Sells: current_balance ↓, daily_used_myr ↑
              │
              ├── Manager modifies → Active (new amount)
              │
              └── Teller closes counter / returns → Returned
                    │
                    └── Pool: available ↑, allocated ↓
```

### Step-by-Step

#### Request
1. Teller selects currency and amount.
2. System checks branch pool has available balance.
3. `TellerAllocation` created with status=Pending.

#### Approve
1. Manager reviews pending request.
2. Sets approved amount (may differ from requested).
3. Optionally sets daily limit in MYR.
4. `BranchPool::allocateToTeller()`: available ↓, allocated ↑.
5. Allocation status → Approved.

#### Accept
1. Teller sees approved allocation.
2. Clicks Accept.
3. Allocation status → Active.
4. `current_balance` = approved amount.

#### Modify (Manager Only)
1. Manager changes the allocation amount.
2. **Increase**: Additional funds drawn from pool.
3. **Decrease**: Only unspent funds return to pool. Already-sold float is NOT returned.

#### Return
1. Teller closes counter or returns early.
2. `current_balance` returns to branch pool's available.
3. Allocation status → Returned.

### Key Rule
Only `current_balance` (unspent float) returns to the pool. The difference between `allocated_amount` and `current_balance` was sold to customers and paid out.

---

## 2. Stock Transfer (Inter-Branch)

### Trigger
One branch needs physical currency from another branch.

### Entry Points
- Maker: `POST /stock-transfers` (create)
- Taker: `POST /stock-transfers/{id}/approve-bm` (approve)
- Maker: `POST /stock-transfers/{id}/dispatch` (dispatch)
- Taker: `POST /stock-transfers/{id}/receive` → `POST /stock-transfers/{id}/complete` (receive + complete)

### State Flow

```
Requested (Maker created)
  │
  ├── Taker rejects → Rejected
  │
  └── Taker approves → BranchManagerApproved
        │
        └── Maker dispatches → InTransit
              │
              ├── Either cancels → Cancelled
              │
              └── Taker receives → Completed
```

### Step-by-Step

#### Create (Maker)
1. Navigate to Stock Transfers → New.
2. Select destination branch.
3. Add items (currency + amount).
4. Submit. Status = Requested.

#### Approve (Taker)
1. Navigate to Stock Transfers.
2. Review incoming request.
3. Click Approve (Branch Manager Approve).
4. Status = BranchManagerApproved.

#### Dispatch (Maker)
1. Navigate to the approved transfer.
2. Click Dispatch.
3. Source `branch_pool` debited.
4. Source `currency_position.quantity` decreased.
5. Status = InTransit.

#### Receive + Complete (Taker)
1. Navigate to the InTransit transfer.
2. Verify physical stock matches items.
3. Click Receive, then Complete.
4. Destination `branch_pool` credited.
5. Destination `currency_position.quantity` increased.
6. Status = Completed.

### Restrictions
- Head office cannot participate (non-trading).
- Both branches must be trading branches.
- Pool debit clamped at zero (logged but not blocked).

### HQ Approval Removal
Older versions required HQ approval. This step has been removed. Destination branch manager approval is the only approval needed.