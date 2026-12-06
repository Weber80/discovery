# 03 — Functional Catalog

| Field | Value |
|---|---|
| Document | Functional catalog |
| Version | 1.0 |
| Date | 2026-12-06 |
| Modules | 40 |
| Status | Draft for Product Owner review |
| Related | `../PRD.md`, `../workflows/04-business-workflows.md`, `../08-mvp-definition.md` |

> **How to read this document.** Each module describes *what the product must do*, not how it will be built. Feature IDs (`F01-01`) and acceptance criteria IDs (`AC-M01-01`) are stable references used by the PRD, the workflow document and the downstream prompts. Business rules are written as testable statements. Phase tags use the definitions in §2.

---

## 1. Conventions

### 1.1 Identifiers

| Prefix | Meaning | Example |
|---|---|---|
| `M01`–`M40` | Module identifier | `M17` Cycle Counting |
| `F<module>-<nn>` | Feature inside a module | `F17-03` Trigger-based count |
| `BR-<module>-<nn>` | Business rule | `BR-M11-02` No negative available stock |
| `AC-<module>-<nn>` | Acceptance criterion | `AC-M23-04` Over-receipt requires reason |
| `EX-<module>-<nn>` | Documented exception | `EX-M33-02` Stock not found at pick face |
| `PD-xx` | Product decision (see `00-project-context.md` §4) | `PD-07` |
| `OD-xx` | Open decision (see `decisions/07-assumptions-and-decisions.md`) | `OD-12` |

### 1.2 Inventory status values (global)

| Status | Allocatable? | Meaning |
|---|---|---|
| `AVAILABLE` | Yes | Physically present, released for use |
| `ALLOCATED` | No (reserved) | Reserved to an order, still in location |
| `PICKED` | No | Physically retrieved, not yet packed |
| `STAGED` | No | Packed and waiting for load/ship |
| `QUARANTINE` | No | Awaiting inspection or disposition |
| `HOLD` | No | Blocked by user/quality/recall; reason mandatory |
| `DAMAGED` | No | Known damaged, awaiting scrap/return |
| `EXPIRED` | No | Past expiry date; FEFO excludes it |
| `IN_TRANSIT` | No | Between warehouses / on transfer |

Status is held at **stock-record level** (SKU + location + LPN + lot + serial + status), never only at SKU level. A single SKU may simultaneously have stock in several statuses. `[Design rule derived from research §5.2]`

### 1.3 Universal business rules

These apply to every module and are not repeated in full below.

| ID | Rule |
|---|---|
| `BR-G-01` | Every stock-changing action writes an immutable ledger entry with user, timestamp, device, reason (where applicable) and before/after quantity. |
| `BR-G-02` | No stock quantity may become negative. Adjustments that would do so must be blocked. |
| `BR-G-03` | Every scan-validated action must be idempotent: re-submitting the same device request must not double-post. |
| `BR-G-04` | Quantities are stored in the SKU base unit of measure with fixed decimal precision; display units are conversions only. |
| `BR-G-05` | A record in a terminal state (`CLOSED`, `CANCELLED`, `SHIPPED`, `POSTED`) is immutable except through a reversal transaction that is itself audited. |
| `BR-G-06` | Destructive deletes are prohibited for operational records; deactivate/void with reason instead. |
| `BR-G-07` | All timestamps stored in UTC, displayed in the warehouse time zone. |
| `BR-G-08` | A user may only act within warehouses and functions granted by role (see M08). |
| `BR-G-09` | Configuration changes that affect stock movement rules are versioned and audited. |
| `BR-G-10` | Any operation that can fail partially (receipt, pick, ship, transfer) must be transactional at the business-document level or explicitly resumable. |

### 1.4 Phase definitions

| Phase | Definition |
|---|---|
| **MVP** | Required for the first production customer to run a coherent end-to-end cycle: receive → inspect → put away → hold/allocate → pick → pack → ship → return → count. |
| **P2** | Required for multi-site scale, richer automation-free workflows, or the first 3PL/omnichannel customers. Not required for first go-live. |
| **P3** | Advanced optimisation, automation, AI or vertical depth. Evaluated only after P2 adoption data. |

### 1.5 Depth rule

A module marked **MVP** must be usable in production at the stated depth. It is not a placeholder. Where a module has an MVP core and a later extension, both are stated explicitly (e.g. *Barcode: MVP core; label designer P2*).

---

## 2. Module index

| ID | Module | Phase | Primary users | One-line purpose |
|---|---|---|---|---|
| M01 | Dashboard & Operational Command Center | MVP | Manager, supervisor, executive | Single view of work, stock risk and exceptions |
| M02 | Notifications, Alerts & Escalation | MVP | All | Push the right exception to the right person |
| M03 | Company, Warehouse & Site Configuration | MVP | Administrator | Define the operating entity and sites |
| M04 | Zones, Location Types, Locations & Capacity | MVP | Administrator, supervisor | Model physical storage and its constraints |
| M05 | Product & Item Master | MVP | Administrator, purchasing | Define what can be stocked and how it is controlled |
| M06 | Barcode, Label & Identification | MVP / P2 | All operational | Identify everything by scan, print compliant labels |
| M07 | Units of Measure, Packaging & Conversions | P2 | Administrator, purchasing | Move between each/case/pallet correctly |
| M08 | Users, Roles & Permissions | MVP | Administrator | Control who can do what, where |
| M09 | Audit Trail & Activity Log | MVP | Administrator, auditor, manager | Prove what happened and who did it |
| M10 | System Configuration & Rules | MVP | Administrator | Change behaviour without code |
| M11 | Inventory Ledger & Stock State | MVP | All | Be the authoritative record of stock |
| M12 | LPN / Handling Unit Management | MVP | Receiving, putaway, picking | Track pallets, cartons and totes as units |
| M13 | Lot & Batch Management | MVP | Receiving, QC, inventory | Group stock by production/receipt lot |
| M14 | Serial Number Management | MVP | Receiving, picking, service | Track individual units |
| M15 | Expiry, Shelf Life & FEFO | MVP | Receiving, allocation, QC | Prevent shipping expired stock |
| M16 | Holds, Quarantine & Status Control | MVP | QC, inventory, manager | Stop suspect stock from moving |
| M17 | Inventory Adjustments & Reason Codes | MVP | Inventory controller, supervisor | Correct stock with accountability |
| M18 | Cycle Counting | MVP | Inventory controller | Verify stock continuously |
| M19 | Physical Inventory | P2 | Inventory controller, finance | Full wall-to-wall count |
| M20 | Traceability & Genealogy | MVP | QC, compliance, customer service | Answer "where did this lot go?" |
| M21 | Supplier & Purchase Order Management | MVP | Purchasing | Create and track inbound demand |
| M22 | ASN, Appointments & Receiving Schedule | MVP / P2 | Receiving, supervisor | Know what is coming and when |
| M23 | Receiving & Receipt Capture | MVP | Receiving clerk | Record what actually arrived |
| M24 | Quality Inspection & Disposition | MVP | QC inspector | Decide what is usable |
| M25 | Directed Putaway | MVP | Putaway operator | Put stock in the best valid location |
| M26 | Cross-Docking & Flow-Through | P2 | Supervisor, receiving | Move inbound straight to outbound |
| M27 | Internal Transfers & Stock Movements | MVP | All operational | Move stock without a customer order |
| M28 | Replenishment | MVP | Supervisor, replenisher | Keep pick faces supplied |
| M29 | Labour Management & Productivity | P2 | Supervisor, manager | Measure and improve task performance |
| M30 | Customer & Sales Order Management | MVP | Customer service, sales | Capture and track outbound demand |
| M31 | Allocation & Reservation | MVP | Supervisor, system | Reserve the right stock for the right order |
| M32 | Wave Planning & Work Release | MVP | Supervisor | Group and release work efficiently |
| M33 | Picking | MVP | Picker | Retrieve the right stock, verified |
| M34 | Packing & Cartonisation | MVP | Packer | Turn picked stock into shipments |
| M35 | Staging, Loading & Shipping | MVP | Shipping coordinator | Get the right shipment on the right truck |
| M36 | Carrier, Manifest & Parcel Integration | P2 | Shipping coordinator | Produce labels, manifests, tracking |
| M37 | Returns, RMA & Reverse Logistics | MVP | Customer service, returns clerk | Take stock back correctly |
| M38 | Value-Added Services & Kitting | P3 | Supervisor, VAS operator | Transform stock before shipment |
| M39 | Reporting & Analytics | MVP | Manager, executive, analyst | Measure performance with standard formulas |
| M40 | Integration, API & Data Exchange | MVP / P2 | Administrator, integrator | Connect to ERP, OMS, carriers, partners |

**Deferred beyond this catalog (not modules in the 40):** 3PL multi-client ownership and billing, yard management, dock appointment optimisation, voice picking, automation/WES/WCS, slotting optimisation, embedded AI agents, full EDI suite. Each is addressed in `decisions/07-assumptions-and-decisions.md` and `08-mvp-definition.md`.

---

## 3. Foundation modules

### M01 — Dashboard & Operational Command Center

**Phase:** MVP · **Depends on:** M11, M18, M23, M31, M33, M35, M39

**Purpose.** Give managers and supervisors one screen that answers: *What must be done now, what is late, what is at risk, and where is the stock wrong?*

**Problems solved.** Managers learn about problems at shift end; work is invisible until a customer complains; exceptions are buried in lists; there is no shared definition of "today's workload".

**Primary users.** Warehouse manager, operations supervisor, executive (read-only).

**Functionality.**
- `F01-01` **Role-based home.** Dashboard content differs by role: supervisor sees work queues and exceptions; manager sees KPIs and capacity; executive sees cross-site trends.
- `F01-02` **Inbound board.** Expected receipts for today/next 3 days, arrived-not-received, receiving backlog, QC backlog, putaway backlog, dock-to-stock ageing.
- `F01-03` **Outbound board.** Open orders, allocated-not-released, released-not-picked, picked-not-packed, packed-not-shipped, orders at risk of missing cut-off.
- `F01-04` **Inventory health.** Stock by status (available/quarantine/hold/expired), locations over/under capacity, stale stock, negative-attempt count, count variances open.
- `F01-05` **Exception queue.** One prioritised list of unresolved exceptions across modules (short picks, missing stock, over-receipt, damaged, label failures, integration errors), with owner and age.
- `F01-06` **KPI tiles.** On-time shipment, dock-to-stock, picking accuracy, inventory accuracy, lines per hour, open backorders, perfect order — using the formulas in M39.
- `F01-07` **Drill-through.** Every tile and queue row links to the filtered operational list that produced it.
- `F01-08` **Shift handover view.** Open work, unresolved exceptions and notes for the next shift.

**Business rules.**
- `BR-M01-01` Dashboard figures must come from the same ledger/status source as operational screens; no separately maintained summary that can drift.
- `BR-M01-02` "At risk" is computed from promised ship date/time and remaining work, not from a manual flag.
- `BR-M01-03` Exception queue items remain until resolved or explicitly deferred with reason and owner.
- `BR-M01-04` A user only sees data for warehouses in their scope (M08).

**Exceptions.**
- `EX-M01-01` Metric cannot be computed because required timestamps are missing → show "insufficient data", never a fabricated value.
- `EX-M01-02` Queue grows beyond display threshold → paginate and show count, not silent truncation.

**Acceptance criteria.**
- `AC-M01-01` A supervisor can see, within one screen, every receipt and order that is late or at risk for the current shift, and drill into each.
- `AC-M01-02` Every exception type raised by M23–M37 appears in the exception queue with source document, age and owner.
- `AC-M01-03` KPI tiles match the corresponding report for the same period and filters.
- `AC-M01-04` A user without warehouse access cannot see that warehouse's tiles via UI or direct URL.

**Open questions.** OD-05 (which KPIs are shown to which role by default).

---

### M02 — Notifications, Alerts & Escalation

**Phase:** MVP · **Depends on:** M08, M10, M40

**Purpose.** Deliver time-critical information to the person who can act, through a channel they actually check, with a record that it was sent.

**Problems solved.** Exceptions are discovered too late; alerts are noisy and ignored; no escalation when nobody responds; customers are not told about delays.

**Primary users.** All users (recipients); administrators (configuration).

**Functionality.**
- `F02-01` **Event-driven notifications.** Triggered by defined events: receipt discrepancy, QC fail, putaway blocked, stock not found, short pick, order at risk, carrier label failure, count variance over tolerance, integration failure, hold applied.
- `F02-02` **Channels.** In-app notification centre (MVP); email (MVP); webhook (MVP for integration events); SMS/Teams/Slack (P2).
- `F02-03` **Recipient rules.** By role, warehouse, shift, and explicit owner; on-call rota (P2).
- `F02-04` **Severity and suppression.** Info / warning / critical; duplicate suppression window; quiet hours for non-critical.
- `F02-05` **Escalation.** If a critical alert is unacknowledged for N minutes, escalate to the next role (configurable).
- `F02-06` **Acknowledgement.** Recipient can acknowledge/assign/resolve; state is recorded.
- `F02-07` **Digest.** Daily/shift summary of open exceptions for supervisors (MVP email).
- `F02-08` **Customer-facing status events.** Order delayed, partially shipped, return received — exposed as webhook/API events, not direct customer email in MVP.

**Business rules.**
- `BR-M02-01` Notification content must never include data the recipient cannot otherwise access.
- `BR-M02-02` A notification is a pointer to a record, not a copy of record state; stale notifications must resolve to current state.
- `BR-M02-03` Critical alerts require acknowledgement; closing the source record auto-resolves the alert.
- `BR-M02-04` Notification delivery failure is itself logged and visible to administrators.
- `BR-M02-05` Users can opt out of non-critical channels but not of critical in-app alerts.

**Exceptions.**
- `EX-M02-01` Email bounce / webhook endpoint down → retry with backoff, mark failed, surface in integration health.
- `EX-M02-02` Recipient deactivated → route to role owner and log.

**Acceptance criteria.**
- `AC-M02-01` A short pick raises an alert to the supervisor within the configured interval and appears in the exception queue.
- `AC-M02-02` A critical alert unacknowledged beyond the threshold escalates exactly once per level, with an audit trail.
- `AC-M02-03` Disabling a non-critical channel does not suppress critical in-app alerts.
- `AC-M02-04` Failed deliveries are visible to an administrator with failure reason and retry count.

---

### M03 — Company, Warehouse & Site Configuration

**Phase:** MVP · **Depends on:** M08, M10

**Purpose.** Define the legal/operating entity and each physical site, with the settings that make each warehouse behave correctly.

**Problems solved.** Every site is treated identically; time zones, calendars and numbering collide; growth to a second site requires a reimplementation.

**Primary users.** System administrator, implementation consultant.

**Functionality.**
- `F03-01` **Company profile.** Legal name, code, base currency (display only; no FX), default time zone, address, logo, document footer.
- `F03-02` **Warehouse/site record.** Code, name, address, time zone, operating calendar, status (active/inactive), default receiving/putaway/shipping settings.
- `F03-03` **Warehouse-level policy.** Whether lot/serial/expiry are required; whether QC is mandatory; allocation strategy default; count tolerance default; label defaults; units (metric/imperial).
- `F03-04` **Operating calendar.** Working days, shift patterns, cut-off times, holidays; used by dashboards and at-risk calculations.
- `F03-05` **Numbering series.** Per document type and warehouse: receipts, orders, shipments, transfers, counts, returns, LPNs, labels.
- `F03-06` **Site activation/deactivation.** Deactivate without deleting history; block new transactions while keeping read access.
- `F03-07` **Multi-site visibility.** A user may be scoped to one, several or all sites.

**Business rules.**
- `BR-M03-01` Warehouse codes are unique within the company and immutable after first stock transaction.
- `BR-M03-02` Changing lot/serial/expiry policy applies to new transactions only; historical records keep their original behaviour.
- `BR-M03-03` A warehouse with stock or open documents cannot be deleted; it can only be deactivated.
- `BR-M03-04` Document numbers are unique, gap-free per series where legally required, and never reused.
- `BR-M03-05` Cut-off times are stored per warehouse and per carrier/route where configured (P2 for carrier-specific).

**Exceptions.**
- `EX-M03-01` Attempt to deactivate a warehouse with open work → block and list blocking documents.
- `EX-M03-02` Time-zone change on a warehouse with historical data → allowed but audited; historical timestamps keep original UTC values.

**Acceptance criteria.**
- `AC-M03-01` An administrator can create a second warehouse with its own calendar, numbering and policy without code changes.
- `AC-M03-02` A user scoped to warehouse A cannot read or transact warehouse B data.
- `AC-M03-03` Deactivating a warehouse with open receipts or orders is blocked with a list of blockers.
- `AC-M03-04` Document numbers are unique per series under concurrent creation.

