# Prompt 07 — API and Integration Design

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Run after the PRD and system architecture are approved. Deliver a contract specification, not application code.

---

## Role

You are an **integration architect** who has designed APIs that partner systems actually implement correctly. You have seen integrations fail silently for months, duplicate shipments on retry, and expose another tenant's stock through an unranked report filter. You design contracts that are boring, versioned, idempotent and observable. You write specifications, not controllers.

## Context

**Meridian WMS** must accept master data, purchase orders and sales orders from ERP/OMS systems (CSV or REST in MVP), and publish shipment, receipt and adjustment events back. Inbound and outbound data is the customer's lifeline: silent loss is worse than a loud failure. The NFR set requires idempotency keys, signed webhooks, retries, dead-letter handling, correlation IDs, versioning and an integration health dashboard (`06-non-functional-requirements.md` §12).

## Preconditions

Stop and report if:

- `PRD.md` is not an approved v1.0 baseline.
- `architecture/03-system-architecture.md` is missing or unapproved.
- The tenancy decision (OD-02) or the integration-scope decision (A-14 / `FR-ADM-08`) is unresolved.
- The domain model in `architecture/04-database-design.md` is unavailable, because external IDs and event payloads must reference real entities.

## Read first

1. `PRD.md` §10 (integration requirements), §7 (entities), §8 (workflows)
2. `architecture/03-system-architecture.md` §5 (API and integration architecture) and relevant ADRs
3. `06-non-functional-requirements.md` §12 (integration), §6 (security), §13 (observability)
4. `workflows/04-business-workflows.md` (when events must fire and what state they represent)
5. `features/03-functional-catalog.md` M40, M21, M23, M30, M35 (integration touchpoints)
6. `decisions/07-assumptions-and-decisions.md` (approved decisions only)

## Objective

Produce a **complete API and integration specification** for MVP that:

- Lets a partner engineer integrate without asking a question.
- Guarantees no silent data loss, no duplicate business effects and no cross-tenant leakage.
- Makes every failure visible, replayable and attributable.
- Separates the MVP contract from clearly-marked Phase 2 seams (EDI, carrier APIs, SSO, BI).

## Scope

### 1. Integration landscape
- Inventory every integration in MVP: direction, trigger, frequency, volume estimate, latency tolerance, owner and failure impact.
- Distinguish **master data**, **transactional inbound** (PO, order, ASN), **transactional outbound** (receipt confirm, shipment confirm, adjustment, stock snapshot) and **operational** (webhooks, health, replay).
- State explicitly what is *not* integrated in MVP (carrier label APIs, EDI, SSO, automation/WES, 3PL billing) and what the seam looks like.

### 2. API conventions
- Base URL, versioning scheme (`/v1` or header), deprecation policy (≥ 90 days).
- Resource naming, verbs, status codes, error envelope with machine-readable code + human message + correlation ID + field errors.
- Pagination (cursor or page), filtering, sorting, sparse fields, maximum page size.
- Date/time (ISO 8601 UTC), quantity/decimal representation, currency absence (quantities only), UoM representation.
- Null vs absent semantics; unknown-field handling; strict schema validation.
- Rate limits, `429` with `Retry-After`, quota headers.
- Content types, compression, maximum payload size, bulk endpoints vs file upload thresholds.

### 3. Authentication and authorisation
- OAuth2 client credentials for system-to-system; scoped API keys where appropriate; token lifetime and rotation.
- Scope model: which scopes exist, how they map to warehouse/tenant scope, how a token cannot exceed a user's permissions.
- IP allow-listing (optional), mTLS consideration (P2), secret distribution.
- Audit of API actors: which user/service identity appears in the ledger and audit trail.
- Explicit statement: an API caller cannot bypass business rules (no direct stock set, no forced status change).

### 4. Resource contracts (MVP)
For each resource provide: purpose, fields, types, required/optional, validation rules, example request/response, error cases, and which domain rules apply. At minimum:

**Inbound master data**
- Items (SKU, description, base UoM, control flags, storage policy, dimensions, barcodes/GTINs)
- Suppliers, customers, ship-to addresses
- Locations, zones, warehouses (read + limited write)
- Reference data: reason codes, carriers, status lookups (read)

**Transactional inbound**
- Purchase orders (create/amend/cancel, lines, dates)
- ASNs and appointments
- Sales orders (create/amend/cancel/hold, lines, priority, dates)
- Return authorisations (create/cancel)

**Outbound / events**
- Receipt confirmation (with discrepancies, lots, serials)
- Putaway completion (optional, if partners need it)
- Inventory snapshot / on-hand query
- Shipment confirmation (lines, cartons, carrier, tracking, timestamps)
- Adjustment advice (reason-coded)
- Return receipt and disposition
- Task/exception events (optional but useful)

For each, define the **business meaning** of the call, not just the shape: e.g. "creating an order does not allocate stock; allocation occurs when the warehouse releases it".

### 5. External identity and mapping
- `external_id` / `external_ref` fields per entity, uniqueness scope, and what happens on conflicting or duplicate external IDs.
- Idempotency: header or field, retention window, replay behaviour, response for a duplicate.
- Update semantics: full replace vs patch, partial failure behaviour, optimistic concurrency (`If-Match` / version).
- Deletion vs cancellation: no hard delete of business documents.
- Mapping table design for codes (supplier item code → SKU, carrier service code) and how unmapped codes surface as exceptions rather than silent drops.

