# Counter Workflows

All workflows related to counter lifecycle — opening, handing over, closing, and emergency closing.

---

## 1. Counter Opening

### Trigger
Teller opens their assigned counter for the day.

### Entry Point
- `POST /counters/{counter}/open` (web)
- `POST /api/v1/counters/{id}/opening-request` → `POST /api/v1/counters/{id}/approve-and-open` (API)

### State Flow

```
Available
  │
  ▼
Check teller has active allocation
  │
  ▼
Check branch has MYR till balance
  │
  ▼
Check counter not already open today
  │
  ▼
Check teller not already at another counter
  │
  ▼
Open → CounterSession created + TillBalance rows created
```

### Step-by-Step

1. **Verify allocation** — Teller must have an active allocation for at least one currency.
2. **Verify MYR till** — Branch must have an MYR till balance set up.
3. **Check counter availability** — No existing open session for this counter today.
4. **Check teller availability** — Teller must not already have an open session elsewhere.
5. **Create session** — `CounterSession { counter_id, user_id, session_date, status=open }`.
6. **Create till balances** — One `TillBalance` row per currency:
   - `till_id` = counter.code (string)
   - `opening_balance` = allocation.current_balance
   - All totals zeroed.
7. **Link allocation** — Session linked to teller's allocation via `teller_allocation_id`.

### Error Conditions

| Error | Cause | Resolution |
|-------|-------|------------|
| `TillAlreadyOpenException` | Counter has an open session | Choose different counter |
| `UserAlreadyAtCounterException` | You already have an open session | Close current counter first |
| `TillBalanceMissingException` | No MYR till balance | Ask manager to set up till |

---

## 2. Counter Handover

### Trigger
Teller transfers custody of their counter to another teller.

### Entry Point
- `POST /counters/{counter}/handover` (web)
- `POST /api/v1/counters/{id}/handover` → `POST /api/v1/counters/{id}/handover/{handoverId}/acknowledge` (API)

### State Flow

```
Open (teller1)
  │
  ▼
Validate all users belong to counter's branch
  │
  ▼
Close session (teller1) → status=HandedOver
  │
  ▼
Calculate variance
  │
  ▼
Create CounterHandover record
  │
  ▼
Return teller1's allocation to pool
  │
  ▼
Available → teller2 opens with verified floats
```

### Step-by-Step

1. **Validate branch membership** — All three users (from, to, supervisor) must share the counter's branch.
2. **Close teller1's session** — Calculate closing balance and variance.
3. **Create handover record** — `CounterHandover` with physical counts, supervisor ID.
4. **Return allocation** — Teller1's unspent float returns to branch pool.
5. **Teller2 opens** — Teller2 accepts allocation (if needed) and opens counter with verified floats.

### Physical Count Requirement
Both tellers must count together and agree on amounts. The incoming teller accepts responsibility for the float.

---

## 3. Counter Closing

### Trigger
Teller ends their shift and closes the counter.

### Entry Point
- `POST /counters/{counter}/close` (web)
- `POST /api/v1/counters/{id}/close` (API)

### State Flow

```
Open
  │
  ▼
Enter closing floats (physical count)
  │
  ▼
Calculate variance = closing - expected
  │
  ├── Green (RM 0) → Close session
  │
  ├── Yellow (≥ RM 100) → Acknowledge → Close session
  │
  └── Red (≥ RM 500) → Supervisor approval required → Close session
  │
  ▼
Return allocation to pool
  │
  ▼
Closed → Available
```

### Step-by-Step

1. **Enter closing floats** — Count every note physically.
2. **Calculate variance**:
   ```
   expected = opening_balance + buy_total_foreign - sell_total_foreign
   variance = closing_float - expected
   ```
3. **Threshold check**:
   - Green: Auto-close.
   - Yellow: Acknowledge checkbox required.
   - Red: Supervisor must approve (enter credentials).
4. **Close session** — `status=closed`, `closed_by=current_user`, `closed_at=now()`.
5. **Return allocation** — Unspent float returns to branch pool.

### Variance Bands

| Band | Threshold | Action |
|------|-----------|--------|
| Green | RM 0.00 | Auto-close |
| Yellow | ≥ RM 100.00 | Acknowledge required |
| Red | ≥ RM 500.00 | Supervisor approval required |

---

## 4. Emergency Counter Close

### Trigger
Force-close a counter when normal close is impossible.

### Entry Point
- `POST /counters/{counter}/emergency` (web)
- `POST /api/v1/counters/{id}/emergency-close` (API)

### State Flow

```
Open
  │
  ▼
Enter reason
  │
  ▼
Check cooldown (not recently emergency-closed)
  │
  ▼
Check session age (not too new)
  │
  ▼
Force close → Create EmergencyClosure record
  │
  ▼
Notify managers
  │
  ▼
Manager acknowledges → Variance review
```

### Restrictions
- **Cooldown**: Cannot re-emergency-close within cooldown period.
- **Session age**: Cannot emergency-close sessions younger than minimum age.

### After Emergency Close
A manager must acknowledge the closure and verify the variance at the earliest opportunity.