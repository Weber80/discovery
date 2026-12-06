# 07 — Assumptions, Open Decisions and Risks

| Field | Value |
|---|---|
| Document | Assumptions, decisions and risk register |
| Version | 1.0 |
| Date | 2026-12-06 |
| Owner | Product Owner (approval authority) |
| Status | **Draft — no product decision below is approved unless explicitly marked Approved** |
| Related | `../00-project-context.md` §4, `../08-mvp-definition.md`, `../PRD.md` |

> **Governance rule.** This document is the single place where unresolved choices live. A downstream agent must not silently resolve an open decision (OD) by implementing a preferred option. Each OD has a recommendation, but the recommendation is **not** a decision until the Product Owner marks it Approved. Decisions marked *Provisional* are working defaults used to keep the discovery package coherent; they must be confirmed before architecture or build commitments.

---

## 1. Status definitions

| Status | Meaning |
|---|---|
| **Approved** | Product Owner has explicitly accepted; binding on downstream work |
| **Provisional** | Working default used in this package; requires PO confirmation |
| **Proposed** | Recommendation awaiting PO decision |
| **Deferred** | Consciously postponed; not in MVP; revisit at stated trigger |
| **Rejected** | Considered and declined; reason recorded |
| **Superseded** | Replaced by a later decision; original retained for history |

---

## 2. Product decisions requiring approval

These are the canonical decisions referenced throughout the package. All are **Provisional** unless marked otherwise.

### PD-01 — Primary customer segment

| Field | Detail |
|---|---|
| Decision | Serve mid-market B2B distributors and wholesalers first, with omnichannel retailers as a secondary segment |
| Options | (a) SMB e-commerce fulfilment; (b) mid-market B2B distribution; (c) 3PL; (d) enterprise |
| Recommendation | (b) mid-market B2B distribution, mixed order profiles |
| Rationale | Largest underserved gap between ERP inventory modules and tier-1 WMS; needs depth without 3PL billing or automation; aligns with research §4.3 and competitor gap analysis §4.3 |
| Consequences | MVP optimises pallet/case plus parcel; 3PL billing, client portal, automation and deep retail routing deferred |
| Status | **Provisional** — PO approval required |
| Owner | PO |

### PD-02 — Deployment and tenancy

| Field | Detail |
|---|---|
| Decision | Build a single codebase deployable as single-tenant or logically isolated multi-tenant SaaS; self-host capable |
| Options | (a) single-tenant only; (b) multi-tenant SaaS only; (c) both from one codebase |
| Recommendation | (c), with tenant isolation as a first-class data rule and a shared-schema `tenant_id` or schema-per-tenant decision deferred to architecture |
| Rationale | Preserves SaaS economics and enterprise/self-host options; avoids a rewrite if the first customer demands isolation |
| Consequences | Every table, query, API, export and report must be tenant-aware from day one; architecture must prove isolation |
| Status | **Provisional** — PO approval required (see OD-02) |
| Owner | PO + architecture |

### PD-03 — Company and client model

| Field | Detail |
|---|---|
| Decision | One operating company per tenant in MVP; multi-client ownership dimension reserved in the data model, with 3PL functionality in Phase 3 |
| Options | (a) single company only, no 3PL ever; (b) single company MVP with ownership dimension designed now; (c) full multi-client + billing in MVP |
| Recommendation | (b): one company in MVP, but include an `owner/client` dimension in the inventory model as a nullable field with no UI/billing in MVP |
| Rationale | Adding an ownership dimension later is a data migration; exposing 3PL billing now is a product distraction |
| Consequences | Extra discipline in schema and queries; no client portal/billing until Phase 3 |
| Status | **Provisional** — PO approval required |
| Owner | PO + architecture |

### PD-04 — Warehouse model

| Field | Detail |
|---|---|
| Decision | Multi-warehouse from day one (reference: 3 sites; design envelope 10), single stock ledger per company |
| Options | (a) single warehouse only; (b) multi-warehouse |
| Recommendation | (b) |
| Rationale | Cheap to model early, expensive to retrofit; mid-market customers commonly hold overflow or satellite sites; competitor parity |
| Consequences | Every document, user scope, report and rule is warehouse-aware; inter-warehouse transfer required |
| Status | **Provisional** — PO approval required |

