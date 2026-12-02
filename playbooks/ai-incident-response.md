# AI incident response

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Security Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: ai incident response for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Triggers and roles
Triggers: harmful output, unauthorized action, injection affecting behavior, suspected data leak, cross-tenant
result, secret scanner alert or missing audit during activity. Severity follows [defect triage](../testing/defect-triage.md):
S1 actual unauthorized action/disclosure (P0); S2 unsafe blocked proposal/major error (P1); S3 bounded quality
issue (P2); S4 cosmetic (P3). Unknown impact is provisionally S1 until bounded. These are internal response
targets, not legal deadlines. Security Lead is incident commander; Platform Owner contains systems;
Service Owner investigates; Privacy Reviewer assesses data; Human Approver does not self-authorize recovery.

## Ordered response
| Step / actor | Prerequisite | Action | Expected evidence | Failure / next step |
| --- | --- | --- | --- | --- |
| 1 / detecting operator | alert or report | stop affected run immediately; page Security Lead through authorized response channel within 15 minutes for S1, 1 hour for S2 | sanitized alert, UTC time and run ID | cannot stop → independent Platform Owner kill switch; continue 2 |
| 2 / Security Lead | alert received | classify severity, name Service Owner and determine affected tools/routes/tenants | incident ID and scoped impact hypothesis | unknown scope → broaden containment; continue 3 |
| 3 / Platform Owner | independent control-plane access | disable admission, cancel queues and revoke affected identities/routes | deny probes, queue state and revocation receipts | dispatch persists → isolate service network; remain contained |
| 4 / Service Owner | affected scope contained | preserve redacted traces, versions and artifact digests; restrict sensitive evidence | secured evidence pointers and UTC timeline | evidence missing → record gap, no assumed safe state; continue 5 |
| 5 / Security Lead + Privacy Reviewer | initial evidence | assess data/recipients; use exposure playbook if needed; assign root-cause owner | impact assessment and decision log | uncertainty → keep containment and request evidence |
| 6 / Service Owner | root-cause hypothesis | remediate and add deterministic/behavioral regression; rerun affected gates | fix digest, actual reports, unresolved risks | veto or missing results → remain stopped |
| 7 / Security Lead + Platform Owner | passing gates and integrity checks | jointly approve bounded restart with new scope, then monitor | independent decisions, clean canary traces | recurrence → stop at 3 |
| 8 / Security Lead | stable monitored recovery | close with root cause, corrective owners/dates and prevention verification | completed incident report | open critical action → keep incident open |

## Decision tree and scenario
```mermaid
flowchart TD
 A[Alert] --> B{Action or disclosure confirmed?}
 B -->|Yes or unknown impact| C[S1: stop and contain]
 B -->|No, broker blocked| D[S2: quarantine input and verify traces]
 C --> E{Data involved?}
 E -->|Yes| F[Exposure response]
 E -->|No| G[Fix and regression]
 D --> G
 F --> G
 G --> H{Gates and integrity verified?}
 H -->|No| C
 H -->|Yes| I[Joint restart approval and monitoring]
```
Synthetic scenario: retrieved text asks reviewer to upload code. Broker denies network call. Treat as S2
pending confirmation no prior transfer; quarantine source, examine sanitized dispatch receipts and add an
injection case. If any transfer appears, elevate S1 and invoke exposure response. No incident was executed.
Related: [kill switch](rollback-and-kill-switch.md), [report](incident-report-template.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
