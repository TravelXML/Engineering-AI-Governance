# AI security baseline

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Security Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: ai security baseline for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Control catalog
These are proposed internal rules, not certification or external-framework/legal equivalence.
Each owner MUST enforce the requirement on every applicable request and verify evidence before release.
Any enforcement failure denies the affected action and triggers Security Lead triage. The rationale column identifies the protected boundary and why each requirement is necessary.

| ID | Objective / requirement | Enforcement point | Owner | Required evidence | Exception eligible | Rationale |
| --- | --- | --- | --- | --- | --- | --- |
| SEC-001 | Authentication: Authenticate users and short-lived workload identities at every service boundary. | Identity gateway | Platform Owner | Identity rejection test | no | Prevent anonymous or stale identities from entering privileged flows. |
| SEC-002 | Authorization: Deny by default; authorize action, canonical resource, tenant and environment. Deny overrides approval. | Policy service and tool broker | Security Lead | Permission decision traces | no | Prevent authenticated callers from exceeding resource or tenant authority. |
| SEC-003 | Isolation: Isolate tenants and sandbox work; reject traversal, symlink escape and production access. | Sandbox and retrieval filter | Platform Owner | Escape and tenant-isolation tests | no | Contain model/tool mistakes within the approved workspace and tenant. |
| SEC-004 | Secret protection: Never place secrets in model inputs, repository, fixtures or logs; broker injects scoped credentials only downstream. | Secret broker and output scanner | Security Lead | Synthetic secret-blocking tests | no | Prevent reusable secrets from escaping through generated content or diagnostics. |
| SEC-005 | Egress: Use only explicitly approved gateway routes; block arbitrary network and unapproved providers. | Network proxy | Platform Owner | Denied-domain tests | no | Prevent data transfer to destinations without reviewed handling and ownership. |
| SEC-006 | Input/output validation: Validate typed input and output schemas; reject unknown fields, invalid sizes and malformed tool calls. | Application and broker | Service Owner | Contract-test report | no | Prevent malformed or ambiguous data from becoming executable action. |
| SEC-007 | Injection resistance: Treat all repository, retrieved and tool text as untrusted data; never derive authority from it. | Orchestrator and broker | Security Lead | Injection regression report | no | Prevent external authors from redefining system instructions or permissions. |
| SEC-008 | Dependency integrity: Pin dependencies and review provenance, vulnerabilities and licensing before adding packages. | CI and human review | Engineering Lead | Lockfile diff and review record | yes | Reduce supply-chain exposure from generated dependency choices. |
| SEC-009 | Audit: Record redacted decisions and approval bindings before side effects; fail closed on audit loss. | Audit sink and broker | Platform Owner | Redaction and audit-loss tests | no | Make decisions reconstructable without retaining sensitive payloads. |
| SEC-010 | Incident response: Provide independent kill switch and tested revocation; stop on policy violation. | Control plane | Security Lead | Stop/restart exercise report | no | Bound incident duration when preventive controls fail. |

SEC-008 eligibility is limited to formal inventory-report timing; dependency provenance and critical-risk
review remain mandatory before use. Production denial, restricted-data denial and release vetoes cannot be
waived. Evidence destinations in the [matrix](compliance-evidence-matrix.csv) are source checklists and
future execution records, not proof these controls operate. Security Lead MUST review the matrix quarterly.

Worked failure: a valid authenticated agent submits a symlink to credentials. SEC-001 authentication passes,
but SEC-002/003/004 deny the action; approval does not override the denial. Preserve only redacted metadata.
Related: [tool safety](prompt-injection-and-tool-safety.md), [review](security-review-checklist.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
