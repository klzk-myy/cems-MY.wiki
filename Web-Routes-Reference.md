# Web Routes Reference

Complete reference for all web UI routes related to counters, allocations, stock, and branch operations.

## Counter Operations

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/counters` | GET | CounterController@index | manage_counters | List all counters |
| `/counters/create` | GET | CounterController@create | manage_counters | Show create counter form |
| `/counters` | POST | CounterController@store | manage_counters | Create new counter |
| `/counters/{counter}` | GET | CounterController@show | manage_counters | Show counter details |
| `/counters/{counter}/edit` | GET | CounterController@edit | manage_counters | Show edit counter form |
| `/counters/{counter}` | PUT | CounterController@update | manage_counters | Update counter |
| `/counters/{counter}` | DELETE | CounterController@destroy | manage_counters | Delete counter |
| `/counters/{counter}/open` | GET | CounterController@showOpen | manage_counters | Show open counter form |
| `/counters/{counter}/open` | POST | CounterController@open | manage_counters | Open counter session |
| `/counters/{counter}/close` | GET | CounterController@showClose | manage_counters | Show close counter form |
| `/counters/{counter}/close` | POST | CounterController@close | manage_counters | Close counter session |
| `/counters/{counter}/handover` | GET | CounterController@showHandover | manage_counters | Show handover form |
| `/counters/{counter}/handover` | POST | CounterController@handover | manage_counters | Execute handover |
| `/counters/{counter}/status` | GET | CounterController@status | manage_counters | JSON status |
| `/counters/{counter}/history` | GET | CounterController@history | manage_counters | Session history |
| `/counters/{counter}/emergency` | GET | CounterController@showEmergency | manage_counters | Show emergency form |
| `/counters/{counter}/emergency` | POST | CounterController@emergency | manage_counters | Emergency close |

## Allocation Operations (Manager/Admin)

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/allocations` | GET | AllocationController@index | manage_allocations | List all allocations |
| `/allocations/{allocation}` | GET | AllocationController@show | manage_allocations | Show allocation details |
| `/allocations/{allocation}/approve` | POST | AllocationController@approve | manage_allocations | Approve allocation |
| `/allocations/{allocation}/reject` | POST | AllocationController@reject | manage_allocations | Reject allocation |
| `/allocations/{allocation}/return-to-pool` | POST | AllocationController@returnToPool | manage_allocations | Return to pool |

## My Allocations (Teller Self-Service)

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/my-allocations` | GET | AllocationController@myIndex | request_stock | List my allocations |
| `/my-allocations/request` | GET | AllocationController@requestForm | request_stock | Show request form |
| `/my-allocations/request` | POST | AllocationController@submitRequest | request_stock | Submit request |
| `/my-allocations/{allocation}/accept` | POST | AllocationController@accept | request_stock | Accept allocation |
| `/my-allocations/{allocation}/return` | POST | AllocationController@requestReturn | request_stock | Request return |

## Branch Pools (Manager/Admin)

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/branch-pools` | GET | BranchPoolController@index | manage_stock | List branch pools |
| `/branch-pools/{branchPool}` | GET | BranchPoolController@show | manage_stock | Show pool details |
| `/branch-pools/{branchPool}/fund` | POST | BranchPoolController@fund | manage_stock | Fund pool |
| `/branch-pools/{branchPool}/debit` | POST | BranchPoolController@debit | manage_stock | Debit pool |
| `/branch-pools/{branchPool}/remit` | POST | BranchPoolController@remit | manage_stock | Initiate MYR remittance (branch↔HQ) |
| `/branch-pools/remittances/{poolRemittance}/acknowledge` | POST | BranchPoolController@acknowledgeRemittance | manage_stock | Acknowledge remittance receipt |
| `/branch-pools/remittances/{poolRemittance}/cancel` | POST | BranchPoolController@cancelRemittance | manage_stock | Cancel pending remittance |

## Stock Cash (Manager/Admin)

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/stock-cash` | GET | StockCashController@index | manage_stock | List positions |
| `/stock-cash/position/{position}` | GET | StockCashController@showPosition | manage_stock | Show position |
| `/stock-cash/till-report` | GET | StockCashController@tillReport | manage_stock | Till report |
| `/stock-cash/reconciliation` | GET | StockCashController@reconciliationReport | manage_stock | Reconciliation |
| `/stock-cash/open` | POST | StockCashController@openTill | manage_stock | Open till |
| `/stock-cash/close` | POST | StockCashController@closeTill | manage_stock | Close till |

## Stock Transfers (Manager/Admin)

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/stock-transfers` | GET | StockTransferController@index | manage_stock_transfers | List transfers |
| `/stock-transfers/create` | GET | StockTransferController@create | manage_stock_transfers | Create transfer form |
| `/stock-transfers` | POST | StockTransferController@store | manage_stock_transfers | Store transfer |
| `/stock-transfers/{id}` | GET | StockTransferController@show | manage_stock_transfers | Show transfer |
| `/stock-transfers/{id}/approve-bm` | POST | StockTransferController@approveBm | manage_stock_transfers | Branch manager approve |
| `/stock-transfers/{id}/dispatch` | POST | StockTransferController@dispatch | manage_stock_transfers | Dispatch |
| `/stock-transfers/{id}/receive` | POST | StockTransferController@receive | manage_stock_transfers | Receive |
| `/stock-transfers/{id}/complete` | POST | StockTransferController@complete | manage_stock_transfers | Complete |

