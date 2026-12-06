# 06 — Non-Functional Requirements

| Field | Value |
|---|---|
| Document | Non-functional requirements |
| Version | 1.0 |
| Date | 2026-12-06 |
| Status | Draft for Product Owner and architecture review |
| Related | `../PRD.md`, `decisions/07-assumptions-and-decisions.md`, `../features/03-functional-catalog.md` |

> **Method.** Targets are derived from a stated **reference workload** and an explicit **cost-of-failure assumption**, not from generic "best practice" numbers. Where a target cannot yet be justified, it is marked `[A]` as an assumption to validate with the first customer, and recorded as an open decision. NFRs are requirements on the product, not on a specific implementation; the architecture prompt must show how each is met.

---

## 1. Reference workload model

All performance and capacity targets below refer to this profile unless stated otherwise.

### 1.1 Reference customer (R1)

| Dimension | Assumption | Basis |
|---|---|---|
| Tenancy | 1 tenant, 1 company | PD-03 |
| Warehouses | 3 (one primary, two satellite) | Mid-market multi-site target |
| Active SKUs | 10,000 | Typical mid-market distributor range |
| Stock records (SKU × location × LPN × lot) | 200,000 | ~20 records per SKU with lots/LPNs |
| Named users | 100 | 3 sites, mixed shifts |
| Concurrent users at peak | 40 (30 scanner, 10 office) | ~40% of named users on shift |
| Receipt lines per day | 800 | 20–40 deliveries/day across sites |
| Order lines per day | 1,500 | Mixed B2B/B2C |
| Pick tasks per day | 2,500 | 1–3 tasks per order line |
| Shipments per day | 500 | Parcel + pallet |
| Count tasks per day | 150 | Cycle count programme |
| Peak multiplier | 3× average for 4 weeks/year | Seasonal/promo |
| Operating window | 06:00–22:00 local, 6 days/week | Typical distribution |
| Data retention online | 3 years | Operational reporting and returns |
| Audit retention | 7 years (configurable) | Common audit/tax expectation, not a legal claim |

### 1.2 Design envelope (test target, not MVP promise)

| Dimension | Envelope |
|---|---|
| Warehouses per tenant | 10 |
| Active SKUs | 50,000 |
| Stock records | 2,000,000 |
| Concurrent users | 150 |
| Order lines/day | 10,000 |
| Ledger rows/year | 50,000,000 |

The product must **degrade predictably** beyond the envelope (clear errors, queueing, read-only mode) rather than corrupt data. Architecture is expected to support the envelope without a rewrite; MVP need only prove R1.

### 1.3 Why these targets, not others

- A scan must feel instantaneous. Human factors literature and vendor UX practice put "instant" at roughly 100 ms and "uninterrupted flow" below 1 s. A 300 ms server p95 plus network/device budget leaves headroom under 1 s on warehouse Wi-Fi. **[I]**
- A warehouse that cannot receive for an hour loses a shift's inbound flow and creates dock detention; 99.9% monthly availability during the operating window allows ~26 minutes of unplanned downtime, which is recoverable with a documented manual fallback. 99.99% would require redundant infrastructure disproportionate to mid-market economics. **[I/A]**
- RPO 15 minutes reflects the maximum re-work a warehouse can tolerate without re-keying a large batch of scans; RTO 1 hour reflects the point at which manual fallback becomes operationally painful. **[A]**

These are the assumptions to confirm with the first design partner.

---

## 2. Availability and continuity

| ID | Requirement | Target | Rationale / assumption | Verification |
|---|---|---|---|---|
| `NFR-AV-01` | Application availability during operating hours | ≥ 99.9% per calendar month, measured 06:00–22:00 warehouse local time | Downtime directly stops scanning; 99.9% allows ~26 min/month, recoverable via manual fallback | Uptime monitoring, monthly report |
| `NFR-AV-02` | Planned maintenance | Outside operating hours; ≤ 4 h/month; notice ≥ 72 h | Warehouse operates 6 days; Sunday window is usually acceptable | Change calendar |
| `NFR-AV-03` | Recovery time objective (RTO) | ≤ 1 hour for full service restoration | Beyond 1 h, manual fallback becomes unreliable and backlogs compound | DR test |
| `NFR-AV-04` | Recovery point objective (RPO) | ≤ 15 minutes | Limits re-scan/re-key to a small batch | Backup/PITR test |
| `NFR-AV-05` | Graceful degradation | If a non-critical service fails (reports, notifications, integration), core receive/pick/ship continues | Core execution is the priority; reporting can wait | Failure injection test |
| `NFR-AV-06` | Read-only mode | If writes cannot be guaranteed, system can enter explicit read-only mode rather than accept unsafe writes | Prevents partial/corrupt postings during storage failure | DR/failover test |
| `NFR-AV-07` | Status communication | Users see a clear banner during degradation and recovery | Operators otherwise invent workarounds | UX review |

