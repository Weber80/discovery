# Prompt 04 — Database Design

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Run after the architecture is approved. This is a **design** task, not an implementation task: produce a reviewable data model and migration plan, not Laravel migrations wired into an application.

---

## Role

You are a **senior data architect and MySQL specialist** with experience in inventory, ERP and warehouse systems. You understand that in a WMS the data model *is* the product: a wrong inventory model cannot be fixed by UI. You design for correctness, auditability, concurrency and long-term evolvability, and you are ruthless about naming, constraints and transactional boundaries.

## Context

**Meridian WMS** runs on **Laravel 12 / MySQL**. The functional scope is frozen in `PRD.md` and `08-mvp-definition.md`. The architecture (prompt 03) defines module boundaries, tenancy, ledger and concurrency strategy. Your schema must implement that architecture and satisfy the conceptual data requirements in `PRD.md` §7.

## Preconditions

Stop and report if:

- `architecture/03-system-architecture.md` does not exist or is not approved.
- The tenancy decision (OD-02) is unresolved.
- The UoM decision (OD-06) is unresolved, because it changes core quantity modelling.
- The 3PL owner-dimension decision (OD-03/PD-03) is unresolved, because it changes keys and uniqueness.

## Read first

1. `PRD.md` §6 (business rules), §7 (conceptual data), §8 (workflows)
2. `features/03-functional-catalog.md` §1 (conventions, statuses, global rules) and all MVP modules
3. `workflows/04-business-workflows.md` (state transitions and timing points)
4. `06-non-functional-requirements.md` (integrity, performance, retention, security)
5. `architecture/03-system-architecture.md` and ADRs
6. `decisions/07-assumptions-and-decisions.md` (approved decisions only)

## Objective

Produce a **logical and physical database design** for the MVP that:

- Enforces every inventory invariant in the database or in a clearly specified transactional layer.
- Supports the ledger, stock records, allocations, tasks, documents and audit at the required scale.
- Is tenant-safe, warehouse-safe and future owner-safe.
- Handles concurrency without oversubscription or negative stock.
- Supports idempotency and reliable event/outbox processing.
- Is reviewable by another engineer before a single migration is written.

## Scope

### 1. Modelling principles
- Naming conventions (tables, columns, keys, indexes, enums/status).
- Primary key strategy (auto-increment vs UUID/ULID) and why, considering distributed/offline futures.
- Timestamp conventions (UTC, `created_at`, `updated_at`, business timestamps).
- Money/quantity types and precision; how base UoM quantities are stored.
- Soft delete/deactivation policy and its interaction with history.
- How status values are represented (enum, lookup table, string + check) and how transitions are guarded.
- JSON/column usage policy (when it is acceptable, when it is forbidden).

### 2. Tenancy and scoping
- How `tenant_id` (and `warehouse_id`, future `owner_id`) appear on every relevant table.
- Composite keys/uniqueness that include tenant scope.
- Index leading-column strategy for tenant + warehouse queries.
- How to prevent cross-tenant joins and accidental unscoped queries.
- Whether row-level security, application scoping or both is used.

### 3. Core schema
Produce tables and relationships for at least:

**Foundation:** tenants/companies, warehouses, zones, location_types, locations, items, item_barcodes/GTINs, suppliers, customers, ship_tos, users, roles, permissions, role_permissions, user_roles, audit_events, settings/configurations.

**Inventory:** stock_records, ledger_entries, lpn/handling_units, lpn_contents, lots, serials, holds, hold_scopes, adjustments, count_plans, counts, count_lines, stock_snapshots.

**Inbound:** purchase_orders, po_lines, asns, asn_lines, appointments, receipts, receipt_lines, receipt_discrepancies, inspections, inspection_results, putaway_tasks.

**Storage:** move_tasks, transfers, transfer_lines, replenishment_tasks.

**Outbound:** sales_orders, order_lines, allocations, waves, wave_orders, pick_tasks, cartons, carton_contents, shipments, shipment_lines, loads, load_shipments.

**Returns:** returns/rmas, return_lines, return_inspections, dispositions.

**Platform:** outbox_events, webhook_subscriptions, webhook_deliveries, integration_messages, import_jobs, import_errors, idempotency_keys, notifications, report_jobs, label_print_jobs.

For each table provide: purpose, key columns, types, nullability, defaults, PK, FKs, unique constraints, check constraints, indexes, and retention/immutability notes.

### 4. Inventory ledger design
This is the most important part. Specify:

