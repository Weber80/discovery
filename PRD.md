# Product Requirements Document — Meridian WMS

| Field | Value |
|---|---|
| Product | Meridian WMS (working name — OD-11) |
| Document | Consolidated product requirements |
| Version | 0.9 |
| Date | 2026-12-06 |
| Status | Draft for Product Owner approval — not a build baseline until approved |
| Authority | This PRD is the authoritative requirement source. Where it conflicts with research or the functional catalog on *what is required*, this document wins. Where it conflicts on *an unresolved choice*, `decisions/07-assumptions-and-decisions.md` wins. |
| Scope | Product discovery definition for MVP plus phased roadmap; no implementation |
| Related | `00-project-context.md`, `research/*`, `features/03-functional-catalog.md`, `workflows/04-business-workflows.md`, `05-user-personas.md`, `06-non-functional-requirements.md`, `decisions/07-assumptions-and-decisions.md`, `08-mvp-definition.md` |

---

## 1. Product overview

### 1.1 Vision

Make professional warehouse execution accessible to mid-market distributors: location-level inventory truth, directed barcode work, lot/serial/expiry control and auditable operations, deployed in weeks rather than months and priced for a business that cannot buy a tier-1 WMS.

### 1.2 Problem

Mid-market distributors have outgrown spreadsheets and ERP inventory modules but cannot justify tier-1 WMS cost, implementation time or complexity. Their symptoms are concrete: stock that cannot be found, short picks, expired goods shipped, receiving errors discovered too late, no traceability for recalls, no evidence in disputes, and managers who learn about failures at shift end. Research confirms that core WMS capability is commodity at the feature-list level; the underserved gap is **execution quality, usability, exception handling, integration transparency and time-to-value** (`research/02-competitor-analysis.md` §4.3).

### 1.3 Positioning

> For mid-market distributors, wholesalers and omnichannel retailers running manual or semi-manual warehouses who have outgrown spreadsheet or ERP inventory records but cannot justify tier-1 WMS cost or complexity, **Meridian WMS** is a barcode-directed warehouse execution system that delivers location-level inventory accuracy, directed inbound/outbound work, lot/serial/expiry control and auditable operations in weeks rather than months. Unlike enterprise suites, Meridian is opinionated, transparent and configurable without code; unlike ERP inventory modules, it directs work, validates every scan and handles real warehouse exceptions.

### 1.4 Product principles

1. Own the four walls; integrate with ERP/OMS/TMS rather than replace them.
2. Manual-first, scan-verified; no automation claims in MVP.
3. The inventory ledger is the product; every screen is a view of it.
4. Exceptions are first-class, not edge cases.
5. Multi-warehouse from day one; 3PL-ready data model, not 3PL features.
6. Configuration over customisation; small explicit rules, validated and audited.
7. Integration is a feature with a health dashboard, not a script.
8. Usability on the floor beats feature count in the boardroom.
9. No silent data loss, no negative stock, no unattributed stock change.
10. Every metric has one definition and a drill-through.

### 1.5 Target customers

| Attribute | MVP target |
|---|---|
| Segment | Mid-market B2B distributors/wholesalers; omnichannel retailers secondary |
| Size | 20–150 warehouse staff; 1–3 sites (design envelope 10) |
| Order profile | Mixed pallet/case/parcel; B2B and some D2C |
| Inventory | 1,000–50,000 SKUs; some lot/serial/expiry relevance |
| Systems | ERP/accounting exists; warehouse execution does not |
| Geography | English-operating, single currency display, metric or imperial |
| Maturity | Manual or semi-manual; barcode handhelds; no automation |

### 1.6 Non-goals

Meridian is not an ERP, OMS, TMS, accounting system, payroll system, automation controller, 3PL billing platform or compliance certification product. It does not calculate tax, value inventory financially, plan transport, run production or guarantee regulatory compliance.

---

## 2. Goals and success measures

### 2.1 Product goals

| ID | Goal | Measure |
|---|---|---|
| `G-01` | Trustworthy inventory | ≥ 99% location accuracy after 30 days; zero unexplained ledger drift |
| `G-02` | Directed, verified execution | ≥ 99.5% picking accuracy; every movement scan-validated |
| `G-03` | Faster inbound | Dock-to-stock baseline measured and reduced |
| `G-04` | On-time fulfilment | On-time shipment baseline measured and improved |
| `G-05` | Traceability | Lot/serial recall impact in < 5 minutes |
| `G-06` | Fast adoption | Core operational task after ≤ 2 hours' training |
| `G-07` | Integration confidence | Zero silent integration failures for 30 days |
| `G-08` | Commercial validation | One paying design partner live end-to-end |

### 2.2 MVP acceptance metrics

