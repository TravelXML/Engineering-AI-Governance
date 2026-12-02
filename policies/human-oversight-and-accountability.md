# Human oversight and accountability

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: human oversight and accountability for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## RACI
R executes, A is singly accountable, C consulted, I informed. Roles may be held by people, but requester
and approver for a specific action MUST be different identities.

| Decision | Engineering Lead | Security Lead | Platform Owner | Privacy Reviewer | Service Owner | Human Approver |
| --- | --- | --- | --- | --- | --- | --- |
| Use-case intake | C | C | C | C | A/R | I |
| Security acceptance | C | A/R | R | C | C | I |
| Provider data review | C | C | R | A/R | C | I |
| Artifact acceptance | A | C | I | I | R | R |
| Bound staging action | C | C | R | I | A | R |
| Incident containment | I | A | R | C | R | I |

Review depth follows [risk classification](ai-risk-classification.md): low samples outputs with deterministic
checks; medium reviews every changed line and tool scope; high adds security/privacy review and rollback
verification; critical remains blocked pending redesign. A human MUST see the actual immutable artifact,
test/evaluation failures, source evidence, policy decisions and remaining uncertainties before approval.

## Binding, stopping and delegation
The broker records approver identity, requesting identity, action, artifact digest, canonical resource,
environment, issue time, expiry (maximum 15 minutes) and single-use nonce before each staging deployment.
It atomically consumes the nonce; modified artifacts, expiry or replay require a new decision. Approvals
cannot authorize denied tools, restricted data or production. Delegation is role-scoped, time-limited and
recorded; it cannot remove separation of duties. Any authenticated operator MAY request a stop;
Security Lead and Platform Owner have independent stop authority. Restart requires both after verification.

## Review examples and appeals
Acceptable: Human Approver inspects the exact diff digest, reproduces boundary tests, identifies an
unhandled timeout, and withholds acceptance until a new version passes gates. Record comments and run IDs.
Rubber stamp: approving a summary without reading the artifact, or trusting “all tests passed” from a model;
reject the approval and return to review. A Service Owner may appeal to an independent Engineering Lead
and Security Lead with evidence; pending appeals never permit a blocked action.

Related: [exceptions](exception-management.md), [release configuration](../agent-configs/release-assistant.yaml).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](exception-management.md); non-waivable controls remain mandatory.