---

### M04 — Zones, Location Types, Locations & Capacity

**Phase:** MVP · **Depends on:** M03

**Purpose.** Model the physical warehouse precisely enough to direct work, enforce storage constraints and measure utilisation.

**Problems solved.** "Somewhere in the warehouse" inventory; putaway to unsuitable locations; capacity overflow; pickers searching; temperature/hazmat mixing errors.

**Primary users.** Administrator (setup), supervisor (maintenance), all operators (consume location barcodes).

**Functionality.**
- `F04-01` **Zone.** Logical area (receiving, reserve, forward pick, bulk, quarantine, staging, shipping, returns, damage). Zone attributes: purpose, temperature band, hazmat allowed, ownership (P2), pick priority.
- `F04-02` **Location type.** Template for behaviour: palette rack, shelving bin, floor block, flow rack, dock, staging lane, virtual/transit. Defines capacity model and allowed handling units.
- `F04-03` **Location.** Address `Aisle-Bay-Level-Bin` plus check digits/barcode; type, zone, capacity (pallets, cartons, weight, volume), status (active, blocked, full), pick sequence.
- `F04-04` **Capacity model.** At least one capacity dimension enforced in MVP (pallet positions or unit capacity); weight/volume in P2.
- `F04-05` **Location constraints.** Allowed SKUs/product families, temperature, hazmat segregation, mixing rules (same SKU only / same lot only / any).
- `F04-06` **Location status.** Active, blocked (reason, until), maintenance, full; blocked locations cannot receive putaway or replenishment.
- `F04-07` **Bulk location creation.** Generate ranges of locations from a pattern and print labels.
- `F04-08` **Location hierarchy and pick path.** Zone → aisle → bay sequence used by pick-task ordering.
- `F04-09` **Utilisation view.** Occupied vs capacity by zone/location, honeycombing indicator (empty positions inside partly used pallet racks).

**Business rules.**
- `BR-M04-01` Every stock record must reference an active location; virtual locations are explicitly typed and excluded from physical capacity.
- `BR-M04-02` A location cannot hold more than its enforced capacity; putaway must reject overflow.
- `BR-M04-03` Quarantine, hold and damaged stock must be in locations whose zone allows that status.
- `BR-M04-04` Location barcodes are unique and stable; re-labelling requires a controlled change.
- `BR-M04-05` A location with stock cannot be deactivated or deleted; it must be emptied or stock moved first.
- `BR-M04-06` Mixing rules are enforced at putaway and at transfer, not only at receiving.

**Exceptions.**
- `EX-M04-01` No valid location exists for a receipt → create putaway exception, allow controlled overflow location, alert supervisor.
- `EX-M04-02` Location barcode unreadable → manual lookup with confirmation and audit note.
- `EX-M04-03` Capacity data wrong → supervisor override with reason, flagged for correction.

**Acceptance criteria.**
- `AC-M04-01` A location can be created with zone, type, capacity and constraints, and its label can be printed and scanned.
- `AC-M04-02` Putaway to a location that would exceed capacity or violate mixing rules is rejected with a specific reason.
- `AC-M04-03` A blocked location cannot receive stock until unblocked by an authorised user.
- `AC-M04-04` The utilisation report reconciles to the sum of stock records by location.

---

### M05 — Product & Item Master

**Phase:** MVP · **Depends on:** M03 (M07 adds pack conversion in P2)

**Purpose.** Define every stockable item and the attributes that drive storage, handling, allocation and traceability.

**Problems solved.** Duplicate SKUs; missing dimensions and barcodes; wrong rotation; uncontrolled hazardous or temperature-sensitive goods; items that cannot be received or picked correctly.

**Primary users.** Administrator, purchasing, master-data steward, receiving (read-only).

**Functionality.**
- `F05-01` **Item record.** SKU, description, short description, category, brand, status (active/inactive/discontinued), base UoM, image.
- `F05-02` **Physical attributes.** Weight, dimensions, volume, stackability, fragility, orientation; used for capacity and cartonisation (P2).
- `F05-03` **Control flags.** Lot-controlled, serial-controlled, expiry-controlled, QC-required, hazmat, temperature band, country of origin.
- `F05-04` **Storage policy.** Allowed zones/location types, min/max per location, forward-pick eligibility, rotation rule (FIFO/FEFO/LIFO), shelf life minimum at receipt/ship.
- `F05-05` **Identification.** Primary GTIN/EAN/UPC, additional GTINs per pack level, internal barcode, manufacturer part number.
- `F05-06` **Supplier/customer cross-reference.** Supplier item code, customer item code, descriptions.
- `F05-07` **Kitting/BOM flag.** Marks item as kit parent or component (structure in M38/P3).
- `F05-08` **Substitutions.** Permitted substitute items for allocation/pick exceptions (P2).
- `F05-09` **Master-data quality checks.** Duplicate detection on SKU/GTIN, mandatory-field validation, bulk import with error report.
- `F05-10` **Item lifecycle.** Active → discontinued (no new inbound unless configured) → inactive (no transactions, history retained).

**Business rules.**
- `BR-M05-01` SKU codes are unique and immutable once stock exists.
- `BR-M05-02` An item cannot be made lot-controlled after stock exists unless existing stock is assigned lots.
- `BR-M05-03` Expiry-controlled items must have a shelf life and a minimum remaining shelf life at ship.
- `BR-M05-04` Hazmat items can only be stored in hazmat-approved zones.
- `BR-M05-05` A GTIN may map to only one active SKU per pack level; conflicts are rejected.
- `BR-M05-06` Discontinued items cannot be added to new purchase orders; existing orders can be completed.
- `BR-M05-07` Inactive items cannot receive, move or ship; open documents must be resolved first.

**Exceptions.**
- `EX-M05-01` Item arrives without a master record → controlled "unknown item" receipt into quarantine, master-data task raised, no putaway to sellable stock.
- `EX-M05-02` Barcode maps to multiple items → block scan, require manual selection with audit.
- `EX-M05-03` Import row invalid → reject row with reason, do not partially create.

**Acceptance criteria.**
- `AC-M05-01` Creating an item with lot/expiry control forces the relevant policy fields before save.
- `AC-M05-02` A duplicate GTIN for the same pack level is rejected with the conflicting SKU shown.
- `AC-M05-03` Bulk import validates the whole file and reports row-level errors without partial silent success.
- `AC-M05-04` An inactive item is rejected by receiving, transfer and order allocation.

---

### M06 — Barcode, Label & Identification

**Phase:** MVP core; label designer and advanced symbologies P2 · **Depends on:** M04, M05, M12

**Purpose.** Make scanning the primary input method and printing the primary output method, so data is captured correctly at the point of work.

**Problems solved.** Keying errors; unscannable or duplicate labels; supplier labels that do not match internal identifiers; lot/expiry keyed manually; labels that fail at the customer.

**Primary users.** All operational users; administrator (templates).

**Functionality.**
- `F06-01` **Scan input.** Keyboard-wedge scanner support (hardware acts as keyboard), camera scanning on mobile browser/PWA (where supported), manual fallback with confirmation.
- `F06-02` **Symbologies.** Code 128, GS1-128, EAN-13, UPC-A, ITF-14, QR, Data Matrix (MVP: Code 128, EAN/UPC, QR; GS1-128 parsing MVP; Data Matrix P2).
- `F06-03` **GS1 Application Identifier parsing.** Parse `(00)` SSCC, `(01)` GTIN, `(02)` contained GTIN, `(10)` lot, `(11)/(13)/(15)/(17)` dates, `(37)` count, `(21)` serial; map to fields with validation.
- `F06-04` **Internal label types.** Location, LPN/pallet, carton, item, receipt, putaway, pick, shipping/carton, return.
- `F06-05` **Label templates.** MVP: fixed system templates per label type with configurable fields and logo. P2: drag-and-drop designer with ZPL and PDF output.
- `F06-06` **Printing.** Browser print (PDF) MVP; ZPL direct to Zebra-class printers P2; print queue with retry and printer selection.
- `F06-07` **LPN/SSCC generation.** Internal LPN numbering; optional GS1 SSCC generation with company prefix (P2).
- `F06-08` **Label verification.** Prevent duplicate active LPN/location barcodes; warn on reprint; record reprint reason.
- `F06-09` **Scan resolution service.** One endpoint resolves any scanned string to its entity type (item, location, LPN, document, serial) and returns ambiguity errors.
- `F06-10` **Bad-label handling.** Flag unreadable label, reprint with reason, keep old barcode mapped to new where safe.

**Business rules.**
- `BR-M06-01` A scan must resolve to exactly one entity or be rejected; silent "best match" is prohibited.
- `BR-M06-02` GS1 parsed values override manually keyed values and are shown for confirmation.
- `BR-M06-03` LPN and location barcodes are globally unique within a tenant, including historical codes.
- `BR-M06-04` Reprinting a shipping label after dispatch requires authorisation and audit.
- `BR-M06-05` A label may not be printed for a record in a state where the label would be misleading (e.g. ship label before packing complete), unless explicitly overridden.
- `BR-M06-06` Camera scanning is an convenience, never the only method; manual entry must always exist for damaged barcodes.

**Exceptions.**
- `EX-M06-01` Scanner types characters instead of scanning → detect implausible input rate/pattern, prompt to refocus.
- `EX-M06-02` GS1 barcode missing mandatory AI for the context (e.g. no lot on a lot-controlled receipt) → block and prompt.
- `EX-M06-03` Printer offline → queue job, allow alternate printer, alert.
- `EX-M06-04` Duplicate LPN detected → reject creation, show existing record.

**Acceptance criteria.**
- `AC-M06-01` Scanning a GS1-128 label on receipt populates GTIN, lot, expiry and quantity without manual keying.
- `AC-M06-02` An ambiguous or unknown scan is rejected with a clear message and no data change.
- `AC-M06-03` Location and LPN labels print correctly at the configured size and scan on a standard handheld.
- `AC-M06-04` A reprint is recorded with user, time, reason and original label reference.
- `AC-M06-05` All MVP scan screens work with a keyboard-wedge scanner without additional drivers.

---

### M07 — Units of Measure, Packaging & Conversions

**Phase:** P2 (MVP: one base UoM per SKU, see PD-13) · **Depends on:** M05

**Purpose.** Handle the reality that stock is bought, stored, picked and sold in different units (each, inner pack, case, pallet).

**Problems solved.** Quantity errors at receipt and pick; inability to receive a pallet and pick eaches; mismatched supplier/customer units; incorrect inventory counts.

**Primary users.** Administrator, purchasing, receiving, picking.

**Functionality.**
- `F07-01` **Unit of measure master.** Each, pack, case, pallet, kg, litre, metre, with precision and rounding rule.
- `F07-02` **Pack hierarchy per SKU.** Base unit → inner pack → case → pallet, with exact integer or decimal factors.
- `F07-03` **GTIN per pack level.** Case GTIN distinct from each GTIN.
- `F07-04` **Transaction UoM.** Receive in pallets, store in cases, pick in eaches, with automatic conversion to base units.
- `F07-05` **Variable-weight items.** Catch-weight capture (P2/P3) for meat/produce; not MVP.
- `F07-06` **UoM conversion validation.** Prevent non-integer conversions where the pack cannot be split; allow split with residual tracking where configured.
- `F07-07` **Display and printing.** Show quantity in the user's expected unit with base quantity available.

**Business rules.**
- `BR-M07-01` All ledger quantities are stored in base UoM; conversions never round silently in a way that creates or destroys stock.
- `BR-M07-02` A pack factor change applies to new transactions; historical quantities remain as posted.
- `BR-M07-03` Splitting a case must create child LPNs/stock records whose sum equals the parent exactly.
- `BR-M07-04` Items flagged non-splittable cannot be picked in a smaller unit than the pack.

**Exceptions.**
- `EX-M07-01` Supplier delivers a pack size not in master data → controlled receipt with measured/confirmed factor and master-data task.
- `EX-M07-02` Conversion produces a fractional base quantity for a discrete item → block and require correction.

**Acceptance criteria.**
- `AC-M07-01` Receiving 10 cases of 12 converts to 120 base units in the ledger.
- `AC-M07-02` Splitting a pallet into cases preserves total quantity exactly.
- `AC-M07-03` A non-splittable item cannot be allocated in a smaller unit.
- `AC-M07-04` Changing a pack factor does not alter historical ledger quantities.

---

### M08 — Users, Roles & Permissions

**Phase:** MVP · **Depends on:** M03, M09

**Purpose.** Ensure each person can do their job and nothing else, across the right warehouses, with least privilege.

**Problems solved.** Everyone is an administrator; staff can adjust stock without accountability; temporary staff retain access; auditors cannot verify segregation of duties.

**Primary users.** Administrator; all users (as subjects).

**Functionality.**
- `F08-01` **User account.** Name, email, login, status, warehouse scope, shift, default device mode.
- `F08-02` **Authentication.** Email/password with strong policy; session timeout; optional MFA (MVP for administrators, P2 all); SSO/SAML (P2).
- `F08-03` **Role.** Named set of permissions (e.g. Receiver, QC Inspector, Picker, Packer, Shipping Coordinator, Inventory Controller, Supervisor, Manager, Administrator, Read-only Analyst).
- `F08-04` **Permission model.** Resource + action (`receipt.create`, `receipt.override_quantity`, `stock.adjust`, `count.approve`, `order.cancel`, `config.edit`, `report.export`), optionally scoped by warehouse.
- `F08-05` **Sensitive-action permissions.** Over-receipt, negative-attempt override, stock adjustment above threshold, hold release, count approval, price-free order cancellation, label reprint after ship, configuration change.
- `F08-06` **Role assignment.** A user may hold multiple roles; effective permissions are the union, with explicit deny for sensitive actions if configured.
- `F08-07` **Segregation of duties.** The user who counts cannot approve their own variance above tolerance; the user who adjusts cannot approve their own adjustment above threshold.
- `F08-08` **Session and device controls.** Force logout, active session list, device label, idle timeout by role (scanner roles shorter).
- `F08-09` **Deactivation and leavers.** Immediate access revocation; records retain the user identity.
- `F08-10` **Access review.** Export of users, roles and permissions for periodic review.

**Business rules.**
- `BR-M08-01` Deny by default: a permission not granted is not available in UI or API.
- `BR-M08-02` Warehouse scoping is enforced server-side on every request, not only in navigation.
- `BR-M08-03` A user cannot grant themselves a permission or role.
- `BR-M08-04` At least one active administrator must always exist.
- `BR-M08-05` Sensitive actions require a reason and are always audited, even when permitted.
- `BR-M08-06` Deactivated users cannot authenticate but remain referenced in history.

**Exceptions.**
- `EX-M08-01` Last administrator attempts deactivation → blocked.
- `EX-M08-02` Permission change while user has an active session → applies on next request, with audit.
- `EX-M08-03` SSO unavailable (P2) → break-glass local admin with alert.

**Acceptance criteria.**
- `AC-M08-01` A Picker cannot access stock adjustment, count approval or configuration screens by UI or direct API call.
- `AC-M08-02` A user scoped to warehouse A receives 403 for warehouse B records.
- `AC-M08-03` A count variance above tolerance cannot be approved by the counter.
- `AC-M08-04` Deactivating a user immediately blocks new sessions and is recorded in the audit log.
- `AC-M08-05` Every sensitive action without permission is rejected with no side effect.

---

### M09 — Audit Trail & Activity Log

**Phase:** MVP · **Depends on:** M08

**Purpose.** Provide a complete, tamper-evident record of who did what, when, from where, and why — for operations, customers and auditors.

**Problems solved.** Disputes with no evidence; unexplained stock differences; compliance questions; inability to reconstruct an incident; insider theft.

**Primary users.** Administrator, auditor, manager, customer service (scoped).

**Functionality.**
- `F09-01` **Audit events.** Login/logout/failed login, permission changes, configuration changes, stock movements, status transitions, overrides, exports, reprints, integration calls.
- `F09-02` **Event content.** Actor, role, warehouse, timestamp (UTC + local), device/session, IP, entity type/ID, before/after values, reason code, correlation ID.
- `F09-03` **Immutable storage.** Append-only; no UI or API edit/delete; retention policy configurable.
- `F09-04` **Search and filter.** By user, entity, date range, event type, warehouse, reason.
- `F09-05` **Entity timeline.** A stock record, order, receipt or LPN shows its full history in chronological order.
- `F09-06` **Export.** CSV/JSON export with permission and audit of the export itself.
- `F09-07` **Audit of audits.** Access to the audit log is itself logged.
- `F09-08` **Retention and legal hold.** Retention period by event class; legal hold prevents purge (P2).