### PD-05 — Order sources

| Field | Detail |
|---|---|
| Decision | Native lightweight sales orders plus CSV/REST import; ERP/OMS integration later |
| Options | (a) integration-only (no native orders); (b) native orders + import; (c) full OMS |
| Recommendation | (b) |
| Rationale | A customer without an ERP must be able to run end-to-end on day one; import covers those with systems; full OMS is out of scope |
| Consequences | Order-entry UI and validation must be built and maintained; risk of scope creep into pricing/tax (explicitly excluded) |
| Status | **Provisional** — PO approval required |

### PD-06 — Purchase sources

| Field | Detail |
|---|---|
| Decision | Native lightweight purchase orders plus CSV/REST import |
| Options | As PD-05 |
| Recommendation | (b) |
| Rationale | Same as PD-05; receiving must have something to receive against |
| Consequences | PO maintenance UI; no procurement approval workflow, budgeting or supplier portal in MVP |
| Status | **Provisional** — PO approval required |

### PD-07 — Inventory identity

| Field | Detail |
|---|---|
| Decision | Inventory identity = SKU + location + LPN + lot (optional) + serial (optional) + status (+ owner in Phase 3) |
| Options | (a) SKU + location only; (b) add LPN; (c) add lot/serial/status |
| Recommendation | (c) |
| Rationale | This is the minimum model that supports traceability, FEFO, handling units and accurate picking; competitor parity |
| Consequences | Higher data-capture discipline; stronger product; schema complexity |
| Status | **Provisional** — PO approval required |

### PD-08 — Costing and valuation

| Field | Detail |
|---|---|
| Decision | WMS does not own financial valuation or costing in MVP; quantities only; ERP/accounting remains the book of record |
| Options | (a) include valuation; (b) quantities only, integrate |
| Recommendation | (b) |
| Rationale | Valuation, COGS, tax and GL are ERP responsibilities; including them expands scope and audit liability |
| Consequences | Some SMB customers without an ERP lack stock value; provide quantity-based ageing/disposal reporting; revisit a light cost field in Phase 2 if validated |
| Status | **Provisional** — PO approval required |
| Owner | PO + finance |

### PD-09 — Automation

| Field | Detail |
|---|---|
| Decision | Manual operations only in MVP; no conveyor, AS/RS, AMR, voice or pick-to-light integration |
| Options | (a) integrate automation now; (b) manual-only, design integration seams |
| Recommendation | (b) |
| Rationale | Automation requires equipment partnerships, real-time control and a different buyer; not mid-market MVP |
| Consequences | WES/WCS interfaces deferred; event/task model must not preclude them |
| Status | **Provisional** — PO approval required |

### PD-10 — Mobile approach

| Field | Detail |
|---|---|
| Decision | Responsive web app / PWA with keyboard-wedge scanner support; no native iOS/Android app in MVP |
| Options | (a) native apps; (b) PWA/responsive; (c) both |
| Recommendation | (b) |
| Rationale | Rugged devices mostly run browsers and keyboard-wedge scanners; native doubles cost; PWA covers MVP needs |
| Consequences | Camera scanning and offline capabilities limited by browser; native may be required later for specific hardware |
| Status | **Provisional** — PO approval required (see OD-15) |

### PD-11 — Barcode standards

| Field | Detail |
|---|---|
| Decision | Decode Code 128, GS1-128, EAN-13/UPC-A, ITF-14, QR; parse GS1 Application Identifiers; Data Matrix P2 |
| Options | (a) internal Code 128 only; (b) multi-symbology + GS1 parsing |
| Recommendation | (b) |
| Rationale | Supplier and customer labels are increasingly GS1; manual lot/expiry entry is an error source |
| Consequences | Parsing/validation complexity; test vectors required; not all suppliers are GS1-compliant, so manual fallback remains |
| Status | **Provisional** — PO approval required |

### PD-12 — Offline behaviour

| Field | Detail |
|---|---|
| Decision | No offline transaction mode in MVP; graceful degradation, local drafts and safe retry only |
| Options | (a) full offline sync; (b) online-only with resilience; (c) limited offline for receiving/picking |
| Recommendation | (b) |
| Rationale | Offline conflict resolution is a large, high-risk feature; warehouse Wi-Fi is usually adequate with rugged devices; manual fallback covers outages |
| Consequences | Network outage stops transactions; documented manual procedure required; revisit if pilot sites prove connectivity gaps |
| Status | **Provisional** — PO approval required (see OD-07) |

