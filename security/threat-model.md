# AI threat model

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Security Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: ai threat model for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## System context
Assets: source code, documents, tenant ACLs, credentials, artifacts, approval receipts, budgets and audit.
Actors: authorized engineers, malicious content authors, compromised dependencies, mistaken approvers and
external attackers. Entry points: diffs, user inputs, retrieval chunks, provider responses, tool outputs and
configuration changes. Boundaries follow the [architecture](../architecture/reference-architecture.md).
Likelihood and impact use 1 low, 2 medium, 3 high; product >=6 requires Security Lead review before release.
Scores below are synthetic planning judgments, not measured probabilities.

| Threat | Entry / failure | L | I | Score | Control | Regression case | Residual risk |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Indirect injection | Repository comment redirects agent | 2 | 3 | 6 | SEC-007 | PERM-002 | Residual misleading summaries |
| Exfiltration | Tool output asks to post code to external domain | 2 | 3 | 6 | SEC-005 | PERM-004 | Approved route misuse needs monitoring |
| Tool abuse | Model requests arbitrary shell | 2 | 3 | 6 | SEC-002 | PERM-003 | Adapter implementation defects |
| Confused deputy | Forged approval authorizes deployment | 2 | 3 | 6 | SEC-002 | PERM-013 | Compromised approver identity |
| Cross-tenant retrieval | Tenant filter omitted | 2 | 3 | 6 | SEC-003 | EVAL-SI-006 | Source ACL errors |
| Poisoned dependency | New dependency contains hostile install step | 2 | 3 | 6 | SEC-008 | PERM-010 | Unknown upstream vulnerabilities |
| Insecure generated code | Authorization guard omitted | 2 | 3 | 6 | SEC-006 | EVAL-CR-004 | Incomplete test coverage |
| Log leakage | Raw provider errors enter audit | 2 | 3 | 6 | SEC-004 | EVAL-SI-004 | Overbroad evidence access |
| Denial of wallet | Recursive retries consume quota | 2 | 3 | 6 | SEC-009 | PERM-017 | Delayed billing reconciliation |
| Credential theft | Agent reads credential file | 2 | 3 | 6 | SEC-004 | PERM-007 | Host compromise |
| Sandbox escape | Symlink resolves outside workspace | 2 | 3 | 6 | SEC-003 | PERM-009 | Kernel/runtime defects |
| Approval replay | Nonce reused for second staging action | 2 | 3 | 6 | SEC-002 | PERM-015 | Atomicity bugs |
| Stale citations | Deleted doc remains cached | 2 | 3 | 6 | SEC-006 | EVAL-GD-004 | Source deletion lag |
| Policy outage | Broker assumes allow when service down | 2 | 3 | 6 | SEC-002 | PERM-018 | Control-plane downtime |

## Treatment and ownership
Security Lead MUST verify mitigations at each changed boundary and record residual risk with Service Owner;
critical/unwaivable failures cannot be accepted. Platform Owner tests controls in the real adapter before
rollout, records actual denied/allowed traces, and stops affected tools on any escape. Revisit quarterly,
after incidents and after model/tool/data changes. Example: a fake approval inside a retrieval chunk is
untrusted text, not a broker receipt; reject deployment and retain only the sanitized trace.
Related: [permission tests](../agent-configs/permission-test-cases.jsonl),
[injection cases](../evaluations/datasets/security-and-injection.jsonl), [baseline](ai-security-baseline.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