**Business rules.**
- `BR-M09-01` Audit records are never modified or deleted through the application.
- `BR-M09-02` Every stock ledger entry has a corresponding audit event; the ledger and audit must reconcile.
- `BR-M09-03` Before/after values are captured for every mutable business field that affects stock, money, access or configuration.
- `BR-M09-04` Audit timestamps are server-generated, never client-supplied.
- `BR-M09-05` Exporting audit data requires a specific permission and is itself audited.

**Exceptions.**
- `EX-M09-01` Audit write failure during a business transaction → the transaction fails (audit is not best-effort for stock changes).
- `EX-M09-02` Retention purge attempted during legal hold → blocked.

**Acceptance criteria.**
- `AC-M09-01` Every stock movement can be traced to a user, time, device and reason from the entity timeline.
- `AC-M09-02` Attempting to edit or delete an audit record via UI or API fails.
- `AC-M09-03` A permission change is visible with before/after roles within one search.
- `AC-M09-04` Ledger totals and audit-derived totals reconcile for a defined period.

---

### M10 — System Configuration & Rules

**Phase:** MVP · **Depends on:** M03, M08, M09

**Purpose.** Let administrators change operational behaviour safely, without code, while keeping changes testable and reversible.

**Problems solved.** Every change needs a developer; configuration sprawl nobody understands; rules that conflict; no way to test a change before go-live.

**Primary users.** Administrator, implementation consultant, supervisor (limited).

**Functionality.**
- `F10-01` **Configuration catalogue.** All settings in one searchable place, grouped by domain, with description, default, allowed values and impact.
- `F10-02` **Scoped settings.** Global → company → warehouse → zone; the most specific wins; inheritance is visible.
- `F10-03` **Rule configuration.** Putaway strategy, allocation strategy, replenishment trigger, count tolerance, over-receipt tolerance, label defaults, numbering.
- `F10-04` **Validation.** Settings validated on save; invalid combinations blocked (e.g. FEFO on a non-expiry item class).
- `F10-05` **Versioning and rollback.** Each change recorded with before/after; rollback to a previous version (P2 for full rollback, MVP for history).
- `F10-06` **Preview/dry-run.** Simulate putaway or allocation rule changes against sample data before activation (P2).
- `F10-07` **Feature flags.** Enable P2 features per tenant/warehouse without deployment.
- `F10-08` **Import/export configuration.** Export settings for environment promotion (P2).
- `F10-09` **Guardrails.** Sensitive settings (e.g. allow negative, disable audit) are not exposed; if they exist, require dual approval.

**Business rules.**
- `BR-M10-01` Configuration changes are audited with actor, before/after and reason.
- `BR-M10-02` A configuration change never rewrites historical transactions.
- `BR-M10-03` Rules must be deterministic: the same inputs always produce the same decision, and the decision reason is loggable.
- `BR-M10-04` Conflicting rules are rejected at save, not resolved silently at runtime.
- `BR-M10-05` Only users with `config.edit` can change settings; warehouse-scoped settings require that warehouse's scope.

**Exceptions.**
- `EX-M10-01` Rule produces no valid result (e.g. no putaway location) → explicit exception, never a default that violates constraints.
- `EX-M10-02` Two administrators edit the same setting concurrently → optimistic lock, second save rejected with diff.
- `EX-M10-03` Imported configuration invalid → whole import rejected with reasons.

**Acceptance criteria.**
- `AC-M10-01` An administrator can change the default allocation strategy per warehouse and see it applied to the next allocation.
- `AC-M10-02` Every configuration change has an audit entry with before/after values.
- `AC-M10-03` Invalid or conflicting rule combinations cannot be saved.
- `AC-M10-04` Historical transactions are unchanged after a rule change.

---

## 4. Inventory core modules

### M11 — Inventory Ledger & Stock State

**Phase:** MVP · **Depends on:** M03, M04, M05

**Purpose.** Be the single authoritative, auditable record of every quantity of stock, where it is, what state it is in, and how it got there.

**Problems solved.** Spreadsheet-style "quantity on hand" that cannot explain differences; stock visible at SKU level but not location; double allocation; no history; inability to reconcile to finance.

**Primary users.** All operational users (indirectly); inventory controller, manager, auditor (directly).

**Functionality.**
- `F11-01` **Stock record (the atom).** Unique combination of SKU + location + LPN (optional) + lot (optional) + serial (optional) + status + owner (P2). Holds quantity, reserved quantity and attributes.
- `F11-02` **Immutable ledger.** Every change is an append-only transaction: receipt, putaway, move, allocate, deallocate, pick, pack, ship, adjust, count, return, transfer, status change.
- `F11-03` **Transaction types.** Receive, putaway, internal move, allocate, deallocate, pick, pack, stage, ship, return receipt, adjust +/-, count posting, transfer out/in, status change, split, merge.
- `F11-04` **Quantity semantics.** On-hand, available (on-hand − allocated − held − quarantine), allocated, picked, staged, in-transit. Every screen states which quantity it shows.
- `F11-05` **Balance queries.** By SKU, location, zone, LPN, lot, serial, status, warehouse, date; exportable.
- `F11-06` **Reconciliation.** Ledger sum vs stock-record sum must always match; a daily integrity check reports drift.
- `F11-07` **Reservation model.** Soft reservation (available reduced) vs hard allocation (stock record marked allocated); MVP uses hard allocation at order release.
- `F11-08` **Stock ageing.** Days since receipt, days to expiry, last movement date.
- `F11-09` **Snapshot.** Point-in-time stock snapshot for reporting and count comparison (P2 for scheduled snapshots).
- `F11-10` **Correction path.** Errors corrected by compensating transactions with reason, never by editing balances.

**Business rules.**
- `BR-M11-01` On-hand quantity is derived from ledger entries, not directly editable.
- `BR-M11-02` Available quantity can never be negative; allocation fails or partially allocates.
- `BR-M11-03` A stock record with zero quantity is closed, not deleted, and retains history.
- `BR-M11-04` Every ledger entry references a source document and a user (or system actor).
- `BR-M11-05` Unit of measure is always the SKU base UoM.
- `BR-M11-06` Status changes that remove allocatability must deallocate existing reservations or block until resolved.
- `BR-M11-07` Ledger entries are ordered and gap-free per warehouse; sequence is server-assigned.
- `BR-M11-08` Stock cannot be moved between warehouses without an explicit transfer document (M27).

**Exceptions.**
- `EX-M11-01` Concurrent allocation of the same stock → one succeeds, one retries or partially allocates; no oversubscription.
- `EX-M11-02` Ledger/stock-record mismatch detected → block affected stock, raise critical alert, require reconciliation.
- `EX-M11-03` Attempt to ship more than picked → blocked.

**Acceptance criteria.**
- `AC-M11-01` For any SKU/location, the sum of ledger transactions equals the displayed on-hand quantity.
- `AC-M11-02` Two simultaneous allocations cannot reserve the same unit twice.
- `AC-M11-03` Available never goes negative under concurrent load.
- `AC-M11-04` Every stock screen identifies whether it displays on-hand, available or allocated.
- `AC-M11-05` A manual balance edit is impossible through UI or API.
- `AC-M11-06` Daily integrity check reports zero unexplained drift on a clean dataset.

---

### M12 — LPN / Handling Unit Management

**Phase:** MVP · **Depends on:** M04, M06, M11

**Purpose.** Treat pallets, cartons and totes as first-class, scannable objects so stock can be moved and counted in handling units rather than loose quantities.

**Problems solved.** "Pallet somewhere in aisle 4"; mixed pallets that cannot be traced; double-handling; inability to receive a pallet as one scan; lost containers.

**Primary users.** Receiving, putaway, picker, packer, inventory controller.

**Functionality.**
- `F12-01` **LPN record.** Unique code (internal or SSCC), type (pallet, carton, tote, container), status (created, received, stored, allocated, picked, staged, shipped, empty, hold), current location, parent/child.
- `F12-02` **Contents.** One or more stock records with SKU, quantity, lot, serial, status; mixed LPNs allowed where configuration permits.
- `F12-03` **Create.** At receipt, packing, or manual; label printed (M06).
- `F12-04` **Move.** Scan LPN + scan destination; contents move atomically; location capacity validated.
- `F12-05` **Split.** Split quantity or selected contents into a new child LPN; parent/child retained for genealogy.
- `F12-06` **Merge.** Combine LPNs where mixing rules allow; total quantity preserved.
- `F12-07` **Nest.** Pallet → cartons → eaches hierarchy (P2 for deep nesting).
- `F12-08` **Empty and reuse.** Mark empty only when quantity is zero; reusable containers return to pool; one-way packaging disposed.
- `F12-09` **LPN history.** Full movement and content history.
- `F12-10` **Bulk LPN operations.** Print, move, hold, release in bulk with validation (P2).

**Business rules.**
- `BR-M12-01` An LPN is in exactly one location at a time (or in transit, explicitly).
- `BR-M12-02` LPN contents always sum to the LPN quantity; splitting/merging must balance exactly.
- `BR-M12-03` An LPN cannot be shipped unless all contents are picked/allocated to that shipment.
- `BR-M12-04` A hold on an LPN applies to all contents.
- `BR-M12-05` An LPN code is never reused after shipping or scrapping within the retention period.
- `BR-M12-06` Mixed-SKU LPNs are allowed only if the location and item mixing rules permit.
- `BR-M12-07` Moving an LPN is a single atomic transaction; partial move requires an explicit split first.

**Exceptions.**
- `EX-M12-01` LPN label damaged → relabel with reason, old code retained as alias (M06).
- `EX-M12-02` LPN contents do not match scan → block move, require count/investigation.
- `EX-M12-03` Destination has insufficient capacity → suggest alternatives, allow supervisor override with reason.
- `EX-M12-04` LPN scanned in wrong warehouse → rejected.

**Acceptance criteria.**
- `AC-M12-01` Receiving a pallet creates one LPN whose contents can be listed by SKU/lot/quantity.
- `AC-M12-02` Moving an LPN moves all contents in one audited transaction.
- `AC-M12-03` Splitting an LPN preserves total quantity and records parent/child.
- `AC-M12-04` A held LPN cannot be allocated, picked or shipped.
- `AC-M12-05` An LPN cannot exist in two locations simultaneously.

---

### M13 — Lot & Batch Management

**Phase:** MVP · **Depends on:** M05, M11

**Purpose.** Track stock by production or receipt lot so that quality, expiry, recall and customer requirements can be enforced.

**Problems solved.** Cannot isolate a bad batch; cannot answer recall queries; FEFO impossible; customer lot requirements missed; co-mingling of different production runs.

**Primary users.** Receiving, QC, inventory controller, customer service, compliance.

**Functionality.**
- `F13-01` **Lot record.** Lot/batch number, SKU, supplier/manufacturer, production date, receipt date, expiry/best-before, country of origin, certificate reference, status.
- `F13-02` **Lot capture at receipt.** Manual entry or GS1 `(10)`/`(17)` parse; mandatory for lot-controlled items.
- `F13-03` **Lot uniqueness.** Lot number unique per SKU (or per SKU + supplier, configurable).
- `F13-04` **Lot allocation.** Allocation restricted to a specific lot when the order/customer requires it.
- `F13-05` **Lot mixing rules.** Same lot only, or allow mixed lots in a location/LPN, by configuration.
- `F13-06` **Lot status.** Available, quarantine, hold, expired, recalled; applies to all stock of that lot.
- `F13-07` **Lot attributes.** Custom attributes per item class (e.g. potency, colour, grade) as configured key-values (P2).
- `F13-08` **Lot merge/split.** Not permitted for physical stock; lot identity is immutable. Re-labelling requires a controlled correction.
- `F13-09` **Lot consumption.** Which lots were shipped to which customer (via M20).

**Business rules.**
- `BR-M13-01` A lot-controlled item cannot be received, moved or shipped without a lot number.
- `BR-M13-02` A lot belongs to exactly one SKU.
- `BR-M13-03` Placing a lot on hold applies to every stock record of that lot.
- `BR-M13-04` Expired lots are automatically non-allocatable.
- `BR-M13-05` Lot numbers are case-sensitive as captured but matched case-insensitively for duplicate detection, configurable.
- `BR-M13-06` A lot cannot be deleted while stock or history exists.

**Exceptions.**
- `EX-M13-01` Lot number missing on a lot-controlled receipt → block receipt or route to quarantine with a master-data task (configuration).
- `EX-M13-02` Same lot number used with different expiry → warn and require confirmation; flag for investigation.
- `EX-M13-03` Customer requires a lot not in stock → allocation exception, substitution/backorder flow.

**Acceptance criteria.**
- `AC-M13-01` Receiving a lot-controlled item without a lot is blocked.
- `AC-M13-02` Holding a lot blocks allocation and picking of all its stock.
- `AC-M13-03` Allocation can be restricted to a specified lot.
- `AC-M13-04` Lot history shows every receipt, movement and shipment.

---

### M14 — Serial Number Management

**Phase:** MVP (basic) · **Depends on:** M05, M11

**Purpose.** Track individual serialised units from receipt to customer, including warranty and return identity.

**Problems solved.** Cannot identify a specific unit; warranty claims untraceable; theft/fraud; regulatory serialisation; returned unit cannot be matched to original sale.

**Primary users.** Receiving, picker, packer, customer service, service/returns.

**Functionality.**
- `F14-01` **Serial record.** Serial number, SKU, status (received, available, allocated, picked, shipped, returned, scrapped), location, LPN, lot, receipt reference, shipment reference.
- `F14-02` **Capture at receipt.** Scan or key each serial; bulk scan mode; duplicate detection.
- `F14-03` **Serial uniqueness.** Unique per SKU within tenant (or global, configurable).
- `F14-04` **Serialised picking.** Pick task instructs serial selection where required; scan confirms the exact unit.
- `F14-05` **Serialised shipping.** Shipment records the serials shipped per order line.
- `F14-06` **Serial lookup.** By serial → current status, full history, customer, order.
- `F14-07` **Serial status control.** Hold/recall a serial; block shipment.
- `F14-08` **Bulk serial import.** From supplier ASN or file (P2 for large volumes).
- `F14-09` **Serial optional at line level.** Mixed orders where only some units are serialised (P2).

**Business rules.**
- `BR-M14-01` A serialised item cannot be received without one serial per unit.
- `BR-M14-02` A serial cannot exist twice in active stock.
- `BR-M14-03` A serial must be scanned at pick and pack for serialised items.
- `BR-M14-04` A shipped serial cannot be received into stock again except through a return (M37).
- `BR-M14-05` Serial status follows the stock record status; no independent mutation.

**Exceptions.**
- `EX-M14-01` Duplicate serial at receipt → reject the unit, quarantine it, raise investigation.
- `EX-M14-02` Serial not found at pick → missing-stock exception, do not substitute a different serial without authorisation.
- `EX-M14-03` Returned serial does not match original shipment → manual review, do not auto-restock.

**Acceptance criteria.**
- `AC-M14-01` Receiving 5 serialised units requires 5 unique serials.
- `AC-M14-02` Picking a serialised item requires a matching serial scan.
- `AC-M14-03` Serial lookup returns current location/status and full movement history.
- `AC-M14-04` A duplicate active serial is rejected with the existing record shown.
- `AC-M14-05` A shipped serial cannot be shipped again.

---

### M15 — Expiry, Shelf Life & FEFO

**Phase:** MVP · **Depends on:** M05, M13, M31

**Purpose.** Prevent expired or short-dated stock from being shipped, and rotate stock so the earliest-expiring usable stock leaves first.

**Problems solved.** Expired goods found in the warehouse; customer rejects short-dated deliveries; write-offs; regulatory non-compliance; FIFO used where FEFO is required.

**Primary users.** Receiving, QC, allocation engine, picker, manager.

**Functionality.**
- `F15-01` **Expiry capture.** Expiry or best-before date per lot/receipt; GS1 `(17)` parse.
- `F15-02` **Shelf-life policy per SKU.** Minimum remaining shelf life at receipt; minimum at ship; total shelf life; warning threshold.
- `F15-03` **FEFO allocation.** Allocation orders candidate stock by earliest expiry, then FIFO as tie-break.
- `F15-04` **Expiry status.** Automatic transition to `EXPIRED` at date boundary (warehouse time zone), configurable grace period.
- `F15-05` **Near-expiry report.** Stock expiring within N days, by SKU/location/value (quantity), with action suggestions (promote, return to vendor, dispose).
- `F15-06` **Receipt rejection.** Stock below minimum remaining shelf life is quarantined or rejected at receipt per policy.
- `F15-07` **Ship block.** Expired or below-minimum stock cannot be allocated or shipped; override requires manager permission and reason.
- `F15-08` **Date format and precision.** Date-only or date-time per item class; displayed in warehouse time zone.
- `F15-09` **Disposal workflow.** Expired stock moved to disposal location, adjusted out with reason (M17).
- `F15-10` **Customer/order shelf-life requirement.** Order line can demand a minimum remaining shelf life (P2).

