# API Reference (v1)

Base path: `/api/v1`. Authentication: `auth:sanctum` (token). The whole authenticated group runs under `branch.scope` (branch mismatch rejection) — see [[Architecture]]. Sensitive mutations require `mfa.verified`.

## Auth & MFA

| Endpoint | Notes |
|----------|-------|
| `GET /user` | Current user |
| `POST /mfa/enroll` · `…/verify` · `…/recovery-codes/regenerate` · `…/disable` | `throttle:sensitive` |

## Transactions

| Endpoint | Notes |
|----------|-------|
| `GET /transactions` · `POST /transactions` · `GET /transactions/{t}` · `GET /transactions/{t}/receipt` | Create is `mfa.verified`, `throttle:10,1` |
| `POST /transactions/{t}/approve` · `…/reject` · `…/clear-hold` · `…/confirm` | Approval: compliance/admin — see [[Transaction Lifecycle]] |
| `POST /transactions/{t}/request-cancellation` · `…/approve-cancellation` · `…/reject-cancellation` | Segregation of duties |
| `POST /wizard/transactions/step1·step2·step3` · `GET /wizard/transactions/{sessionId}/status` · `DELETE /wizard/transactions/{sessionId}` | Teller wizard (`role:teller`, 30/min) |

## Customers & KYC

| Endpoint | Notes |
|----------|-------|
| `GET /customers` · `POST /customers` · `GET /customers/{c}` · `PUT /customers/{c}` · `DELETE /customers/{c}` | |
| `GET /customers/search` | Search for transaction |
| `GET /customers/{c}/history` | Transaction history |
| `POST /customers/{c}/kyc` | Upload KYC document |

## Rates

See [[Rate Management]] for semantics.

`GET /rates` · `GET /rates/summary` · `GET /rates/dates` · `GET /rates/history/{ccy}` · `GET /rates/check` · `GET /rates/{ccy}` · `POST /rates/fetch` (Manager+) · `POST /rates/copy-previous` (Manager+) · `PUT /rates/{ccy}` (Manager+) · `POST /rates/validate`

## Counters & Branch Closing

| Endpoint | Notes |
|----------|-------|
| `POST /counters` | Create counter |
| `GET /counters/pending-requests` · `POST /counters/{id}/opening-request` · `POST /counters/{id}/approve-and-open` | Opening workflow |
| `POST /counters/{id}/emergency-close` · `GET /counters/{id}/emergency/{closureId}/variance` · `POST …/acknowledge` | Emergency close |
| `POST /counters/{id}/handover/{handoverId}/acknowledge` · `POST /counters/{id}/close` | |
| `POST /branches/{branchId}/closing/initiate` · `GET /branches/{branchId}/closing/checklist` · `POST /branches/{branchId}/closing/settle` · `POST /branches/{branchId}/closing/finalize` · `GET /branches/{branchId}/closing` | `role:manage_branch_closing`; branch-scoped; no reopen endpoint |

## Allocations (teller stock)

See [[Stock and Positions]].

`GET /allocations/my-active` · `POST /allocations/request` · `POST /allocations/{id}/accept` · `…/return` · `GET /allocations/pending` · `…/active` · `POST /allocations/{id}/approve` · `…/reject` · `…/modify` · `…/return-to-pool` · `GET /allocations/{id}`

## Compliance (`/compliance`)

| Endpoint | Notes |
|----------|-------|
| `GET /findings` · `…/stats` · `…/{id}` · `POST /findings/{id}/dismiss` | `role:compliance` |
| `GET /dashboard` · `…/calendar` · `…/case-aging` · `…/audit-trail` · `…/audit-trail/export` · `…/reports/auto` | |
| `GET /alerts` · `…/summary` · `…/overdue` · `POST /alerts/bulk-assign` · `…/bulk-resolve` · `…/auto-assign` · `GET /alerts/{id}` | |
| `GET /cases` · `POST /cases` · `GET /cases/{id}` · `PATCH /cases/{id}` · `POST /cases/{id}/notes` · `…/close` · `…/escalate` · `GET /cases/{id}/timeline` | |
| `GET /edd` · `…/templates` · `GET /edd/{id}` · `POST /edd/{id}/questionnaire` · `…/approve` · `…/reject` | |

## Risk (`/risk`, `role:compliance`)

`GET /portfolio` · `GET /{customerId}` · `GET /{customerId}/history` · `POST /{customerId}/recalculate` · `POST /{customerId}/lock` · `POST /{customerId}/unlock`

## Sanctions & Screening

- `POST /sanctions/search`
- Admin (`role:admin`): `GET /sanctions/lists` · `GET /sanctions/entries` · `POST /sanctions/import/trigger/{list}` · `GET /sanctions/import/logs` · `POST /sanctions/entries` · `PUT /sanctions/entries/{e}` · `DELETE /sanctions/entries/{e}`
- Compliance (`role:compliance`): `POST /screening/customer/{c}` · `GET /screening/customer/{c}/history` · `…/status` · `POST /screening/batch`

## Reports & EOD

- `POST /reports/msb2` · `POST /reports/msb2/status` · `POST /reports/lmca/status` · `GET /reports/download/{filename}` (`role:manager`)
- `GET /eod/reconciliation/{date}` · `GET /eod/reconciliation/{date}/counters/{counterId}` · `GET /eod/reconciliation/{date}/report`

## Branches

- Admin: `GET/POST /branches` · `PUT /branches/{id}` · `DELETE /branches/{id}`
- `GET /branches/{id}` · `GET /branches/{id}/counters` · `GET /branches/{id}/users`

## Accounting

- `POST /accounting/month-end/close` · `GET /accounting/month-end/status/{date}` (`role:manager`)

## Other

- `GET /health` — health check, `throttle:60,1`
- `GET /verify/transaction/{ref}` — public QR receipt verification (throttled)
