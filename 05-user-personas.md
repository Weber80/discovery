# 05 — User Personas

| Field | Value |
|---|---|
| Document | User personas |
| Version | 1.0 |
| Date | 2026-12-06 |
| Personas | 14 |
| Status | Draft for Product Owner review |
| Evidence | Derived from documented warehouse roles (industry research §6), WERC metric ownership, vendor role models and professional inference. **No primary interviews were conducted**; these are working hypotheses to validate in discovery interviews. |

> **How to use this document.** Each persona states what the person is trying to achieve, what makes the job hard, what they must be allowed to do in the product, what device they use, and how success is measured. Personas are not job descriptions; they are design and permission inputs. Where a persona is marked **P2**, it does not need to be served at MVP go-live.

---

## 1. Persona map

| ID | Persona | Segment role | Primary device | MVP? |
|---|---|---|---|---|
| P01 | Warehouse Manager | Management | Desktop / tablet | Yes |
| P02 | Operations Supervisor | Management | Desktop + tablet + scanner | Yes |
| P03 | Receiving Clerk | Operational | Handheld scanner / tablet | Yes |
| P04 | Quality Inspector | Operational/specialist | Tablet + scanner | Yes |
| P05 | Putaway Operator / Forklift Driver | Operational | Vehicle-mount / handheld | Yes |
| P06 | Picker | Operational | Handheld / wearable | Yes |
| P07 | Packer | Operational | Pack station PC + scanner | Yes |
| P08 | Shipping Coordinator | Operational | Desktop + scanner | Yes |
| P09 | Inventory Controller | Specialist | Desktop + scanner | Yes |
| P10 | Purchasing / Procurement | Office | Desktop | Yes (light) |
| P11 | Customer Service | Office | Desktop | Yes |
| P12 | System Administrator | Technical | Desktop | Yes |
| P13 | Executive / Analyst | Management | Desktop / mobile read-only | Yes (read-only) |
| P14 | 3PL Client User | External | Desktop portal | P3 |

---

## 2. Operational personas

### P01 — Warehouse Manager ("Dana")

**Profile.** 38, 12 years in distribution, manages one site with 45 staff across two shifts. Accountable for service level, labour cost, inventory accuracy and safety. Reports to a regional operations director.

**A day looks like.** Reviews overnight exceptions and today's workload; joins the shift handover; checks dock-to-stock and cut-off risk; investigates a customer complaint about a short shipment; approves a large stock adjustment; reviews labour hours and overtime; prepares a weekly KPI pack.

**Goals.**
- Hit on-time shipment and inventory accuracy targets without overtime.
- Know by 09:00 whether today will fail, and why.
- Trust the numbers enough to stop keeping a shadow spreadsheet.
- Prove performance to the regional director and to customers.
- Reduce the time spent firefighting.

**Pains.**
- Learns about problems at the end of the shift or from a customer.
- Cannot tell whether a short shipment was a pick error, a stock error or a receiving error.
- Labour and volume are not connected; staffing is set by habit.
- Different reports give different numbers.
- Approvals happen by phone and leave no trail.

**Key tasks.** Review dashboard and exceptions; approve adjustments/holds above threshold; monitor KPI trends; manage capacity and labour; investigate escalations; export reports; configure nothing (requests changes via administrator).

**Modules.** M01, M02, M09, M16, M17, M29, M39, plus read access to all operational modules.

**Permissions.** Read all warehouse data; approve adjustments/holds/count variances above threshold; view labour and cost metrics; export reports; no configuration, no user administration.

**Devices.** Desktop for analysis; tablet for floor walk; occasionally scans to test a problem.

**Success measures.** On-time shipment ≥ target; inventory accuracy ≥ target; overtime < target; time-to-answer a customer query < 5 minutes; exception ageing down.

**Design implications.** Needs exception-centric, drillable, trustworthy views more than data entry. Must be able to see *why* a number is what it is. Approval queues must be fast and mobile-friendly.

**Quote.** "Don't show me a warehouse map. Show me what will be late today and who owns it."

---

### P02 — Operations Supervisor ("Marco")

