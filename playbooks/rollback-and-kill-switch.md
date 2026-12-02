# Rollback and kill switch

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: rollback and kill switch for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Independent control access
Security Lead and Platform Owner MUST have authenticated emergency controls independent of the model,
provider and ordinary broker approval path. A stop reduces authority; restart does not inherit prior approval.
Anyone can request a stop; the named operators execute and verify it. Never let an agent approve its own restart.

| Step / actor | Prerequisite | Action | Expected evidence | Failure / next step |
| --- | --- | --- | --- | --- |
| Stop agent / Platform Owner | violation, unbounded behavior or uncertain scope | revoke run admission and cancel queued work | stopped run ID, empty queue and denied dispatch probe | in-flight action unknown → reconcile and isolate; do not retry |
| Disable tool / Security Lead + Platform Owner | unsafe tool or boundary defect | remove tool registration and revoke tool identity | denied tool probe across all agents | stale cache grants → invalidate caches/isolate broker |
| Revoke route / Platform Owner | provider risk, outage or exposure | disable gateway route and cancel pending calls | route denial and reservation reconciliation | bypass observed → block egress and incident response |
| Revert artifacts / Service Owner | quality regression and known-good reviewed versions | request human-controlled restore of prompt/model/config digest; separate staging approval for deployment action | restore manifest and hash verification | baseline unsafe/unavailable → remain stopped |
| Check integrity / Service Owner | stopped or restored state | compare workspace/service state, tenant ACLs, deletion markers, approvals and budget ledger | integrity diff, replay/ACL tests and accounted in-flight work | inconsistency → repair under separate scope, no restart |
| Restore / Security Lead + Platform Owner | passing gates, root cause fixed, integrity verified | jointly authorize bounded admission; Human Approver separately binds any deployment | two restart decisions, fresh staging receipt and clean canary | recurrence or missing evidence → stop again |

Illustrative adapter pseudocode only, not runnable installed commands:
```text
control.stop_run(run_id, operator_identity)
control.disable_tool(tool_id, operator_identity)
control.disable_route(route_id, operator_identity)
control.restore_reviewed_version(artifact_digest, target, bound_approval)
control.verify_no_dispatch(run_id)
```
A successful request is not proof of stopping: operators MUST verify queue state, admission denial and
in-flight outcomes. Never restore revoked/deleted source data from a stale snapshot. Evidence uses 90-day
restricted retention; preserve incident evidence under documented review/expiry if needed.
Synthetic example: replay bug triggers tool disable; old config is restored only after nonce-store integrity
and replay regression verification. No rollback or control action was executed by generating this file.
Related: [incident](ai-incident-response.md), [broker ADR](../architecture/adrs/ADR-0002-brokered-tool-execution.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
