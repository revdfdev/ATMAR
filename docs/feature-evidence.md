# Feature Evidence

## Purpose

This document turns the `ATMAR` case study from general claims into concrete dated examples.

The examples below are drawn from real project artifacts and matched against visible repository history. They are anonymized at the product-name level, but they reflect actual tracked work.

## Example 1: Active UI Host Migration Workstream

### Artifact

- root tracker: `right-sidebar-dialog-migration-tracker.md`

### What It Shows

This is a live analysis/planning tracker for an active UI migration workstream.

It demonstrates that the tracker is being used not just to list ideas, but to:

- define scope
- separate planning from implementation authorization
- reference dated supporting trackers
- point to specific live repo files
- document before/after repo evidence

### Dated Evidence Inside The Tracker

The tracker explicitly cites dated supporting examples such as:

- a frontend alignment tracker dated August 6, 2026
- a frontend reference-field tracker dated August 1, 2026
- a planned reporting tracker dated August 6, 2026

That shows the tracker is anchored into an evolving documentation ecosystem rather than standing alone.

### Before / After Repo Evidence Already Recorded

The tracker itself records concrete before/after transitions such as:

- a page-local roster details dialog moving to a host-opened sidebar flow
- a child inline overlay moving into a centralized subdialog host
- large local attendance inspection/correction dialogs moving into centralized overlay-host flows

### Current Repo Evidence

Direct code inspection shows:

- `RosterManagement.tsx` now calls `openSidebar("attendance-roster-details", ...)`
- `RosterDetailsDialog.tsx` now calls `openSubDialog("attendance-roster-assign-shift", ...)`
- `OverlayHostProvider.tsx` mounts both `RightSidebarHost` and `SubDialogHost`
- `overlayHostRegistry.tsx` contains registered host views for:
  - `attendance-roster-details`
  - `attendance-tracker-day-view`
  - `attendance-monthly-daily-correction`
  - `attendance-daily-inout-correction`
  - `attendance-roster-assign-shift`

### Matching Repo History

Relevant frontend commit history for these surfaces includes:

- August 5, 2026: attendance geofencing and overtime admin flows
- August 11, 2026: shift pattern and module registry
- August 12, 2026: fix roster override dialog issue with shift assignment
- August 13, 2026: finish attendance A B F

### Why This Matters For ATMAR

This example shows:

- active work is being tracked in durable project artifacts
- the tracker references specific code surfaces
- the same tracker preserves planning boundary, migration direction, and before/after state

That is exactly the kind of feature continuity `ATMAR` is meant to preserve.

## Example 2: Completed Multi-Mode Execution Tracker

### Artifact

- execution tracker dated August 4, 2026

### What It Shows

This tracker is a strong example of feature-scoped persistent working memory.

It includes:

- date
- scope source
- active scope boundary
- status legend
- completed baseline carried forward
- epic-by-epic completion state
- inline “Memory:” notes describing what each completed item concretely means

### Dated And Structured Evidence

The tracker records:

- completed baseline carried forward from earlier work
- explicit completed items across admin configuration, geofencing rules, management surface completion, runtime consistency, cleanup, and final verification

It ends with a final verification epic that records:

- targeted cross-repo sweeps
- bounded verification actions
- targeted validation command execution

### Why This Matters For ATMAR

This is not just backlog management.

It is a durable checkpoint of:

- what was already done before the current execution window
- what was completed during the tracked work
- how the feature should be resumed or audited later

That is a concrete example of tracker-as-working-memory.

## Example 3: Payroll Live vs Finalized Truth Separation

### Artifact

- tracker dated July 20, 2026

### Problem Captured

The tracker records a specific business-rule and architecture issue:

- live processing truth and archived finalized truth were being mixed in payroll processing and breakdown flows

The tracker then decomposes the solution into:

- source-of-truth separation
- register behavior
- breakdown API behavior
- finalization semantics
- UI changes
- later QA and safety validation

### Why This Tracker Is Strong Evidence

It shows that the project artifacts preserve:

- business rules
- data semantics
- UX implications
- future verification steps

All in one feature-scoped continuity document.

### Matching Repo History

Visible payroll repo history around the same period includes:

- June 28, 2026: payroll baseline completion
- July 20-21, 2026: total deductions fix, variable deduction behavior, payroll correctness
- later July and August: security/scope, attendance-summary tokens, reference fields, shift hours, decimal behavior

This matters because it shows the tracker sits inside an active sequence of real payroll-system delivery rather than isolated documentation.

## Example 4: Repository History As Delivery Evidence

### Frontend

Visible frontend history from June through August 2026 shows sustained work across:

- employee flows
- attendance pages
- payroll pages
- security/access control
- geofencing and overtime
- search and shift-pattern surfaces

### Authorization

Visible auth history shows sustained work across:

- user creation and impersonation
- scoped authorization
- company context expansion
- permissions and access control
- module registry changes
- attendance-related module additions

### Payroll

Visible payroll history shows sustained work across:

- salary assignments
- statutory logic
- exports and filters
- correctness fixes
- attendance-driven tokens
- reference fields
- shift hours
- decimal handling

### Why This Matters

This history does not prove causality on its own, but it strongly supports the claim that:

- the workflow was active during substantial real delivery
- the continuity artifacts were being exercised against real system growth

## External Evaluation Status

Current state:

- there is strong internal project evidence
- there is no documented third-party or controlled external evaluation yet in this repo

That means the case study already has:

- dated examples
- repo evidence
- before/after evidence
- chronology evidence

What it does not yet have is:

- an external evaluator report
- a controlled comparative benchmark

That gap should be understood correctly:

- it is a gap in formal packaging and comparative study
- it is not a gap in whether substantial real work occurred

## Best Current Interpretation

The evidence already supports the following statement:

`ATMAR` was used in the course of substantial real multi-repo software delivery, and the feature trackers, rule layers, and memory artifacts preserve enough dated state that the workflow can be studied as a serious continuity architecture rather than as a speculative documentation habit.
