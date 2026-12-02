# Data classification and handling

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Privacy Reviewer.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: data classification and handling for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Classification and action matrix
Service Owner classifies before collection; Privacy Reviewer resolves uncertain/mixed/derived cases.
Default to the highest contributing class. Redaction alone does not downgrade a class.

| Class / examples | Provider processing | Retrieval / storage | Logging / deletion |
| --- | --- | --- | --- |
| public: published docs, synthetic examples | approved pinned route | authorized public sources | metadata only; same retention rules |
| internal: source code, engineering notes | approved route/use case, minimal redacted context | scoped repo or tenant ACL | no raw code/prompts in logs |
| confidential: private design, customer-linked records | high-risk reviewed data/use-case route; Privacy Reviewer required | user ACL + tenant checks, encrypted source store | no raw payload logging; restricted evidence access |
| restricted: credentials, highly sensitive secrets | denied | do not ingest into AI indexes or agent workspaces | redact locally; exposure incident if transmitted |

| Action | public | internal | confidential | restricted |
| --- | --- | --- | --- | --- |
| Model inference | conditional approved route | conditional approved route | high-risk reviewed route | deny |
| Agent workspace | allow scoped | allow scoped | deny in supplied configs | deny |
| ACL retrieval | allow | conditional ACL | conditional ACL + high-risk review | deny |
| Raw payload logs | deny | deny | deny | deny |
| Sanitized incident evidence | scoped | scoped | Privacy Reviewer approval | only secured responder evidence outside model |

## Lifecycle requirements
Platform Owner MUST encrypt approved persistent stores and restrict identities by purpose; approved storage
contexts are source stores, short-lived authorized caches and redacted evidence stores, never unreviewed
personal drives. Raw model prompts/responses are in-memory only (zero persistent retention). Retrieval caches
expire <=24 hours; revocation/deletion denies use immediately, physical removal completes <=24 hours.
Operational metadata retains 30 days; approval/release/incident evidence 90 days. Incident preservation needs
Security Lead + Privacy Reviewer, recorded scope/expiry and 7-day reviews. Source documents follow their
source-system retention; ingestion must not extend it. Unknown deletion/ACL state blocks access.

Worked decision: a public snippet plus confidential customer architecture yields confidential output and
requires high-risk review; replacing names with aliases does not make it public. Mixed credentials are
restricted: block the request and remove them locally before a newly classified submission.
Related: [flows](../architecture/data-flows-and-trust-boundaries.md), [exposure](../playbooks/data-exposure-response.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
