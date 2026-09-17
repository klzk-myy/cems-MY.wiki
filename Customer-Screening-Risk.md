# Customer Screening & Risk

Customer onboarding, KYC verification, sanctions screening, PEP detection, and risk scoring.

---

## Customer Onboarding Flow

```
[New Customer]
  │
  ▼
Teller enters customer details
  │
  ▼
Upload documents (MyKad/passport, proof of address)
  │
  ▼
System screens customer:
  - Sanctions lists (UN, OFAC, Malyst)
  - PEP database
  - Adverse media
  │
  ├── Sanctions match → Blocked (compliance must investigate)
  │
  ├── PEP detected → PEP approval required
  │
  └── Clear → Pending verification
        │
        ├── Compliance verifies → Verified
        │
        └── Compliance rejects → Rejected
```

### Step-by-Step

1. **Create customer** — Teller enters name, ID type/number, nationality, date of birth.
2. **Upload documents** — Scan identification and proof of address.
3. **System screening** — `CustomerScreeningService::screenCustomer()` runs:
   - Sanctions screening against all active lists.
   - PEP identification.
   - Adverse media search.
4. **Compliance review** — Compliance officer verifies documents and screening results.
5. **Verify or Reject** — Customer status updated.

---

## KYC Verification

### Customer KYC Statuses

| Status | Meaning |
|--------|---------|
| Pending | New customer, KYC not verified |
| Verified | KYC complete, can transact |
| Rejected | KYC failed, blocked |
| Expired | Documents expired, needs renewal |

### Document Types

| Type | Description |
|------|-------------|
| MyKad | Malaysian identity card |
| Passport | International passport |
| Proof of Address | Utility bill, bank statement |
| Business Registration | Corporate customers only |

### KYC Document Expiry

`KycDocumentExpiryService` tracks document expiry and:
- Sends reminders before expiry.
- Flags expired documents.
- Blocks transactions for expired KYC.

---

## Sanctions Screening

### Initial Screening

Performed when a customer is created or updated:
1. `CustomerScreeningService::screenCustomer()` is called.
2. Name matching against all active sanctions lists.
3. Fuzzy matching handles name variations.
4. Results stored in `ScreeningResult`.

### Ongoing Rescreening

`SanctionsRescreeningMonitor` runs weekly:
- Re-screens all active customers against updated lists.
- Newly matching customers generate alerts.
- `TriggerSanctionsRescreening` listener re-screens on KYC updates.

### Screening Result Types

| Result | Meaning |
|--------|---------|
| Clear | No match found |
| False Positive | Name matches but person is different |
| True Match | Confirmed match — customer blocked |

---

## PEP Management

### PEP Types

| Type | Description |
|------|-------------|
| Domestic PEP | Malaysian politically exposed person |
| Foreign PEP | Foreign politically exposed person |
| International Organization | International org PEP |
| Family Member | Family member of a PEP |
| Close Associate | Close associate of a PEP |

### PEP Approval Workflow

```
[PEP Detected]
  │
  ▼
PepApprovalRequest created (Pending)
  │
  ├── Compliance rejects → Rejected (cannot transact)
  │
  └── Compliance approves → Approved
        │
        └── Customer can transact (PEP flag visible)
```

### PEP Cessation Review

`PepCessationReviewCommand` periodically reviews PEPs who may no longer hold their position.

---

## Risk Scoring Engine

`CustomerRiskScoringService` calculates risk scores based on multiple factors.

### Risk Factors

| Factor | Service | Description |
|--------|---------|-------------|
| Amount | `AmountRiskService` | Transaction size patterns |
| Geographic | `GeographicRiskService` | Customer location risk |
| Velocity | `VelocityRiskService` | Transaction frequency |
| Historical | `HistoricalRiskAnalysisService` | Past patterns |
| Related Party | Ownership patterns | Related party concerns |
| PEP | `PepAssessmentService` | PEP status |

### Risk Score Calculation

1. Each factor produces a sub-score.
2. Sub-scores are weighted and combined.
3. Result mapped to a `RiskRating` (Low, Standard, High).
4. `RiskScoreSnapshot` created for historical tracking.

### Risk Score Write-Back

`RiskScoreWriteBackService` ensures the customer record always reflects the latest computed score. The score and the profile are updated atomically.

---

## CDD Level Determination

`CddLevelDeterminationService` assigns CDD levels per BNM regulations.

| Level | Criteria |
|-------|----------|
| Simplified | Low amount + low-risk customer |
| Standard | Default for most customers |
| Enhanced | High amount, PEP, high-risk country, or high-risk customer |

### CDD and Transaction Limits

| CDD Level | Monitoring Intensity |
|-----------|---------------------|
| Simplified | Reduced |
| Standard | Normal |
| Enhanced | Heightened |

---

## Customer Risk Profiles

`CustomerRiskProfile` stores:
- Current risk rating.
- CDD level.
- Risk factors and scores.
- Last assessment date.
- Next review date.

### Risk Profile Updates

Risk profiles are updated when:
- A new transaction is created.
- Customer information changes.
- Scheduled reassessment runs.
- Compliance officer manually triggers review.
