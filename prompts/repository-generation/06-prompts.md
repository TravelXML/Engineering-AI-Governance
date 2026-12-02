# Generate approved reusable prompts

Use with [the shared contract](00-shared-contract.md). Read [the manifest](file-manifest.md) and any existing earlier-area outputs before generation.

```text
Follow prompts/repository-generation/00-shared-contract.md in full. If this is a chat-only session, use the shared contract pasted above.

Create the following 8 complete files under prompts/.

1. prompts/README.md
   Create a prompt catalog with IDs, purpose, variables, allowed data, risk, owner, version, review status, and evaluation links. Explain draft-to-approved promotion; no generated sample is actually approved for use. Distinguish reusable task prompts from prompts/repository-generation authoring instructions.

2. prompts/code-review.md
   Write a complete reusable prompt with role, input variables for diff/context/standards, trust boundaries, steps, severity rubric, file/line evidence, uncertainty handling, and structured output. Instruct reviewers not to invent defects or claim test execution; include a sample invocation and expected response.

3. prompts/unit-test-generation.md
   Write a complete prompt taking code, interfaces, framework, and requirements; cover boundary/error cases, deterministic fixtures, meaningful assertions, dependency isolation, and commands to verify. Prevent weakened assertions and production changes solely to pass tests. Include sample input/output.

4. prompts/architecture-review.md
   Write a complete prompt reviewing a proposal against principles and ADRs, identifying tradeoffs, trust boundaries, failure modes, cost, alternatives, and decision questions. Require evidence-based findings and separate facts from assumptions; include sample input/output.

5. prompts/security-review.md
   Write a complete prompt for defensive review with scope, threat model, SEC control references, reproducible findings, impact, remediation, and verification. Prohibit tool actions beyond granted scope and include a benign test fixture and example structured finding.

6. prompts/documentation-generation.md
   Write a prompt for documentation from code and supplied decisions, requiring accurate APIs, working relative links, declared assumptions, examples, and explicitly unverified commands. Include sample inputs/output and no fabricated benchmarks or compliance claims.

7. prompts/incident-triage.md
   Write a read-only triage prompt with sanitized incident input, timeline, severity, hypotheses, evidence requests, containment recommendations, escalation, and communication draft. Separate recommendations from authorized action and never imply messages were sent. Include a worked sample.

8. prompts/prompt-template.md
   Create a reusable template with ID, version, status, owner, use case, inputs and types, data classification, trusted instructions, untrusted input delimiters, required workflow, output contract, refusal behavior, tools, evaluation cases, and change history.

Area-specific consistency requirements:
Each reusable prompt must include failure behavior for missing inputs, hostile embedded instructions, and requests outside its scope. Give exact output fields, a filled example, and two linked evaluation cases per task prompt.

Read existing related areas before writing. If a dependency does not exist yet, use the exact manifest path and list that reference as pending. Do not fabricate evidence that the dependency has been reviewed. After generation, validate this area, identify cross-area follow-up checks, and list every completed target path.
```
