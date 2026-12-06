# 08 — MVP Definition

| Field | Value |
|---|---|
| Document | Minimum Viable Product definition |
| Version | 1.0 |
| Date | 2026-12-06 |
| Status | Draft — module freeze requires PO approval (OD-18) |
| Related | `features/03-functional-catalog.md`, `workflows/04-business-workflows.md`, `decisions/07-assumptions-and-decisions.md`, `PRD.md` |

> **Definition used here.** The MVP is the smallest release that lets one real mid-market warehouse run a complete, auditable goods lifecycle — receive, inspect, put away, hold, allocate, pick, pack, ship, return, count — without spreadsheets or side systems, at a quality level that would survive a customer audit. It is **not** a demo, a CRUD prototype, or a feature-count exercise.

---

## 1. How the boundary was decided

A module is in MVP only if removing it breaks the coherent lifecycle below. A feature is in MVP only if a documented workflow cannot complete without it, or if its absence creates an unacceptable integrity, security or audit risk.

### 1.1 The coherence test

A first customer must be able to do all of the following on day one, in one system:

1. Load items, suppliers, customers and a warehouse topology.
2. Raise or import a PO and an order.
3. Receive a delivery with lot/serial/expiry capture and record a discrepancy.
4. Inspect it, quarantine it, release it or reject it.
5. Put it away to a directed location and find it again.
6. See accurate available stock by SKU, location, LPN, lot and status.
7. Allocate FEFO, release a wave, pick, short-pick, pack, stage and ship.
8. Receive a return, inspect it and restock or scrap it.
9. Count a location, investigate a variance and post an approved adjustment.
10. Prove who did what, when, from which device, and why.
11. See on-time shipment, dock-to-stock, picking accuracy and inventory accuracy with standard formulas.
12. Connect an ERP/OMS by API or CSV without silent data loss.

If any step is missing, the MVP is not coherent. If a feature does not serve one of these steps, it is a candidate for Phase 2/3.

### 1.2 Principles

| Principle | Implication |
|---|---|
| **Depth over breadth** | 34 modules at production depth beat 40 at demo depth |
| **Manual-first, scan-verified** | No automation, voice or robotics; scanners and directed work are the differentiators |
| **One golden path, real exceptions** | Short pick, stock-not-found, damage, over-receipt and cancellation are MVP, not P2 |
| **Integrity is non-negotiable** | Immutable ledger, idempotency, no negative stock, audit — even if it slows delivery |
| **Configurable, not custom** | A small explicit rule set; no per-customer forks |
| **Prove it with one site** | Multi-site is modelled, but the MVP acceptance is one site live end-to-end |
| **No unvalidated scope** | 3PL billing, automation, AI, native apps and full EDI are explicitly out |

---

## 2. MVP at a glance

| Dimension | MVP |
|---|---|
| Modules included | 34 of 40 (see §3) |
| Deferred modules | M07 UoM/Packaging (P2), M19 Physical Inventory (P2), M26 Cross-Docking (P2), M29 Labour Management (P2), M36 Carrier/Manifest (P2), M38 VAS/Kitting (P3) |
| Warehouses | Multi-warehouse modelled; acceptance on 1 live site |
| Users | Up to 100 named, 40 concurrent |
| Inventory identity | SKU + location + LPN + lot + serial + status |
| Order/PO entry | Native lightweight + CSV/REST import |
| Mobile | Responsive PWA + keyboard-wedge scanner |
| Offline | None; manual fallback and safe retry |
| Automation | None; integration seams only |
| Valuation | None; quantities only |
| 3PL | Not served; owner dimension reserved |
| AI | None; no AI claims |

---

## 3. Module boundary and depth

### 3.1 Included in MVP (34)

