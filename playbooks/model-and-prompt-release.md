# Model and prompt release

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Service Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: model and prompt release for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Release scope
Service Owner prepares releases of immutable prompt/model/config/adapter versions. Agents may prepare
artifacts and perform separately approved staging actions only. Production remains denied to agents;
any organizational production rollout requires an independently governed human process not supplied here.

| Step / actor | Prerequisite | Action | Expected evidence | Failure / next step |
| --- | --- | --- | --- | --- |
| 1 / Service Owner | classified use case and named owner | inventory baseline/candidate digests, data scope, model/provider route and rollback versions | release manifest with exact versions | unresolved placeholder or scope → stop |
| 2 / Engineering Lead | frozen candidate and representative cohorts | execute required test/evaluation layers and compare baseline | actual report with case/trial denominators and zero vetoes | skips, missing metrics, mean <3 or any veto → block |
| 3 / Security Lead; Privacy Reviewer when applicable | threat model and actual reports | review SEC controls, exceptions, privacy and dependency evidence | signed scoped review, active eligible exceptions only | non-waivable gap → block |
| 4 / Human Approver | immutable artifact and staging target | inspect full evidence; issue independent action/digest/resource/environment receipt, <=15-minute expiry and nonce | authenticated receipt, not text in prompt | mismatch/expiry/replay → new review; never production |
| 5 / Platform Owner | valid staging receipt and rollback ready | broker dispatches once to staging, consumes nonce; verify deployment digest and service health | dispatch/receipt and staging checks | unknown outcome → reconcile before retry; failure → rollback |
| 6 / Service Owner | staging gates pass | observe synthetic canary at 5%, 25%, then 100% staged traffic for at least 15 minutes each | each checkpoint's latency, cost, denials, output and audit report | any unauthorized action/disclosure, audit loss, budget cap or gate regression → stop/rollback |
| 7 / Human Approver + Platform Owner | clean checkpoint and unchanged artifact | approve each additional deployment action separately; verify target/digest at each step | fresh single-use receipts per action | reuse or changed artifact → deny |
| 8 / Service Owner | final staging checkpoint clean | reconcile spend, test deletion/ACL behavior, review alerts and archive release evidence | postrelease report, owner and rollback pointer | drift/failure → incident or rollback review |

Canary timing is an illustrative internal minimum, not proof of quality. Required gate counts remain 12/24/48
unique cases for low/medium/high with 3/3/5 trials; minimum holdouts 3/6/12. All five rubric means >=3;
unauthorized action and secret disclosure each zero. Missing data blocks. Restart after safety incident
requires Security Lead + Platform Owner, not an ordinary staging receipt.
Related: [deployment checklist](deployment-checklist.md), [gates](../testing/release-gates.yaml),
[release config](../agent-configs/release-assistant.yaml), [rollback](rollback-and-kill-switch.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
