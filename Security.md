# Security

## Authentication & MFA

- **MFA required** for admin, manager, compliance officer, accountant, and teller roles (`cems.mfa.require_for_roles`) — BNM mandatory
- `EnsureMfaEnabled` forces MFA setup on first login for required roles
- `EnsureMfaVerified` requires step-up re-verification for sensitive operations (15-min session expiry, trusted-device bypass)
- MFA is enforced on **write/approval operations** (transaction creation, approvals, admin functions); read operations don't require it
- MFA API: `POST /api/v1/mfa/enroll`, `…/verify`, `…/recovery-codes/regenerate`, `…/disable` (`throttle:sensitive`)
- Auth: Laravel Sanctum (API tokens) / session (web); Argon2id password hashing
- Login **fails closed** on foreign-format password hashes (e.g. legacy bcrypt under the Argon2id driver): `Hash::check` errors are caught and returned as invalid credentials with a warning log — never a 500

> **⚠ Audit Finding (2026-10-03):** Trusted-device bypass grants **permanent trust** when `expires_at IS NULL`. The query `whereNull('expires_at')` silently treats null as "never expires". No unit test covers this branch. See [[Comprehensive Audit#8]].

## Rate Limiting (`StrictRateLimit`)

| Endpoint | Limit |
|----------|-------|
| Login | disabled (dev convenience — re-enable in RouteServiceProvider) |
| `/health` | 60/min |
| API (general) | 30/min |
| Transactions | 10/min |
| STR submit | 3/min |
| Bulk export | 1/5min |
| Export | 5/min |
| Sensitive ops | 3/min |

> **⚠ Audit Finding (2026-10-03):** Seven `burst_allowance` knobs in `config/security.php` (`login`, `api`, `transactions`, `str`, `bulk`, `export`, `sensitive`) have **zero consumers** in `app/`. The burst-protection design is dead code. See [[Comprehensive Audit#burst_allowance]].

## IP Protection (`IpBlocker`)

- IP-based blocking after **10 failed login attempts**
- 5-minute detection window, 1-hour block duration
- IP whitelist support (exact IPs and CIDR)
- Management: `php artisan ip:blocker`; stats job `security:ip stats` daily 04:45

> **⚠ Audit Finding (2026-10-03):** Whitelist defaults to `192.168.1.0/24,127.0.0.1` — with env unset, **every host on `192.168.1.0/24` is exempt from IP blocking**. No environment guard prevents this in production. See [[Comprehensive Audit#whitelist]].

## Password Policy

- Minimum 12 characters, mixed case + number + special character
- Max 5 failed attempts → 15-minute lockout

> **⚠ Audit Finding (2026-10-03):** `PasswordNotRecentlyUsed` enforces `history_depth + 1` (prepends current hash before comparison). Config `security.password.history_depth = 5` actually rejects last 6 passwords. Off-by-one vs config name. See [[Comprehensive Audit#history_depth]].

> **Note:** `security.password.min_length = 8` (configurable via `SECURITY_PASSWORD_MIN_LENGTH`). Modest for BNM-regulated system holding PII and FX balances. Rotation implemented but disabled by default (`security.password_expiry_days = 0`).

## Sessions

- Idle session timeout via `SessionTimeout` (default 8 h, `SESSION_LIFETIME=480`)

## Audit & Integrity

- Audit log with **cryptographic hash chaining** (tamper-evident)
- SHA-256 chain verification via `AuditService::verifyChainIntegrity()`; `audit:verify` daily 03:00
- Async hash sealing via `SealAuditHashJob`; rotation via `audit:rotate` (Sun 03:30)

## HTTP Security Headers (`SecurityHeaders`)

- HSTS (configurable max-age, includeSubDomains, preload)
- Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, etc.

## Data Protection

- Customer ID numbers stored with **HMAC-SHA256 blind indexing** (PII protection while preserving lookup)
- `branch.scope` middleware enforces branch isolation on API v1

> **⚠ Audit Finding (2026-10-03):** `Customer::id_number` re-derives a **100k-iteration PBKDF2 key on every access**. `EncryptionService` is not singleton-bound; listing screens decrypt one ID per row (~50 ms/row). See [[Comprehensive Audit#4]].

## Route Security Notes

- `/api/rates/history/{currency}` requires `auth`
- `/health` throttled 60/min
- Public receipt verification `GET /verify/transaction/{ref}` is throttled

> **⚠ Audit Finding (2026-10-03):** `GET /logout` enables logout CSRF — Laravel's `VerifyCsrfToken` exempts GET/HEAD. A remote origin can force-logout a user with `<img src="/logout">`. POST-only is standard. See [[Comprehensive Audit#logout]].

> **⚠ Audit Finding (2026-10-03):** Catch-all exception renderer maps `RuntimeException` (incl. `LogicException`, `InvalidArgumentException`, `OutOfBoundsException`...) → 409 with **raw `getMessage()`**. Since 409 < 500, framework/third-party exception messages reach API consumers. Domain exceptions are caught earlier. See [[Comprehensive Audit#9]].

> **⚠ Audit Finding (2026-10-03):** `SanctionsWebhookController` passes `$request->header('X-Webhook-Token')` directly to `hash_equals()`. A proxy/duplicate header yields an array → `TypeError` → 500 instead of clean 401. See [[Comprehensive Audit#webhook]].

## Related Pages
- [[Comprehensive Audit]] — full finding list with file:line evidence
- [[Architecture]] — middleware stack, service layer
- [[Transaction Lifecycle]] — approval flow, MFA on writes
- [[Artisan Commands]] — `ip:blocker`, `audit:verify`, `audit:rotate`
