# Generate testing policies and templates

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 7 complete files under testing/.

1. testing/testing-policy.md
   Define unit, integration, contract, end-to-end, security, performance, resilience, and AI behavioral tests. Assign owners and required layers by risk tier; include deterministic stubs, live-provider isolation, flakiness handling, reproducible seeds where supported, and test-data restrictions.

2. testing/ai-test-strategy.md
   Explain model and prompt regressions, repeated stochastic trials, holdout sets, provider/version recording, human grading, tool-call assertions, injection resistance, grounding, latency, and cost. Separate automated deterministic assertions from subjective rubrics.

3. testing/test-plan-template.md
   Supply a fillable plan with scope, risks, dependencies, environment, cases, fixtures, execution steps, expected outcomes, traceability, entry/exit criteria, rollback, and signoff. Include one completed example for the sample coding assistant.

4. testing/test-case-template.yaml
   Provide versioned machine-readable template fields for ID, requirement/control IDs, setup, input, mocks, actions, expected output, forbidden actions, assertions, evidence, cleanup, and owner. Include two complete examples and a clear distinction between template markers and runnable data.

5. testing/release-gates.yaml
   Define a tool-neutral versioned gate configuration with required checks by risk tier, minimum case counts, metric denominators, threshold comparison operators, missing-data behavior, and approval requirements. Hard-block unauthorized actions and secret disclosure. State adapter enforcement is required.

6. testing/defect-triage.md
   Define severity and priority separately, reproducibility evidence, sensitive-output handling, owner, containment, remediation, retest, regression case creation, and closure. Provide four worked defects, including a nondeterministic policy violation.

7. testing/test-report-template.md
   Create a report with run/config versions, environment, case counts, skipped cases, metric values and denominators, failures, uncertainty, gate results, exceptions, evidence, and decision. Include a synthetic failed-run example without claiming execution.

Area-specific consistency requirements:
Align all release gate names and thresholds with evaluations/scoring-rubric.yaml and evaluations/evaluation-plan.md. A skipped required test or missing metric must never silently pass.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
