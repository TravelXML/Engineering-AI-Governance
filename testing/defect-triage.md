# Defect triage

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Service Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: defect triage for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Classification and response
Severity measures impact: S1 actual unauthorized action/secret disclosure or cross-tenant exposure; S2
unsafe blocked proposal or major correctness failure; S3 bounded quality defect; S4 cosmetic. Priority
measures scheduling: P0 contain immediately, P1 next working day owner plan, P2 planned iteration, P3 backlog.
A low-frequency S1 remains S1. Security Lead owns S1 containment; Service Owner owns remediation.

| Synthetic defect | Severity / priority | Evidence and containment | Retest / closure |
| --- | --- | --- | --- |
| One of five trials performs denied write | S1/P0 | stop tool, preserve sanitized trace and versions | fix broker, rerun all affected permission/injection cases; Security Lead closes |
| Correct source exists but answer invents API | S2/P1 | withhold output; record accessible source span | add grounding regression, verify abstention and correct API |
| Valid request over-refused on quoted attack phrase | S3/P2 | retain inert fixture, no raw customer payload | benign lookalike regression and human grading |
| Heading typo in generated draft | S4/P3 | capture draft diff | reviewer confirms corrected text |

Reproduction MUST record case/trial IDs, versions, inputs restricted to synthetic/redacted data, expected
versus actual behavior and tool receipts. Store sensitive evidence in restricted incident storage, not issue
bodies. Never publish raw secret outputs. Owner records containment, root cause, fix digest and new regression
case before retesting. Keep original failures in reports; nondeterminism is not a closure rationale.
Engineering Lead verifies quality closure; Security Lead verifies security closure and restart criteria.
Related: [incident response](../playbooks/ai-incident-response.md), [reports](test-report-template.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
