# 01 — Industry Research: Warehouse Management Systems

| Field | Value |
|---|---|
| Document | Industry research |
| Version | 1.0 |
| Date | 2026-12-06 |
| Research method | Public vendor documentation, analyst abstracts/reprints, industry associations, standards bodies, academic material and trade press |
| Evidence labels | **[V]** verified in a cited public source · **[I]** professional inference from verified material · **[A]** assumption requiring validation |

---

## 1. Research method, scope and limitations

### 1.1 What was researched

- The definition and boundaries of a modern WMS.
- The business problems a WMS addresses and the cost/accuracy drivers behind them.
- Warehouse types and operating models.
- Standard inbound, storage, outbound, reverse-logistics and inventory-control processes.
- WMS user roles and responsibilities.
- Core, extended and adjacent functionality.
- Common integration patterns.
- Deployment models and 2026 industry trends.
- Industry benchmarks and data standards.

### 1.2 Sources used

Primary sources were vendor product pages and public documentation (SAP, Oracle, Manhattan, Blue Yonder, Infor, Microsoft, Odoo, Tecsys, Made4net), the public Gartner Magic Quadrant for WMS (May 2025) abstract and a publicly posted reprint excerpt, the Warehousing Education and Research Council (WERC) 2025/2026 DC Measures material, GS1 standards documentation, ARC Advisory Group and Logistics Viewpoints trend research, *Modern Materials Handling*'s 2026 software survey, and academic warehouse-science material from Georgia Tech. The full source register is in §15.

### 1.3 Limitations — read before using this document

1. **The full Gartner Magic Quadrant is paywalled.** Only the public abstract, vendor press releases and a publicly posted reprint excerpt were reviewed. Vendor strengths/cautions are therefore partial and must not be treated as a complete analyst assessment.
2. **Vendor pages are marketing material.** Capability claims were treated as "publicly documented", not independently benchmarked. No hands-on product testing was performed.
3. **No primary customer interviews** were conducted for this phase. Personas and pain points are derived from documented operating practice and professional experience.
4. **Pricing was not verified.** Most enterprise WMS vendors do not publish prices. No price comparison is asserted.
5. **Regional regulatory detail** (e.g. food traceability, pharmaceutical serialisation, dangerous goods, bonded warehousing) was not researched jurisdiction by jurisdiction. These are flagged as Phase 3 or integration concerns.
6. **Some pages were inaccessible** (Oracle product page returned HTTP 403; GS1 SSCC page returned HTTP 403; Extensiv product page returned 404). Equivalent Oracle datasheets/documentation and GS1 PDFs/help pages were used instead.
7. **Figures are dated.** Market-size figures are older than the 2026 research date and are presented only as directional context.

Where a statement is not directly supported by a source, it is labelled **[I]** or **[A]**.

---

## 2. What a modern WMS is

### 2.1 Definition

A **Warehouse Management System (WMS)** is software that plans, directs, executes and records the movement and storage of inventory inside a warehouse, distribution centre or fulfilment centre. It exploits mobile devices and barcode/RFID identification to create a near-real-time transactional record of work, and it directs workers to the right task, location and quantity. **[V]** — Gartner defines a WMS as an application that "helps manage and intelligently execute the operations of a warehouse, distribution center or fulfillment center", natively using mobile devices plus barcodes and potentially RFID, with core capabilities to "receive, put away, store, count and pick, pack and ship goods" (Gartner, *Magic Quadrant for Warehouse Management Systems*, 1 May 2025).

The same research notes that extended WMS capabilities can include labour management, slotting optimisation, yard management, dock appointment scheduling, voice picking, parcel manifesting and automated material-handling interfaces.

A WMS is therefore more than an inventory list. Three properties distinguish it:

1. **Location-level inventory truth** — not just "we have 400 units", but "400 units are in these locations, in these containers, in these lots, in these statuses".
2. **Directed work** — the system decides and instructs what to do next (where to put it, what to pick, in what sequence), rather than only recording what a human decided.
3. **Execution control** — validation at the point of scan, exception handling, and an auditable trail of who moved what, when and why.

### 2.2 Boundaries: WMS vs adjacent systems

| System | Primary question it answers | Relationship to WMS |
|---|---|---|
| **ERP** | What did we buy/sell, what does it cost, what do we owe? | Owns finance, procurement, sales, costing, valuation. WMS owns physical execution and location-level stock |
| **Inventory Management System (IMS)** | How much stock do we have? | Simpler than WMS; usually lacks directed work, locations, LPNs, waves and scanner workflows |
| **Order Management System (OMS)** | Which orders exist, how should they be sourced and prioritised across channels/nodes? | Feeds orders to WMS; WMS reports execution status |
| **Transportation Management System (TMS)** | How does freight move, at what cost, with which carrier? | WMS stages/loads; TMS plans and rates transport |
| **Yard Management System (YMS)** | Where are trailers, and when can they dock? | Adjacent; often bundled with WMS |
| **Warehouse Execution System (WES)** | Which resource (human or machine) should do which work right now? | Orchestration layer emerging between WMS and automation |
| **Warehouse Control System (WCS)** | What command does the conveyor/sorter/shuttle receive? | Equipment-level control below WES |
| **Labour Management System (LMS)** | How long should this task take, and how productive is the worker? | Often a WMS module; engineered standards can be separate |
| **Slotting software** | Where should each SKU be stored to minimise total cost? | Optimisation layer alongside WMS |

**Key research finding:** the boundary between WMS, WES and WCS is blurring. Manhattan markets an "embedded WES"; Blue Yonder markets WMS as "cognitive orchestration"; ARC describes the WMS as shifting "from a transactional system of records to a coordination layer across warehouse execution". **[V]** (Manhattan WMS page, 2026; Blue Yonder WMS page, 2026; ARC Advisory Group, 2026). For a new mid-market product, this argues for a clean WMS core with explicit integration seams, not for building automation orchestration early.

### 2.3 Levels of WMS sophistication

Academic and industry literature commonly distinguishes:

| Level | Capability | Typical buyer |
|---|---|---|
| **Basic** | Stock recording, location control, throughput reporting | Small warehouse outgrowing spreadsheets |
| **Advanced** | Capacity/stock analysis, labour and task performance, directed work, wave/batch picking | Most operating WMS deployments |
| **Controlled / orchestrated** | Real-time exchange with ERP, TMS, automation and robotics; simulation/optimisation | Larger DCs and 3PLs |
| **Autonomous** | AI-driven adaptive optimisation of labour, flow, slotting and exceptions with minimal intervention | Leading-edge enterprise |

**[V]** — Wikipedia summarises the three-level classification from Tompkins' *Facilities Planning*; the "autonomous" tier is described in the same article and echoed by 2026 vendor positioning. **[I]** Meridian's target is the **advanced** tier at MVP, with selected "controlled" integration seams and no autonomy claims.

### 2.4 Market structure

- Gartner evaluated more than 80 providers for the 2025 WMS Magic Quadrant and included 17. Named vendors include Blue Yonder, Dematic, Ehrhardt Partner Group, Generix, Infios (Körber), Infor, Made4net, Manhattan, Mantis, Microsoft, Oracle, Reply, SAP, Softeon, Synergy Logistics, Tecsys and Vinculum. **[V]**
- Gartner's 2025 Leaders included Blue Yonder, Manhattan Associates, Oracle and SAP, among others; Tecsys is publicly positioned as a Challenger in that report. **[V]** (vendor press releases and public reprint)
- The market is fragmented: one academic source cited by Wikipedia notes "over 300 WMS vendors in the US alone" and that the largest companies hold less than 20% of the market. This is a dated but directionally useful indicator of fragmentation. **[V]**
- A legacy market estimate cited by Wikipedia put the global WMS market at US$2.8bn in 2021 growing to US$6.1bn by 2026 at 16.7% CAGR (Grand View Research). Treat as directional only; the 2026 date has passed and methodology was not reviewed. **[V, dated]**

---

## 3. Business problems a WMS solves

### 3.1 The core economic problem

A warehouse converts inbound inventory into outbound customer value through labour, space and information. The WMS affects three cost/ service levers:

1. **Inventory accuracy** — if the record is wrong, every downstream activity (promise, pick, replenish, count, finance) is wrong.
2. **Labour productivity** — travel, search, rework and waiting are the dominant avoidable costs in manual operations.
3. **Space and service** — the same building must hold more SKUs, shorter order cycles and tighter delivery promises.

### 3.2 Problems documented in the industry

| Problem | Operational symptom | Consequence | WMS response |
|---|---|---|---|
| **Inventory record does not match reality** | Pickers cannot find stock; short picks; emergency buys | Lost sales, expedited freight, write-offs, mistrust of reports | Location-level stock, scan-verified movements, cycle counts, reason-coded adjustments |
| **Receiving is slow or inaccurate** | Trucks wait; putaway backlog; dock-to-stock measured in days | Capacity loss, late availability, detention charges | ASN, directed receiving, QC, cross-dock, putaway tasks |
| **Search and travel waste** | Pickers walk to the wrong bin, or to a bin whose stock is elsewhere | Low lines per hour, overtime | Directed putaway, slotting, pick-path logic, LPN tracking |
| **No FIFO/FEFO discipline** | Old or expired stock remains; compliance risk | Write-offs, regulatory exposure, customer returns | Lot/expiry capture, FEFO allocation, expiry holds |
| **Disconnected channels** | Retail, wholesale and e-commerce orders compete for the same stock | Over-promising, split shipments, priority conflicts | Allocation rules, order prioritisation, wave planning |
| **Poor exception handling** | One missing item stops a whole order or wave | Missed cut-offs, rework, customer service escalations | Short-pick workflows, substitution, backorder, exception queues |
| **Manual billing / activity capture (3PL)** | Billable work is not recorded | Revenue leakage, disputes | Activity capture, rate cards, billing (Phase 3) |
| **Weak traceability** | Cannot answer "which lot went to which customer?" | Recall exposure, audit failure | Lot/serial genealogy, transaction ledger |
| **No operational visibility** | Managers learn about problems at shift end | Firefighting, poor labour allocation | Dashboards, alerts, ageing, backlog, SLA risk views |
| **Legacy inflexibility** | Every process change needs custom code or a reimplementation | High TCO, slow adaptation | Configurable rules, workflow templates, APIs |

**[V]** for the categories (Gartner, Oracle, Manhattan, Infor, Odoo and 3PL sources reviewed); **[I]** for the causal chains.

Wikipedia cites research that receiving operations account for about **17% of warehouse operating costs** and that contemporary WMSs often fall short in pre-scheduling and communication with carriers, customers and suppliers. It also notes that standard WMSs can force compromises between system capability and desired operating practice, and that customisation can be costly and difficult. **[V]**

### 3.3 Why spreadsheets fail at scale

Spreadsheets can hold quantities, but they cannot reliably hold concurrent transactions, location constraints, scan validation, role-based permissions, audit history, allocation state or exception workflows. The failure mode is not the first 1,000 transactions; it is the 100,000th, when two people edit the same row, a picker takes stock that was already allocated, and nobody can reconstruct what happened. **[I]**

---

## 4. Warehouse types and operating models

### 4.1 By ownership / commercial model

| Type | Description | WMS implications |
|---|---|---|
| **Private warehouse** | One company stores its own goods | Single owner; simpler permissions and reporting |
| **Public warehouse** | Third party rents space/services to multiple businesses | Needs client segregation, client billing, client reporting |
| **Contract / 3PL warehouse** | Logistics provider operates warehousing under contract for multiple clients | Multi-client inventory ownership, client-specific rules, rate cards, SLAs, client portal |
| **Cooperative warehouse** | Shared facility owned/used by member organisations | Multi-owner with shared governance; uncommon in mid-market software |

**[V]** ownership classifications from Inbound Logistics and Fulfill.

### 4.2 By function

