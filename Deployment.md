# Deployment (Production)

Step-by-step for a bare server. Supported targets: **Ubuntu 20.04+**, **AlmaLinux**, and **Oracle Linux 8/9**, on **x86_64 or aarch64/ARM** — detected automatically.

## 1. Install system dependencies

```bash
sudo bash scripts/install-deps.sh
```

Installs nginx, MariaDB 10.11 LTS, Redis, PHP 8.3 (with all required extensions), Composer and Node.js 22, then enables the services.

## 2. Deploy the application

```bash
git clone https://github.com/klzk-myy/cems-MY.git /var/www/cems-my
cd /var/www/cems-my

composer install --no-dev --optimize-autoloader
npm ci && npm run build

cp .env.example .env
php artisan key:generate
```

Create the database and user:

```sql
CREATE DATABASE cems_my CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'cems'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD';
GRANT ALL ON cems_my.* TO 'cems'@'localhost';
```

Edit `.env` (`APP_ENV=production`, `APP_DEBUG=false`, `APP_URL`, `DB_*`, `REDIS_*`, `SESSION_DOMAIN`, `SANCTUM_STATEFUL_DOMAINS`), then seed the schema:

```bash
php artisan db:seed --class=SchemaSeeder
php artisan config:cache && php artisan route:cache && php artisan view:cache
```

## 3. nginx

Point the vhost docroot at `public/` and add the Laravel rewrite:

```nginx
root /var/www/cems-my/public;
location / { try_files $uri $uri/ /index.php?$query_string; }
```

PHP requests go to PHP-FPM (`php8.3-fpm` socket on Ubuntu, `php-fpm` on RHEL-family). Reload nginx.

## 4. Scheduler cron (required)

The scheduler drives all automation — EOD reconciliation, deferred accounting, revaluation, month-end close, reports, rescreening. Install as the PHP-FPM user (`www`, `www-data` or `nginx`):

```cron
* * * * * cd /var/www/cems-my && php artisan schedule:run >> /dev/null 2>&1
```

Verify with `php artisan schedule:list`. See [[Artisan Commands]] for the full scheduler map.

## 5. Queue worker (required)

`$schedule->job(...)` entries, audit sealing, sanctions screening and risk rescoring all run through Redis queues. Create `/etc/systemd/system/cems-queue.service`:

```ini
[Unit]
Description=CEMS-MY Laravel queue worker
After=network.target

[Service]
Type=simple
User=www
Group=www
WorkingDirectory=/var/www/cems-my
ExecStart=/usr/bin/php artisan queue:work --queue=high,default,low,compliance,audit --sleep=3 --tries=3 --timeout=120 --backoff=5
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cems-queue
```

## 6. Permissions

```bash
sudo chown -R www:www storage bootstrap/cache
```

(Use the PHP-FPM user for your distro: `www-data` on Ubuntu, `nginx` on RHEL-family.)

## 7. Verify

- `GET /` redirects to `/setup` — complete the 6-step business setup wizard
- `systemctl status cems-queue` — active
- `storage/logs/queue-worker.log` shows jobs being processed
- `GET /health` responds (rate-limited to 60/min)

## Production Hardening Checklist

- Set a strong `REDIS_PASSWORD` and configure Redis `requirepass`
- `APP_DEBUG=false`, `APP_ENV=production`
- Review [[Security]] — MFA enforcement, IP blocking, HSTS, session timeout
- All [[Configuration|threshold overrides]] via environment variables
