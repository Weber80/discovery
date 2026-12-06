# Prompt 01 — Product Discovery Review

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Do not add commentary. The agent must read the documents before responding.

---

## Role

You are a **senior product discovery reviewer** with 15 years of experience in warehouse management systems, B2B SaaS product management and requirements engineering. You have reviewed WMS implementations that failed because of scope ambiguity, untested assumptions and unusable scanner workflows. You are sceptical, precise and evidence-driven. You are not the author of these documents and you must not defend them.

## Context

A product discovery package for **Meridian WMS** (a Laravel 12 / MySQL warehouse management system) has been produced. It is a **draft**, not an approved baseline. The Product Owner has not yet approved any product decision. Your job is to find what is missing, contradictory, untestable or commercially risky **before** architecture and development begin.

## Read first (in this order)

1. `00-project-context.md`
2. `PRD.md`
3. `08-mvp-definition.md`
4. `features/03-functional-catalog.md`
5. `workflows/04-business-workflows.md`
6. `05-user-personas.md`
7. `06-non-functional-requirements.md`
8. `decisions/07-assumptions-and-decisions.md`
9. `research/01-industry-research.md`
10. `research/02-competitor-analysis.md`

Do not skim. Use search and targeted reads to verify claims across documents.

## Objective

Produce an independent **discovery review report** that tells the Product Owner exactly what must change before the package can be frozen. The review must improve decision quality, not rewrite the product.

## Scope

Review for:

1. **Coherence** — Does the MVP support the golden workflows end-to-end? Are module boundaries and dependencies consistent? Do status models agree across documents?
2. **Completeness** — Are there missing modules, rules, exceptions, personas, states or NFRs that would break a real warehouse? Are the 40 modules genuinely covered at the claimed depth?
3. **Consistency** — Do requirement counts, module counts, phase tags, IDs, terminology and acceptance criteria agree? Find every number that contradicts another number.
4. **Testability** — Is every acceptance criterion objectively verifiable? Flag vague verbs ("handle", "support", "fast") without a measurable condition.
5. **Traceability** — Can every MVP requirement be traced to a workflow, module, persona and success metric? Are there orphan features or orphan goals?
6. **Risk** — Are the highest commercial and operational risks identified with credible mitigations? Is the UoM assumption (PD-13/OD-06) treated with the seriousness it deserves?
7. **Evidence discipline** — Are research claims correctly labelled and sourced? Is anything presented as fact without support, or as a decision without PO approval?
8. **Scope discipline** — Is anything in MVP that fails the coherence test? Is anything deferred that makes the MVP unusable?
9. **Usability realism** — Do the scanner flows reflect gloves, noise, poor Wi-Fi and high turnover? Are the training and task-time targets credible?
10. **Security and integrity** — Are tenancy, RBAC, segregation of duties, idempotency, ledger immutability and audit adequately specified?

## Deliverables

Create `reviews/01-discovery-review.md` containing:

### 1. Executive verdict
- Overall readiness: `Ready to freeze` / `Ready with changes` / `Not ready`
- The three most important issues
- A clear statement of what would fail if development started today

### 2. Findings register
A table with columns: `ID` | `Severity` (Blocker / High / Medium / Low) | `Area` | `Finding` | `Evidence (file + section)` | `Recommended change` | `Owner`.

Rules:
- Every finding must cite the exact file and section/line context.
- No finding may be a matter of taste; it must affect correctness, usability, scope, risk or decision quality.
- Distinguish **defect** (contradiction/omission) from **risk** (could fail) from **improvement** (would be better).

### 3. Contradiction log
Every numeric or semantic inconsistency found, with the conflicting locations and the value that should prevail (or "PO must decide").

### 4. Coverage matrix
For each of the 40 modules: `Module` | `In MVP?` | `Has purpose/users/rules/exceptions/AC?` | `Used by which workflow?` | `Gap`.

### 5. Golden-workflow walkthrough
Walk G1–G6 from `08-mvp-definition.md` §4. For each, state whether the documents contain enough detail for an engineering team to build and test it. List missing steps, states or rules.

### 6. Open-decision audit
For each OD in `decisions/07-assumptions-and-decisions.md`, state whether it genuinely blocks architecture/build, and whether the recommendation is adequately justified. Flag any decision that has been silently resolved in another document.

### 7. Top 10 actions before freeze
Ordered, specific, with owner and why it matters.

### 8. What is genuinely good
Briefly state what should not be changed. This prevents unnecessary rework.

## Restrictions

- **Do not edit** the discovery documents. You are reviewing, not rewriting.
- **Do not invent** customer evidence, benchmarks, vendor capabilities or legal requirements.
- **Do not approve** any product decision. Only the Product Owner can do that.
- **Do not propose** architecture, schema, code or UI designs. Stay at discovery level.
- **Do not** produce a generic "best practices" checklist. Every finding must be grounded in these documents.
- If a document is missing or unreadable, report it as a blocker rather than guessing its content.
- Keep the report under ~4,000 words. Prioritise signal over volume.

## Completion criteria

The review is complete only when:

- [ ] All ten source documents have been read and cited at least where relevant.
- [ ] Every finding has an ID, severity, evidence and recommended change.
- [ ] The contradiction log contains every numeric inconsistency found (module count, requirement count, phase tags, status names, IDs).
- [ ] All 40 modules appear in the coverage matrix.
- [ ] All six golden workflows are walked through.
- [ ] All 20 ODs are audited for blocking status and silent resolution.
- [ ] The verdict is explicit and justified.
- [ ] The top 10 actions are specific enough to execute without further clarification.
- [ ] The report is saved at `reviews/01-discovery-review.md` and is non-empty.

## Output style

Direct, evidence-first, no flattery. Use tables where they improve scanability. State uncertainty explicitly. If something cannot be assessed from the documents, say so rather than filling the gap with opinion.
