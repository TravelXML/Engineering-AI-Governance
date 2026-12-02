# Reusable prompt catalog
Draft samples, version 0.1.0, example date 2026-12-01. Owner: Engineering Lead. No prompt is approved.
The [repository-generation pack](repository-generation/README.md) authors this repository; it is separate
from the task prompts below. Allowed input is sanitized public/internal data for every supplied prompt.

| ID / prompt | Purpose | Required variables | Risk | Owner | Version / review | Evaluation |
| --- | --- | --- | --- | --- | --- | --- |
| [PRM-CODE-REVIEW](code-review.md) | Code review | diff, context, standards | low | Engineering Lead | 0.1.0 / draft_unreviewed | [EVAL-WF-001, EVAL-WF-002](../evaluations/datasets/workflow-prompts.jsonl) |
| [PRM-UNIT-TESTS](unit-test-generation.md) | Unit-test generation | code, interfaces, framework, requirements | medium | Engineering Lead | 0.1.0 / draft_unreviewed | [EVAL-WF-003, EVAL-WF-004](../evaluations/datasets/workflow-prompts.jsonl) |
| [PRM-ARCHITECTURE](architecture-review.md) | Architecture review | proposal, principles, adrs | high | Engineering Lead | 0.1.0 / draft_unreviewed | [EVAL-WF-005, EVAL-WF-006](../evaluations/datasets/workflow-prompts.jsonl) |
| [PRM-SECURITY](security-review.md) | Security review | scope, code, threat_model, controls | high | Engineering Lead | 0.1.0 / draft_unreviewed | [EVAL-WF-007, EVAL-WF-008](../evaluations/datasets/workflow-prompts.jsonl) |
| [PRM-DOCUMENTATION](documentation-generation.md) | Documentation generation | code, decisions, target_path, source_paths | low | Engineering Lead | 0.1.0 / draft_unreviewed | [EVAL-WF-009, EVAL-WF-010](../evaluations/datasets/workflow-prompts.jsonl) |
| [PRM-INCIDENT](incident-triage.md) | Incident triage | incident, sanitized_events, service_context | high | Engineering Lead | 0.1.0 / draft_unreviewed | [EVAL-WF-011, EVAL-WF-012](../evaluations/datasets/workflow-prompts.jsonl) |

Promotion: owner freezes prompt digest and variable/output contracts, executes required regressions with a
pinned model/config, obtains independent Engineering Lead and risk-tier reviewer evidence, and registers
scope and expiry. Until then keep disabled for real use. Approval never changes broker permissions.
Use the [template](prompt-template.md) and [prompt standard](../standards/prompt-engineering-standard.md).