**Business rules.**
- `BR-M15-01` Expiry-controlled items must have an expiry date at receipt unless explicitly exempted by item class.
- `BR-M15-02` FEFO is the default allocation strategy for expiry-controlled items; FIFO for non-expiry items unless configured otherwise.
- `BR-M15-03` Expired stock is never allocatable, even if physically present.
- `BR-M15-04` An override to ship below minimum shelf life requires manager role, reason, and is reported.
- `BR-M15-05` Expiry dates are immutable on a lot after receipt; correction requires a controlled adjustment with audit.
- `BR-M15-06` The expiry job must run before the first allocation of each warehouse day; failure raises a critical alert.

**Exceptions.**
- `EX-M15-01` No expiry date on an expiry-controlled item → block or quarantine per policy.
- `EX-M15-02` Expiry job fails → block allocation of expiry-controlled stock until resolved.
- `EX-M15-03` Two receipts of the same lot with different expiry → flag, require investigation, do not silently pick one.

**Acceptance criteria.**
- `AC-M15-01` FEFO allocation selects the earliest-expiring stock first.
- `AC-M15-02` Expired stock cannot be allocated or shipped without an audited manager override.
- `AC-M15-03` The near-expiry report lists all stock expiring within the configured window.
- `AC-M15-04` Receipt below minimum remaining shelf life is quarantined or rejected per policy.
- `AC-M15-05` Expiry transition happens automatically at the date boundary.

---

### M16 — Holds, Quarantine & Status Control

**Phase:** MVP · **Depends on:** M11, M13, M14

**Purpose.** Stop stock from being used when its quality, ownership, compliance or condition is in question, and record why.

**Problems solved.** Suspect stock gets shipped; QC stock mixed with sellable; recalls cannot be contained; no record of who released stock and why.

**Primary users.** QC inspector, inventory controller, manager, compliance.

**Functionality.**
- `F16-01` **Status change.** Apply `QUARANTINE`, `HOLD`, `DAMAGED`, `EXPIRED` to stock record, LPN, lot or serial.
- `F16-02` **Scope.** Single stock record, LPN, lot, serial, SKU, supplier receipt batch, or warehouse-wide (P2 for SKU-wide).
- `F16-03` **Reason codes.** Quality suspect, damage, recall, customs, customer complaint, expiry, investigation, other (free text required).
- `F16-04` **Release.** Authorised user releases to available with reason; release may require QC approval.
- `F16-05` **Quarantine location enforcement.** Quarantined stock must be in a quarantine zone/location; system proposes/creates move task.
- `F16-06` **Allocation exclusion.** Held/quarantined stock is excluded from availability and allocation.
- `F16-07` **Recall.** Apply hold to a lot/serial range and list all affected stock and shipments (M20).
- `F16-08` **Hold notification.** Alert owner and supervisor; show hold ageing.
- `F16-09` **Disposition.** Release, return to vendor, scrap, rework, destroy — links to M17/M37.
- `F16-10` **Hold history.** Who applied/released, when, why, with approval reference.

**Business rules.**
- `BR-M16-01` A hold is never silently removed; release is an explicit, permissioned, audited action.
- `BR-M16-02` Held stock remains on-hand and visible but unavailable.
- `BR-M16-03` Applying a hold to allocated stock deallocates it and raises an order exception.
- `BR-M16-04` Quarantine stock cannot be moved to a sellable location without release.
- `BR-M16-05` A recall hold cannot be released by the person who requested it without second approval (P2).
- `BR-M16-06` Hold reason is mandatory and must be from the configured list plus optional note.

**Exceptions.**
- `EX-M16-01` Hold applied to stock already picked/staged → block shipment, return to hold location.
- `EX-M16-02` No quarantine capacity → allow a blocked location with supervisor approval, alert.
- `EX-M16-03` Release attempted without QC approval where required → blocked.

**Acceptance criteria.**
- `AC-M16-01` Applying a hold removes the stock from available quantity immediately.
- `AC-M16-02` Held stock cannot be allocated, picked or shipped.
- `AC-M16-03` Releasing a hold requires the configured permission and a reason.
- `AC-M16-04` A lot recall lists all on-hand and shipped quantities with customers.
- `AC-M16-05` Hold and release events appear in the audit trail and stock history.

---

### M17 — Inventory Adjustments & Reason Codes

**Phase:** MVP · **Depends on:** M11, M18

**Purpose.** Correct stock discrepancies with accountability, approval and a reason that can be analysed.

**Problems solved.** Uncontrolled "inventory fixes"; recurring shrinkage with no root cause; no approval trail; finance cannot reconcile write-offs.

**Primary users.** Inventory controller, supervisor, manager (approval).

**Functionality.**
- `F17-01` **Adjustment document.** Warehouse, location, SKU/LPN/lot/serial, quantity before/after, delta, reason code, note, evidence (photo P2).
- `F17-02` **Reason codes.** Count variance, damage, theft/shrinkage, expiry/disposal, data-entry correction, supplier discrepancy, customer return discrepancy, sample/quality, other.
- `F17-03` **Thresholds.** Adjustments above quantity or value threshold require supervisor/manager approval.
- `F17-04` **Approval workflow.** Draft → Pending approval → Approved → Posted / Rejected.
- `F17-05` **Posting.** Creates ledger entry(ies) and updates stock records atomically.
- `F17-06` **Bulk adjustment.** From count variance review or import with validation (P2).
- `F17-07` **Reversal.** Posted adjustment can be reversed by a new adjustment referencing the original.
- `F17-08` **Reporting.** Adjustments by reason, SKU, location, user, value/quantity, trend.
- `F17-09` **Zero-quantity cleanup.** Closing empty stock records without changing on-hand.

**Business rules.**
- `BR-M17-01` An adjustment never edits history; it posts a compensating transaction.
- `BR-M17-02` Reason code is mandatory.
- `BR-M17-03` The requester cannot approve their own adjustment above threshold (M08).
- `BR-M17-04` Adjustment cannot make stock negative.
- `BR-M17-05` Adjusting allocated stock requires deallocation first.
- `BR-M17-06` Adjustments to expired/held stock follow disposal rules, not available stock.
- `BR-M17-07` Approval thresholds are configurable per warehouse and unit/value (value requires P2 valuation; MVP uses quantity thresholds).

**Exceptions.**
- `EX-M17-01` Adjustment quantity exceeds on-hand → block, suggest count.
- `EX-M17-02` Approver unavailable → escalate to next role.
- `EX-M17-03` Concurrent adjustment on same stock record → second is rejected/recalculated.

**Acceptance criteria.**
- `AC-M17-01` A posted adjustment creates a ledger entry with reason and approver.
- `AC-M17-02` An adjustment above threshold cannot be posted without a second approver.
- `AC-M17-03` Negative stock is impossible via adjustment.
- `AC-M17-04` Adjustment report reconciles to ledger delta for the period.
- `AC-M17-05` Reversing an adjustment restores the prior quantity and is linked to the original.

---

### M18 — Cycle Counting

**Phase:** MVP · **Depends on:** M04, M11, M17, M29 (P2 for productivity)

**Purpose.** Verify inventory continuously in small, targeted counts so accuracy is maintained without freezing the warehouse.

**Problems solved.** Annual counts that stop operations; errors discovered months late; ABC items counted equally; no trigger from operational signals.

**Primary users.** Inventory controller, counter, supervisor (approval).

**Functionality.**
- `F18-01` **Count plan.** Select scope by warehouse, zone, location, SKU, ABC class, lot, or ad-hoc; schedule daily/weekly/period.
- `F18-02` **ABC classification.** Items classified by movement/value (P2 for automatic; MVP manual/import).
- `F18-03` **Random and targeted selection.** Random sample, high-risk locations, recently adjusted, negative-attempt history.
- `F18-04` **Trigger-based counts.** Count triggered by short pick, putaway to an unexpected location, zero-stock pick, manual flag, or count threshold exceeded.
- `F18-05` **Blind count.** Counter does not see expected quantity (default); optional visible count for investigation.
- `F18-06` **Count task.** Location/LPN/SKU instruction, scan validation, quantity entry, second count if variance.
- `F18-07` **Tolerance.** Variance within tolerance auto-accepted; above tolerance requires recount and approval.
- `F18-08` **Freeze options.** No freeze (count while operating, with re-check), location freeze, SKU freeze. MVP default: location-level soft freeze during count.
- `F18-09` **Variance review.** Compare expected vs counted, reason, approve/reject, post adjustment (M17).
- `F18-10` **Count history and accuracy metrics.** Location accuracy, SKU accuracy, variance rate, counter performance.
- `F18-11` **Opportunistic count.** During putaway/pick, prompt a count when a location is accessed and due (P2).

**Business rules.**
- `BR-M18-01` Counts are blind by default.
- `BR-M18-02` A count posting creates an adjustment; it never overwrites the expected quantity directly.
- `BR-M18-03` Variance above tolerance requires a second count by a different user.
- `BR-M18-04` The counter cannot approve their own variance above tolerance.
- `BR-M18-05` Stock moved during a count invalidates the count task and requires re-count.
- `BR-M18-06` Count scope must be recorded so results are reproducible.
- `BR-M18-07` Triggered counts are created automatically and appear in the count queue.

**Exceptions.**
- `EX-M18-01` Location contains unexpected SKU/LPN → record found stock, cannot post until investigated.
- `EX-M18-02` Count task blocked by open pick → complete/defer pick first, or count after.
- `EX-M18-03` Counter offline/device failure → task remains open, no partial post.
- `EX-M18-04` Recount still above tolerance → escalate to supervisor, third count or investigation.

**Acceptance criteria.**
- `AC-M18-01` A cycle count can be created for a zone and assigned to a counter.
- `AC-M18-02` The counter cannot see the expected quantity before submitting.
- `AC-M18-03` Variance above tolerance requires a second count and approval before posting.
- `AC-M18-04` Posting a count creates a linked adjustment and audit record.
- `AC-M18-05` A short pick can trigger a count task for the affected location.
- `AC-M18-06` Inventory accuracy is reported by location and by SKU.

---

### M19 — Physical Inventory

**Phase:** P2 · **Depends on:** M18, M11, M17

**Purpose.** Support a full, wall-to-wall count when required by policy, audit or a new warehouse opening, with controlled freeze and reconciliation.

**Problems solved.** Year-end counts managed on paper; operations frozen too long; count sheets not reconciled; opening balances wrong at go-live.

**Primary users.** Inventory controller, finance, external auditor, supervisor.

**Functionality.**
- `F19-01` **Inventory event.** Scope (warehouse/zone), planned dates, freeze policy, owner, approver.
- `F19-02` **Snapshot.** Freeze and snapshot expected quantities at a point in time.
- `F19-03` **Count sheets / tasks.** Generate by location or SKU; assign counters; blind counts; multi-pass.
- `F19-04` **Tag control.** Pre-numbered count tags or digital equivalents to prevent double counting (P2).
- `F19-05` **Reconciliation.** Match counts to snapshot, identify misses, duplicates, unexpected stock.
- `F19-06` **Variance approval.** Multi-level approval by value/quantity threshold.
- `F19-07` **Posting.** Bulk adjustment with a single inventory event reference.
- `F19-08` **Freeze/unfreeze.** Controlled release of operations; emergency release with approval.
- `F19-09` **Audit report.** Count coverage, variances, approvals, final adjustment.
- `F19-10` **Opening balance mode.** Load opening stock and reconcile before go-live.

**Business rules.**
- `BR-M19-01` No stock movement in scope during a hard freeze except authorised emergency movements recorded against the event.
- `BR-M19-02` Every location in scope must be counted or explicitly marked inaccessible with reason.
- `BR-M19-03` Count results post only after reconciliation is complete and approved.
- `BR-M19-04` Physical inventory adjustments are traceable to the inventory event.
- `BR-M19-05` The person who approves the event cannot be the sole counter.

**Exceptions.**
- `EX-M19-01` Emergency shipment during freeze → authorised movement, stock excluded/recounted.
- `EX-M19-02` Location inaccessible → mark, schedule recount, do not assume zero.
- `EX-M19-03` Duplicate tag/count → reject second entry, investigate.
- `EX-M19-04` Posting fails partway → whole event posting is atomic or resumable with no partial state.

**Acceptance criteria.**
- `AC-M19-01` A physical inventory freezes scope and snapshots expected quantities.
- `AC-M19-02` Every in-scope location is counted or flagged.
- `AC-M19-03` Variances are approved before posting.
- `AC-M19-04` Posting produces adjustments linked to the event.
- `AC-M19-05` A final report shows coverage, variance and approvals.

---

### M20 — Traceability & Genealogy

**Phase:** MVP (lot/serial); P2 (full upstream/downstream graph) · **Depends on:** M11, M13, M14, M23, M35, M37

**Purpose.** Answer, quickly and completely: *Where did this stock come from, where is it now, and where did it go?*

**Problems solved.** Recall takes days of manual investigation; customer complaints cannot be traced; supplier quality issues unprovable; regulatory audit failure.

**Primary users.** QC, compliance, customer service, manager, auditor.

**Functionality.**
- `F20-01` **Upstream trace.** For a lot/serial: supplier, PO, receipt, date, QC result, certificate.
- `F20-02` **Current position.** All on-hand quantities and locations for the lot/serial.
- `F20-03` **Downstream trace.** Orders, shipments, customers, dates, quantities shipped.
- `F20-04` **Genealogy.** Transformations (kitting/de-kitting P3, repacking) linking input lots to output lots.
- `F20-05` **Recall impact report.** Given a lot/serial range, list affected stock, shipments and customers, with contact data.
- `F20-06` **Where-used.** Given a component lot, list finished/parent lots and shipments (P3 for manufactured goods).
- `F20-07` **Trace export.** CSV/PDF report for auditors and customers.
- `F20-08` **Serial-level trace.** Full chain for serialised units.
- `F20-09` **Time-bounded query.** Trace within a date range for performance.

**Business rules.**
- `BR-M20-01` Trace results must be derived from immutable ledger and shipment records, not from mutable master data.
- `BR-M20-02` A recall report must include every shipment not yet returned/credited.
- `BR-M20-03` Trace queries are read-only and audited when exported.
- `BR-M20-04` Customer data in trace reports is restricted to users with the right permission.
- `BR-M20-05` Incomplete trace (missing lot at receipt) is reported as a data-quality gap, not hidden.

**Exceptions.**
- `EX-M20-01` Lot received without lot number → trace cannot be complete; flag root cause.
- `EX-M20-02` Shipment recorded without lot detail → report as unknown, require investigation.
- `EX-M20-03` Trace exceeds performance limit → asynchronous report generation with notification.

**Acceptance criteria.**
- `AC-M20-01` A lot trace shows supplier, receipt date, current stock and all shipments with customers.
- `AC-M20-02` A serial trace shows receipt, movements, shipment and return status.
- `AC-M20-03` A recall report lists all affected on-hand and shipped quantities.
- `AC-M20-04` Trace export is available in a shareable format and is audited.
- `AC-M20-05` Missing trace data is explicitly reported.

---

## 5. Inbound modules

### M21 — Supplier & Purchase Order Management

**Phase:** MVP · **Depends on:** M05, M03

**Purpose.** Create and manage inbound demand so the warehouse knows what is expected, from whom, in what quantity and by when.

**Problems solved.** Receiving against verbal or emailed orders; no expected-date visibility; over/under-delivery uncontrolled; supplier performance unknown; duplicate POs.

**Primary users.** Purchasing, receiving (read-only), manager.

**Functionality.**
- `F21-01` **Supplier record.** Code, name, contacts, addresses, lead time, currency (display), default receiving rules, active status.
- `F21-02` **PO header.** Number, supplier, warehouse, order date, expected date, buyer, status, notes.
- `F21-03` **PO lines.** SKU, ordered quantity, UoM, unit price (informational only), expected date, lot/serial requirement, destination zone preference.
- `F21-04` **PO lifecycle.** Draft → Approved → Sent to supplier → Partially received → Received → Closed / Cancelled.
- `F21-05` **Tolerance.** Over-receipt and under-receipt tolerance per line or global; over-receipt requires reason/permission.
- `F21-06` **Partial and multiple receipts.** One PO can be received across several receipts and shipments.
- `F21-07` **PO amendments.** Quantity/date changes with history; cannot reduce below already-received quantity.
- `F21-08` **Import.** CSV/API PO import with validation and duplicate detection.
- `F21-09` **Supplier performance.** On-time, in-full, damage rate, discrepancy rate (M39).
- `F21-10` **Cancellation and closure.** Close short with reason; cancel unreceived lines; audit.

