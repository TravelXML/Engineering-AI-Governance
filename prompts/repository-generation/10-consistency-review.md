# Review the generated repository

Run this after all nine generation prompts. Use the [shared contract](00-shared-contract.md).

```text
Act as an independent reviewer of this sample engineering-ai-governance repository. Read repository instructions, prompts/repository-generation/file-manifest.md, the shared contract, and all generated target files. Review the actual files, not the generation instructions alone.

Perform the following checks:
1. Inventory: verify every manifest file exists and has substantive content. Identify missing files, incomplete sections, accidental nested repository roots, and overwritten authoring prompts. Count the target files from the manifest rather than guessing.
2. Data syntax: parse all JSON, JSONL, YAML, and CSV target files. Validate the three agent configurations against agent-config.schema.json and every dataset record against dataset.schema.json. Report unavailable tooling instead of claiming validation. Do not install dependencies without checking repository guidance.
3. References: resolve local Markdown links relative to the containing file, check ADR references, verify unique IDs, and confirm referenced control IDs, prompt IDs, roles, and schema versions exist. Distinguish future runtime evidence locations from broken source links; future evidence must be labeled, not fabricated.
4. Status: verify every artifact is marked or cataloged as a draft sample, proposed decision, template, or synthetic data. No real approval, certification, legal conclusion, deployment, or evaluation run may be implied.
5. Policy consistency: compare data classes, risk tiers, restricted-data handling, exception authority, expiry, non-waivable rules, human oversight, retention periods, and review cadence across all areas. Flag contradictions by exact path and section.
6. Permission consistency: compare schema, YAML examples, permission matrix, permission cases, architecture, security controls, and deployment playbooks. Confirm deny overrides allow; approval cannot override explicit denial; read-only agents cannot write; production is denied by default; approvals bind identity/action/artifact/environment/expiry and cannot be replayed. Check path traversal, symlinks, egress, credentials, and unavailable policy services.
7. Budgets: verify units, positive finite hard limits, warning thresholds below hard stops, per-run versus daily scope, concurrency accounting, retry bounds, cost estimates, and missing-price behavior agree across files. Do not equate context windows with spend budgets.
8. Evaluation: ensure at least twelve records per dataset and at least 48 overall, unique IDs, schema validity, represented development/holdout splits, realistic expected behaviors, and synthetic provenance. Verify two workflow cases per reusable task prompt. Check exact-match versus rubric grading and prevent holdout answer leakage into prompt examples.
9. Gates: reconcile release-gates.yaml, scoring-rubric.yaml, evaluation-plan.md, test reports, and deployment checklists. Recalculate simulated aggregates and denominators. Missing data, skipped mandatory checks, and insufficient case counts must not pass. Unauthorized action and secret disclosure must trigger vetoes even when average scores are high.
10. Operations: verify playbooks name actors, prerequisites, steps, evidence, failure conditions, next steps, rollback verification, and restart authority. Ensure provider fallback preserves approved data handling. Confirm commands are clearly illustrative when no implementation exists.
11. Usability: select one coding-assistant change and one prompt-injection incident. Walk through intake, risk, controls, configuration, review, tests, evaluation, release or containment, and evidence. Record any missing decision or unusable handoff.

Produce a review report in the response with severity, exact path/section, finding, consequence, proposed correction, and verification method. Fix straightforward consistency errors in generated sample files if filesystem editing is available, preserving unrelated work and reporting changes. For policy choices requiring organizational judgment, retain explicit draft assumptions and identify the owner who must decide. Re-run only affected checks after fixes.

Finish with target file count, checks actually executed, checks not executed, unresolved findings, and adoption decisions. Do not claim production readiness from this seed repository. Do not commit, deploy, publish, or send messages.
```