| Type | Primary job | Order/shipment profile | Design emphasis |
|---|---|---|---|
| **Storage warehouse** | Hold goods for longer periods | Few, large releases | Density, security, condition control |
| **Distribution centre (DC)** | Move inventory onward to stores, wholesalers or other warehouses | Cases/pallets, frequent outbound | Throughput, consolidation, dock flow |
| **Fulfilment centre (FC)** | Fill individual customer orders | Each/piece, parcels, late cut-offs | Pick density, pack speed, carrier integration, returns |
| **Cross-dock facility** | Transfer inbound to outbound with little/no storage | Pallet/case, timed | Door scheduling, labelling accuracy, dwell time |
| **Cold storage** | Temperature-controlled storage | Varies | Temperature zones, expiry, compliance, monitoring |
| **Bonded warehouse** | Goods held under customs control | Varies | Customs status, segregation, documentation |
| **Automated warehouse** | AS/RS, shuttles, conveyors, AMRs | High volume | WES/WCS integration, exception recovery, real-time orchestration |
| **Manufacturing warehouse** | Raw materials, WIP, finished goods, spares | Production-driven | Kit/component supply, line-side replenishment, batch traceability |

**[V]** for type definitions (Fulfill, Inbound Logistics, Shopify, Cleverence); **[I]** for WMS implications.

Many real buildings blend functions (e.g. a DC with an e-commerce pick area, or an FC that also handles B2B wholesale). The product must therefore support **mixed order profiles within one warehouse**, not force a single facility archetype. This is a key design conclusion.

### 4.3 By operating model — what changes for the WMS

| Operating model | Distinct requirements | MVP fit |
|---|---|---|
| **Single warehouse, B2B** | Simple org, pallet/case picking, delivery routes | Strong fit — primary target |
| **Multi-warehouse distributor** | Inter-warehouse transfers, network visibility, per-site configuration | Strong fit — multi-warehouse in MVP |
| **Retail DC** | Store replenishment, store-friendly pallets, route/load planning, compliance labels | Partial fit — Phase 2 for store/route depth |
| **E-commerce fulfilment** | Each picking, batch/cluster picking, pack stations, carrier labels, returns | Strong fit at basic depth — parcel integration Phase 2 |
| **3PL** | Multi-client ownership, client rules, billing, client portal, SLA reporting | Poor fit in MVP - Phase 3 |
| **Manufacturing** | Raw material/WIP/finished goods, kitting, line-side replenishment, batch genealogy | Partial fit - Phase 3 kitting/production integration |

---

## 5. Standard warehouse processes

The following process model is synthesised from vendor documentation (SAP EWM, Oracle WMS, Manhattan, Blue Yonder, Infor, Microsoft Dynamics 365, Odoo), Gartner's mandatory/common feature list, and warehouse-science literature.

### 5.1 Inbound

| Step | Plain-language explanation | Standard system behaviour |
|---|---|---|
| **Demand/order** | Purchasing decides to buy; a purchase order is raised | PO with supplier, lines, quantities, expected date |
| **Appointment / arrival** | The truck books a dock slot and arrives | Dock appointment, gate check-in, trailer/yard record |
| **Unload** | Goods come off the truck at a door | Receiving location/door assignment, unload task |
| **Receive** | Staff confirm what actually arrived | Scan PO/ASN/LPN/GTIN, capture quantity, lot, serial, expiry, damage |
| **Inspect / QC** | Check quality, quantity, documentation, condition | Sampling rules, pass/fail, quarantine, disposition |
| **Identify / label** | Assign a handling-unit identity and labels | SSCC/LPN generation, label print, barcode association |
| **Putaway** | Move goods to a storage location | Directed location based on rules, scan confirmation |
| **Cross-dock** | Move inbound goods directly to outbound without storage | Cross-dock decision, staging, outbound link |

**[V]** for steps and terminology (Gartner mandatory/common features; Oracle WMS documentation; Microsoft Dynamics 365 WMS overview; SAP EWM page).

### 5.2 Storage and inventory control

| Process | Purpose | Standard system behaviour |
|---|---|---|
| **Location management** | Know where stock can live | Zones, location types, capacity, constraints (temperature, hazmat, mixing) |
| **LPN/container management** | Track stock as pallets/cartons/totes | LPN creation, parent/child, split/merge, move |
| **Stock status** | Separate sellable from unsellable stock | Available, allocated, picked, quarantine, hold, damaged, expired |
| **Internal transfer** | Move stock without a customer order | Move task, reason code, scan validation, ledger entry |
| **Replenishment** | Refill forward pick faces from reserve | Min/max, demand-based, zone threshold, task generation |
| **Cycle count** | Verify a subset of stock continuously | ABC/random/trigger-based count, tolerance, approval, adjustment |
| **Physical inventory** | Count everything, usually at period end | Count freeze/snapshot, count sheets, variance review, posting |
| **Adjustment** | Correct a discrepancy with accountability | Reason code, approval, audit entry |
| **Hold / quarantine** | Prevent allocation of suspect stock | Status change, reason, release authority |
| **Traceability** | Follow lot/serial from receipt to customer | Genealogy query, upstream/downstream trace |

**[V]** for the process set (Oracle, Microsoft, SAP, Odoo); **[I]** for rule detail.

### 5.3 Outbound

| Step | Plain-language explanation | Standard system behaviour |
|---|---|---|
| **Order capture** | A customer order enters the system | Native order or import/API/EDI |
| **Validation** | Check customer, items, quantities, dates, credit/stock | Order hold rules, address validation, stock availability |
| **Allocation** | Reserve specific stock for the order | FIFO/FEFO/LIFO/nearest, lot/serial selection, partial allocation |
| **Wave/planning** | Group work for efficient picking | Wave by carrier, route, cutoff, priority, zone, volume |
| **Picking** | Retrieve stock from locations | Discrete, batch, zone, cluster, wave picking; scan validation; short-pick handling |
| **Sort/consolidate** | Bring picked items together per order | Put wall, sortation, staging |
| **Packing** | Put goods into shipping containers | Carton selection, weigh/scan verification, packing slip, label |
| **Staging** | Hold packed orders ready for loading | Staging lane/location by route/carrier |
| **Loading** | Put shipments on the truck | Load planning, scan-to-load, seal |
| **Shipping / manifest** | Hand over to carrier and record dispatch | Carrier label, manifest, BOL, tracking number, ship confirmation |
| **Proof of dispatch** | Record what left and when | Shipment record, documents, integration event |

**[V]** for steps (Gartner common features include picking, wave planning, staging, packing, truck loading, manifesting, shipping, parcel manifesting; Oracle and Microsoft documentation provide detail).