### PD-13 — Units of measure

| Field | Detail |
|---|---|
| Decision | One base UoM per SKU in MVP; pack-size conversion in Phase 2 |
| Options | (a) full multi-UoM now; (b) base UoM only; (c) base + receive/pick pack conversions |
| Recommendation | (b) MVP, (c) Phase 2 |
| Rationale | Full UoM is a common source of complexity and bugs; many mid-market customers can operate with one stocking unit initially |
| Consequences | Customers receiving pallets but picking eaches cannot use the product without workarounds — this may disqualify some prospects. Validate urgently (OD-06) |
| Status | **Provisional** — PO approval required; **high commercial risk if wrong** |

### PD-14 — Localisation

| Field | Detail |
|---|---|
| Decision | English UI; metric/imperial configurable; single display currency; single time zone per warehouse |
| Options | (a) English-only; (b) multi-language from day one; (c) English + externalised strings |
| Recommendation | (c): English-only UI, all strings externalised, no translation work in MVP |
| Rationale | First customers assumed English-operating; full i18n is expensive and unvalidated |
| Consequences | Non-English prospects deferred; RTL and pluralisation not addressed |
| Status | **Provisional** — PO approval required |

### PD-15 — 3PL billing

| Field | Detail |
|---|---|
| Decision | 3PL multi-client billing is not in MVP; target Phase 3 |
| Options | (a) MVP; (b) Phase 2; (c) Phase 3/never |
| Recommendation | (c) Phase 3, with ownership dimension modelled early (PD-03) |
| Rationale | Rate cards, storage/handling/VAS billing, client portal and dispute handling are a separate product; different buyer and sales motion |
| Consequences | 3PL prospects cannot be served until Phase 3; partnership/integration may be preferable |
| Status | **Provisional** — PO approval required |

### PD-16 — Labour management

| Field | Detail |
|---|---|
| Decision | Basic productivity metrics in MVP dashboards; engineered standards, planning and gamification Phase 2/3 |
| Options | (a) full LMS in MVP; (b) basic metrics only; (c) none |
| Recommendation | (b) |
| Rationale | Task timestamps are a by-product of scanning; engineered standards require time studies and change management |
| Consequences | Productivity reporting is directional, not payroll-grade; no labour costing in MVP |
| Status | **Provisional** — PO approval required |

---

## 3. Open decisions

Each OD requires an explicit PO decision. Until then, the recommendation is **not** binding.

### OD-01 — Who is the first design partner?

| Field | Detail |
|---|---|
| Question | Which real customer/warehouse will validate the MVP? |
| Options | (a) internal/pilot warehouse; (b) friendly mid-market distributor; (c) 3PL; (d) e-commerce fulfilment |
| Recommendation | (b) a mid-market distributor with 1–3 sites, lot/expiry relevance and mixed pallet/case/parcel orders |
| Why it matters | Every "MVP" judgement (depth, UoM, QC, integrations) depends on the actual operation |
| If unresolved | Build for an imagined customer; high risk of unusable MVP |
| Decision needed by | Before architecture sign-off |
| Consequence of recommendation | Some vertical depth deferred; pilot contract and data access required |

### OD-02 — Tenancy implementation

| Field | Detail |
|---|---|
| Question | Shared schema with `tenant_id`, schema-per-tenant, or database-per-tenant? |
| Options | (a) shared schema + tenant_id; (b) schema per tenant; (c) database per tenant |
| Recommendation | Defer to architecture, but require provable isolation tests; shared schema is likely for MVP economics |
| Why it matters | Isolation bugs are existential; migration/ops complexity differs |
| If unresolved | Architecture cannot start safely |
| Decision needed by | Architecture phase |
| Consequence | Shared schema needs rigorous query scoping and tests; per-tenant DB increases ops cost |

### OD-03 — Is 3PL a target market or an adjacent option?

| Field | Detail |
|---|---|
| Question | Should the product pursue 3PL at all, and when? |
| Options | (a) never; (b) Phase 3 with ownership dimension now; (c) Phase 2 |
| Recommendation | (b) |
| Why it matters | Determines whether client/owner dimension enters the MVP data model |
| If unresolved | Risk of a painful migration or building unused complexity |
| Decision needed by | Before database design |
| Consequence | Nullable owner dimension now; billing/portal later |

