# 04 — Business Workflows

| Field | Value |
|---|---|
| Document | End-to-end business workflows |
| Version | 1.0 |
| Date | 2026-12-06 |
| Workflows | 15 |
| Status | Draft for Product Owner review |
| Related | `../features/03-functional-catalog.md`, `../PRD.md` |

> **Purpose.** The functional catalog says what each module does. This document says how the modules behave *together* over the life of goods, including the exceptions that consume most warehouse labour. Each workflow states starting conditions, the responsible user, the steps, what the system does, what happens to inventory, status transitions, validations, exceptions and the successful outcome.

---

## 1. Workflow conventions

### 1.1 Actors

| Code | Actor |
|---|---|
| `SYS` | System/automated job |
| `RCV` | Receiving clerk |
| `QC` | Quality inspector |
| `PUT` | Putaway operator / forklift driver |
| `SUP` | Operations supervisor |
| `INV` | Inventory controller |
| `CS` | Customer service |
| `PKR` | Picker |
| `PCK` | Packer |
| `SHP` | Shipping coordinator |
| `MGR` | Warehouse manager |
| `ADM` | Administrator |

### 1.2 Inventory state transitions (global)

```mermaid
stateDiagram-v2
    [*] --> IN_TRANSIT: transfer dispatched
    [*] --> QUARANTINE: receipt requiring QC / unknown item / return
    [*] --> AVAILABLE: receipt QC-exempt and put away
    QUARANTINE --> AVAILABLE: QC pass / release
    QUARANTINE --> HOLD: quality hold / recall
    QUARANTINE --> DAMAGED: inspect fail (damage)
    QUARANTINE --> SCRAPPED: dispose
    AVAILABLE --> ALLOCATED: order allocation
    ALLOCATED --> AVAILABLE: deallocation / order cancel
    ALLOCATED --> PICKED: pick confirmed
    PICKED --> AVAILABLE: pick cancelled / returned to stock
    PICKED --> STAGED: packed
    STAGED --> SHIPPED: ship confirmation
    AVAILABLE --> PICKED: ad-hoc pick (non-order)
    AVAILABLE --> HOLD: hold applied
    HOLD --> AVAILABLE: hold released
    AVAILABLE --> DAMAGED: damage recorded
    DAMAGED --> SCRAPPED: disposal
    AVAILABLE --> EXPIRED: expiry date reached
    EXPIRED --> SCRAPPED: disposal
    SHIPPED --> [*]
    SCRAPPED --> [*]
    IN_TRANSIT --> AVAILABLE: transfer received
```

### 1.3 Common validation rules referenced below

| Code | Rule |
|---|---|
| `V-SCAN` | Every scan resolves to exactly one entity; ambiguity blocks |
| `V-WH` | User is authorised for the warehouse |
| `V-QTY` | Quantity > 0 and within tolerance/permission |
| `V-STATUS` | Stock status permits the action |
| `V-CAP` | Destination location capacity and constraints permit the move |
| `V-LOT` | Lot/serial/expiry captured where required and valid |
| `V-IDEM` | Operation is idempotent under retry |

---

## 2. WF-01 — Inbound: PO to receipt

**Goal.** Convert an expected delivery into accurately recorded stock in a receiving or quarantine location.

**Starting conditions.** Supplier and items exist and are active; a PO exists (or blind receipt is enabled); warehouse and dock are open; user has receiving permission.

**Responsible user.** `RCV`, with `SUP` for overrides.

**Trigger.** Truck arrives, or an ASN is scheduled.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `RCV` | Selects the appointment/ASN or scans the PO | Shows expected lines, supplier, quantities, QC flags |
| 2 | `RCV` | Checks in the vehicle: arrival time, seal, trailer, condition | Creates/updates ASN status `CHECKED_IN`; records timestamps |
| 3 | `RCV` | Unloads and scans the first LPN/SSCC or item GTIN | Resolves item; opens receipt line |
| 4 | `RCV` | Enters/confirms quantity, lot, expiry, serials | Validates against PO tolerance and item control flags |
| 5 | `RCV` | Records damage/discrepancy separately, with reason | Creates discrepancy record; separate damaged quantity |
| 6 | `RCV` | Creates LPN and prints label (if not supplier-labelled) | LPN created, label queued, barcode registered |
| 7 | `RCV` | Confirms the line | Posts stock to `RECEIVING` or `QUARANTINE`; ledger entry |
| 8 | `RCV` | Repeats for all lines and pallets | Tracks received vs expected; partial receipt supported |
| 9 | `RCV` | Completes the receipt | Status `RECEIVING → QC_PENDING` or `PUTAWAY_PENDING`; tasks generated |
| 10 | `SYS` | Routes QC-required stock to inspection; others to putaway | Task creation (M24/M25) |

**Inventory changes.**

- On line confirmation: `+received_qty` in receiving/quarantine location, status `QUARANTINE` (if QC) or `AVAILABLE`-pending-putaway in a receiving location.
- Damaged quantity: `+damaged_qty` with `DAMAGED` status (or quarantine pending disposition).
- No stock is created before line confirmation; draft receipt lines are not stock.