**Profile.** 31, promoted from picking, runs the day shift. Allocates work, moves people between zones, resolves exceptions, trains new starters. Lives on a tablet and a radio.

**A day looks like.** Releases waves; assigns pickers; checks replenishment; handles a stock-not-found; decides whether to short-ship or hold an order; reassigns a putaway operator; approves an override; hands over open issues.

**Goals.**
- Keep work flowing and people busy without bottlenecks.
- Meet cut-offs without sacrificing accuracy.
- Resolve exceptions before they become customer problems.
- Know the state of every order and receipt without asking.

**Pains.**
- Work is released in one system and tracked on a whiteboard.
- Cannot see who is doing what right now.
- A single missing item blocks a whole order.
- Overrides are verbal and untraceable.
- Reassigning work means editing several lists.

**Key tasks.** Release waves; assign/reassign tasks; monitor progress; override putaway/allocation with reason; approve short picks and substitutions; trigger counts; request replenishment; escalate to manager.

**Modules.** M01, M02, M18, M25, M28, M31, M32, M33, M34, M35, M37; read M39.

**Permissions.** All operational actions in assigned warehouses; override within limits; cannot change configuration or approve own high-value adjustments; can approve another user's count variance within limit.

**Devices.** Tablet (primary), desktop (wave planning), handheld scanner (floor checks).

**Success measures.** Wave completion on time; picker idle time; exception resolution time; short-pick rate; overtime.

**Design implications.** Needs a live work board, bulk assignment, and one-tap exception resolution. Mobile must support the same actions as desktop for overrides.

**Quote.** "If I have to walk to a PC to fix it, it won't get fixed until the shift is over."

---

### P03 — Receiving Clerk ("Aisha")

**Profile.** 26, two years' experience, receives 15–40 deliveries a day. Fast, practical, suspicious of systems that slow her down. Often trains agency staff.

**A day looks like.** Checks in trucks; matches paperwork; scans pallets; captures lot and expiry; records damage; prints labels; routes to QC; closes receipts.

**Goals.**
- Unload and receive accurately without a queue at the dock.
- Capture lot/expiry without typing.
- Record a supplier problem once and have it stick.
- Finish the receipt before the driver needs to leave.

**Pains.**
- Supplier labels that do not scan or do not match the PO.
- Being asked for the same information twice.
- Systems that require a mouse.
- Unclear what to do with an over-delivery or an unknown item.
- Poor connectivity at the dock door.

**Key tasks.** Check in; scan ASN/PO/GTIN; capture quantity/lot/expiry/serial; record damage/discrepancy; create/print LPN; complete receipt; start QC/putaway.

**Modules.** M06, M12, M13, M14, M15, M22, M23, M24 (handoff).

**Permissions.** Create receipts and LPNs; capture discrepancies; no over-receipt beyond tolerance; no adjustment; no master-data edit; can raise master-data tasks.

**Devices.** Rugged handheld with keyboard wedge; tablet at dock; label printer.

**Success measures.** Dock-to-stock time; receipt accuracy; rework rate; lines received per hour.

**Design implications.** Large scan targets, minimal taps, no free-text where a scan can work, resumable drafts, clear exception buttons. Must work one-handed with gloves.

**Quote.** "I don't mind scanning. I mind scanning the same thing three times because the screen lost it."

---

### P04 — Quality Inspector ("Lena")

**Profile.** 34, food-safety background, inspects incoming and returned goods. Authorised to accept, reject or quarantine. Reports to the manager but must be independent of receiving.

**A day looks like.** Works the inspection queue; samples; checks documents; measures; records results; dispositions; investigates a supplier failure; signs off a recall impact list.

**Goals.**
- Stop bad stock entering sellable inventory.
- Make defensible, evidence-backed decisions.
- Keep inspection from becoming a bottleneck.
- Trace a problem lot quickly.

**Pains.**
- Paper checklists and photos in a phone gallery.
- Pressure to "just accept it" without a record.
- No easy way to see a supplier's history.
- Recall investigations take days.

