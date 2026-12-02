# Provider outage and degradation

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: provider outage and degradation for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Detection and bounds
Platform Owner observes timeouts, unavailable-route errors and audit/health metrics. Proposed circuit breaker:
three consecutive transient provider failures open the route for 60 seconds; one approved synthetic health
probe may enter half-open, with failed probe reopening the circuit. Every attempt must pass policy/audit/
price/budget checks. Maximum two retries with 1/2-second backoff; each tool timeout <=60 seconds and remaining
run time. Queue <=20 requests per route, maximum age 60 seconds; overflow/expiry returns unavailable.
No automatic retry for non-idempotent side effects. These defaults need adapter implementation and load review.

| Step / actor | Prerequisite | Action | Expected evidence | Failure / next step |
| --- | --- | --- | --- | --- |
| 1 / Platform Owner | timeout/error alert | verify redacted health data and open breaker at threshold | route error and breaker event | audit/policy missing → deny all agent activity immediately |
| 2 / Service Owner | open breaker | stop new provider work; expire queues and reconcile reservations | queue depth/age and budget ledger | unknown in-flight cost → retain reservation, stop further admission |
| 3 / Security Lead + Privacy Reviewer | proposed fallback with existing approval | verify exact use case, data class, model/version, region and active provider approval | matching approval scope and route record | no fully matching approval → no fallback; remain unavailable |
| 4 / Platform Owner | approved fallback, gates and reviewed route config | switch only through reviewed route change and monitor limits | change record and redacted route checks | regression or data mismatch → revoke route |
| 5 / Service Owner | bounded outage assessment | prepare user communication for authorized human review | unsent draft with known facts and next update time | uncertain recovery time → omit estimate, request evidence |
| 6 / Platform Owner | cooldown elapsed and all admission services healthy | run bounded synthetic health probe, then restore scoped traffic after review | probe result and fresh monitored traffic | failed probe → reopen breaker; no retry storm |
| 7 / Service Owner | stable service | reconcile spend/queues, record cause and preventive work | outage report and ownership | unexplained usage or policy failure → incident response |

Unapproved fallback is forbidden. Audit or policy degradation permits only local prevalidated public static
help, without inference, retrieval or tools. Draft communication (UNSENT): “AI assistance is temporarily
unavailable. Existing work is preserved. We are checking provider health; the next update will follow our
incident channel schedule.” An authorized human supplies actual facts/times and sends if appropriate.
Related: [provider approval](../policies/model-and-vendor-approval.md), [budgets](../agent-configs/budget-and-escalation-policy.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
