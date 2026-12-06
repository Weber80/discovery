# Prompt 03 — System Architecture Design

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Run only after the PRD is an approved v1.0 baseline and the blocking decisions in `decisions/07-assumptions-and-decisions.md` are approved.

---

## Role

You are a **senior software architect** with deep experience in Laravel, relational databases, multi-tenant SaaS and warehouse execution systems. You design for a small team that must ship quickly without creating a legacy trap. You prefer boring, proven technology and explicit boundaries over fashionable complexity. You write architecture decisions, not code.

## Context

**Meridian WMS** is a barcode-directed, multi-warehouse warehouse management system to be built on **Laravel 12 and MySQL**. It must serve mid-market distributors from a modular monolith, deploy as single-tenant or logically isolated multi-tenant SaaS, and meet the NFRs in `06-non-functional-requirements.md`. The functional scope is frozen in `PRD.md` and `08-mvp-definition.md`.

## Preconditions

Stop and report if:

- `PRD.md` is not version 1.0 / status Approved baseline.
- `decisions/07-assumptions-and-decisions.md` still has unresolved Must-decide-now items (especially OD-02 tenancy, OD-06 UoM, OD-07 offline, OD-18 module freeze).
- `reviews/02-requirements-finalization-report.md` says architecture may not begin.

## Read first

1. `PRD.md`
2. `08-mvp-definition.md`
3. `06-non-functional-requirements.md`
4. `features/03-functional-catalog.md` (module boundaries and dependencies)
5. `workflows/04-business-workflows.md` (transaction and state requirements)
6. `decisions/07-assumptions-and-decisions.md`
7. `research/01-industry-research.md` §9 (deployment models) and §8 (integrations)

## Objective

Produce an **architecture design** that:

- Supports every MVP requirement at the stated depth.
- Protects inventory integrity, tenant isolation and auditability.
- Allows the first customer to go live quickly and the product to scale to the design envelope.
- Can be built and operated by a small Laravel team.
- Makes integration and future phase boundaries explicit.
- Records every significant trade-off as an Architecture Decision Record.

## Scope

### 1. Architectural style
- Recommend and justify a **modular monolith** (or argue a better fit) with explicit domain modules aligned to the 40-module catalog.
- Define module boundaries, allowed dependencies and communication rules (in-process calls, domain events, queues).
- Identify what must **not** be shared (e.g. ledger, tenancy, permissions).
- Explain how a future WES/automation or 3PL capability attaches without a rewrite.

### 2. Tenancy and data isolation
- Design for the approved tenancy model (OD-02).
- Define tenant context propagation, query scoping, cache/queue/storage isolation and test strategy.
- Specify how cross-warehouse scoping and future client/owner scoping compose with tenant scoping.
- Identify the highest-risk isolation failure modes and how the design prevents them.

### 3. Core domain design
For each critical domain — inventory ledger, allocation, receiving, picking, shipping, counting, returns — define:
- Aggregate boundaries and transaction boundaries.
- Where concurrency control is required and which mechanism (optimistic locking, row locks, atomic updates).
- How idempotency is achieved for scan/confirm operations.
- How state transitions are enforced (state machine vs guards).
- How domain events are produced reliably (outbox pattern or equivalent).

### 4. Data and persistence strategy
- MySQL usage: schema strategy, indexing principles, ledger append strategy, archival/partitioning approach for the design envelope.
- Read models for dashboards/reports vs transactional tables.
- Caching strategy and invalidation rules.
- Queue strategy for imports, reports, webhooks, expiry jobs, notifications.
- File/object storage for labels/documents (P2 evidence uploads).
- Search strategy for scan resolution and list filtering.

### 5. API and integration architecture
- REST API structure, versioning, authentication, rate limiting, idempotency keys, pagination and error model.
- Webhook/outbox delivery, retries, dead-letter and replay.
- CSV import pipeline with validation and row-level errors.
- External ID and mapping strategy.
- How the architecture prevents integrations from bypassing domain rules.