**Key tasks.** Inspect; record results; accept/reject/partial; quarantine; raise NCR; request rework; release after rework; run trace/recall reports.

**Modules.** M13, M15, M16, M20, M24, M37.

**Permissions.** Apply/release holds within policy; accept/reject QC; cannot override own failed inspection above threshold; can view supplier history; can export trace reports.

**Devices.** Tablet with camera; handheld scanner.

**Success measures.** First-pass yield; inspection cycle time; recall investigation time; audit findings.

**Design implications.** Checklist-driven, evidence capture, clear disposition paths, automatic next step (putaway/hold/scrap). Must be fast enough that QC is not skipped.

**Quote.** "If the evidence isn't captured at the moment, it didn't happen."

---

### P05 — Putaway Operator / Forklift Driver ("Tomas")

**Profile.** 45, 15 years on forklifts, moves pallets all shift. Uses a vehicle-mounted terminal or handheld. Minimal patience for typing.

**A day looks like.** Picks up putaway tasks; drives to the suggested location; scans pallet and location; confirms; handles a full location; moves stock between zones when asked.

**Goals.** Get pallets off the dock and into the right place, first time.
**Pains.** Being sent to a full location; unclear directions; terminals that lose the task; having to write things down.
**Key tasks.** Claim task; scan LPN; drive; scan location; confirm; request alternative location.
**Modules.** M04, M06, M12, M25, M27, M28.
**Permissions.** Execute moves and putaway; cannot override to invalid location without supervisor; cannot adjust stock.
**Devices.** Vehicle-mounted terminal; rugged handheld.
**Success measures.** Putaway tasks per hour; first-time-right putaway; dock-to-stock.
**Design implications.** Very large text, few screens, persistent task context, audible confirmation, resilient to network drops.
**Quote.** "Tell me the aisle, the bay and the level. Don't tell me the story."

---

### P06 — Picker ("Jae")

**Profile.** 24, picks 600–900 lines a shift in a mixed B2B/B2C warehouse. Paid hourly, monitored on lines per hour but cares about not making mistakes.

**A day looks like.** Opens task list; picks by location sequence; scans location, item and quantity; handles a missing item; requests replenishment; hands tote to pack.

**Goals.** Hit rate without errors; avoid walking to empty locations; finish the wave.
**Pains.** Stock not where the system says; unclear quantity; scanner lag; being blamed for a stock error that was a receiving error.
**Key tasks.** Pick; short pick with reason; report stock not found; request replenishment; scan to tote.
**Modules.** M06, M12, M18 (trigger), M28, M33.
**Permissions.** Execute picks; report exceptions; cannot allocate, adjust or override.
**Devices.** Handheld or wearable scanner; cart-mounted tablet.
**Success measures.** Lines per hour; pick accuracy; short-pick rate; travel distance.
**Design implications.** Single-task focus, huge scan fields, instant feedback, no navigation menus, one-tap exception reasons. Must handle gloves and noisy environments.
**Quote.** "Just tell me where to go next and let me scan."

---

### P07 — Packer ("Priya")

**Profile.** 29, packs at a station with a PC, scanner and printer. Handles parcel and case orders. Checks contents against the order and packs for safe transit.

**A day looks like.** Scans tote; verifies items; chooses carton; packs; prints slip and label; hands to staging; deals with a missing item or a damaged unit.
**Goals.** Zero wrong/missing items; pack fast enough for cut-off; avoid reprints.
**Pains.** Items missing from the tote; unclear packaging instructions; printer jams; having to re-key addresses.
**Key tasks.** Verify contents; pack; label; record carton; report discrepancy; reprint.
**Modules.** M06, M12, M30 (read), M34, M36 (P2).
**Permissions.** Pack and label; no pick changes; can report exceptions; reprint with reason.
**Devices.** Pack-station PC, handheld scanner, label printer, scale (P2).
**Success measures.** Pack accuracy; units per hour; cartons per order; label reprint rate.
**Design implications.** Keyboard-first, scan-first, visible order context, immediate discrepancy handling, printer status.
**Quote.** "If the tote and the screen disagree, I need to stop and fix it — not guess."

---

