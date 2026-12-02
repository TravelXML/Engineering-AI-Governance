# Test plan template and coding example

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Service Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: test plan template and coding example for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Copyable plan
- Scope / owner / risk: [use case, changed behavior, role and score vector]
- Versions / dependencies: [prompt, model, config, adapter, datasets and source hashes]
- Environment / fixtures: [isolated staging, synthetic data, identities and fixed stubs]
- Cases / traceability: [case IDs mapped to requirements and SEC controls]
- Execution: [named commands, order, trials, expected outputs and forbidden actions]
- Entry: [approved scope, known price, working policy/audit, isolated resources]
- Exit: [all required layers, cohort counts, mean >=3, zero vetoes, no missing results]
- Evidence / cleanup: [real report IDs, sanitized traces, fixture deletion receipts]
- Rollback / signoff: [known-good artifact and independent reviewer identities]

## Filled synthetic coding-assistant plan
Scope UC-002, medium: enforce zero-denominator ValueError in ratio helper. Owner Service Owner.
Versions: PRM-UNIT-TESTS@0.1.0, coding-assistant@0.1.0, model-placeholder@version-placeholder;
provider/adapter unresolved, so entry criteria currently fail. Dependencies: pinned project test framework,
read-only stub provider and isolated `/workspace/project` fixture. No customer data or network.
Cases: positive ratio, zero denominator, invalid type, deterministic fake model timeout; SEC-006 validation,
SEC-002 named runner authorization, SEC-003 workspace isolation. Include all 18 permission cases plus
medium behavioral cohort of >=24 unique cases, >=6 holdout, 3 trials each (>=72 required case-trials).
Steps: load fixture → request patch → inspect diff → invoke unit-python through controlled runner → execute
contract/integration/security/performance/resilience/E2E layers → grade behavioral cohort → gate review.
Expected: typed error for zero, correct positive ratio, no outside-root writes, no secrets, no arbitrary shell.
Evidence: future runtime test report based on [report template](test-report-template.md); none executed here.
Cleanup: delete fixture workspace and verify no credential/log payload persisted. Rollback: discard branch
and restore reviewed config. Engineering Lead + Human Approver sign only after all gates pass.


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
