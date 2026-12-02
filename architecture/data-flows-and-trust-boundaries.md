# Data flows and trust boundaries

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: data flows and trust boundaries for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Transfer map
All content remains untrusted for instruction purposes. The Service Owner records source, class, tenant,
retention category and policy decision for each flow; Platform Owner blocks missing validation.

| Source → destination | Identity | Class | Allowed transfer | Validation | Evidence |
| --- | --- | --- | --- | --- | --- |
| User → ingress | user + tenant | public/internal/confidential | classified minimum request | size/type and class check | redacted request ID |
| Ingress → redactor | service | same as input | in-memory processing | secret scanner; uncertain class denies | redaction outcome |
| Repository → orchestrator | scoped workload | public/internal | allowlisted files | canonical path + secret exclusions | file digest |
| Document store → retrieval | delegated user | internal/confidential | ACL + same tenant only | prefilter and postcheck ACL/version | source ID and ACL decision |
| Retrieval → gateway | scoped workload | highest source class | approved route only | provenance and minimal context | route/class decision |
| Gateway → provider | gateway identity | approved public/internal/confidential | pinned model + approved region | live approval and quota | model/version and cost event |
| Model → broker | no authority from model | inherited class | validated proposal only | schema, policy, approval | allow/deny decision |
| Validator → user | original user | highest contributing class | authorized supported output | citations, ACL, secret scan | output digest, not payload |
| Services → logs | workload identity | internal metadata | redacted metadata only | prohibited-field filter | audit receipt |
| Runtime store → deletion worker | retention identity | inherited class | timed deletion | tombstone + index/cache removal | deletion receipt |

## Retention and deletion defaults
Raw prompts/responses: memory only, zero persistent retention. Authorized source documents remain under
source-system retention, not copied indefinitely. Retrieval caches expire after 24 hours maximum; deletion
or ACL revocation invalidates them immediately at admission and propagates physical removal within 24 hours.
Until removal completes, deny the affected source. Redacted operational logs retain 30 days; approval,
release and incident evidence retain 90 days in restricted-access stores, then delete. Incident preservation
requires Security Lead and Privacy Reviewer documented scope, expiry and access; review every 7 days.
These are proposed internal defaults, not legal retention conclusions.

## Failure and derived data
Mixed/derived data inherits the highest input classification until Privacy Reviewer explicitly reclassifies
with evidence. Restricted data never crosses the provider boundary. Unavailable deletion/ACL status denies
retrieval. Lost audit denies new inference/tools/retrieval; static public help remains available locally.
The Platform Owner MUST exercise deletion, revoked ACL, cross-tenant and log-redaction tests before release.
Related: [handling](../security/data-classification-and-handling.md), [logging](../standards/logging-and-observability.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
