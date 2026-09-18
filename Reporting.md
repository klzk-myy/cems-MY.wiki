# Reporting

## Web Accounting Reports

All accounting report pages (`/accounting/*` — trial balance, profit & loss, balance sheet, general ledger, ledger-by-account, cash flow, ratios) are **branch-scoped**:

- **Branch users** see their own branch pinned — a forged `?branch_id=` is ignored.
- **Cross-branch users** (`canManageAllBranches`: admin, accountant) get a **branch selector** defaulting to "All branches" (consolidated), plus per-branch views.
- Journal entries are tagged with `branch_id`; consolidated reports aggregate across branches.

## BNM Regulatory Reports

| Report | Frequency | Command | Description |
|--------|-----------|---------|-------------|
| MSB2 | Daily | `report:msb2 --date=YYYY-MM-DD` | Daily transaction summary (scheduled 00:05) |
| LMCA | Monthly | `report:lmca --month=YYYY-MM` | Monthly Large Cash Aggregate (1st, 00:30) |
| QLVR | Quarterly | `report:qlvr --quarter=YYYY-Qn` | Large Value Transactions (1st of Jan/Apr/Jul/Oct) |
| EOD | Daily | `report:eod --date=YYYY-MM-DD` | End-of-day reconciliation (20:00) |

Additional reports:

```bash
php artisan report:trial-balance --date=YYYY-MM-DD   # trial balance (Sun 01:00)
php artisan report:position-limit                    # daily position-limit utilization (06:00)
php artisan reports:archive --days=90                # archive old reports (yearly Jan 1)
php artisan reports:cleanup                          # report file cleanup (monthly)
```

## Report API (manager+)

| Endpoint | Purpose |
|----------|---------|
| `POST /api/v1/reports/msb2` | Generate MSB2 |
| `POST /api/v1/reports/msb2/status` | Update MSB2 status |
| `POST /api/v1/reports/lmca/status` | Update LMCA status |
| `GET /api/v1/reports/download/{filename}` | Download generated report |

## Compliance Dashboards

- `GET /api/v1/compliance/dashboard` — KPIs
- `GET /api/v1/compliance/calendar` — compliance calendar
- `GET /api/v1/compliance/case-aging` — case aging
- `GET /api/v1/compliance/audit-trail` (+ `/export`) — audit trail views
- `GET /api/v1/compliance/reports/auto` — auto-generated report list

## Generation Notes

- Reports run through the scheduler and queue (`$schedule->job(...)`) — see [[Artisan Commands]]
- `ReportGenerated` event → `ReportGeneratedListener` handles lifecycle/notifications
- PDF via DomPDF; Excel exports via Maatwebsite Excel; QR via simple-qrcode
- Export endpoints are rate-limited (5/min; bulk export 1/5min) — see [[Security]]
