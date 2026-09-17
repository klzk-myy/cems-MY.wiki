# Compliance Reports

Regulatory reporting for Bank Negara Malaysia and internal compliance reporting.

---

## Regulatory Reports

### BNM Reports

| Report | Description | Frequency |
|--------|-------------|-----------|
| STR | Suspicious Transaction Report | As needed |
| LTR | Large Transaction Report | As needed |
| MSB-2 | Money Services Business report | Periodic |
| CTR | Currency Transaction Report | As needed |

---

## Report Scheduling

Reports are scheduled via `ReportSchedulingService`:

| Schedule | Frequency | Command |
|----------|-----------|---------|
| Trial Balance | Weekly (Sun 01:00) | `report:trial-balance` |
| Revaluation | Monthly (last day 23:59) | `revaluation:run` |
| Month-End | Monthly (1st 01:00) | `accounting:month-end` |
| EOD Reconciliation | Daily (20:00) | `report:eod` |
| STR Export | As needed | Manual |

---

## Compliance Reporting Service

`ComplianceReportingService` generates:

- Compliance dashboards.
- Alert summaries.
- Case status reports.
- Sanctions exposure reports.
- PEP registers.

---

## Risk Dashboard

Navigate to **Compliance** → **Risk Dashboard** for:

| View | What It Shows |
|------|---------------|
| Risk Score Distribution | Histogram of customer risk levels |
| High Risk Customers | List of high-risk customers |
| PEP Register | All PEP customers |
| Sanctions Exposure | Current sanctions matches |
| Trends | Risk score trends over time |

---

## Alert Reports

| Report | Description |
|--------|-------------|
| Open Alerts | All unresolved alerts by priority |
| Alert History | Resolved alerts with resolution notes |
| Alert SLA | Alerts approaching or exceeding SLA |
| Alert by Type | Breakdown of alerts by type |

---

## Case Reports

| Report | Description |
|--------|-------------|
| Open Cases | All open investigations |
| Case Status | Cases by status and priority |
| Case Resolution | Cases closed in period |
| Case SLA | Cases approaching SLA |

---

## Sanctions Reports

| Report | Description |
|--------|-------------|
| Screening Results | Summary of screening outcomes |
| New Matches | Customers newly matching sanctions |
| List Status | Status of all sanctions lists |
| Rescreening Results | Outcome of rescreening runs |

---

## Export Formats

Reports can be exported in:
- **PDF** — For printing and filing.
- **CSV** — For data analysis.
- **Excel** — For further processing.

---

## Automated Report Delivery

Reports can be scheduled for automatic delivery:
1. Navigate to **Reports** → **Schedules**.
2. Create a new schedule.
3. Select the report type.
4. Set the frequency (daily, weekly, monthly).
5. Add recipients.
6. Save.

Reports are generated automatically and sent to recipients.
