# User Roles and Permissions

## Organizational Model

```
                    Company
              (Admin, Accountant — consolidated)
              HQ: non-trading, MYR expense float only
              ┌─────────────┴─────────────┐
           Branch A                    Branch B
     Manager, Compliance Officer   Manager, Compliance Officer
        ┌─────┴─────┐                 ┌─────┴─────┐
     Counter A1  Counter A2        Counter B1  Counter B2
      Teller 1    Teller 2          Teller 3    Teller 4
```

**Key rules:**

- **Customers are company-wide** — any teller at any branch can serve any customer.
- **Stock sourcing:** branches hold their own foreign stock (customer buys, setup seed, branch↔branch transfers). HQ holds no trading stock.
- **Stock transfers** are maker/taker: source branch manager creates, destination branch manager approves — no HQ approval step.
- **Petty cash:** per-branch MYR float for branch expenses, posted by the branch manager.
- **Rates:** each branch has its own rate card, set by its manager with no approval requirement.
- **Fiscal year-end:** 31 December (configurable via `FISCAL_YEAR_END_MONTH` / `FISCAL_YEAR_END_DAY`).

## Role Matrix

| Role | Scope | Can | Cannot |
|------|-------|-----|--------|
| **Teller** | Own counter | Create transactions, view own balancing/stock, request stock, request cancellation | Profit, reports, approvals |
| **Manager** | Own branch | Approve cancellations, set branch rates, post branch expenses/petty cash, approve/assign/return teller stock, create/accept stock transfers, manage in-transit stock, EOD sign-off, run branch users/counters/settings | Other branches, create transactions, transaction approvals, reversals |
| **Compliance Officer** | Own branch | Approve/reject/hold all transactions, clear compliance holds, approve cancellations, reverse completed transactions, PEP sign-off, STR filing, KYC verify/reject, EDD, cases | Create transactions |
| **Accountant** | Company-wide | GL, journals, period/fiscal close, consolidation, bank reconciliation, budgets, all financial reports | Create transactions |
| **Admin** | Company-wide | Everything except creating transactions: users, branches, company-wide journals, configuration, audit, role-permission matrix | Create transactions |

## Role Hierarchy (per-domain inclusion)

The `is*()` helpers on `UserRole` define inclusion per domain rather than a single ladder:

- `isAdmin()` is exact
- `isManager()`, `isComplianceOfficer()`, `isAccountant()` all **include Admin**
- `isTeller()` is exact — **admins cannot create transactions** (segregation of duties)

## Branch Scope Enforcement (`branch.scope`)

The `EnsureBranchScope` middleware guards every branch-ops route group (rates, transactions, counters, allocations, stock-cash, stock-transfers, branch-pools, EOD, branch closing):

- **Branch users see only their own branch** — a `branch`/`branch_id` route parameter or bound model pointing at another branch returns **403**.
- **Branch roles must have a branch** — tellers, managers, and compliance officers with no `branch_id` can log in but get **403** on branch-scoped pages. User creation validates `branch_id` as required for branch-scoped roles.
- **Cross-branch users bypass** — roles with `canManageAllBranches` (admin, accountant) are unaffected and may view any branch.

Read-only reference: `/admin/branch-scope` renders the full branch/HQ capability matrix (permission `manage_role_permissions`).

## Enum-Based RBAC + Restrictive Overlay

- All role checks go through `App\Enums\UserRole` and its capability methods (`canApproveTransactions()`, `canViewReports()`, …).
- The `role_permissions` table (managed via `PermissionService`, admin UI at `/admin/role-permissions`) is a **restrictive overlay**: it can revoke a role's built-in capabilities but can never grant beyond the static ceiling.
- Admin is exempt — it operates the matrix.
- Middleware: `role:admin`, `role:manager`, `role:teller` are identity aliases; `role:compliance`, `role:accountant`, `role:accounting`, `role:users` are **module aliases** evaluated through the matrix.

## Segregation of Duties

- Transaction creation is teller-only — no approver can create.
- Cancellation approval requires a **different user** than the requester (same-branch manager or compliance officer).
- Reversing a `Completed` transaction is **compliance-only**.
- `SelfApprovalException` blocks approving your own transaction.

## User Management

```bash
php artisan user:create --role=teller --name="John Doe" --email=john@example.com
```

MFA enrollment is forced on first login for all roles — see [[Security]].