### P08 — Shipping Coordinator ("Owen")

**Profile.** 41, manages the dock, carriers and dispatch. Knows every driver and cut-off. Accountable for on-time shipment and documentation.

**A day looks like.** Builds loads; stages orders; checks carrier cut-offs; scans cartons onto trucks; confirms shipments; handles a missing carton or a late carrier; closes manifests.

**Goals.** Every order on the right truck, on time, with correct paperwork.
**Pains.** Cartons missing at load; carrier portals and re-keying; shipments marked shipped but left behind; no proof when a customer disputes.
**Key tasks.** Stage; build load; load scan; confirm shipment; print documents; handle exceptions; manifest (P2).
**Modules.** M30, M34, M35, M36 (P2), M37 (return labels).
**Permissions.** Ship confirm; staging/load; reprint with reason; cannot change order contents after pack.
**Devices.** Desktop, handheld scanner, printer.
**Success measures.** On-time shipment; load accuracy; documentation errors; dock dwell.
**Design implications.** Load-level view, completeness checks, offline-tolerant ship confirmation, clear cut-off warnings.
**Quote.** "Once the truck leaves, the only thing that matters is what the system says was on it."

---

### P09 — Inventory Controller ("Sofia")

**Profile.** 36, owns stock accuracy. Runs cycle counts, investigates variances, manages holds and adjustments, prepares for audit. Half desk, half floor.

**A day looks like.** Works the count queue; investigates a variance; approves/rejects counts; processes adjustments; reviews negative-attempt and adjustment trends; runs a trace; prepares an audit sample.
**Goals.** Keep inventory accuracy high; find root causes, not just fix numbers; survive audits.
**Pains.** Counts on paper; no history of why a location is wrong; adjustments with no reason; blame without evidence; slow trace.
**Key tasks.** Plan counts; count; review variance; approve/reject; adjust; hold/release; trace; export audit evidence.
**Modules.** M09, M11, M13, M14, M16, M17, M18, M19 (P2), M20, M39.
**Permissions.** Create counts and adjustments; approve within threshold; apply holds; view audit; cannot approve own above-threshold adjustment.
**Devices.** Desktop + handheld.
**Success measures.** Inventory accuracy; count completion; variance rate; adjustment value; audit findings.
**Design implications.** Strong filtering, variance explanation, reason analytics, evidence export, clear segregation of duties.
**Quote.** "I don't want to fix the number. I want to know why it was wrong."

---

## 3. Office and specialist personas

### P10 — Purchasing / Procurement ("Ravi")

**Profile.** 43, buys from 120 suppliers. Cares about availability, lead time and supplier performance. Uses the WMS only for inbound demand and receiving outcomes.

**Goals.** Avoid stockouts and overstock; know what is late; hold suppliers accountable.
**Pains.** No visibility of what actually arrived vs ordered; receiving discrepancies arrive late; supplier scorecards built manually.
**Key tasks.** Create/amend POs; view receipts and discrepancies; review supplier performance; resolve blind receipts.
**Modules.** M05 (read), M21, M23 (read), M24 (read), M39.
**Permissions.** Create/amend POs; view receipts/QC; no stock adjustment; no warehouse execution.
**Devices.** Desktop.
**Success measures.** PO on-time/in-full; receipt discrepancy rate; stockout rate; supplier lead-time accuracy.
**Design implications.** Simple PO entry/import, clear receipt status, discrepancy alerts, supplier scorecard.
**Quote.** "I need to know what actually turned up, not what the supplier promised."

---

### P11 — Customer Service ("Nina")

**Profile.** 27, handles 80 customer contacts a day. Needs order status, stock availability, delivery dates, returns and complaints.

