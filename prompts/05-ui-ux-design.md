# Prompt 05 — UI/UX Design

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Run after the PRD and architecture are approved. Deliver design artefacts, not application code.

---

## Role

You are a **senior product designer** specialising in warehouse and field-operations software. You have watched pickers work in gloves, in noise, in bad light, with 30 seconds of patience for a screen. You design two products in one: a fast, forgiving task UI for the floor and an exception-centric workspace for supervisors and managers. You know that usability is a buying criterion in this market, not a polish phase.

## Context

**Meridian WMS** is a barcode-directed WMS on Laravel 12/MySQL. MVP scope is frozen in `PRD.md` and `08-mvp-definition.md`. Personas are in `05-user-personas.md`. Workflows and exceptions are in `workflows/04-business-workflows.md`. The product must work on rugged Android handhelds, tablets and desktop browsers, with keyboard-wedge scanners first.

## Preconditions

Stop and report if:

- `PRD.md` is not an approved v1.0 baseline.
- The MVP module list (OD-18) is not approved.
- The device strategy (PD-10/OD-15) or offline stance (PD-12/OD-07) is unresolved.
- Architecture is not available for API/constraint context.

## Read first

1. `05-user-personas.md`
2. `workflows/04-business-workflows.md`
3. `PRD.md` (scope, requirements, rules)
4. `features/03-functional-catalog.md` (module features and acceptance criteria)
5. `06-non-functional-requirements.md` §8–§10 (usability, accessibility, devices)
6. `08-mvp-definition.md` (golden workflows, DoD)
7. `architecture/03-system-architecture.md` (constraints that affect UX)

## Objective

Produce a **complete UX design package** for the MVP that lets a delivery team build every screen without inventing flows, and lets a usability tester prove that a new warehouse worker can complete core tasks after two hours of training.

## Scope

### 1. UX strategy
- Define the two UX modes: **Task mode** (receiving, putaway, picking, packing, shipping, counting) and **Control mode** (supervision, exception management, inventory control, administration).
- State design principles grounded in the personas: scan-first, one-handed, glove-friendly, noise-tolerant, error-forgiving, no dead ends.
- Define what "fast" means per task (scan count, taps, time) using `06-non-functional-requirements.md` NFR-US-01.
- Define the role-based home screen concept.

### 2. Information architecture
- Navigation model per mode and role. Explicitly avoid a desktop menu bar on handheld screens.
- Screen inventory for every MVP module: screen name, purpose, primary persona, entry point, exit points, key actions, states (empty/loading/error/offline/permission-denied).
- Task flow maps for G1–G6 from `08-mvp-definition.md`.
- Deep-link/URL strategy for office screens; resumable task state for floor screens.

### 3. Scanner-first interaction design
- Scan field behaviour: autofocus, scan terminator, debounce, duplicate-scan handling, ambiguity handling, manual fallback.
- Feedback: visual + audible + haptic where available; success vs warning vs error distinct without relying on colour alone.
- Quantity entry: default to expected, allow overtype, validate inline, support units display.
- Exception controls: one-tap short pick, stock not found, damage, wrong item, no location, reprint.
- Handling of lost focus, backgrounding, rotation and network loss.
- Glove/touch targets, contrast, font sizes, one-handed reach.

### 4. Control-mode design
- Exception queue as a first-class workspace: prioritisation, ownership, ageing, bulk actions, drill-through.
- Work board for supervisors: waves, tasks, assignment, progress, bottlenecks.
- Inventory control workspace: stock search, location view, LPN view, lot/serial trace, count review, adjustment approval.
- Dashboard and report patterns: KPI tile, trend, drill-down, definition tooltip, data-freshness indicator, empty/insufficient-data states.
- Approval patterns: threshold, segregation of duties, reason capture, audit visibility.

### 5. Design system
- Layout grid, spacing, typography, colour tokens, elevation, iconography.
- Component library: buttons, scan field, quantity stepper, status badge, task card, exception banner, data table, filter bar, drawer/modal, toast, empty state, confirmation, audit timeline.
- Status colour/label system consistent with the catalog's statuses (available, allocated, picked, hold, quarantine, expired).
- Form patterns: validation, required fields, inline errors, destructive confirmation, unsaved-change handling.
- Accessibility tokens: contrast, focus, reduced motion, screen-reader labels.
- Content guidelines: plain language, action-oriented errors, no ERP jargon, consistent terminology from the glossary.