| Module | MVP depth | Explicitly deferred within the module |
|---|---|---|
| M01 Dashboard | Role home, inbound/outbound boards, exception queue, KPI tiles, drill-through | Configurable layouts, forecasting |
| M02 Notifications | In-app, email, webhook; severity; acknowledgement | SMS/Teams, on-call rota, digests beyond daily |
| M03 Company & Sites | Company, multi-site, calendar, numbering, per-site policy | Carrier-specific cut-offs, complex shift patterns |
| M04 Locations & Capacity | Zones, types, locations, one capacity dimension, constraints, labels | Weight/volume capacity, 3D visualisation |
| M05 Item Master | Core attributes, control flags, GTINs, storage policy, lifecycle | Substitutions, kit BOM, rich custom attributes |
| M06 Barcode & Labels | Scan resolution, Code128/EAN/UPC/QR, GS1 parsing, fixed templates, PDF print | Drag-and-drop designer, ZPL direct, Data Matrix, SSCC generation |
| M08 Users & Roles | Users, roles, permissions, warehouse scope, MFA for admins, SoD | SSO/SAML, granular field permissions, access-review workflow |
| M09 Audit | Immutable events, entity timeline, search, export | Legal hold, long-term archive UI |
| M10 Configuration | Scoped settings, rule config, validation, version history | Dry-run simulation, full rollback, config promotion |
| M11 Inventory Ledger | Stock records, immutable ledger, availability, reconciliation, ageing | Scheduled snapshots, advanced reservation |
| M12 LPN | Create, contents, move, split, merge, empty, label | Deep nesting, bulk operations, container pool |
| M13 Lot | Capture, uniqueness, allocation restriction, hold, history | Custom lot attributes, supplier lot merge |
| M14 Serial | Capture, uniqueness, pick/ship, lookup, hold | Bulk import, partial serialisation |
| M15 Expiry & FEFO | Capture, shelf-life policy, FEFO, expiry job, near-expiry report, disposal | Customer-specific shelf life, date-time precision |
| M16 Holds | Status, scope, reasons, release, quarantine move, recall impact | Multi-level approval, automated recall workflow |
| M17 Adjustments | Document, reasons, thresholds, approval, posting, reversal | Bulk import, photo evidence, value thresholds |
| M18 Cycle Counting | Plans, ABC/manual, blind count, triggers, tolerance, recount, posting | Opportunistic counting, auto-ABC |
| M20 Traceability | Upstream/downstream lot & serial trace, recall report, export | Genealogy for manufacturing, where-used |
| M21 Supplier & PO | Supplier master, PO lifecycle, tolerance, partial receipt, import, performance | Supplier portal, approval workflow, blanket POs |
| M22 ASN & Schedule | Manual ASN, appointment, check-in, schedule view, dock master | Carrier self-service, capacity optimisation |
| M23 Receiving | Scan receipt, blind receipt, over/under, damage, LPN, QC/putaway routing, resumable | Photos, EDI 856, multi-ASN complex matching |
| M24 QC | Tasks, checklist plans, results, disposition, NCR, release authority | AQL sampling, document management, rework orders |
| M25 Putaway | Task generation, strategy, candidate ranking, scan confirm, override, no-location handling | Multi-LPN trip optimisation, putaway clustering |
| M27 Transfers | Intra-warehouse move, inter-warehouse transfer, in-transit, reasons | Approval thresholds, bulk zone moves, transfer planning |
| M28 Replenishment | Min/max, manual, urgent request, task, capacity | Demand-based, wave-driven, optimisation |
| M30 Customers & Orders | Customer/ship-to, order lifecycle, holds, partial/backorder, import, cancellation | Multi-warehouse split, pricing/tax, order sourcing |
| M31 Allocation | FIFO/FEFO/LIFO/nearest, lot restriction, partial, deallocation, workbench | Substitution engine, soft reservation, multi-node sourcing |
| M32 Waves | Manual/simple rule waves, release, task generation, assignment, monitor, close | Wave templates, auto-balancing, continuous streaming |
| M33 Picking | Discrete, batch, zone; scan validation; short pick; not-found; replenishment request | Cluster, put-wall, voice, pick-path optimisation |
| M34 Packing | Pack station, verification, cartons, documents, labels, partial pack | Cartonisation, scale integration, hazmat rules |
| M35 Shipping | Staging, load, completeness, ship confirm, documents, partial, KPI timestamps | Load planning/sequencing, proof-of-delivery capture |
| M37 Returns | RMA, authorise, receive, inspect, grade, disposition, serial match, metrics | Customer portal, exchanges, advanced grading, RTV workflow |
| M39 Reporting | Operational/inventory/service/quality reports, KPI register, filters, drill-through, async export | Scheduling, custom report builder, BI connector |
| M40 Integration | REST API, external IDs, idempotency, webhooks, CSV import/export, health, message log | EDI, SSO, middleware connectors, event streaming |

### 3.2 Deferred modules (6)

