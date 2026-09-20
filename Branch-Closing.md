# Feature: Branch Closing

## Overview

Branch Closing is a branch-local end-of-day workflow that moves a trading branch through `Initiated -> Settled -> Finalized`. It combines an inline end-of-day reconciliation, custody cleanup, a business-date freeze, and an audited privileged reopen path.

Initiation records the `business_date` and prevents new postings to that date while the workflow is active. Settlement returns teller custody and cancels stale allocation requests without posting journals or moving funds to head office. Finalization archives the checklist and reconciliation snapshot, then leaves the business date closed.

## Execution Flow

1. **Open the closing state**
   - Web: `GET /closing` resolves the user's branch and redirects to `GET /branches/{branch}/closing`.
   - Web: the branch page loads the active workflow, checklist, current reconciliation, latest finalized workflow, and reopen capability.
   - API: `GET /api/v1/branches/{branchId}/closing` delegates to the checklist endpoint and returns the active workflow, checklist, and `can_finalize`.

2. **Initiate the workflow**
   - Web: `POST /branches/{branch}/closing/initiate`.
   - API: `POST /api/v1/branches/{branchId}/closing/initiate`.
   - `BranchClosingService::initiateClosure()` locks the branch row, rejects an existing `Initiated` or `Settled` workflow, rejects a date already frozen, and creates a workflow with `business_date = today` and status `Initiated`.
   - The API returns `409` when another active workflow exists. The web surface redirects back with an error.

3. **Review reconciliation and checklist**
   - The page renders a read-only reconciliation from `EodReconciliationService`: counter session counts, expected and counted closing balances, variances, and large/flagged transaction counts.
   - `getChecklist()` reports:
     - `counters_closed`: no open `CounterSession` exists for the branch.
     - `allocations_returned`: no `Active` `TellerAllocation` exists for the branch.
     - `documents_finalized`: no other non-`Finalized` branch-closing workflow exists for the branch.
   - Reconciliation variances are informational and do not independently block finalization.

4. **Settle custody**
   - Web: `POST /branches/{branch}/closing/settle`.
   - API: `POST /api/v1/branches/{branchId}/closing/settle`.
   - `BranchClosingService::settle()` locks the workflow, is a no-op when already `Settled`, and otherwise requires `Initiated` plus closed counters.
   - It returns every active teller allocation to the branch pool and cancels pending or approved allocation requests with the reason `Cancelled at branch settlement`.
   - It writes the `branch_settled` audit event, then sets status `Settled` and `settlement_at`.
   - Settlement posts no journal entries and performs no pool remittance; branch pool balances remain at the branch.

5. **Finalize the business date**
   - Web: `POST /branches/{branch}/closing/finalize`.
   - API: `POST /api/v1/branches/{branchId}/closing/finalize`.
   - `BranchClosingService::finalize()` locks the workflow, is a no-op when already `Finalized`, and otherwise requires `Settled` plus all checklist items.
   - It updates status to `Finalized`, stamps `finalized_at`, and stores both the checklist results and the current reconciliation snapshot in the workflow's `checklist` JSON column.
   - It writes the `branch_closure_finalized` audit event and refreshes the caller's model instance.

6. **Reopen for corrections**
   - Web only: `POST /branches/{branch}/closing/reopen`.
   - The user must have the effective `canManageAllBranches` capability. The default role matrix grants this to admin and accountant roles, subject to the permission matrix.
   - `BranchClosingService::reopen()` accepts only the latest `Finalized` workflow, records the frozen business date, changes the workflow to `Settled`, clears `finalized_at`, sets `reopened_at`, and writes `branch_closure_reopened`.
   - A reopened workflow is active again; the business date is temporarily writable until the workflow is finalized again. There is currently no API reopen endpoint.

7. **Serialize concurrent postings**
   - `BranchClosureWorkflow::freezesDateForUpdate()` locks the branch's workflow rows before branch-scoped posting checks.
   - The freeze is anchored to the workflow's `business_date`, so a workflow initiated before midnight still closes the intended day if settlement or finalization crosses midnight.

## Core Components

