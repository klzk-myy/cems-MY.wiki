# Compliance Overview

Comprehensive guide to the CEMS-MY compliance system — services, monitors, flags, and workflows.

---

## Compliance Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        COMPLIANCE SYSTEM                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐  │
│  │    Screening     │    │   Monitoring     │    │   Case Mgmt     │  │
│  │                  │    │                  │    │                  │  │
│  │ CustomerScreen   │    │ MonitoringEngine │    │ CaseManagement  │  │
│  │ RiskScoring      │    │ Monitors:        │    │ Service         │  │
│  │ CddLevel         │    │  - Velocity      │    │                 │  │
│  │ PepApproval      │    │  - Structuring   │    │ EddService      │  │
│  │ SanctionsImport  │    │  - CurrencyFlow  │    │ StrReportService│  │
│  │ KycDocument      │    │  - Location      │    │                 │  │
│  │                  │    │  - Counterfeit   │    │                 │  │
│  │                  │    │  - Sanctions     │    │                 │  │
│  └──────────────────┘    └──────────────────┘    └──────────────────┘  │
│                                                                         │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐  │
│  │     Alerts       │    │   Reporting      │    │   Sanctions     │  │
│  │                  │    │                  │    │                 │  │
│  │ AlertTriage      │    │ ComplianceReport │    │ SanctionsImport │  │
│  │ Service          │    │ Service          │    │ SanctionsDownload│  │
│  │                  │    │                  │    │ SanctionsSync   │  │
│  │                  │    │ StrReportService │    │ AdverseMedia    │  │
│  └──────────────────┘    └──────────────────┘    └──────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Core Services

| Service | Location | Purpose |
|---------|----------|---------|
| `ComplianceService` | `app/Services/Compliance/` | CDD level determination, transaction validation |
| `MonitoringEngine` | `app/Services/Compliance/` | Runs all compliance monitors |
| `CustomerScreeningService` | `app/Services/` | Sanctions and PEP screening |
| `CustomerRiskScoringService` | `app/Services/Compliance/` | Risk score calculation |
| `RiskCalculationService` | `app/Services/Compliance/` | Risk factor computation |
| `AlertTriageService` | `app/Services/Compliance/` | Alert assignment and resolution |
| `CaseManagementService` | `app/Services/Compliance/` | Case lifecycle management |
| `EddService` | `app/Services/Compliance/` | Enhanced Due Diligence workflow |
| `StrReportService` | `app/Services/Compliance/` | STR filing |
| `PepApprovalService` | `app/Services/Compliance/` | PEP approval decisions |
| `CddLevelDeterminationService` | `app/Services/Compliance/` | CDD level calculation |
| `SanctionsImportService` | `app/Services/Compliance/` | Sanctions list import |
| `KycDocumentExpiryService` | `app/Services/Compliance/` | KYC document lifecycle |
| `RoundTripDetector` | `app/Services/Compliance/` | Round-trip transaction detection |
| `TransactionMonitoringService` | `app/Services/Transaction/` | Transaction-level monitoring |

---

## Monitoring Engine

The `MonitoringEngine` runs all registered monitors. Each monitor checks for specific patterns and generates findings.

### Registered Monitors

| Monitor | Class | What It Detects |
|---------|-------|-----------------|
| Velocity | `VelocityMonitor` | High transaction frequency for a customer |
| Structuring | `StructuringMonitor` | Multiple small transactions to avoid thresholds |
| Currency Flow | `CurrencyFlowMonitor` | Unusual currency flow patterns |
| Location Anomaly | `CustomerLocationAnomalyMonitor` | Transactions from unexpected locations |
| Counterfeit | `CounterfeitAlertMonitor` | Counterfeit currency indicators |
| Sanctions Rescreen | `SanctionsRescreeningMonitor` | Customers newly matching sanctions lists |

### Monitor Execution
- Monitors run on transaction creation and on scheduled jobs.
- Each monitor returns a `ComplianceFinding` if a pattern is detected.
- Findings generate `Alert` records for compliance officers to triage.

---

## Flag Types

Flags are raised on transactions that require compliance review.

