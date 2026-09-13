# Configuration

## Environment Variables

Copy `.env.example` to `.env` and configure:

```env
APP_NAME=CEMS-MY
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cems_my
DB_USERNAME=your_username
DB_PASSWORD=your_password

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=redpass        # local dev requires auth; see Getting Started
REDIS_PORT=6379

QUEUE_CONNECTION=redis
SESSION_DRIVER=file
SESSION_LIFETIME=480          # 8-hour session timeout
```

Other notable settings: `FISCAL_YEAR_END_MONTH` / `FISCAL_YEAR_END_DAY` (default 31 December), `RATE_AUTO_FETCH_ENABLED`, `notifications.digest.enabled`, MFA role requirements via `cems.mfa.require_for_roles`.

## Centralized Thresholds (`config/thresholds.php`)

All threshold amounts live in `config/thresholds.php` and are accessed **only** via `ThresholdService`. Direct `config('thresholds.*')` calls in services are prohibited, and hardcoded constants must never be used:

```php
// Correct
$threshold = thresholdService()->getAutoApprove();

// Wrong — do not hardcode
$threshold = 10000;
```

`ThresholdService` provides type-safe getters with backward-compatible fallbacks, and the `ThresholdAudit` model tracks all threshold changes (category, key, old/new value, changed_by, reason). Enums use `config()` directly since they cannot use dependency injection.

### Threshold Map

| Category | Key | Default | Env override | Purpose |
|----------|-----|---------|--------------|---------|
| approval | `auto_approve` | `10000` | `THRESHOLD_AUTO_APPROVE` | Below this (and no flags) → auto-complete |
| approval | `manager` | `50000` | `THRESHOLD_MANAGER` | Manager-tier ceiling |
| cdd | `specific` | `3000` | `THRESHOLD_CDD_SPECIFIC` | Simplified → Specific CDD boundary |
| cdd | `standard` | `10000` | `THRESHOLD_CDD_STANDARD` | Specific → Standard CDD boundary |
| cdd | `large_transaction` | `50000` | `THRESHOLD_CDD_LARGE` | Large-transaction EDD trigger |
| risk_scoring | `high` / `medium` / `low` | `50000` / `30000` / `10000` | `THRESHOLD_RISK_*` | MYR amount tiers for risk scoring |
| risk_scoring | `score_high` / `score_medium` / `score_low` | `75` / `50` / `25` | `THRESHOLD_RISK_SCORE_*` | 0–100 score bands (rescreening) |
| alert_triage | `critical` / `high` / `medium` | `50000` / `30000` / `10000` | `THRESHOLD_ALERT_*` | Alert severity tiers |
| reporting | `str` / `edd` | `50000` / `50000` | `THRESHOLD_STR` / `THRESHOLD_EDD` | STR filing / EDD triggers |
| structuring | `sub_threshold` | `3000` | `THRESHOLD_STRUCTURING_SUB` | Sub-threshold detection amount |
| structuring | `min_transactions` | `3` | `THRESHOLD_STRUCTURING_MIN_TXNS` | Minimum txns to flag |
| structuring | `hourly_window` | `1` | `THRESHOLD_STRUCTURING_HOURS` | Aggregation window (hours) |
| structuring | `lookup_days` | `7` | `THRESHOLD_STRUCTURING_LOOKUP_DAYS` | Lookback period |
| monitoring | `unusual_pattern_*` | `90` days / `2`x | `THRESHOLD_UNUSUAL_*` | Deviation-from-average detection |
| duration | `warning_hours` / `critical_hours` | `24` / `48` | `THRESHOLD_DURATION_*` | Transaction duration alerts |
| variance | `yellow` / `red` | `100.00` / `500.00` | — | Counter variance bands |
| velocity | `alert_threshold` / `warning_threshold` | `50000` / `45000` | — | Velocity monitor |
| currency_flow | `round_trip_threshold` / `lookback_days` | `5000` / `7` | — | Currency flow monitor |
| rates | `spread` | `0.02` | `RATE_SPREAD` | 2% buy/sell spread |
| rates | `max_deviation_percent` | `0.05` | `RATE_MAX_DEVIATION` | 5% max teller deviation |
| rates | `precision` | `4` | `RATE_PRECISION` | Decimal places |

### SLA Thresholds (hours)

| Severity | Alert SLA | Case SLA |
|----------|-----------|----------|
| Critical | 4 | 24 |
| High | 8 | 48 |
| Medium | 24 | 120 |
| Low | 72 | 240 |

Env overrides: `SLA_ALERT_*`, `SLA_CASE_*`.
