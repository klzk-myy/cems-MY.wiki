# STR Filing

Suspicious Transaction Report lifecycle and submission to BNM.

---

## What Is an STR?

A Suspicious Transaction Report is filed with Bank Negara Malaysia (BNM) when a compliance officer determines that a transaction or pattern of transactions is suspicious.

---

## When to File an STR

File an STR when you detect:

| Indicator | Description |
|-----------|-------------|
| Suspicious pattern | Unusual transaction pattern |
| Structuring | Multiple transactions to avoid thresholds |
| Unexplained wealth | Source of funds cannot be explained |
| Sanctions match | Customer matches sanctions list |
| Money laundering indicators | Known ML patterns |
| Terrorist financing | Suspected TF activity |

---

## STR Workflow

```
[STR Created (Draft)]
  │
  ▼
Compliance officer completes report
  │
  ▼
Submit to BNM
  │
  ├── Acknowledged → BNM accepted
  │
  └── Rejected → BNM rejected (requires amendment)
```

---

## STR Lifecycle

### 1. Draft

1. Navigate to **Compliance** → **STR** → **New STR**.
2. Select the customer.
3. Link related transactions.
4. Enter the suspicious activity description.
5. Upload supporting documents.
6. Save as draft.

### 2. Submission

1. Review the draft STR.
2. Click **Submit**.
3. `StrReportService::submit()` sends the report to BNM.
4. Status changes to **Submitted**.
5. Audit trail records the submission.

### 3. BNM Response

- **Acknowledged** — BNM accepted the report.
- **Rejected** — BNM rejected. Amend and resubmit.

---

## STR Fields

| Field | Purpose |
|-------|---------|
| Customer | The suspicious customer |
| Related Transactions | Linked transactions |
| Suspicious Activity | Description of suspicion |
| Amount Involved | Total suspicious amount |
| Detection Date | When the suspicion was identified |
| Submission Date | When filed with BNM |
| Status | Draft/Submitted/Acknowledged/Rejected |

---

## STR Statuses

| Status | Meaning |
|--------|---------|
| Draft | Being prepared |
| Submitted | Filed with BNM |
| Acknowledged | BNM accepted |
| Rejected | BNM rejected |

---

## Record Keeping

All STRs are retained for the regulatory minimum period (typically 6+ years) and are fully audit-trailed:
- Who created the STR.
- When it was submitted.
- BNM response.
- Any amendments.

---

## STR and Compliance Cases

STRs are typically linked to compliance cases:
1. Investigation identifies suspicious activity.
2. Case is created.
3. STR is filed from within the case.
4. STR reference is recorded in case notes.

---

## Large Transaction Reports

In addition to STRs, large transactions (>= RM 50,000) may require separate reporting to BNM. These are generated automatically by the reporting system.
