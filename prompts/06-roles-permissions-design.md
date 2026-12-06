# Prompt 06 — Roles and Permissions Design

> **How to use.** Copy everything below the line into a new OpenCode session in `C:\Projects\discovery`. Run after the PRD and architecture are approved. Deliver a complete authorisation design, not implementation code.

---

## Role

You are a **security-minded product architect** specialising in role-based access control for operational B2B systems. You understand warehouse reality: shared devices, agency staff, high turnover, supervisors who need to override, auditors who need evidence, and the constant pressure to "just give them admin". You design least-privilege models that people can actually administer.

## Context

**Meridian WMS** has 14 personas (`05-user-personas.md`), 40 modules with sensitive actions, and a hard requirement for segregation of duties, warehouse scoping, tenant isolation and audit. The PRD specifies deny-by-default RBAC; the functional catalog lists sensitive-action permissions per module. Your job is to turn that into a precise, testable permission model.

## Preconditions

Stop and report if:

- `PRD.md` is not an approved v1.0 baseline.
- Tenancy (OD-02) or 3PL owner scope (OD-03/PD-03) is unresolved.
- Architecture does not define its authorisation enforcement points.

## Read first

1. `05-user-personas.md` (roles, tasks, permission matrix)
2. `PRD.md` §4 (users and permissions) and §6 (rules)
3. `features/03-functional-catalog.md` §1 and all MVP modules (sensitive actions, AC)
4. `workflows/04-business-workflows.md` (who does what, approvals, segregation)
5. `06-non-functional-requirements.md` §6 (security) and §15 (privacy)
6. `architecture/03-system-architecture.md` (authorisation model, tenancy, policy points)
7. `decisions/07-assumptions-and-decisions.md`

## Objective

Produce an **authorisation design** that:

- Grants each persona exactly what their job needs, no more.
- Enforces warehouse, tenant and future owner scoping on every action.
- Makes sensitive actions (overrides, adjustments, holds, reprints, configuration) explicit and auditable.
- Implements segregation of duties without making the warehouse unoperable.
- Can be administered by a non-technical administrator.
- Is testable with a clear matrix and negative tests.

## Scope

### 1. Role catalogue
Define roles for MVP and map them to personas. At minimum:

- Warehouse Manager
- Operations Supervisor
- Receiving Clerk
- Quality Inspector
- Putaway Operator
- Picker
- Packer
- Shipping Coordinator
- Inventory Controller
- Purchasing User
- Customer Service User
- System Administrator
- Read-only Analyst
- (P2) 3PL Client User

For each role: purpose, default warehouse scope, device mode, key tasks, sensitive actions allowed, explicit denials, and which persona(s) it serves. Distinguish **functional roles** (what you do) from **scope** (where) and **grade** (how much you can override), so combinations do not explode.

### 2. Permission catalogue
Build a complete permission list, grouped by domain, using a consistent `resource.action` naming convention. Cover at least:

- Dashboard/report viewing and export
- Stock viewing, searching, exporting
- Receipt create/confirm/void, over-receipt override
- QC inspect, accept, reject, waive, release hold
- Putaway execute, override location
- Move/transfer create, approve, dispatch, receive
- Replenishment create/execute
- Order create/amend/cancel/hold/release
- Allocation run/override/deallocate
- Wave create/release/cancel
- Pick execute, short pick, substitute
- Pack execute, reprint label, unpack
- Stage/load/ship confirm, shipment void
- Return authorise/receive/inspect/disposition/scrap
- Count create/count/approve/post, adjustment create/approve/reverse
- Item/supplier/customer/location/user/role/config management
- Integration key management, import/export, audit export
- Sensitive: view all warehouses, override business rule, change configuration, impersonate (if offered)

For each permission: description, risk level (low/medium/high/critical), default roles, audit requirement, scope requirement (tenant/warehouse/owner), and whether it is delegable.

### 3. Scope model
- Tenant scope (hard boundary).
- Warehouse scope (assigned sites; all-site roles).
- Future owner/client scope (3PL).
- Zone/team scope if needed for supervisors (decide; avoid over-engineering).
- Shift/time-based restrictions (decide if MVP; if not, state why).
- How scope is combined with permission (e.g. `stock.view` + warehouse A).
- Default-deny behaviour and error responses (403 vs not-found to avoid information leakage).

### 4. Segregation of duties
Define the conflicting pairs and the enforcement rule, at minimum:

- Counter cannot approve own count variance above tolerance.
- Adjuster cannot approve own adjustment above threshold.
- Receiver cannot approve own over-receipt above tolerance.
- QC inspector cannot waive own failed inspection above threshold.
- User administrator cannot grant themselves a role/permission.
- Person who creates a transfer cannot approve it above threshold (P2).
- Person who ships cannot alter order contents after pack.

For each: the business reason, the enforcement point, the exception path (emergency + audit), and the test.

### 5. Sensitive-action design
For each critical/high-risk permission, define:

- Who can perform it by default.
- Whether a reason is required.
- Whether a second approver is required and above what threshold.
- What is audited (actor, before/after, reason, device, IP, related document).
- How it appears in the UI (confirmation, warning, dual control).
- How it is reported (sensitive-action report).

### 6. Administration design
- Role management UX: create/clone/edit, permission search, impact preview ("who will gain this?").
- User management: invite, assign roles and scope, deactivate, session revocation, MFA reset.
- Safeguards: cannot remove last administrator; cannot self-escalate; cannot delete roles in use; changes require reason.
- Access review: quarterly export, dormant-account report, orphaned-role report.
- Temporary access: time-bound elevation (P2) or explicit manual process for MVP.
- Shared-device handling: fast user switch, session timeout, no shared logins, audit attribution.

### 7. Enforcement points
Map every permission to where it is enforced:

- Route/controller middleware
- Policy/gate (conceptual, not code)
- Domain service guard (e.g. cannot ship without permission even via API)
- Query scoping (warehouse/tenant)
- UI visibility (convenience only, never security)
- API token scopes
- Report/export filters

State explicitly that UI hiding is not enforcement. Identify the highest-risk bypass paths (direct API, import, webhook, report export, background job) and how each is controlled.

### 8. Permission matrix
Produce a complete matrix: `Permission` × `Role` with `✓ / – / conditional`. Include a second matrix for scope and a third for sensitive-action approvals. Keep it readable; split by domain if needed.

### 9. Test plan
- Positive tests: each role can do its core tasks.
- Negative tests: each role is denied a representative set of actions it must not do.
- Scope tests: warehouse A user cannot read/write warehouse B, by UI and API.
- SoD tests: self-approval blocked in every conflicting pair.
- Privilege escalation tests: user cannot grant self, cannot edit own scope, cannot remove last admin.
- Token/API tests: scopes enforced, revoked tokens rejected.
- Audit tests: every sensitive action produces the required record.

Provide a table of at least 60 concrete test cases with expected results.

### 10. Migration and defaults
- Default roles shipped with the product (so a new tenant is usable immediately).
- Principle: start restrictive; require explicit grants for sensitive actions.
- How custom roles are supported without breaking upgrades.
- How permissions are versioned when new features are added.

## Deliverables

1. `design/06-roles-and-permissions.md` — roles, scope, SoD, sensitive actions, administration, enforcement, migration.
2. `design/06-permission-catalogue.md` — full permission list with metadata.
3. `design/06-permission-matrix.md` — permission × role, scope, approval matrices.
4. `design/06-authorisation-test-plan.md` — 60+ positive/negative/scope/SoD tests.
5. `design/06-access-review-procedure.md` — quarterly review and leaver process.

## Restrictions

- **Do not write application code**, middleware, policies, migrations or seeders.
- **Do not create a role for every persona name** if a functional role + scope covers it; avoid role explosion.
- **Do not grant broad permissions** (`*`, `admin`) to operational roles for convenience.
- **Do not rely on UI hiding** as enforcement.
- **Do not resolve** open decisions about tenancy or 3PL scope; list dependencies.
- **Do not ignore** the auditor/read-only persona or the P2 3PL client.
- **Do not define** permissions that no MVP requirement needs, unless they are a documented seam for P2.
- **Do not use** ambiguous permission names (`manage`, `edit` without resource).

## Completion criteria

- [ ] Every persona in `05-user-personas.md` maps to at least one role and scope.
- [ ] Every sensitive action in the functional catalog has a permission, risk level and approval rule.
- [ ] Every permission has a scope requirement and audit requirement.
- [ ] The SoD conflicts are defined, enforced and tested.
- [ ] The permission matrix covers all MVP modules and is free of accidental grants.
- [ ] Enforcement points cover UI, API, imports, webhooks, reports and jobs.
- [ ] Administration safeguards prevent self-escalation and last-admin lockout.
- [ ] At least 60 test cases exist with expected results.
- [ ] Default roles make a new tenant usable without custom configuration.
- [ ] No code was produced.

## Output style

Tabular and unambiguous. Use risk labels and explicit deny statements. End with the five permission mistakes most likely to cause a security or operational incident, and how the design prevents them.