**Status transitions.**
`ASN: EXPECTED → CHECKED_IN → RECEIVING → RECEIVED`
`Receipt: DRAFT → RECEIVING → QC_PENDING | PUTAWAY_PENDING → COMPLETE`

**Validations.** `V-SCAN`, `V-WH`, `V-QTY`, `V-LOT`, PO status `APPROVED/SENT/PARTIALLY_RECEIVED`, over-receipt tolerance, duplicate LPN, item active, expiry not already past.

**Exceptions.**

| ID | Situation | Handling | Outcome |
|---|---|---|---|
| `EX-WF01-01` | No PO / blind delivery | Controlled blind receipt to quarantine; purchasing task | Stock quarantined, not sellable |
| `EX-WF01-02` | Over-receipt beyond tolerance | Block; supervisor override with reason | Stock accepted with audit, or rejected |
| `EX-WF01-03` | Unknown item/barcode | Quarantine + master-data task | No putaway to sellable |
| `EX-WF01-04` | Missing lot/expiry on controlled item | Block or quarantine per policy | Data completed before release |
| `EX-WF01-05` | Damaged goods | Record separately, quarantine/damage location | Not available |
| `EX-WF01-06` | Scanner/network failure | Manual entry with supervisor authorisation; resumable draft | No duplicate posting |
| `EX-WF01-07` | Wrong item delivered | Discrepancy + quarantine; notify purchasing | Supplier claim possible |

**Outcome.** Receipt complete; stock exists in a known location with lot/serial/expiry; QC and putaway tasks queued; dock-to-stock clock started.

```mermaid
flowchart TD
  A[ASN / PO] --> B[Check-in]
  B --> C[Scan LPN / GTIN]
  C --> D{Item known?}
  D -- No --> E[Quarantine + master-data task]
  D -- Yes --> F{QC required?}
  F -- Yes --> G[Receipt to quarantine]
  F -- No --> H[Receipt to receiving]
  G --> I[Inspection task]
  H --> J[Putaway task]
  E --> I
  I --> K{Pass?}
  K -- Yes --> J
  K -- No --> L[Hold / RTV / scrap]
  J --> M[Stored stock]
```

---

## 3. WF-02 — Quality inspection and disposition

**Goal.** Decide whether received or returned stock is usable and route it correctly.

**Starting conditions.** A receipt or return has created an inspection task; stock is in quarantine; inspection plan exists or default applies.

**Responsible user.** `QC`; `SUP` for waivers.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `QC` | Opens inspection queue, selects task | Shows item, supplier, quantity, PO, checklist |
| 2 | `QC` | Performs checks (visual, quantity, documentation, measurement, sample) | Captures pass/fail and values |
| 3 | `QC` | Records sample size and defects | Calculates pass/fail per plan (P2 AQL; MVP checklist) |
| 4 | `QC` | Decides disposition: accept, partial, reject, RTV, scrap, rework | Validates disposition against result |
| 5 | `QC` | Confirms | Posts status changes; creates putaway or hold/disposal tasks |
| 6 | `SYS` | Notifies purchasing on rejection; updates supplier score | NCR created |

**Inventory changes.** Accepted quantity moves `QUARANTINE → AVAILABLE` in place (still in quarantine location until putaway). Rejected quantity stays `QUARANTINE`/`HOLD` or moves to `DAMAGED`. Partial acceptance splits the stock record by condition.

**Status transitions.** `Inspection: OPEN → IN_PROGRESS → PASSED | FAILED | PARTIAL`; receipt `QC_PENDING → QC_COMPLETE`.

**Validations.** All mandatory checks completed; disposition permitted for role; partial quantities sum to received quantity; no acceptance of expired stock.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF02-01` | No inspection resource | Stock remains quarantine; ageing alert |
| `EX-WF02-02` | Inconclusive sample | Escalate; increase sample or reject per policy |
| `EX-WF02-03` | No plan for item | Default plan or manual inspection with reason |
| `EX-WF02-04` | Inspector wants to waive own failure | Blocked above threshold; second approver required |
| `EX-WF02-05` | Supplier disputes rejection | NCR evidence retained; stock stays held |

**Outcome.** Stock is either released to putaway, held, returned to vendor or scrapped, with an auditable inspection record.

---

## 4. WF-03 — Directed putaway

**Goal.** Move received stock to the best valid storage location and confirm it by scan.

**Starting conditions.** Receipt/QC complete; stock in receiving/quarantine; locations exist with capacity and constraints; putaway rules configured.

**Responsible user.** `PUT`; `SUP` for override.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `SYS` | Generates putaway task(s) | Suggests location with rule trace |
| 2 | `PUT` | Claims task | Task `ASSIGNED` |
| 3 | `PUT` | Scans LPN/stock | Verifies contents match task |
| 4 | `PUT` | Scans suggested location | Validates location, capacity, mixing, zone |
| 5 | `PUT` | Confirms quantity | Posts move; task `COMPLETED` |
| 6 | `SYS` | Updates stock location, ledger, capacity | Location occupancy recalculated |

**Inventory changes.** `−qty` from receiving/quarantine; `+qty` at storage location; same status (unless released by QC); LPN location updated atomically.

**Status transitions.** `Putaway task: CREATED → ASSIGNED → IN_PROGRESS → COMPLETED`; stock `QUARANTINE → AVAILABLE` only if QC already released.

**Validations.** `V-SCAN`, `V-CAP`, location active/unblocked, zone allows item (temperature/hazmat), mixing rules, quantity equals task or explicit split.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF03-01` | Suggested location full/blocked | Re-suggest alternative |
| `EX-WF03-02` | No valid location | Exception queue; overflow/hold/cross-dock decision |
| `EX-WF03-03` | Operator scans wrong location | Block; require correct scan or authorised override |
| `EX-WF03-04` | LPN contents mismatch | Block; investigate |
| `EX-WF03-05` | Label unreadable | Manual lookup + confirmation, audit |

