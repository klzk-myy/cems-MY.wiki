# Enhanced Due Diligence (EDD)

EDD workflow, templates, reviews, and risk levels.

---

## When EDD Is Triggered

Enhanced Due Diligence is required when:

| Trigger | Description |
|---------|-------------|
| Large Transaction | Transaction >= RM 50,000 |
| High Risk Customer | Customer risk rating is High |
| PEP | Customer is a Politically Exposed Person |
| High Risk Country | Customer from high-risk jurisdiction |
| Unusual Pattern | Transaction pattern is anomalous |
| Compliance Officer | Manual EDD request |

---

## EDD Workflow

```
[EDD Triggered]
  │
  ▼
Create EnhancedDiligenceRecord
  │
  ▼
Select EDD Template
  │
  ▼
Compliance Officer Completes Review
  │
  ├── Approve → Customer can transact (with enhanced monitoring)
  │
  └── Reject → Customer blocked
```

---

## EDD Templates

Templates define the review checklist based on trigger type.

| Template | Type | Use When |
|----------|------|----------|
| Large Transaction | Large_Transaction | Amount >= RM 50,000 |
| High Risk Industry | High_Risk_Industry | Customer in high-risk industry |
| PEP | PEP | Customer is a PEP |
| High Risk Country | High_Risk_Country | Customer from high-risk country |
| Complex Structure | Complex_Structure | Complex ownership structure |
| Unusual Pattern | Unusual_Pattern | Anomalous transaction pattern |

---

## EDD Risk Levels

| Level | Meaning |
|-------|---------|
| Low | Minimal additional risk |
| Medium | Moderate additional risk |
| High | Significant additional risk |
| Critical | Severe additional risk |

---

## EDD Review Process

### Step-by-Step

1. **Create EDD record** — Triggered automatically or manually.
2. **Select template** — Based on trigger type.
3. **Complete checklist** — Answer all required questions:
   - Source of funds.
   - Source of wealth.
   - Purpose of transaction.
   - Business justification.
   - Employment verification.
4. **Upload supporting documents** — Evidence for decisions.
5. **Assign risk level** — Based on findings.
6. **Make decision**:
   - Approve — Customer can transact with enhanced monitoring.
   - Reject — Customer blocked.
   - Escalate — To higher authority.

---

## EDD Record Fields

| Field | Purpose |
|-------|---------|
| Customer | The customer under review |
| Trigger | What triggered the EDD |
| Template | The EDD template used |
| Status | Current status |
| Risk Level | Assessed risk level |
| Source of Funds | Where the money comes from |
| Source of Wealth | How the wealth was acquired |
| Purpose | Why the transaction is happening |
| Decision | Approve/Reject/Escalate |
| Reviewed By | Compliance officer |

---

## EDD Statuses

| Status | Meaning |
|--------|---------|
| Incomplete | Not yet started |
| In Progress | Under review |
| Complete | Review complete |
| Approved | Customer approved |
| Rejected | Customer rejected |

---

## Relationship to Compliance Cases

EDD reviews can be linked to compliance cases:
1. A case is created for the investigation.
2. The EDD record is linked to the case.
3. The case contains all related alerts and transactions.
4. The EDD decision is recorded in the case notes.