| Flag Type | Enum Value | Description |
|-----------|------------|-------------|
| Large Amount | `Large_Amount` | Transaction exceeds reporting threshold |
| PEP | `PEP` | Customer is a Politically Exposed Person |
| Sanctions | `Sanctions` | Potential sanctions list match |
| Structuring | `Structuring` | Multiple transactions to avoid thresholds |
| Velocity | `Velocity` | High frequency of transactions |
| High Risk Country | `High_Risk_Country` | Customer from high-risk jurisdiction |
| Unusual Pattern | `Unusual_Transaction_Pattern` | Anomalous transaction pattern |
| Counterfeit | `Counterfeit_Currency` | Suspected counterfeit currency |
| Round Trip | `Round_Trip` | Buy-sell-buy-sell pattern |
| Related Party | `Related_Party_Ownership` | Ownership concern detected |

### Flag Statuses

| Status | Meaning |
|--------|---------|
| Open | Newly created, not yet investigated |
| Investigating | Assigned to a compliance officer |
| Cleared | Determined to be non-suspicious |
| Confirmed | Confirmed suspicious — leads to STR |

---

## Finding Types and Severity

| Type | Description |
|------|-------------|
| Structuring | Transaction structuring detected |
| Velocity | Abnormal transaction velocity |
| Large Amount | Amount exceeds threshold |
| Sanctions Match | Customer matches sanctions list |
| PEP | Politically Exposed Person |
| High Risk Country | High-risk geographic jurisdiction |
| Round Trip | Round-trip transaction pattern |
| Currency Flow Anomaly | Unusual currency movement |
| Counterfeit Currency | Suspected counterfeit |
| Related Party Ownership | Related party concern |

### Severity Levels

| Level | Meaning |
|-------|---------|
| Low | Minor issue, routine review |
| Medium | Moderate concern, requires investigation |
| High | Serious concern, priority review |
| Critical | Immediate action required |

---

## Alert Priorities

| Priority | Meaning |
|----------|---------|
| Low | Routine review |
| Medium | Standard investigation |
| High | Priority investigation |
| Critical | Immediate attention |

---

## Compliance Cases

### Case Types

| Type | Description |
|------|-------------|
| Investigation | General investigation |
| EDD | Enhanced Due Diligence |
| STR | Suspicious Transaction Report |
| PEP | PEP review |
| Sanctions | Sanctions investigation |

### Case Statuses

| Status | Meaning |
|--------|---------|
| Open | Newly created |
| In Progress | Under investigation |
| Resolved | Investigation complete |
| Escalated | Escalated to higher authority |
| Closed | Case closed |

---

## CDD Levels

| Level | Meaning | Trigger |
|-------|---------|---------|
| Simplified | Low risk | Low amount + low-risk customer |
| Standard | Normal risk | Default level |
| Enhanced | High risk | High amount, PEP, high-risk country, or high-risk customer |

---

## Risk Ratings

| Rating | Meaning |
|--------|---------|
| Low | Minimal risk |
| Standard | Normal risk |
| High | Elevated risk — enhanced monitoring |

---

## Permission Matrix

| Operation | Compliance Officer | Admin |
|-----------|:-----------------:|:-----:|
| View compliance dashboard | ✅ | ✅ |
| View alerts | ✅ | ✅ |
| Assign alerts | ✅ | ✅ |
| Resolve alerts | ✅ | ✅ |
| View flagged transactions | ✅ | ✅ |
| Clear transaction holds | ✅ | ✅ |
| Approve PEP | ✅ | ✅ |
| Create cases | ✅ | ✅ |
| File STRs | ✅ | ✅ |
| Manage sanctions lists | ❌ | ✅ |

---

## Related Pages

- [[Customer Screening Risk]] — KYC, sanctions, PEP, risk scoring
- [[Transaction Monitoring]] — Real-time checks and flag generation
- [[Alert Management]] — Alert triage and resolution
- [[Case Management]] — Investigation lifecycle
- [[Enhanced Due Diligence]] — EDD workflow
- [[PEP Management]] — PEP detection and approval
- [[Sanctions Management]] — List import and screening
- [[STR Filing]] — Suspicious Transaction Reports
- [[Compliance Reports]] — Regulatory reporting