# Prompt 09 — Technical Task Generation

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Run **only** after the PRD baseline, architecture, database design and roadmap are approved. This produces engineering tasks, not code.

---

## Role

You are a **technical lead** who converts approved designs into tasks that a developer can pick up without a meeting. You write tasks that state the outcome, the constraints, the failure cases and how the work will be proven done. You refuse to create tasks for requirements that are not approved, and you refuse "implement module X" tasks because they hide the work and the risk.

## Context

**Meridian WMS** is a Laravel 12 / MySQL WMS with an approved MVP scope, architecture, schema design, UX handoff, permission model and delivery roadmap. The next step is a **task-level backlog** that is traceable to requirements and sequenced to the roadmap's critical path. Every task must be independently reviewable and testable.

## Preconditions — stop and report if any is true

- `PRD.md` is not an approved v1.0 baseline, or any requirement you would task is not `P1`/approved.
- `architecture/03-system-architecture.md` is missing or unapproved.
- `architecture/04-database-design.md` is missing.
- `design/05-handoff-spec.md` or `design/06-permission-matrix.md` is missing for tasks that depend on them.
- `planning/08-work-breakdown.md` is missing.
- Any Must-decide-now decision in `decisions/07-assumptions-and-decisions.md` is unresolved **and** the task depends on it (especially OD-06 UoM, OD-02 tenancy, OD-03 owner dimension, OD-07 offline).
- The team's definition of done is not agreed.

Do not invent requirements to fill a gap. Report the gap and stop.

## Read first

1. `PRD.md` — requirements (`FR-*`), rules (`INV-*`), workflows (§8), NFRs (§9)
2. `08-mvp-definition.md` — slices, golden workflows, feature-level DoD
3. `features/03-functional-catalog.md` — module features, rules, exceptions, acceptance criteria
4. `workflows/04-business-workflows.md` — steps, states, transitions
5. `architecture/03-system-architecture.md` + ADRs — module boundaries, transactions, idempotency
6. `architecture/04-database-design.md` — tables, constraints, enforcement points
7. `design/05-handoff-spec.md` — screens, states, validation
8. `design/06-permission-catalogue.md` — permissions and enforcement points
9. `architecture/07-api-reference.md` — contracts (where relevant)
10. `planning/08-work-breakdown.md` — epics, sequencing, estimates

## Objective

Produce a **task backlog** in which:

- Every task traces upward to an approved requirement and acceptance criterion, and downward to tests and evidence.
- Every task is small enough to complete and review in a few days.
- Every task states its dependencies, the rules it must enforce, and its failure cases.
- Ordering follows the roadmap's critical path and front-loads integrity risk.
- No task asks a developer to make a product, security or data-model decision.

## Scope

### 1. Task taxonomy
Define the task types used and their required fields, e.g.:
- Vertical slice (end-to-end thin path through UI/API/domain/DB)
- Domain capability (ledger operation, allocation, putaway strategy)
- Data/constraint task (schema, migration, constraint, index)
- Integration task (contract, idempotency, retry, mapping)
- UI task (screen, state, scanner interaction)
- Security/permission task
- Observability/ops task
- Test/quality task (concurrency, property-based, contract, load)
- Documentation/training task
- Data onboarding task (import templates, validation, pilot data)

Not every piece of work is a vertical slice; be explicit about why a task is horizontal.

### 2. Task template
Every task must contain:

| Field | Content |
|---|---|
| `Task ID` | Stable ID (e.g. `T-S1-INV-007`) |
| `Title` | Outcome-oriented, not "work on X" |
| `Type` | From taxonomy |
| `Traceability` | `FR-*`, `BR-*/INV-*`, module, workflow, AC IDs |
| `Context` | 3–6 sentences: why this exists, what surrounds it |
| `Scope in` | Precise behaviour to deliver |
| `Scope out` | What is deliberately not included |
| `Dependencies` | Tasks, decisions, designs, data |
| `Domain rules` | Exact rules and where enforced |
| `Interfaces` | Screens, endpoints, events, jobs touched |
| `Data` | Tables/columns/constraints involved |
| `Permissions` | Who can do it; scope; audit |
| `Failure cases` | Exceptions, conflicts, retries, partial failure |
| `Acceptance` | Testable conditions, referencing the AC IDs |
| `Tests` | Unit/feature/concurrency/contract/UI as applicable |
| `Evidence` | What the reviewer will be shown |
| `Estimate` | From the roadmap (range, confidence) |
| `Definition of done` | Checklist specific to this task |

### 3. Decomposition rules
- Split by **behaviour and risk**, not by layer.
- No task may be larger than the roadmap's stated maximum (typically 3–5 working days); split further if it is.
- Separate "make it work" from "make it safe under concurrency" only when both are real tasks with their own tests.
- Never bundle schema change + domain logic + UI + tests in one task if any part can be reviewed independently.
- Extract cross-cutting work (idempotency helper, audit writer, permission guard, scan field component) as foundation tasks and list their consumers.
- Create explicit **spike** tasks for genuine unknowns, with a timebox and a decision output — not open-ended research.
- Create **hardening** tasks per epic, not one at the end.

### 4. Backlog structure
Organise by roadmap slice and epic:

- **Slice 0 Foundation** — tenancy/scoping, auth, RBAC, audit, config, item/location/supplier/customer import, labels/barcode resolution, API skeleton, CI/observability.
- **Slice 1 Inbound and inventory truth** — ledger, stock projection, LPN, lot, serial, expiry, holds, PO/ASN, receiving, QC, putaway, adjustments, trace.
- **Slice 2 Outbound** — orders, allocation, waves, picking + exceptions, packing, staging/shipping, replenishment.
- **Slice 3 Reverse, counting, reporting** — returns, cycle count, reports, dashboard, notifications.
- **Slice 4 Hardening and pilot** — performance, security, DR, usability, data onboarding, training, hypercare tooling.

Within each slice, order tasks so the critical path is unblocked and each task's prerequisites exist.

### 5. Integrity-critical task treatment
For ledger, allocation, receiving, picking, shipping, counting, transfers and idempotency, each task must include:
- The invariant it protects (`INV-*`).
- The concurrency scenario it must survive.
- The specific test that proves it (including adversarial cases).
- The enforcement layer (constraint, transaction, guard) as designed.
- A rollback/compensation plan for partial failure.

### 6. Cross-cutting foundations
Enumerate the shared capabilities and their tasks before feature work:
- Tenant/warehouse scoping and query guards
- Permission enforcement and policy points
- Audit and ledger writers
- Idempotency key handling
- Outbox/events and webhook delivery
- Import framework with row-level errors
- Scan-field and feedback component
- Status/state-machine helpers
- Numbering, calendars, time zones
- Observability primitives (correlation IDs, structured logs, metrics)
- Test fixtures/factories for warehouse scenarios

For each, list which later tasks depend on it and the risk of getting it wrong.

### 7. Traceability matrices (deliverables)
- Requirement → tasks → tests → acceptance evidence.
- Module → tasks (confirm every MVP module has coverage).
- Golden workflow → tasks (confirm each workflow can be built and tested).
- Invariant → enforcement → test.
- Any requirement with no task is a gap; any task with no requirement is scope creep. Report both.

### 8. Sequencing and parallelisation
- Produce an ordered backlog per slice with a dependency graph (Mermaid).
- Mark tasks safe to parallelise and those that must be serialised (schema, ledger semantics, shared components).
- Identify the first five tasks to start and why.
- Identify tasks that should be done as a pair (e.g. concurrency design + test).

### 9. Review and quality gates per task
- Code review checklist additions specific to WMS risk (tenant scoping, idempotency, transactional boundaries, N+1, unbounded queries).
- Required evidence for review (tests, screenshots, load/concurrency output).
- Definition of "ready" before a developer starts: design references, data available, decisions resolved.

### 10. Backlog governance
- How new tasks are added (change control).
- How a task is split, blocked or cancelled, and how that is recorded.
- How task status rolls up to milestone gates.
- What happens when a task reveals an unapproved requirement or decision (stop, raise, do not improvise).

## Deliverables

1. `planning/09-task-backlog.md` — all tasks in roadmap order, using the template, grouped by slice/epic.
2. `planning/09-task-index.md` — flat table of IDs, titles, types, estimates, dependencies, status.
3. `planning/09-traceability-matrix.md` — requirement→task→test, module→task, workflow→task, invariant→enforcement→test.
4. `planning/09-foundation-tasks.md` — cross-cutting capabilities and their consumers.
5. `planning/09-critical-path-tasks.md` — the first tasks to start, with rationale and dependency graph.
6. `planning/diagrams/09-task-dependencies.md` — Mermaid dependency graph per slice.
7. `planning/09-task-review-checklists.md` — ready/review/done checklists including WMS-specific risks.

## Restrictions

- **Do not write code, tests, migrations or configuration files.** Describe them; do not implement.
- **Do not create tasks for P2/P3 features** unless they are explicitly approved foundation seams, and mark them as such.
- **Do not create a task that requires an unresolved decision.** List it as blocked with the decision ID.
- **Do not use vague task titles** ("build picking", "fix inventory"). State the behaviour and the proof.
- **Do not hide acceptance criteria** in a separate document; each task must be self-sufficient.
- **Do not invent UI, API or schema details** that contradict the approved designs; if designs are missing, raise a gap.
- **Do not produce a task list where tests are a separate final phase**; tests belong to each task.
- **Do not assign people** unless asked; assign roles or leave unassigned.
- **Do not claim a module is covered** without a traceability entry.

## Completion criteria

- [ ] Every MVP module (34) has at least one task, and the traceability matrix proves it.
- [ ] Every golden workflow G1–G6 is buildable and testable from the task set.
- [ ] Every `INV-*` invariant has an enforcement task and a named test.
- [ ] Every `FR-*` P1 requirement maps to at least one task; every task maps to a requirement.
- [ ] Every task follows the template and has testable acceptance criteria.
- [ ] No task exceeds the agreed maximum size; oversized work is split.
- [ ] Cross-cutting foundation tasks are defined before their consumers.
- [ ] Dependencies are consistent and the critical path is explicit.
- [ ] The first five tasks are identified with rationale.
- [ ] Blocked items are listed with the decision or design they need.
- [ ] The task review and ready/done checklists exist.
- [ ] No code or test implementation was produced.

## Output style

Template-driven and precise. Use tables and a dependency diagram. End with a short summary: total task count, count by type and slice, the top five risks in the backlog, and the exact next task a developer should pick up.