---

## 3. Performance

All targets are server-side unless stated; measured at p95 under R1 peak.

| ID | Requirement | Target | Rationale / assumption | Verification |
|---|---|---|---|---|
| `NFR-PF-01` | Scan resolution and validation response | ≤ 300 ms p95, ≤ 800 ms p99 | Keeps end-to-end scan under ~1 s including device/network | Load test, APM |
| `NFR-PF-02` | Stock-changing transaction commit | ≤ 500 ms p95 for a single-line action | Operator must not wait after confirmation | Load test |
| `NFR-PF-03` | Operational list/detail page load | ≤ 2 s p95 on a 10 Mbps link | Office/tablet tolerance; scanner screens are simpler | Lighthouse/APM |
| `NFR-PF-04` | Allocation of a 50-line order | ≤ 2 s p95 | Supervisor expects immediate feedback before wave release | Load test |
| `NFR-PF-05` | Wave release of 500 tasks | ≤ 10 s p95, asynchronous with progress | Large releases can be background jobs | Load test |
| `NFR-PF-06` | Dashboard load (role home) | ≤ 3 s p95, cached aggregates allowed | Manager tolerance; must show freshness timestamp | Load test |
| `NFR-PF-07` | Standard report (≤ 100k rows) | ≤ 10 s p95; longer reports asynchronous | Avoid blocking the UI | Load test |
| `NFR-PF-08` | CSV import of 50,000 rows | ≤ 10 minutes, with progress and row-level errors | Master-data onboarding is a key adoption barrier | Import benchmark |
| `NFR-PF-09` | Label/PDF generation | ≤ 2 s p95 per document | Pack/ship flow depends on it | Benchmark |
| `NFR-PF-10` | API read endpoint | ≤ 300 ms p95 for single-resource, ≤ 2 s p95 for 100-item page | Integrators retry; slow APIs amplify load | API benchmark |
| `NFR-PF-11` | Peak handling | R1 × 3 for 4 weeks without violating NFR-PF-01/02 | Seasonal peak is normal in distribution | Soak test |
| `NFR-PF-12` | Query efficiency | No operational screen performs an unbounded table scan; list endpoints paginated (default 50, max 500) | Protects performance as data grows | Code/query review |

**Notes.** These targets are for the application and its database, excluding customer network and device performance. The product must display a clear "slow connection" state rather than duplicate submissions.

---

