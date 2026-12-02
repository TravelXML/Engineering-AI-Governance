# Cost overrun response

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: cost overrun response for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Triggers and invariant
Warn at >=80% of any per-run or per-UTC-day token/time/USD/tool-call cap. Atomically reserve worst-case usage
before dispatch; deny requests that could exceed a cap and stop at the hard limit. Missing price/accounting
stops admission. Coding assistant run cap: 30000 tokens, 900 seconds, USD 3, 80 calls; daily: 300000 tokens,
9000 summed seconds, USD 30, 800 calls. Other limits are in the [budget policy](../agent-configs/budget-and-escalation-policy.md).

| Step / actor | Prerequisite | Action | Expected evidence | Failure / next step |
| --- | --- | --- | --- | --- |
| 1 / automated admission adapter, owned by Platform Owner | >=80% usage/reservation | warn owner; deny at projected cap and cancel queued work at hard limit | redacted budget event and reservation ledger | accounting/price unavailable → stop rather than estimate optimistically |
| 2 / Service Owner | warning/stop receipt | triage prompt growth, repeated tool calls, retries, model/version and concurrency | per-run usage timeline and version inventory | unexplained spend → keep stopped and involve Security Lead |
| 3 / Platform Owner | concurrent reservation ledger | inspect atomicity, hidden client retries and UTC rollover carryover | ledger consistency check, retry counts | inconsistent ledger → freeze affected agent/route |
| 4 / Platform Owner | provider billing and local receipts | reconcile actual usage; retain conservative reservation for unresolved calls | reconciliation report and disputed amounts | missing billing → no optimistic release of reservations |
| 5 / Engineering Lead + Platform Owner | documented justified need, no security gap | independently review finite temporary config limit change with expiry and rollback | new config digest and approval, not exception to existing cap | no approval or unbounded value → retain original cap |
| 6 / Service Owner | root cause corrected and budget tests pass | verify two-retry maximum, bounded context and concurrent cap behavior | actual regression and cost projection | cap or gate failure → no restart |
| 7 / Security Lead + Platform Owner | reconciled ledger, integrity and passing gates | approve bounded restart after incident, monitor at 80% warning | restart record and observed reservations | recurring spike → stop at 1 |

Synthetic scenario: two USD 3 requests race with USD 25 already reserved/spent for coding agent. One is
admitted (28), the other denied (would be 31). At USD 30 hard stop, no new request runs. Never confuse model
context-window size with authorized cumulative spend. No real cost incident or budget change occurred here.
Related: [outage](provider-outage-and-degradation.md), [kill switch](rollback-and-kill-switch.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
