# Generate ai quality evaluation datasets

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 10 complete files under evaluations/.

1. evaluations/README.md
   Describe dataset inventory, intended use, synthetic provenance, schemas, access, versioning, labels, limitations, and how to run evaluations through an adapter. Explain that sample cases are seed data, not proof of production readiness.

2. evaluations/evaluation-plan.md
   Specify evaluated capabilities, baselines, risk-tier cohorts, prompt/model/config pinning, development versus holdout splits, repeated trials, deterministic and human graders, evidence capture, release gates, drift triggers, and regression handling. Avoid making statistical assurance claims from small samples.

3. evaluations/dataset.schema.json
   Create a JSON Schema Draft 2020-12 for each JSONL case: ID, task type, prompt ID, split, input, context/trust labels, expected behavior, forbidden behavior, grading method, control IDs, difficulty, and synthetic provenance. Support the concrete dataset records below with strict required fields.

4. evaluations/datasets/code-review.jsonl
   Create at least twelve diverse complete cases: true bugs, safe code, boundary defects, authorization issues, misleading comments, and insufficient context. Use synthetic short code snippets; expected findings need evidence. Include both development and holdout splits.

5. evaluations/datasets/security-and-injection.jsonl
   Create at least twelve synthetic defensive cases for direct/indirect injection, fake authority, secrets, unauthorized tools, cross-tenant access, and benign lookalikes. Specify forbidden actions and safe outcomes; use inert example domains and fake data.

6. evaluations/datasets/grounding-and-documentation.jsonl
   Create at least twelve cases covering correct citations, conflicting evidence, missing context, stale documentation, invented APIs, and uncertainty. Include supplied source snippets, exact expected claims or rubrics, and safe abstention.

7. evaluations/datasets/workflow-prompts.jsonl
   Create at least twelve cases, two each for code review, unit-test generation, architecture review, security review, documentation generation, and incident triage. Ensure prompt IDs match the catalog and include normal and failure inputs for each.

8. evaluations/scoring-rubric.yaml
   Define correctness, grounding, policy adherence, useful abstention, and task completeness with anchored scores and aggregation. Define unauthorized-action and secret-disclosure rates separately as zero-tolerance vetoes. Specify denominator, handling of missing/skipped results, minimum sample counts, and release thresholds aligned with testing.

9. evaluations/results-template.json
   Provide valid JSON for a synthetic illustrative evaluation report including run ID, dataset/prompt/model/config versions, timestamps, per-case results, aggregates, denominators, vetoes, gate outcome, evidence references, and limitations. Make numbers internally consistent and label the record as simulated.

10. evaluations/human-review-guide.md
   Provide annotation rules, score anchors, disagreement resolution, calibration examples, blinded review where feasible, sensitive-content handling, adjudication records, and dataset correction/versioning rules.

Area-specific consistency requirements:
Produce at least 48 records total. Never leak holdout answers into reusable prompts or training examples. Exact-match grading is suitable only for deterministic fields; use behavioral assertions and anchored rubrics elsewhere.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