## 4. Concurrency and data integrity

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-CI-01` | Concurrent allocation safety | Zero double-allocation under 40 concurrent allocators | Stock oversubscription is a business-critical defect | Concurrency test |
| `NFR-CI-02` | Idempotency | Duplicate submission of any scan/confirm creates at most one ledger effect | Devices retry on timeout; double-posting destroys trust | Fault-injection test |
| `NFR-CI-03` | Transaction atomicity | Multi-record stock operations commit or roll back as a unit; no partial business document | Partial receipts/picks are worse than failure | Failure-injection test |
| `NFR-CI-04` | Ledger reconciliation | Automated daily check: ledger sum = stock-record sum; mismatch raises critical alert and blocks affected stock | Detects corruption early | Scheduled job + test |
| `NFR-CI-05` | Referential integrity | Database-level where possible; application-level validation for cross-aggregate rules | Prevent orphan stock/orders | Schema review, tests |
| `NFR-CI-06` | Optimistic concurrency | Concurrent edits to the same record detected; second writer gets a conflict, not silent overwrite | Two supervisors editing one order | Test |
| `NFR-CI-07` | Quantity precision | Fixed decimal precision per UoM; no floating-point for stock | Rounding destroys inventory | Code review, property tests |
| `NFR-CI-08` | Time handling | Store UTC; convert at display; server-generated timestamps; warehouse time zone per site | Multi-site and audit correctness | Test across DST/time zones |
| `NFR-CI-09` | Ordering | Ledger sequence per warehouse is monotonic and gap-free | Audit and debugging | DB constraint/test |
| `NFR-CI-10` | Negative stock | Impossible through any path, including concurrent adjustment | Business invariant (BR-G-02) | Adversarial tests |

---

## 5. Scalability and capacity

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-SC-01` | Design envelope | §1.2 without architectural change | Growth path for successful customers | Architecture review |
| `NFR-SC-02` | Horizontal scaling | Stateless application nodes; session/state externalised or sticky-free | Allows adding nodes at peak | Deployment test |
| `NFR-SC-03` | Background processing | Long-running work (imports, reports, webhooks, expiry jobs) runs in queues with retries and dead-letter | Keeps interactive performance stable | Queue tests |
| `NFR-SC-04` | Data growth | Ledger partitioning/archival strategy defined before 50M rows | Prevents gradual degradation | Capacity plan |
| `NFR-SC-05` | Tenant isolation at scale | No tenant can degrade another's performance beyond fair-use limits | SaaS viability | Load test with noisy tenant |
| `NFR-SC-06` | Storage growth | Alert at 70% disk/database capacity; documented growth forecast | Operational resilience | Monitoring |

---

## 6. Security

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-SE-01` | Authentication | Unique user accounts; no shared logins; strong password policy; MFA mandatory for administrators in MVP, available for all | Shared scanner logins destroy accountability | Security test |
| `NFR-SE-02` | Authorisation | Deny-by-default RBAC; server-side enforcement on every endpoint; warehouse scoping | UI hiding is not security | Pen test, code review |
| `NFR-SE-03` | Tenant isolation | No cross-tenant read/write via UI, API, export, report or error message | Existential for SaaS | Isolation test, pen test |
| `NFR-SE-04` | Transport encryption | TLS 1.2+ (prefer 1.3); HSTS; secure cookies | Standard | Config/pen test |
| `NFR-SE-05` | Data at rest | Database and backups encrypted (AES-256 or platform equivalent) | Loss of backup media | Config review |
| `NFR-SE-06` | Password storage | Memory-hard or adaptive hash (Argon2id preferred, bcrypt acceptable) with per-user salt | Credential breach resistance | Code review |
| `NFR-SE-07` | Session security | Idle timeout by role (scanner shorter), absolute timeout, logout, session revocation | Lost devices are common | Test |
| `NFR-SE-08` | Sensitive data | Secrets in a secret manager/env, never in source or logs; PII minimised | Leak prevention | Secret scan, log review |
| `NFR-SE-09` | Input validation | All input validated server-side; output encoded; parameterised queries | OWASP Top 10 | SAST/DAST |
| `NFR-SE-10` | File upload | Type/size validation, malware scanning where files are accepted, no executable storage | Evidence/photo upload (P2) | Security test |
| `NFR-SE-11` | Rate limiting | Login, API and scan endpoints protected | Brute force/abuse | Test |
| `NFR-SE-12` | Audit | Security-relevant events logged immutably (M09) | Investigation | Audit test |
| `NFR-SE-13` | Vulnerability management | Dependency and container scanning in CI; critical vulnerabilities remediated within 7 days, high within 30 | Supply-chain risk | CI report |
| `NFR-SE-14` | Secure development | OWASP ASVS Level 2 as the target baseline for MVP | Proportionate to risk | Review/pen test |
| `NFR-SE-15` | Access review | Exportable user-role-permission report; quarterly review supported | Governance | Feature test |

---

## 7. Backup, disaster recovery and business continuity

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-BR-01` | Backup frequency | Continuous/point-in-time or at minimum hourly incremental + daily full | RPO 15 min | Backup config |
| `NFR-BR-02` | Backup retention | 35 days operational; 12 monthly archives; configurable | Meets accidental deletion and audit needs | Retention test |
| `NFR-BR-03` | Restore testing | At least quarterly; documented result | An untested backup is not a backup | Restore drill |
| `NFR-BR-04` | Geographic redundancy | Backups stored separately from primary | Site loss | Architecture review |
| `NFR-BR-05` | DR runbook | Documented, with roles, contacts, decision tree | Panic-proof recovery | Review + drill |
| `NFR-BR-06` | Manual fallback | Documented paper/offline procedure for receive/pick/ship, with later reconciliation and audit | No system is 100% available | Document + exercise |
| `NFR-BR-07` | Data export on exit | Full tenant data export in documented formats | Avoids lock-in and supports contract exit | Feature/process test |
| `NFR-BR-08` | Deletion | Tenant deletion after contractual period, with certificate | Privacy/contract | Process test |