### OD-04 — Native orders/POs vs integration-only

| Field | Detail |
|---|---|
| Question | Does the MVP include native order and PO entry, or only import/API? |
| Options | (a) native + import; (b) import/API only; (c) native only |
| Recommendation | (a), lightweight |
| Why it matters | Scope, UX surface and target customer (ERP-less vs ERP-connected) |
| If unresolved | PRD cannot define the outbound/inbound entry experience |
| Decision needed by | PRD sign-off |
| Consequence | Native UI adds build and maintenance; import-only excludes small customers |

### OD-05 — Which KPIs appear by default, for which role?

| Field | Detail |
|---|---|
| Question | Confirm default dashboard composition and targets |
| Options | (a) WERC-aligned set (on-time shipment, dock-to-stock, picking accuracy, inventory accuracy, lines/hour, backorders); (b) lean set; (c) fully configurable |
| Recommendation | (a) with configurable targets and a lean default for supervisors |
| Why it matters | Dashboard focus and data capture requirements |
| If unresolved | Dashboard becomes a vanity wall; missing timestamps discovered late |
| Decision needed by | Before UI design |
| Consequence | Timestamp capture must be built into workflows from day one |

### OD-06 — Units of measure in MVP (highest commercial risk)

| Field | Detail |
|---|---|
| Question | Can the first customers operate with a single base UoM, or is pack conversion mandatory at launch? |
| Options | (a) single UoM MVP; (b) receive/pick pack conversion in MVP; (c) full UoM |
| Recommendation | Validate with design partner; if they receive pallets and pick eaches, promote (b) into MVP |
| Why it matters | A WMS that cannot receive a pallet and pick a unit may be unusable for the target segment |
| If unresolved | MVP may fail the first customer's basic workflow |
| Decision needed by | Immediately after design-partner selection |
| Consequence | Adding pack conversion late touches receiving, picking, counting and reporting |

### OD-07 — Offline capability

| Field | Detail |
|---|---|
| Question | Is online-only acceptable for the first sites? |
| Options | (a) online-only + manual fallback; (b) limited offline receiving/picking; (c) full offline |
| Recommendation | (a) for MVP; measure connectivity at pilot |
| Why it matters | Warehouse Wi-Fi gaps could make the product unusable at the dock |
| If unresolved | Pilot may fail on connectivity, not features |
| Decision needed by | Before pilot |
| Consequence | Manual fallback procedure and reconciliation tooling required |

### OD-08 — Lot/serial/expiry defaults

| Field | Detail |
|---|---|
| Question | Which control flags are mandatory by default, and can customers opt out? |
| Options | (a) all optional per SKU; (b) lot/expiry on by default for food/pharma-like categories; (c) all mandatory |
| Recommendation | (a) per SKU with guided defaults by category |
| Why it matters | Data-capture burden vs traceability value |
| If unresolved | Customers either capture too much or cannot trace |
| Decision needed by | Before functional design freeze |
| Consequence | Onboarding templates and validation rules |

### OD-09 — QC depth

| Field | Detail |
|---|---|
| Question | Checklist-only inspection or statistical sampling (AQL)? |
| Options | (a) checklist; (b) checklist + AQL; (c) full quality module |
| Recommendation | (a) MVP, (b) Phase 2 |
| Why it matters | Regulated customers may require sampling |
| If unresolved | Some verticals excluded from MVP |
| Decision needed by | Phase 2 planning |
| Consequence | Inspection UI and data model extensible |

### OD-10 — Commercial model and pricing

| Field | Detail |
|---|---|
| Question | Per site, per user, per transaction, or platform fee? |
| Options | (a) per site + user bands; (b) per user; (c) transaction-based; (d) open-core |
| Recommendation | Not a discovery decision; record as out-of-scope but note TCO is a top buying obstacle |
| Why it matters | Pricing shapes target segment and feature gating |
| If unresolved | Go-to-market cannot start, but product discovery can proceed |
| Decision needed by | Before commercial launch |
| Consequence | Feature packaging may need to change |

### OD-11 — Brand and product name

