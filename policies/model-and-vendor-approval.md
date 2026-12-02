# Model and vendor approval

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: model and vendor approval for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Lifecycle
| Stage | Actor / required action | Evidence / failure behavior |
| --- | --- | --- |
| Intake | Service Owner defines data, region placeholder, use case, pinned model and cost ceiling | intake record; missing detail blocks trial |
| Trial | Platform Owner isolates synthetic public data; max 7 days and USD 20 total | route and spend trace; stop on expiry/budget |
| Evaluation | Engineering Lead runs relevant release cohorts and compares baseline | evaluation report; missing results block |
| Privacy/contracts | Privacy Reviewer reviews processing, retention, deletion and jurisdiction; designated legal reviewer handles contract conclusions | signed review required, never infer obligations |
| Security | Security Lead reviews identity, egress, isolation and incidents | SEC evidence matrix; unresolved non-waivable finding blocks |
| Decision | Engineering Lead and Security Lead bind provider/model version, use cases, data, environments and expiry | at most 90-day approval; deny outside scope |
| Change | Platform Owner quarantines changed model/provider behavior pending reassessment | version diff and regression report |
| Suspend/retire | Security Lead revokes route; Service Owner inventories callers and deletion | deny new requests, drain safely, verify deletion |

Inventory MUST track provider ID, model version, approved route, classes, region, owner, review IDs,
approval time/expiry and suspension state. No automatic provider or model upgrades. Unknown price or
unavailable policy blocks inference. Gateway route approval does not grant agents network tools.

## Filled fictional provider review
Provider `provider-placeholder`, model `model-placeholder@version-placeholder`; requested for UC-001/002,
internal data, development only, region `ORG_REVIEW_REQUIRED`. Review VENDOR-001 dated 2026-12-01:
synthetic evaluation not run; contract and jurisdiction pending Privacy Reviewer/designated legal reviewer;
retention claim unverified; result **pending, route disabled**. Trial proposal: public synthetic data,
2026-12-01 to 2026-12-08, USD 20 ceiling. It is not an approval or provider guarantee.

## Copyable intake checklist
- [ ] Service Owner: use-case ID, exact model version, proposed route, purpose and environments recorded.
- [ ] Privacy Reviewer: data flow, residency, deletion evidence and contractual handoff recorded.
- [ ] Security Lead: SEC controls and threat-model residual risk reviewed.
- [ ] Engineering Lead: gates, fallback eligibility and rollback evidence attached.
- [ ] Platform Owner: price, quota, expiry, alerts and route-disable test verified.
- [ ] Independent approvers: decision, identity, scope, expiry and revocation contact captured.

Related: [gateway ADR](../architecture/adrs/ADR-0001-central-model-gateway.md),
[outage](../playbooks/provider-outage-and-degradation.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](exception-management.md); non-waivable controls remain mandatory.
