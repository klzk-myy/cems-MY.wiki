# Counter Operations

Detailed reference for opening, operating, handing over, and closing counters.

---

## Counter States

```
Available → Open → HandedOver → Available
                  → Closed → Available
                  → EmergencyClosed → Available
```

| State | What It Means |
|-------|---------------|
| **Available** | No active session. Can be opened. |
| **Open** | A teller is actively transacting at this counter. |
| **HandledOver** | A handover has been initiated but not yet acknowledged by the incoming teller. |
| **Closed** | Session ended normally. Float returned or rolled over. |
| **EmergencyClosed** | Force-closed by a manager. Requires variance acknowledgement. |

---

## Opening a Counter

### Prerequisites
- The teller has an **active allocation** for at least one currency.
- The branch has an **MYR till balance** (set up by manager via Stock Cash).
- The counter is currently **Available** (no open session today).
- The teller does not already have an open session at another counter.

### Step-by-Step

1. Navigate to **Counters**.
2. Find your counter in the list.
3. Click **Open**.
4. Verify the **opening floats** for each currency:
   - The system pre-fills from your allocation's `current_balance`.
   - Confirm the amount matches what you physically have in your till.
5. Submit.

### What Happens Behind the Scenes

```
1. System finds your active allocation for each currency
2. Creates CounterSession { counter_id, user_id, session_date, status=open }
3. Creates TillBalance rows for each currency:
   - till_id = counter.code
   - opening_balance = allocation.current_balance
   - buy_total_foreign = 0
   - sell_total_foreign = 0
4. Links session to your allocation via teller_allocation_id
```

### Error Conditions

| Error | Meaning | What to Do |
|-------|---------|------------|
| `TillAlreadyOpenException` | Counter already has an open session | Choose a different counter |
| `UserAlreadyAtCounterException` | You already have an open session | Close your current counter first |
| `TillBalanceMissingException` | No MYR till balance set up | Ask manager to set up MYR till |

---

## Handing Over a Counter

Use handover when another teller is taking over your counter mid-shift.

### When to Handover
- Shift change (morning → afternoon).
- Teller going on break with another covering.
- Emergency (teller must leave urgently).

### Step-by-Step

1. Navigate to **Counters**.
2. Click **Handover** on your counter.
3. Select the **incoming teller** from the dropdown.
   - Only tellers from your branch who are not currently at a counter appear.
4. Select a **supervisor** (manager or admin) to witness.
5. Enter **physical counts** for each currency.
   - Both tellers should count together and agree on the amounts.
6. Submit.

### What Happens Behind the Scenes

```
1. Validate all users belong to the counter's branch
2. Close current session (teller1):
   - Calculate closing_balance
   - Calculate variance = closing - expected
   - Session status = HandedOver
3. Create CounterHandover record:
   - from_user_id, to_user_id, supervisor_id
   - physical_count from each currency
   - physical_count_verified = true
4. Return teller1's allocation to pool:
   - branch_pool.available += teller1.current_balance
   - branch_pool.allocated -= teller1.allocated_amount
   - teller1.allocation.status = returned
```

### After Handover

The incoming teller must:
1. Accept their allocation (if not already active).
2. Open the counter with the verified physical counts as opening floats.

---

## Closing a Counter

### Step-by-Step

1. Navigate to **Counters**.
2. Click **Close** on your counter.
3. Enter the **closing float** for each currency.
   - Count every note carefully.
   - Enter the actual physical count, not the expected amount.
4. Add any **notes** about the session (optional).
5. Submit.

### Variance Calculation

The system calculates:

```
expected_balance = opening_balance + buy_total_foreign - sell_total_foreign
variance = closing_float - expected_balance
```

### Variance Thresholds

| Band | Threshold | Action Required |
|------|-----------|-----------------|
| **Green** | RM 0.00 | None. Close completes normally. |
| **Yellow** | ≥ RM 100.00 | Acknowledge the variance. Close completes. |
| **Red** | ≥ RM 500.00 | **Supervisor must approve** the close. |

### What Happens Behind the Scenes

```
1. Calculate closing_balance and variance
2. Update TillBalance:
   - closing_balance = entered amount
   - variance = calculated
3. Close CounterSession:
   - status = closed
   - closed_by = current user
   - closed_at = now()
4. Return allocation to pool:
   - branch_pool.available += current_balance
   - branch_pool.allocated -= allocated_amount
   - allocation.status = returned
5. If red variance: require supervisor approval before session closes
```

---

## Emergency Close

Use emergency close only when normal close is impossible (system crash, security incident, teller incapacitated).

### Step-by-Step

1. Navigate to **Counters**.
2. Click **Emergency** on your counter.
3. Enter the **reason** for emergency closure.
4. Submit.

### What Happens
- Session is force-closed.
- An `EmergencyClosure` record is created.
- Managers are notified.
- A manager must acknowledge the closure and verify variance afterwards.

### Restrictions
- **Cooldown**: Cannot emergency-close a counter that was recently emergency-closed.
- **Session age**: Cannot emergency-close a session that is too new (created within last few minutes).

---

## Viewing Counter History

1. Navigate to **Counters**.
2. Click **History** on any counter.
3. Filter by date range or user.
4. View past sessions with:
   - Operator name
   - Open/close times
   - Opening/closing balances
   - Variance

---

## Key Concepts

### Till ID vs Counter ID

- **`till_id`** (string): The counter's code (e.g., "T1", "HQ01"). Used in `TillBalance` and `Transaction` tables.
- **`counter_id`** (integer): The database primary key. Used in `CounterSession` and `TellerAllocation` tables.

### Opening Float Source

When you open a counter, the opening float comes from your **allocation's current_balance** — not from the branch pool directly. This ensures the float is already earmarked for you.

### Why Handover Requires Physical Count

Handover requires both tellers to agree on physical counts because:
- The incoming teller is accepting responsibility for the float.
- Discovers are caught immediately, not at end of day.
- Both parties sign off (via the physical_counts field).