See `08-mvp-definition.md` §7. Metrics marked "baseline" are measured in pilot before targets are fixed; inventing them earlier would be arbitrary.

---

## 3. Scope

### 3.1 MVP (34 modules)

Foundation: M01–M06, M08–M10.
Inventory: M11–M18, M20.
Inbound: M21–M25.
Storage: M27–M28.
Outbound: M30–M35.
Reverse: M37.
Management/platform: M39–M40.

Full depth per module is defined in `features/03-functional-catalog.md` and frozen in `08-mvp-definition.md` §3.

### 3.2 Phase 2 (5 modules + extensions)

M07 UoM/Packaging, M19 Physical Inventory, M26 Cross-Docking, M29 Labour Management (beyond basic metrics), M36 Carrier/Manifest, plus EDI, SSO, scheduled reports, substitutions, AQL, advanced putaway/picking.

### 3.3 Phase 3

M38 VAS/Kitting, 3PL ownership/billing/portal, yard/dock, slotting, voice, automation/WES via partner, AI assistance, multi-language.

### 3.4 Out of scope permanently (integrate)

Financial valuation, tax, GL, payroll, transport planning, full OMS, customs filing, regulatory certification.

---

## 4. Users and permissions

Personas and detailed permissions: `05-user-personas.md`.

| Role | Core responsibility | MVP |
|---|---|---|
| Warehouse Manager | Service, cost, accuracy, approvals | Yes |
| Operations Supervisor | Work release, exceptions, overrides | Yes |
| Receiving Clerk | Check-in, receipt, labelling | Yes |
| Quality Inspector | Inspection, disposition, hold | Yes |
| Putaway Operator | Directed storage moves | Yes |
| Picker | Directed retrieval, exceptions | Yes |
| Packer | Verification, packing, labels | Yes |
| Shipping Coordinator | Staging, loading, dispatch | Yes |
| Inventory Controller | Counts, adjustments, trace | Yes |
| Purchasing | POs, supplier performance | Yes (light) |
| Customer Service | Orders, RMAs, status | Yes |
| System Administrator | Users, config, integrations | Yes |
| Executive/Analyst | Read-only KPIs | Yes |
| 3PL Client User | Scoped portal | P3 |

**Permission requirement.** Deny by default; server-side enforcement; warehouse scoping on every request; segregation of duties for count approval and above-threshold adjustments; MFA for administrators. (`FR-ADM-01`–`FR-ADM-06`.)

---

## 5. Functional requirements

**Notation.** `MUST` = MVP requirement. `SHOULD` = Phase 2. `MAY` = Phase 3/optional. Priority `P1` = MVP, `P2` = Phase 2, `P3` = Phase 3. Each requirement maps to a module and an acceptance-criteria reference in the catalog.

### 5.1 Foundation and administration

| ID | Requirement | Priority | Module | Verification |
|---|---|---|---|---|
| `FR-FND-01` | The system MUST support one company with multiple warehouses, each with its own time zone, calendar, policies and numbering series. | P1 | M03 | AC-M03-01/02 |
| `FR-FND-02` | The system MUST prevent deletion of a warehouse with stock or open documents; deactivation MUST preserve history. | P1 | M03 | AC-M03-03 |
| `FR-FND-03` | The system MUST model zones, location types and addressable locations with capacity and storage constraints. | P1 | M04 | AC-M04-01/02 |
| `FR-FND-04` | The system MUST enforce capacity and mixing constraints at putaway, transfer and replenishment. | P1 | M04 | AC-M04-02 |
| `FR-FND-05` | The system MUST maintain an item master with control flags for lot, serial, expiry, QC, hazmat and temperature. | P1 | M05 | AC-M05-01 |
| `FR-FND-06` | The system MUST reject duplicate GTIN-to-SKU mappings per pack level. | P1 | M05 | AC-M05-02 |
| `FR-FND-07` | The system MUST validate bulk master-data imports and report row-level errors without partial silent creation. | P1 | M05, M40 | AC-M05-03 |
| `FR-FND-08` | The system MUST resolve a scanned barcode to exactly one entity or reject it. | P1 | M06 | AC-M06-02 |
| `FR-FND-09` | The system MUST parse GS1 Application Identifiers for SSCC, GTIN, lot, dates, serial and count. | P1 | M06 | AC-M06-01 |
| `FR-FND-10` | The system MUST print location, LPN, carton and shipping labels and record reprints with reason. | P1 | M06 | AC-M06-03/04 |
| `FR-FND-11` | The system MUST support keyboard-wedge scanners on all operational screens. | P1 | M06 | AC-M06-05 |
| `FR-FND-12` | The system MUST provide role-based permissions, warehouse scoping, MFA for administrators and segregation of duties. | P1 | M08 | AC-M08-01..05 |
| `FR-FND-13` | The system MUST record an immutable audit event for every stock, access and configuration change. | P1 | M09 | AC-M09-01..04 |
| `FR-FND-14` | The system MUST provide scoped, validated, audited configuration with before/after history. | P1 | M10 | AC-M10-01..04 |
| `FR-FND-15` | The system SHOULD support drag-and-drop label design and ZPL direct printing. | P2 | M06 | — |
| `FR-FND-16` | The system SHOULD support pack hierarchy and UoM conversion. | P2 | M07 | AC-M07-01..04 |