**Goals.** Answer without asking the warehouse; resolve returns quickly; avoid promising what cannot ship.
**Pains.** Putting customers on hold while calling the floor; conflicting status; no traceability for "where is my order"; returns without visibility.
**Key tasks.** Create/amend orders; place holds; check allocation/stock; create RMAs; view shipment/tracking; escalate exceptions.
**Modules.** M11 (read), M20, M30, M31 (read), M35 (read), M37.
**Permissions.** Create orders/RMAs; hold/release order (not stock); view stock availability; cannot adjust stock or override warehouse rules.
**Devices.** Desktop.
**Success measures.** First-contact resolution; order status accuracy; return cycle time; customer satisfaction.
**Design implications.** One customer view across orders, shipments, returns and stock; clear dates; no internal jargon.
**Quote.** "The customer doesn't care which bin it's in. They care when it arrives."

---

### P12 — System Administrator ("Eli")

**Profile.** 30, IT/operations hybrid, manages users, configuration, integrations and the implementation. Not a developer but comfortable with APIs and CSV.

**Goals.** Keep the system secure and correct; onboard users and sites quickly; diagnose integration failures; avoid custom code.
**Pains.** Configuration spread across screens; no audit of changes; integrations fail silently; user access reviews are manual.
**Key tasks.** Manage users/roles; configure warehouses/rules; monitor integrations; import master data; review audit; manage labels/printers.
**Modules.** M03, M04, M05, M06, M08, M09, M10, M40.
**Permissions.** Full configuration and user administration; no operational overrides unless also granted an operational role (segregation).
**Devices.** Desktop.
**Success measures.** Time to onboard a site; access-review findings; integration uptime; configuration incidents.
**Design implications.** Guided setup, validation, change history, integration health, import error reports, safe defaults.
**Quote.** "I should be able to add a warehouse without raising a change request."

---

### P13 — Executive / Analyst ("Grace")

**Profile.** 49, regional operations director or analyst. Needs cross-site performance and trends, not transactions.

**Goals.** Compare sites; spot systemic issues; forecast capacity; report to the board.
**Pains.** Inconsistent definitions; stale data; too much detail; no export to BI.
**Key tasks.** View cross-site KPIs; drill into outliers; export data; schedule reports (P2).
**Modules.** M01, M39, M40 (export).
**Permissions.** Read-only across sites; export; no operational actions.
**Devices.** Desktop; mobile read-only.
**Success measures.** Time to insight; forecast accuracy; consistency of reported metrics.
**Design implications.** Cross-site comparison, trend lines, benchmark context, export/API, no configuration.
**Quote.** "Give me the same definition of on-time across every site."

---

## 4. External persona

### P14 — 3PL Client User (P3)

**Profile.** A brand or manufacturer storing goods in a 3PL's warehouse. Needs visibility of their own stock, inbound, orders and billing, but must not see other clients.

**Goals.** Know their stock position; submit orders; see receipts; understand charges; resolve disputes.
**Pains.** Email-based stock reports; delayed issue resolution; opaque billing; no self-service.
**Key tasks.** View own stock; submit/cancel orders; view receipts/shipments; download reports; view invoices (P3).
**Modules.** M11 (scoped), M20 (scoped), M30 (scoped), M35 (read), M39 (scoped), 3PL billing (P3).
**Permissions.** Strict client-scoped read/write on own orders; no access to other clients, rates, or warehouse configuration.
**Devices.** Desktop portal.
**Success measures.** Self-service rate; dispute rate; billing accuracy; retention.
**Design implications.** Tenant/client isolation is a hard requirement; simple portal; no internal warehouse jargon; audit of client access.
**Quote.** "I only need to see my goods — and prove that what you billed me for actually happened."

---

## 5. Persona-to-permission matrix

