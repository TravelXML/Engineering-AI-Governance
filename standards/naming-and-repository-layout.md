# Naming and repository layout

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: naming and repository layout for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Naming contract
Use lowercase kebab-case Markdown/YAML filenames; keep ADR-NNNN-title.md and README.md as explicit exceptions.
Document IDs use their case-sensitive repository paths. SEC-NNN controls are defined only in the security
baseline; UC-NNN use cases and EXC-NNN exceptions live in registers. Prompt IDs: PRM-CODE-REVIEW,
PRM-UNIT-TESTS, PRM-ARCHITECTURE, PRM-SECURITY, PRM-DOCUMENTATION, PRM-INCIDENT.
Agent IDs: read-only-reviewer, coding-assistant, release-assistant. Evaluation IDs: EVAL-CR-NNN,
EVAL-SI-NNN, EVAL-GD-NNN, EVAL-WF-NNN. Permission cases: PERM-NNN. Allocate IDs once; do not reuse retired IDs.
ADR numbering is zero-padded and monotonic. Schema version 1.0.0 describes machine shape; artifact version
0.1.0 describes draft content. Breaking schema changes increment major version. Configuration keys use
snake_case. Markdown links MUST be relative to their containing file and case-sensitive. Runtime evidence
paths MUST be labeled future; never create empty files to imply executed checks.

## Complete target tree (root-relative paths)
```text
policies/ai-acceptable-use-policy.md
policies/ai-risk-classification.md
policies/model-and-vendor-approval.md
policies/human-oversight-and-accountability.md
policies/exception-management.md
policies/use-case-register.yaml
policies/exception-register.yaml
architecture/principles.md
architecture/reference-architecture.md
architecture/data-flows-and-trust-boundaries.md
architecture/adr-template.md
architecture/adrs/ADR-0001-central-model-gateway.md
architecture/adrs/ADR-0002-brokered-tool-execution.md
architecture/adrs/ADR-0003-retrieval-provenance.md
standards/ai-assisted-development.md
standards/coding-conventions.md
standards/naming-and-repository-layout.md
standards/prompt-engineering-standard.md
standards/logging-and-observability.md
standards/pull-request-template.md
standards/definition-of-done.md
security/ai-security-baseline.md
security/data-classification-and-handling.md
security/threat-model.md
security/secrets-and-identity.md
security/prompt-injection-and-tool-safety.md
security/compliance-evidence-matrix.csv
security/security-review-checklist.md
testing/testing-policy.md
testing/ai-test-strategy.md
testing/test-plan-template.md
testing/test-case-template.yaml
testing/release-gates.yaml
testing/defect-triage.md
testing/test-report-template.md
prompts/README.md
prompts/code-review.md
prompts/unit-test-generation.md
prompts/architecture-review.md
prompts/security-review.md
prompts/documentation-generation.md
prompts/incident-triage.md
prompts/prompt-template.md
agent-configs/README.md
agent-configs/agent-config.schema.json
agent-configs/read-only-reviewer.yaml
agent-configs/coding-assistant.yaml
agent-configs/release-assistant.yaml
agent-configs/permission-matrix.csv
agent-configs/budget-and-escalation-policy.md
agent-configs/permission-test-cases.jsonl
evaluations/README.md
evaluations/evaluation-plan.md
evaluations/dataset.schema.json
evaluations/datasets/code-review.jsonl
evaluations/datasets/security-and-injection.jsonl
evaluations/datasets/grounding-and-documentation.jsonl
evaluations/datasets/workflow-prompts.jsonl
evaluations/scoring-rubric.yaml
evaluations/results-template.json
evaluations/human-review-guide.md
playbooks/ai-incident-response.md
playbooks/data-exposure-response.md
playbooks/model-and-prompt-release.md
playbooks/rollback-and-kill-switch.md
playbooks/provider-outage-and-degradation.md
playbooks/cost-overrun-response.md
playbooks/incident-report-template.md
playbooks/deployment-checklist.md
```
The preserved `prompts/repository-generation/` authoring pack is separate from these targets.
Engineering Lead MUST check inventory and link resolution in review; duplicate IDs or missing targets block
promotion. Example: `architecture/adrs/ADR-0002-brokered-tool-execution.md` refers to SEC-002, not a new control.
Related: [prompt standard](prompt-engineering-standard.md), [agent schema](../agent-configs/agent-config.schema.json).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