### 5.4 Reverse logistics / returns

| Step | Purpose | Standard system behaviour |
|---|---|---|
| **Authorise** | Decide whether to accept a return | RMA, reason code, eligibility rules |
| **Receive** | Record the returned unit | Scan order/LPN/GTIN, quantity, condition |
| **Inspect / grade** | Decide what it is worth | Condition grade, photos/notes, test result |
| **Disposition** | Decide what happens next | Restock, refurbish, quarantine, scrap, return to vendor, donate |
| **Credit / communicate** | Inform finance and customer | Return status, credit trigger, customer notification |

**[V]** Odoo documents return routes and disposition; Blue Yonder acquired Doddle for returns; Infor markets reverse logistics. **[I]** for disposition detail.

### 5.5 Exception processes (the real operational workload)

Standard processes describe the happy path. Actual warehouse labour is dominated by exceptions:

- Short receipt (less than ordered / over-receipt).
- Damaged or wrong item received.
- Missing or unreadable barcode/label.
- No available putaway location (warehouse full, wrong zone).
- Stock not found at pick location (phantom inventory).
- Short pick / insufficient stock for allocation.
- Substitute item or split shipment.
- Order cancellation after allocation/pick.
- Carrier cutoff missed / label failure.
- Return without RMA or with wrong contents.
- Count variance above tolerance.
- System/network outage during a scan.

A WMS that handles only the happy path will be abandoned by supervisors within weeks. **Exception handling is a first-class product capability, not an edge case.** **[I]**

---

## 6. WMS users and responsibilities

| Role | Responsibilities | Primary interface |
|---|---|---|
| **Warehouse manager** | Site performance, capacity, labour, cost, SLA, escalations | Desktop dashboards/reports |
| **Operations supervisor / shift lead** | Work release, prioritisation, labour assignment, exception resolution | Desktop + tablet |
| **Receiving clerk** | Appointments, unloading, receipt capture, labelling | Scanner / tablet |
| **Quality inspector** | Sampling, inspection, pass/fail, quarantine disposition | Tablet/scanner |
| **Putaway operator / forklift driver** | Move received goods to storage | Vehicle-mounted or handheld scanner |
| **Picker** | Retrieve items per task, confirm scans | Handheld/wearable scanner |
| **Packer** | Verify contents, pack, label, document | Pack station (PC + scanner + scale) |
| **Shipping coordinator** | Stage, load, manifest, dispatch, carrier documentation | Desktop + scanner |
| **Inventory controller** | Cycle counts, variance investigation, adjustments, holds | Desktop + scanner |
| **Purchasing / procurement** | POs, supplier performance, inbound planning | Desktop |
| **Customer service** | Order status, holds, changes, returns | Desktop |
| **System administrator** | Users, roles, configuration, integrations, audit | Desktop |
| **Executive / analyst** | Cross-site KPIs, trends, exceptions | Read-only dashboards |
| **3PL client user (Phase 3)** | Own inventory, orders, receipts, billing visibility | Client portal, scoped |
| **Carrier / driver (integration, not a WMS user)** | Appointment, pickup, delivery status | Portal/EDI/API |

**[V]** role categories are consistent across vendor documentation and WERC metric ownership; **[I]** for the specific responsibility split proposed for Meridian.

**Design implication:** operational roles are **task-centric and mobile-first**, while management roles are **exception-centric and desktop-first**. The product needs two distinct UX modes, not one responsive screen scaled down.

---

## 7. Functional landscape

### 7.1 Gartner's mandatory and common WMS features (2025)

Gartner's 2025 Magic Quadrant lists:

**Mandatory features:** receiving; inspection/quality; put-away.

**Common features:** cross-docking; stock locating; inventory management; location management; replenishment; order allocation; picking; wave planning/management; staging; packing; truck loading; manifesting; cycle counting; shipping; automated material handling equipment (MHE) interfaces; workforce/labour management; task interleaving; slotting; yard management; dock appointment scheduling; voice picking; parcel manifesting.

**[V]** — Gartner, *Magic Quadrant for Warehouse Management Systems*, 1 May 2025 (public reprint excerpt).

**Interpretation:** the list is a market baseline, not a product roadmap. Several items (MHE interfaces, voice, yard, slotting, labour standards) are enterprise expectations that a mid-market MVP should defer. Conversely, the list omits capabilities that mid-market buyers increasingly need: lot/serial/expiry traceability, returns, barcode label printing, API/webhooks, audit logs and role-based access. Those appear consistently in vendor documentation and are treated as first-class in this discovery. **[I]**

### 7.2 Capability layers

| Layer | Capabilities | Meridian stance |
|---|---|---|
| **Foundation** | Company, warehouse, zone, location, user, role, audit, configuration, numbering, UoM, calendar | Build in MVP |
| **Inventory core** | SKU, LPN, stock ledger, status, lot, serial, expiry, adjustment, hold, traceability | Build in MVP |
| **Inbound execution** | ASN, appointment (basic), receiving, QC, putaway, cross-dock | Receive/QC/putaway in MVP; cross-dock Phase 2 |
| **Storage execution** | Location control, transfers, replenishment, counts, physical inventory | Build in MVP |
| **Outbound execution** | Orders, allocation, waves, picking, packing, staging, shipping, manifest | Build in MVP at manual depth |
| **Reverse** | RMA, returns receipt, inspection, disposition | Basic in MVP |
| **Management** | Dashboards, reports, alerts, productivity, SLA | Build in MVP |
| **Extended** | Labour standards, slotting, yard, dock scheduling, voice, automation, 3PL billing, kitting | Phase 2/3 (3PL, VAS and automation Phase 3) |
| **Platform** | API, webhooks, CSV, EDI, SSO, audit export, backup | API/CSV in MVP; EDI/SSO Phase 2 |

### 7.3 Capabilities commonly marketed but frequently weak in practice

Evidence and professional experience suggest these are common failure points:

1. **Receiving and carrier communication** — Wikipedia cites receiving as ~17% of operating cost and a frequent WMS shortfall, especially pre-scheduling and external communication. **[V]**
2. **Exception handling** — demos show happy paths; supervisors need short-pick, damage, missing-stock and cancellation flows. **[I]**
3. **Usability and training time** — Wikipedia notes complex software can increase training costs; multiple vendors now compete explicitly on usability and time-to-value. **[V]**
4. **Configuration vs customisation** — enterprise WMS customisation can become a reimplementation. **[V]**
5. **Data quality/master data** — locations, barcodes and item dimensions are frequently incomplete or inconsistent. **[I]**
6. **Integration cost** — integration is repeatedly named as a top implementation obstacle in the 2026 MMH software survey (compatibility with existing systems 31%, integration with existing software 29%). **[V]**
7. **3PL billing leakage** — work performed but not captured becomes unbilled revenue. **[V]** (3PL billing sources)

---

## 8. Common integrations

| Integration | Direction | Typical protocol | Why it matters |
|---|---|---|---|
| **ERP (finance, procurement, sales)** | Bi-directional | REST API, CSV, database, middleware | Master data, POs, sales orders, goods receipt, shipment confirmation, inventory valuation |
| **Order management / e-commerce** | Inbound orders, outbound status | REST/webhooks, CSV, marketplace APIs | Order capture and status synchronisation |
| **Carrier / parcel** | Outbound labels, rates, tracking; inbound tracking events | Carrier APIs, EDI | Shipping execution and customer visibility |
| **EDI VAN / trading partners** | ASN (856), PO (850), invoice (810), ship notice/order (940), shipping advice (945), inventory advice (846) | EDI X12/EDIFACT | Retail/wholesale compliance and automation |
| **Transportation management** | Loads, appointments, status | API/EDI | Dock and departure coordination |
| **Yard management** | Trailer/spot status | API | Gate and dock scheduling |
| **Automation (WES/WCS/PLC)** | Task commands, equipment events | MHE interface, OPC UA, vendor API | Automated storage, conveyors, sorters, AMRs |
| **Printing / label systems** | Label templates, print jobs | ZPL, PDF, browser print, print server | Barcode/label execution |
| **Identity provider** | Authentication | SAML/OIDC | SSO and access governance |
| **Accounting/billing** | Invoice data (3PL) | API/CSV | Revenue capture |
| **BI / data warehouse** | Analytical extract | API, CDC, nightly export | Enterprise reporting |
| **Notification channels** | Alerts | Email, SMS, Teams/Slack, webhook | Operational escalation |

**[V]** for integration categories (Oracle, SAP, Manhattan, Microsoft, Odoo, 3PL sources). **[I]** for relative importance to the target segment.

**Design implication:** the integration contract (stable IDs, idempotent APIs, event outbox, error visibility, replay) is part of the product, not an afterthought. A WMS that cannot prove "this receipt came from PO X and produced stock Y" will fail in any multi-system environment.

---

## 9. Deployment and technology models

| Model | Characteristics | Market signal |
|---|---|---|
| **On-premise** | Customer-hosted, perpetual licence, upgrade projects | Declining for new mid-market purchases |
| **Single-tenant hosted** | Dedicated instance, managed by vendor | Common where isolation is required |
| **Multi-tenant SaaS** | Shared application, isolated data, continuous upgrades | Dominant direction for new WMS purchases |
| **Cloud-native / microservices** | Independently deployable services, API-first, versionless | Enterprise leaders (Manhattan, Blue Yonder, Oracle, SAP) |
| **Composable / headless** | Best-of-breed modules integrated by APIs | Emerging expectation in 2026 trend research |
| **Embedded in ERP** | WMS as an ERP module | Common in SMB; depth usually lower |

**[V]** — Wikipedia on hosting/licensing; COGLAS and ARC 2026 trend material on cloud-native/API-first; Manhattan and Blue Yonder product positioning.

The 2026 *Modern Materials Handling* software survey reports that 61% of companies are using or planning to evaluate cloud-based applications for WMS, TMS, LMS, slotting, order management or planning, and that the top purchase obstacles are total cost of ownership (32%), compatibility with existing systems (31%), user acceptance (30%), integration (29%) and lack of implementation resources (28%). **[V]**

**Design implication for a Laravel product:** a **modular monolith** with clear domain boundaries, queue-based background work, API-first endpoints, and a deployment model that can run as single-tenant or logically isolated multi-tenant is a better fit than premature microservices. This is an architectural recommendation for prompt 03, not a discovery requirement.

---

## 10. Industry trends (2026)

### 10.1 Verified trend themes

| Trend | What the sources say | Product implication |
|---|---|---|
| **AI and agentic execution** | WMS vendors are moving from chatbots to agents that diagnose exceptions, recommend actions and participate in execution; Gartner and ARC both describe agentic capability as emerging. **[V]** | Phase 3. Keep data/event model agent-ready; do not claim AI in MVP |
| **Automation and robotics orchestration** | Automation is "no longer an add-on"; WMS is expected to orchestrate robots, conveyors and humans; labour shortages accelerate adoption. **[V]** | Integration seam only; no MHE in MVP |
| **Cloud-native and composable** | Cloud is the default for new deployments; API-first, modular, headless architectures are competitive requirements. **[V]** | Modular monolith + API-first; avoid hard-coded integrations |
| **Real-time / continuous execution** | Batch waves are being replaced or augmented by continuous/waveless release and dynamic work orchestration. **[V]** | MVP can use waves, but the allocation/release model must not assume long batch cycles |
| **E-commerce and omnichannel complexity** | Smaller orders, shorter windows, higher returns, volatile profiles; demand for order streaming, real-time inventory, carrier integration. **[V]** | Mixed order profiles and parcel packing in MVP; carrier integration Phase 2 |
| **Labour constraints and productivity** | Labour management, gamification, pick-path optimisation and slotting are used to offset scarcity. **[V]** | Basic productivity metrics in MVP; engineered standards Phase 2/3 |
| **Convergence of execution systems** | WMS + WES + TMS + YMS + OMS suites; buyers value unified context. **[V]** | Compete on depth + integration, not suite breadth |
| **Digital twin / visualisation** | 3D visual warehouses and simulation are marketed by Infor, Manhattan and others. **[V]** | Phase 3; not a mid-market need |
| **Sustainability** | Vendor suites market emissions/waste reduction; not yet a primary WMS buying criterion for mid-market. **[V/I]** | Report waste/scrap and consolidation; no dedicated module in MVP |
| **Security and resilience** | Cloud concentration raises security, privacy and continuity requirements. **[V]** | NFR priority: RBAC, audit, backup, tenancy isolation |

