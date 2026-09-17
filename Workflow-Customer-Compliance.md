# Customer & Compliance Workflows

Workflows for customer onboarding, KYC, PEP approval, and compliance alert triage.

---

## 1. Customer Onboarding / KYC

### Trigger
A new customer walks in or a teller registers them.

### State Flow

```
[New Customer Created]
  │
  ▼
Upload documents
  │
  ▼
System screens (sanctions, PEP)
  │
  ├── Sanctions match → Blocked (compliance must investigate)
  │
  └── Clear → Pending verification
        │
        ├── Compliance verifies → Verified
        │
        └── Compliance rejects → Rejected
```

### Step-by-Step

1. **Create customer** — Teller enters name, ID type, ID number, nationality, date of birth.
2. **Upload documents** — Scan MyKad/passport, proof of address.
3. **System screens** — Automatic sanctions and PEP screening.
4. **Compliance review** — Compliance officer verifies documents match.
5. **Verify or Reject**:
   - Verified → Customer can transact.
   - Rejected → Customer blocked, must provide additional documentation.

### Required Documents

| Customer Type | Required |
|---------------|----------|
| Individual | MyKad or passport, proof of address |
| Corporate | Certificate of incorporation, board resolution, director IDs |

---

## 2. PEP Approval

### Trigger
System detects a customer is a Politically Exposed Person during onboarding or update.

### State Flow

```
[PEP Detected]
  │
  ▼
PepApprovalRequest created (status=Pending)
  │
  ├── Compliance rejects → Rejected (customer cannot transact)
  │
  └── Compliance approves → Approved
        │
        └── Customer can transact (with PEP flag visible)
```

### Step-by-Step

1. **Detection** — System identifies customer as PEP during screening or update.
2. **Request created** — `PepApprovalRequest` with customer details and PEP type.
3. **Compliance review** — Compliance officer assesses:
   - Is the customer truly a PEP?
   - Is the PEP acceptable risk?
   - Are enhanced due diligence measures in place?
4. **Decision**:
   - Approve → Customer can transact with PEP flag.
   - Reject → Customer blocked from transacting.

### Important
PEP customers require ongoing enhanced due diligence. Their transactions may be subject to additional scrutiny and lower auto-approve thresholds.

---

## 3. Compliance Alert Triage

### Trigger
System generates an alert based on monitoring rules.

### Entry Point
- `GET /compliance/alerts` (list)
- `POST /compliance/alerts/{id}/assign`
- `POST /compliance/alerts/{id}/resolve`

### State Flow

```
[Alert Created by System]
  │
  ▼
Open
  │
  ▼
Compliance assigns to self → Assigned
  │
  ├── Investigation → Resolved
  │
  └── Escalation → Case created
```

### Step-by-Step

1. **Alert generated** — `MonitoringEngine` detects unusual activity:
   - Structuring (multiple small transactions)
   - High-risk country involvement
   - Unusual volume for customer
   - Threshold breach
2. **View alerts** — Compliance officer sees prioritized list.
3. **Assign** — Claim an alert for investigation.
4. **Investigate**:
   - Review related transactions.
   - Review customer profile.
   - Check if activity is genuinely suspicious.
5. **Resolve** — Mark as resolved with notes.
6. **Escalate** — Create a case for complex investigations.

### Bulk Operations
- Select multiple alerts → Bulk assign.
- Select resolved alerts → Bulk resolve.

---

## 4. Flagged Transaction Review

### Trigger
Transaction flagged for compliance hold.

### State Flow

```
[Transaction with Hold]
  │
  ▼
Compliance reviews hold reason
  │
  ├── Clears hold → Transaction can be approved
  │
  └── Upholds hold → Transaction rejected
```

### Hold Reasons

| Reason | Description |
|--------|-------------|
| High amount | Exceeds reporting threshold |
| PEP | Customer is a politically exposed person |
| Sanctions | Potential sanctions list match |
| Structuring | Multiple transactions to avoid reporting |
| High risk country | Customer from high-risk jurisdiction |
| CDD review | Customer due diligence requires review |

### Step-by-Step

1. **Navigate** to the flagged transaction.
2. **Review** the hold reason, customer profile, and transaction details.
3. **Clear hold** — `POST /transactions/{id}/clear-hold` — sets `compliance_cleared_by/at`.
4. **Normal approval** — After clearing, the transaction still goes through normal approval.