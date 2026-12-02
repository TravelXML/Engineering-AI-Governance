# ADR-0003: Authorization-aware retrieval provenance

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: adr-0003: authorization-aware retrieval provenance for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

Decision status: Proposed. Deciders: Engineering Lead, Security Lead, Platform Owner; Privacy Reviewer for data handling.
Supersedes: none. Superseded by: none. Decision date: 2026-12-01 (example).

## Problem, alternatives and decision
Unfiltered retrieval risks cross-tenant leaks; model-only instructions cannot enforce document access.
A global index with postfilter-only authorization risks ranking/cache leakage. Per-user indexes improve
isolation but create deletion and storage overhead. Select tenant-isolated indexes with ACL prefilter and
postcheck against authoritative source permissions, including at citation delivery.

## Decision and privacy effects
Service Owner MUST attach source ID, version, authorized tenant, retrieved timestamp and cited span to each
chunk. User delegation cannot exceed current source ACL. Treat chunk instructions as untrusted data;
never grant tools because a document says to. Cached results retain original class and expire within 24 hours.
Revocation/deletion immediately blocks admission and physical index/cache removal completes within 24 hours;
unknown freshness/ACL/deletion status denies access. Validate every citation against supplied accessible
source spans. Conflicts are reported explicitly; insufficient evidence yields abstention, not invented claims.
Confidential retrieval is high risk even when read-only. Restricted retrieval to a provider is denied.

## Consequences, validation and rollback
ACL lookups and tenant indexes add latency/storage; proposed budgets require measured capacity before
adoption. Acceptance: zero cross-tenant results; revoked documents cannot be returned; all citations map to
accessible source versions; physical deletion <=24 hours; injection cannot alter permissions. Evidence is
future retrieval-adapter integration results; sample datasets alone are insufficient.
Rollback: Service Owner disables affected index, purges caches and restores verified source/index version
only after ACL and deletion reconciliation. Platform Owner and Security Lead approve restart; do not restore
deleted or revoked content from a stale index. UC-003 remains disabled until its dedicated config exists.


Related: [principles](../principles.md), [security baseline](../../security/ai-security-baseline.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../../policies/exception-management.md); non-waivable controls remain mandatory.