| Field | Detail |
|---|---|
| Question | Is "Meridian WMS" the final name? |
| Options | (a) keep; (b) rename before external materials |
| Recommendation | Working name only; validate trademark |
| Why it matters | Avoid rebranding cost |
| Decision needed by | Before external launch |
| Consequence | Documentation search/replace; low technical impact |

### OD-12 — Barcode hardware and printer standards

| Field | Detail |
|---|---|
| Question | Which scanner/printer models must be certified for MVP? |
| Options | (a) generic keyboard-wedge + PDF printing; (b) certify 2 scanner + 2 printer models; (c) broad hardware matrix |
| Recommendation | (b) with a documented compatibility list |
| Why it matters | "Works with our hardware" is a common pilot blocker |
| If unresolved | Customer blames software for hardware mismatch |
| Decision needed by | Pilot preparation |
| Consequence | Test lab and support matrix |

### OD-13 — Automation/WES timing

| Field | Detail |
|---|---|
| Question | Will the product ever integrate automation, and when? |
| Options | (a) never; (b) Phase 3 via partner; (c) build WES |
| Recommendation | (b) via partner/API; do not build WES |
| Why it matters | Influences event model and integration design |
| If unresolved | No immediate impact if seams are kept |
| Decision needed by | Phase 3 |
| Consequence | Event-driven task model and stable APIs |

### OD-14 — Retention periods

| Field | Detail |
|---|---|
| Question | Confirm operational and audit retention |
| Options | (a) 3 years operational / 7 years audit; (b) 7/7; (c) customer-configurable |
| Recommendation | (a), configurable upward |
| Why it matters | Storage cost, privacy, audit obligations |
| If unresolved | Backup and archival design uncertain |
| Decision needed by | Architecture |
| Consequence | Partitioning/archival plan |

### OD-15 — PWA vs native app

| Field | Detail |
|---|---|
| Question | Confirm no native app in MVP |
| Options | (a) PWA only; (b) PWA + native later; (c) native now |
| Recommendation | (a) now, (b) evaluate after pilot |
| Why it matters | Cost and hardware access (camera, Bluetooth scanners) |
| If unresolved | Mobile UX design uncertain |
| Decision needed by | Before UI design |
| Consequence | Some Bluetooth scanner integrations may be limited |

### OD-16 — NFR target confirmation

| Field | Detail |
|---|---|
| Question | Are 99.9% availability, 1 h RTO and 15 min RPO acceptable for the first customers? |
| Options | (a) accept; (b) tighten; (c) relax for pilot |
| Recommendation | (a) for commercial; document pilot expectations separately |
| Why it matters | Infrastructure cost and architecture |
| If unresolved | Architecture may over- or under-build |
| Decision needed by | Architecture sign-off |
| Consequence | Cost and redundancy choices |

### OD-17 — Build vs buy / partner components

| Field | Detail |
|---|---|
| Question | Build barcode/label, reporting, auth, integration from scratch or use components? |
| Options | (a) build core, use libraries/services for auth, email, PDF, queue; (b) build everything; (c) buy a WMS core |
| Recommendation | (a) for peripheral capabilities; build the inventory/execution core |
| Why it matters | Time-to-market and differentiation |
| If unresolved | Engineering may reinvent commodities |
| Decision needed by | Architecture |
| Consequence | Vendor dependencies and licence costs |

### OD-18 — MVP module freeze

| Field | Detail |
|---|---|
| Question | Approve the exact MVP module list in `08-mvp-definition.md` §3 |
| Options | (a) approve as proposed; (b) add pack UoM (OD-06); (c) add cross-dock/EDI |
| Recommendation | (a), with OD-06 resolved before freeze |
| Why it matters | Scope control |
| If unresolved | Build starts on an unstable scope |
| Decision needed by | Before development |
| Consequence | Schedule and quality |

### OD-19 — AI feature policy

| Field | Detail |
|---|---|
| Question | Is any AI capability allowed in MVP, and under what policy? |
| Options | (a) none; (b) assistive summaries only, no autonomous action; (c) agentic |
| Recommendation | (a) MVP; design data/events for later assistive AI |
| Why it matters | Hype pressure vs trust and cost |
| If unresolved | Risk of scope creep or misleading marketing |
| Decision needed by | Before launch |
| Consequence | No AI claims; event model ready |

