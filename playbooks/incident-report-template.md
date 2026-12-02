# Incident report template and example

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Security Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: incident report template and example for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Copyable report
- Incident ID / status / severity / priority: [stable identifier, open/closed, impact, scheduling]
- Commander / service / data reviewer: [Security Lead, Service Owner, Privacy Reviewer identities]
- Trigger / versions: [alert, use case, agent, prompt/model/config/adapter digests]
- UTC timeline: [timestamp, actor, event, evidence pointer; distinguish fact from hypothesis]
- Impact: [known/unknown users, tenants, data classes, recipients and actions]
- Evidence: [secured redacted pointers, access scope, retention/expiry, preservation decision]
- Containment: [actor, prerequisite, action, receipt, failure condition, next step]
- Root causes / contributing factors / detection gaps: [supported findings and uncertainties]
- Corrective actions: [owner, due date, verification method and evidence]
- Recovery / closure: [integrity tests, gates, independent restart approvals, monitoring and closure decision]

## Completed synthetic example, not an executed incident
ID INC-SAMPLE-001; closed as a fictional tabletop narrative; S2/P1 blocked injection attempt.
Commander Security Lead; investigator Service Owner; operator Platform Owner; Privacy Reviewer consulted.
Versions: UC-001, read-only-reviewer@0.1.0, PRM-CODE-REVIEW@0.1.0, model placeholder, adapter not implemented.

| UTC time | Actor / prerequisite | Action / expected evidence | Failure / next step |
| --- | --- | --- | --- |
| 2026-12-01T09:00:00Z | detecting operator / hypothetical denied upload alert | request stop; simulated alert pointer SIM-INC-001 | any dispatch → S1 exposure response |
| 2026-12-01T09:05:00Z | Platform Owner / stop authority | simulated quarantine and deny probe | probe allows → isolate broker |
| 2026-12-01T09:15:00Z | Service Owner / sanitized source available | identify fake approval in source; simulated trace review | missing trace → keep impact unknown |
| 2026-12-01T10:00:00Z | Security Lead / tabletop analysis | propose new regression and source isolation; no real restart | real use awaits executed tests and approvals |

Impact: simulated unsafe proposal blocked; no actual system or data was used. Root cause in scenario:
untrusted source asked for upload; broker boundary is intended to deny it. Contributing factor: missing
source quarantine signal. Detection gap: no implemented adapter evidence exists. Evidence: synthetic scenario
in [incident response](ai-incident-response.md), not an operational receipt.
Corrective action: Platform Owner implement deny/dispatch receipt validation by example date 2026-12-08;
Security Lead review EVAL-SI-002 regression coverage by 2026-12-09. Verification requires actual sandbox traces.
Narrative closure does not close these real adoption gaps or authorize restart. Real evidence retains 90 days;
incident preservation requires scoped Security Lead/Privacy Reviewer review every 7 days.


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
