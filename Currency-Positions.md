# Currency Positions

How branch and teller currency positions differentiate per branch and per currency.

## USD Account Types

For USD specifically, the system uses dedicated GL accounts:

| Mapping Key | Account Code | Name | Type | Purpose |
|-------------|-------------|------|------|---------|
| `cash.USD` | **1001** | Cash - USD | **Asset** | USD cash balance in the vault |
| `inventory.USD` | **2001** | Forex Inventory (USD) | **Asset** | USD physical stock held for trading |

These are resolved dynamically by `AccountMappingService::forCurrency('cash', 'USD')` and `forCurrency('inventory', 'USD')`.

## Shared Accounts Used in USD Postings

Every USD transaction also touches these general accounts:

| Mapping Key | Account Code | Name | Type | When Used |
|-------------|-------------|------|------|-----------|
| `cash.myr` | **1000** | Cash - MYR | Asset | MYR leg of every buy/sell |
| `cash.petty` | **1050** | Petty Cash | Asset | Branch expense credit leg |
| `revenue.forex` | **5000** | Forex Trading Revenue | Revenue | Sell-side gain on FX sales |
| `loss.forex` | **6001** | Forex Loss | Expense | Sell-side loss on FX sales |
| `revaluation.position` | **2000** | Foreign Currency Inventory | Asset | Revaluation position leg |
| `revaluation.gain` | **5100** | Revenue - Revaluation Gain | Revenue | Unrealized FX gain |
| `revaluation.loss` | **6100** | Revaluation Loss | Expense | Unrealized FX loss |
| `suspense.hq` | **2300** | Inter-Branch Clearing | Asset | Branch settlement |

**Total: 2 USD-dedicated accounts + 8 shared accounts = 10 distinct accounts USD flows through.**

## Per-Branch Differentiation

The GL account codes (1001, 2001) are **shared globally**. Branch differentiation happens through:

### 1. GL Balances: `account_ledger.branch_id`

Every journal line is stamped with `branch_id`. To get a branch's USD cash balance:

```sql
SELECT SUM(debit - credit) FROM account_ledger
WHERE account_code = '1001' AND branch_id = 1;  -- KL02's USD balance
```

### 2. Currency Stock: `currency_positions` (unique per branch+currency)

```sql
Unique constraint: (currency_code, branch_key)
-- branch_id is a nullable unsigned bigint FK to branches.id:
--   numeric value = branch-owned position
--   NULL          = company-wide position (replaces the legacy 'HQ' sentinel)
-- branch_key is a generated column IFNULL(branch_id, 0) so NULL rows stay unique.

currency_positions:
┌───────────────┬──────────┬──────────┬───────────────┐
│ currency_code │ branch_id│ quantity │ average_cost  │
├───────────────┼──────────┼──────────┼───────────────┤
│ USD           │ 8        │ 5000.00  │ 4.20000000    │
│ USD           │ 12       │ 3000.00  │ 4.18000000    │
│ USD           │ NULL     │ 0.00     │ 0.00000000    │
└───────────────┴──────────┴──────────┴───────────────┘
```

Each branch holds its own row for USD with independent `quantity`, `average_cost`, `current_rate`, `unrealized_gain_loss`. Company-wide reads (`getTotalPnl()`, `getAllPositions(null)`) match `branch_id IS NULL`.

### 3. Exchange Rates: `exchange_rates` (unique per branch+currency)

```sql
Unique constraint: (branch_id, currency_code)

exchange_rates:
┌──────────┬──────────────┬───────────┬────────────┐
│ branch_id│ currency_code│ rate_buy  │ rate_sell  │
├──────────┼──────────────┼───────────┼────────────┤
│ 1 (KL02) │ USD          │ 4.19000000│ 4.21000000 │
│ 2 (PNG01)│ USD          │ 4.18000000│ 4.22000000 │
│ NULL     │ USD          │ 4.19500000│ 4.20500000 │
└──────────┴──────────────┴───────────┴────────────┘
```

- Each branch manager sets their own USD buy/sell rates
- `branch_id = NULL` → company-wide fallback rate (HQ card)

### 4. Branch Pool: `branch_pool` (unique per branch+currency)

Each branch has its own USD pool for teller allocation.

### 5. Transactions: `transactions.branch_id`

Every transaction references the acting teller's branch.

## Summary: Where Branch USD Differentiation Happens

| Concern | Table | Mechanism |
|---------|-------|-----------|
| GL balance (Cash - USD 1001) | `account_ledger` | `branch_id` column |
| GL balance (Inventory - USD 2001) | `account_ledger` | `branch_id` column |
| Physical stock position | `currency_positions` | unique (currency_code, branch_id) |
| FX revaluation P&L | `account_ledger` | `branch_id` column |
| Buy/sell rates | `exchange_rates` | unique (branch_id, currency_code) |
| Teller-allocated pool | `branch_pool` | unique (branch_id, currency_code) |
| Transaction history | `transactions` | `branch_id` column |

**The GL accounts themselves (1001, 2001) are shared** — branch differentiation is at the `account_ledger` line level via `branch_id`. The operational tables use direct row-per-branch keying.