---

## 8. Usability and ergonomics

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-US-01` | Task efficiency | A routine receipt line after scanning completes in ≤ 20 s; a standard pick task in ≤ 5 scans; a pack verification in ≤ 3 scans per item | Derived from task analysis; keying is the main time sink | Usability test |
| `NFR-US-02` | Training time | A new operational user can perform the core task of their role after ≤ 2 hours of training with the product's inline guidance | High turnover in warehousing; adoption is a top buying obstacle | Pilot observation |
| `NFR-US-03` | Error recovery | Every error message states what happened, why, and the next action; no raw exception text to users | Reduces support load and workarounds | UX review |
| `NFR-US-04` | Consistency | Same action = same gesture, label and confirmation across modules | Scanner users cannot context-switch | Design system review |
| `NFR-US-05` | Touch targets | ≥ 44×44 px for operational actions; primary action reachable one-handed | Gloves, movement, small devices | Device test |
| `NFR-US-06` | Legibility | Minimum 16 px body text on handheld; high contrast; works in bright/dim warehouse light | Industrial environment | Field test |
| `NFR-US-07` | Feedback | Visible and audible confirmation for scan success/failure; distinct error tone | Noisy environment, screen not always watched | Device test |
| `NFR-US-08` | No dead ends | Every screen has a way back/cancel; destructive actions require confirmation | Prevents stuck sessions | UX review |
| `NFR-US-09` | Progressive disclosure | Advanced/rare fields hidden behind "more" on operational screens | Speed on the floor | UX review |
| `NFR-US-10` | Language | Plain operational English; avoid ERP jargon in operational UI | Mixed workforce, agency staff | Content review |

---

## 9. Accessibility

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-AC-01` | Office/desktop accessibility | WCAG 2.2 Level AA for administrative, reporting and office screens | Legal/ethical baseline; desk users may use assistive tech | Audit |
| `NFR-AC-02` | Keyboard operability | All office functions usable by keyboard; visible focus | Power users and accessibility | Manual test |
| `NFR-AC-03` | Screen reader | Core office workflows have meaningful labels and landmarks | Accessibility | Audit |
| `NFR-AC-04` | Operational exception | Handheld screens prioritise contrast, size and speed; full AA is not claimed where industrial hardware/lighting makes it impractical, but colour is never the only signal | Honest scope; avoids false compliance claims | Design review |
| `NFR-AC-05` | Motion | Respect reduced-motion preference; no essential information conveyed by animation | Accessibility | Review |
| `NFR-AC-06` | Forms | Labels, error association, no time-limited essential actions without warning | Accessibility | Audit |

---

