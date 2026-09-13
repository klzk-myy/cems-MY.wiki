# Rate Management

Each branch has its own **rate card**, set by its manager daily before counters open — no approval requirement.

## Daily Rate Workflow

1. **Fetch** — `RateApiService::fetchLatestRates()` pulls from the external rate API into `exchange_rates`
2. **Or copy** — `RateManagementService::copyPreviousRates()` clones the previous day's card
3. **Or override** — `RateManagementService::overrideRate()` — manager manual override, fully audit-logged
4. **Validate** — `RateManagementService::validateTransactionRate()` checks teller-submitted rates against market
5. **Gate** — `RateManagementService::areAllRatesSet()` must pass before opening counters

## API Endpoints (`/api/v1/rates`)

| Method | Endpoint | Access |
|--------|----------|--------|
| GET | `/rates` | List current rates |
| GET | `/rates/summary` | Rates with spread calculation |
| GET | `/rates/dates` | Available rate dates |
| GET | `/rates/history/{currencyCode}` | Rate history (`auth` required) |
| GET | `/rates/check` | All required rates set? |
| GET | `/rates/{currencyCode}` | Single currency rate |
| POST | `/rates/fetch` | Fetch from external API — Manager+ |
| POST | `/rates/copy-previous` | Copy previous day — Manager+ |
| PUT | `/rates/{currencyCode}` | Manual override — Manager+ |
| POST | `/rates/validate` | Validate a transaction rate |

## Configuration (`config/thresholds.php` → `rates`)

| Key | Default | Env | Meaning |
|-----|---------|-----|---------|
| `spread` | `0.02` | `RATE_SPREAD` | 2% buy/sell spread |
| `max_deviation_percent` | `0.05` | `RATE_MAX_DEVIATION` | 5% max deviation vs market |
| `precision` | `4` | `RATE_PRECISION` | Decimal places |
| `cache_duration` | `60` | `RATE_CACHE_DURATION` | Cache TTL (s) |

## Automation & Audit

- `rates-auto-fetch` runs every 2 h when `RATE_AUTO_FETCH_ENABLED`; `rates:staleness-check` runs hourly
- All rate changes are written to the audit trail (see [[Security]] — hash-chained audit log)