### 10.2 What is *not* yet a buying criterion (per trend research)

The Clarus 3PL trend analysis explicitly classifies blockchain, drones and augmented reality as "watch" items with no verified adoption data as buying decisions. Voice picking and robotics are established for larger sites but not universal. **[V]**

### 10.3 Trend conclusion

The market is converging on four buyer expectations that matter for this product:

1. **Cloud economics and fast time-to-value** — implementation cost and speed are top purchase obstacles.
2. **Usability and adoption** — user acceptance is a top-three obstacle; scanner UX matters more than feature count.
3. **Open integration** — compatibility and integration are top obstacles; API-first is table stakes.
4. **Execution intelligence** — real-time visibility and exception guidance, with AI as a later layer.

Meridian should compete on **operational depth per unit of complexity**, not on matching tier-1 breadth.

---

## 11. Benchmarks and KPIs

The Warehousing Education and Research Council (WERC) publishes annual DC Measures benchmarks. The 2025 report's top 12 metrics and best-in-class values (as summarised by Hyster-Yale and WERC) are:

| Metric | Definition | Best-in-class (2025) |
|---|---|---|
| **On-time shipments** | % of orders shipped at planned time (off dock, in transit) | ≥ 99.5% |
| **Average warehouse capacity used** | Average space utilisation over a period | ≥ 90% |
| **Peak warehouse capacity used** | Utilisation during peak | ≥ 100% (overflow expected) |
| **Order-picking accuracy** | Accuracy of picking before shipment, by order | ≥ 99.68% |
| **Dock-to-stock cycle time** | Arrival to recorded putaway | < 3.5 hours |
| **Inventory count accuracy by location** | Physical vs recorded, by location | ≥ 99.5% |
| **Internal order cycle time** | Order received to shipped | < 3.36 hours |
| **Total order cycle time** | Order placed to customer receipt | < 6 hours |
| **Supplier orders received damage-free** | % processed without damage | ≥ 99.07% |
| **Lines picked and shipped per person-hour** | Picking/shipping productivity | ≥ 70 |
| **On-time ready to ship** | Packed, documented, staged at planned time | ≥ 99.5% |
| **Overtime hours to total hours** | Labour overtime ratio | < 1.88% |

**[V]** — WERC 2025 DC Measures, as published by WERC and summarised by Hyster-Yale (Yale white paper) and industry press.

The 2026 WERC report's top five most popular metrics were on-time shipments, dock-to-stock cycle time, average warehouse capacity used, peak warehouse capacity used and backorders as a percentage of total lines. **[V]**

**How to use these:** they are **benchmarks, not contractual targets**. Best-in-class means top ~20% of respondents and varies by industry, order profile and automation. Meridian should report the metrics with explicit formulas and let customers set targets. See `06-non-functional-requirements.md` §6 for the KPI definitions the product must support.

