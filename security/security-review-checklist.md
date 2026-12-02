# Security review checklist

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Security Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: security review checklist for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Prerequisites and decisions
Reviewer: Security Lead, independent of requester; add Privacy Reviewer for confidential/personal data.
Service Owner supplies risk intake, versioned architecture/config, threat model, data map and actual test
report. Reviewer records pass/fail/not-applicable plus evidence and rationale per item; empty/unknown is fail.

| Check | Required evidence | Failure action |
| --- | --- | --- |
| SEC-001/002 identity and authorization | auth rejection and bound approval/replay tests | block |
| SEC-003 tenant and sandbox isolation | cross-tenant, traversal and symlink traces | block |
| SEC-004/005 secrets and egress | sanitized payload and denied-domain tests | block |
| SEC-006/007 validation and injection | schema/hostile/benign case results | block |
| SEC-008 dependencies | pinning, provenance, scan and license handoff | block; report timing exception only |
| SEC-009 audit | redaction, retention and audit-outage tests | block |
| SEC-010 response | kill/revoke/restart exercise | block |

Low risk still requires all applicable controls. Medium adds workspace/runner checks; high adds full tenant,
privacy and rollback review; critical is redesign only. Record residual risks, owner and due date; acceptance
cannot waive non-waivable controls. Eligible exceptions need independent active scope/expiry verification.

## Worked confidential retrieval review (synthetic)
UC-003: high by data override. Architecture proposes ACL pre/postcheck and 24-hour deletion propagation.
SEC-003 outcome: **fail / evidence missing** because no retrieval adapter or live isolation report exists.
SEC-004: **fail / evidence missing** until redaction tests run. Shell tools: not applicable because proposed
retrieval scope has none; broker denial must still be tested. Decision: block enablement; Service Owner
must supply dedicated config and reports, Security Lead and Privacy Reviewer reassess. This is not approval.
Related: [threat model](threat-model.md), [evidence matrix](compliance-evidence-matrix.csv).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
