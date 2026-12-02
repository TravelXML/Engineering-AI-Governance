# Generate coding and naming conventions

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 7 complete files under standards/.

1. standards/ai-assisted-development.md
   Specify issue-to-design-to-code-to-review workflow, source provenance, generated code ownership, dependency checks, secret scanning, license-review handoff, verification, and disclosure in pull requests. Include a small worked change and reviewer checklist.

2. standards/coding-conventions.md
   Provide Python and TypeScript examples for validation, typed boundaries, error handling, deterministic helpers, dependency injection, secure logging, timeouts, retry limits, and testable model adapters. Include good and bad examples without real credentials. Distinguish normative requirements from illustrative stack choices.

3. standards/naming-and-repository-layout.md
   Define file naming, document IDs, control IDs, prompt IDs, evaluation case IDs, agent IDs, ADR numbering, schema versions, configuration keys, and relative links. Include naming examples and a complete tree aligned to the requested manifest.

4. standards/prompt-engineering-standard.md
   Define prompt metadata, instruction/data separation, variable contracts, untrusted-content handling, output schemas, refusal/escalation rules, versioning, approval evidence, regression evaluation, and deprecation. Explain that delimiters alone do not enforce security.

5. standards/logging-and-observability.md
   Define structured event fields, trace correlation, model/version, prompt/version, tool decision, latency, token counts, cost, policy outcome, redaction, access controls, and retention. Include safe JSON event examples and prohibited raw-payload fields.

6. standards/pull-request-template.md
   Create a copyable PR template with problem, change, AI assistance used, risk classification, affected controls, tests, evaluation results, security checks, operational effects, rollback, and reviewer evidence. Allow explicit not-applicable entries with rationale.

7. standards/definition-of-done.md
   Create a risk-tier-based completion checklist connecting code review, tests, evaluation gates, security review, documentation, approvals, rollout, and ownership. Include objective evidence and blockers for each gate.

Area-specific consistency requirements:
Use the architecture ADRs as dependencies. Keep runtime-specific example APIs minimal and label versions as choices to verify; do not invent installed tooling or claim snippets have run.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