**Business rules.**
- `BR-M21-01` Receipt quantity cannot exceed ordered quantity plus over-receipt tolerance without permission.
- `BR-M21-02` A PO line cannot be deleted after any receipt; it can be reduced only to the received quantity.
- `BR-M21-03` PO numbers are unique and immutable.
- `BR-M21-04` A cancelled PO cannot be received against.
- `BR-M21-05` Supplier and item must be active at PO creation.
- `BR-M21-06` Financial values are informational; no tax, payment or accounting posting (PD-08).

**Exceptions.**
- `EX-M21-01` Delivery arrives with no PO → controlled "blind receipt" into quarantine, purchasing task (configuration: allow/deny).
- `EX-M21-02` Delivery exceeds tolerance → block or require supervisor override with reason.
- `EX-M21-03` PO line item discontinued → block receipt unless explicitly allowed.
- `EX-M21-04` Duplicate PO import → reject the duplicate, report existing.

**Acceptance criteria.**
- `AC-M21-01` A PO with lines can be created, approved and received partially across multiple receipts.
- `AC-M21-02` Receiving beyond ordered + tolerance is blocked without override.
- `AC-M21-03` A PO amendment preserves history and cannot reduce below received quantity.
- `AC-M21-04` Duplicate PO import is rejected with a reference to the existing PO.
- `AC-M21-05` Supplier on-time/in-full metrics are computed from receipts.

---

### M22 — ASN, Appointments & Receiving Schedule

**Phase:** MVP basic (ASN/manual schedule); P2 (carrier appointments, dock slots) · **Depends on:** M21, M03

**Purpose.** Give the warehouse advance visibility of inbound shipments and a schedule for dock and labour planning.

**Problems solved.** Trucks arrive unannounced; no idea what is on a pallet; dock congestion; receiving labour misaligned with volume.

**Primary users.** Receiving clerk, supervisor, purchasing.

**Functionality.**
- `F22-01` **ASN record.** Supplier, PO reference(s), shipment date, carrier, trailer/container, expected arrival, number of pallets/cartons, SSCC list.
- `F22-02` **ASN lines.** SKU, expected quantity, lot, expiry, GTIN/SSCC; supports GS1/EDI 856 import (P2 EDI).
- `F22-03` **Appointment.** Date/time window, dock door, duration, carrier, reference; manual in MVP.
- `F22-04` **Check-in.** Arrival time, seal number, trailer, condition notes, driver.
- `F22-05` **Receiving schedule view.** Today/next days by dock and supplier, with expected volume.
- `F22-06` **Discrepancy pre-warning.** Expected vs previously received; duplicate ASN detection.
- `F22-07` **Dock door master.** Doors, capabilities, status.
- `F22-08` **Appointment reschedule/cancel.** With reason and notification (P2).
- `F22-09` **ASN close.** Once fully received and reconciled.
- `F22-10` **Self-service supplier appointment** (P3).

**Business rules.**
- `BR-M22-01` An ASN must reference at least one valid PO, unless blind receipt is configured.
- `BR-M22-02` One ASN can cover multiple POs and one PO can have multiple ASNs.
- `BR-M22-03` Appointment capacity per dock/time slot is enforced (P2); MVP warns.
- `BR-M22-04` Check-in cannot occur before the appointment window without supervisor override.
- `BR-M22-05` ASN quantities are expectations, never stock; only receipts create stock.

**Exceptions.**
- `EX-M22-01` Truck arrives without appointment → walk-in check-in with reason, if capacity allows.
- `EX-M22-02` ASN missing or wrong → receive against PO with discrepancy notes.
- `EX-M22-03` Seal broken or trailer damaged → record, notify, inspect before unloading.
- `EX-M22-04` Dock unavailable → reassign or hold, notify carrier.

**Acceptance criteria.**
- `AC-M22-01` An ASN can be created manually or imported and linked to POs.
- `AC-M22-02` The receiving schedule shows expected arrivals by date and dock.
- `AC-M22-03` Check-in records arrival time, seal and condition.
- `AC-M22-04` An ASN cannot create stock without a receipt.
- `AC-M22-05` A walk-in arrival requires a reason and supervisor permission.

---

### M23 — Receiving & Receipt Capture

**Phase:** MVP · **Depends on:** M06, M11, M12, M21, M22

**Purpose.** Record exactly what physically arrived, in a way that is fast on a scanner and creates accurate stock and discrepancies.

**Problems solved.** Receiving by memory or paper; quantity errors; lot/expiry missed; damage not recorded; supplier disputes without evidence; slow dock-to-stock.

**Primary users.** Receiving clerk, supervisor.

**Functionality.**
- `F23-01` **Receipt document.** Header (supplier, PO/ASN, warehouse, dock, carrier, arrival), lines, status, owner.
- `F23-02` **Scan-driven receipt.** Scan PO/ASN, then LPN/SSCC, then item GTIN; capture quantity, lot, expiry, serial; GS1 parsing (M06).
- `F23-03` **Blind receipt.** Receive without PO against a supplier and item, into quarantine, for later matching (configurable).
- `F23-04` **Over/under/short receipt.** Capture actual vs expected; reason code; tolerance enforcement (M21).
- `F23-05` **Damage and discrepancy capture.** Damaged quantity, wrong item, missing documentation, photos (P2), notes.
- `F23-06` **LPN creation/labelling.** Create pallet/carton LPN at receipt and print label.
- `F23-07` **QC routing.** Items requiring QC route to quarantine and create inspection task (M24).
- `F23-08` **Putaway trigger.** On receipt completion, generate putaway task(s) (M25) or cross-dock decision (M26).
- `F23-09` **Receipt completion.** All lines received or explicitly short-closed; receipt closed.
- `F23-10` **Reverse/receipt correction.** Correct a receipt before putaway by voiding/reversing with approval; after putaway, use adjustment/return flows.
- `F23-11` **Dock-to-stock timestamps.** Arrival, first scan, receipt complete, putaway complete — used for KPI.
- `F23-12` **Receiving against transfer.** Receive an inter-warehouse transfer as inbound (M27).

**Business rules.**
- `BR-M23-01` Receipt creates stock only in a receiving or quarantine location, never directly in a pick face.
- `BR-M23-02` Lot/serial/expiry capture is mandatory for controlled items (M13–M15).
- `BR-M23-03` Over-receipt beyond tolerance requires permission and reason.
- `BR-M23-04` A receipt line cannot be received twice for the same LPN/quantity without explicit split.
- `BR-M23-05` Damaged quantity must be recorded separately from good quantity.
- `BR-M23-06` A closed receipt is immutable; corrections are compensating documents.
- `BR-M23-07` Every receipt must reference a supplier and a warehouse.
- `BR-M23-08` Receipt completion is blocked while any line is unresolved (received, short-closed or rejected).

**Exceptions.**
- `EX-M23-01` Unknown item/barcode → quarantine + master-data task; no putaway to sellable.
- `EX-M23-02` Quantity exceeds PO tolerance → block/override.
- `EX-M23-03` Wrong item delivered → record discrepancy, quarantine, notify purchasing.
- `EX-M23-04` Scanner failure → manual receipt with supervisor authorisation and audit.
- `EX-M23-05` Duplicate LPN scan → reject, show existing.
- `EX-M23-06` Receipt interrupted → resumable draft, no partial stock posting until line confirmed.

**Acceptance criteria.**
- `AC-M23-01` A clerk can receive a PO by scanning ASN/LPN/GTIN and capture lot and expiry without typing them.
- `AC-M23-02` Receiving more than ordered + tolerance is blocked without an authorised override.
- `AC-M23-03` Damaged and good quantities are recorded separately and stock status reflects damage.
- `AC-M23-04` Completing a receipt creates putaway or QC tasks automatically.
- `AC-M23-05` A closed receipt cannot be edited; a correction creates a linked reversal.
- `AC-M23-06` Dock-to-stock timestamps are recorded and reported.
- `AC-M23-07` An interrupted receipt can be resumed on another device without duplication.

---

### M24 — Quality Inspection & Disposition

**Phase:** MVP · **Depends on:** M16, M23

**Purpose.** Decide whether received or returned stock is usable, and route it accordingly, with evidence.

**Problems solved.** Bad stock entering sellable inventory; no sampling discipline; QC decisions untraceable; supplier claims unsupported.

**Primary users.** QC inspector, supervisor, purchasing (view).

**Functionality.**
- `F24-01` **Inspection task.** Created from receipt/return for items or suppliers requiring QC; queue by priority and age.
- `F24-02` **Inspection plan.** Per item/supplier: check type (visual, quantity, documentation, measurement, sample), sample size, acceptance criteria (MVP: configurable checklist; P2: AQL sampling).
- `F24-03` **Results capture.** Pass/fail per check, measured values, notes, photos (P2), inspector, timestamp.
- `F24-04` **Disposition.** Accept to available, partial accept, reject to quarantine, return to vendor, scrap, rework.
- `F24-05` **Quarantine movement.** Accepted stock moves to putaway; rejected stays/ moves to hold or damage location.
- `F24-06` **Supplier non-conformance.** Record NCR, link to PO/receipt, notify purchasing, supplier score impact.
- `F24-07` **Certificate/document capture.** CoA, CoC, packing list reference (file upload P2).
- `F24-08` **Re-inspection.** After rework or supplier replacement.
- `F24-09` **QC release authority.** Only permitted roles can accept stock into available.
- `F24-10` **QC metrics.** First-pass yield, rejection rate by supplier/item, inspection cycle time.

**Business rules.**
- `BR-M24-01` Stock requiring QC cannot become available before a passed inspection or explicit waiver.
- `BR-M24-02` Rejection requires a reason and disposition.
- `BR-M24-03` Partial acceptance must specify quantities by condition/lot.
- `BR-M24-04` The inspector cannot approve a waiver for their own failed inspection above threshold.
- `BR-M24-05` QC results are immutable after disposition; corrections create a new inspection record.
- `BR-M24-06` A supplier with a failed lot cannot have that lot put away as available.

**Exceptions.**
- `EX-M24-01` No inspection resource → stock stays in quarantine, ageing alert.
- `EX-M24-02` Sampling inconclusive → escalate, increase sample or reject per policy.
- `EX-M24-03` Item not on inspection plan → use default plan or manual inspection with reason.
- `EX-M24-04` Customer-returned stock fails QC → route to returns disposition (M37), not scrap automatically.

**Acceptance criteria.**
- `AC-M24-01` Receiving a QC-required item creates an inspection task and keeps stock in quarantine.
- `AC-M24-02` Only a passed inspection or authorised waiver makes stock available.
- `AC-M24-03` Rejection records reason, quantity and disposition.
- `AC-M24-04` QC results and inspector are visible on the receipt and stock history.
- `AC-M24-05` QC cycle time and rejection rate are reported.

---

### M25 — Directed Putaway

**Phase:** MVP · **Depends on:** M04, M10, M11, M12, M23, M24

**Purpose.** Tell the operator exactly where to put stock, enforcing capacity, mixing and storage rules, and confirm the move by scan.

**Problems solved.** Arbitrary storage; full locations; wrong zone (temperature/hazmat); pick faces clogged with reserve stock; putaway backlog invisible.

**Primary users.** Putaway operator, forklift driver, supervisor.

**Functionality.**
- `F25-01` **Putaway task.** Generated on receipt/QC pass; contains LPN/stock, quantity, suggested location, priority, owner.
- `F25-02` **Putaway strategy.** Rules by item, zone, capacity, ABC, velocity, lot mixing; nearest-available, fixed location, random, reserve/forward split.
- `F25-03` **Candidate scoring.** Rank valid locations; explain why a location was chosen (rule trace).
- `F25-04` **Scan confirmation.** Scan LPN, scan location, confirm quantity; mismatch blocks.
- `F25-05` **Override.** Supervisor can choose another valid location with reason; invalid location requires stronger permission.
- `F25-06` **Capacity and constraint enforcement.** Reject full, blocked, wrong-zone, mixing-violating locations.
- `F25-07` **Multi-LPN and multi-line putaway.** One task per LPN or consolidated task per trip (P2 optimisation).
- `F25-08` **Putaway queue.** Unassigned, assigned, in progress, blocked; ageing and priority.
- `F25-09` **No-location handling.** If no valid location, create exception with options (overflow, hold, cross-dock, return to vendor).
- `F25-10` **Putaway confirmation to stock.** Moves stock from receiving/quarantine to storage and updates ledger.
- `F25-11` **Directed replenishment putaway** (put-away to forward face for immediate need, P2).

**Business rules.**
- `BR-M25-01` Putaway cannot complete to an invalid, full, blocked or wrong-status location.
- `BR-M25-02` The scanned location must match the instructed location unless an authorised override is used.
- `BR-M25-03` Putaway of quarantined stock is only to a quarantine location.
- `BR-M25-04` Capacity is checked at task creation and again at confirmation.
- `BR-M25-05` A putaway task is completed only when the stock quantity matches the task (or is explicitly split).
- `BR-M25-06` Putaway must not create negative stock in the source location.
- `BR-M25-07` The chosen location and rule reason are recorded for audit and tuning.

**Exceptions.**
- `EX-M25-01` Instructed location is now full → re-suggest alternative without losing the task.
- `EX-M25-02` Location barcode unreadable → manual selection + confirmation.
- `EX-M25-03` LPN contents differ from task → block, investigate.
- `EX-M25-04` No valid location → exception queue, supervisor decision.
- `EX-M25-05` Operator puts stock in wrong location and confirms → system detects mismatch and blocks completion; recovery move required.

**Acceptance criteria.**
- `AC-M25-01` Completing a receipt generates a putaway task with a specific suggested location.
- `AC-M25-02` A full, blocked or wrong-zone location cannot be confirmed.
- `AC-M25-03` Scan mismatch between instructed and actual location blocks completion.
- `AC-M25-04` A supervisor override is recorded with reason and user.
- `AC-M25-05` Putaway completion updates stock location and ledger atomically.
- `AC-M25-06` No-valid-location cases appear in the exception queue.

---

### M26 — Cross-Docking & Flow-Through

**Phase:** P2 · **Depends on:** M22, M23, M25, M31, M35

**Purpose.** Move inbound stock directly to outbound without putaway when demand already exists, reducing handling and dwell time.

**Problems solved.** Stock received and put away only to be picked hours later; dock congestion; unnecessary touches; perishable/urgent goods delayed.

**Primary users.** Supervisor, receiving, shipping coordinator.

**Functionality.**
- `F26-01` **Cross-dock opportunity detection.** Match incoming ASN/PO lines to open allocated orders by SKU, quantity, date.
- `F26-02` **Planned cross-dock.** Flag at ASN/PO line; reserve demand against expected receipt.
- `F26-03` **Opportunistic cross-dock.** At receipt, if demand exists and stock is available, offer direct-to-staging.
- `F26-04` **Flow-through location.** Receiving → staging without storage; system tracks location as staging.
- `F26-05` **Quality gate.** Only QC-passed or QC-exempt stock can cross-dock.
- `F26-06` **Label/repack.** Optional relabel for outbound (P2).
- `F26-07` **Exception.** Demand disappears → put away or hold; receipt short → allocate alternative.
- `F26-08` **Metrics.** Cross-dock percentage, touches avoided, dwell time.

**Business rules.**
- `BR-M26-01` Cross-docked stock must be allocated to a specific order/shipment before leaving receiving.
- `BR-M26-02` QC-required stock cannot cross-dock before inspection pass.
- `BR-M26-03` Cross-dock stock still creates a receipt and ledger entries; it is not invisible.
- `BR-M26-04` If the order is cancelled after cross-dock receipt, stock must be put away or held, not left in staging.
- `BR-M26-05` Mixed cross-dock and stored stock on one LPN requires split.

**Exceptions.**
- `EX-M26-01` Demand cancelled → putaway task created automatically.
- `EX-M26-02` Received quantity below demand → partial cross-dock, remainder backorder or putaway.
- `EX-M26-03` QC fails → route to quarantine, order reallocated.
- `EX-M26-04` Staging capacity full → hold in receiving, alert.