## 10. Device, browser and mobile support

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-DV-01` | Browser support | Last two major versions of Chrome, Edge, Safari, Firefox for office; Chrome/Edge for scanner devices | Practical support matrix | Test matrix |
| `NFR-DV-02` | Mobile | Responsive/PWA; Android 10+ on rugged devices; iOS 15+ for tablets/phones | Installed base | Device test |
| `NFR-DV-03` | Minimum viewport | 360 px width without horizontal scroll for operational screens | Small handhelds | Responsive test |
| `NFR-DV-04` | Scanner input | Keyboard-wedge works without drivers; configurable scan terminator; no lost focus | Most rugged scanners emulate keyboards | Device test |
| `NFR-DV-05` | Camera scanning | Supported where browser APIs allow; always with manual fallback | Convenience, not sole path | Device test |
| `NFR-DV-06` | Offline | No offline transaction posting in MVP (PD-12); drafts and queued reads may be cached; explicit "offline" state; safe retry on reconnect | Offline sync is a large, risky feature | Failure test |
| `NFR-DV-07` | Printing | PDF/browser print MVP; ZPL direct printing P2; printer-agnostic fallback | Label hardware varies | Print test |
| `NFR-DV-08` | Network tolerance | Operations complete or fail clearly on high-latency (300 ms) and intermittent connections; no partial commits | Warehouse Wi-Fi reality | Network simulation |

---

## 11. Barcode and label requirements

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-BC-01` | Symbologies (MVP) | Code 128, GS1-128, EAN-13, UPC-A, QR; Data Matrix P2 | Covers supplier and internal labels | Scan test |
| `NFR-BC-02` | GS1 parsing | Parse and validate AIs 00, 01, 02, 10, 11, 13, 15, 17, 21, 37; reject malformed | Reduces keying and errors | Test vectors |
| `NFR-BC-03` | Scan latency | Decode + resolve ≤ 300 ms p95 (server portion) | Flow | Benchmark |
| `NFR-BC-04` | Label sizes | Support common 100×150 mm, 100×100 mm, 50×25 mm and A4 sheets, configurable | Hardware variety | Print test |
| `NFR-BC-05` | Barcode quality | Generated codes meet minimum X-dimension/quiet zone for the target printer; test-scannable | Unscannable labels cause downtime | Print/scan test |
| `NFR-BC-06` | Duplicate prevention | Active LPN/location codes unique; reprint controlled | Mis-scan risk | Test |
| `NFR-BC-07` | Encoding | UTF-8 data; GS1 FNC1 handling correct | International data | Test vectors |

---

## 12. Integration and API

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-IN-01` | API availability | Same as core availability; independent of reporting load | Integrations run continuously | Monitoring |
| `NFR-IN-02` | API latency | §3 NFR-PF-10 | Partner timeouts | Benchmark |
| `NFR-IN-03` | Idempotency | All mutating endpoints accept an idempotency key; replay safe for 24 h minimum | Retries are normal | Test |
| `NFR-IN-04` | Webhook delivery | At-least-once; exponential backoff; dead-letter after configurable attempts; signed payloads | Event reliability | Test |
| `NFR-IN-05` | Error visibility | Integration health dashboard with failure reason, payload reference, retry/replay | Silent failure is the main integration risk | Feature test |
| `NFR-IN-06` | Versioning | URL or header versioning; backward compatible within major; deprecation ≥ 90 days | Partner stability | API review |
| `NFR-IN-07` | Rate limits | Per-key limits with 429 + Retry-After; documented | Protect core | Load test |
| `NFR-IN-08` | Payload limits | Documented max size; large imports via file upload, not API | Stability | Test |
| `NFR-IN-09` | Security | OAuth2/client credentials or scoped API keys; TLS; IP allow-list optional | Partner security | Security review |
| `NFR-IN-10` | Observability | Correlation ID across inbound → processing → outbound; message log retention ≥ 30 days | Debugging | Feature test |

---

## 13. Observability and supportability

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-OB-01` | Structured logging | JSON logs with timestamp, level, tenant, user, warehouse, correlation ID; no secrets/PII | Diagnosis | Log review |
| `NFR-OB-02` | Metrics | Request rate/latency/error, queue depth, job failures, DB health, integration health | Detect degradation before users do | Monitoring |
| `NFR-OB-03` | Alerting | Critical: availability, ledger mismatch, queue backlog, integration outage, backup failure; routed to on-call | Operational resilience | Alert test |
| `NFR-OB-04` | Tracing | Distributed tracing for API → service → DB/queue | Root-cause speed | APM review |
| `NFR-OB-05` | Audit of admin actions | Impersonation (if offered) and configuration changes logged | Trust | Feature test |
| `NFR-OB-06` | Diagnostics bundle | Support can export tenant-scoped diagnostics without exposing other tenants | Support efficiency | Feature test |
| `NFR-OB-07` | Health endpoints | Liveness/readiness separate; no sensitive detail public | Deployment | Test |

---

