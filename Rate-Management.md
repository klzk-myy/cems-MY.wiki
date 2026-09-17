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

## Rate Resolution Hierarchy

When pricing a transaction, the system resolves rates in this order:

```
1. Branch-specific rate card (exchange_rates.branch_id = branch.id)
2. Company-wide rate card (exchange_rates.branch_id = NULL, "HQ")
3. Live rate API (external provider)
```

The first available rate wins. This means:
- Each branch can have its own rates.
- If a branch has no rate, it falls back to the company-wide rate.
- If no rate card exists, the system attempts to fetch from a live API.

## How Rates Apply to Transactions

### Buy Transaction (Customer sells FX)

Uses the **buy rate**:
```
MYR paid = foreign_amount × buy_rate
```

Example: Customer sells USD 1,000 at buy rate 4.1900 → Branch pays MYR 4,190.00

### Sell Transaction (Customer buys FX)

Uses the **sell rate**:
```
MYR received = foreign_amount × sell_rate
```

Example: Customer buys USD 500 at sell rate 4.2100 → Branch receives MYR 2,105.00

## Tips for Rate Setting

- Monitor interbank rates and competitor rates daily.
- Wider spreads = more profit per transaction but less competitive pricing.
- Narrow spreads attract customers but reduce margin.
- Consider your branch's stock levels — if you're overstocked, widen the buy rate to encourage more purchases.
- If you're understocked, narrow the buy rate or widen the sell rate to discourage sales.