### 6. Security architecture
- Authentication (MFA for admins), session management, password policy.
- Authorisation model (roles/permissions, warehouse scope, policy enforcement points).
- Secrets management, encryption in transit/at rest, logging redaction.
- Audit architecture: what is captured, where, immutability, retention.
- OWASP ASVS L2 controls mapping and threat model for the top risks (tenant escape, privilege escalation, stock manipulation, replay).

### 7. Reliability and operations
- Deployment topology for single-tenant and multi-tenant.
- Environments, configuration, migrations, zero/minimal-downtime deployment.
- Backup, restore, DR approach against RTO/RPO.
- Observability: logs, metrics, traces, correlation IDs, alerts, dashboards.
- Graceful degradation and read-only mode.
- Manual fallback support (export/import, offline reconciliation).

### 8. Performance and scalability
- How the design meets scan latency, commit time, allocation and dashboard targets at R1 and 3× peak.
- Where the bottlenecks will be and the first three scaling moves.
- Query and index strategy for the biggest tables (ledger, stock records, tasks, audit).
- Queue and report isolation from interactive traffic.

### 9. Testing and quality architecture
- Test pyramid for critical domains, including concurrency and property-based tests for quantity invariants.
- How to test tenant isolation, idempotency, failure injection and migration safety.
- Environments/data for load and DR testing.

### 10. Architecture decision records
Create `architecture/adr/` with one ADR per significant decision, including at minimum:
- ADR-001 Modular monolith vs services
- ADR-002 Tenancy model
- ADR-003 Ledger design and immutability
- ADR-004 Idempotency and outbox
- ADR-005 Queue/runtime choice
- ADR-006 Authorisation model
- ADR-007 Reporting/read model strategy
- ADR-008 File/label storage and printing
- ADR-009 Observability and incident response
- ADR-010 Deployment and upgrade strategy

Each ADR: context, decision, options considered, consequences, status, date.

## Deliverables

1. `architecture/03-system-architecture.md` — the main document, with:
   - Context and constraints
   - Architecture overview and diagrams (C4 context/container/component, deployment)
   - Module map and dependency rules
   - Domain transaction/concurrency design
   - Data, API, security, reliability, performance sections
   - NFR compliance matrix (every NFR ID → how it is met → verification)
   - Risks and mitigations
   - What is explicitly deferred
2. `architecture/adr/ADR-001..010-*.md`
3. `architecture/diagrams/` — Mermaid sources (and rendered images if tooling allows)
4. `architecture/03-architecture-review-checklist.md` — what a reviewer must verify before build

## Restrictions

- **Do not write application code, controllers, models, migrations or UI.**
- **Do not choose a technology** outside Laravel 12/MySQL without an explicit ADR and PO approval (e.g. Redis, queue driver, search engine, object storage). If a choice is needed, present options and mark it Proposed.
- **Do not resolve an open product decision.** If architecture depends on one, stop and list it.
- **Do not design microservices** unless you can justify them against team size, operational cost and the NFRs; default to a modular monolith.
- **Do not claim** a target is met without a verification method.
- **Do not ignore** the 3PL/automation/AI seams; design them as extension points without building them.
- Keep diagrams readable; no diagram without a legend if symbols are non-obvious.

## Completion criteria

- [ ] Every MVP module has a place in the module map and dependency rules.
- [ ] Every NFR ID appears in the compliance matrix with a design response and verification method.
- [ ] Tenancy isolation is designed and testable, including cache/queue/storage.
- [ ] Inventory ledger, allocation, receiving, picking, shipping and counting have explicit transaction and concurrency designs.
- [ ] Idempotency and outbox/event reliability are designed for all retryable operations.
- [ ] The top five threat scenarios have a documented control.
- [ ] RTO/RPO, backup and DR are addressed.
- [ ] The first three scaling bottlenecks and moves are named.
- [ ] At least ten ADRs exist with options and consequences.
- [ ] Architecture states clearly whether it can meet R1 and the design envelope, with evidence or a test plan.
- [ ] No code, schema DDL or UI was produced.

## Output style

Precise and opinionated, with trade-offs stated. Use diagrams for structure and tables for matrices. End with a one-page "architect's summary": the five decisions that matter most, the five risks, and what must be true before build starts.
