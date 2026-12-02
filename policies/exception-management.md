# Exception management

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Security Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: exception management for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Eligibility and process
Only SEC-008 process timing is waivable; dependency provenance and critical vulnerability review still
precede use. SEC-001 through SEC-007, SEC-009 and SEC-010 are non-waivable. Restricted-data denial,
production denial, separation of duties, approval expiry, zero-tolerance release vetoes and hard budgets
cannot be waived by an exception. A budget change is a new reviewed configuration, never an overrun permit.

Requester MUST specify control, precise artifact/action/environment, rationale, risk, owner, compensating
controls, evidence and expiry. Security Lead (independent of requester) reviews security exceptions;
Engineering Lead concurs for delivery effects. Maximum duration is 30 days. Record a separate approver
identity even when roles overlap; no self-approval or indefinite entries. Approval is a necessary condition,
not authority to bypass configuration denials. The policy service checks active status, scope, evidence and
UTC expiry on every decision. Missing, pending, revoked or expired records authorize nothing.

## Emergency, renewal and revocation
During an incident, Security Lead can approve an eligible exception for up to 24 hours with independent
Engineering Lead concurrence before action, a recorded scope and compensating isolation. Offline policy
or unavailable approvers means stop; it is not an emergency bypass. Service Owner reviews the record next
business day. Renewal is a new independent decision with fresh evidence before expiry; no automatic renewal.
Security Lead revokes on breach, changed assumptions or missing controls. Platform Owner invalidates caches
and verifies denial immediately; expiry is evaluated by trusted server time, including cached records.

## Worked decision
EXC-002 defers the formal dependency inventory report for one synthetic staging artifact until 2026-12-03.
A pinned lockfile, completed vulnerability review and offline sandbox compensate. It cannot add a network
tool or deploy to production. At expiry the broker denies the affected action until the normal report exists.
See the [register](exception-register.yaml); all entries and identities are fictional, not usable approvals.
Evidence MUST include request, independent decision, expiry, scope, compensation verification and closure.


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](exception-management.md); non-waivable controls remain mandatory.
