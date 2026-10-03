# Comprehensive Codebase Audit (2026-10-03)

**Scope:** Continuous deep-scan of all 18 modules in the CEMS-MY Laravel 12 codebase. Method: iterative module-by-module audit with concrete `file:line` evidence. Severity legend: 🔴 Critical / 🟠 High / 🟡 Medium / 🔵 Low.

## Summary
| Metric | Count |
|--------|-------|
| Modules audited | 18 / 18 |
| Files covered | 951 PHP files + config, routes, views, tests |
| Total findings | 46 (1C / 9H / 17M / 19L) |
| CI verification | Lint ✅, Security ✅, Tests (471 tests, 1485 assertions) ✅ |

---

## 🔴 Critical

### 1. Idempotency replay double-applies Phase-2 booking side effects
**File:** `app/Services/Transaction/TransactionCreationService.php:322-348, 363, 745, 93, 86`  
**Module:** 1 (Transaction Services)

`TransactionCreationService::create()` returns an existing transaction on idempotency hit or lost unique-constraint race. Phase 2 gates only on `status === Completed` — a replayed `Completed` transaction re-enters `applyCompletedSideEffects()` which:
- Decrements/increments branch `CurrencyPosition` again (`CurrencyPositionService::updatePosition`, no prior-application guard)
- Posts a **second** journal entry (`TransactionAccountingService::createImmediateAccountingEntries`, overwrites `journal_entry_id`)
- Re-applies teller allocation / till balance mutations

**Result:** One transaction row, double accounting. Existing test (Wave B step B5) only asserts row count, so it passes.

---

## 🟠 High (9)

### 2. Idempotency test asserts only row count, not derived state
**File:** `tests/Http/Simulation/WaveB/Steps/EdgeSteps.php:24-33`  
**Module:** 18 (Tests)

Wave B step B5 replays same idempotency key, asserts `COUNT(*) = 1`. Does **not** snapshot `journal_entries`, `currency_positions.quantity`, `teller_allocations` balance before/after. Replay that re-books side effects leaves row count at 1 — test passes whether or not double-execution occurred.

### 3. 17 installer DDL commands mirror SchemaSeeder with zero test enforcement
**Files:** `app/Console/Commands/Install*.php` (17 commands)  
**Module:** 10 (Console Commands)

Hand-written DDL installers duplicate `SchemaSeeder` table definitions. No test verifies parity. Already caused production 500s when installers drifted from seeder. See [[Artisan Commands]].

### 4. `Customer::id_number` re-derives 100k-iteration PBKDF2 on every access
**File:** `app/Models/Customer.php` (accessor) → `EncryptionService::decrypt()` → `deriveKey()`  
**Module:** 8 (Models)

`EncryptionService` is **not** singleton-bound in the container. Each `id_number` access (listing screens, API resources) runs full PBKDF2 key derivation (~50 ms/row). No caching, no singleton.

### 5. STR pipeline has two silent-drop paths
**File:** `app/Services/Compliance/CaseManagementService.php`  
**Module:** 4 (Compliance Services)

- Unassigned closed case → no STR draft, no trace
- All failures caught and swallowed; only log line remains

### 6. Branch-closure freeze race untested
**File:** `app/Services/Branch/BranchClosingService.php` (booking vs. closure race)  
**Modules:** 3 (Branch Services) + 18 (Tests)

Booking can land on a business date whose closure is already initiated (`initiate → settle → finalize` freezes `business_date`). No test exercises this race despite concurrency tests existing elsewhere.

### 7. `last_transaction_at` written backwards by out-of-order queued listener
**File:** `app/Listeners/TransactionCreatedListener.php:37`  
**Module:** 11 (Jobs/Events/Listeners)

Queued `TransactionCreatedListener` runs `afterCommit = true` but processes **out of order**. `update(['last_transaction_at' => $event->transaction->created_at])` has no `GREATEST()` guard. A 10:05 transaction dequeued after a 10:00 one regresses the timestamp.