### 5.2 Inventory core

| ID | Requirement | Priority | Module | Verification |
|---|---|---|---|---|
| `FR-INV-01` | The system MUST maintain stock at SKU + location + LPN + lot + serial + status level. | P1 | M11 | AC-M11-01 |
| `FR-INV-02` | The system MUST record every stock change in an append-only ledger with actor, source document, reason and timestamp. | P1 | M11 | AC-M11-01/04 |
| `FR-INV-03` | The system MUST compute available, allocated, picked, staged and on-hand quantities unambiguously. | P1 | M11 | AC-M11-04 |
| `FR-INV-04` | The system MUST prevent negative available and on-hand quantities under concurrency. | P1 | M11 | AC-M11-02/03 |
| `FR-INV-05` | The system MUST reconcile ledger and stock-record totals daily and alert on drift. | P1 | M11 | AC-M11-06 |
| `FR-INV-06` | The system MUST manage LPNs with contents, location, parent/child, split, merge and status. | P1 | M12 | AC-M12-01..05 |
| `FR-INV-07` | The system MUST capture and enforce lot numbers for lot-controlled items. | P1 | M13 | AC-M13-01..04 |
| `FR-INV-08` | The system MUST capture and enforce unique serials for serialised items. | P1 | M14 | AC-M14-01..05 |
| `FR-INV-09` | The system MUST capture expiry and apply shelf-life policy, FEFO allocation and automatic expiry status. | P1 | M15 | AC-M15-01..05 |
| `FR-INV-10` | The system MUST exclude expired stock from allocation and shipping without an audited manager override. | P1 | M15 | AC-M15-02 |
| `FR-INV-11` | The system MUST support holds at stock, LPN, lot and serial level with mandatory reason and controlled release. | P1 | M16 | AC-M16-01..05 |
| `FR-INV-12` | The system MUST remove held/quarantined/expired stock from availability immediately. | P1 | M16 | AC-M16-01/02 |
| `FR-INV-13` | The system MUST support reason-coded adjustments with approval thresholds and reversal. | P1 | M17 | AC-M17-01..05 |
| `FR-INV-14` | The system MUST support blind cycle counts, tolerance rules, recounts and approval before posting. | P1 | M18 | AC-M18-01..06 |
| `FR-INV-15` | The system MUST support trigger-based counts from short picks, stock-not-found and manual flags. | P1 | M18 | AC-M18-05 |
| `FR-INV-16` | The system MUST provide lot/serial upstream and downstream traceability and a recall impact report. | P1 | M20 | AC-M20-01..05 |
| `FR-INV-17` | The system SHOULD support full physical inventory with freeze, snapshot, reconciliation and bulk posting. | P2 | M19 | AC-M19-01..05 |
| `FR-INV-18` | The system SHOULD support scheduled stock snapshots and opportunistic counts. | P2 | M11, M18 | — |

### 5.3 Inbound