| Module | Phase | Why deferred | Entry trigger |
|---|---|---|---|
| M07 UoM & Packaging | P2 | MVP uses one base UoM; adding pack conversion is a cross-cutting change | First design partner receives pallets and picks eaches (OD-06) |
| M19 Physical Inventory | P2 | Cycle counting covers accuracy; full freeze is periodic, not launch-critical | Year-end/audit requirement or opening-balance migration |
| M26 Cross-Docking | P2 | Valuable but not required for a coherent cycle; adds matching complexity | Customer with high-velocity flow-through |
| M29 Labour Management | P2 | Basic productivity metrics come free from task timestamps; standards need time studies | Customer asks for labour costing/standards |
| M36 Carrier/Manifest | P2 | MVP captures carrier/label data manually; API label generation needs carrier partnerships | Parcel volume or customer requirement |
| M38 VAS/Kitting | P3 | Separate transformation domain; not core warehousing for target segment | Customer with kitting/bundling revenue |

### 3.3 Deliberately excluded (not modules)

| Capability | Why excluded | Revisit |
|---|---|---|
| 3PL multi-client billing and client portal | Separate product/buyer; rate-card complexity | Phase 3 (PD-15) |
| Yard management, dock optimisation | Adjacent; simple dock master suffices | Phase 3 |
| Voice picking, pick-to-light | Hardware and UX complexity | Phase 3 |
| Automation/WES/WCS/AMR | Equipment partnerships, real-time control | Phase 3 via partner (OD-13) |
| Slotting optimisation | Requires stable data and volume | Phase 3 |
| AI agents/assistants | Trust, data and cost prerequisites | Phase 3 (OD-19) |
| Full EDI suite | Cost; API/CSV covers MVP | Phase 2 |
| Financial valuation, tax, GL | ERP responsibility | Never (integrate) |
| Native iOS/Android apps | PWA sufficient for MVP | Evaluate post-pilot |
| Multi-language UI | English assumed; strings externalised | When a non-English customer signs |
| Multi-currency/FX | ERP responsibility | Never (integrate) |

---

## 4. Golden workflows the MVP must pass

These are the acceptance scenarios for the release. Each must pass with real data, on real hardware, with the documented exceptions.

### G1 — Inbound to available stock

PO → ASN/appointment → check-in → scan receipt → lot/expiry/serial capture → damage/discrepancy → QC → putaway → available stock visible by location.

**Must include:** over-receipt block, unknown item quarantine, QC fail, no-valid-location, label reprint.
**Pass condition:** a receiver who has never used the system completes a 3-line receipt with lot/expiry in under 10 minutes after one demonstration, and the stock is findable and correct.

### G2 — Order to shipped

Order import → allocation FEFO → wave → pick → short pick → reallocate → pack → stage → load → ship → event to ERP.

**Must include:** insufficient stock/backorder, wrong item scan block, stock-not-found, missing item at pack, duplicate ship confirmation.
**Pass condition:** 20 mixed orders (pallet/case/parcel) ship with 100% scan verification, correct labels, correct stock decrement and a shipment event per order.

### G3 — Return to disposition

RMA → authorise → receive → inspect/grade → restock/scrap/quarantine → event.

**Must include:** no-RMA return, over-return, serial mismatch, damaged return.
**Pass condition:** returned stock never becomes available before inspection; every disposition is traceable and auditable.

### G4 — Count to correction

Trigger/schedule → blind count → variance → recount → approval → posting → updated accuracy.

**Must include:** variance within tolerance (auto), above tolerance (recount + approval), unexpected stock, counter ≠ approver.
**Pass condition:** a deliberate 3-unit discrepancy is detected, investigated and corrected with a complete audit trail.

### G5 — Hold and recall

Apply hold → deallocate → quarantine move → trace → release/scrap.

**Must include:** hold on allocated stock, recall impact listing on-hand + shipped, release authority.
**Pass condition:** a lot recall produces the full on-hand and customer shipment list in under 5 minutes.

### G6 — Platform and audit

User/role setup → warehouse scope → configuration change → integration import → audit review → KPI reconciliation.

**Must include:** denied cross-warehouse access, duplicate import, failed webhook, configuration audit.
**Pass condition:** an auditor can reconstruct any of G1–G5 from the UI without database access.

---

## 5. Release slices

Delivery is sliced so each slice is demonstrable and testable. Slices are sequenced by dependency, not by module number.

### Slice 0 — Foundation (no stock yet)

