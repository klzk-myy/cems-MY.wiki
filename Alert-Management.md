# Alert Management

Alert generation, triage workflow, and bulk operations.

---

## Alert Generation

Alerts are generated from multiple sources:

| Source | When |
|--------|------|
| Monitor finding | A compliance monitor detects a pattern |
| AML rule trigger | A configured AML rule fires |
| Manual creation | Compliance officer creates manually |
| Threshold breach | Transaction or customer exceeds threshold |

---

## Alert Types

| Type | Source | Description |
|------|--------|-------------|
| Structuring | StructuringMonitor | Multiple small transactions |
| Large Transaction | Transaction check | Amount exceeds threshold |
| Velocity | VelocityMonitor | High transaction frequency |
| Sanctions Match | SanctionsRescreeningMonitor | Customer matches sanctions list |
| PEP | Customer screening | Customer is a PEP |
| High Risk Country | Geographic risk | Customer from high-risk jurisdiction |
| Currency Flow Anomaly | CurrencyFlowMonitor | Unusual currency movement |
| Counterfeit | CounterfeitAlertMonitor | Suspected counterfeit |
| Related Party | Ownership concern | Related party ownership detected |

---

## Alert Workflow

```
[Created by System]
  │
  ▼
Open (unassigned)
  │
  ▼
Compliance officer assigns to self
  │
  ▼
Assigned → Investigating
  │
  ├── Resolved (non-suspicious)
  │
  └── Escalated → Case Created
```

---

## Alert Triage

### For Compliance Officers

1. Navigate to **Compliance** → **Alerts**.
2. View open alerts sorted by priority.
3. Click on an alert to see details:
   - Alert type and priority.
   - Related customer and transactions.
   - Screening results (if applicable).
4. **Assign** the alert to yourself.
5. Investigate the related transactions and customer.
6. **Resolve** (mark as non-suspicious) or **Escalate** (create a case).

### Alert Details

Each alert shows:
- Alert type and priority.
- Customer name and risk rating.
- Related transactions (linked).
- Screening results (if applicable).
- Risk score and factors.
- Creation date and source.

---

## Bulk Operations

### Bulk Assign
1. Select multiple alerts.
2. Click **Bulk Assign**.
3. Choose an assignee.

### Bulk Resolve
1. Select multiple resolved alerts.
2. Click **Bulk Resolve**.
3. Add a resolution note.

---

## Alert Priorities

| Priority | Meaning | SLA |
|----------|---------|-----|
| Low | Routine review | 5 business days |
| Medium | Standard investigation | 3 business days |
| High | Priority investigation | 1 business day |
| Critical | Immediate attention | 4 hours |

---

## Alert Escalation

When an alert is escalated:
1. A `ComplianceCase` is created.
2. The alert is linked to the case.
3. The case is assigned to the escalating officer.
4. Investigation continues within the case context.
