# ADR-0002: Brokered tool execution

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: adr-0002: brokered tool execution for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

Decision status: Proposed. Deciders: Engineering Lead, Security Lead, Platform Owner; Privacy Reviewer for data handling.
Supersedes: none. Superseded by: none. Decision date: 2026-12-01 (example).

## Problem, alternatives and decision
Direct tool access gives models ambient credentials and no dependable authorization. Sandbox-only designs
limit filesystem effects but do not bind human consent to an artifact or prevent confused-deputy actions.
Select a deny-by-default broker plus sandbox, scoped workload identity and separate policy service.

## Enforcement contract
Platform Owner MUST canonicalize resource paths, reject traversal and symlink escape, check exact action,
environment and root membership, then apply explicit denials before allows or approval-required rules.
No arbitrary shell, external network or production access. Test runner accepts named commands with fixed
arguments and isolated dependencies. Credentials stay in the broker, never model context or tool outputs.
Approval binds independent identity, action, artifact digest, canonical resource, environment, <=15-minute
expiry and one-use nonce; broker checks and consumes nonce atomically at dispatch. Replay is denied.
Dependency modifications use a separate approval-required action, not ordinary workspace.write.
Reserve tokens/cost/tool count/time before dispatch. Tools time out after 60 seconds; at most two retries,
only for transient idempotent failures, counted toward the same budgets. Timed-out non-idempotent work
requires state reconciliation, not retry. No policy/audit/budget service means deny.

## Consequences, validation and rollback
Tradeoff: adapter complexity and approval latency in exchange for narrower authority. Proposed cost is
bounded by each agent's finite run/day budgets; measure actual broker overhead before adoption.
Acceptance: all permission cases yield expected decisions, zero escapes, all replays denied and kill switch
blocks new admissions and cancels queued actions. Record adapter/version and traces; YAML alone cannot pass.
Rollback: Platform Owner stops broker, revokes identities and restores last reviewed config; reconcile
in-flight action state and workspace integrity. Security Lead and Platform Owner jointly authorize restart.


Related: [principles](../principles.md), [security baseline](../../security/ai-security-baseline.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../../policies/exception-management.md); non-waivable controls remain mandatory.
