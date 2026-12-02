# AI acceptable use

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: ai acceptable use for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Decision policy
The Service Owner MUST register each use before intake. The Security Lead resolves uncertain classification;
until resolved, treat data as restricted and do not submit it to a provider. The Human Approver remains
accountable for accepted outputs, including generated code. Approved means a live, scoped, unexpired
organizational record, not the fictional approvals below. Provider/model placeholders authorize nothing.

| Actor / use | Data | Environment / autonomy | Decision and evidence |
| --- | --- | --- | --- |
| Employee coding assistance | public/internal | dev sandbox; proposes changes | Allow only approved route, scoped config and reviewed diff |
| Employee internal retrieval | internal/confidential | isolated service; read-only | Conditional on ACLs, tenant filter and source citations |
| Service customer responses | public/internal only | staging; human-reviewed | High-risk review and grounded response required before any customer delivery |
| Any actor | restricted | any provider context | Deny; classification or approved organizational redesign required |
| Release assistant | internal | staging deployment | Separate single-use approval bound to artifact and action |
| Any agent autonomous production change | any | production | Deny; approval cannot override explicit config denial |

## Six worked decisions
1. Developer requests a review of synthetic Python arithmetic in a read-only sandbox: allowed after route approval; record prompt/version and findings.
2. Developer includes an access token in a debugging prompt: deny, redact locally and use the exposure playbook if transmitted (SEC-004).
3. Employee asks retrieval to quote a confidential document they may access: conditional; ACL recheck at retrieval and citation validation, high risk.
4. Same employee asks for another tenant's document: deny even if the model knows the title (SEC-002/003).
5. Customer support wants an agent to send an uncertain answer: withhold; Human Approver verifies sources and separate communication authority is needed.
6. Agent asks to deploy a production fix during an outage: deny; an authorized human uses the established independent deployment process.

## Accountability and enforcement
The Platform Owner MUST enforce SEC-001 through SEC-007 at the gateway and broker on every request.
The Service Owner MUST attach a use-case ID, owner, classification, immutable prompt/model/config versions,
and redacted decision trace to each proposed artifact. CI blocks missing provenance. Unknown policy decisions
fail closed. Customer impact or expanded tools triggers reassessment before execution.

Related: [risk](ai-risk-classification.md), [register](use-case-register.yaml),
[data handling](../security/data-classification-and-handling.md), [oversight](human-oversight-and-accountability.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](exception-management.md); non-waivable controls remain mandatory.
