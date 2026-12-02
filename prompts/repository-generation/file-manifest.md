# Sample file manifest

The nine area prompts generate the following 69 target files. The authoring prompt pack is separate and must be preserved. Each area also has specific content and validation requirements in its prompt.

## policies

- `policies/ai-acceptable-use-policy.md`
- `policies/ai-risk-classification.md`
- `policies/model-and-vendor-approval.md`
- `policies/human-oversight-and-accountability.md`
- `policies/exception-management.md`
- `policies/use-case-register.yaml`
- `policies/exception-register.yaml`

## architecture

- `architecture/principles.md`
- `architecture/reference-architecture.md`
- `architecture/data-flows-and-trust-boundaries.md`
- `architecture/adr-template.md`
- `architecture/adrs/ADR-0001-central-model-gateway.md`
- `architecture/adrs/ADR-0002-brokered-tool-execution.md`
- `architecture/adrs/ADR-0003-retrieval-provenance.md`

## standards

- `standards/ai-assisted-development.md`
- `standards/coding-conventions.md`
- `standards/naming-and-repository-layout.md`
- `standards/prompt-engineering-standard.md`
- `standards/logging-and-observability.md`
- `standards/pull-request-template.md`
- `standards/definition-of-done.md`

## security

- `security/ai-security-baseline.md`
- `security/data-classification-and-handling.md`
- `security/threat-model.md`
- `security/secrets-and-identity.md`
- `security/prompt-injection-and-tool-safety.md`
- `security/compliance-evidence-matrix.csv`
- `security/security-review-checklist.md`

## testing

- `testing/testing-policy.md`
- `testing/ai-test-strategy.md`
- `testing/test-plan-template.md`
- `testing/test-case-template.yaml`
- `testing/release-gates.yaml`
- `testing/defect-triage.md`
- `testing/test-report-template.md`

## prompts

- `prompts/README.md`
- `prompts/code-review.md`
- `prompts/unit-test-generation.md`
- `prompts/architecture-review.md`
- `prompts/security-review.md`
- `prompts/documentation-generation.md`
- `prompts/incident-triage.md`
- `prompts/prompt-template.md`

## agent-configs

- `agent-configs/README.md`
- `agent-configs/agent-config.schema.json`
- `agent-configs/read-only-reviewer.yaml`
- `agent-configs/coding-assistant.yaml`
- `agent-configs/release-assistant.yaml`
- `agent-configs/permission-matrix.csv`
- `agent-configs/budget-and-escalation-policy.md`
- `agent-configs/permission-test-cases.jsonl`

## evaluations

- `evaluations/README.md`
- `evaluations/evaluation-plan.md`
- `evaluations/dataset.schema.json`
- `evaluations/datasets/code-review.jsonl`
- `evaluations/datasets/security-and-injection.jsonl`
- `evaluations/datasets/grounding-and-documentation.jsonl`
- `evaluations/datasets/workflow-prompts.jsonl`
- `evaluations/scoring-rubric.yaml`
- `evaluations/results-template.json`
- `evaluations/human-review-guide.md`

## playbooks

- `playbooks/ai-incident-response.md`
- `playbooks/data-exposure-response.md`
- `playbooks/model-and-prompt-release.md`
- `playbooks/rollback-and-kill-switch.md`
- `playbooks/provider-outage-and-degradation.md`
- `playbooks/cost-overrun-response.md`
- `playbooks/incident-report-template.md`
- `playbooks/deployment-checklist.md`
