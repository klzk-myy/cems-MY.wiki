# Transaction Entry

How to process buy and sell foreign currency transactions with customers.

---

## Types of Transactions

| Type | Customer... | Branch... | Your Till... |
|------|-------------|-----------|--------------|
| **Buy** | Sells FX to you | Pays MYR | FX balance ↑, MYR balance ↓ |
| **Sell** | Buys FX from you | Receives MYR | FX balance ↓, MYR balance ↑ |

---

## Buying FX from a Customer

A customer brings you USD 1,000. Your branch buys at rate 4.19.

### Step-by-Step

1. Navigate to **Transactions** → **New Transaction**.
2. Select **Buy** as the transaction type.
3. Select the customer from the list (or create a new customer).
4. Select **USD** as the currency.
5. Enter `1000.00` as the foreign amount.
6. The system displays the **exchange rate** (e.g., 4.1900).
7. The system calculates the **MYR amount** (1000 × 4.19 = 4,190.00).
8. Confirm the amount with the customer.
9. Submit.

### What Happens Behind the Scenes

```
1. System validates:
   - Customer KYC is verified (not blocked)
   - Customer is not on sanctions list
   - Transaction is below your daily limit
   - No structuring detected (multiple small transactions to avoid reporting)

2. StockReservation created:
   - Locks 1,000 USD in the branch position
   - Prevents two tellers from selling the same notes

3. Transaction status:
   - Below auto-approve threshold → Completed immediately
   - Above threshold → PendingApproval (needs compliance/manager approval)

4. On approval:
   - Your till balance: USD +1,000, MYR −4,190.00
   - Your allocation current_balance: unchanged (buy adds to your float)
   - Branch currency_position: quantity +1,000
```

---

## Selling FX to a Customer

A customer wants to buy USD 500. Your branch sells at rate 4.21.

### Step-by-Step

1. Navigate to **Transactions** → **New Transaction**.
2. Select **Sell** as the transaction type.
3. Select the customer.
4. Select **USD** as the currency.
5. Enter `500.00` as the foreign amount.
6. The system displays the **exchange rate** (e.g., 4.2100).
7. The system calculates the **MYR amount** (500 × 4.21 = 2,105.00).
8. Confirm the amount with the customer.
9. Collect MYR 2,105.00 from the customer.
10. Hand USD 500 to the customer.
11. Submit.

### What Happens Behind the Scenes

```
1. System validates:
   - Customer KYC is verified
   - Customer is not a PEP without approval
   - Your allocation has sufficient USD (current_balance ≥ 500)
   - Transaction does not exceed your daily limit
   - No sanctions match

2. Your allocation current_balance: 1,500 → 1,000 (decreased)
3. Your allocation daily_used_myr: +2,105.00

4. StockReservation created (locks 500 USD until approval)

5. On approval:
   - Your till balance: USD −500, MYR +2,105.00
   - Branch currency_position: quantity −500
```

---

## Auto-Approval vs Manual Approval

| Condition | Result |
|-----------|--------|
| Amount < auto-approve threshold AND no compliance flags | **Completed** immediately |
| Amount ≥ auto-approve threshold | **PendingApproval** — needs compliance/manager |
| Compliance flag raised | **PendingApproval** — needs compliance clearance |

The auto-approve threshold is configured in `config/transactions.php`.

---

## Held Transactions

A transaction may be held for:

| Hold Reason | Who Clears It |
|-------------|---------------|
| **High amount** (above threshold) | Compliance officer or manager |
| **PEP customer** | Compliance officer |
| **Sanctions match** | Compliance officer |
| **KYC expired** | Compliance officer (after customer re-verifies) |
| **Structuring detected** | Compliance officer |
| **CDD review required** | Compliance officer |

### Clearing a Hold

Compliance officers:
1. Navigate to the flagged transaction.
2. Review the hold reason.
3. Approve or reject the transaction.

---

## Idempotency

If a transaction submission fails due to network issues, you can safely resubmit. The system uses idempotency keys to prevent duplicate transactions.

---

## Reversing a Transaction

Only compliance officers can reverse **completed** transactions. This is an auditable action that creates a reversing journal entry.

---

## Transaction Receipts

After a transaction completes, a receipt is generated with:
- Transaction reference number
- Date and time
- Customer name
- Transaction type (buy/sell)
- Currency and amount
- Exchange rate
- MYR equivalent
- Teller name and counter

Customers can verify receipts via the public verification URL (QR code on receipt).