| ID | Requirement | Priority | Module | Verification |
|---|---|---|---|---|
| `FR-INB-01` | The system MUST maintain suppliers and purchase orders with lines, expected dates and status. | P1 | M21 | AC-M21-01 |
| `FR-INB-02` | The system MUST enforce over/under-receipt tolerance and prevent receipt against a cancelled PO. | P1 | M21 | AC-M21-02 |
| `FR-INB-03` | The system MUST preserve PO amendment history and prevent reduction below received quantity. | P1 | M21 | AC-M21-03 |
| `FR-INB-04` | The system MUST support partial and multiple receipts per PO. | P1 | M21, M23 | AC-M21-01 |
| `FR-INB-05` | The system MUST support manual ASNs, appointments, check-in and a receiving schedule. | P1 | M22 | AC-M22-01..03 |
| `FR-INB-06` | The system MUST ensure ASN/appointment data never creates stock without a receipt. | P1 | M22 | AC-M22-04 |
| `FR-INB-07` | The system MUST support scan-driven receiving of PO/ASN/LPN/GTIN with quantity, lot, expiry and serial capture. | P1 | M23 | AC-M23-01 |
| `FR-INB-08` | The system MUST record damaged and good quantities separately with reason codes. | P1 | M23 | AC-M23-03 |
| `FR-INB-09` | The system MUST route QC-required stock to quarantine and non-QC stock to putaway automatically. | P1 | M23 | AC-M23-04 |
| `FR-INB-10` | The system MUST make receipts resumable and idempotent without duplicate posting. | P1 | M23 | AC-M23-07 |
| `FR-INB-11` | The system MUST support blind/unknown-item receipt into quarantine with a master-data task. | P1 | M23 | EX-M23-01 |
| `FR-INB-12` | The system MUST support QC tasks, configurable checklists, results, disposition and release authority. | P1 | M24 | AC-M24-01..05 |
| `FR-INB-13` | The system MUST prevent QC-required stock from becoming available before pass or authorised waiver. | P1 | M24 | AC-M24-02 |
| `FR-INB-14` | The system MUST generate directed putaway tasks with a valid suggested location and rule trace. | P1 | M25 | AC-M25-01/05 |
| `FR-INB-15` | The system MUST validate putaway by scanning LPN and location and block invalid destinations. | P1 | M25 | AC-M25-02/03 |
| `FR-INB-16` | The system MUST support authorised putaway override with reason and audit. | P1 | M25 | AC-M25-04 |
| `FR-INB-17` | The system MUST surface no-valid-location exceptions with controlled options. | P1 | M25 | AC-M25-06 |
| `FR-INB-18` | The system SHOULD support cross-docking and flow-through with demand matching. | P2 | M26 | AC-M26-01..05 |

### 5.4 Storage and internal movement

| ID | Requirement | Priority | Module | Verification |
|---|---|---|---|---|
| `FR-STO-01` | The system MUST support scan-validated internal moves with reason and atomic ledger posting. | P1 | M27 | AC-M27-01/02/05 |
| `FR-STO-02` | The system MUST support inter-warehouse transfers with in-transit stock and receiving at destination. | P1 | M27 | AC-M27-03/04 |
| `FR-STO-03` | The system MUST block moving allocated stock unless explicitly configured otherwise. | P1 | M27 | AC-M27-06 |
| `FR-STO-04` | The system MUST support min/max replenishment, task generation, urgent requests and capacity enforcement. | P1 | M28 | AC-M28-01..06 |
| `FR-STO-05` | The system MUST ensure replenishment never changes total on-hand. | P1 | M28 | AC-M28-06 |
| `FR-STO-06` | The system SHOULD support demand-based and wave-driven replenishment. | P2 | M28 | — |

### 5.5 Outbound

| ID | Requirement | Priority | Module | Verification |
|---|---|---|---|---|
| `FR-OUT-01` | The system MUST maintain customers, ship-to addresses and sales orders with lines, priority and requested dates. | P1 | M30 | AC-M30-01 |
| `FR-OUT-02` | The system MUST support order holds, partial shipment, backorders and cancellation rules by state. | P1 | M30 | AC-M30-02/04/05 |
| `FR-OUT-03` | The system MUST make order import idempotent by external ID. | P1 | M30, M40 | AC-M30-03 |
| `FR-OUT-04` | The system MUST allocate only available stock using FIFO/FEFO/LIFO/nearest and lot requirements. | P1 | M31 | AC-M31-01/02 |
| `FR-OUT-05` | The system MUST prevent double allocation under concurrency. | P1 | M31 | AC-M31-04 |
| `FR-OUT-06` | The system MUST support partial allocation with explicit unallocated quantity and reason. | P1 | M31 | AC-M31-03/06 |
| `FR-OUT-07` | The system MUST support deallocation on cancel/hold/exception with audit. | P1 | M31 | AC-M31-05 |
| `FR-OUT-08` | The system MUST support wave creation, release, task generation, assignment, monitoring and close. | P1 | M32 | AC-M32-01..06 |
| `FR-OUT-09` | The system MUST prevent release of unallocated orders and duplicate task generation. | P1 | M32 | AC-M32-03/05 |
| `FR-OUT-10` | The system MUST support discrete, batch and zone picking with scan validation of location, item, lot/serial and quantity. | P1 | M33 | AC-M33-01/02/06 |
| `FR-OUT-11` | The system MUST support short picks with reason, order impact and count trigger. | P1 | M33 | AC-M33-03 |
| `FR-OUT-12` | The system MUST support stock-not-found reporting with count and reallocation. | P1 | M33 | AC-M33-04 |
| `FR-OUT-13` | The system MUST ensure picked stock is unavailable to other orders and duplicate confirmation is idempotent. | P1 | M33 | AC-M33-05/07 |
| `FR-OUT-14` | The system MUST support pack verification, carton contents, packing slips and carton labels. | P1 | M34 | AC-M34-01..06 |
| `FR-OUT-15` | The system MUST block packing of missing, extra or unverified items. | P1 | M34 | AC-M34-04 |
| `FR-OUT-16` | The system MUST support staging, load validation, ship confirmation and partial shipment. | P1 | M35 | AC-M35-01..05 |
| `FR-OUT-17` | The system MUST ensure shipped stock leaves on-hand exactly once and is traceable to shipment. | P1 | M35 | AC-M35-04/06 |
| `FR-OUT-18` | The system MUST capture carrier, vehicle, seal, time and user at dispatch. | P1 | M35 | AC-M35-03 |
| `FR-OUT-19` | The system SHOULD integrate carrier APIs for labels, tracking and manifests. | P2 | M36 | AC-M36-01..06 |
| `FR-OUT-20` | The system SHOULD support cluster picking and put-wall workflows. | P2 | M33 | — |