**Acceptance criteria.**
- `AC-M26-01` The system identifies inbound lines that match open demand.
- `AC-M26-02` Cross-docked stock is linked to the order and appears as received and allocated.
- `AC-M26-03` QC-required stock cannot cross-dock before pass.
- `AC-M26-04` Cancellation after cross-dock creates a putaway task.
- `AC-M26-05` Cross-dock percentage is reported.

---

## 6. Storage and internal movement modules

### M27 — Internal Transfers & Stock Movements

**Phase:** MVP (intra-warehouse move, inter-warehouse transfer basic); P2 (in-transit tracking, approval workflows) · **Depends on:** M04, M11, M12

**Purpose.** Move stock deliberately — between locations, zones or warehouses — with reason, validation and a complete trail.

**Problems solved.** Unrecorded movements; stock "disappears" between zones; inter-site transfers untracked; no reason for moves; pick faces and reserve drift.

**Primary users.** All operational users, supervisor, inventory controller.

**Functionality.**
- `F27-01` **Directed move task.** System- or user-initiated move from location A to B with scan validation.
- `F27-02` **Ad-hoc move.** User scans LPN/stock and destination; system validates capacity/constraints.
- `F27-03` **Move reasons.** Consolidation, re-slotting, damage, quarantine, staging, return to reserve, correction.
- `F27-04` **Inter-warehouse transfer.** Transfer document: source, destination, lines, quantities, carrier, expected date, status.
- `F27-05` **Transfer lifecycle.** Draft → Approved → Picked/Dispatched → In transit → Received → Closed / Cancelled.
- `F27-06` **In-transit stock.** Stock leaves source availability and is tracked as in-transit until received.
- `F27-07` **Transfer receipt.** Destination receives against transfer; discrepancies captured.
- `F27-08` **Approval.** Transfers above quantity threshold or to another warehouse require approval (P2).
- `F27-09` **Bulk move.** Move all stock from a location (e.g. zone reconfiguration) with validation (P2).
- `F27-10` **Movement history.** Every move with from/to, user, time, reason.

**Business rules.**
- `BR-M27-01` Every move creates a paired ledger transaction (out of source, into destination) atomically.
- `BR-M27-02` A move cannot exceed available (non-allocated) quantity unless it is an allocation-aware move.
- `BR-M27-03` Destination constraints (capacity, zone, mixing) apply to every move.
- `BR-M27-04` Inter-warehouse transfer requires a transfer document; direct stock edits across warehouses are prohibited.
- `BR-M27-05` In-transit stock is not available at either warehouse until receipt.
- `BR-M27-06` A cancelled transfer returns stock to the source (if not dispatched) or requires a reverse transfer (if dispatched).

**Exceptions.**
- `EX-M27-01` Destination full → suggest alternative, allow override with reason.
- `EX-M27-02` Transfer arrives short/damaged → discrepancy on transfer receipt, investigation.
- `EX-M27-03` Transfer lost in transit → stock remains in-transit, claim process, manual write-off with approval.
- `EX-M27-04` Move of allocated stock → deallocate first or move allocation with stock (configurable; default block).

**Acceptance criteria.**
- `AC-M27-01` A user can move an LPN to a valid location by scanning source and destination.
- `AC-M27-02` An invalid destination is rejected with a specific reason.
- `AC-M27-03` Inter-warehouse transfer creates in-transit stock and removes it from source availability.
- `AC-M27-04` Transfer receipt at destination creates stock and records discrepancies.
- `AC-M27-05` Every movement appears in the audit trail with reason.
- `AC-M27-06` Moving allocated stock is blocked by default.

---

### M28 — Replenishment

**Phase:** MVP (min/max and manual); P2 (demand-based, wave-driven) · **Depends on:** M04, M11, M31, M32

**Purpose.** Keep forward pick locations stocked from reserve so pickers do not run dry mid-wave.

**Problems solved.** Pickers waiting or walking to reserve; short picks caused by empty faces; over-replenishment blocking pick faces; manual guesswork.

**Primary users.** Supervisor, replenisher, picker (request).

**Functionality.**
- `F28-01` **Replenishment trigger.** Min/max per location/SKU; below-min generates task; MVP manual trigger also available.
- `F28-02` **Demand-based trigger.** Anticipated pick demand vs forward stock (P2).
- `F28-03` **Wave-driven replenishment.** Reserve stock before wave release (P2).
- `F28-04` **Replenishment task.** From reserve location/LPN to forward location; quantity calculated to max; scan-validated.
- `F28-05` **Source selection.** FIFO/FEFO, same lot as pick face where required, nearest reserve.
- `F28-06` **Full-pallet vs split.** Move whole LPN or split quantity; capacity at destination enforced.
- `F28-07` **Priority.** Urgent (pick face empty with open demand), normal, opportunistic.
- `F28-08` **Request from picker.** "Need more here" button creates urgent task.
- `F28-09` **Replenishment queue and metrics.** Open tasks, ageing, fulfilment rate, travel.
- `F28-10` **Avoid oscillation.** Do not replenish if demand is ending or stock is being relocated.

**Business rules.**
- `BR-M28-01` Replenishment only moves available reserve stock to an active forward location.
- `BR-M28-02` Destination capacity must not be exceeded.
- `BR-M28-03` Allocated stock is not a valid replenishment source.
- `BR-M28-04` Lot mixing rules apply at the forward location.
- `BR-M28-05` A replenishment task is completed only when the destination quantity is confirmed by scan.
- `BR-M28-06` Replenishment does not change total on-hand, only location.

**Exceptions.**
- `EX-M28-01` No reserve stock → alert, optionally trigger purchase/transfer suggestion (P2).
- `EX-M28-02` Forward location full/blocked → exception, supervisor decision.
- `EX-M28-03` Pick face emptied before replenishment → short pick/backorder flow.
- `EX-M28-04` Wrong lot moved to a lot-restricted face → block, reverse.

**Acceptance criteria.**
- `AC-M28-01` A forward location below min generates a replenishment task.
- `AC-M28-02` Replenishment moves stock from reserve to forward and updates both locations.
- `AC-M28-03` The source cannot be allocated stock.
- `AC-M28-04` Destination capacity is enforced.
- `AC-M28-05` A picker can request urgent replenishment from the pick screen.
- `AC-M28-06` Total on-hand is unchanged by replenishment.

---

### M29 — Labour Management & Productivity

**Phase:** P2 (MVP: basic task timing and productivity tiles) · **Depends on:** M08, M32–M35, M39

**Purpose.** Understand how labour is spent, identify bottlenecks, and eventually set engineered standards — without turning the MVP into a time-and-motion project.

**Problems solved.** No idea where hours go; unfair productivity comparisons; understaffed shifts; inability to cost 3PL work (P2/3).

**Primary users.** Supervisor, warehouse manager, industrial engineer (P2).

**Functionality.**
- `F29-01` **Task timestamps.** Start/end per task (implicit from scan events) in MVP.
- `F29-02` **Productivity metrics.** Lines/hour, units/hour, tasks/hour, by user, team, function, warehouse.
- `F29-03` **Activity capture.** Receive, putaway, replenish, pick, pack, ship, count, idle (P2).
- `F29-04` **Engineered standards.** Expected time per task by type/location (P2/P3).
- `F29-05` **Performance vs standard.** Variance, coaching view (P2).
- `F29-06` **Labour plan vs actual.** Staffing by shift/zone vs volume (P2).
- `F29-07` **Gamification.** Leaderboards, badges (P3, opt-in, careful with fairness).
- `F29-08` **Workforce calendar.** Shifts, breaks, attendance (P2; may integrate HR).
- `F29-09` **Indirect work capture.** Meetings, training, maintenance (P3).
- `F29-10` **Export.** For payroll/BI (P2).

**Business rules.**
- `BR-M29-01` Productivity data is derived from operational events, not manual timesheets, wherever possible.
- `BR-M29-02` Metrics must not be used to compare users across incomparable task mixes without normalisation.
- `BR-M29-03` A user can see their own productivity; seeing others requires permission.
- `BR-M29-04` Labour data retention follows the audit/retention policy.
- `BR-M29-05` MVP timing must not require extra user actions beyond normal scanning.

**Exceptions.**
- `EX-M29-01` Missing start/end timestamps → exclude from productivity, flag data quality.
- `EX-M29-02` Shared device/login → attribute to the logged-in user, flag for supervisor correction.
- `EX-M29-03` Standards not defined → show actuals only, no variance.

**Acceptance criteria.**
- `AC-M29-01` MVP reports lines picked per person-hour from task events.
- `AC-M29-02` Productivity can be filtered by warehouse, function and period.
- `AC-M29-03` A user without permission cannot see another user's detailed productivity.
- `AC-M29-04` Missing timestamps are reported as data-quality exceptions, not zero performance.
- `AC-M29-05` P2 supports standards and variance against standard.

---

## 7. Outbound modules

### M30 — Customer & Sales Order Management

**Phase:** MVP · **Depends on:** M05, M03

**Purpose.** Capture and manage outbound demand with the delivery, priority and handling information the warehouse needs.

**Problems solved.** Orders arrive by email and are re-keyed; no priority or cut-off visibility; address and carrier errors; partial shipments uncontrolled; changes after picking.

**Primary users.** Customer service, sales (read), supervisor.

**Functionality.**
- `F30-01` **Customer record.** Code, name, contacts, ship-to addresses, delivery preferences, default carrier/service, special instructions, active status.
- `F30-02` **Ship-to addresses.** Multiple per customer, validated fields, default, carrier account.
- `F30-03` **Order header.** Number, customer, ship-to, order date, requested ship/delivery date, priority, carrier/service, warehouse, notes, status.
- `F30-04` **Order lines.** SKU, ordered quantity, UoM, lot/serial requirement, substitution allowed, unit price (informational), line status.
- `F30-05` **Order lifecycle.** Draft → Confirmed → Allocated → Released → Picking → Picked → Packed → Staged → Shipped → Delivered (external) → Closed; On hold, Backorder, Cancelled.
- `F30-06` **Order hold.** Credit, address, customer request, fraud, manual; reason and owner.
- `F30-07` **Priority and cut-off.** Priority rules and promised ship date drive allocation and wave order.
- `F30-08` **Partial shipment / backorder.** Ship available quantity, backorder remainder, or hold complete (configurable per customer/order).
- `F30-09` **Order changes.** Add/change/cancel lines before and after allocation with defined rules.
- `F30-10` **Import/API.** CSV and REST order import with validation, duplicate detection and idempotency.
- `F30-11` **Order documents.** Pick list, packing slip, commercial invoice data (no tax calculation), delivery note.
- `F30-12` **Cancellation.** Before release: free; after allocation: deallocate; after pick: return to stock flow.

**Business rules.**
- `BR-M30-01` An order cannot be released without a valid ship-to and at least one line.
- `BR-M30-02` Ordered quantity must be positive; zero/negative lines rejected.
- `BR-M30-03` A held order cannot be allocated or released.
- `BR-M30-04` Order line changes after picking require a return-to-stock or re-pick step; no silent quantity change.
- `BR-M30-05` Duplicate order import is rejected/idempotent by external order ID.
- `BR-M30-06` Cancellation after shipment is a return, not an order cancel.
- `BR-M30-07` Prices and totals are informational and never used for stock decisions.
- `BR-M30-08` One order belongs to one warehouse in MVP; split fulfilment across warehouses is P2.

**Exceptions.**
- `EX-M30-01` Invalid/undeliverable address → hold, customer-service task.
- `EX-M30-02` Order for inactive/discontinued item → reject line or substitute per configuration.
- `EX-M30-03` Duplicate external order ID → return existing order, do not create.
- `EX-M30-04` Change after pick → cancel pick task, return stock, re-release.
- `EX-M30-05` No stock → backorder or cancel per customer rule, notify.

**Acceptance criteria.**
- `AC-M30-01` An order can be created manually or imported with lines and ship-to.
- `AC-M30-02` A held order cannot be allocated or released.
- `AC-M30-03` Duplicate import by external ID is idempotent.
- `AC-M30-04` Partial shipment creates a backorder for the remainder.
- `AC-M30-05` Cancelling after pick creates return-to-stock tasks.
- `AC-M30-06` Order status reflects every stage from confirmation to shipment.

---

### M31 — Allocation & Reservation

**Phase:** MVP · **Depends on:** M11, M13, M15, M30, M10

**Purpose.** Decide which specific physical stock will satisfy each order line, applying rotation, lot, location and priority rules before anyone walks.

**Problems solved.** Pickers choose stock arbitrarily; FEFO ignored; good stock blocked by old orders; partial allocation invisible; over-promising.

**Primary users.** Supervisor, system (automatic), customer service (visibility).

**Functionality.**
- `F31-01` **Allocation strategies.** FIFO, FEFO, LIFO, nearest-to-ship, lot-specific, consolidation-friendly; configurable per warehouse/item/customer.
- `F31-02` **Candidate selection.** Available stock only; excludes held, quarantined, expired, allocated, wrong warehouse.
- `F31-03` **Allocation levels.** Full line, partial line, multiple stock records per line; split across locations allowed.
- `F31-04` **Priority ordering.** Orders allocated by priority, promised date, cut-off, customer tier, age.
- `F31-05` **Reservation.** Allocated quantity moves from available to allocated; stock record marked.
- `F31-06` **Deallocation.** On cancel, hold, short close or reallocation; returns stock to available.
- `F31-07` **Reallocation.** When allocated stock becomes unavailable (damage, hold, count), reallocate automatically or raise exception.
- `F31-08` **Hard vs soft allocation.** MVP hard allocation at release; soft reservation for future orders (P2).
- `F31-09` **Allocation workbench.** Supervisor can view, override, manually allocate, and see why a line is unallocated.
- `F31-10` **Shortage handling.** Partial allocation, backorder, substitution suggestion (P2), split shipment.
- `F31-11` **Allocation audit.** Rule, candidate set, chosen stock, user/system, timestamp.

**Business rules.**
- `BR-M31-01` Only `AVAILABLE` stock can be allocated.
- `BR-M31-02` Allocation never oversubscribes a stock record.
- `BR-M31-03` FEFO is mandatory for expiry-controlled items unless an authorised override is recorded.
- `BR-M31-04` An order line can be partially allocated; the unallocated quantity is explicit.
- `BR-M31-05` Allocation respects lot/serial requirements on the order line.
- `BR-M31-06` Held/quarantined/expired stock is never allocated, even if physically nearest.
- `BR-M31-07` Deallocation returns stock to `AVAILABLE` unless its status has changed.
- `BR-M31-08` Allocation is deterministic for the same inputs and rule version.

**Exceptions.**
- `EX-M31-01` Insufficient stock → partial allocation + backorder/shortage exception.
- `EX-M31-02` Allocated stock becomes unavailable before pick → auto-reallocate or exception.
- `EX-M31-03` Lot requirement cannot be met → hold line, notify customer service.
- `EX-M31-04` Concurrent allocation conflict → retry against fresh availability, never double-allocate.
- `EX-M31-05` Allocation rule yields no candidate → explicit "no valid stock" reason, not arbitrary pick.

**Acceptance criteria.**
- `AC-M31-01` Allocating an expiry-controlled order selects earliest-expiring stock first.
- `AC-M31-02` Held, quarantined and expired stock is never allocated.
- `AC-M31-03` Partial allocation leaves an explicit unallocated quantity and backorder.
- `AC-M31-04` Two concurrent allocations never reserve the same unit twice.
- `AC-M31-05` Deallocation returns stock to available and is audited.
- `AC-M31-06` The allocation workbench shows why a line is unallocated.
- `AC-M31-07` Allocation completes within the performance target for a 50-line order.

---

### M32 — Wave Planning & Work Release

**Phase:** MVP (manual/simple waves); P2 (rule-based, multi-order, wave templates) · **Depends on:** M31, M04, M08

**Purpose.** Group released work into efficient chunks and assign it to people, balancing workload and meeting cut-offs.

**Problems solved.** Pickers idle or overloaded; orders picked in inefficient sequence; urgent orders stuck behind large ones; no visibility of released vs unassigned work.

**Primary users.** Supervisor, shift lead.

**Functionality.**
- `F32-01` **Wave creation.** Manual selection of orders or rule-based (carrier, route, cut-off, priority, zone, order type, volume).
- `F32-02` **Wave templates.** Saved rule sets (P2).
- `F32-03` **Release to warehouse.** Convert allocated orders into pick tasks; validates allocation completeness.
- `F32-04` **Task generation.** One task per pick line/stock record; grouped by location and pick sequence.
- `F32-05` **Work assignment.** Assign to user, team, zone or unassigned pool; MVP manual/claim; P2 auto-balance.
- `F32-06` **Pick method selection.** Discrete, batch, zone, cluster (M33 defines execution); wave determines grouping.
- `F32-07` **Priority and cut-off.** Urgent orders first; wave sequencing respects promised ship time.
- `F32-08` **Wave monitor.** Progress, short picks, blocked tasks, remaining work, estimated completion.
- `F32-09` **Wave close.** All tasks complete/short; unresolved lines handled.
- `F32-10` **Continuous/order streaming.** Release orders individually as they arrive (P3; design must not preclude).

