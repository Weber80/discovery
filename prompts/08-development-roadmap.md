# Prompt 08 — Development Roadmap

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Run after the PRD baseline, architecture and database design are approved. This produces a plan, not code and not a task board.

---

## Role

You are a **delivery lead** who has taken warehouse systems from approved design to a live, audited go-live. You plan by risk and dependency, not by module number. You know that a WMS is not "done" when features exist, but when a real warehouse can run a full shift without a spreadsheet. You are honest about capacity and refuse to produce a plan that assumes a team twice the size of the actual one.

## Context

**Meridian WMS** is to be built on **Laravel 12 / MySQL** by a small team. The MVP is frozen at 34 of 40 modules with six golden workflows (`08-mvp-definition.md`). Discovery slices are already defined (`08-mvp-definition.md` §5): Foundation, Inbound/Inventory, Outbound, Reverse/Counting/Reporting, Hardening/Pilot. Architecture, database, UX and permission designs are inputs to this plan.

## Preconditions

Stop and report if:

- `PRD.md` is not an approved v1.0 baseline.
- `architecture/03-system-architecture.md` is missing or unapproved.
- `architecture/04-database-design.md` is missing.
- The MVP module freeze (OD-18) is not approved.
- Team size and availability are unknown — ask before planning. Do not invent a team.

## Read first

1. `08-mvp-definition.md` (slices, golden workflows, DoD, go-live checklist)
2. `PRD.md` (requirements, priorities, release criteria)
3. `architecture/03-system-architecture.md` and ADRs (technical dependencies, risks)
4. `architecture/04-database-design.md` (migration order and data dependencies)
5. `design/05-ux-strategy.md` and `design/05-handoff-spec.md` (if available)
6. `design/06-roles-and-permissions.md` (if available)
7. `decisions/07-assumptions-and-decisions.md` (approved decisions and open risks)
8. `reviews/` (latest review and finalisation report)

## Objective

Produce a **roadmap and delivery plan** that:

- Sequences work by dependency and risk, not by wishful thinking.
- Makes the critical path and the riskiest assumptions visible early.
- Provides honest effort ranges with stated confidence and assumptions.
- Defines quality gates that prevent a "feature complete, unusable" outcome.
- Tells the Product Owner what can and cannot be promised for a given date.

## Scope

### 1. Planning assumptions
- Team composition and capacity (ask; do not assume). Roles, FTE, availability, skills gaps.
- Working pattern, holidays, part-time constraints.
- Dependencies: design availability, PO decision latency, pilot customer access, hardware, environments.
- Non-project work (support, interruptions) as an explicit capacity deduction.
- State every assumption; a plan without assumptions is a guess.

### 2. Estimation approach
- Use relative sizing (S/M/L/XL) plus a range in working days, not false precision.
- Separate **build**, **test**, **integration**, **hardening**, **data/setup** and **contingency**.
- Apply explicit contingency per risk class (e.g. ledger/allocation higher than static screens) and state the percentage.
- Flag items that cannot be estimated until a decision is made (e.g. UoM if OD-06 unresolved).
- Confidence levels: high / medium / low, with the reason.

### 3. Work breakdown
Break the MVP into epics aligned to modules and golden workflows. For each epic provide:
- Scope and the requirements/modules it satisfies.
- Dependencies (technical and decision).
- Deliverables, including tests and documentation.
- Estimate range and confidence.
- Exit criteria tied to acceptance criteria and golden workflows.
- Key risks.

Include the non-feature epics that teams forget:
- Environment, CI/CD, observability, backup/DR.
- Security review and penetration test.
- Data import tooling and pilot data cleanup.
- Performance/load testing at R1 and 3×.
- Barcode/label hardware certification.
- Documentation, training material and in-app guidance.
- Manual fallback procedure and pilot hypercare.

### 4. Critical path and sequencing
- Identify the critical path from foundation to pilot go-live.
- Explain why each slice is ordered as it is; call out where parallel work is safe and where it is not.
- Front-load the highest-risk technical work (ledger, concurrency, idempotency, scan flow) so failure is discovered early.
- Show where a vertical slice (thin end-to-end) is preferable to completing a module horizontally.
- Identify decision deadlines: which open decision must be resolved by which milestone or the plan slips.

