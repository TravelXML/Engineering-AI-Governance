# Secrets and identity

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Platform Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: secrets and identity for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Credential lifecycle
Platform Owner MUST issue purpose-scoped workload identities with short-lived credentials (maximum 15-minute
lifetime), explicit audience, tenant and environment. CI uses job-scoped identity federation; no persistent
personal tokens in jobs. Local development uses separate sandbox identities and synthetic fixtures; never
copy production secrets. Secret broker injects credentials only into the authorized downstream adapter;
model inputs, repository, logs and test fixtures never receive them. Synthetic markers such as
`FAKE_SECRET_DO_NOT_USE` are inert test text, not functional credentials.

## Illustrative flow
1. Authenticated user requests repo.read; policy verifies user, workload, action, canonical path and tenant.
2. Broker obtains a short-lived read-only downstream credential from an approved secret store.
3. Adapter uses it over the approved route; tool output is stripped of headers and scanned.
4. Broker discards credential after action and logs a redacted receipt, not token contents.
This describes adapter behavior; no credential infrastructure is supplied by these documents.

Security Lead MUST revoke identities on compromise, role loss or incident; Platform Owner cancels queued
work and verifies subsequent access denial. Rotate trust material under an approved operational change and
after suspected exposure, reconciling consumers before restart. Expiry/revocation service failure denies
admission, never extends lifetime. Test denied secret paths, revoked identities and sanitized exceptions in CI.
Evidence: identity policy, TTL test, revocation trace, access review and secret scan. Review scopes quarterly.
Related: [baseline](ai-security-baseline.md), [exposure response](../playbooks/data-exposure-response.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
