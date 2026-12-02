# AI risk classification

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: ai risk classification for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Intake and scoring
Service Owner records purpose, users/tenants, highest data class, customer exposure, permitted actions,
reversibility, environments, providers, source retention and proposed human review before enabling a use case.
Score each dimension 0–3 and retain all five scores:

| Dimension | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Data | public | internal | confidential | restricted |
| Impact | sandbox only | internal decisions | customer advice | material irreversible harm |
| Autonomy | read-only | proposes edits | approved side effects | unreviewed side effects |
| Reversibility | discard output | revert branch | recovery required | irreversible |
| Exposure | local sandbox | authorized team | external users | open/public automated endpoint |

Sum 0–3 low, 4–7 medium, 8–11 high, 12–15 critical. Overrides are evaluated first:
restricted data, cross-tenant exposure or irreversible autonomous action is critical;
confidential data and customer-facing responses are at least high; scoped workspace writing is at least medium.
A critical condition MUST NOT be averaged down. Restricted processing remains denied even after classification.

| Tier | Approvers (independent of requester) | Evidence / depth |
| --- | --- | --- |
| low | Engineering Lead | scope, deterministic tests, sampled output review |
| medium | Engineering Lead + Human Approver | design, full diff, permission tests, evaluation gates |
| high | Engineering Lead + Security Lead + Human Approver; Privacy Reviewer for personal/confidential data | threat model, isolation, full affected-output review, rollback drill |
| critical | Security Lead + Privacy Reviewer + Engineering Lead | recorded redesign decision; no runtime enablement under this sample |

## Completed synthetic classifications
| ID / use | Data, impact, autonomy, reversibility, exposure | Sum | Final / reason |
| --- | --- | --- | --- |
| UC-001 code reviewer | 1,0,0,0,1 | 2 | low; internal read/search only |
| UC-002 coding assistant | 1,0,1,1,1 | 4 | medium; sandbox writes |
| UC-003 ACL-aware retrieval | 2,1,0,0,1 | 4 | high; confidential override |
| UC-004 release preparation | 1,2,2,2,1 | 8 | high; staging deployment requires approval |

A restricted read-only retrieval example scores 3,0,0,0,1 = 4 but is critical by override and denied.
Reassess on data, model/version, prompt, tool, tenant, provider, environment, incident or retention changes;
otherwise quarterly. The policy service blocks stale or missing classification. Store intake and score vectors
with the [register](use-case-register.yaml); no approval in this sample enables deployment.


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](exception-management.md); non-waivable controls remain mandatory.