| File Path | Role |
|-----------|------|
| `routes/web.php` | Web entry points, branch scope, and MFA step-up for mutations |
| `routes/api_v1.php` | API v1 closing endpoints and `manage_branch_closing` gate |
| `app/Http/Controllers/BranchClosingController.php` | Web page resolution, actions, redirects, and privileged reopen |
| `app/Http/Controllers/Api/V1/BranchClosingController.php` | JSON state, checklist, settlement, and finalization responses |
| `app/Http/Requests/InitiateBranchClosingRequest.php` | Web initiation permission check |
| `app/Http/Requests/SettleBranchClosingRequest.php` | Web settlement permission check |
| `app/Http/Requests/FinalizeBranchClosingRequest.php` | Web finalization permission check |
| `app/Http/Requests/Api/V1/BranchClosingRequest.php` | API validation, including optional finalization notes |
| `app/Services/Branch/BranchClosingService.php` | State machine, locking, checklist, settlement, finalization, and reopen |
| `app/Models/BranchClosureWorkflow.php` | Status helpers and business-date freeze predicate |
| `app/Enums/BranchClosureStatus.php` | `Initiated`, `Settled`, and `Finalized` values |
| `app/Services/EodReconciliationService.php` | Read-only reconciliation data used by the page and snapshot |
| `app/Services/Branch/TellerAllocationService.php` | Allocation return and cancellation operations |
| `app/Services/AuditService.php` | `system_logs` writes, `audit_trails` mirroring, and audit sealing dispatch |
| `app/Jobs/Audit/SealAuditHashJob.php` | Asynchronous tamper-evident audit hash sealing |
| `resources/views/branch/closing/show.blade.php` | Reconciliation, checklist, progress, and action UI |

## Database Impact

| Data Area | Effect |
|-----------|--------|
| `branches` | Row lock during initiation to serialize concurrent workflow creation |
| `branch_closure_workflows` | Insert on initiation; status/timestamp/checklist updates on settle, finalize, and reopen |
| `branch_closure_workflows.active_workflow_key` | Generated key plus unique index enforces one `Initiated`/`Settled` workflow per branch |
| `counter_sessions` | Read to detect open sessions; closing does not close counters itself |
| `teller_allocations` | Active allocations become `Returned`; pending/approved requests are cancelled during settlement |
| `branch_pools` | Allocation returns and approved-request cancellations restore pool availability through the allocation service |
| `system_logs` | Records `branch_settled`, `branch_closure_finalized`, and `branch_closure_reopened` events |
| `audit_trails` | Receives the entity audit mirror for closing workflow events |
| Journal and remittance tables | No journal entry or pool-remittance record is created by branch closing |

## Edge Cases & Small Details

- **One active workflow per branch:** the generated `active_workflow_key` and branch-row lock prevent concurrent duplicate initiations. Legacy non-finalized rows can still be detected by `documents_finalized`.
- **Checklist names are narrower than they sound:** `documents_finalized` checks sibling closure workflows, not transaction documents; `allocations_returned` checks only active allocations before settlement.
- **Settlement is the cleanup step:** pending and approved allocation requests do not block the checklist, but settlement cancels them so they cannot proceed after close.
- **Finalize cannot skip settlement:** a green checklist is insufficient while the workflow is still `Initiated`; `InvalidStateException` is raised.
- **Idempotent mutations:** repeating `settle()` on `Settled` or `finalize()` on `Finalized` is a no-op; invalid source states are rejected.
- **Freeze timing:** the business date is frozen while a workflow is `Initiated`, `Settled`, or `Finalized` unless it has been reopened. Reopen clears the freeze until finalization.
- **Reconciliation date:** finalization snapshots the reconciliation generated from the current calendar date; the workflow's frozen date remains the date captured at initiation.
- **Permission overlay:** web actions use the effective `ManageBranchClosing` permission, while reopen uses `ManageAllBranches`; an administrator-managed permission matrix can narrow the defaults.
- **MFA and API differences:** web mutations require `mfa.verified`; the current API surface has initiate, checklist, settle, finalize, and show endpoints but no reopen endpoint.
- **Audit sealing:** closing events are written synchronously and hash sealing is delegated to `SealAuditHashJob`, which runs after commit when the queue driver supports it and is covered by retry/sweeper behavior.

### Next Steps

Adjacent features to explore next:

- [[Counter and Till Management]]
- [[Allocation Management]]
- [[Branch Pool Management]]
- [[Reporting]]
- [[Accounting]]

Which of these features should we explore and document next, or is there another entry point you want to provide?
