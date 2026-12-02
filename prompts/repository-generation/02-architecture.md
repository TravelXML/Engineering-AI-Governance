# Generate architecture principles and adrs

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 7 complete files under architecture/.

1. architecture/principles.md
   Define at least ten principles covering explicit trust boundaries, least privilege, human oversight, deterministic enforcement, provenance, isolation, observability, portability, failure containment, and cost limits. For each state rationale, implementation example, tradeoff, and verification method.

2. architecture/reference-architecture.md
   Describe a coding assistant and retrieval assistant using the same control plane. Include a Mermaid flow diagram, identity, request classification, policy decision, tool broker, retrieval, model gateway, output validation, audit sink, and human approval. Distinguish data plane/control plane and identify every trust boundary and failure behavior.

3. architecture/data-flows-and-trust-boundaries.md
   Map ingress, classification, redaction, retrieval, inference, tool calls, output, logs, retention, and deletion. Include a table of source/destination, identity, data class, allowed transfer, validation, and evidence. Treat repository text, retrieved documents, and tool output as untrusted content.

4. architecture/adr-template.md
   Provide a usable template with ID, title, status, date, deciders, problem, drivers, alternatives, decision, consequences, security/privacy effects, cost, validation, rollback, and supersession links. Show field guidance without pretending a decision has been approved.

5. architecture/adrs/ADR-0001-central-model-gateway.md
   Write a fully worked proposed decision comparing direct provider access, central gateway, and per-team gateways. Choose the central gateway for the sample; cover availability, quotas, redaction, model pinning, audit, bypass prevention, migration, and measurable acceptance criteria.

6. architecture/adrs/ADR-0002-brokered-tool-execution.md
   Write a fully worked proposed decision for a deny-by-default tool broker with scoped identities and isolated execution. Compare direct tool access and sandbox-only designs; cover approval binding, path/domain limits, credential isolation, replay, timeout, and rollback.

7. architecture/adrs/ADR-0003-retrieval-provenance.md
   Write a proposed decision on authorization-aware retrieval with source provenance. Cover document ACLs, tenant isolation, freshness, deletion propagation, injection resistance, citation validation, and refusal when evidence is insufficient.

Area-specific consistency requirements:
Do not depict a model as the enforcement boundary. Explain fail-closed handling of unavailable policy decisions and the narrowly scoped behavior permitted when observability is degraded.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