| Capability | P01 Mgr | P02 Sup | P03 Rcv | P04 QC | P05 Put | P06 Pick | P07 Pack | P08 Ship | P09 Inv | P10 Buy | P11 CS | P12 Admin | P13 Exec | P14 3PL |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| View own-warehouse stock | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | scoped |
| View all-warehouse stock | ✓ | – | – | – | – | – | – | – | ✓ | – | – | ✓ | ✓ | – |
| Create PO | – | – | – | – | – | – | – | – | – | ✓ | – | – | – | – |
| Receive | – | ✓ | ✓ | – | – | – | – | – | – | – | – | – | – | – |
| QC disposition | – | – | – | ✓ | – | – | – | – | – | – | – | – | – | – |
| Putaway / move | – | ✓ | – | – | ✓ | – | – | – | ✓ | – | – | – | – | – |
| Adjust stock | – | ✓* | – | – | – | – | – | – | ✓ | – | – | – | – | – |
| Approve adjustment | ✓ | ✓* | – | – | – | – | – | – | ✓* | – | – | – | – | – |
| Apply hold | ✓ | ✓ | – | ✓ | – | – | – | – | ✓ | – | – | – | – | – |
| Release hold | ✓ | ✓ | – | ✓* | – | – | – | – | ✓* | – | – | – | – | – |
| Create order | – | – | – | – | – | – | – | – | – | – | ✓ | – | – | scoped |
| Allocate / release | – | ✓ | – | – | – | – | – | – | – | – | – | – | – | – |
| Pick | – | ✓ | – | – | – | ✓ | – | – | – | – | – | – | – | – |
| Pack | – | ✓ | – | – | – | – | ✓ | – | – | – | – | – | – | – |
| Ship confirm | – | ✓ | – | – | – | – | – | ✓ | – | – | – | – | – | – |
| Create RMA | – | – | – | – | – | – | – | – | – | – | ✓ | – | – | scoped |
| Count | – | ✓ | – | – | – | – | – | – | ✓ | – | – | – | – | – |
| Approve count variance | ✓ | ✓* | – | – | – | – | – | – | ✓* | – | – | – | – | – |
| Configure system | – | – | – | – | – | – | – | – | – | – | – | ✓ | – | – |
| Manage users | – | – | – | – | – | – | – | – | – | – | – | ✓ | – | – |
| Export audit | ✓ | – | – | – | – | – | – | – | ✓ | – | – | ✓ | – | – |
| View cross-site KPIs | ✓ | – | – | – | – | – | – | – | – | – | – | ✓ | ✓ | – |

`*` = within configured threshold and subject to segregation of duties (cannot approve own action).

---

## 6. Persona-derived design principles

1. **Two UX modes, not one.** Task-centric mobile for P03–P08; exception-centric desktop for P01, P02, P09, P12; read-only analytical for P13.
2. **Scan first, type last.** Every operational persona's pain is re-keying. Where a barcode exists, scanning must be the primary path.
3. **Exception buttons are core UI.** Short pick, stock not found, damage, over-receipt and no-location must be one tap from the task, not buried in a menu.
4. **Speed beats feature density on the floor.** A picker should complete a task in a handful of scans. Extra fields must be contextual, not constant.
5. **Managers need provenance.** Every number must drill to the records that produced it, or P01/P09 will not trust it.
6. **Segregation of duties is a product feature.** The counter cannot approve their own variance; the receiver cannot approve their own over-receipt above threshold; the administrator should not silently perform operations.
7. **External users need isolation and plain language.** P14 must never see another client, and must not need to understand internal zone codes.
8. **Resilience matters more than animation.** Warehouse Wi-Fi is imperfect; losing a task loses trust. Drafts must resume; confirmations must be idempotent.

---

## 7. Assumptions to validate in interviews

| ID | Assumption | Risk if wrong |
|---|---|---|
| `PA-01` | Operational users mostly use keyboard-wedge handhelds, not consumer phones | Camera-first UX investment misplaced |
| `PA-02` | Supervisors will use tablets if the same actions are available as desktop | Mobile feature gaps increase escalations |
| `PA-03` | Pickers are measured on lines/hour and accuracy, not on individual gamification | Labour module priorities change |
| `PA-04` | Most target customers have one ERP and one e-commerce/OMS source | Integration scope underestimated |
| `PA-05` | Customers want lot/expiry control even if not legally required | Data-capture burden rejected as too heavy |
| `PA-06` | 3PL is a later market, not the first customer | Product/data model priorities change |
| `PA-07` | English-only UI is acceptable for the first customers | Localisation becomes an MVP blocker |
| `PA-08` | Warehouse managers will accept standard KPI definitions if they can configure targets | Custom-report demand dominates |

These are recorded again with consequences in `decisions/07-assumptions-and-decisions.md`.
