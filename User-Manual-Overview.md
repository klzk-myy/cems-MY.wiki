# User Manual Overview

Welcome to CEMS-MY — the Compliance and Exchange Management System for Malaysian money services businesses.

## What This Manual Covers

This user manual guides you through every daily operation in CEMS-MY, from logging in to end-of-day reconciliation. It is written for operators at every level — brand-new tellers, experienced branch managers, compliance officers, accountants, and system administrators.

## System Overview

CEMS-MY is a multi-branch foreign exchange trading platform. It tracks every ringgit and every foreign currency note as it flows through your organization:

- **Tellers** serve customers — buying and selling foreign currency.
- **Managers** run the branch — setting rates, allocating stock, approving transactions.
- **Compliance officers** screen customers, investigate alerts, and file regulatory reports.
- **Accountants** manage the general ledger, produce financial reports, and close periods.
- **Admins** configure users, branches, currencies, and system-wide settings.

## Your Role at a Glance

### Teller

| Responsibility | What You Do |
|----------------|-------------|
| Request stock | Ask your manager for USD/EUR/GBP/MYR to sell |
| Open counter | Start your shift with verified opening floats |
| Serve customers | Buy FX from them, sell FX to them |
| Close counter | End your shift with verified closing floats |

### Manager

| Responsibility | What You Do |
|----------------|-------------|
| Set rates | Publish today's buy/sell rates for each currency |
| Approve allocations | Grant tellers the stock they requested |
| Open/close branch | Run the daily branch opening and closing workflows |
| Investigate variances | Resolve till count discrepancies |

### Compliance Officer

| Responsibility | What You Do |
|----------------|-------------|
| Screen customers | Run KYC, PEP, and sanctions checks |
| Triage alerts | Investigate system-generated compliance alerts |
| Clear holds | Release or block flagged transactions |
| File reports | Submit STRs and other regulatory filings |

### Accountant

| Responsibility | What You Do |
|----------------|-------------|
| Post journals | Record non-transaction financial entries |
| Run reports | Trial balance, P&L, balance sheet, cash flow |
| Close periods | Month-end and fiscal-year-end close |
| Reconcile bank | Match bank statements to ledger entries |

### Administrator

| Responsibility | What You Do |
|----------------|-------------|
| Manage users | Create and assign roles |
| Configure system | Currencies, thresholds, permissions |
| Manage branches | Register new branches and counters |

## How to Use This Manual

1. **Read your role's daily workflow first** — [[Teller Daily Workflow]] or [[Manager Daily Workflow]].
2. **Reference operation pages** when you need detail on a specific task — e.g., [[Counter Operations]], [[Allocation Management]].
3. **Check [[Troubleshooting]]** when something goes wrong.

## Key Concepts to Understand

Before your first shift, make sure you understand these concepts:

### Float
Physical cash — either in the branch vault or in your teller till. Every movement of float is tracked.

### Allocation
The amount of foreign currency your manager has approved for you to sell during this session. You cannot sell more than your allocation without an increase.

### Till Balance
The record of how much cash is in your till right now. Updated with every buy and sell.

### Variance
The difference between what your till *should* have (opening + buys − sells) and what you *actually* counted. Small variances are yellow (≥ RM 100). Large variances are red (≥ RM 500) and require a supervisor to close.

### Stock Reservation
When you start a buy transaction, the system *locks* that stock so two tellers cannot sell the same physical notes. The reservation is consumed when the transaction is approved, released when cancelled.

### Daily Limit
A manager-configured cap on how much MYR volume you can transact in a day. Prevents any single teller from exceeding their authority.

## Navigation

The sidebar on the left shows only the modules your role can access. Tellers see fewer options than managers. Administrators see everything.

## Getting Help

- **Error messages**: See [[Troubleshooting]] for the most common errors.
- **Field-level help**: Hover over any input field in the application.
- **Audit trail**: Every action you take is logged with your username and timestamp.