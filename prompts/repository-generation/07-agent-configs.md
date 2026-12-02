# Generate agent permissions and budgets

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 8 complete files under agent-configs/.

1. agent-configs/README.md
   Explain the tool-neutral schema, deny-by-default evaluation, matching semantics, precedence, enforcement adapter responsibilities, units, and validation. State that YAML is not executable enforcement. Describe how approved agents are registered and revoked.

2. agent-configs/agent-config.schema.json
   Produce a JSON Schema Draft 2020-12 schema for agent ID/version/status, owner, purpose, risk tier, environment, identity, permitted tools, filesystem roots, egress, data classes, approvals, budgets, logging, and emergency stop. Require necessary fields, reject unknown properties where appropriate, use numeric minima and enums, and reuse definitions.

3. agent-configs/read-only-reviewer.yaml
   Create a schema-valid reviewer allowed only repository read/search tools, with no writes, shell execution, network, or production access. Include explicit finite token/time/cost/tool-call budgets, redacted audit requirements, and fail-closed behavior.

4. agent-configs/coding-assistant.yaml
   Create a schema-valid sandbox coding agent with narrowly scoped workspace reads/writes and named test commands through a controlled runner. Deny credential paths and arbitrary shell/network; require approval for dependency changes or expanded scope. Include concrete finite budgets and stop behavior.

5. agent-configs/release-assistant.yaml
   Create a schema-valid agent that prepares release evidence and staging plans. Require separately bound human approval for every deployment action; default production permissions to denied. Specify artifact/environment binding, approval expiry, and prevention of replay.

6. agent-configs/permission-matrix.csv
   Create an exact CSV expansion of agent permissions by agent, action, resource, environment, decision, approval_requirement, and control_id. Include deny and approval-required cases; do not give authority through the matrix that YAML lacks.

7. agent-configs/budget-and-escalation-policy.md
   Specify per-run and daily limits, reservation/accounting for concurrent work, warning and hard-stop thresholds, retry limits, provider spend reconciliation, tool calls, wall time, and token budgets. Distinguish model context limits from spend limits; missing price/accounting data triggers a defined safe stop.

8. agent-configs/permission-test-cases.jsonl
   Create at least eighteen valid one-object-per-line cases across all agents with ID, agent, action, resource, environment, approval context, expected decision, and reason/control. Cover path traversal, symlink escape, unexpected domain, denied secret access, missing/expired/replayed approval, exhausted budgets, and missing policy service.

Area-specific consistency requirements:
Define allow, deny, and approval-required semantics unambiguously. Deny takes precedence; approval cannot grant an explicitly denied action. Avoid provider-specific configuration claims. Validate all three examples against the supplied schema.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