**Outcome.** Stock is in a valid storage location, capacity is accurate, and the audit trail links receipt → location.

---

## 5. WF-04 — Order capture, allocation and wave release

**Goal.** Turn demand into specific reserved stock and releasable pick work.

**Starting conditions.** Customer and items active; order confirmed; stock exists; allocation rules configured.

**Responsible user.** `CS`/`SUP`; `SYS` for automatic allocation.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `CS` | Creates/imports order with ship-to and lines | Validates customer, address, items, quantity |
| 2 | `SYS` | Checks holds, cut-off, priority | Order `CONFIRMED` or `ON_HOLD` |
| 3 | `SUP`/`SYS` | Triggers allocation | Selects stock by FEFO/FIFO/lot/location |
| 4 | `SYS` | Reserves stock records | `AVAILABLE → ALLOCATED`; order `ALLOCATED` or partial |
| 5 | `SUP` | Reviews shortage workbench | Sees unallocated lines and reasons |
| 6 | `SUP` | Creates wave (manual or rule) | Groups orders by carrier/route/cut-off/zone |
| 7 | `SUP` | Releases wave | Generates pick tasks in location sequence |
| 8 | `SYS` | Assigns or pools tasks | Picker queue populated |

**Inventory changes.** Allocation: available `−qty`, allocated `+qty`; on-hand unchanged. Release: no quantity change, only task creation.

**Status transitions.** `Order: DRAFT → CONFIRMED → ALLOCATED (partial) → RELEASED`; `Wave: PLANNED → RELEASED → IN_PROGRESS`.

**Validations.** Ship-to present; no hold; stock available; lot/serial requirement satisfiable; idempotent release.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF04-01` | Insufficient stock | Partial allocation + backorder; notify CS |
| `EX-WF04-02` | Required lot unavailable | Hold line; substitution or customer contact |
| `EX-WF04-03` | Allocation races | Retry against fresh availability; never oversubscribe |
| `EX-WF04-04` | Order cancelled after allocation | Deallocate; cancel tasks if released |
| `EX-WF04-05` | Order on credit/address hold | No allocation; CS resolves |

**Outcome.** Every releasable line has reserved physical stock; every unallocated line has an explicit reason and owner.

```mermaid
flowchart LR
  O[Order confirmed] --> H{Hold?}
  H -- Yes --> OH[On hold / CS task]
  H -- No --> A[Allocate by FEFO/FIFO]
  A --> S{Enough stock?}
  S -- Yes --> AL[Fully allocated]
  S -- No --> P[Partial + backorder]
  AL --> W[Wave planning]
  P --> W
  W --> R[Release pick tasks]