**Downstream impact:** `MarkDormantCustomers` misclassifies active customers as dormant; `TriggerSanctionsRescreening` excludes active customers from recency scope.

### 8. MFA trusted-device `expires_at=NULL` grants permanent bypass
**File:** `app/Services/System/MfaService.php` (trusted device query)  
**Modules:** 7 (Middleware) + 18 (Tests)

`whereNull('expires_at')` silently grants permanent trust. No unit test covers expiry semantics or the null-expiry branch. `DeviceComputations` appears only in structural tests.

### 9. `RuntimeException` → 409 leaks raw messages to API consumers
**File:** `bootstrap/app.php` (catch-all renderer)  
**Module:** 12 (Policies/Exceptions)

```php
$e instanceof RuntimeException => 409,
// ...
'message' => $status >= 500 ? '...' : $e->getMessage(),
```
`RuntimeException` is broad: `LogicException`, `InvalidArgumentException`, `OutOfBoundsException`, etc. extend it. Since 409 < 500, raw `getMessage()` reaches API consumers. Domain exceptions are caught earlier, but framework/third-party exceptions leak.

---

## 🟡 Medium (17)

Key medium findings:
- `security.rate_limits.*.burst_allowance` (7 entries) defined in `config/security.php` but **zero consumers** in `app/` (Module 15)
- IP-block whitelist defaults to `192.168.1.0/24,127.0.0.1` — exempts entire RFC1918 subnet in production (Module 15)
- `PasswordNotRecentlyUsed` enforces `history_depth + 1` (prepend current hash), off-by-one vs config name (Module 13)
- `TransactionFactory` emits `till_id = 'MAIN'` but no counter has code `MAIN` (Module 16)
- `SanctionsWebhookController` passes `header('X-Webhook-Token')` directly to `hash_equals()`; duplicate header → array → `TypeError` → 500 (Module 14)
- `GET /logout` enables logout CSRF (Module 14)
- `databaseIsPopulated()` inspects only 10/86 tables (Module 16)
- `ActorContext::capture()` re-resolves request on every call, no memoisation (Module 13)

---

## 🔵 Low (19)

Style, naming, minor duplication. Notable:
- Password rotation implemented but disabled by default (`security.password_expiry_days = 0`) while docs cite "BNM rotation policy" (Module 15)
- `security.password.min_length = 8` — modest for BNM-regulated system (Module 15)

---

## Verified Clean (No Findings)

| Module | Scope |
|--------|-------|
| 17 | `resources/views/` — 191 Blade templates: 0 `{!! !!}`, 0 POST forms without `@csrf`, 3 inline `<script>` (all with CSP nonce), 0 unsafe JS/Blade interpolation |

---

## Remediation Priority

1. **Idempotency replay fix** (M1 critical + M18 high) — add guards in `applyCompletedSideEffects()`; extend Wave B to assert derived state
2. **Installer/Seeder parity test** (M10) — either test enforcement or consolidation
3. **PBKDF2 singleton binding** (M8) — bind `EncryptionService` as singleton in `AppServiceProvider`
4. **`last_transaction_at` GREATEST() guard** (M11) — one-line fix in listener
5. **Branch-closure race test** (M3+M18) — add concurrency test
6. **RuntimeException narrowing** (M12) — match specific domain exception hierarchy, not base `RuntimeException`
7. **Trusted-device expiry test** (M7+M18) — add `MfaServiceTest` coverage for `expires_at` semantics

---

## Related Pages
- [[Architecture]] — service layer, middleware stack, event wiring
- [[Security]] — MFA, rate limiting, audit chaining, IP blocking
- [[Transaction Lifecycle]] — idempotency, approval flow
- [[Artisan Commands]] — installer commands, SchemaSeeder
- [[Compliance and AML]] — STR pipeline, screening