**Business rules.**
- `BR-M32-01` An order cannot be released unless fully or explicitly partially allocated.
- `BR-M32-02` A wave contains only orders for one warehouse.
- `BR-M32-03` Releasing the same order twice must not duplicate tasks (idempotent).
- `BR-M32-04` A task belongs to exactly one wave and one order line.
- `BR-M32-05` Changing wave membership after tasks are started requires task cancellation/reassignment.
- `BR-M32-06` Wave size must respect configurable maximum tasks/lines to keep work manageable.

**Exceptions.**
- `EX-M32-01` Order deallocated after release → cancel related tasks, return stock, re-plan.
- `EX-M32-02` Wave contains a blocked order → exclude and report.
- `EX-M32-03` No picker available → work remains in pool, alert supervisor.
- `EX-M32-04` Wave exceeds capacity → split wave, warn.
- `EX-M32-05` Task generation fails partway → transactional rollback, no partial wave.

**Acceptance criteria.**
- `AC-M32-01` A supervisor can create a wave from selected allocated orders and release it.
- `AC-M32-02` Release generates pick tasks grouped by location in pick sequence.
- `AC-M32-03` Releasing an already released order does not duplicate tasks.
- `AC-M32-04` The wave monitor shows progress and short picks in real time.
- `AC-M32-05` An unallocated order cannot be released.
- `AC-M32-06` Wave close handles all tasks as complete, short or cancelled.

---

### M33 — Picking

**Phase:** MVP (discrete, batch, zone); P2 (cluster, put-wall, advanced); P3 (voice/robotics) · **Depends on:** M06, M12, M31, M32

**Purpose.** Direct the picker to the right stock and verify, by scan, that the right item, lot, serial and quantity leave the location.

**Problems solved.** Wrong item/quantity; picking expired stock; inability to find stock; paper pick lists; short picks discovered at packing; picker travel waste.

**Primary users.** Picker, supervisor.

**Functionality.**
- `F33-01` **Discrete picking.** One order at a time; task list by pick sequence.
- `F33-02` **Batch picking.** Multiple orders in one trip; sort at pack/put-wall.
- `F33-03` **Zone picking.** Picker confined to a zone; tasks passed to next zone; consolidation.
- `F33-04` **Cluster picking.** Multiple orders into separate containers on one cart (P2).
- `F33-05` **Pick task.** Location, SKU, description, quantity, LPN/lot/serial, order/customer, sequence.
- `F33-06` **Scan validation.** Scan location, item/LPN, serial where required, confirm quantity; mismatch blocks.
- `F33-07` **Short pick.** Confirm less than instructed with reason; triggers reallocation/backorder and count trigger (M18).
- `F33-08` **Stock not found.** Report missing stock at location; triggers count, exception, alternative location suggestion.
- `F33-09` **Substitution.** Suggest/allow substitute item if configured and customer permits (P2).
- `F33-10` **Split pick.** Pick part of a line from one location and remainder from another.
- `F33-11` **Pick confirmation.** Stock moves to `PICKED` and assigned to container/order.
- `F33-12` **Pick-to-container.** Scan destination tote/carton to prevent mixing.
- `F33-13` **Pick path optimisation.** Sequence by location; MVP simple aisle-bay sequence; P2 optimisation.
- `F33-14` **Replenishment request.** Picker requests replenishment when face empty.
- `F33-15` **Pick performance.** Task time and lines/hour per picker (M29).
- `F33-16` **Cancellation.** Cancel task, return stock to available.

**Business rules.**
- `BR-M33-01` A pick cannot exceed allocated quantity for the order.
- `BR-M33-02` The scanned location and item must match the task.
- `BR-M33-03` For lot-controlled items, the picked lot must match the allocated lot unless reallocation is authorised.
- `BR-M33-04` Serialised items require a serial scan per unit.
- `BR-M33-05` A short pick records the reason and leaves the order line under-fulfilled.
- `BR-M33-06` Picked stock is not available for other orders.
- `BR-M33-07` A pick task is idempotent: repeat confirmation does not double-pick.
- `BR-M33-08` Picking from a blocked location or held stock is prohibited.

**Exceptions.**
- `EX-M33-01` Stock not found → missing-stock exception, count task, reallocate remainder.
- `EX-M33-02` Quantity at location less than task → short pick, partial completion.
- `EX-M33-03` Wrong item at location → do not pick; flag location, count, investigate.
- `EX-M33-04` Damaged item found → pick good units, quarantine damaged, report.
- `EX-M33-05` Scanner failure → manual confirmation with supervisor authorisation.
- `EX-M33-06` Task cancelled mid-pick → return picked stock to location or hold, audit.

**Acceptance criteria.**
- `AC-M33-01` A picker can complete a task by scanning location, item and quantity.
- `AC-M33-02` Wrong location, item, lot or serial is rejected with a clear reason.
- `AC-M33-03` A short pick requires a reason and updates the order and stock correctly.
- `AC-M33-04` Stock-not-found triggers a count and exception.
- `AC-M33-05` Picked stock cannot be allocated to another order.
- `AC-M33-06` Batch/zone picking keeps order containers separate and traceable.
- `AC-M33-07` Duplicate confirmation does not double-pick.

---

### M34 — Packing & Cartonisation

**Phase:** MVP (pack verification, packing slip, carton label); P2 (cartonisation, weigh/scan) · **Depends on:** M06, M12, M33

**Purpose.** Verify that what was picked is what will ship, pack it safely and label it correctly.

**Problems solved.** Missing/extra items discovered by the customer; wrong packaging; no packing record; carton labels inconsistent; shipping weight unknown.

**Primary users.** Packer, pack-station operator, supervisor.

**Functionality.**
- `F34-01` **Pack station.** Order/tote scan; list of expected items; scan each item/serial to verify.
- `F34-02` **Pack verification.** Quantity and item check; discrepancy blocks and raises exception.
- `F34-03` **Carton/pack record.** One or more cartons per order; contents by SKU/quantity/serial/lot.
- `F34-04` **Carton selection.** Manual MVP; suggested carton by dimensions (P2).
- `F34-05` **Packing slip / documents.** Print packing slip, delivery note, commercial invoice data.
- `F34-06` **Carton labelling.** Carton LPN/barcode, SSCC (P2), ship label (M36).
- `F34-07` **Weight/dimension capture.** Manual or scale integration (P2).
- `F34-08` **Special packing.** Fragile, hazmat, cold chain instructions (P2 for rules).
- `F34-09` **Partial pack.** Pack available items, backorder remainder.
- `F34-10` **Pack completion.** Order/tote moves to `PACKED`, then staging.
- `F34-11` **Repack/unpack.** Correct a packing error before staging; audit.
- `F34-12` **Pack metrics.** Units/hour, errors, cartons per order.

**Business rules.**
- `BR-M34-01` Every picked item must be verified at pack; unverified items cannot ship.
- `BR-M34-02` Packed quantity cannot exceed picked quantity.
- `BR-M34-03` A carton belongs to exactly one shipment (mixed-customer cartons prohibited in MVP).
- `BR-M34-04` Serialised items must be scanned into the carton.
- `BR-M34-05` Packing slip content must match packed contents.
- `BR-M34-06` A packed order cannot be modified except by unpack/repack with audit.
- `BR-M34-07` Hazmat/cold-chain packing rules are enforced where configured (P2).

**Exceptions.**
- `EX-M34-01` Item missing at pack → exception, locate/replenish/re-pick or short-ship.
- `EX-M34-02` Extra item in tote → hold, investigate, do not ship.
- `EX-M34-03` Wrong item/serial → remove, correct, re-verify.
- `EX-M34-04` Printer/label failure → queue, alternate printer, block staging until labelled.
- `EX-M34-05` Carton damaged during pack → repack, record.

**Acceptance criteria.**
- `AC-M34-01` A packer must scan every expected item before the order can be packed.
- `AC-M34-02` Packing slip contents match the verified packed items.
- `AC-M34-03` A carton label/LPN can be printed and scanned.
- `AC-M34-04` Missing or extra items block completion and raise an exception.
- `AC-M34-05` Packed orders move to staging only after verification.
- `AC-M34-06` Serialised items are recorded in the carton.

---

### M35 — Staging, Loading & Shipping

**Phase:** MVP · **Depends on:** M04, M06, M30, M34, M36

**Purpose.** Assemble the right shipments in the right place, load the right vehicle, and record dispatch so stock and customer status are correct.

**Problems solved.** Orders loaded onto the wrong truck; shipments recorded as sent but left behind; no proof of dispatch; staging congestion; carrier cut-off misses.

**Primary users.** Shipping coordinator, loader, supervisor.

**Functionality.**
- `F35-01` **Staging.** Assign packed cartons/pallets to a staging lane by order, route, carrier or load.
- `F35-02` **Staging validation.** Scan to confirm the right carton is in the right lane.
- `F35-03` **Load plan.** Group shipments into a load/trailer/route; sequence by delivery (P2).
- `F35-04` **Load scan.** Scan each carton/pallet onto the vehicle; completeness check before close.
- `F35-05` **Ship confirmation.** Record dispatch: date/time, carrier, vehicle, seal, driver, user.
- `F35-06` **Partial shipment.** Ship available, backorder remainder, update order status.
- `F35-07` **Documents.** Delivery note, packing list, BOL data, export/customs data fields (no filing).
- `F35-08` **Proof of dispatch.** Signature/photo (P2), timestamp, seal number.
- `F35-09` **Shipment exception.** Short load, wrong carton, damaged, missing label → block or record.
- `F35-10` **Shipment status.** Staged → Loaded → Shipped → Delivered (external) → Closed.
- `F35-11` **Shipment cancellation/return to staging.** Before dispatch only; after dispatch it is a return.
- `F35-12` **KPI timestamps.** Packed, staged, loaded, shipped for on-time metrics.

**Business rules.**
- `BR-M35-01` Only packed, labelled cartons can be staged.
- `BR-M35-02` A carton cannot be on two loads.
- `BR-M35-03` Ship confirmation is the point at which stock leaves on-hand and becomes shipped.
- `BR-M35-04` A shipment cannot be confirmed with unloaded/unverified cartons.
- `BR-M35-05` Once shipped, corrections require a return or a shipment adjustment document, not editing.
- `BR-M35-06` Partial shipment must leave an explicit backorder.
- `BR-M35-07` Shipping documents must reflect exactly what was loaded.
- `BR-M35-08` A shipment cannot be shipped twice (idempotent confirmation).

**Exceptions.**
- `EX-M35-01` Carton missing at load → block close, locate, short-ship or delay.
- `EX-M35-02` Wrong carton scanned → reject, show expected.
- `EX-M35-03` Carrier does not arrive / cut-off missed → hold shipment, notify, rebook.
- `EX-M35-04` Seal broken or vehicle unsuitable → record, do not load, escalate.
- `EX-M35-05` Ship confirmation fails system-side after physical departure → controlled offline record and reconciliation, audited.

**Acceptance criteria.**
- `AC-M35-01` Packed cartons can be staged to a lane and validated by scan.
- `AC-M35-02` Loading a carton onto the wrong load is rejected.
- `AC-M35-03` Ship confirmation records carrier, vehicle, seal, time and user.
- `AC-M35-04` Shipped stock leaves on-hand and is traceable to the shipment.
- `AC-M35-05` Partial shipment creates a backorder.
- `AC-M35-06` A shipment cannot be confirmed twice.
- `AC-M35-07` Missing cartons block load closure.

---

### M36 — Carrier, Manifest & Parcel Integration

**Phase:** P2 (MVP: manual carrier/label data capture) · **Depends on:** M34, M35, M40

**Purpose.** Produce carrier-compliant labels and manifests and exchange tracking status without manual re-keying.

**Problems solved.** Re-keying addresses into carrier portals; wrong labels; no tracking numbers in the WMS; manifest discrepancies; parcel volume unscalable.

**Primary users.** Shipping coordinator, packer, supervisor.

**Functionality.**
- `F36-01` **Carrier master.** Carrier, services, accounts, label format, cutoff, tracking URL, API credentials (secured).
- `F36-02` **Rate/service selection.** Manual MVP; rate shopping P2/P3.
- `F36-03` **Label generation.** Carrier API or template; PDF/ZPL; reprint control.
- `F36-04` **Address validation.** Pre-ship validation; correction or hold.
- `F36-05` **Manifest/end-of-day.** Close manifest, transmit, record confirmation and exceptions.
- `F36-06` **Tracking numbers.** Capture, store, expose via API/webhook/customer notification.
- `F36-07` **Parcel vs LTL/FTL.** Different document and integration paths.
- `F36-08` **International data.** HS codes, weights, values, origin (data capture; compliance filing P3).
- `F36-09` **Carrier performance.** On-time pickup, label failure rate, cost (P3).
- `F36-10` **Returns labels.** Generate return label for RMA (M37).
- `F36-11` **Integration health.** Label/manifest failures visible with retry.

**Business rules.**
- `BR-M36-01` A shipping label must match the shipment contents, address and service.
- `BR-M36-02` The same parcel cannot have two active labels; reprint voids/replaces the prior label where carrier supports it.
- `BR-M36-03` Shipment confirmation requires a valid tracking number where the carrier provides one.
- `BR-M36-04` Manifest totals must equal the shipments included.
- `BR-M36-05` Credentials are encrypted and never exposed in logs.
- `BR-M36-06` International shipments missing required data are blocked.

**Exceptions.**
- `EX-M36-01` Carrier API down → queue, retry, manual fallback with later reconciliation.
- `EX-M36-02` Address rejected → hold, correct, regenerate.
- `EX-M36-03` Label printed twice → void first, audit.
- `EX-M36-04` Manifest mismatch → block close, list discrepancies.
- `EX-M36-05` Tracking not returned → shipment can proceed with warning where policy allows; otherwise block.

**Acceptance criteria.**
- `AC-M36-01` A carrier label can be generated from a packed shipment and scanned.
- `AC-M36-02` A duplicate active label is prevented or the prior label is voided.
- `AC-M36-03` Tracking number is stored and visible on the shipment.
- `AC-M36-04` Manifest totals reconcile to included shipments.
- `AC-M36-05` Carrier API failure is visible with retry and manual fallback.
- `AC-M36-06` International shipments missing required fields are blocked.

---

## 8. Reverse logistics and value-added modules

### M37 — Returns, RMA & Reverse Logistics

**Phase:** MVP (basic returns with inspection and disposition); P2 (customer portal, advanced grading, exchanges) · **Depends on:** M14, M16, M24, M35

**Purpose.** Take stock back into the warehouse through a controlled path, decide its true condition and route it to restock, quarantine, scrap or vendor return.

**Problems solved.** Returns dumped in a corner; unknown stock re-entering inventory; refunds without physical verification; returned serials untraceable; restocked damaged goods.

**Primary users.** Customer service, returns clerk, QC, inventory controller.

**Functionality.**
- `F37-01` **RMA request.** Customer, original order/shipment, items, quantities, reason, requested resolution (refund, replacement, repair, credit).
- `F37-02` **Authorisation.** Approve/deny, return window check, return label (M36), RMA number.
- `F37-03` **Return receipt.** Scan RMA/order/LPN/GTIN; capture quantity and condition; identify against original shipment.
- `F37-04` **Inspection and grading.** Condition grade (new, like-new, used, damaged, unsellable), functional test result, notes, photos (P2).
- `F37-05` **Disposition.** Restock available, restock with discount/grade (P3), quarantine, repair, scrap, return to vendor, donate.
- `F37-06` **Serial matching.** Verify returned serial matches original shipment; flag mismatch.
- `F37-07` **Restock rules.** Only inspected, resellable items return to available; lot/expiry checked.
- `F37-08` **Financial trigger.** Emit return status/credit event to ERP/accounting; no refund calculation in WMS.
- `F37-09` **Customer communication.** Return received, inspection result, disposition (webhook/notification).
- `F37-10` **Return metrics.** Return rate, reason mix, restock rate, cycle time, fraud flags.
- `F37-11` **Returns without RMA.** Controlled exception receipt into quarantine with investigation.
- `F37-12` **Vendor return.** RTV document, stock out to supplier, reference to PO/claim (P2).

