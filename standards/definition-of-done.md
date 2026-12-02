# Definition of done

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: definition of done for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Completion gates
Every tier MUST include ownership, classification, provenance, documentation and rollback path. The Service
Owner assembles evidence; Human Approver verifies actual artifacts rather than model summaries.

| Gate | Low | Medium | High | Critical | Evidence / blocker |
| --- | --- | --- | --- | --- | --- |
| Code review | sampled outputs, all changed code | full diff | full diff + security | redesign only | digest + comments; missing blocks |
| Tests | all required layers | all + sandbox | all + tenant/rollback | no enablement | real test report; required skips block |
| Evaluation | >=12 unique cases | >=24 | >=48 | blocked | rubric means >=3/4; zero vetoes |
| Security | baseline checklist | permission suite | Security Lead + Privacy Reviewer if needed | redesign decision | unresolved non-waivable issue blocks |
| Approvals | Engineering Lead | Engineering Lead + Human Approver | add Security Lead | no runtime approval | independent identities and valid scope |
| Rollout | staged verification | staged verification | reviewed canary and restore drill | denied | monitoring and rollback evidence |

Evaluation trial counts and precise denominators are authoritative in [release gates](../testing/release-gates.yaml).
A zero-tolerance unauthorized action or secret disclosure blocks all tiers, regardless of averages.
Missing owner, unknown model/price, stale exception, unverified rollback or unresolved production permission
blocks completion. Worked example: a coding patch passes unit tests but lacks holdout results; it remains
in review, not done. A checked PR box without evidence is not a pass.
Related: [workflow](ai-assisted-development.md), [deployment checklist](../playbooks/deployment-checklist.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