```

---

## 6. WF-05 — Picking, short pick and stock-not-found

**Goal.** Retrieve exactly the allocated stock, verified at the point of pick, and handle the two dominant exceptions.

**Starting conditions.** Wave released; tasks assigned/pooled; picker logged in with warehouse scope; locations and stock accurate (or not — that is the exception).

**Responsible user.** `PKR`; `SUP` for overrides.

**Steps (happy path).**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `PKR` | Opens task list | Shows tasks in pick sequence |
| 2 | `PKR` | Scans location | Validates location matches task |
| 3 | `PKR` | Scans item/LPN | Validates SKU, lot, serial |
| 4 | `PKR` | Enters/confirms quantity | Validates ≤ allocated |
| 5 | `PKR` | Scans destination tote/carton (batch/zone) | Assigns picked stock to container |
| 6 | `SYS` | Posts pick | `ALLOCATED → PICKED`; ledger entry |
| 7 | `PKR` | Next task | Task list updated |

**Short pick.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `PKR` | Finds less than instructed | Enters actual quantity, selects reason |
| 2 | `SYS` | Posts picked quantity; leaves remainder | `ALLOCATED → PICKED` for actual; remainder deallocated |
| 3 | `SYS` | Creates shortage/backorder exception; triggers count task | Supervisor alert; order line partially fulfilled |
| 4 | `SUP` | Decides reallocate, substitute, split or backorder | Order updated |

**Stock not found.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `PKR` | Cannot find stock at location | Reports "stock not found" with location |
| 2 | `SYS` | Blocks task; creates count task and exception | Location flagged; alert to supervisor |
| 3 | `INV` | Counts location | Variance review (WF-08) |
| 4 | `SUP` | Reallocates remainder to another location or backorders | Order continues or waits |

**Inventory changes.** Pick: allocated `−qty`, picked `+qty` (on-hand unchanged until ship). Short pick: only actual quantity picked; remainder returns to `AVAILABLE`. Stock not found: no quantity change until count/adjustment.

**Status transitions.** `Pick task: CREATED → ASSIGNED → IN_PROGRESS → PICKED | SHORT`; order `PICKING → PICKED (partial)`.

**Validations.** `V-SCAN`, `V-STATUS` (allocated, not held), lot matches allocation, serial scanned, quantity ≤ allocated, destination container open.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF05-01` | Short pick | Reason, partial pick, backorder/reallocate |
| `EX-WF05-02` | Stock not found | Count task, reallocate, exception |
| `EX-WF05-03` | Wrong item at location | Do not pick; flag, count, investigate |
| `EX-WF05-04` | Damaged item | Pick good units; quarantine damaged |
| `EX-WF05-05` | Scanner failure | Manual confirmation with supervisor auth |
| `EX-WF05-06` | Task cancelled mid-pick | Return picked stock; audit |
| `EX-WF05-07` | Duplicate confirmation | Idempotent; no double pick |

**Outcome.** Picked stock is physically and digitally in the right container, traceable to order and lot/serial, with every exception recorded.

---

## 7. WF-06 — Packing, staging and shipping

**Goal.** Verify, package, label and dispatch the shipment, and record the exact moment stock leaves the warehouse.

**Starting conditions.** Order picked; pack station available; carrier/service known; shipping data complete.

**Responsible user.** `PCK`, `SHP`; `SUP` for exceptions.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `PCK` | Scans order/tote | Shows expected items and quantities |
| 2 | `PCK` | Scans each item/serial | Verifies contents; blocks mismatch |
| 3 | `PCK` | Selects carton, packs, records carton | Carton created with contents |
| 4 | `PCK` | Prints packing slip and carton label | Documents generated; label registered |
| 5 | `PCK` | Confirms pack | Order/tote `PACKED`; staging task |
| 6 | `SHP` | Scans carton to staging lane | Validates lane/route |
| 7 | `SHP` | Builds load; scans each carton onto vehicle | Completeness check |
| 8 | `SHP` | Confirms shipment: carrier, vehicle, seal, time | Stock `STAGED → SHIPPED`; documents finalised |
| 9 | `SYS` | Emits shipment event/webhook; updates order | Order `SHIPPED`; tracking stored |

**Inventory changes.** Pack: `PICKED → STAGED` (per carton). Ship: `STAGED → SHIPPED`; on-hand `−qty`; ledger entry. No change at staging beyond status/location.

**Status transitions.** `Order: PICKED → PACKED → STAGED → SHIPPED`; `Shipment: PACKING → PACKED → STAGED → LOADED → SHIPPED`.

**Validations.** All picked items verified; packed ≤ picked; carton single-shipment; label matches address/service; load complete before close; idempotent ship confirmation.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF06-01` | Item missing at pack | Locate, replenish, re-pick or short-ship |
| `EX-WF06-02` | Extra item | Hold, investigate, do not ship |
| `EX-WF06-03` | Wrong item/serial | Remove, correct, re-verify |
| `EX-WF06-04` | Label/printer failure | Alternate printer; block staging until labelled |
| `EX-WF06-05` | Carton missing at load | Block close; locate or short-ship |
| `EX-WF06-06` | Cut-off missed | Hold, notify, rebook |
| `EX-WF06-07` | System down at dispatch | Controlled offline record + reconciliation |

**Outcome.** Shipment is complete, labelled, loaded and recorded; stock is off on-hand; customer/ERP receives a shipment event.

```mermaid
sequenceDiagram
  participant PKR as Picker
  participant PCK as Packer
  participant SHP as Shipping
  participant SYS as WMS
  PKR->>SYS: Pick confirmed (allocated → picked)
  PCK->>SYS: Scan & verify items
  PCK->>SYS: Pack into carton
  SYS-->>PCK: Packing slip + carton label
  PCK->>SYS: Pack complete (picked → staged)
  SHP->>SYS: Scan to staging lane
  SHP->>SYS: Load scan (carton → vehicle)
  SHP->>SYS: Ship confirm (staged → shipped)
  SYS-->>SHP: Shipment record + tracking
  SYS-->>SYS: Emit shipment event
