# Development

## Testing

```bash
php artisan test                                   # all tests
php artisan test --filter=TransactionWorkflowTest  # specific suite
php artisan test --filter=MathServiceTest          # single class
php artisan test --coverage=coverage               # with coverage
php artisan dusk                                   # browser tests
```

Tests use `RefreshDatabase` and live in `tests/Feature/` and `tests/Unit/`. `phpunit.xml` forces `REDIS_PASSWORD=redpass` to match local Redis auth — keep it in sync with `.env`.

## Code Style

```bash
./vendor/bin/pint          # Laravel Pint (PSR-12)
./vendor/bin/pint --test   # check without modifying
```

Static analysis: PHPStan (`phpstan.neon` + `phpstan-baseline.neon`).

## Database

Migration-free — `database/seeders/SchemaSeeder.php` is the single source of truth and drops/recreates every table:

```bash
php artisan db:seed --class=SchemaSeeder   # recreate schema
php artisan db:seed                        # seed with test data
```

`SchemaSeeder` is destructive and only runs on fresh/empty databases via guarded call sites. Schema additions on already-seeded (live) databases ship as **idempotent Artisan commands** (e.g. `pools:install-remittances-table`) that the deploy workflow runs automatically — see [[Artisan Commands]].

## Queues

```bash
php artisan horizon        # Horizon dashboard
php artisan queue:work redis --queue=high,default,low,compliance,audit --sleep=3 --tries=3
php artisan queue:health
```

## Conventions (enforced)

- **Money:** always `MathService` (BCMath) — never `float`
- **Thresholds:** always `ThresholdService` — never `config('thresholds.*')` in services or hardcoded amounts
- **DI:** constructor injection — no `app()` service locator
- **Business errors:** typed `App\Exceptions\Domain\*` exceptions — no generic `Exception`
- **Roles:** `UserRole` enum capability methods — no string role checks
- See `CLAUDE.md` / `AGENTS.md` in the repo root for the full convention guide

## GitNexus Code Index

The codebase is indexed for semantic search, impact analysis, and execution-flow tracing:

```bash
npx gitnexus analyze   # build/refresh index (.gitnexus/)
npx gitnexus status    # index freshness
npx gitnexus list      # indexed repos
```

Enables blast-radius analysis before changes, cross-file symbol references, execution-flow debugging, and rename refactoring.

## Laravel Boost MCP

```bash
php artisan boost:mcp
```

If the MCP client reports error **32603**, check `storage/logs/laravel.log` — usually a `REDIS_PASSWORD` mismatch (`redpass` locally).

## Simulation Harness

See [[Artisan Commands]] — `simulation:issue-token` + `simulation:run --wave=A|B|C` for black-box web/API verification.

## Caches

```bash
php artisan config:clear && php artisan route:clear && php artisan view:clear
php artisan cache:clear
```