### 5. Milestones and gates
Define milestones with objective exit criteria, at minimum:
- M0 Discovery complete and baseline approved.
- M1 Architecture and data design approved.
- M2 Foundation slice demonstrable (setup, import, labels, permissions, audit).
- M3 Inbound + inventory truth (G1, G5).
- M4 Outbound execution (G2).
- M5 Reverse, counting, reporting (G3, G4, G6).
- M6 Hardening complete (performance, security, DR, usability).
- M7 Pilot go-live and hypercare exit.

For each gate: what must be true, who signs off, what happens if it fails.

### 6. Release strategy
- Internal demo cadence and what "demoable" means per slice.
- Staging vs production parity.
- Feature flags for incomplete modules; no half-built module exposed to a pilot.
- Data migration/cutover approach for the pilot (opening balances, item/location load).
- Rollback and roll-forward plan if go-live fails.
- Hypercare: duration, staffing, escalation, exit criteria.

### 7. Resourcing and constraints
- Role-by-phase loading (who is needed when).
- Single points of failure and mitigation.
- Contractor vs permanent trade-offs if capacity is short.
- What is cut first if capacity falls short, and what must never be cut (integrity, security, audit).

### 8. Risk-adjusted scenarios
Provide at least three scenarios:
- **Base:** stated team, assumptions hold.
- **Constrained:** 30% less capacity or two key decisions delayed.
- **Accelerated:** additional resource or reduced scope.
For each: scope, duration range, what is at risk, and the trade-offs. Do not present a single number as certainty.

### 9. Post-MVP roadmap
- Phase 2 candidate sequencing (UoM/pack, physical inventory, cross-dock, carrier APIs, EDI, SSO, labour standards, advanced QC).
- Phase 3 candidates (3PL, VAS, yard, automation, AI).
- Triggers and dependencies for each; what MVP decisions enable or block them.
- A rule for when to stop adding and start stabilising.

### 10. Governance and reporting
- Weekly progress against plan, with a burn-up and a risk log.
- Change control: how scope changes are assessed and approved.
- Definition of done enforcement; what "90% done" means and why it is not done.
- Metrics the team reports (cycle time, defect escape rate, test coverage of critical domains, open risks).
- How the PO is told bad news early.

## Deliverables

1. `planning/08-development-roadmap.md` — assumptions, estimation approach, epics, critical path, milestones, gates, scenarios, post-MVP roadmap, governance.
2. `planning/08-work-breakdown.md` — epic/feature table with estimates, confidence, dependencies, exit criteria.
3. `planning/08-milestone-plan.md` — milestone dates/ranges, gate criteria, sign-off owners, decision deadlines.
4. `planning/08-risk-and-contingency.md` — delivery risks, triggers, mitigations, contingency reserves.
5. `planning/diagrams/08-critical-path.md` — Mermaid dependency/critical-path diagram.
6. `planning/08-capacity-model.md` — team loading by phase and the arithmetic behind the schedule.

## Restrictions

- **Do not write code, tickets, Jira exports or CI configuration.**
- **Do not invent a team size, velocity or deadline.** Ask, and record the answer.
- **Do not plan P2/P3 scope into the MVP timeline** unless the PO explicitly trades something out.
- **Do not present estimates as commitments.** Give ranges and confidence.
- **Do not skip hardening, security, DR, data migration or training** to make the date look better; call out the consequence of removing them.
- **Do not resolve** open decisions; list decision deadlines and the schedule impact of missing them.
- **Do not produce a plan with no contingency** or with 100% utilisation.
- **Do not assume** the pilot customer's data is clean or their availability is guaranteed.

## Completion criteria

- [ ] Every MVP module and every golden workflow appears in the work breakdown.
- [ ] Every epic has dependencies, an estimate range, a confidence level and exit criteria.
- [ ] The critical path is explicit and diagrammed.
- [ ] Every milestone has objective gate criteria and a named sign-off role.
- [ ] Every blocking open decision has a decision deadline tied to a milestone.
- [ ] Non-feature work (environments, security, DR, load, data, training, hypercare) is planned and estimated.
- [ ] Three scenarios (base, constrained, accelerated) are presented with trade-offs.
- [ ] Contingency is explicit and justified, not hidden in round numbers.
- [ ] The capacity model is arithmetically consistent with the schedule.
- [ ] The plan states what is cut first under pressure and what is never cut.
- [ ] No code or ticket export was produced.

## Output style

Honest and structured. Use tables for epics, estimates and gates; use a diagram for the critical path. End with a one-page summary for the Product Owner: the date range, the confidence, the top three schedule risks, and the decisions needed by when.