**Business rules.**
- `BR-M37-01` Returned stock never becomes available before inspection and disposition.
- `BR-M37-02` Return quantity cannot exceed shipped quantity minus previously returned quantity, unless over-return is authorised.
- `BR-M37-03` A returned serial must match an original shipment or be explicitly flagged.
- `BR-M37-04` Scrap disposition posts an adjustment with reason and approval where above threshold.
- `BR-M37-05` Expired or recalled returned stock cannot be restocked as available.
- `BR-M37-06` RMA status and disposition are immutable after closure; corrections create a new document.
- `BR-M37-07` Return receipt creates stock in a returns/quarantine location, never directly in a pick face.

**Exceptions.**
- `EX-M37-01` Return arrives without RMA → quarantine, customer-service investigation.
- `EX-M37-02` Quantity exceeds shipped → hold excess, investigate.
- `EX-M37-03` Wrong item/serial returned → do not restock, notify customer.
- `EX-M37-04` Returned item damaged in transit → record, claim, disposition.
- `EX-M37-05` Original order not found → manual matching with approval.

**Acceptance criteria.**
- `AC-M37-01` An RMA can be created from an original order and authorised.
- `AC-M37-02` Return receipt records quantity, condition and inspector.
- `AC-M37-03` Only inspected, resellable stock returns to available.
- `AC-M37-04` Returned serial is matched to the original shipment or flagged.
- `AC-M37-05` Scrap disposition creates an audited adjustment.
- `AC-M37-06` Return metrics are reported by reason and disposition.
- `AC-M37-07` Return without RMA is quarantined, not silently restocked.

---

### M38 — Value-Added Services & Kitting

**Phase:** P3 (design seam in MVP) · **Depends on:** M05, M11, M38 (BOM), M33, M34

**Purpose.** Transform or assemble stock before shipment — kitting, bundling, labelling, gift wrapping, light assembly — while preserving traceability and cost.

**Problems solved.** Kits assembled by guesswork; component stock wrong; no record of transformation; VAS work unbilled (3PL); traceability broken.

**Primary users.** Supervisor, VAS operator.

**Functionality.**
- `F38-01` **Kit/BOM definition.** Parent SKU, components and quantities, effective dates.
- `F38-02` **Kit order/work order.** Build N kits from components; reserve components; consume; produce parent.
- `F38-03` **De-kitting.** Break a kit into components (P3).
- `F38-04` **VAS task types.** Label/relabel, rebox, bundle, gift wrap, insert, inspection, assembly.
- `F38-05` **VAS work instruction.** Steps, materials, quality check.
- `F38-06` **Component traceability.** Parent lot links to component lots (genealogy M20).
- `F38-07` **Cost capture.** Labour time and materials (P3; 3PL billing link).
- `F38-08` **VAS on outbound.** Apply to an order line before packing.
- `F38-09` **Scrap/by-product.** Record waste from transformation.
- `F38-10` **VAS queue and status.** Planned, in progress, complete, blocked.

**Business rules.**
- `BR-M38-01` Building a kit consumes components and produces the parent atomically.
- `BR-M38-02` Component availability is checked before work starts.
- `BR-M38-03` Parent lot/serial identity and component genealogy are recorded.
- `BR-M38-04` A kit cannot be built from components on hold/quarantine.
- `BR-M38-05` VAS work cannot change the declared SKU without a defined transformation.
- `BR-M38-06` Scrap from VAS is adjusted with a reason.

**Exceptions.**
- `EX-M38-01` Component short → block work order, allocate alternative or backorder.
- `EX-M38-02` Wrong component consumed → reverse and correct with audit.
- `EX-M38-03` Kit quality check fails → disassemble/scrap per disposition.
- `EX-M38-04` Customer cancels during VAS → stop, return components where possible.

**Acceptance criteria.**
- `AC-M38-01` A kit can be defined with components and built from available stock.
- `AC-M38-02` Building consumes components and produces the parent in one transaction.
- `AC-M38-03` Genealogy links parent to component lots.
- `AC-M38-04` Components on hold cannot be consumed.
- `AC-M38-05` VAS task status and labour time are recorded.

---

## 9. Management and platform modules

### M39 — Reporting & Analytics

**Phase:** MVP (operational reports and core KPIs); P2 (scheduled, custom, BI export); P3 (predictive) · **Depends on:** M01, M11, M23–M37

**Purpose.** Give every role the numbers they need, with standard definitions, correct filters and exportable evidence.

**Problems solved.** Everyone has a different number; reports built by exporting to Excel; no trend; can't prove service level; KPIs not comparable to industry benchmarks.

**Primary users.** Manager, supervisor, executive, analyst, auditor, customer service.

**Functionality.**
- `F39-01` **Operational reports.** Receipts, putaway, orders, picks, short picks, shipments, returns, adjustments, counts, holds, exceptions.
- `F39-02` **Inventory reports.** On-hand by SKU/location/lot/status, ageing, near-expiry, slow-moving, stock accuracy, capacity utilisation.
- `F39-03` **Productivity reports.** Lines/units per hour by function/user/team (M29).
- `F39-04` **Service reports.** On-time shipment, on-time ready, order cycle time, fill rate, perfect order, backorders.
- `F39-05` **Quality reports.** Receiving discrepancy, QC rejection, picking accuracy, count accuracy, damage.
- `F39-06` **Traceability reports.** Lot/serial trace, recall impact (M20).
- `F39-07` **Exception reports.** Open/closed exceptions by type, age, owner.
- `F39-08` **KPI definitions register.** Every metric documented with formula, source, exclusions, grain; visible in the UI.
- `F39-09` **Filters and saved views.** Date range, warehouse, zone, customer, supplier, SKU, status; save personal/shared views.
- `F39-10` **Scheduling and delivery.** Scheduled email/CSV (P2); webhook/BI extract (P2).
- `F39-11` **Export.** CSV/Excel/PDF with permission and audit.
- `F39-12` **Drill-through.** Report row to underlying transactions.
- `F39-13` **Data freshness.** Show last-updated time; heavy reports run asynchronously.

**Business rules.**
- `BR-M39-01` Every KPI has one canonical formula used everywhere (dashboard, report, export).
- `BR-M39-02` Reports respect warehouse scope and permissions.
- `BR-M39-03` Exports of personal or commercially sensitive data require permission and are audited.
- `BR-M39-04` A report that cannot compute a metric shows "insufficient data", never zero by default.
- `BR-M39-05` Historical reports use the data as of the period, not current master data where that would change history (e.g. supplier name may be current, quantities must be historical).
- `BR-M39-06` Report queries must not degrade transactional performance; long queries run against read models/asynchronous jobs.

**Exceptions.**
- `EX-M39-01` Report times out → async job + notification.
- `EX-M39-02` No data for filters → explicit empty state with explanation.
- `EX-M39-03` Export exceeds row limit → chunked file or async link.

**Acceptance criteria.**
- `AC-M39-01` On-time shipment, dock-to-stock, picking accuracy and inventory accuracy are available with documented formulas.
- `AC-M39-02` Dashboard tiles and reports agree for the same filters and period.
- `AC-M39-03` A user can drill from a KPI to the underlying records.
- `AC-M39-04` Reports are warehouse-scoped and permission-checked.
- `AC-M39-05` Large exports run asynchronously and notify on completion.
- `AC-M39-06` Every metric has a visible definition.

---

### M40 — Integration, API & Data Exchange

**Phase:** MVP (REST API, webhooks, CSV import/export); P2 (EDI, SSO, middleware connectors); P3 (event streaming) · **Depends on:** all modules

**Purpose.** Make the WMS a reliable participant in a multi-system supply chain, with stable contracts, idempotency and visible failures.

**Problems solved.** One-off scripts; silent sync failures; duplicate orders; stock and ERP disagree; no way to replay a failed message; integration cost and risk.

**Primary users.** Administrator, integration developer, partner, operations (health view).

**Functionality.**
- `F40-01` **REST API.** Versioned, resource-oriented, JSON; authentication via API keys/OAuth2 (P2); pagination, filtering, rate limits.
- `F40-02` **External IDs.** Every externally sourced entity stores source system + external ID; unique constraint prevents duplicates.
- `F40-03` **Idempotency.** Idempotency keys on create/confirm operations; replay-safe.
- `F40-04` **Webhooks/events.** Order created/changed, shipment confirmed, receipt completed, stock adjusted, hold applied, return received; signed payloads, retries, dead-letter.
- `F40-05` **CSV import/export.** Templates for items, suppliers, customers, POs, orders, opening stock, locations; validation report; dry-run.
- `F40-06` **EDI.** 850/856/940/945/846 mapping (P2), partner configuration, acknowledgement handling.
- `F40-07` **Integration health.** Connection status, last success, error queue, retry, replay, alerting.
- `F40-08` **Mapping and transformation.** Field mapping, code cross-reference, UoM conversion, date formats.
- `F40-09` **Audit and logging.** Every inbound/outbound message logged with correlation ID; sensitive fields redacted.
- `F40-10` **Rate limiting and backpressure.** Protect the WMS from partner floods.
- `F40-11` **API documentation.** OpenAPI spec, examples, sandbox (P2), changelog.
- `F40-12` **Data export for BI.** Scheduled extracts or read-only replica (P2).
- `F40-13` **SSO/SAML/OIDC.** P2.
- `F40-14` **Tenant/company isolation.** No cross-tenant data in API responses.

**Business rules.**
- `BR-M40-01` Every externally created record must have a source system and external ID.
- `BR-M40-02` Duplicate external ID + source is rejected or returns the existing record (idempotent), never creates a second.
- `BR-M40-03` API errors return machine-readable codes and human-readable messages.
- `BR-M40-04` No integration may bypass business rules (e.g. allocate held stock) by writing stock directly.
- `BR-M40-05` Integration credentials are scoped, rotated and never logged.
- `BR-M40-06` Failed messages are retained and replayable for a defined period.
- `BR-M40-07` Webhook delivery is at-least-once; consumers must be idempotent; payload includes event ID and timestamp.
- `BR-M40-08` API version changes are backward compatible within a major version; deprecation is announced.

**Exceptions.**
- `EX-M40-01` Partner sends invalid payload → reject with field-level errors, no partial write.
- `EX-M40-02` Duplicate message → return prior result, no duplicate record.
- `EX-M40-03` Downstream unavailable → retry with backoff, dead-letter, alert.
- `EX-M40-04` Mapping missing for a code → quarantine message, visible error, no guess.
- `EX-M40-05` Rate limit exceeded → 429 with retry-after, log.

**Acceptance criteria.**
- `AC-M40-01` An order can be created via API with an external ID and is idempotent on retry.
- `AC-M40-02` A shipment confirmation emits a signed webhook with retry and dead-letter handling.
- `AC-M40-03` CSV import validates all rows and reports errors without partial silent creation.
- `AC-M40-04` Integration health shows failures with reason and replay action.
- `AC-M40-05` No API path can violate a core business rule.
- `AC-M40-06` Cross-tenant data access via API is impossible.
- `AC-M40-07` API documentation and error codes are available to integrators.

---

## 10. Cross-module views

### 10.1 Primary document status models

| Document | States |
|---|---|
| **Purchase order** | `DRAFT → APPROVED → SENT → PARTIALLY_RECEIVED → RECEIVED → CLOSED` · `CANCELLED` |
| **ASN** | `EXPECTED → CHECKED_IN → RECEIVING → RECEIVED → CLOSED` · `CANCELLED` |
| **Receipt** | `DRAFT → RECEIVING → QC_PENDING → QC_COMPLETE → PUTAWAY_PENDING → COMPLETE → CLOSED` · `CANCELLED` |
| **Putaway task** | `CREATED → ASSIGNED → IN_PROGRESS → COMPLETED` · `BLOCKED`, `CANCELLED` |
| **Sales order** | `DRAFT → CONFIRMED → ALLOCATED (partial) → RELEASED → PICKING → PICKED → PACKED → STAGED → SHIPPED → CLOSED` · `ON_HOLD`, `BACKORDER`, `CANCELLED` |
| **Pick task** | `CREATED → ASSIGNED → IN_PROGRESS → PICKED` · `SHORT`, `CANCELLED` |
| **Shipment** | `PACKING → PACKED → STAGED → LOADED → SHIPPED → DELIVERED → CLOSED` · `CANCELLED` |
| **Transfer** | `DRAFT → APPROVED → DISPATCHED → IN_TRANSIT → RECEIVED → CLOSED` · `CANCELLED` |
| **Count** | `PLANNED → COUNTING → VARIANCE_REVIEW → APPROVED → POSTED → CLOSED` · `CANCELLED` |
| **Return (RMA)** | `REQUESTED → AUTHORISED → RECEIVED → INSPECTED → DISPOSITIONED → CLOSED` · `DENIED`, `CANCELLED` |
| **Adjustment** | `DRAFT → PENDING_APPROVAL → APPROVED → POSTED` · `REJECTED`, `REVERSED` |
| **Hold** | `ACTIVE → RELEASED` · `ESCALATED` |

### 10.2 Module dependency map

```mermaid
graph TD
  M03[M03 Company & Sites] --> M04[M04 Locations]
  M03 --> M08[M08 Users & Roles]
  M03 --> M10[M10 Configuration]
  M04 --> M05[M05 Item Master]
  M05 --> M06[M06 Barcode & Labels]
  M04 --> M11[M11 Inventory Ledger]
  M05 --> M11
  M06 --> M11
  M11 --> M12[M12 LPN]
  M11 --> M13[M13 Lot]
  M11 --> M14[M14 Serial]
  M13 --> M15[M15 Expiry & FEFO]
  M11 --> M16[M16 Holds]
  M11 --> M17[M17 Adjustments]
  M17 --> M18[M18 Cycle Count]
  M18 --> M19[M19 Physical Inventory]
  M13 --> M20[M20 Traceability]
  M14 --> M20
  M05 --> M21[M21 Supplier & PO]
  M21 --> M22[M22 ASN & Appointments]
  M22 --> M23[M23 Receiving]
  M23 --> M24[M24 QC]
  M24 --> M25[M25 Putaway]
  M25 --> M26[M26 Cross-Dock]
  M11 --> M27[M27 Transfers]
  M27 --> M28[M28 Replenishment]
  M08 --> M29[M29 Labour]
  M05 --> M30[M30 Customers & Orders]
  M30 --> M31[M31 Allocation]
  M15 --> M31
  M31 --> M32[M32 Waves]
  M32 --> M33[M33 Picking]
  M33 --> M34[M34 Packing]
  M34 --> M35[M35 Staging & Shipping]
  M35 --> M36[M36 Carrier & Manifest]
  M35 --> M37[M37 Returns]
  M05 --> M38[M38 VAS & Kitting]
  M11 --> M39[M39 Reporting]
  M39 --> M01[M01 Dashboard]
  M40[M40 Integration] --> M21
  M40 --> M30
  M40 --> M35
```

### 10.3 Traceability chain (the "golden thread")

```mermaid
flowchart LR
  PO[Purchase Order] --> ASN[ASN / Schedule]
  ASN --> RCV[Receipt]
  RCV --> QC[Inspection]
  QC --> LPN[LPN / Pallet]
  LPN --> PUT[Putaway]
  PUT --> STK[Stock Record<br/>SKU + Location + LPN + Lot + Serial + Status]
  STK --> ALLOC[Allocation]
  ALLOC --> PICK[Pick Task]
  PICK --> PACK[Carton / Pack]
  PACK --> SHIP[Shipment]
  SHIP --> CUST[Customer]
  CUST --> RET[Return / RMA]
  RET --> QC
  STK --> LEDGER[(Immutable Ledger)]
  RCV --> LEDGER
  PICK --> LEDGER
  SHIP --> LEDGER
  RET --> LEDGER
  LEDGER --> TRACE[Traceability & Recall]
```

### 10.4 MVP coherence check

A first customer must be able to run the following without leaving the system:

1. Import items, suppliers, customers and locations.
2. Create or import a PO and receive it with lot/serial/expiry capture.
3. Inspect and put away to directed locations.
4. See accurate available inventory by location/LPN/lot.
5. Create or import an order, allocate FEFO, release, pick, pack, stage and ship.
6. Handle a short pick, a damaged item and a stock-not-found.
7. Receive a return, inspect it and restock or scrap it.
8. Run a cycle count, review a variance and post an approved adjustment.
9. See who did what, when, and why.
10. Get a KPI view with standard formulas.

Modules M01–M06, M08–M18, M20–M25, M27–M28, M30–M35, M37, M39–M40 (34 of 40) are required for this. M07, M19, M26, M29, M36 and M38 are not required for the first coherent cycle and are therefore P2/P3. M07 is excluded because the MVP commits to a single base UoM (PD-13); if the first design partner needs pack conversion (OD-06), M07 is promoted into MVP.

