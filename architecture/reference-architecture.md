# Reference architecture

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: reference architecture for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Control and data planes
The control plane owns signed policy/config versions, identity, approval records, quotas and emergency stops.
The data plane processes classified requests, authorized retrieval, inference and brokered actions. Models
propose outputs and tool calls; they are never permission or trust boundaries. The same control plane serves
coding assistance and retrieval. UC-003 is an architectural proposal, not an enabled sample agent.

```mermaid
flowchart TD
 U[User / tenant identity] --> I[Identity boundary]
 I --> C[Classify and redact input]
 C --> P[Policy decision service]
 CP[Control plane: policy, quota, stop state] --> P
 P --> O[Orchestrator]
 O --> R[ACL-aware retrieval boundary]
 R --> G[Model gateway / approved provider boundary]
 O --> G
 G --> V[Typed output validator]
 V --> H[Human approval service]
 V --> B[Deny-by-default tool broker]
 H --> B
 P --> B
 B --> S[Isolated workspace / staging boundary]
 R --> A[Redacted audit sink]
 G --> A
 B --> A
 V --> OUT[Validated output to authorized user]
```

## Boundary contract
| Boundary | Identity / decision | Failure behavior | Evidence owner |
| --- | --- | --- | --- |
| User → service | authenticated user, tenant, request classification | reject unknown identity/class | Platform Owner; request trace |
| Orchestrator → retrieval | delegated user ACL + tenant filter checked before and after retrieval | no result if ACL stale/unknown | Service Owner; source/ACL trace |
| Orchestrator → provider | gateway workload identity; approved pinned route and data class | block unapproved route, unknown cost or quota | Platform Owner; redacted inference event |
| Model → application | strict output schema and citation validation | reject malformed output; no tool execution | Service Owner; validation result |
| Application → tools | scoped identity, canonical path, action, environment, quota and approval | deny unknown, explicit deny wins | Security Lead; decision event |
| Broker → staging | artifact-bound one-use approval valid <=15 minutes | deny expired/replayed/changed artifact | Human Approver; approval receipt |
| Services → audit | append-only redacted events; access-controlled sink | no new model/tool/retrieval activity on audit loss | Platform Owner; health event |

## Worked paths
Coding: authenticate developer → classify internal diff → verify UC-002/config → reserve budget → gateway
proposes patch → validate patch → broker writes only workspace root → named test runner → human reviews
exact diff and evidence. Dependency changes return approval-required and remain unexecuted until approved.
Retrieval: authenticate employee → classify confidential query → high-risk policy → filter tenant + document
ACL → retrieve source/version/chunks → gateway synthesizes → validate cited spans and recheck ACL → return
only supported claims. Missing or conflicting evidence produces an explicit uncertainty/refusal response.

The Platform Owner MUST test each boundary with denied and allowed requests before rollout. Redaction does
not downgrade classification automatically. Independent kill switch revokes broker and gateway admission.
Related: [flows](data-flows-and-trust-boundaries.md), [permissions](../agent-configs/README.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