**Modules:** M03, M04, M05, M06 (labels/scan resolution), M08, M09, M10, M40 (API skeleton/CSV).
**Deliverables:** company/warehouse setup, locations + labels, item/supplier/customer import, users/roles, audit, configuration, health check.
**Exit gate:** create a warehouse with 500 locations and 2,000 items via import; permissions and audit verified; labels scan.

### Slice 1 — Inbound and inventory truth

**Modules:** M11, M12, M13, M14, M15, M16, M21, M22, M23, M24, M25, M17 (basic), M20 (basic).
**Deliverables:** PO/ASN, receipt with lot/serial/expiry, QC, putaway, holds, adjustments, trace.
**Exit gate:** G1 and G5 pass; ledger reconciles; no negative stock.

### Slice 2 — Outbound execution

**Modules:** M30, M31, M32, M33, M34, M35, M28.
**Deliverables:** order import/entry, allocation, waves, picking with exceptions, packing, staging, shipping, replenishment.
**Exit gate:** G2 passes for 20 mixed orders; short pick and stock-not-found handled; shipment events emitted.

### Slice 3 — Reverse, counting, reporting

**Modules:** M37, M18, M39, M02, M01.
**Deliverables:** returns, cycle count, reports/KPIs, notifications, dashboard.
**Exit gate:** G3, G4 and G6 pass; dashboard reconciles to reports.

### Slice 4 — Hardening and pilot

**Modules:** all MVP; performance, security, DR, usability, documentation.
**Deliverables:** load test at R1 and 3×, pen test, restore drill, pilot onboarding, manual fallback procedure, training.
**Exit gate:** §9 go-live checklist complete; pilot sign-off.

**Sequencing note.** M40 is used from Slice 0 for import, but full webhook/API surface completes by Slice 2. M01/M02/M39 are last because they depend on operational data, but their data requirements (timestamps, events) must be designed in Slice 1.

---

## 6. What "done" means

### 6.1 Feature-level definition of done

A feature is done only when:

- [ ] It satisfies every acceptance criterion in `features/03-functional-catalog.md` for its module, at the stated MVP depth.
- [ ] It enforces its business rules server-side, not only in the UI.
- [ ] It writes the required audit/ledger entries atomically.
- [ ] It is idempotent where the workflow can retry.
- [ ] It handles the documented exceptions with a clear user message and no corrupt state.
- [ ] It respects RBAC and warehouse scope.
- [ ] It has automated tests for happy path, rules and exceptions.
- [ ] It meets the relevant NFR targets (performance, security, accessibility).
- [ ] It is usable on the target device (scanner/tablet/desktop) at the required speed.
- [ ] It is documented for users and support.
- [ ] It has been demonstrated against a golden workflow.

### 6.2 MVP release definition of done

- [ ] G1–G6 pass with production-like data.
- [ ] 34 MVP modules meet feature-level DoD.
- [ ] Ledger reconciliation clean for 14 consecutive days in staging/pilot.
- [ ] No open severity-1 or severity-2 defects.
- [ ] Load test at R1 and 3× peak meets NFR-PF targets.
- [ ] External penetration test complete; critical/high findings remediated.
- [ ] Backup restore and DR drill successful; RTO/RPO measured.
- [ ] RBAC/tenant isolation tests pass.
- [ ] Barcode/label compatibility verified on at least two scanner and two printer models.
- [ ] Manual fallback procedure documented and exercised.
- [ ] Training material and in-app guidance complete for all operational roles.
- [ ] Data import validated with the pilot's real master data.
- [ ] Support runbook, escalation and monitoring in place.
- [ ] Pilot customer signs operational acceptance.

---

## 7. Success metrics

### 7.1 Product success (is the MVP good enough?)

| Metric | Target | Measurement |
|---|---|---|
| Golden workflows pass | 6/6 | Acceptance test |
| Scan-to-confirm p95 | ≤ 300 ms server / ≤ 1 s end-to-end | APM + device test |
| Double-posting incidents | 0 in pilot | Ledger reconciliation |
| Negative-stock incidents | 0 | Constraint tests |
| Inventory accuracy after 30 days | ≥ 99% by location | Cycle count results |
| Picking accuracy | ≥ 99.5% | Pick vs pack discrepancies |
| Short-pick rate | Baseline measured, then reduce | Exception report |
| Dock-to-stock | Baseline measured, then reduce | Timestamps |
| On-time shipment | Baseline measured, then improve | Timestamps |
| Task completion without support | ≥ 90% of pilot tasks | Observation/support tickets |
| Training time to core task | ≤ 2 hours | Pilot observation |

