# 00 — Project Context

| Field | Value |
|---|---|
| Product | Warehouse Management System (working name: **Meridian WMS**) |
| Document type | Product discovery context and navigation |
| Version | 1.0 (Discovery baseline) |
| Date | 2026-12-06 |
| Owner | Product Owner |
| Prepared by | Product Discovery Agent |
| Status | Draft for Product Owner review |
| Target stack | Laravel 12, MySQL, VS Code, OpenCode |
| Stage | **Product discovery only** — no application code, migrations or architecture are authorised by this document |

> **Path convention.** This repository (`C:\Projects\discovery`) is itself the discovery workspace. All paths in this package are relative to this directory. The user-facing equivalent of `discovery/00-project-context.md` is therefore `00-project-context.md` here. The pre-existing empty folders (`research/`, `features/`, `workflows/`, `decisions/`) were inspected before use; no existing content was overwritten.

---

## 1. Why this project exists

The Product Owner has decided to build a Warehouse Management System on Laravel 12 and MySQL, but does not yet have a defined product scope. This discovery package exists to convert that intent into a researched, prioritised, testable product definition that a later AI agent can architect and build without inventing business requirements.

The package deliberately answers four questions:

1. **What does the WMS industry actually consider a WMS?** (research)
2. **Which customer and operating model should this product serve first?** (product definition)
3. **What must the product do, in what order, and with what rules?** (functional discovery and prioritisation)
4. **What must the next agent know before writing architecture, schema, UI or code?** (handoff prompts)

---

## 2. Product snapshot

**Meridian WMS** is a barcode-directed, multi-warehouse warehouse management system for mid-market, primarily manual warehouses. It controls inventory from receipt to dispatch at location and handling-unit level, directs operational work, enforces lot/serial/expiry rules, and produces an auditable record of every stock movement.

It is designed as an **operational execution system**, not a full ERP. It owns what happens inside the four walls; it integrates with ERP, e-commerce, order management, transport and accounting systems rather than replacing them. A lightweight purchase-order and sales-order capability is included so that a small customer can run a complete inbound-to-outbound cycle without an ERP on day one.

**Positioning statement (provisional):**

> For mid-market distributors, wholesalers and omnichannel retailers running manual or semi-manual warehouses, Meridian WMS provides directed, barcode-verified inventory and fulfilment control at a fraction of tier-1 WMS cost and implementation time — with the data model and audit discipline needed to grow into multi-site and 3PL operations.

---

## 3. Discovery scope

### In scope

- Industry and competitor research with sources.
- Target segments, warehouse types and operating models.
- Complete functional catalog (40 modules) with business purpose, users, rules, dependencies, exceptions and acceptance criteria.
- End-to-end operational workflows with status transitions and Mermaid diagrams.
- Feature prioritisation: MVP, Phase 2, Phase 3.
- Non-functional requirements with justified targets.
- Assumptions, open decisions and risks.
- Consolidated PRD.
- Ten next-stage prompts for the AI development workflow.

### Explicitly out of scope for this stage

- Application code, database migrations, Eloquent models, controllers, UI components.
- Technology architecture decisions beyond the mandated Laravel 12 / MySQL constraint (deferred to prompt 03).
- Commercial pricing, licensing and go-to-market execution.
- Legal contracts, privacy policy text and statutory compliance certification.
- Vendor procurement or build-vs-buy recommendation beyond product positioning.

---

## 4. Canonical product decisions used throughout this package

These are the working defaults that every document must stay consistent with. They are **provisional** until the Product Owner approves them in `decisions/07-assumptions-and-decisions.md`.

| ID | Decision | Working default |
|---|---|---|
| PD-01 | Primary segment | Mid-market B2B distributors/wholesalers, with omnichannel retailers as secondary |
| PD-02 | Deployment | Single-tenant or logically isolated multi-tenant SaaS; self-host capable |
| PD-03 | Company model | One operating company per tenant in MVP; multi-client 3PL ownership dimension reserved in Phase 3 |
| PD-04 | Warehouse model | Multi-warehouse from day one (reference 3 sites, design envelope 10), single stock ledger per company |
| PD-05 | Order sources | Native lightweight sales orders plus CSV/API import; ERP/OMS integration later |
| PD-06 | Purchase sources | Native lightweight purchase orders plus CSV/API import |
| PD-07 | Inventory identity | SKU + location + handling unit (LPN) + optional lot + optional serial + status |
| PD-08 | Costing/valuation | Not owned in MVP; quantities only. Financial valuation remains in ERP/accounting |
| PD-09 | Automation | Manual operations only in MVP; no conveyor, AS/RS, AMR or voice integration |
| PD-10 | Mobile | Responsive web application / PWA with hardware scanner keyboard-wedge support; no native app in MVP |
| PD-11 | Barcode standards | Code 128, GS1-128, EAN-13/UPC-A, ITF-14 and QR in MVP; Data Matrix in Phase 2; GS1 Application Identifiers parsed |
| PD-12 | Offline | No offline transaction mode in MVP; graceful degradation and retry only |
| PD-13 | Units of measure | One base UoM per SKU in MVP; pack-size conversion in Phase 2 |
| PD-14 | Localisation | English UI, metric/imperial configurable, single currency, single time zone per warehouse |
| PD-15 | 3PL billing | Not in MVP; Phase 3 |
| PD-16 | Labour management | Not in MVP; basic productivity metrics in MVP dashboards, engineered standards in Phase 2/3 |

