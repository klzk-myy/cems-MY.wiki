# Architecture

## Layer Structure

```
app/
├── Console/Commands/   # ~56 Artisan commands (reports, compliance, maintenance)
├── DTO/                # Data transfer objects for type-safe data handling
├── Enums/              # 64 PHP 8.3 enums (roles, statuses, types — strict typing)
├── Events/             # 13 domain events (TransactionCreated, CounterSessionOpened, …)
├── Exceptions/Domain/  # 71 typed domain exceptions (business rule violations)
├── Http/
│   ├── Controllers/    # ~88 controllers (59 web + 29 API v1)
│   ├── Middleware/     # 19 middleware (auth, roles, MFA, security, performance)
│   ├── Requests/       # Form request validation classes
│   └── Resources/      # 12 API resource transformers
├── Jobs/               # 15 queued jobs (7 root + 6 Compliance + 1 Accounting + 1 Audit)
├── Models/             # ~92 Eloquent models
├── Policies/           # 15 authorization policies
└── Services/           # ~154 business-logic services
```

There is no `app/Observers/` — model event hooks run through listeners and service calls, not observers.

> **📋 Continuous Audit Complete (2026-10-03):** All 18 modules deep-scanned. 46 findings (1C/9H/17M/19L). See [[Comprehensive Audit]].

## Key Architectural Patterns

### 1. Enum-Based RBAC
All role checks use PHP enums (`App\Enums\UserRole`): `Teller`, `Manager`, `ComplianceOfficer`, `Accountant`, `Admin`. Capability methods live on the enum (`$role->canApproveTransactions()` etc.). The `role_permissions` table is a **restrictive overlay** — it can revoke built-in capabilities but never grant beyond the static ceiling. Admin is exempt. See [[User Roles and Permissions]].

### 2. Service Layer
Controllers inject services via constructor DI — no `app()` service locator:

```php
public function __construct(
    protected CurrencyPositionService $positionService,
    protected ComplianceService $complianceService,
) {}
```

### 3. Double-Entry Accounting
`AccountingService` creates journal entries for every transaction; `LedgerService` maintains running balances; `RevaluationService` runs monthly currency revaluation. Account codes use the `AccountCode` enum. See [[Accounting]].

### 4. BCMath Precision
All monetary math uses `App\Services\MathService` (BCMath). **Never cast money to `float`.**

### 5. Compliance Workflow
Transactions under the auto-approve threshold complete immediately; anything larger, any High-risk customer, a null risk rating (fails closed), or a required hold lands in `PendingApproval`. All approvals require a Compliance Officer (or Admin). See [[Transaction Lifecycle]] and [[Compliance and AML]].

### 6. Stock Reservation (Concurrency Control)
`StockReservation` reserves stock when a `PendingApproval` transaction is created; `getAvailableBalance()` subtracts pending reservations; `consumeStockReservation()` runs at approval; `releaseStockReservation()` on cancel/expire; `reservation:expire` releases stale reservations (24 h). See [[Stock and Positions]].

### 7. Domain Exceptions
Business-rule violations use typed exceptions in `app/Exceptions/Domain/` (`InsufficientStockException`, `StockReservationExpiredException`, `TillAlreadyOpenException`, `TillBalanceMissingException`, `SelfApprovalException`, …). Generic `throw new Exception` is not used for business rules.

### 8. Event-Driven Architecture
Events fire for critical operations with listeners for audit logging, notifications, and compliance triggers. Event auto-discovery is **disabled** — the `$listen`/`$subscribe` map in `EventServiceProvider` is authoritative. Key wiring:

| Event | Listener | Effect |
|-------|----------|--------|
| `TransactionCreated` | `TransactionCreatedListener` | Accounting, monitoring triggers |
| `TransactionApproved` | `TransactionApprovedListener` | Reservation consumption, completion |
| `TransactionCancelled` | `TransactionCancelledListener` | Reservation release, reversal |
| `CustomerRecordUpdated` / `SanctionsListUpdated` | `TriggerSanctionsRescreening` | Re-screen on KYC change / list refresh |
| `AlertCreated`, `CaseOpened`, `RiskScoreCalculated` | `ComplianceEventListener` (subscriber) | Notifications / escalation |

> **⚠ Audit Finding (2026-10-03):** `TransactionCreatedListener` writes `last_transaction_at` without `GREATEST()` guard; queued out-of-order execution can regress the timestamp, misclassifying active customers as dormant. See [[Comprehensive Audit#7]].

### 9. Background Processing
Queues (Redis) handle async compliance screening, STR submission, sanctions rescreening. **Laravel Horizon** provides the dashboard (`php artisan horizon`). See [[Artisan Commands]] for the scheduler map.

### 10. Middleware Stack
Registered in `bootstrap/app.php`:

| Middleware | Purpose |
|------------|---------|
| `auth` | Authenticated users |
| `role:<name>` (`CheckRole`) | RBAC — identity aliases `admin`, `manager`, `teller`; module aliases `compliance`, `accountant`, `accounting`, `users` (matrix revocation closes the module) |
| `can` | Policy/gate authorization |
| `branch.scope` (`EnsureBranchScope`) | Rejects branch mismatches / branch-less branch-role users on API v1 **and** web ops routes (rates, transactions, counters, allocations, stock, pools, EOD, closing) |
| `mfa.enabled` / `mfa.verified` | MFA enrollment and step-up verification |
| `strict.ratelimit` | BNM-compliant rate limiting |
| `ip.blocker` | IP blocking after repeated failures |
| `security.headers` | HSTS, CSP, X-Frame-Options, etc. |
| `session.timeout` | Idle session timeout |
| `setup.accessible` | Gates the setup wizard |
| `QueryLogging`, `PerformanceTrackingMiddleware` | Global request logging / perf monitoring |

### 11. Centralized Thresholds
All thresholds in `config/thresholds.php`, accessed only via `ThresholdService` — see [[Configuration]].

## Key Services

| Service | Purpose |
|---------|---------|
| `AccountingService` | Journal entry creation and reversal |
| `LedgerService` | Trial balance, P&L, balance sheet |
| `RevaluationService` | Monthly currency revaluation |
| `CounterService` | Till/counter lifecycle (open, close, handover) |
| `TransactionService` / `TransactionCreationService` / `TransactionApprovalService` | Core transaction pipeline |
| `CurrencyPositionService` | Stock/position management + reservations |
| `ComplianceService` | CDD determination |
| `TransactionMonitoringService` | Automated compliance monitoring |
| `CustomerRiskScoringService` | Risk scores with lock/unlock |
| `EddService` | Enhanced Due Diligence workflow |
| `CaseManagementService` | Compliance case management |
| `MathService` | BCMath precision calculations |
| `AuditService` | Audit log with async hash sealing |
| `ThresholdService` | Centralized threshold access with audit |
| `RateApiService` / `RateManagementService` | External rate fetch + daily rate workflow |
| `EodReconciliationService` | End-of-day reconciliation |

> **⚠ Audit Finding (2026-10-03):** Idempotency replay in `TransactionCreationService` re-applies booking side effects (position, journal, allocation, till) on `Completed` transactions. Phase 2 gates only on `status === Completed`. See [[Comprehensive Audit#1]].

## Related Pages
- [[Comprehensive Audit]] — full finding list with remediation priority
- [[Security]] — MFA, rate limiting, audit chaining, IP blocking
- [[Transaction Lifecycle]] — idempotency, approval flow
- [[Artisan Commands]] — scheduler map, installer commands
- [[Compliance and AML]] — STR pipeline, screening
