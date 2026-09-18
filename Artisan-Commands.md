# Artisan Commands

~56 commands. Key groups below; run `php artisan list` for the full set.

## BNM Reports

```bash
php artisan report:msb2 --date=2026-04-18          # daily transaction summary
php artisan report:lmca --month=2026-03            # monthly LMCA
php artisan report:qlvr --quarter=2026-Q1          # quarterly large value
php artisan report:eod --date=2026-04-18           # end-of-day reconciliation
php artisan report:trial-balance --date=2026-03-31 # accounting trial balance
php artisan report:position-limit                  # daily position limits
```

## Compliance

```bash
php artisan compliance:rescreen      # monthly sanctions rescreening
php artisan monitor:check            # run compliance monitors
php artisan monitor:status           # monitor status
php artisan sanctions:import         # import sanctions list updates
php artisan sanctions:status         # list status
php artisan sanctions:update         # update sanctions lists
php artisan reservation:expire       # release stale stock reservations (24h)
php artisan alert:daily-summary      # send daily alert summary
php artisan alert:send               # send pending alerts
```

## Accounting & Maintenance

```bash
php artisan revaluation:run          # monthly currency revaluation
php artisan accounting:month-end     # month-end close
php artisan audit:rotate             # rotate audit logs
php artisan rotate:audit-logs        # (alias) rotate audit logs
php artisan backup:verify            # verify backups
php artisan archive:reports --days=90 / reports:archive
php artisan cleanup:old-reports      # clean up old report files
```

## Schema Upgrades (Live Databases)

Idempotent installers for schema additions on already-seeded databases — safe to re-run; invoked automatically by the deploy workflow:

```bash
php artisan pools:install-remittances-table   # create pool_remittances if missing
php artisan allocations:install-loaded-balance # add loaded_balance to allocations if missing
php artisan accounting:install-mappings        # seed account mappings if missing
```

DB-audit hardening installers (all idempotent, all in the deploy workflow; pass `--force` non-interactively):

```bash
php artisan db:install-audit-type-fixes       # int -> bigint column normalization;
                                              # currency_positions.branch_id -> nullable bigint
                                              # (NULL = company-wide position, generated branch_key
                                              #  backs the unique constraint)
php artisan db:install-audit-fks              # add 24 missing FKs + supporting indexes,
                                              # with orphan pre-scan (SET NULL / abort on violations)
php artisan db:install-audit-index-cleanup    # drop 33 redundant indexes; each drop is guarded
                                              # by a covering-index + column-list check
php artisan db:install-audit-varchar-sizing   # right-size 63 semantic varchar(255) columns;
                                              # drops/re-adds the 11 currency_code FKs around the
                                              # currencies.code resize (MariaDB error 1833 workaround)
```

## Queues & Ops

```bash
php artisan horizon                  # Horizon dashboard (recommended)
php artisan queue:work redis --queue=high,default,low,compliance,audit --sleep=3 --tries=3
php artisan queue:health             # queue health check
php artisan queue:clear-stuck        # clear stuck queues
php artisan retry:failed-jobs        # retry failed jobs
php artisan ip:blocker               # manage IP blocks
php artisan user:create --role=teller --name="John Doe" --email=john@example.com
php artisan test:notification        # send test notification
```

## Simulation Harness

Black-box HTTP simulation for web and API behavior verification:

```bash
php artisan simulation:issue-token   # issue a Sanctum token for a simulation role
php artisan simulation:run --wave=A --surface=both
php artisan simulation:run --wave=B --surface=web
php artisan simulation:run --wave=C --surface=api
```

## Scheduler Map (`bootstrap/app.php`)

All scheduled entries use `withoutOverlapping()` + `onOneServer()` + per-task log files.

| Frequency | Jobs |
|-----------|------|
| Every 5 min | `transactions:recover`, `transactions:dlq-alert`, `horizon:snapshot` |
| Every 15 min | `reservation:expire`, `confirmation-expire-stale` |
| Hourly | `rates:staleness-check`, `reports:process-schedules` |
| Daily | `report:msb2` 00:05 · `edd-expire` 01:30 · `kyc-expire` 01:45 · `backup:run --type=database` 02:00 · `customer:risk-review` 02:30 · `audit:verify` 03:00 · `sanctions:prune` 04:30 · `security:ip stats` 04:45 · `queue:health-check` 05:30 · `report:position-limit` + `LowStockAlertJob` + case-SLA alerts 06:00 · `backup:monitor` 07:00 · digest 09:00 · `report:eod` 20:00 · `ReconcileDeferredAccountingJob` 21:00 |
| Weekly (Sun) | `report:trial-balance` 01:00 · `SanctionsRescreeningMonitor` + EU + OFAC imports 02:00 · `backup:clean` 03:00 · `backup:run` 03:05 · `audit:rotate` 03:30 · `queue:prune-failed` 04:00 |
| Monthly | LMCA 1st 00:30 · `accounting:month-end` 1st 01:00 · `reports:cleanup` 1st 02:00 · `customer:baseline-backfill` 1st 03:30 · `customers:pep-cessation-review` + `backup:run --filename=monthly-full` 1st 04:00 · `customers:mark-dormant` 2nd 02:30 · `revaluation:run` last day 23:59 |
| Quarterly | `report:qlvr` 1st of Jan/Apr/Jul/Oct 01:00 |
| Yearly | `reports:archive` Jan 1 04:00 |
| Conditional | `rates-auto-fetch` every 2 h (`RATE_AUTO_FETCH_ENABLED`) · `notifications:send-digest` (`notifications.digest.enabled`) |