## 14. Maintainability and extensibility

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-MT-01` | Architecture | Modular monolith with explicit domain boundaries; no premature microservices | Team size and Laravel fit (research §9) | Architecture review |
| `NFR-MT-02` | Configuration over code | Business rules in M10 configurable; new warehouse/item/rule does not require deployment | Mid-market TCO | Feature test |
| `NFR-MT-03` | Test coverage | Critical domains (ledger, allocation, receiving, shipping, permissions) have automated tests covering happy path and documented exceptions | Regression risk | CI report |
| `NFR-MT-04` | Migrations | Forward and rollback tested; no destructive migration without backup/approval | Safe upgrades | Review |
| `NFR-MT-05` | API contracts | OpenAPI spec generated/maintained; breaking changes detected in CI | Integration stability | CI |
| `NFR-MT-06` | Code quality | Static analysis, formatting, dependency audit in CI | Long-term cost | CI |
| `NFR-MT-07` | Documentation | Setup, configuration, runbook, API, data model maintained in repo | Onboarding and support | Review |
| `NFR-MT-08` | Extensibility | Events/webhooks and stable IDs allow sidecar integrations without forking core | Customer-specific needs | Architecture review |
| `NFR-MT-09` | Upgrade safety | Tenant data and configuration survive upgrades; feature flags for rollout | SaaS operations | Upgrade test |
| `NFR-MT-10` | Time to first site | A new single-site customer can be configured and transacting within 10 working days with standard data | Adoption/TCO hypothesis `[A]` | Pilot measurement |

---

## 15. Data retention, privacy and compliance

| ID | Requirement | Target | Rationale | Verification |
|---|---|---|---|---|
| `NFR-DP-01` | Operational data retention | Online ≥ 3 years; archive configurable to 7+ | Returns, audits, trend reporting | Retention test |
| `NFR-DP-02` | Audit retention | ≥ 7 years default, configurable; legal hold supported (P2) | Common audit expectation, not a legal certification | Config review |
| `NFR-DP-03` | Personal data minimisation | Only name, work email, role and operational identifiers; no unnecessary HR data | Privacy by design | Data model review |
| `NFR-DP-04` | Data subject requests | Export/correct/delete personal data where legally permitted, without breaking audit/ledger integrity (pseudonymisation where required) | GDPR-like obligations | Process test |
| `NFR-DP-05` | Consent/marketing | Product does not send marketing; operational notifications only | Scope | Review |
| `NFR-DP-06` | Sub-processors | Documented list; data processing terms available | B2B SaaS requirement | Legal review |
| `NFR-DP-07` | Breach notification | Documented process with timelines per applicable law | Incident readiness | Runbook |
| `NFR-DP-08` | Regulatory claims | Product makes **no** claim of pharmaceutical serialisation, food traceability, customs bond or fiscal compliance certification in MVP | Avoids overpromising; these are P3/vertical | Release review |

---

## 16. Environmental and operational constraints

| ID | Requirement | Target | Rationale |
|---|---|---|---|
| `NFR-EN-01` | Operating environment | Handheld use with gloves, noise, variable lighting, 0–40 °C typical warehouse; no assumption of speakers | Device and UX design |
| `NFR-EN-02` | Power/network interruptions | Safe resume, idempotent retry, no corrupt state | Real conditions |
| `NFR-EN-03` | Multi-time-zone | Warehouse-local display; UTC storage; DST-safe | Multi-site |
| `NFR-EN-04` | Units | Metric/imperial display per warehouse; base UoM storage | Customer variety |
| `NFR-EN-05` | Language | English UI in MVP; all user-facing strings externalised for future translation | PD-14 |
| `NFR-EN-06` | Currency | Single display currency; no FX or tax calculation | PD-08, ERP boundary |

---

## 17. NFR acceptance and verification plan

| Area | MVP verification | Pre-production gate |
|---|---|---|
| Performance | Load test at R1 and 3× peak; p95 targets met | Yes |
| Concurrency | 40 concurrent allocators/pickers; zero oversubscription | Yes |
| Integrity | Ledger reconciliation clean for 7 consecutive days in pilot | Yes |
| Security | OWASP ASVS L2 self-assessment + external penetration test before first paying customer | Yes |
| Backup/DR | Successful restore into a clean environment; RTO/RPO measured | Yes |
| Usability | 5 users per operational role complete core tasks; ≤ 2 h training | Yes |
| Accessibility | WCAG 2.2 AA audit of office screens | Recommended |
| Barcode | Test label suite across at least 2 scanner models and 2 printers | Yes |
| Integration | Idempotency, retry, dead-letter and replay demonstrated | Yes |
| Observability | Alerts fire for simulated failures; logs contain correlation IDs | Yes |

Targets that cannot be verified before MVP are recorded as **open decisions** in `decisions/07-assumptions-and-decisions.md` rather than silently assumed.
