# Compliance and AML

BNM AML/CFT compliance is enforced throughout the transaction pipeline — see [[Transaction Lifecycle]] for how holds and approvals interact.

## Customer Due Diligence (CDD)

`CddLevel` enum, per pd-00.md 14C.12. `CddLevel::determine()` accepts `RiskRating|string`:

| Level | Trigger |
|-------|---------|
| **Simplified** | Transaction < RM 3,000 |
| **Specific** | RM 3,000 – 9,999 |
| **Standard** | ≥ RM 10,000 (full documentation per 14C.12.2) |
| **Enhanced** | Risk-based: PEP, sanction match, High-risk customer, or large transaction ≥ RM 50,000 (per 14C.13) |

`ComplianceService` runs CDD determination at creation. Enhanced-CDD transactions get deferred journal entries via `ReconcileDeferredAccountingJob` (daily 21:00).

## Sanctions Pipeline

- **Lists:** OFAC / UN / EU sanctions with full CRUD, address fields, and list-source tracking (`SanctionListController`, `sanctions:import`/`update`/`status`/`prune` commands)
- **Screening:** `ScreeningController` — `POST /api/v1/screening/customer/{customer}`, `…/history`, `…/status`, `POST /api/v1/screening/batch` (compliance role)
- **Auto-rescreening:** `TriggerSanctionsRescreening` listener fires on `CustomerRecordUpdated` and `SanctionsListUpdated`; `SanctionsRescreeningMonitor` rescreens all customers monthly/weekly
- Customer ID numbers are **HMAC-SHA256 blind-indexed** for PII protection

## Automated Monitors (background jobs)

| Monitor | Purpose |
|---------|---------|
| `VelocityMonitor` | Velocity/structuring patterns (7-day lookback, RM 50k alert / RM 45k warning) |
| `StructuringMonitor` | Sub-threshold aggregation: ≥ 3 txns under RM 3,000 within 1 h, 7-day lookback |
| `SanctionsRescreeningMonitor` | Periodic rescreening of all customers |
| `CustomerLocationAnomalyMonitor` | Geographic anomaly detection |
| `CurrencyFlowMonitor` | Round-trip / flow-pattern analysis (RM 5,000, 7-day lookback) |
| `CounterfeitAlertMonitor` | Counterfeit currency detection |

Run manually: `php artisan monitor:check`; status via `php artisan monitor:status`.

## Alerts, Findings, Cases

- `AlertTriageService` triages/assigns alerts by severity (critical RM 50k / high RM 30k / medium RM 10k) with SLAs (4h/8h/24h/72h)
- Findings API: `GET /api/v1/compliance/findings`, `…/stats`, `…/{id}`, `POST …/{id}/dismiss`
- Alerts API: `GET /api/v1/compliance/alerts`, `…/summary`, `…/overdue`, bulk assign/resolve, auto-assign
- Cases (`CaseManagementService`): `GET/POST /api/v1/compliance/cases`, `PATCH …/{id}`, `…/notes`, `…/close`, `…/escalate`, `…/timeline`

## Risk Scoring

`CustomerRiskScoringService` computes 0–100 scores with **lock/unlock** capability (prevents recalculation drift during reviews). API under `/api/v1/risk` (compliance role): portfolio, per-customer show/history, `recalculate`, `lock`, `unlock`.

## EDD & PEP

- `EddService` drives Enhanced Due Diligence: `GET /api/v1/compliance/edd`, `…/templates`, `POST …/{id}/questionnaire`, `…/approve`, `…/reject`
- PEP sign-off is compliance-only; `customers:pep-cessation-review` runs monthly
- KYC expiry: `kyc-expire` daily; `edd-expire` daily 01:30

## STR Filing

Suspicious Transaction Reports at ≥ RM 50,000 (`THRESHOLD_STR`), submitted via background jobs. STR endpoints are strictly rate-limited (3/min).

## Related Parties

`CustomerRelationAdded/Removed` events propagate related-party risk; `RelatedPartyOwnershipConcern` raises ownership-structure alerts.
