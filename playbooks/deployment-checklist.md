# Deployment checklist

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Service Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: deployment checklist for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Sequential evidence checklist
All source paths below exist in this sample; they define requirements/templates, not completed runtime proof.
Real execution reports/receipts MUST be linked from the organization's future runtime release record.
No such runtime store or execution evidence is supplied here. Every step is blocking until verified.

| Step / actor | Prerequisite | Action | Expected evidence | Failure / next step |
| --- | --- | --- | --- | --- |
| 1 / Service Owner | registered classified use case | verify scope and owner using policies/use-case-register.yaml and policies/ai-risk-classification.md | runtime intake with risk vector | unknown data/owner → stop |
| 2 / Platform Owner | reviewed immutable artifacts | validate agent-configs/release-assistant.yaml against agent-configs/agent-config.schema.json; bind prompt/model/config/adapter hashes | real schema/permission report and reviewed registry | disabled/unapproved route or placeholder → stop |
| 3 / Engineering Lead | pinned cohort and candidate | evaluate testing/release-gates.yaml using evaluations/scoring-rubric.yaml and evaluations/evaluation-plan.md | full actual report; examples are not evidence | missing/skipped/insufficient data or any veto → block |
| 4 / Security Lead + Privacy Reviewer if applicable | threat model and actual tests | complete security/security-review-checklist.md and security/compliance-evidence-matrix.csv | signed review and active eligible exception records | non-waivable gap → block |
| 5 / Platform Owner | known-good versions and independent emergency access | verify playbooks/rollback-and-kill-switch.md in isolated exercise | stop, restore and integrity receipts | rollback not verified → stop |
| 6 / Human Approver | exact artifact, action, resource and staging target | independently issue <=15-minute authenticated approval binding requester/approver/digest/environment/nonce | valid single-use receipt | expired/replayed/mismatched → deny and re-review |
| 7 / Platform Owner | live policy/audit/budget and receipt | dispatch staging deployment once; verify target and consume nonce atomically | dispatch and deployment digest receipts | uncertain outcome → reconcile; never blind retry |
| 8 / Service Owner | staging health and fresh approval per deployment action | follow 5/25/100% checkpoints in playbooks/model-and-prompt-release.md, >=15 minutes each | checkpoint reports, latency/cost and zero-veto monitoring | regression, audit loss or cap → stop/rollback |
| 9 / Service Owner | final checkpoint passed | reconcile spend, verify ACL/deletion behavior and archive postrelease review | signed release record and accountable monitoring owner | unexplained state → incident/rollback review |

## Worked sample staging release
Release REL-SAMPLE-001: UC-004, high risk; release-assistant@0.1.0 and synthetic artifact digest
`sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa` to `service:example-staging`.
Required evaluation: >=48 unique cases, >=12 holdout, 5 trials/case (>=240); all five means >=3, zero vetoes.
Proposed approver approver@example.com differs from requester@example.com. Example receipt issued
2026-12-01T09:55:00Z, expires 2026-12-01T10:10:00Z, nonce `synthetic-staging-once`; valid only for that action,
digest and target, consumed once. This fictional record grants nothing. Current outcome: **BLOCKED** at 2
and 3: config disabled, route/provider unresolved, no adapter or executed gates. No deployment occurred.
Production deployment is denied even with a human receipt in the sample agent configuration.
Related: [release workflow](model-and-prompt-release.md), [report](../testing/test-report-template.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
