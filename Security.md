# Security

## Authentication & MFA

- **MFA required** for admin, manager, compliance officer, accountant, and teller roles (`cems.mfa.require_for_roles`) — BNM mandatory
- `EnsureMfaEnabled` forces MFA setup on first login for required roles
- `EnsureMfaVerified` requires step-up re-verification for sensitive operations (15-min session expiry, trusted-device bypass)
- MFA is enforced on **write/approval operations** (transaction creation, approvals, admin functions); read operations don't require it
- MFA API: `POST /api/v1/mfa/enroll`, `…/verify`, `…/recovery-codes/regenerate`, `…/disable` (`throttle:sensitive`)
- Auth: Laravel Sanctum (API tokens) / session (web); Argon2id password hashing
- Login **fails closed** on foreign-format password hashes (e.g. legacy bcrypt under the Argon2id driver): `Hash::check` errors are caught and returned as invalid credentials with a warning log — never a 500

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

## IP Protection (`IpBlocker`)

- IP-based blocking after **10 failed login attempts**
- 5-minute detection window, 1-hour block duration
- IP whitelist support (exact IPs and CIDR)
- Management: `php artisan ip:blocker`; stats job `security:ip stats` daily 04:45

## Password Policy

- Minimum 12 characters, mixed case + number + special character
- Max 5 failed attempts → 15-minute lockout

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

## Route Security Notes

- `/api/rates/history/{currency}` requires `auth`
- `/health` throttled 60/min
- Public receipt verification `GET /verify/transaction/{ref}` is throttled