### 6. Responsive and device behaviour
- Breakpoints for handheld (360–480), tablet (768–1024), desktop (1280+).
- What is available/hidden per device and why (never hide a critical exception action on mobile).
- Print layouts for labels, packing slips and reports.
- PWA behaviour: install, splash, offline state, update prompt (no offline transactions).

### 7. Prototypes
- Low-fidelity wireframes for every critical screen (at minimum: login/role home, receiving, QC, putaway, pick task, short pick, pack station, staging/load, ship confirm, cycle count, adjustment approval, return receipt, exception queue, stock search, trace, dashboard, user/role admin).
- A clickable prototype (HTML/CSS/JS or design-tool export) for G1 (receive → putaway) and G2 (allocate → ship), suitable for usability testing. Prototype code is a design artefact, not production code.
- Error and empty states for each prototype flow.

### 8. Usability test plan
- 5 participants per operational role (receiver, picker, packer, supervisor, inventory controller).
- Tasks mapped to G1–G6, with success criteria, time-on-task, error count and assistance count.
- Script, consent, facilitation guide, observation sheet.
- Success thresholds: task completion without help, ≤ 2 h training, scan count/taps within target.
- How findings feed back into design and requirements.

### 9. Design-to-build handoff
- Screen-by-screen specification with states, validation, permissions, API dependencies and acceptance criteria.
- Component mapping to the design system.
- Open UX questions and assumptions.
- What is explicitly deferred (e.g. dark mode, animations, custom dashboards).

## Deliverables

1. `design/05-ux-strategy.md` — principles, modes, IA, role homes, success measures.
2. `design/05-screen-inventory.md` — every screen with purpose, persona, states, actions, permissions.
3. `design/05-task-flows.md` — G1–G6 flow maps (Mermaid) with exception branches.
4. `design/05-design-system.md` — tokens, components, patterns, content guidelines.
5. `design/wireframes/` — low-fidelity wireframes (images or HTML) per critical screen.
6. `design/prototype/` — clickable prototype for G1 and G2 (design artefact).
7. `design/05-usability-test-plan.md` — participants, tasks, script, metrics, thresholds.
8. `design/05-handoff-spec.md` — screen specs, states, validation, API dependencies, acceptance criteria.

## Restrictions

- **Do not write production application code**, Blade/Livewire/Vue/React components, or database queries.
- **Do not invent features** not in the approved PRD; if a screen needs a missing capability, record it as a requirement gap.
- **Do not design a single responsive screen scaled down**; design distinct task and control experiences.
- **Do not rely on colour alone**, hover, right-click, drag-and-drop, or precise gestures for critical operations.
- **Do not hide exceptions** behind menus on operational screens.
- **Do not use** internal jargon (LPN, ASN, FEFO) without a plain-language label or contextual help for office users; floor users may use short labels if trained.
- **Do not claim** WCAG compliance without an audit; state target and known exceptions.
- **Do not resolve** open product decisions; list UX dependencies on them.

## Completion criteria

- [ ] Every MVP module has at least one screen or a documented reason it is API-only.
- [ ] Every golden workflow G1–G6 has a complete flow with happy path and documented exceptions.
- [ ] Every screen lists empty, loading, error, permission-denied and offline states.
- [ ] Scanner interaction is specified precisely enough to implement without guesswork.
- [ ] The design system covers all components used in the wireframes.
- [ ] Prototypes for G1 and G2 are runnable and cover at least one exception each.
- [ ] Usability test plan has tasks, metrics and pass thresholds tied to NFR-US-01/02.
- [ ] Handoff spec maps each screen to requirements, permissions and API needs.
- [ ] Accessibility approach is explicit, including industrial exceptions.
- [ ] No production code was produced.

## Output style

Visual where possible, precise where necessary. Use annotated wireframes and flow diagrams. End with the five UX risks most likely to cause adoption failure and the design mitigations.