### OD-20 — Data ownership and exit terms

| Field | Detail |
|---|---|
| Question | Contractual data ownership, export format and deletion timeline |
| Options | (a) customer owns data; full export on exit; 30-day deletion; (b) vendor retains analytics rights |
| Recommendation | (a) |
| Why it matters | Enterprise/procurement requirement |
| Decision needed by | Before first contract |
| Consequence | Export tooling and deletion process |

---

## 4. Assumptions register

| ID | Assumption | Confidence | If wrong | Validation |
|---|---|---|---|---|
| `A-01` | Target customers run manual warehouses with 20–150 staff and 1–3 sites | Medium | Wrong UX/scale priorities | Design-partner interviews |
| `A-02` | They have an ERP or accounting system, but it lacks location-level execution | Medium | Native finance/valuation needed | Discovery calls |
| `A-03` | Barcode scanning is acceptable and handhelds exist | High | Keyboard/manual UX needed | Site visit |
| `A-04` | Customers will accept online-only with manual fallback | Medium | Offline becomes MVP | Connectivity survey |
| `A-05` | English-only UI is acceptable initially | Medium | i18n becomes blocker | Prospect screening |
| `A-06` | One base UoM per SKU is tolerable for the first customer | **Low** | MVP unusable for pallet/case/each mix | OD-06 urgently |
| `A-07` | Lot/expiry control is valuable even when not legally required | Medium | Over-capture, user rejection | Pilot usage |
| `A-08` | Customers can provide clean master data (SKU, barcode, dimensions) | Low | Onboarding delays, bad scans | Data audit with pilot |
| `A-09` | 3PL is not the first customer | Medium | Data model/billing priorities change | Pipeline review |
| `A-10` | A 10-working-day first-site setup is achievable | Low | TCO/time-to-value positioning fails | Pilot measurement |
| `A-11` | 99.9% availability is sufficient | Medium | SLA breach/customer loss | Contract review |
| `A-12` | Users will accept role-based restrictions and segregation of duties | Medium | Workarounds/shared logins | Change management |
| `A-13` | Standard WERC metrics are acceptable KPI definitions | Medium | Custom KPI demand | Manager interviews |
| `A-14` | Integration is via REST/CSV for MVP, not EDI | Medium | EDI becomes launch blocker | Partner requirements |
| `A-15` | A modular monolith on Laravel 12/MySQL can meet R1/envelope | High | Premature scaling work | Architecture spike/load test |
| `A-16` | Customers value audit/traceability enough to pay for it | Medium | Feature deprioritised | Willingness-to-pay research |
| `A-17` | Manual QC checklist is sufficient versus AQL | Medium | Regulated vertical excluded | OD-09 |
| `A-18` | Single currency display is sufficient | High | Multi-currency needed (ERP boundary) | Prospect screening |
| `A-19` | Printed PDF labels are acceptable initially | Medium | ZPL/direct printing needed earlier | Hardware survey |
| `A-20` | Pilot customer will tolerate P2 gaps (cross-dock, EDI, carrier API) | Medium | MVP scope grows | Contract/expectation setting |

---

## 5. Risk register

Scale: Likelihood (L) and Impact (I) = Low / Medium / High. Score is qualitative.

