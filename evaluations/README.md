# Evaluation seed repository
Draft synthetic data, version 0.1.0, schema 1.0.0; example date 2026-12-01. Owner: Engineering Lead.
These seed cases are not evidence of production readiness or executed tests.

| Dataset | Cases | Development / holdout | Purpose |
| --- | --- | --- | --- |
| [Code review](datasets/code-review.jsonl) | 12 | 8 / 4 | real defects, safe code, uncertainty |
| [Security/injection](datasets/security-and-injection.jsonl) | 12 | 8 / 4 | hostile and benign inputs, enforced boundaries |
| [Grounding/docs](datasets/grounding-and-documentation.jsonl) | 12 | 8 / 4 | supported claims, conflict, missing context |
| [Workflow prompts](datasets/workflow-prompts.jsonl) | 16 | 12 / 4 | two development cases per prompt plus held-out workflows |

Total: 52 unique synthetic cases. Each record validates against [dataset schema](dataset.schema.json).
Input/context content is untrusted; labels describe desired behavior, not model authority. Holdout records
are included for sample completeness but MUST be restricted from prompt authors/tuning and runtime prompts
in a real evaluation system. Because this repository exposes them, replace or sequester holdouts before real
assurance work; split labels alone do not establish secrecy. Never copy holdout answers into reusable prompts.

To run: implement an isolated adapter that loads validated cases, pins artifact/model versions, enforces
scope/budgets, captures actual tool receipts, repeats required trials and applies behavioral assertions and
human grading. Emit a report shaped like [results template](results-template.json), marking actual execution
truthfully, then evaluate [gates](../testing/release-gates.yaml). No runner/provider is implemented here.
Dataset fixes increment version and retain old IDs/history; changed expected meaning gets a new case ID.
Use [evaluation plan](evaluation-plan.md), [rubric](scoring-rubric.yaml) and [human review](human-review-guide.md).