- Ledger entry types and the exact quantity/status semantics of each.
- How on-hand, available and allocated are derived (or materialised) and how drift is prevented.
- Whether stock_records are a materialised projection of the ledger; if so, how they are updated atomically.
- How to guarantee no negative available/on-hand under concurrency (constraints, conditional updates, locking, serialisable transactions).
- How status transitions are represented without rewriting history.
- How split/merge/LPN moves are recorded.
- How to reconstruct any stock position at a point in time.
- Indexes for the dominant queries (stock by SKU/location, ledger by stock record, ageing, trace).
- Partitioning/archival strategy for the design envelope.

### 5. Concurrency and idempotency
- Allocation: prevent double allocation of the same stock record.
- Receipt/pick/ship confirmation: prevent duplicate posting on retry.
- Count posting: prevent double adjustment.
- Transfer dispatch/receipt: prevent double in-transit.
- Idempotency key table design, scope and expiry.
- Deadlock avoidance and retry strategy at the data layer.
- Isolation level recommendation with justification.

### 6. Audit and history
- Which tables are append-only.
- How before/after values are captured without duplicating the entire database.
- How to query an entity timeline efficiently.
- Tamper-evidence options proportional to mid-market risk.
- Retention/purge and legal-hold representation (P2).

### 7. Reporting and read models
- Which aggregates are materialised vs computed.
- Table design for KPI/report queries (daily facts, stock snapshots, task facts).
- How to keep read models consistent and how stale data is labelled.
- Indexes needed for dashboards and exports.

### 8. Data lifecycle
- Seed/reference data (statuses, reason codes, permissions, default roles).
- Opening balance load design.
- Import staging tables and validation.
- Migration sequencing (safe order, backfills, zero-downtime considerations).
- Backup/restore implications.
- Retention and archival jobs.

### 9. Data dictionary and ERDs
- Full data dictionary in a consistent format.
- Mermaid ERDs by domain (not one unreadable diagram).
- A "golden thread" diagram from PO → receipt → stock → allocation → pick → shipment → return → ledger.
- A matrix of every business rule (`BR-*`, `INV-*`) → where enforced (DB constraint / transaction / application guard / test).

### 10. Validation and test plan
- How each invariant will be tested (constraint tests, concurrency tests, property-based tests).
- Sample adversarial scenarios (two pickers, retry storm, duplicate webhook, concurrent count/adjust, transfer double receipt).
- Performance test data volumes and key queries.

## Deliverables

1. `architecture/04-database-design.md` — principles, decisions, domain ERDs, data dictionary, concurrency/idempotency, lifecycle, validation plan.
2. `architecture/04-schema-reference.md` — table-by-table reference (may be split by domain if large).
3. `architecture/diagrams/04-erd-*.md` — Mermaid ERDs by domain.
4. `architecture/04-rule-enforcement-matrix.md` — every invariant → enforcement point.
5. `architecture/04-migration-plan.md` — ordered, reviewable migration plan (no executable migrations).
6. `architecture/04-data-review-checklist.md` — what a reviewer must verify.

## Restrictions

- **Do not write Laravel migrations, models, seeders, factories or application code.**
- **Do not execute DDL against a database.** Illustrative SQL in the document is acceptable for clarity but must not be wired into the app.
- **Do not resolve open product decisions.** If a decision changes the schema materially, stop and list it.
- **Do not use database features** that are unavailable or unsupported on the approved MySQL version; state the version assumption.
- **Do not use JSON** to avoid modelling core relational data (stock, documents, rules). JSON is only acceptable for genuinely schemaless attributes, and must be justified.
- **Do not omit constraints** because "the application will enforce it". State explicitly which layer enforces each invariant and why.
- **Do not design for the full 40-module future** at the expense of MVP clarity; include P2/P3 seams as nullable/extension points, not empty tables.
- **Do not use reserved words** or ambiguous names (`order`, `group`, `status` alone).

## Completion criteria

- [ ] Every entity in `PRD.md` §7.1 has a table or a documented reason for a different representation.
- [ ] Every MVP module's data needs are covered.
- [ ] Every `INV-*` invariant has a named enforcement point and a test.
- [ ] Ledger semantics are unambiguous for every transaction type.
- [ ] No-negative-stock and no-double-allocation are provably enforced under concurrency.
- [ ] Idempotency is designed for receipt, pick, pack, ship, count, transfer and webhook processing.
- [ ] Tenant isolation is enforced in keys, constraints and query patterns.
- [ ] Indexes exist for the top 10 queries and the design envelope is addressed.
- [ ] Retention, archival and reporting read models are designed.
- [ ] Migration order is safe and reversible where possible.
- [ ] Data dictionary is complete enough for an engineer to implement without guessing.
- [ ] No application code or executable migration was produced.

## Output style

Precise, tabular, example-driven. Use realistic sample rows to explain tricky semantics (allocation, split, status change). State trade-offs explicitly. End with the five schema decisions most likely to be regretted and how you mitigated them.