```

---

## 8. WF-07 — Cycle count and variance adjustment

**Goal.** Verify stock at a location, investigate a difference, and correct it with accountability.

**Starting conditions.** Count plan/schedule exists or a trigger created a task; location accessible; counter assigned.

**Responsible user.** `INV` (counter), `SUP`/`MGR` (approval).

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `SYS`/`INV` | Creates count task (scheduled, random, triggered) | Task with scope, blind expected quantity |
| 2 | `INV` | Scans location/LPN/SKU | Validates task scope |
| 3 | `INV` | Counts and enters quantity | Records count; hides expected |
| 4 | `SYS` | Compares to expected | Within tolerance → auto-accept; above → recount |
| 5 | `INV` | Performs recount (different user if required) | Second count recorded |
| 6 | `SUP` | Reviews variance, reason, evidence | Approve/reject |
| 7 | `SYS` | Posts adjustment | Ledger entry; stock corrected; count `POSTED` |
| 8 | `SYS` | Updates accuracy metrics | Location/SKU accuracy recalculated |

**Inventory changes.** On posting: `on-hand` adjusted by `counted − expected`; status preserved; no change before approval.

**Status transitions.** `Count: PLANNED → COUNTING → VARIANCE_REVIEW → APPROVED → POSTED → CLOSED`; `Adjustment: DRAFT → PENDING_APPROVAL → APPROVED → POSTED`.

**Validations.** Count scope matches; no stock movement during count (or re-count); variance reason mandatory above tolerance; counter ≠ approver; adjustment cannot create negative stock.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF07-01` | Unexpected SKU/LPN at location | Record found stock; investigate before posting |
| `EX-WF07-02` | Location blocked by open pick | Defer or count after pick |
| `EX-WF07-03` | Recount still out of tolerance | Escalate; third count/investigation |
| `EX-WF07-04` | Device offline | Task stays open; no partial post |
| `EX-WF07-05` | Stock moved mid-count | Invalidate task; recount |

**Outcome.** Stock record matches physical reality, with a reason, an approver and an audit trail; accuracy metrics updated.

---

## 9. WF-08 — Returns (RMA) and disposition

**Goal.** Bring returned goods back under control and decide their fate without contaminating sellable stock.

**Starting conditions.** Customer requests return; original order/shipment identifiable; RMA policy configured.

**Responsible user.** `CS` (authorise), returns clerk/`QC` (receive/inspect), `INV` (disposition).

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `CS` | Creates RMA against original order | Validates window, quantity, reason |
| 2 | `CS`/`SUP` | Approves RMA; issues return label | RMA `AUTHORISED`; label generated |
| 3 | Clerk | Receives return: scans RMA/order/item/serial | Validates against shipment; `RECEIVED` |
| 4 | `QC` | Inspects and grades condition | Records grade, defects, photos |
| 5 | `QC`/`INV` | Chooses disposition: restock, quarantine, repair, scrap, RTV | Stock routed accordingly |
| 6 | `SYS` | Posts stock movement and emits return event | Stock available/quarantine/scrap; ERP notified |
| 7 | `SYS` | Closes RMA when disposition complete | `CLOSED` |

**Inventory changes.** Receipt: `+qty` in returns/quarantine. Restock: `QUARANTINE → AVAILABLE` at a storage location. Scrap: `−qty` with reason. RTV: `−qty` to supplier (transfer/out).

**Status transitions.** `RMA: REQUESTED → AUTHORISED → RECEIVED → INSPECTED → DISPOSITIONED → CLOSED`.

**Validations.** Return qty ≤ shipped − previously returned; serial matches shipment; inspection before restock; scrap approval threshold; no restock of expired/recalled stock.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF08-01` | No RMA | Quarantine + CS investigation |
| `EX-WF08-02` | Over-return | Hold excess; investigate |
| `EX-WF08-03` | Wrong item/serial | Do not restock; notify customer |
| `EX-WF08-04` | Damaged in transit | Record; claim; disposition |
| `EX-WF08-05` | Original order not found | Manual match with approval |

**Outcome.** Returned stock is identified, graded and routed; sellable stock is protected; finance receives a verifiable return event.

---

## 10. WF-09 — Replenishment

**Goal.** Move stock from reserve to forward pick locations before pickers run dry.

**Starting conditions.** Forward location below min or demand forecast; reserve stock available; task rules configured.

**Responsible user.** `SUP`/replenisher (`PUT`).

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `SYS` | Detects below-min or wave demand | Creates replenishment task with priority |
| 2 | `PUT` | Claims task | Shows source and destination |
| 3 | `PUT` | Scans source LPN/location | Validates available, correct lot |
| 4 | `PUT` | Moves/splits quantity | Capacity check at destination |
| 5 | `PUT` | Scans destination and confirms | Posts move; stock locations updated |
| 6 | `SYS` | Rec calculates min/max | Task closed; next trigger as needed |

**Inventory changes.** Same warehouse, same on-hand: `−qty` reserve, `+qty` forward; lot/serial preserved.

**Status transitions.** `Replenishment task: CREATED → ASSIGNED → IN_PROGRESS → COMPLETED`; stock remains `AVAILABLE`.

**Validations.** Source available (not allocated/held); destination active and has capacity; lot mixing allowed; quantity ≤ source available.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF09-01` | No reserve stock | Alert; purchase/transfer suggestion (P2) |
| `EX-WF09-02` | Forward location full | Exception; supervisor decision |
| `EX-WF09-03` | Face empty before task | Short pick/backorder flow |
| `EX-WF09-04` | Wrong lot | Block/reverse |