### 5.6 Returns and value-added

| ID | Requirement | Priority | Module | Verification |
|---|---|---|---|---|
| `FR-REV-01` | The system MUST support RMA creation, authorisation, receipt, inspection, grading, disposition and closure. | P1 | M37 | AC-M37-01..07 |
| `FR-REV-02` | The system MUST prevent returned stock from becoming available before inspection. | P1 | M37 | AC-M37-03 |
| `FR-REV-03` | The system MUST match returned serials to original shipments or flag exceptions. | P1 | M37 | AC-M37-04 |
| `FR-REV-04` | The system MUST enforce return quantity limits and quarantine over-returns/no-RMA returns. | P1 | M37 | AC-M37-07 |
| `FR-REV-05` | The system SHOULD support a customer returns portal and exchanges. | P2 | M37 | — |
| `FR-REV-06` | The system MAY support kitting/VAS with component genealogy. | P3 | M38 | AC-M38-01..05 |

### 5.7 Management and platform

| ID | Requirement | Priority | Module | Verification |
|---|---|---|---|---|
| `FR-ADM-01` | The system MUST provide a role-based dashboard with inbound, outbound, inventory, exception and KPI views. | P1 | M01 | AC-M01-01..04 |
| `FR-ADM-02` | The system MUST provide an exception queue with owner, age and drill-through. | P1 | M01 | AC-M01-02 |
| `FR-ADM-03` | The system MUST send in-app, email and webhook notifications for defined critical events with acknowledgement/escalation. | P1 | M02 | AC-M02-01..04 |
| `FR-ADM-04` | The system MUST provide operational, inventory, quality, service and traceability reports with a KPI definition register. | P1 | M39 | AC-M39-01..06 |
| `FR-ADM-05` | The system MUST ensure dashboards and reports agree for the same filters and period. | P1 | M39 | AC-M39-02 |
| `FR-ADM-06` | The system MUST provide a versioned REST API, external IDs, idempotency, webhooks, CSV import/export and integration health. | P1 | M40 | AC-M40-01..07 |
| `FR-ADM-07` | The system MUST prevent any integration path from bypassing core business rules or tenant isolation. | P1 | M40 | AC-M40-05/06 |
| `FR-ADM-08` | The system SHOULD support EDI, SSO and scheduled report delivery. | P2 | M36, M40 | — |
| `FR-ADM-09` | The system MAY support 3PL multi-client billing and portal. | P3 | — | — |
| `FR-ADM-10` | The system MAY support AI-assisted exception summaries and recommendations. | P3 | — | — |

### 5.8 Requirement count

| Domain | P1 | P2 | P3 | Total |
|---|---|---|---|---|
| Foundation | 14 | 2 | 0 | 16 |
| Inventory | 16 | 2 | 0 | 18 |
| Inbound | 17 | 1 | 0 | 18 |
| Storage | 5 | 1 | 0 | 6 |
| Outbound | 18 | 2 | 0 | 20 |
| Returns/VAS | 4 | 1 | 1 | 6 |
| Management/Platform | 7 | 1 | 2 | 10 |
| **Total** | **81** | **10** | **3** | **94** |

The 81 P1 requirements are the contractual MVP requirement set. They are supported by 34 modules and 6 golden workflows.

---

## 6. Business rules

Global rules (`BR-G-01`–`BR-G-10`) are in `features/03-functional-catalog.md` §1.3. Domain rules (`BR-Mxx-nn`) are in each module. The following are the non-negotiable product invariants repeated here because they override any feature convenience:

| ID | Invariant |
|---|---|
| `INV-01` | On-hand is derived from the ledger, never directly edited. |
| `INV-02` | Available and on-hand can never be negative. |
| `INV-03` | Held, quarantined, expired or damaged stock is never allocatable. |
| `INV-04` | Every stock change has an actor, a source document and a reason where applicable. |
| `INV-05` | A terminal document cannot be edited; corrections are compensating transactions. |
| `INV-06` | The same request retried must not create a second stock effect. |
| `INV-07` | A lot/serial cannot be duplicated in active stock. |
| `INV-08` | Shipped stock cannot be shipped twice. |
| `INV-09` | A user cannot approve their own above-threshold count/adjustment/override. |
| `INV-10` | Cross-tenant and cross-warehouse access is denied unless explicitly granted. |

---

## 7. Conceptual data requirements

This is a domain model, not a database schema. The architecture and database prompts must derive the schema from it.

### 7.1 Core entities

| Entity | Key attributes | Relationships |
|---|---|---|
| Company | code, name, time zone, currency | has warehouses |
| Warehouse | code, name, time zone, calendar, policy | has zones, locations, stock |
| Zone | code, purpose, temperature, hazmat, pick sequence | has locations |
| Location | code/address, type, capacity, status, constraints | belongs to zone; holds stock/LPN |
| Item (SKU) | code, description, base UoM, control flags, storage policy | has GTINs, supplier/customer refs |
| GTIN/Barcode | value, pack level, type | maps to item |
| Supplier | code, name, contacts, lead time | has POs |
| Customer | code, name, contacts | has ship-tos, orders |
| ShipTo | code, address, carrier prefs | belongs to customer |
| PurchaseOrder | number, supplier, warehouse, dates, status | has lines |
| POLine | item, qty, expected date, received qty | belongs to PO |
| ASN | number, supplier, ETA, carrier, status | references POs |
| Receipt | number, PO/ASN, dock, status, timestamps | has lines, creates stock |
| ReceiptLine | item, expected, received, damaged, lot, expiry, serials | belongs to receipt |
| Inspection | number, receipt/return, plan, result, disposition | references stock |
| LPN | code, type, status, location, parent | contains stock |
| StockRecord | item, location, LPN, lot, serial, status, qty, allocated | derives from ledger |
| Lot | number, item, dates, supplier, status | groups stock |
| Serial | number, item, status, location, shipment | identifies units |
| LedgerEntry | type, item, from/to location, qty, status, source doc, actor, time | immutable |
| SalesOrder | number, customer, ship-to, dates, priority, status | has lines |
| OrderLine | item, qty, allocated, picked, shipped, lot/serial requirement | belongs to order |
| Wave | number, warehouse, rule, status | groups orders/tasks |
| Task (pick/putaway/replenish/count) | type, source, destination, item, qty, assignee, status | belongs to wave/document |
| Carton/Shipment | number, order, carrier, contents, status, tracking | has cartons |
| Load | number, carrier, vehicle, shipments | groups shipments |
| Return/RMA | number, customer, original order, status, disposition | has lines |
| Count | number, scope, status, snapshot | has count lines |
| Adjustment | number, stock record, delta, reason, approver, status | posts ledger |
| Hold | scope, reason, status, actor | applies to stock/lot/serial |
| User | identity, status, scope | has roles |
| Role | name, permissions | assigned to users |
| AuditEvent | actor, action, entity, before/after, time, device | immutable |
| IntegrationMessage | direction, type, external ID, status, payload ref, error | correlates to entities |

### 7.2 Key relationships and constraints

```mermaid
erDiagram
  COMPANY ||--o{ WAREHOUSE : operates
  WAREHOUSE ||--o{ ZONE : contains
  ZONE ||--o{ LOCATION : contains
  ITEM ||--o{ STOCK_RECORD : identifies
  LOCATION ||--o{ STOCK_RECORD : holds
  LPN ||--o{ STOCK_RECORD : contains
  LOT ||--o{ STOCK_RECORD : groups
  SERIAL ||--o| STOCK_RECORD : identifies
  STOCK_RECORD ||--o{ LEDGER_ENTRY : changes
  SUPPLIER ||--o{ PURCHASE_ORDER : receives
  PURCHASE_ORDER ||--o{ PO_LINE : has
  PURCHASE_ORDER ||--o{ RECEIPT : fulfilled_by
  RECEIPT ||--o{ RECEIPT_LINE : has
  RECEIPT ||--o{ INSPECTION : may_require
  CUSTOMER ||--o{ SALES_ORDER : places
  SALES_ORDER ||--o{ ORDER_LINE : has
  SALES_ORDER ||--o{ SHIPMENT : fulfilled_by
  SHIPMENT ||--o{ CARTON : contains
  WAVE ||--o{ ORDER_LINE : releases
  TASK }o--|| WAREHOUSE : executes_in
  RETURN ||--o{ RETURN_LINE : has
  COUNT ||--o{ COUNT_LINE : has
  ADJUSTMENT }o--|| STOCK_RECORD : corrects
```