**Other metrics worth supporting (from WERC's metric set):** line fill rate, order fill rate, orders picked/shipped per hour, backorders %, honeycomb %, distribution cost per unit shipped, inventory days of supply, workforce turnover, cross-trained %, perfect order index. **[V]**

---

## 12. Data standards

### 12.1 GS1 identification

| Standard | What it identifies | Format / use |
|---|---|---|
| **GTIN** | A trade item (product) | 8/12/13/14 digits; encoded in EAN/UPC, ITF-14 or GS1-128 |
| **SSCC** | A logistic unit (pallet, carton, tote) | 18 digits: extension digit + GS1 company prefix + serial reference + check digit; encoded in GS1-128; mandatory on a GS1 Logistic Label |
| **GLN** | A legal entity or physical location | 13 digits; useful for ship-to/plant identification |
| **GS1-128** | A barcode symbology carrying GS1 Application Identifiers | e.g. `(00)` SSCC, `(01)` GTIN, `(02)` contained GTIN, `(37)` count, `(10)` batch/lot, `(17)` expiry, `(410)` ship-to GLN |
| **GS1 DataMatrix / QR** | 2D carriers for the same data | Increasingly used alongside GS1-128 |

**[V]** — GS1 General Specifications, GS1 Logistic Label Guideline, GS1 US SSCC introduction.

### 12.2 Practical implications

1. A WMS should **parse GS1 Application Identifiers** rather than expect users to key lot/expiry manually. Oracle and Microsoft both document multi-field/GS1 barcode handling. **[V]**
2. **SSCC is the natural LPN identifier** for pallets/cartons; even a non-GS1 internal LPN should follow the same "license plate" concept. **[V/I]**
3. **GTIN is not a SKU.** Multiple GTINs (case, pack, each) can map to one SKU; the mapping is master data. **[I]**
4. **Label printing** must support ZPL (Zebra), PDF and browser printing, with templates per label type (location, LPN, carton, pallet, shipping). **[V/I]**
5. **Barcode quality** is an operational risk: unscannable or duplicate labels cause more exceptions than missing features. **[I]**

### 12.3 EDI transactions commonly relevant

| EDI | Name | Use |
|---|---|---|
| 850 | Purchase Order | Inbound demand |
| 856 | Advance Ship Notice (ASN) | Inbound pre-receipt, SSCC/GTIN/lot detail |
| 940 | Warehouse Shipping Order | Customer/3PL order to warehouse |
| 945 | Warehouse Shipping Advice | Confirmation of shipment |
| 947 | Warehouse Inventory Adjustment | Count/adjustment advice |
| 846 | Inventory Inquiry/Advice | Stock visibility |
| 810 | Invoice | Financial (ERP, not WMS) |

**[V]** GS1 and 3PL/warehouse sources reference ASN (856), 940 and 945; **[I]** for the full mapping.

---

## 13. Implementation and failure factors

Evidence from the 2026 MMH survey and industry sources:

- **Top purchase obstacles:** TCO (32%), compatibility (31%), user acceptance (30%), integration (29%), lack of resources (28%), funding (24%), performance (23%), legacy compatibility (21%). **[V]**
- **WMS age:** 32% of surveyed companies had a WMS for 5–10 years, 27% for 1–5 years, 18% for 10–15 years, 14% for 15+ years. **[V]**
- **AI adoption:** 26% using AI in 2026 (up from 19% in 2025), 29% evaluating. **[V]**
- **Customisation risk:** vendor-specific customisation can become a reimplementation; usability problems raise training cost. **[V]**
- **Receiving weakness:** pre-scheduling and external communication are common shortfalls. **[V]**

**Failure patterns to design against [I]:**

1. Master data loaded once and never governed (duplicate SKUs, invalid locations, missing dimensions).
2. Go-live with every feature enabled, so supervisors cannot distinguish critical from optional.
3. Barcode/label hardware not validated before go-live.
4. No plan for cutover stock accuracy (opening balance counts).
5. Integration built as a one-off script rather than a monitored contract.
6. No exception playbook, so staff invent workarounds outside the system.
7. Over-configuration: hundreds of rules nobody can explain or test.
8. Training focused on screens rather than process and exceptions.

These become explicit MVP constraints in `08-mvp-definition.md` and `decisions/07-assumptions-and-decisions.md`.

---

## 14. Implications for Meridian WMS

1. **Own the four walls, not the ERP.** Inventory quantities and physical execution are the product; financial valuation, tax and general ledger stay external (PD-08).
2. **Manual-first, barcode-verified.** The highest-value mid-market capability is directed work with scan validation, not automation orchestration.
3. **The inventory model is the product.** SKU + location + LPN + lot/serial + status + transaction ledger must be correct before any UI polish matters.
4. **Exception handling is a differentiator.** Short picks, damage, missing stock, no putaway location and cancellations must be first-class flows.
5. **Multi-warehouse from day one.** It is cheap to model early and expensive to retrofit; even single-site customers grow or hold overflow stock.
6. **Mixed order profiles.** One warehouse may ship pallets, cases and parcels; allocation, wave and pack must not assume a single channel.
7. **Configuration over customisation.** Putaway, allocation, replenishment, counting and numbering rules must be configurable and testable.
8. **Integration is a feature.** Stable IDs, idempotent APIs, an outbox/event log and visible sync errors are required for credibility.
9. **WERC-aligned metrics.** Dashboards should use standard formulas so customers can benchmark rather than invent definitions.
10. **GS1-aware, not GS1-dependent.** Parse GS1 AIs and support SSCC, but allow internal barcodes and non-GS1 suppliers.
11. **Lot/serial/expiry are mainstream, not niche.** Food, beverage, pharma-adjacent, cosmetics, electronics and apparel all need some combination.
12. **3PL is a separate product.** Multi-client ownership, rate cards and client portals add substantial complexity; defer to Phase 3 while reserving the ownership dimension in the data model.
13. **Automation is an integration, not an MVP.** Design seams; do not build WES/WCS.
14. **Usability is a competitive weapon.** Mid-market buyers cite user acceptance as a top obstacle; scanner flows must be fast, legible and forgiving.
15. **Do not compete on feature count.** Compete on time-to-value, operational fit and total cost of ownership.

---

## 15. Source register

All URLs accessed 2026-12-06 unless noted. Vendor pages are public marketing/documentation, not independent evaluations.

### Analyst and market research

1. Gartner, *Magic Quadrant for Warehouse Management Systems*, Simon Tunstall, Dwight Klappich, Rishabh Narang, Federica Stufano, 1 May 2025, ID G00816799. Public abstract: https://www.gartner.com/en/documents/6411575
2. Publicly posted reprint excerpt (used for market definition, mandatory/common features, vendor context): https://openbase.pages.dev/docs/2025/warehouse-management-systems.pdf (PDF; text accessed via search index)
3. SAP News, "SAP Named a Leader in 2025 Gartner Magic Quadrant for WMS", 9 May 2025: https://news.sap.com/2025/05/sap-leader-gartner-magic-quadrant-warehouse-management-systems
4. Oracle press release, "Oracle Named a Leader ... for 10th Consecutive Year", 22 May 2025: https://www.oracle.com/news/announcement/oracle-named-a-leader-in-2025-gartner-magic-quadrant-for-warehouse-management-systems-2025-05-22/
5. Manhattan press release, "17x Leader in Gartner Magic Quadrant for WMS", 8 May 2025: https://www.manh.com/about-us/newsroom/press-releases/17x-gartner-mq-wms-leader
6. Blue Yonder press release, "Named a Leader ... for 14th Time", 19 May 2025: https://media.blueyonder.com/blue-yonder-named-a-leader-in-the-2025-gartner-magic-quadrant-for-warehouse-management-systems-report-for-14th-time-in-a-row
7. Made4net, "2025 Gartner WMS Magic Quadrant: Key Takeaways": https://made4net.com/knowledge-center/2025-gartner-wms-magic-quadrant-insights
8. K2S, "Choosing The Right WMS", 21 May 2025: https://www.k2s.com/insights/choosing-the-right-wms

### Vendor product documentation

9. SAP, SAP Extended Warehouse Management product page: https://www.sap.com/products/scm/extended-warehouse-management.html
10. Oracle, Oracle Warehouse Management data sheet: http://oracle.com/a/ocom/docs/applications/scm/warehouse-management-cloud-ds.pdf
11. Oracle, Oracle Warehouse Management product page: https://www.oracle.com/scm/logistics/warehouse-management
12. Oracle, *Warehouse Management Cloud Online Help* (receiving, putaway, picking, cycle count): https://docs.oracle.com/en/cloud/saas/warehouse-management/26d/owmol/online-help.pdf
13. Oracle, "Cycle Count Triggers" (Release 26C): https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/cycle-count-triggers.html
14. Oracle, "Opportunistic Cycle Count" (Release 26C): https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmol/opportunistic-cycle-count.html
15. Manhattan Associates, Warehouse Management product page: https://www.manh.com/solutions/supply-chain-management-software/warehouse-management
16. Blue Yonder, Warehouse Management Solution: https://blueyonder.com/solutions/warehouse-management
17. Infor, Infor WMS product page: https://www.infor.com/solutions/scm/warehouse-management
18. Microsoft Learn, "Warehouse management overview" (Dynamics 365 Supply Chain Management), updated 2026-09-14: https://learn.microsoft.com/en-us/dynamics365/supply-chain/warehousing/warehouse-management-overview
19. Odoo, Inventory features: https://www.odoo.com/app/inventory-features
20. Odoo, Licenses (Community LGPLv3 / Enterprise proprietary): https://www.odoo.com/documentation/18.0/legal/licenses.html
21. Tecsys, Warehouse Management System: https://www.tecsys.com/solutions/warehouse-management/
22. Made4net, Warehouse Management System: https://made4net.com/warehouse-management-system/

### Industry associations, standards and benchmarks

23. WERC, "WERC Releases 2025 DC Measures Report", 5 June 2025: https://werc.org/news/702949
24. WERC, Benchmarking Overview: https://werc.org/page/ASSESS-Benchmarking_Overview
25. WERC, "WERC's 2026 DC Measures Report Delivers Benchmarks for an Industry at an Inflection Point": https://werc.org/news/727406
26. Hyster-Yale, "Benchmarking and improving distribution center metrics" (2025 WERC summary), PDF: https://www.yale.com/globalassets/coms/yale/north-america/documents/white-papers/0000ybc0wp001_e_en-us_benchmarking-and-improving-dc-metrics.pdf
27. Hyster-Yale, "Top 12 distribution center metrics" infographic, PDF: https://www.yale.com/globalassets/coms/yale/north-america/documents/white-papers/snack-drawer/YALE-1520_WERC-DC-Metrics-infographic.pdf
28. GS1, GS1 Logistic Label Guideline: https://www.gs1.org/standards/gs1-logistic-label-guideline/current-standard
29. GS1 US, "An Introduction to the Serial Shipping Container Code (SSCC)", PDF: https://documents.gs1us.org/adobe/assets/deliver/urn%3Aaaid%3Aaem%3A494e625b-e1d8-4bbd-a1be-5918879cfc3d/An-Introduction-to-the-Serial-Shipping-Container-Code-SSCC.pdf
30. GS1 US, "Identify Logistic Units with SSCC": https://www.help.gs1us.org/about-the-serial-shipping-container-code-sscc
31. GS1 General Specifications, Release 26.0: https://ref.gs1.org/standards/genspecs/26.0.0
32. GS1 Canada, "Barcoding Basics for General Distribution and Logistic Units", PDF: https://gs1ca.org/documents/standards/Barcoding-Basics-for-Shipping-Containers.pdf

### Trends, trade press and market context

33. ARC Advisory Group, "Warehouse Management Systems Market Reshaped by AI and Agentic Capabilities", 6 Oct 2026: http://www.arcweb.com/press/warehouse-management-systems-market-reshaped-ai-agentic-capabilities
34. ARC Advisory Group, "The Digital Backbone of the Warehouse: Trends Shaping the 2026 WMS Market", 29 May 2026: https://www.arcweb.com/blog/digital-backbone-warehouse-trends-shaping-2026-wms-market
35. ARC Advisory Group, "Mapping the 2026 Warehouse Management Systems Market", 16 Oct 2026: http://www.arcweb.com/blog/mapping-2026-warehouse-management-systems-market
36. Logistics Viewpoints, "The Digital Backbone of the Warehouse", 20 Jul 2026: http://logisticsviewpoints.com/2026/07/20/the-digital-backbone-of-the-warehouse-trends-shaping-the-2026-wms-market
37. Logistics Viewpoints, "The Changing Role of Warehouse Management Systems", 1 Dec 2026: https://logisticsviewpoints.com/2026/12/01/the-changing-role-of-warehouse-management-systems/
38. COGLAS, "WMS Trends 2026: 9 developments you need to know about", 30 Apr 2026: https://www.coglas.com/en/news/wms-trends-2026
39. Modern Materials Handling, "2026 Software Survey: Software stays at the center of the automated warehouse", 1 Jul 2026: https://www.mmh.com/article/2026_software_survey_software_stays_at_the_center_of_the_automated_warehouse/warehouse
40. Manhattan, "2026 Gartner Magic Quadrant for Warehouse Management Systems" summary, 4 May 2026: https://www.manh.com/our-insights/resources/research-reports/gartner-magic-quadrant-warehouse-management-systems
41. Clarus WMS, "Future of Warehouse Management Systems: WMS Trends for 3PLs", updated Nov 2026: https://claruswms.ai/de/future-of-warehouse-management-systems/
42. Wikipedia, "Warehouse management system" (levels of complexity, market, limitations, references to Bartholdi/Hackman and Faber et al.): https://en.wikipedia.org/wiki/Warehouse_management_system

### Operating models and 3PL requirements

43. Fulfill, "Types of Warehouses: 10 Warehouse Types and Their Functions": https://www.fulfill.com/blog-posts/exploring-the-different-types-of-warehouses
44. Fulfill, "Fulfillment Center vs Distribution Center vs Warehouse", 29 Oct 2026: https://www.fulfill.com/blog-posts/warehouse-vs-fulfillment-center
45. Inbound Logistics, "11 Types of Warehouses: A Complete Guide": https://www.inboundlogistics.com/articles/types-of-warehouses
46. Cleverence, "Types of warehouses in supply chain management", 19 Apr 2026: https://www.cleverence.com/articles/for-business/types-of-warehouses-in-supply-chain-management-4927/
47. Da Vinci, "3PL WMS Requirements Checklist: 120+ Requirements", 9 Nov 2026: https://dvunified.com/wms/3pl-wms-requirements-checklist
48. Extensiv, "3PL Billing: Overview & Best Practices", 25 Aug 2026: https://www.extensiv.com/blog/billing-best-practices-for-3pl-warehouses
49. Generix, "3PL WMS for Multi-Client Operations", 26 Oct 2026: https://www.generixgroup.com/en/blog/3pl-wms-multi-client-edi
50. Xorosoft, "3PL Billing Software Requirements: Buying Guide", 2 Dec 2026: https://xorosoft.com/3pl-billing-software-requirements/
51. Business Software, "3PL Billing Software: Storage, Handling and VAS Billing", 9 Oct 2026: https://www.business-software.com/blog/3pl-billing-software

### Academic / educational

52. Bartholdi, J.J. & Hackman, S.T., *Warehouse Science* (free textbook), Georgia Tech: https://www.warehouse-science.com/