**Outcome.** Pick face is stocked with the correct lot, capacity respected, total on-hand unchanged.

---

## 11. WF-10 — Hold, quarantine and recall

**Goal.** Stop suspect stock from moving and contain it across on-hand and shipped quantities.

**Starting conditions.** Quality issue, damage, recall notice, customs query, customer complaint or investigation.

**Responsible user.** `QC`/`INV` (apply), `MGR` (release), `SUP` (operational response).

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `QC`/`INV` | Selects stock/LPN/lot/serial and applies hold with reason | Stock status → `HOLD`; removed from available |
| 2 | `SYS` | Deallocates affected allocations; alerts owners | Order exceptions raised |
| 3 | `SYS` | Creates move task to quarantine location if required | Stock relocated or location blocked |
| 4 | `QC`/`INV` | Investigates; records findings | Hold record updated |
| 5 | `MGR` | Releases, scraps, returns to vendor or reworks | Status changes; stock routed |
| 6 | `SYS` | For recall: generates impact report (M20) | On-hand + shipped + customers listed |

**Inventory changes.** Hold: no quantity change, status only. Quarantine move: location change. Scrap: `−qty`. Release: `HOLD → AVAILABLE`.

**Status transitions.** `Hold: ACTIVE → RELEASED`; stock `AVAILABLE/ALLOCATED → HOLD → AVAILABLE/DAMAGED/SCRAPPED`.

