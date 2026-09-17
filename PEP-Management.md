# PEP Management

Politically Exposed Person detection, approval workflow, and cessation review.

---

## What Is a PEP?

A Politically Exposed Person is someone who has been entrusted with a prominent public positions. PEPs present higher risks for potential corruption and money laundering.

### PEP Categories

| Category | Description |
|----------|-------------|
| Domestic PEP | Malaysian public official |
| Foreign PEP | Foreign public official |
| International Organization | International org official |
| Family Member | Immediate family of a PEP |
| Close Associate | Known close associate of a PEP |

---

## PEP Detection

PEPs are detected during:
1. **Customer onboarding** — Initial screening against PEP database.
2. **Customer update** — Re-screening when customer info changes.
3. **Ongoing monitoring** — Periodic rescreening.

Detection is performed by `CustomerScreeningService`.

---

## PEP Approval Workflow

```
[PEP Detected]
  │
  ▼
PepApprovalRequest created (Pending)
  │
  ▼
Compliance Officer Reviews
  │
  ├── Approve → Customer can transact (PEP flag visible)
  │
  └── Reject → Customer blocked
```

### Step-by-Step

1. **Detection** — System identifies customer as PEP during screening.
2. **Request created** — `PepApprovalRequest` created with:
   - Customer details.
   - PEP type and category.
   - Source of identification.
3. **Compliance review** — Compliance officer:
   - Verifies PEP status.
   - Assesses risk level.
   - Determines if customer is acceptable.
4. **Decision**:
   - Approve — Customer can transact with PEP flag.
   - Reject — Customer blocked.

---

## PEP Approval Request Fields

| Field | Purpose |
|-------|---------|
| Customer | The PEP customer |
| PEP Type | Category of PEP |
| Status | Pending/Approved/Rejected |
| Approved By | Compliance officer who approved |
| Approved At | Timestamp of approval |
| Notes | Decision rationale |

---

## PEP and Transaction Limits

PEP customers may have:
- Lower auto-approve thresholds.
- Enhanced monitoring.
- Required EDD for large transactions.
- Periodic re-review.

---

## PEP Cessation Review

`PepCessationReviewCommand` runs periodically to review PEPs who may no longer hold their public position.

### Process

1. Identify PEPs whose position may have ended.
2. Flag for compliance review.
3. Compliance officer verifies current status.
4. Update PEP status if no longer applicable.

---

## PEP and Risk Scoring

PEP status affects risk scoring:
- PEP customers receive higher risk scores.
- PEP status may trigger Enhanced CDD.
- Related party ownership is considered.