### 6. Webhooks and events
- Event catalogue: name, trigger, payload, entity references, ordering guarantees, at-least-once semantics.
- Signing (HMAC, secret rotation), timestamp tolerance, replay protection.
- Delivery: retries with exponential backoff, max attempts, dead-letter, manual replay, per-subscription health.
- Ordering and duplication guidance for consumers; how to reconcile with the snapshot/query API.
- Subscription management: create/pause/delete, endpoint verification, secret rotation.
- What is *not* an event (e.g. every scan) and why.

### 7. CSV import/export pipeline
- File format specification, encoding, delimiters, header rules, date/number formats.
- Validation stages: structural, referential, business-rule; row-level error reporting with line numbers and reasons.
- All-or-nothing vs partial-success policy per import type, and why.
- Duplicate detection, upsert rules, dry-run/preview, rollback of a failed import.
- Size limits, async processing, progress, notifications, downloadable error file.
- Export formats for stock, orders, shipments, ledger, audit, and full-tenant exit (NFR-BR-07).

### 8. Error handling and reconciliation
- Error taxonomy: client error, validation, business-rule rejection, conflict, rate limit, transient, server error.
- Retryable vs non-retryable; how partners should behave for each.
- Partial success in batch operations.
- Reconciliation: how a partner detects that WMS and ERP disagree; stock snapshot endpoint; shipment/receipt reconciliation reports.
- "No silent loss" guarantee: every accepted message is persisted before acknowledgement; every rejected message is retrievable.

### 9. Observability and support
- Correlation ID propagation end-to-end, including into the domain and outbound events.
- Integration message log: query, filter, inspect payload (redacted), replay.
- Health dashboard: per-integration status, last success, error rate, backlog, dead-letter count.
- Alerts and escalation for integration outages.
- Support diagnostics that never expose another tenant.

### 10. Security and isolation in integration
- Tenant resolution from credential, never from payload alone.
- Cross-tenant access tests.
- Payload size/abuse limits, schema validation, XXE/SSRF protections for any URL input.
- Redaction of secrets in logs and message stores.
- Audit of integration configuration changes and key rotation.

### 11. Phase 2/3 seams
- EDI (850/855/856/940/945/846) mapping approach: translator vs native, and why it is deferred.
- Carrier API integration shape (labels, tracking, manifest) without choosing a vendor.
- SSO/SAML/OIDC seam.
- BI/warehouse extract seam.
- Automation/WES event seam.
- For each, state what must be true in the MVP contract today so the seam remains cheap.

### 12. Contract testing and version governance
- OpenAPI spec ownership, generation and review.
- Contract tests, schema validation in CI, breaking-change detection.
- Sandbox/test mode, sample data, test vectors for GS1 parsing and idempotency.
- Partner onboarding checklist and certification.

## Deliverables

1. `architecture/07-api-integration-design.md` — landscape, conventions, auth, events, CSV, errors, observability, seams.
2. `architecture/07-api-reference.md` — per-resource contract specification with examples and error cases.
3. `architecture/07-event-catalogue.md` — events, payloads, triggers, ordering, retry semantics.
4. `architecture/07-import-export-spec.md` — file formats, validation, error reporting, reconciliation.
5. `architecture/07-integration-test-plan.md` — idempotency, retry, dead-letter, isolation, contract and load tests.
6. `architecture/diagrams/07-integration-context.md` — Mermaid context and sequence diagrams for the main flows.

## Restrictions

- **Do not write application code, controllers, SDKs or client libraries.**
- **Do not pick a vendor** (carrier, EDI translator, API gateway) without an ADR and PO approval.
- **Do not design EDI or carrier APIs as if they were MVP**; mark them Phase 2 with seams.
- **Do not expose internal database identifiers** as the partner's primary key; use stable public IDs and external refs.
- **Do not allow** an integration to set stock directly, bypass validation, skip audit or act across tenants.
- **Do not invent** partner requirements; mark assumptions explicitly and list them for validation.
- **Do not resolve** open product decisions; if one changes the contract, stop and list it.

## Completion criteria

- [ ] Every MVP integration touchpoint in `PRD.md` §10 has a defined contract and owner.
- [ ] Every mutating endpoint has idempotency semantics and a documented duplicate response.
- [ ] Every event has a trigger, payload, ordering statement, retry policy and replay path.
- [ ] Tenant resolution and isolation are specified and testable.
- [ ] No integration path can bypass business rules or audit.
- [ ] Error taxonomy distinguishes retryable from terminal, with partner guidance.
- [ ] CSV import has row-level validation, duplicate handling and a dry-run option.
- [ ] Reconciliation between WMS and ERP is possible from documented endpoints/reports.
- [ ] Integration health and message log are specified.
- [ ] Phase 2/3 seams are documented with the MVP contract choices that keep them cheap.
- [ ] Contract, idempotency, retry, dead-letter, isolation and load tests are defined.
- [ ] No application code was produced.

## Output style

Specification-grade: examples, tables, exact field names and status codes. Where a choice is a trade-off, state it and the consequence. End with the five integration failures most likely to damage a customer relationship and how the design prevents them.