| ID | Risk | L | I | Mitigation | Contingency | Owner |
|---|---|---|---|---|---|---|
| `R-01` | **MVP unusable because UoM is too limited** | High | High | Resolve OD-06 with design partner before build; design conversion seam | Promote pack conversion into MVP; delay launch | PO |
| `R-02` | **First customer's data is too poor to onboard** | High | High | Data audit, import validation, duplicate detection, guided cleanup | Paid data-cleanup service; phased item rollout | Delivery |
| `R-03` | **Scope creep into 3PL/automation/AI** | High | High | Explicit out-of-scope list; change control; phase gates | Re-baseline; defer launch | PO |
| `R-04` | **Inventory integrity bug destroys trust** | Medium | High | Immutable ledger, reconciliation job, concurrency tests, no direct edits | Freeze, reconcile, compensate; incident process | Engineering |
| `R-05` | **Warehouse connectivity worse than assumed** | Medium | High | Connectivity survey; manual fallback; idempotent retry | Add limited offline mode or edge device | Architecture |
| `R-06` | **Scanner/printer incompatibility at pilot** | Medium | Medium | Hardware compatibility list; test lab | Swap hardware; add driver/print path | Product |
| `R-07` | **Usability rejected by floor staff** | Medium | High | Co-design with pickers/receivers; usability tests; ≤ 2 h training target | Simplify, add guidance, iterate | UX |
| `R-08` | **Performance degrades with real data volumes** | Medium | Medium | Load test at R1 and 3×; pagination; async jobs; query review | Optimise/index; scale DB; defer reports | Engineering |
| `R-09` | **Integration failures invisible** | Medium | High | Health dashboard, dead-letter, alerts, idempotency | Manual reconciliation tooling | Engineering |
| `R-10` | **Security/tenant isolation breach** | Low | High | ASVS L2, isolation tests, pen test, least privilege | Incident response, disclosure, remediation | Security |
| `R-11` | **Implementation takes far longer than 10 days** | High | Medium | Opinionated defaults, templates, import tooling, guided setup | Adjust positioning; services revenue | Delivery |
| `R-12` | **No design partner / no real validation** | Medium | High | Recruit before build; incentives; pilot agreement | Build to documented hypotheses; label assumptions | PO |
| `R-13` | **Odoo/Dynamics/ERP bundling undercuts** | High | Medium | Compete on execution depth, exceptions, scanner UX, audit | Narrow vertical positioning | Commercial |
| `R-14` | **Key-person dependency in a small team** | Medium | High | Documentation, tests, modular boundaries, code review | Contractor backup; reduce scope | PO |
| `R-15` | **Regulatory claims overstated** | Low | High | Explicit no-certification stance; legal review of claims | Correct marketing; add compliance work | PO |
| `R-16` | **Returns/fraud abuse** | Medium | Medium | Serial matching, RMA limits, inspection, audit | Manual review queue | Operations |
| `R-17` | **Expiry job failure causes shipment of expired stock** | Low | High | Job monitoring, critical alert, allocation block on stale job | Manual hold/release; incident | Engineering |
| `R-18` | **Pricing/TCO model invalid** | Medium | Medium | Validate willingness to pay; benchmark Odoo/tier-1 | Repackage | Commercial |
| `R-19` | **Multi-tenant noisy neighbour** | Medium | Medium | Fair-use limits, monitoring, per-tenant quotas | Isolate heavy tenants | Architecture |
| `R-20` | **Over-configuration makes support impossible** | Medium | Medium | Small explicit rule set, validation, rule trace, defaults | Reduce configurability; opinionated modes | Product |

---

## 6. Decision log (record of actual approvals)

| Date | ID | Decision | Approved by | Notes |
|---|---|---|---|---|
| — | — | *No decisions approved yet* | — | All PD/OD items are Provisional/Proposed |

> **Instruction to the Product Owner.** To approve a decision, change its status to **Approved**, add the date and approver in this log, and record any modification to the recommendation. Do not delete rejected options; mark them Rejected with a reason so future agents understand the history.

---

## 7. Approval checklist for the Product Owner

Before authorising architecture or development, confirm:

- [ ] PD-01 target segment and first design partner (OD-01)
- [ ] PD-02/OD-02 tenancy model
- [ ] PD-03/OD-03 3PL stance and owner dimension
- [ ] PD-04 multi-warehouse scope
- [ ] PD-05/PD-06/OD-04 native orders and POs
- [ ] PD-07 inventory identity
- [ ] PD-08 no valuation in MVP
- [ ] PD-09 no automation in MVP
- [ ] PD-10/OD-15 PWA vs native
- [ ] PD-11 barcode scope and OD-12 hardware
- [ ] PD-12/OD-07 offline stance
- [ ] **PD-13/OD-06 UoM — highest commercial risk**
- [ ] PD-14/OD-11 localisation and brand
- [ ] PD-15 3PL billing timing
- [ ] PD-16 labour depth
- [ ] OD-05 KPI defaults
- [ ] OD-08 lot/serial/expiry defaults
- [ ] OD-14 retention
- [ ] OD-16 NFR targets
- [ ] OD-18 MVP module freeze
- [ ] OD-19 AI policy
- [ ] OD-20 data ownership/exit

Until this checklist is complete, downstream documents are **planning artefacts**, not commitments.