## EOD Dashboard (Manager/Admin)

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/eod` | GET | DashboardController@eod | manage_eod | EOD dashboard |

## Branch Closing (Manager/Admin)

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/closing` | GET | BranchClosingController@index | manage_branch_closing | Resolve user's branch → per-branch page |
| `/branches/{branch}/closing` | GET | BranchClosingController@show | manage_branch_closing | Show Day Close (recon + workflow) |
| `/branches/{branch}/closing/initiate` | POST | BranchClosingController@initiate | manage_branch_closing | Initiate closing |
| `/branches/{branch}/closing/settle` | POST | BranchClosingController@settle | manage_branch_closing | Settle (custody return, no journals) |
| `/branches/{branch}/closing/finalize` | POST | BranchClosingController@finalize | manage_branch_closing | Finalize — freezes the business date |
| `/branches/{branch}/closing/reopen` | POST | BranchClosingController@reopen | manage_branch_closing + canManageAllBranches | Audited reopen of a frozen day |

All branch-closing routes also carry the `branch.scope` middleware.

## Administration

| Route | Method | Controller | Permission | Description |
|-------|--------|------------|------------|-------------|
| `/admin/branch-scope` | GET | BranchScopeController@index | manage_role_permissions + mfa.verified | Read-only branch/HQ scope matrix |

## Missing Sidebar Navigation Links

The following routes have working controllers and views but are **missing from the sidebar navigation** (`resources/views/components/navigation.blade.php`):

| Feature | Route | Status |
|---------|-------|--------|
| **Branch Pools** | `branch-pools.index` | ❌ No nav link |
| **EOD Dashboard** | `eod.dashboard` | ❌ No nav link |
| **Branch Closing** | `closing.show` | ❌ No nav link |

Users must navigate directly via URL to access these features. To fix, add to `$navItems` array:

```php
'branch-pools' => ['route' => 'branch-pools.index', 'label' => 'Branch Pools', 'icon' => '...'],
'eod' => ['route' => 'eod.dashboard', 'label' => 'End of Day', 'icon' => '...'],
```
## Updated Navigation Links (Fixed)

The following routes were missing from the sidebar navigation and have been added:

| Route | Permission | Status |
|-------|------------|--------|
| **Branch Pools** | `branch-pools.index` | ✅ Now in nav |
| **End of Day** | `eod.dashboard` | ✅ Now in nav |
| **Branch Closing** | `closing.show` | ✅ Now in nav |

## Updated Role Permissions

The following permissions have been added to the **Compliance Officer** role:

| Permission | Description |
|------------|-------------|
| `view_risk_dashboard` | View the customer risk dashboard and trends |
| `manage_risk_screening` | Trigger portfolio-wide customer risk rescreening |
| `manage_sanctions` | Import and maintain sanctions list entries |
| `manage_customers` | Close customer accounts and perform customer maintenance |

## Complete Compliance Routes

| Route | Method | Permission | Description |
|-------|--------|------------|-------------|
| `/compliance` | GET | access_compliance | Compliance dashboard |
| `/compliance/alerts` | GET | access_compliance | Alert list |
| `/compliance/alerts` | POST | access_compliance | Bulk alert operations |
| `/compliance/alerts/{id}` | GET | access_compliance | Alert detail |
| `/compliance/alerts/{id}/assign` | POST | access_compliance | Assign alert |
| `/compliance/alerts/{id}/resolve` | POST | access_compliance | Resolve alert |
| `/compliance/flags/{id}/assign` | PATCH | access_compliance | Assign flag |
| `/compliance/flags/{id}/resolve` | PATCH | access_compliance | Resolve flag |
| `/compliance/pep-approvals` | GET | access_compliance | PEP approval list |
| `/compliance/pep-approvals/{id}/approve` | POST | access_compliance | Approve PEP |
| `/compliance/pep-approvals/{id}/reject` | POST | access_compliance | Reject PEP |
| `/compliance/cases` | GET | access_compliance | Case list |
| `/compliance/cases` | POST | access_compliance | Create case |
| `/compliance/cases/{id}` | GET | access_compliance | Case detail |
| `/compliance/cases/{id}/notes` | POST | access_compliance | Add case note |
| `/compliance/cases/{id}/documents` | POST | access_compliance | Upload case document |
| `/compliance/cases/{id}/escalate` | POST | access_compliance | Escalate case |
| `/compliance/str` | GET | access_compliance | STR list |
| `/compliance/str` | POST | access_compliance | Create STR |
| `/compliance/str/{id}` | GET | access_compliance | STR detail |
| `/compliance/str/{id}/submit` | POST | access_compliance | Submit STR to BNM |
| `/compliance/edd` | GET | access_compliance | EDD list |
| `/compliance/edd/{id}` | GET | access_compliance | EDD detail |
| `/compliance/edd/{id}/approve` | POST | access_compliance | Approve EDD |
| `/compliance/edd/{id}/reject` | POST | access_compliance | Reject EDD |
| `/compliance/sanctions` | GET | manage_sanctions | Sanctions list management |
| `/compliance/sanctions/import` | POST | manage_sanctions | Import sanctions list |
| `/compliance/sanctions/{id}` | DELETE | manage_sanctions | Delete sanctions entry |
| `/compliance/screening` | GET | access_compliance | Screening results |
| `/compliance/screening/{customer}` | GET | access_compliance | Customer screening |
| `/compliance/risk-dashboard` | GET | view_risk_dashboard | Risk dashboard |
| `/compliance/risk-dashboard/customer/{id}` | GET | view_risk_dashboard | Customer risk profile |
| `/compliance/risk-dashboard/trends` | GET | view_risk_dashboard | Risk trends |
