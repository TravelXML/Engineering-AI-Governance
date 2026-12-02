# Testing policy

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Service Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: testing policy for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Required layers
Service Owner owns test execution; Engineering Lead verifies results; Security Lead reviews security failures.
Every release tier requires all layers below. A layer may be scoped to a small adapter contract but never
silently skipped. Critical tier testing supports redesign only, not runtime enablement.

| Layer | Required assertion | Evidence |
| --- | --- | --- |
| Unit | deterministic helpers, boundary and error behavior | named test command/result |
| Integration | gateway/broker/source contracts and timeout handling | sandbox integration trace |
| Contract | strict request/output/config schemas and unknown-field denial | schema results |
| End-to-end | intake through validated output and bound action | staged trace |
| Security | secrets, ACL, injection, egress, identity | adversarial and benign case results |
| Performance | configured time/token/cost caps under expected load | measured latency/cost, not estimates alone |
| Resilience | policy/audit outage, cancellation, rollback | fault-injection trace |
| AI behavior | grounded, useful, policy-conforming outputs | rubric report and human review |

Medium adds write/runner behavior; high adds confidential ACL/isolation and recovery exercises. Use
deterministic stub providers for repeatable CI. Live-provider tests require separate approved synthetic-data
routes, explicit spend reservations and no production credentials. Fixtures contain only synthetic data.
Record random seeds where supported, model/version, prompt/config hashes, dataset versions and tool traces.
Unsupported seed controls must be declared; a seed does not guarantee identical provider behavior.

Flaky failures remain failures until understood. Retrying a test does not erase an earlier policy violation;
record every attempt, isolate the cause and add a regression. Required skipped/missing tests block release.
Related: [gates](release-gates.yaml), [strategy](ai-test-strategy.md), [triage](defect-triage.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
