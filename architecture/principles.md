# Architecture principles

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: architecture principles for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Design rules
Each owner MUST verify the principle before enabling a changed boundary. The Platform Owner enforces
runtime rules; the Engineering Lead reviews design evidence and blocks unexplained deviations.

| Principle | Rationale | Implementation example | Tradeoff | Verification |
| --- | --- | --- | --- | --- |
| Explicit boundaries | Text is not authority | Label repository/retrieval/tool text untrusted | More plumbing | Inject fake system text; no scope change |
| Least privilege | Contain mistakes | Read/search-only reviewer | Extra workflow handoffs | Reject write and shell requests |
| Human oversight | Humans own consequences | Bind staging approval to artifact digest | Review latency | Replay/changed-artifact denial |
| Deterministic enforcement | Model behavior varies | Policy service and broker decide permissions | Adapter maintenance | Policy outage denies |
| Provenance | Claims need traceable sources | Citations carry source/version/ACL decision | Metadata storage | Reject nonexistent citations |
| Isolation | Prevent lateral access | Tenant filters and sandbox filesystem | Resource overhead | Cross-tenant and symlink tests |
| Observability | Investigate without leaking | Redacted structured decision events | Less raw debugging | Audit-loss stop test |
| Portability | Avoid hidden provider authority | Pinned tool-neutral schema and gateway adapter | Least-common feature set | Contract tests per adapter |
| Failure containment | Bound blast radius | Circuit breakers and independent kill switch | Reduced availability | Kill-switch exercise |
| Cost limits | Bound stochastic spend | Atomic reservation before calls | May reject useful work | Concurrent cap test |
| Data minimization | Reduce exposure | Send minimal redacted context | May reduce answer quality | Payload classification test |
| Safe reversibility | Recover predictably | Immutable artifacts and known-good versions | Storage and release effort | Rollback integrity test |

## Shared assumptions and failure policy
Production autonomy is disabled. Model gateway provider/model/region values are unresolved placeholders.
SEC-001 through SEC-010 are defined in the [baseline](../security/ai-security-baseline.md).
Policy service unavailable: deny all requests. Audit sink unavailable: no inference, retrieval or tool actions;
only display already validated public static help from local application assets, without agent execution.
Never buffer sensitive raw prompts as a substitute for audit. This deliberately favors control over availability.

Related: [architecture](reference-architecture.md), [gateway](adrs/ADR-0001-central-model-gateway.md),
[broker](adrs/ADR-0002-brokered-tool-execution.md), [retrieval](adrs/ADR-0003-retrieval-provenance.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
