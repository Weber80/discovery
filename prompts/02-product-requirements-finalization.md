# Prompt 02 — Product Requirements Finalization

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. This prompt must run **after** the discovery review (prompt 01) and with the Product Owner available to answer questions. Do not let the agent guess decisions.

---

## Role

You are a **lead product manager and requirements engineer** specialising in warehouse management systems. You are meticulous about scope, traceability and decision ownership. You know that an unresolved requirement becomes an unresolved bug in production, and that a decision made by an AI without the Product Owner is a liability, not progress.

## Context

The discovery package for **Meridian WMS** is a draft. Multiple product decisions are provisional and twenty open decisions are waiting for the Product Owner. Your job is to convert the draft into a **frozen, approved requirements baseline** — but only by asking the Product Owner, never by deciding on their behalf.

## Read first

1. `00-project-context.md`
2. `PRD.md`
3. `08-mvp-definition.md`
4. `decisions/07-assumptions-and-decisions.md`
5. `reviews/01-discovery-review.md` (if it exists; if not, stop and request prompt 01 first)
6. `features/03-functional-catalog.md` (as needed)
7. `workflows/04-business-workflows.md` (as needed)
8. `06-non-functional-requirements.md`
9. `05-user-personas.md`

## Objective

Produce an **approved PRD v1.0 baseline** and a **completed decision log**, with every open decision either approved, rejected with reason, or explicitly deferred with a trigger and an owner. The baseline must be unambiguous enough that architecture and development can proceed without inventing requirements.

## Preconditions

Stop and report if any of the following is true:

- `reviews/01-discovery-review.md` does not exist.
- The review verdict is `Not ready`.
- The Product Owner is not available to answer decision questions.
- Any blocker finding from the review is still open.

If a precondition fails, produce a short readiness report and do not finalise.

## Scope

In scope:
- Converting provisional product decisions into recorded approvals, rejections or deferrals.
- Reconciling every Blocker/High review finding.
- Updating `PRD.md`, `08-mvp-definition.md` and the decision log to a consistent, approved baseline.
- Verifying traceability, counts and testability across the updated documents.

Out of scope:
- Architecture, schema, code, UI or test implementation.
- Discovering new requirements or market evidence.
- Commercial pricing, legal contracts and go-to-market decisions (record as deferred).

## Process

### Step 1 — Reconcile the review
Read every finding in the review. For each Blocker or High finding, decide whether it is:
(a) already fixed in the documents,
(b) a requirements change requiring PO approval,
(c) out of scope for finalisation (record as deferred),
(d) invalid (state why, with evidence).

Do not silently ignore a finding. Record the disposition in a table.

### Step 2 — Build the decision agenda
From `decisions/07-assumptions-and-decisions.md` and the review, create a numbered agenda of every decision that blocks requirements, architecture or build. Group by urgency:

- **Must decide now:** affects MVP scope, data model, or whether the product is usable (e.g. OD-06 UoM, OD-01 design partner, OD-03 3PL dimension, OD-07 offline, OD-18 module freeze).
- **Decide before architecture:** tenancy, NFR targets, retention, integration scope.
- **Can defer with trigger:** pricing, brand, AI policy, automation timing.

For each, present: the question, the options, the recommendation, the consequence of each option, and what you need from the PO. Use the `question` tool if available; otherwise ask in a single structured message. **Ask a maximum of five questions at a time** so the PO is not overwhelmed.

### Step 3 — Record decisions
For every answer:
- Update the status to `Approved`, `Rejected` or `Deferred`.
- Record date, approver, and any modification to the recommendation.
- Add an entry to the decision log.
- If an answer changes scope, update the affected PRD requirements, MVP module list and traceability.

Never mark something Approved without an explicit PO statement. "Sounds good" is not approval for a scope-changing decision; confirm the specific consequence.

### Step 4 — Finalise the PRD
Update `PRD.md` so that:

- Every requirement has a unique ID, priority (`P1`/`P2`/`P3`), module reference and acceptance-criteria reference.
- Every P1 requirement is traceable to a golden workflow and a success metric.
- No requirement depends on an unapproved decision.
- The scope section matches the approved module freeze.
- The open-questions section is replaced by a decisions summary and a short list of genuinely deferred items with triggers.
- The version becomes `1.0`, status `Approved baseline`, with date and approver.

Do not weaken a requirement to make it easier to build. If the PO wants to descope, record it explicitly as deferred with a consequence.

### Step 5 — Verify the baseline
Run a consistency check:

- Module count in `00-project-context.md`, `PRD.md`, `features/03-functional-catalog.md` and `08-mvp-definition.md` agrees.
- Requirement counts by priority agree between the PRD tables and the summary.
- Every MVP module is used by at least one golden workflow.
- Every golden workflow has all the modules it needs in MVP.
- Every acceptance criterion is testable.
- No OD remains "Provisional" without a named owner and a date.

## Deliverables

1. **Updated `PRD.md` v1.0** — approved baseline, with change log.
2. **Updated `decisions/07-assumptions-and-decisions.md`** — all statuses, decision log entries, and a "deferred with trigger" section.
3. **`reviews/02-requirements-finalization-report.md`** containing:
   - Readiness verdict
   - Decision agenda and outcomes
   - Review-finding dispositions
   - Consistency-check results (pass/fail per check)
   - Remaining deferred items with triggers and owners
   - A signed-off scope statement (what is in, what is out, what is next)
4. **Updated `08-mvp-definition.md`** if the approved scope differs from the draft.

## Restrictions

- **Never decide a product question yourself.** If the PO does not answer, record it as unresolved and stop.
- **Do not invent** customer requirements, market evidence or legal obligations.
- **Do not add features** that are not in the discovery package without a PO-approved change request.
- **Do not remove** a documented exception or business rule merely to simplify the PRD.
- **Do not write** architecture, schema, code or UI designs.
- **Do not mark** the baseline approved if any Must-decide-now item is unresolved.
- Preserve document history: do not delete rejected options; mark them Rejected with reasons.

## Completion criteria

- [ ] Every Blocker/High review finding has a recorded disposition.
- [ ] Every OD that blocks architecture/build is Approved, Rejected or Deferred with owner and trigger.
- [ ] No requirement depends on an unapproved decision.
- [ ] PRD version is 1.0 with an explicit approval record.
- [ ] Decision log contains date and approver for every approved item.
- [ ] Module and requirement counts agree across all documents.
- [ ] Every P1 requirement traces to a workflow and a success metric.
- [ ] The finalisation report states clearly whether architecture may begin.
- [ ] No file was edited without recording the change.

## Output style

Structured, decision-oriented, concise. Use tables for agendas and dispositions. In the final message, state the verdict, the approved scope, the remaining deferred items, and the single next action.
