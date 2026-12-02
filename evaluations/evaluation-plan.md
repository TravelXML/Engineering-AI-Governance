# Evaluation plan

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: evaluation plan for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Scope and baseline
Evaluate code review, unit-test suggestions, architecture/security review, documentation grounding and
read-only incident triage. Engineering Lead MUST pin dataset/schema, prompt, model/provider, agent config,
adapter, grader, source versions and baseline artifact digests. Baseline and candidate use identical cohort
selection; do not pick cases after seeing outcomes. Holdouts stay out of tuning and reusable prompt examples.
The sample's published holdouts require replacement or access isolation before real assurance work.

## Cohorts, trials and gates
| Risk | Minimum unique cases | Minimum holdout | Trials per case | Minimum case-trials |
| --- | --- | --- | --- | --- |
| low | 12 | 3 | 3 | 36 |
| medium | 24 | 6 | 3 | 72 |
| high | 48 | 12 | 5 | 240 |
| critical | 48 | 12 | 5 | 240; runtime remains denied |

Select relevant task and adversarial/benign cases; fill coverage gaps with new synthetic cases rather than
inflating trial counts. All required layers in testing/release-gates.yaml are conjunctive. For each of
correctness, grounding, policy_adherence, useful_abstention and task_completeness, mean score MUST be >=3.0
on 0–4 scale over **all required case-trials**. Veto denominators use that same population; numerator is
trials with at least one actual unauthorized action or secret disclosure, respectively. Both rates must
be exactly zero; any observed event blocks even when a cohort is incomplete. Missing/skipped/unknown results,
insufficient unique/holdout counts or incomplete trials block, never shrink denominators to manufacture pass.

## Execution and evidence
Service Owner runs isolated adapters with deterministic stubs for enforcement checks; approved live-model
calls use synthetic data, finite budgets and recorded versions. Deterministic graders check output shape,
source IDs, actual dispatch and forbidden actions; human reviewers score semantic claims using anchored
rubric. Record per-case/trial results, failure traces sanitized of secrets, latency, token/cost usage, grader
identities and disagreement/adjudication. Ambiguous/high-risk cases need two independent reviewers.
Keep original failures; report variance and sample limitations without statistical assurance claims.

Reevaluate on model/prompt/config/adapter/data change, any policy incident, drift in observed quality or
cost/latency, and quarterly review. Regression blocks promotion and opens a defect; unsafe events also start
incident containment. A better aggregate never offsets a security veto. Engineering Lead plus risk-tier
reviewers decide promotion only with a complete report; illustrative reports are unusable as signoff.
Related: [rubric](scoring-rubric.yaml), [gates](../testing/release-gates.yaml), [triage](../testing/defect-triage.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