**Validations.** Reason mandatory; release permission; recall scope; second approval for recall release (P2); allocated stock deallocated first.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF10-01` | Stock already picked/staged | Block shipment; return to hold |
| `EX-WF10-02` | No quarantine capacity | Blocked location + supervisor approval |
| `EX-WF10-03` | Release without QC approval | Blocked |
| `EX-WF10-04` | Recall affects shipped orders | Impact report; customer notification task |

**Outcome.** Suspect stock is contained, traceable and either released with evidence or disposed; recall exposure is quantified.

---

## 12. WF-11 — Internal transfer and inter-warehouse transfer

**Goal.** Move stock between locations or sites without a customer order, preserving traceability and availability.

**Starting conditions.** Source stock available; destination known; transfer permission.

**Responsible user.** `INV`/`SUP`; `SHP`/`RCV` at each end for inter-site.

**Steps (inter-warehouse).**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `INV` | Creates transfer: source, destination, lines, reason | Validates stock availability |
| 2 | `SUP` | Approves (if required) | Transfer `APPROVED` |
| 3 | `PUT` | Picks/loads stock, scans | Stock `AVAILABLE → IN_TRANSIT` at dispatch |
| 4 | `SHP` | Confirms dispatch with carrier/vehicle | Transfer `DISPATCHED → IN_TRANSIT` |
| 5 | `RCV` | Receives at destination, scans | Validates against transfer; discrepancies |
| 6 | `RCV` | Confirms receipt | `IN_TRANSIT → AVAILABLE` at destination |
| 7 | `SYS` | Closes transfer | Ledger balanced across sites |

**Inventory changes.** Dispatch: `−qty` source available, `+qty` in-transit (not available anywhere). Receipt: `−qty` in-transit, `+qty` destination available. Intra-warehouse: location change only.

**Status transitions.** `Transfer: DRAFT → APPROVED → DISPATCHED → IN_TRANSIT → RECEIVED → CLOSED`.

**Validations.** Source available; destination active; transfer not self-referential; receipt ≤ dispatched; lot/serial preserved; approval threshold.

**Exceptions.**

| ID | Situation | Handling |
|---|---|---|
| `EX-WF11-01` | Destination full | Hold in transit/staging; supervisor decision |
| `EX-WF11-02` | Short/damaged on arrival | Discrepancy on transfer receipt; investigation |
| `EX-WF11-03` | Lost in transit | Remains in-transit; claim; write-off approval |
| `EX-WF11-04` | Move of allocated stock | Block by default; deallocate first |

**Outcome.** Stock is at the destination or explicitly in transit, with balanced ledgers and a complete chain of custody.

---

## 13. WF-12 — Cross-docking and flow-through (P2)

**Goal.** Receive stock and ship it against existing demand without putaway.

**Starting conditions.** Inbound line matches open allocated demand; QC not required or already passed; staging capacity.

**Responsible user.** `SUP`/`RCV`/`SHP`.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `SYS` | Matches ASN/PO lines to open orders | Flags cross-dock candidates |
| 2 | `SUP` | Confirms cross-dock plan | Reserves demand against expected receipt |
| 3 | `RCV` | Receives stock, scans | Stock to staging/flow location, allocated to order |
| 4 | `SYS` | Creates pick/pack/stage tasks or bypasses pick | Stock travels receive → pack/stage |
| 5 | `PCK`/`SHP` | Packs, labels, ships | Normal outbound flow |

**Inventory changes.** Receipt creates stock in staging; allocation reserves it; ship removes it. No storage putaway.

**Status transitions.** Receipt `RECEIVING → CROSS_DOCK → COMPLETE`; order follows normal outbound states.

**Validations.** Demand exists and is allocated; QC passed/exempt; cross-dock quantity ≤ received and ≤ demand; staging capacity.

**Exceptions.** Demand cancelled → putaway task; short receipt → partial cross-dock + backorder; QC fail → quarantine + reallocate; staging full → hold in receiving.

**Outcome.** Fewer touches and lower dwell time, with full receipt, allocation and shipment traceability.

---

## 14. WF-13 — Order change or cancellation after release

**Goal.** Handle the most disruptive everyday event without corrupting stock or leaving orphan work.

**Starting conditions.** Order released, tasks created, possibly partially picked or packed.

**Responsible user.** `CS`/`SUP`.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `CS` | Requests quantity change/cancellation | Checks order state and picked/packed quantities |
| 2 | `SYS` | Determines impact | Cancels unstarted tasks; flags in-progress/picked |
| 3 | `SUP` | Decides: stop pick, return picked stock, short-ship | Tasks cancelled/returned |
| 4 | `PUT` | Returns picked stock to location (or holds it) | `PICKED → AVAILABLE` |
| 5 | `SYS` | Deallocates remaining, updates order | Order `CANCELLED` or amended |
| 6 | `SYS` | Releases replacement work if amended | New tasks generated |

**Inventory changes.** Cancelled unpicked: allocated `→ AVAILABLE`. Picked stock returned: `PICKED → AVAILABLE`. Packed stock: must be unpacked first; if shipped, it becomes a return.

**Status transitions.** `Order: any pre-ship state → CANCELLED`; tasks `→ CANCELLED`; stock back to `AVAILABLE`.

**Validations.** Cannot cancel after ship (use return); return-to-stock requires location capacity; audit reason.

**Exceptions.** Stock already staged → unstage; already loaded → unload before cancel; customer changes after cut-off → new order/return.

**Outcome.** No orphan tasks, no unreserved stock, no double allocation, full audit of the change.

---

## 15. WF-14 — Expiry management and disposal

**Goal.** Prevent expired stock from shipping and dispose of it compliantly.

**Starting conditions.** Expiry-controlled stock exists; expiry dates captured; disposal policy and location configured.

**Responsible user.** `SYS` (detection), `INV`/`QC` (disposition), `MGR` (approval).

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `SYS` | Daily job flags near-expiry and expired stock | `EXPIRED` status; removed from available |
| 2 | `SYS` | Near-expiry report to owner | Action list: sell, return, dispose |
| 3 | `INV` | Decides disposition | Creates move/hold/return document |
| 4 | `PUT` | Moves to disposal/return location | Location change |
| 5 | `MGR` | Approves disposal above threshold | Approval recorded |
| 6 | `INV` | Posts scrap adjustment with reason | `−qty`; ledger entry |
| 7 | `SYS` | Reports waste and expiry loss | KPI updated |

**Inventory changes.** Expiry: status change only. Disposal: `−qty` with reason and approval.

**Status transitions.** `AVAILABLE → EXPIRED → SCRAPPED`; `EXPIRED → AVAILABLE` only via controlled correction of a wrong date.

**Validations.** Expiry date correctness; approval threshold; no disposal of non-expired stock without approval; hazardous disposal rules (P3).

**Exceptions.** Wrong expiry date → correction with audit and QC review; recall of expired lot → impact report; customer wants short-dated stock → manager override with reason.

**Outcome.** Expired stock cannot ship; disposal is approved and recorded; waste is measurable.

---

## 16. WF-15 — Physical inventory / opening balance (P2)

**Goal.** Establish or verify the entire stock position with a controlled freeze and reconciliation.

**Starting conditions.** Warehouse or zone selected; freeze window agreed; counters and approvers assigned; operations notified.

**Responsible user.** `INV` (owner), `MGR`/finance (approver), counters.

**Steps.**

| # | Actor | Action | System response |
|---|---|---|---|
| 1 | `INV` | Creates inventory event with scope and freeze policy | Event `PLANNED` |
| 2 | `SYS` | Freezes scope and snapshots expected quantities | Snapshot stored |
| 3 | `INV` | Generates count tasks/tags | Count queue populated |
| 4 | Counters | Count locations blind, scan-validated | Counts recorded |
| 5 | `SYS` | Reconciles: missed, duplicate, unexpected | Variance list |
| 6 | `INV` | Investigates and recounts | Updated counts |
| 7 | `MGR` | Approves variances | Event `APPROVED` |
| 8 | `SYS` | Posts bulk adjustments | Stock matches count; event `POSTED` |
| 9 | `INV` | Unfreezes and closes | Operations resume |

**Inventory changes.** Bulk adjustment per variance; no change to non-variance stock.

**Status transitions.** `Event: PLANNED → FROZEN → COUNTING → RECONCILING → APPROVED → POSTED → CLOSED`.

**Validations.** Every location counted or flagged; no movement during freeze; approver independent; atomic posting.

**Exceptions.** Emergency shipment during freeze → authorised movement excluded from count; inaccessible location → flag/recount; duplicate tag → investigate; posting failure → resume with no partial state.

**Outcome.** Full stock accuracy with an auditable event, suitable for year-end or opening balances.

---

## 17. Cross-workflow exception matrix

| Exception | Detect at | Immediate action | Owner | Stock effect | Preventive control |
|---|---|---|---|---|---|
| Unknown item | Receipt scan | Quarantine + master-data task | Purchasing | Quarantine | Item/GTIN validation at PO/ASN |
| Over-receipt | Receipt confirm | Block/override | Supervisor | Receipt qty | Tolerance config |
| Missing lot/expiry | Receipt | Block/quarantine | Receiving/QC | Quarantine | GS1 parsing, control flags |
| QC fail | Inspection | Hold/RTV/scrap | QC | Hold/damaged | Supplier score, sampling |
| No putaway location | Putaway generation | Exception + overflow decision | Supervisor | Receiving | Capacity planning |
| Wrong putaway scan | Putaway confirm | Block | Operator | None | Scan validation |
| Stock not found | Pick | Count + reallocate | Inventory | None until count | Cycle counts, slot hygiene |
| Short pick | Pick | Partial + backorder | Picker/Supervisor | Remainder available | Replenishment, accuracy |
| Wrong item at pick | Pick scan | Block + count | Picker | None | Scan validation, slot audit |
| Damage at pick/pack | Any scan | Quarantine damaged | QC | Damaged | Handling standards |
| Missing at pack | Pack verify | Locate/re-pick/short-ship | Packer/Supervisor | Reallocate | Pick accuracy |
| Label failure | Pack/ship | Alternate printer/retry | Shipping | None | Printer health check |
| Cut-off missed | Ship planning | Hold + notify | Supervisor | Staged | Capacity/cut-off rules |
| Order cancel after pick | Order change | Return to stock | Supervisor | Picked → available | Change cut-off policy |
| Return without RMA | Return receipt | Quarantine + investigate | CS | Quarantine | RMA enforcement |
| Return over quantity | Return receipt | Hold excess | CS | Quarantine | Shipped-minus-returned check |
| Count variance | Count | Recount/approve | Inventory | Adjustment | ABC counting, triggers |
| Expiry reached | Daily job | Remove availability | System/Inventory | Expired | FEFO, shelf-life policy |
| Hold on allocated stock | Hold | Deallocate + alert | QC/Supervisor | Hold | QC before allocation |
| Integration duplicate | Import/API | Return existing | Integrator | None | Idempotency keys |

---

## 18. Workflow-to-module traceability

| Workflow | Modules exercised |
|---|---|
| WF-01 PO to receipt | M03, M05, M06, M11, M12, M13, M14, M15, M21, M22, M23 |
| WF-02 QC & disposition | M16, M20, M23, M24 |
| WF-03 Putaway | M04, M10, M12, M25 |
| WF-04 Allocation & wave | M11, M13, M15, M30, M31, M32 |
| WF-05 Picking | M06, M12, M18, M31, M32, M33 |
| WF-06 Pack & ship | M06, M12, M30, M34, M35, M36 |
| WF-07 Cycle count | M11, M17, M18, M39 |
| WF-08 Returns | M14, M16, M20, M24, M37 |
| WF-09 Replenishment | M04, M11, M28 |
| WF-10 Hold & recall | M16, M20, M31, M35 |
| WF-11 Transfers | M11, M12, M27 |
| WF-12 Cross-dock (P2) | M22, M23, M26, M31, M35 |
| WF-13 Order change | M30, M31, M32, M33 |
| WF-14 Expiry disposal | M15, M17, M20 |
| WF-15 Physical inventory (P2) | M11, M17, M19, M39 |

---

## 19. Timing and measurement points

| Timestamp | Captured when | Used by |
|---|---|---|
| `appointment_at` | Appointment created | Dock planning |
| `arrived_at` | Vehicle check-in | Dock-to-stock |
| `first_scan_at` | First receipt scan | Receiving start |
| `receipt_complete_at` | Receipt closed | Dock-to-stock, supplier performance |
| `qc_complete_at` | Inspection disposition | QC cycle time |
| `putaway_complete_at` | Last putaway confirmed | Dock-to-stock |
| `order_confirmed_at` | Order accepted | Order cycle time |
| `allocated_at` | Allocation complete | Fill rate, allocation speed |
| `released_at` | Wave released | Release-to-pick |
| `picked_at` | Pick complete | Pick productivity |
| `packed_at` | Pack complete | Pack productivity |
| `staged_at` | Staged | On-time ready to ship |
| `shipped_at` | Ship confirmed | On-time shipment |
| `delivered_at` | Carrier event (P2) | Total order cycle time |
| `return_received_at` | Return receipt | Return cycle time |
| `count_posted_at` | Count approved/posted | Inventory accuracy |

These timestamps are the only acceptable basis for KPI calculations (M39). Manual or back-dated values are prohibited except through an audited correction.
