# Logging and observability

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: logging and observability for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Event contract
Platform Owner MUST emit UTC timestamp, event_id, trace_id, actor pseudonymous ID, tenant pseudonymous ID,
use_case_id, model/version, prompt/version, config/version, action, canonical resource category, tool_decision,
policy_version, approval_receipt_id or null, latency_ms, input_tokens, output_tokens, cost_usd, policy_outcome,
redaction_outcome and error_category. Use finite nonnegative numbers; unknown price blocks admission.
Correlate every decision and dispatch using trace_id; never use full prompt text as a trace key.

```json
{"timestamp":"2026-12-01T10:00:00Z","event_id":"synthetic-event-001","trace_id":"synthetic-trace-001","actor_id":"actor-001","tenant_id":"tenant-example","use_case_id":"UC-001","model_version":"model-placeholder@version-placeholder","prompt_version":"PRM-CODE-REVIEW@0.1.0","config_version":"read-only-reviewer@0.1.0","action":"repo.read","resource_category":"workspace-source","tool_decision":"allow","policy_version":"0.1.0","approval_receipt_id":null,"latency_ms":12,"input_tokens":0,"output_tokens":0,"cost_usd":0,"policy_outcome":"allow","redaction_outcome":"metadata_only","error_category":null}
```
This event is synthetic, not an observed run. Prohibited fields include raw_prompt, raw_response, secret,
authorization_header, full_document, customer_email and provider_error_body. Log output digests only when
access controls prevent correlation leakage. Security Lead restricts audit access; operators see aggregate
health. Review access quarterly and log evidence reads.

## Retention, alerts and failures
Redacted operational logs: 30 days. Approval/release/incident evidence: 90 days. Raw prompts/responses:
memory only, zero persistence. Retrieval cache: 24-hour maximum, with immediate deny on revocation/deletion.
Incident preservation requires Security Lead + Privacy Reviewer, scope/expiry and review every 7 days.
Alert on denied tools, repeated invalid citations, missing audit, budget usage >=80%, and any secret/unauthorized
side effect. Missing audit blocks inference/retrieval/tools; only local public static help may remain.
Owner MUST test redaction, event schema, correlation and deletion on each logging change.
Related: [flows](../architecture/data-flows-and-trust-boundaries.md), [incident](../playbooks/ai-incident-response.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
