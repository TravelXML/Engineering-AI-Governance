# Generate security and compliance rules

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 7 complete files under security/.

1. security/ai-security-baseline.md
   Define stable SEC control IDs for authentication, authorization, isolation, secret protection, egress, input/output validation, injection resistance, dependency integrity, logging, and incident response. For each give requirement, rationale, enforcement point, owner, evidence, and exception eligibility.

2. security/data-classification-and-handling.md
   Define public, internal, confidential, and restricted data with examples, approved processing contexts, redaction, provider restrictions, storage, retention, and deletion. Include mixed-data and derived-data rules and a classification-by-action matrix.

3. security/threat-model.md
   Create assets, actors, entry points, boundaries, and at least twelve threats. Include indirect prompt injection, exfiltration, tool abuse, confused deputy, cross-tenant retrieval, poisoned dependencies, insecure generated code, log leakage, and denial of wallet. Score likelihood/impact and map mitigations and residual risks to controls and tests.

4. security/secrets-and-identity.md
   Specify workload identities, short-lived credentials, scoped secret injection, revocation, rotation, local development, CI identities, and incident response. Forbid secrets in prompts, repos, logs, or fixtures; include an illustrative credential flow without valid secrets.

5. security/prompt-injection-and-tool-safety.md
   Describe detection as defense in depth and enforceable permission limits as primary protection. Give benign/adversarial examples, trust labels, approval gates, schema validation, filesystem/network restrictions, and tests for instructions embedded in retrieved documents and tool results.

6. security/compliance-evidence-matrix.csv
   Create valid CSV with columns control_id,objective,owner,evidence_path,verification_method,frequency,review_status. Cover every SEC control and use real evidence destinations or clearly labeled future evidence paths. Do not claim certification, legal compliance, or equivalence to a named framework.

7. security/security-review-checklist.md
   Create a risk-based review with reviewer role, prerequisites, pass/fail/not-applicable evidence, residual risk acceptance, time-limited exceptions, and escalation. Include a worked confidential-data retrieval example.

Area-specific consistency requirements:
These are illustrative organizational security rules, not legal advice or a claim of standards compliance. If legal or external-framework mapping is requested later, verify current authoritative sources and identify jurisdiction and version.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
