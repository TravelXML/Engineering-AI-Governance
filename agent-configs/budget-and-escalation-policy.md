# Budget and escalation policy

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: budget and escalation policy for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Limits and units
| Agent | Per-run tokens / seconds / USD / tool calls | Per-UTC-day tokens / summed seconds / USD / tool calls |
| --- | --- | --- |
| read-only-reviewer | 12000 / 300 / 1 / 30 | 120000 / 3000 / 10 / 300 |
| coding-assistant | 30000 / 900 / 3 / 80 | 300000 / 9000 / 30 / 800 |
| release-assistant | 20000 / 600 / 2 / 50 | 200000 / 6000 / 20 / 500 |

Platform Owner MUST reserve worst-case input/output tokens, cost, time and tool calls atomically before
admission across concurrent work, keyed by agent and UTC day. Model context limits are independent of spend
limits. Missing price, accounting, policy or audit data stops admission. Provider route remains disabled
until verified prices and real approvals exist. A call that could exceed any cap is denied before dispatch;
at the hard limit, stop/cancel queued work and reconcile in-flight calls. Never rely only on post-call billing.
Warnings begin at >=80% of any run/day cap; owner inspects remaining reservations without raising limits.

## Retry and reconciliation
Maximum two retries after initial attempt, only transient idempotent errors, with 1-second then 2-second
backoff. Every attempt consumes shared budgets; each tool timeout <=60 seconds and <=remaining run time.
Reserve before every retry; no nested hidden retries. Non-idempotent timeout requires state reconciliation.
Keep reservations until final usage is known; reconcile provider billing daily and after incidents. Unknown
usage retains conservative reservations and blocks further admission if safety cannot be established.
At UTC rollover carry unresolved reservations into the applicable accounting ledger; do not erase exposure.

## Escalation and worked concurrency example
Two coding runs each request USD 3 with USD 25 already spent/reserved that day. Atomic admission permits the
first (28 total) and denies the second (31 would exceed 30). Emit redacted warning and denial receipts.
Service Owner investigates unnecessary retries, oversized prompts or abuse. A limit change requires a new
finite config, cost estimate and independent Engineering Lead + Platform Owner approval before execution;
it never retroactively authorizes an overrun or bypasses security gates. Record rationale, expiry and rollback.
Related: [cost response](../playbooks/cost-overrun-response.md), [schema](agent-config.schema.json).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