### 7.3 Data rules

- All quantities stored in base UoM with fixed precision.
- All timestamps UTC; display in warehouse time zone.
- Every operational table carries `warehouse_id` (and later `owner_id`); every query scopes by tenant.
- External systems' identifiers stored alongside internal IDs with a uniqueness constraint.
- Soft delete/deactivation only for operational entities; no cascade delete of history.
- Ledger and audit tables are append-only.

---

## 8. Workflow requirements

The MVP MUST implement the workflows in `workflows/04-business-workflows.md`:

| Workflow | MVP | Acceptance |
|---|---|---|
| WF-01 PO to receipt | Yes | G1 |
| WF-02 QC and disposition | Yes | G1 |
| WF-03 Directed putaway | Yes | G1 |
| WF-04 Allocation and wave | Yes | G2 |
| WF-05 Picking, short pick, not found | Yes | G2 |
| WF-06 Pack, stage, ship | Yes | G2 |
| WF-07 Cycle count and adjustment | Yes | G4 |
| WF-08 Returns | Yes | G3 |
| WF-09 Replenishment | Yes | G2 |
| WF-10 Hold and recall | Yes | G5 |
| WF-11 Transfers | Yes | — |
| WF-12 Cross-dock | P2 | — |
| WF-13 Order change/cancel | Yes | G2 |
| WF-14 Expiry disposal | Yes | G1/G4 |
| WF-15 Physical inventory | P2 | — |

---

## 9. Non-functional requirements

The full, justified NFR set is `06-non-functional-requirements.md`. Summary of binding MVP targets:

| Area | Target |
|---|---|
| Availability | ≥ 99.9% during operating hours |
| Scan response | ≤ 300 ms p95 server, ≤ 800 ms p99 |
| Stock commit | ≤ 500 ms p95 |
| Allocation (50 lines) | ≤ 2 s p95 |
| Dashboard | ≤ 3 s p95 |
| Import (50k rows) | ≤ 10 min with row errors |
| RTO / RPO | ≤ 1 h / ≤ 15 min |
| Concurrency | 40 concurrent, zero double allocation/negative stock |
| Security | OWASP ASVS L2 baseline; tenant isolation; MFA for admins |
| Accessibility | WCAG 2.2 AA for office screens |
| Devices | Last 2 browser versions; Android 10+; keyboard-wedge scanners |
| Offline | No offline transactions; safe retry; manual fallback |
| Retention | 3 years operational / 7 years audit (configurable) |

---

## 10. Integration requirements

| Integration | MVP | Direction | Method |
|---|---|---|---|
| ERP master data (items, suppliers, customers) | Yes | In | CSV/API |
| PO import | Yes | In | CSV/API |
| Order import | Yes | In | CSV/API |
| Shipment/receipt confirmation | Yes | Out | Webhook/API |
| Inventory adjustment advice | Yes | Out | Webhook/API |
| Carrier labels/manifest | P2 | Out/In | API |
| EDI 850/856/940/945/846 | P2 | Both | EDI |
| SSO/SAML/OIDC | P2 | In | SAML/OIDC |
| BI extract | P2 | Out | API/CSV/replica |
| Automation/WES | P3 | Both | Partner API |

Mandatory integration properties: external IDs, idempotency, versioning, signed webhooks, retries, dead-letter, correlation IDs, health dashboard, no business-rule bypass, tenant isolation.

---

## 11. Reporting requirements

MVP MUST provide:

1. **Inbound:** expected vs received, receipt discrepancies, QC backlog/results, dock-to-stock, putaway backlog.
2. **Inventory:** on-hand by SKU/location/lot/status, availability, ageing, near-expiry, slow-moving, capacity utilisation, holds.
3. **Outbound:** open orders, allocation/shortage, wave progress, short picks, pack/ship status, on-time shipment, fill rate, backorders.
4. **Quality:** receiving discrepancy rate, QC rejection, picking accuracy, count accuracy, damage.
5. **Traceability:** lot/serial trace, recall impact.
6. **Productivity:** lines/units per person-hour by function.
7. **Audit/exception:** open/closed exceptions, adjustment reasons, user activity.

Every metric MUST have a documented formula, source, grain and exclusions, and MUST be drillable to records. No metric may be shown as zero when data is insufficient.

---

## 12. Assumptions and decisions

All product decisions are **provisional** until approved in `decisions/07-assumptions-and-decisions.md`. The MVP depends especially on:

- PD-03/OD-03 3PL stance (owner dimension reserved).
- PD-13/OD-06 UoM — the highest commercial risk.
- PD-12/OD-07 offline stance.
- OD-01 design partner.
- OD-18 module freeze.
- OD-16 NFR targets.