---

## 5. Document map

| Document | Purpose | Primary audience |
|---|---|---|
| `00-project-context.md` | This file: scope, conventions, canonical decisions | Everyone |
| `research/01-industry-research.md` | What a WMS is, problems, models, processes, users, trends, standards, benchmarks | Product, architecture |
| `research/02-competitor-analysis.md` | Publicly documented capabilities of established WMS products; market patterns and gaps | Product, commercial |
| `features/03-functional-catalog.md` | 40 modules with purpose, users, features, rules, dependencies, exceptions, acceptance criteria | Product, design, engineering, QA |
| `workflows/04-business-workflows.md` | 15 end-to-end and exception workflows with status transitions, validations and Mermaid diagrams | Product, engineering, QA |
| `05-user-personas.md` | 14 personas with goals, pains, permissions, devices and success measures | Product, UX |
| `06-non-functional-requirements.md` | Security, performance, scalability, reliability, integrity, usability, accessibility, backup, integration, mobile, barcode | Architecture, engineering, QA |
| `decisions/07-assumptions-and-decisions.md` | Assumptions, open decisions, options, recommendations, consequences, risk register | Product Owner |
| `08-mvp-definition.md` | Exact MVP boundary, golden workflows, release slices, success metrics, definition of done | Product, delivery |
| `PRD.md` | Consolidated authoritative product requirements with FR/BR/AC IDs and traceability | All downstream agents |
| `prompts/01..10-*.md` | Ready-to-use prompts for the next stage of the AI workflow | Product Owner, OpenCode |

---

## 6. Reading order for downstream agents

1. `00-project-context.md` (this file) — constraints and vocabulary.
2. `PRD.md` — the authoritative requirement set.
3. `08-mvp-definition.md` — what is in and out of the first release.
4. `features/03-functional-catalog.md` — module detail and acceptance criteria.
5. `workflows/04-business-workflows.md` — how the modules behave together.
6. `06-non-functional-requirements.md` — quality constraints.
7. `decisions/07-assumptions-and-decisions.md` — unresolved items and approved defaults.
8. `research/*` — evidence and competitive context, when a requirement needs justification.

Downstream agents must not treat Phase 2/Phase 3 features as MVP requirements, and must not resolve an open decision silently. If a document conflict is found, the PRD wins for requirements, the decisions log wins for unresolved choices, and the conflict must be reported.

---

## 7. Vocabulary used consistently

| Term | Meaning in this package |
|---|---|
| **SKU** | Stock Keeping Unit: the sellable/stockable item identity |
| **Location** | A physical, addressable storage position (e.g. aisle-bay-level-bin) |
| **LPN / handling unit** | License Plate Number: a uniquely identified container (pallet, carton, tote) that groups stock |
| **Lot / batch** | A production or receipt grouping with shared attributes, often with expiry |
| **Serial** | A unique instance identifier for one physical unit |
| **Putaway** | Directed movement from receiving to a storage location |
| **Replenishment** | Movement from reserve/bulk storage to a forward pick location |
| **Allocation** | Reserving specific stock to a demand line before picking |
| **Wave** | A grouped release of orders/work for efficient picking |
| **Pick task** | A system-directed instruction to retrieve a quantity from a location |
| **Short pick** | A pick confirmed with less quantity than instructed |
| **Cycle count** | A small, ongoing count of selected locations/SKUs instead of a full physical count |
| **Quarantine** | A non-allocatable status for stock awaiting inspection or disposition |
| **ASN** | Advance Ship Notice: electronic notice of an inbound shipment |
| **SSCC** | GS1 18-digit identifier for a logistic unit (pallet/carton) |
| **GTIN** | GS1 identifier for a trade item (product) |
| **FIFO / FEFO / LIFO** | First-In-First-Out / First-Expired-First-Out / Last-In-First-Out stock rotation |
| **3PL** | Third-Party Logistics provider operating warehousing for multiple clients |
| **WES / WCS** | Warehouse Execution System / Warehouse Control System — automation-orchestration layers below/alongside WMS |
| **YMS / TMS / OMS** | Yard / Transportation / Order Management System |

---

## 8. Quality bar for this package

A document in this package is only acceptable if:

- It distinguishes **verified research** from **professional inference** and from **assumption**.
- Every module has a business purpose, users, rules, dependencies, exceptions and testable acceptance criteria.
- The MVP supports at least one complete, coherent end-to-end workflow, not a set of disconnected screens.
- Performance and scale targets state the assumptions behind them.
- Unresolved decisions are recorded with options and a recommendation, not hidden as requirements.
- Terminology and identifiers are consistent across documents.
