# Getting Started

## Requirements

| Component | Version |
|-----------|---------|
| PHP | 8.3+ |
| MariaDB | 10.6+ (10.11 LTS recommended) |
| Redis | 6+ |
| Composer | 2.x |
| Node.js | 18+ |
| NPM | 9+ |

## Local Installation

```bash
git clone https://github.com/klzk-myy/cems-MY.git
cd cems-MY
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan sanctum:secret        # for API auth
php artisan db:seed --class=SchemaSeeder   # migration-free schema setup
php artisan serve
```

> **Note:** Ensure MariaDB and Redis are running before seeding.

## Migration-Free Schema

The project has **no migrations**. `database/seeders/SchemaSeeder.php` is the single source of truth for schema creation — it drops and recreates every table. Run it only on an empty database or through the guarded setup/reset flows.

## Local Redis Authentication

Local Redis runs **with authentication**: `REDIS_PASSWORD=redpass` in `.env`, mirrored by `phpunit.xml` (`<env name="REDIS_PASSWORD" value="redpass" force="true"/>`). Keep the two in sync. `.env.example` still documents the older no-auth setup (`REDIS_PASSWORD=` empty) — that file is stale relative to the current local config. Staging and production must configure Redis `requirepass` with a strong password.

## First Run — Business Setup Wizard

On a fresh install, `GET /` redirects to `/setup`, which walks through a **6-step business setup wizard** (company profile, branches, counters, users, currencies/rates, opening floats). The wizard is gated by the `setup.accessible` middleware.

## Verify the Install

```bash
php artisan test --filter=MathServiceTest   # quick sanity test
php artisan route:list                     # inspect registered routes
php artisan config:clear && php artisan route:clear && php artisan view:clear
```

## Queue Workers (required for async features)

Sanctions screening, audit sealing, STR submission and rescreening run on Redis queues:

```bash
php artisan horizon   # recommended — dashboard for jobs, failures, throughput
# or
php artisan queue:work redis --queue=high,default,low,compliance,audit --sleep=3 --tries=3
```

## Useful Local Tools

- **Laravel Boost MCP** server: `php artisan boost:mcp`. If the client reports error **32603**, check `storage/logs/laravel.log` — the usual cause is a `REDIS_PASSWORD` mismatch.
- **GitNexus** code index: `npx gitnexus analyze` (see [[Development]]).
