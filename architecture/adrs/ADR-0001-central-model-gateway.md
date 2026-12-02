# ADR-0001: Central model gateway

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: adr-0001: central model gateway for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

Decision status: Proposed. Deciders: Engineering Lead, Security Lead, Platform Owner; Privacy Reviewer for data handling.
Supersedes: none. Superseded by: none. Decision date: 2026-12-01 (example).

## Problem, drivers and alternatives
Teams need a single enforceable provider boundary for coding and retrieval. Direct provider access offers
low integration cost but cannot centrally enforce quota/redaction. Per-team gateways isolate failures but
duplicate policy and risk drift. A central gateway adds availability dependency and operations cost but
provides one audited, pinned routing boundary. Select the central gateway for this sample.

## Decision and consequences
Platform Owner MUST route all inference through authenticated gateway workloads; network policy denies
provider bypass. Before each call it validates use-case/data approval, exact model version, redaction,
price, reserved quota and audit health. It rejects restricted data, unknown routes or unavailable policy.
Per-team quotas isolate noisy neighbors; redundant instances share an atomic budget store and fail closed
on inconsistent reservations. No silent model upgrades or fallback providers. Central outage reduces
availability; public static help remains available without model activity.
Migration: inventory direct callers, test gateway adapter in staging, deny direct egress, then enable only
reviewed routes. The unresolved provider/model/region/price placeholders must be filled before any enablement.
Cost: reserve worst-case input + max output tokens at verified prices; proposed trial cap USD 20/7 days.

## Validation and rollback
Acceptance: 100% of bypass probes denied; all version changes rejected without approval; concurrent
reservations never exceed configured daily limit; secrets blocked; audit outage admits zero calls.
Evidence destination is a future runtime gateway report referenced by the release record, not supplied here.
On routing failure Platform Owner disables route admission and restores previous reviewed gateway config;
verify deny tests and quota state before Security Lead/Platform Owner jointly restart.


Related: [principles](../principles.md), [security baseline](../../security/ai-security-baseline.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../../policies/exception-management.md); non-waivable controls remain mandatory.
