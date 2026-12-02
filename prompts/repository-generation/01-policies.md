# Generate organization-wide ai policies

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 7 complete files under policies/.

1. policies/ai-acceptable-use-policy.md
   Define permitted, restricted, and prohibited uses by actor, data class, environment, and autonomy level. Include employee coding assistance, retrieval over internal documents, customer-facing responses, and autonomous production changes. Require human accountability, approved providers, traceable artifacts, and escalation for uncertain classifications. Provide six concrete allowed/denied scenarios and a decision table.

2. policies/ai-risk-classification.md
   Define low, medium, high, and critical tiers using data sensitivity, customer impact, autonomy, reversibility, and exposure. Specify scoring with override rules: a critical condition cannot be averaged down. Provide intake questions, approvers, required evidence, reassessment triggers, and four completed classifications.

3. policies/model-and-vendor-approval.md
   Define intake, evaluation, contractual review handoff, data handling review, model/version inventory, trial limits, approval expiry, change review, suspension, and retirement. Include a filled fictional provider review and a blank checklist. Mark contractual and jurisdiction-specific conclusions as requiring designated review.

4. policies/human-oversight-and-accountability.md
   Assign accountable roles using a RACI table. Define review depth by risk, meaningful reviewer evidence, separation of duties, delegation limits, appeals, and who may stop an agent. Include examples of acceptable review and rubber-stamp review.

5. policies/exception-management.md
   Define exception eligibility, compensating controls, owner, independent approver, scope, expiry, renewal, revocation, and audit evidence. Prohibit self-approval and indefinite exceptions. Include an emergency path and distinguish non-waivable controls from waivable ones.

6. policies/use-case-register.yaml
   Create a documented versioned register with four synthetic use cases, unique IDs, owner roles, risk tier, data classes, provider/model placeholders, permitted tools, review cadence, approval status, evidence paths, and retirement criteria. Reference actual files in this repository.

7. policies/exception-register.yaml
   Create a versioned register with one pending, one approved-but-expiring, and one expired example. Include affected control IDs, precise scope, compensating controls, rationale, requester, separate approver, timestamps, status, and evidence. Explain how expired entries cease to authorize actions.

Area-specific consistency requirements:
Ensure a restricted-data use case cannot become low risk merely because its tool is read-only. Make approval status distinct from document draft status; all approvals are fictional examples.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
