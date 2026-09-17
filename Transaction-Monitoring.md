# Transaction Monitoring

Real-time monitoring checks, flag generation, and the monitoring engine.

---

## Monitoring Engine

`MonitoringEngine` runs all registered compliance monitors. Each monitor checks for specific patterns and generates `ComplianceFinding` records.

```
[Transaction Created]
  │
  ▼
MonitoringEngine.run()
  │
  ▼
For each registered monitor:
  │
  ├── VelocityMonitor
  ├── StructuringMonitor
  ├── AggregateTransactionsCheck
  ├── DurationOnHoldCheck
  ├── HoldReasonCheck
  └── RoundTripDetector
  │
  ▼
Findings → FlaggedTransaction + Alert
```

---

## Transaction Checks

`TransactionCheckRegistry` holds all checks. Order is load-bearing.

### 1. Structuring Check

Detects multiple small transactions designed to avoid reporting thresholds.

**How it works:**
- `StructuringRiskService` analyzes recent transaction history.
- Looks for patterns of sub-threshold amounts within a time window.
- Considers same-customer and same-teller patterns.

**Triggered when:** Multiple transactions just below RM 10,000 in a short period.

### 2. Velocity Check

Detects abnormally high transaction frequency.

**How it works:**
- `VelocityRiskService` calculates transaction rate.
- Compares against customer's historical baseline.
- Flags when rate exceeds threshold.

**Triggered when:** Customer transacts significantly more than their normal pattern.

### 3. Aggregate Transactions Check

Detects aggregated transaction volumes exceeding thresholds.

**How it works:**
- Sums transaction amounts over a rolling window.
- Flags when aggregate exceeds reporting threshold.

**Triggered when:** Total transaction volume in window exceeds threshold.

### 4. Duration On Hold Check

Detects transactions pending for too long.

**How it works:**
- Checks `PendingApproval` transactions against time thresholds.
- `warning_hours` (24h) and `critical_hours` (48h) thresholds.

**Triggered when:** Transaction has been pending longer than threshold.

### 5. Hold Reason Check

Evaluates whether a hold reason still applies.

**How it works:**
- Checks if customer KYC is still expired.
- Checks if sanctions match is still active.
- Checks if PEP approval is still pending.

### 6. Round Trip Detector

Detects buy-sell-buy-sell patterns (potential money laundering).

**How it works:**
- `RoundTripDetector` analyzes transaction sequences.
- Looks for rapid buy-then-sell or sell-then-buy of same currency.
- Flags circular flows.

---

## Scheduled Monitors

### Velocity Monitor

`VelocityMonitor` runs as a scheduled job:
- Scans recent transactions for velocity anomalies.
- Generates alerts for high-velocity customers.

### Structuring Monitor

`StructuringMonitor` runs as a scheduled job:
- Analyzes transaction patterns across customers.
- Detects structuring networks.

### Currency Flow Monitor

`CurrencyFlowMonitor` tracks currency movements:
- Monitors buy/sell ratios per currency.
- Detects unusual flow patterns (e.g., all buys, no sells).
- Uses `RoundTripDetector` internally.

### Customer Location Anomaly Monitor

`CustomerLocationAnomalyMonitor` detects:
- Transactions from unexpected geographic locations.
- IP address mismatches with customer profile.
- Cross-border anomalies.

### Counterfeit Alert Monitor

`CounterfeitAlertMonitor` raises alerts for:
- Suspected counterfeit currency denominations.
- Patterns consistent with counterfeit detection.

### Sanctions Rescreening Monitor

`SanctionsRescreeningMonitor` runs weekly:
- Re-screens all active customers.
- Compares against latest sanctions lists.
- Generates alerts for new matches.

---

## Flag Generation Flow

```
[Monitor detects pattern]
  │
  ▼
ComplianceFinding created
  │
  ▼
FlaggedTransaction created
  │
  ├── Transaction status → OnHold (if not already)
  │
  └── Alert created for compliance officer
```

### Flag Status Workflow

```
[Created] → [Open] → [Investigating] → [Cleared]
                                        │
                                   [Confirmed] → [STR Filed]
```

---

## Configuration

Monitor thresholds are configured in `config/thresholds.php` and accessed via `ThresholdService`.

| Key | Default | Meaning |
|-----|---------|---------|
| `structuring_window` | 24 hours | Time window for structuring detection |
| `velocity_threshold` | 10 | Max transactions per window |
| `aggregate_threshold` | 50000 | Aggregate amount threshold (MYR) |
| `hold_warning_hours` | 24 | Pending transaction warning threshold |
| `hold_critical_hours` | 48 | Pending transaction critical threshold |