**No open decision may be resolved silently by a downstream agent.** If an implementation requires an unresolved choice, stop and ask the Product Owner.

---

## 13. Release criteria

The MVP is releasable only when:

1. All 81 P1 requirements are implemented and verified against their acceptance criteria.
2. Golden workflows G1–G6 pass with production-like data and real hardware.
3. NFR targets in §9 are met and verified.
4. Security review/pen test complete; critical/high findings closed.
5. Backup/restore and DR drill successful.
6. Barcode/label compatibility verified.
7. Data import validated with pilot master data.
8. Training and manual fallback complete.
9. No open severity-1/2 defects.
10. Pilot operational acceptance signed.

Full checklist: `08-mvp-definition.md` §9.

---

## 14. Traceability

| Business goal | Requirements | Workflows | Modules |
|---|---|---|---|
| G-01 Inventory trust | FR-INV-01..05, FR-INV-13..16 | WF-07, WF-10, WF-15 | M11, M17, M18, M20 |
| G-02 Directed execution | FR-INB-14..17, FR-OUT-04..18 | WF-03..06 | M25, M31–M35 |
| G-03 Faster inbound | FR-INB-05..12 | WF-01, WF-02 | M22–M24 |
| G-04 On-time fulfilment | FR-OUT-08..18, FR-ADM-01..05 | WF-04..06 | M30–M35, M39 |
| G-05 Traceability | FR-INV-07/08/16, FR-REV-01..04 | WF-08, WF-10 | M13, M14, M20, M37 |
| G-06 Fast adoption | FR-FND-08/11, NFR-US | All | M06, UX |
| G-07 Integration confidence | FR-ADM-06/07, NFR-IN | All | M40 |
| G-08 Commercial validation | OD-01, MVP metrics | G1–G6 | All |

---

## 15. Glossary

| Term | Definition |
|---|---|
| **Allocation** | Reserving specific stock records to an order line before picking |
| **ASN** | Advance Ship Notice: electronic notice of an inbound shipment |
| **Available** | On-hand minus allocated, held, quarantined, expired and damaged |
| **Blind count** | A count where the counter cannot see the expected quantity |
| **Cross-dock** | Receiving and shipping without putaway |
| **Cycle count** | A small, ongoing count of selected stock instead of a full physical count |
| **Dock-to-stock** | Time from vehicle arrival to stock available in a storage location |
| **FEFO / FIFO / LIFO** | First-Expired-First-Out / First-In-First-Out / Last-In-First-Out |
| **GTIN** | GS1 trade-item identifier (8/12/13/14 digits) |
| **Handling unit** | A pallet, carton, tote or container tracked as one unit |
| **Hold** | A status that prevents stock from being allocated or moved |
| **LPN** | License Plate Number: unique identifier of a handling unit |
| **Lot / batch** | A production or receipt grouping with shared attributes |
| **Pick face** | A forward location from which picking happens |
| **Putaway** | Directed movement from receiving to storage |
| **Quarantine** | Non-allocatable status for stock awaiting inspection/disposition |
| **Replenishment** | Moving stock from reserve to a forward pick location |
| **Reserve** | Bulk storage behind the pick face |
| **Short pick** | Confirming less than the instructed pick quantity |
| **SSCC** | GS1 18-digit identifier for a logistic unit |
| **Staging** | Holding packed shipments ready for loading |
| **Task interleaving** | Combining tasks (e.g. putaway on the way back from a pick) — P2/P3 |
| **Wave** | A grouped release of orders/work for picking |
| **3PL** | Third-Party Logistics provider operating warehousing for multiple clients |
| **WES / WCS** | Warehouse Execution / Control System — automation orchestration layers |

---

## 16. Open questions for the Product Owner

1. **OD-01:** Who is the first design partner, and can we observe their operation before build?
2. **OD-06:** Do they receive pallets/cases and pick eaches? If yes, UoM moves into MVP.
3. **OD-03/PD-15:** Is 3PL a real pipeline opportunity or a hypothetical?
4. **OD-07:** What is the actual connectivity at the dock and in the aisles?
5. **OD-18:** Approve the 34-module MVP freeze.
6. **OD-16:** Accept 99.9% / 1 h / 15 min as commercial targets?
7. **PD-08:** Are customers expected to have an ERP/accounting system for valuation?
8. **OD-11:** Is "Meridian WMS" the name to keep?
9. **OD-12:** Which scanner and printer models must be certified?
10. **OD-19:** Is any AI claim needed for launch, or can it wait?

Until these are answered, the PRD is a **complete draft**, not a build contract.