Targets marked "baseline" are deliberately not fixed before the pilot; inventing a target without the customer's starting point would be arbitrary.

### 7.2 Commercial/validation success (should we continue?)

| Question | Evidence |
|---|---|
| Will a real customer pay? | Signed pilot/contract |
| Is the segment right? | Fit between promised and used modules |
| Is UoM sufficient? | Zero blocking workarounds in pilot (OD-06) |
| Is usability acceptable? | Staff voluntarily use it; no shadow spreadsheets |
| Is integration credible? | ERP/OMS sync with zero silent failures for 30 days |
| Is TCO credible? | Time-to-first-transaction ≤ 10 working days (A-10) |

---

## 8. Post-MVP roadmap and triggers

| Phase | Scope | Trigger to start |
|---|---|---|
| **P2** | UoM/pack conversion, physical inventory, cross-docking, labour standards, carrier API/labels, EDI, SSO, scheduled reports, substitutions, advanced QC/AQL, multi-LPN putaway, zone/bulk moves | Pilot stable; ≥ 3 paying customers or one contract requiring it |
| **P3** | 3PL ownership + billing + portal, VAS/kitting, yard/dock, slotting, voice, automation/WES, AI assistance, digital twin, multi-language | Segment validation, partnership, or enterprise demand |
| **Never (integrate)** | Financial valuation, tax, GL, payroll, full OMS/TMS | — |

**Phase gate rule.** No P2 work starts until MVP metrics are met and the PO approves the next phase in `decisions/07-assumptions-and-decisions.md`. This prevents the common failure of widening scope before the core is trustworthy.

---

## 9. Go-live readiness checklist

### Data

- [ ] Items, barcodes, dimensions and control flags loaded and validated.
- [ ] Locations created, labelled and physically verified.
- [ ] Suppliers, customers and ship-to addresses loaded.
- [ ] Opening stock counted and reconciled (or a cutover plan agreed).
- [ ] Users, roles and warehouse scopes configured.
- [ ] Numbering, calendars, cut-offs and rules configured.

### Process

- [ ] G1–G6 rehearsed with the customer's own data.
- [ ] Exception playbook agreed (short pick, damage, missing stock, no location, cancellation).
- [ ] Manual fallback procedure printed and staff briefed.
- [ ] Carrier/label/printer setup tested.
- [ ] Returns policy configured (window, restock rules).
- [ ] Count programme scheduled.

### System

- [ ] Production environment provisioned and monitored.
- [ ] Backups and restore tested.
- [ ] Security review and pen-test remediation complete.
- [ ] Integration endpoints live; health dashboard monitored.
- [ ] Performance verified at expected peak.
- [ ] Support contacts, severity definitions and escalation agreed.

### People

- [ ] Role-based training delivered.
- [ ] Super-users identified per shift.
- [ ] Go-live command centre and hypercare plan agreed.
- [ ] Success metrics baseline captured.

---

## 10. MVP-specific risks and controls

| Risk | Control in MVP |
|---|---|
| UoM too limited (R-01) | Resolve OD-06 before build; design conversion seam; pilot data audit |
| Poor master data (R-02) | Import validation, duplicate detection, paid cleanup option |
| Scope creep (R-03) | Frozen module list; change control; phase gates |
| Inventory corruption (R-04) | Immutable ledger, reconciliation, concurrency tests, no direct edits |
| Connectivity (R-05) | Site survey, manual fallback, idempotent retry |
| Usability rejection (R-07) | Co-design, usability tests, ≤ 2 h training target |
| Integration silence (R-09) | Health dashboard, dead-letter, alerts, replay |
| Over-configuration (R-20) | Small rule set, defaults, rule trace, validation |

---

## 11. Change control

Any addition to the MVP after this freeze requires:

1. A written change request referencing the module/feature ID.
2. An assessment of impact on the golden workflows, NFRs, schedule and risk.
3. PO approval recorded in `decisions/07-assumptions-and-decisions.md`.
4. An explicit trade-off: what is removed or deferred to keep the release coherent.

Additions that do not pass the coherence test in §1.1 are rejected by default, regardless of customer enthusiasm.
