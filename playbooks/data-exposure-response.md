# Data exposure response

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Privacy Reviewer.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: data exposure response for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Trigger and scope
Any suspected secret, restricted data, unauthorized tenant data or confidential payload sent to an unintended
recipient triggers containment. Security Lead leads; Privacy Reviewer coordinates designated legal review
for jurisdiction, notification duties and timelines. This sample sets no legal notification deadline.

| Step / actor | Prerequisite | Action | Expected evidence | Failure / next step |
| --- | --- | --- | --- | --- |
| 1 / Platform Owner | exposure alert or credible suspicion | stop affected agent/route, revoke tokens and block further access | stop/revocation receipts and denied access probes | persistent transfer → isolate service and invoke kill switch |
| 2 / Security Lead | stopped admission | isolate evidence in responder-only store; do not paste raw payloads into tickets/model prompts | access-controlled evidence pointer and preservation scope/expiry | missing evidence → record gap, keep contained |
| 3 / Service Owner | redacted traces and source inventory | trace highest class, tenants, payload categories, recipients and time range | impact ledger with known/unknown fields | unknown recipients → widen investigation, no claim of no exposure |
| 4 / Privacy Reviewer | preliminary impact ledger | involve designated legal reviewer to determine obligations and communications; approve necessary sensitive evidence access | reviewed determination and accountable owner | unresolved determination → escalate to organizational authority |
| 5 / Platform Owner | Security Lead approved provider coordination scope | authorized human contacts provider support with minimal incident identifiers and requests containment/deletion confirmation | ticket reference, provider response and stated limitations | unverifiable deletion → retain residual risk and route suspension |
| 6 / Service Owner | affected stores/caches known | revoke retrieval eligibility immediately and verify physical removal within 24 hours; reconcile source/index/cache copies | tombstones, deletion receipts and denied retrieval tests | any stale result → keep route/index disabled |
| 7 / Security Lead + Privacy Reviewer | bounded impact and remediation evidence | review residual exposure, rotate affected trust material and require regression gates | impact decision, rotation and test reports | unresolved non-waivable issue → no recovery |
| 8 / Security Lead + Platform Owner | gates pass and integrity verified | authorize bounded recovery and monitor; close only with corrective owners/dates | independent restart decisions and incident report | recurrence → return to 1 |

Normal raw payload retention is zero; responders may preserve necessary evidence only with scoped Security
Lead/Privacy Reviewer approval and expiry, reviewed every 7 days. Provider guarantees must be verified, not
invented. Synthetic example: a fake secret marker is detected before dispatch; verify no send receipt and
record blocked attempt. An actual send receipt changes the impact decision and requires recipient tracing.
Related: [handling](../security/data-classification-and-handling.md), [identity](../security/secrets-and-identity.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
