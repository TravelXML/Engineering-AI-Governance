# Generate incident response and deployment

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 8 complete files under playbooks/.

1. playbooks/ai-incident-response.md
   Provide triggers, incident roles, severity criteria, ordered triage/containment/evidence/remediation/recovery steps, escalation timing, stop conditions, and closure. Cover harmful outputs, permission violations, prompt injection, and data leakage; include a sanitized scenario and decision tree.

2. playbooks/data-exposure-response.md
   Describe stopping exposure, revoking tokens/access, isolating evidence, tracing affected data and recipients, involving security/privacy/legal owners, provider coordination, deletion verification, and recovery. Avoid fixed legal notification deadlines; assign determination to the appropriate reviewer.

3. playbooks/model-and-prompt-release.md
   Provide prerelease inventory, evaluation and security gates, approvals, immutable artifact versions, staging, canary, monitoring, gradual rollout, abort thresholds, and postrelease checks. Name accountable roles, input/output evidence, and validation for each step.

4. playbooks/rollback-and-kill-switch.md
   Define separate triggers and steps for stop agent, disable tool, revoke provider route, revert prompt/model/config, and restore service. Include authorized roles, independent emergency access, validation, data integrity checks, and restart approvals. Commands must be labeled illustrative adapters.

5. playbooks/provider-outage-and-degradation.md
   Provide detection, circuit breaking, retry/backoff caps, queue limits, user communication drafts, degraded service options, and recovery. Permit fallback providers only if already approved for the same data and use case; stop safely otherwise.

6. playbooks/cost-overrun-response.md
   Provide budget alerts, automated hard stops, owner triage, runaway retry investigation, concurrency checks, reconciliation, temporary limit change approvals, recovery, and prevention. Align limits and behavior with agent configuration.

7. playbooks/incident-report-template.md
   Create a fillable report with severity, ownership, UTC timeline, impact, evidence pointers, containment, root causes, contributing factors, detection gaps, corrective actions/owners/dates, and verification. Include a completed synthetic incident without real personal data.

8. playbooks/deployment-checklist.md
   Create a sequential checklist with prerequisites, exact evidence paths, gate results, approval identity/artifact/environment binding, rollout checkpoints, stop conditions, rollback readiness, and postdeployment validation. Include a worked sample staging release.

Area-specific consistency requirements:
Every operational step must name an actor, prerequisite, action, expected evidence, failure condition, and next step. Do not send messages, deploy systems, or claim an incident was executed while generating sample files.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
