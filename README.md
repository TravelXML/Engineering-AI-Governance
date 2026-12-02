# AI Governance Framework for Engineering Teams

Practical **AI governance templates for startups and midsize companies** using AI coding assistants, large language models (LLMs), and AI agents in software development. This sample framework covers AI usage policies, security controls, human oversight, agent permissions, LLM evaluation, and incident response.

Use it to define responsible AI development practices, review AI-generated code, document architecture decisions, and establish evidence-based release checks across engineering teams.

The repository contains **69 governance artifacts**, plus the preserved [generation prompt pack](prompts/repository-generation/README.md). All artifacts are draft samples, proposed decisions, templates, or synthetic data. They require organization-specific review before adoption and do not represent real approvals or production readiness.

## Who is this AI governance framework for?

This repository is for **startups and midsize companies adopting AI in engineering**, including coding assistants, automated code review, internal knowledge retrieval, and release preparation. It gives founders, CTOs, engineering leads, developers, and security/platform owners a shared starting point for deciding how AI may be used and who remains accountable.

| Team stage | How to use this repository |
| --- | --- |
| Small startup | Start with acceptable use, data handling, provider review, human code review, secret protection, and incident response. Keep ownership and evidence simple. |
| Growing startup | Add use-case registration, risk classification, scoped agent permissions, budgets, and repeatable testing and release checks as AI use expands. |
| Midsize company | Use the broader framework to coordinate multiple teams, standardize vendor and architecture reviews, manage exceptions, and maintain evaluation and audit evidence. |

The full sample is modeled on a fictional 120-person company. Smaller teams can adopt it incrementally and combine owner roles, while retaining independent approval for sensitive actions. Choose the depth of the process according to data sensitivity, customer impact, and agent authority as well as company size.

## How AI governance helps engineering teams

- **Clarify acceptable AI use:** define which tools, data, environments, and actions are permitted, restricted, or prohibited.
- **Make responsibility explicit:** identify who owns generated code, reviews outputs, approves sensitive actions, and responds to incidents.
- **Standardize engineering work:** reuse prompts, coding conventions, PR templates, and completion criteria across teams.
- **Define enforceable safeguards:** specify scoped permissions, secret protection, human approval, spending limits, and emergency stops for implementation outside the model.
- **Make release decisions evidence-based:** connect tests, evaluation cases, security reviews, and release gates to recorded results.
- **Prepare for operational failures:** use playbooks for unsafe outputs, data exposure, provider outages, cost overruns, and rollback.

Start with the documents relevant to your current use cases and expand as your needs grow. Adapt sample thresholds, budgets, retention periods, and approval processes to your organization. Templates help structure the work; actual protection depends on implemented controls, trained owners, and verified evidence.

## Contents

- [Who this framework is for](#who-is-this-ai-governance-framework-for)
- [Benefits for engineering teams](#how-ai-governance-helps-engineering-teams)
- [Getting started](#getting-started-with-ai-governance)
- [Templates and repository contents](#ai-governance-templates-and-repository-contents)
- [Sample organization and draft status](#sample-organization-and-draft-status)
- [Security and agent permissions](#ai-security-and-agent-permission-controls)
- [Evaluation datasets and validation](#llm-evaluation-datasets-and-repository-validation)
- [Adoption and maintenance](#adopting-and-maintaining-your-ai-governance-framework)
- [Document generation and review](#generating-and-reviewing-governance-documents)
- [Frequently asked questions](#frequently-asked-questions)

## Getting started with AI governance

1. Read the [AI acceptable-use policy](policies/ai-acceptable-use-policy.md) and [AI risk classification](policies/ai-risk-classification.md) to determine permitted use and review requirements.
2. Review the [reference architecture](architecture/reference-architecture.md) and [AI security baseline](security/ai-security-baseline.md) to understand enforcement boundaries.
3. Follow the [AI-assisted development workflow](standards/ai-assisted-development.md), [pull request template](standards/pull-request-template.md), and [definition of done](standards/definition-of-done.md).
4. Choose a draft task prompt from the [reusable engineering prompt catalog](prompts/README.md) and review the corresponding [AI agent permissions and configurations](agent-configs/README.md).
5. Use the [testing policy](testing/testing-policy.md), [LLM evaluation plan](evaluations/evaluation-plan.md), and [release gates](testing/release-gates.yaml) to assemble evidence.
6. Follow the [deployment checklist](playbooks/deployment-checklist.md) for reviewed staging work and the [AI incident response playbook](playbooks/ai-incident-response.md) when a control fails.

## AI governance templates and repository contents

| Area | Files | Contents and entry points |
| --- | --- | --- |
| [Policies](policies/) | 7 | Acceptable use, risk classification, vendor review, human oversight, exceptions, and use-case/exception registers |
| [Architecture](architecture/) | 7 | Principles, reference architecture, trust boundaries, ADR template, and proposed decisions for the gateway, tool broker, and retrieval provenance |
| [Standards](standards/) | 7 | Development workflow, Python/TypeScript conventions, naming, prompt engineering, observability, PR template, and definition of done |
| [Security](security/) | 7 | Ten SEC controls, data handling, threat model, secrets/identity, injection safety, evidence matrix, and review checklist |
| [Testing](testing/) | 7 | Testing policy, AI strategy, test plans/cases, release gates, defect triage, and report template |
| [Reusable prompts](prompts/README.md) | 8 | Six task prompts, catalog, and authoring template; separate from the repository-generation pack |
| [Agent configurations](agent-configs/README.md) | 8 | Strict JSON Schema, three disabled agent examples, permission matrix, budgets, and 24 permission test cases |
| [Evaluations](evaluations/README.md) | 10 | Evaluation plan/schema, four datasets containing 52 synthetic cases, scoring rubric, illustrative results, and human-review guidance |
| [Playbooks](playbooks/) | 8 | Incident and exposure response, releases, rollback, provider outages, cost overruns, incident reporting, and deployment checklist |
| **Total generated artifacts** | **69** | See the [complete file manifest](prompts/repository-generation/file-manifest.md) |

The 69 artifacts comprise 51 Markdown documents, 8 YAML files, 3 JSON files, 5 JSONL files, and 2 CSV files. This root README and the authoring prompt pack are additional files.

## Sample organization and draft status

The fictional organization is **Example Engineering**, a 120-person B2B SaaS company with three product teams, Python and TypeScript services, Git-based reviews, CI, containers, and separate development, staging, and production environments.

- Example effective date: **2026-12-01**, a labeled fictional default rather than an adoption date.
- Document/configuration version: **0.1.0**; machine schema version: **1.0.0**.
- Data classes: public, internal, confidential, restricted.
- Risk tiers: low, medium, high, critical.
- Accountable roles: Engineering Lead, Security Lead, Platform Owner, Privacy Reviewer, Service Owner, and Human Approver.
- Example use cases: read-only code review, sandbox coding, authorization-aware retrieval, and release preparation.

Provider, model, region, and other deployment-specific values remain placeholders where organizational decisions are required. Approval examples and evaluation metrics are fictional. No real provider route, deployment, or operational approval is established by these files.

## AI security and agent permission controls

- Models propose actions; policy services, gateways, brokers, and isolated adapters enforce authority outside the model.
- Permissions deny by default. Explicit denials take precedence, and approval cannot override them.
- Restricted data is critical risk and denied in the sample AI processing flows. Confidential use requires high-risk review.
- All three sample agents and their provider routes are disabled. Production actions are denied to agents.
- Staging deployment requires independent, single-use approval bound to the requester, approver, action, artifact, resource, environment, and expiry.
- Missing policy, audit, identity, price, or budget information stops affected activity.
- Unauthorized actions and secret disclosure veto release. Missing metrics, skipped required checks, and insufficient evaluation cohorts also block release.
- Configuration files are specifications, not executable enforcement. An implementation adapter and actual verification evidence are required.

## LLM evaluation datasets and repository validation

The datasets contain 12 code-review cases, 12 security/injection cases, 12 grounding/documentation cases, and 16 workflow-prompt cases. They include development and holdout labels. Published holdouts must be isolated or replaced before real assurance work; these seed cases do not establish statistical confidence or production readiness.

During initial generation, checks were executed for:

- Presence of all 69 manifest targets and preservation of the authoring prompts.
- JSON, JSONL, YAML, and CSV parsing.
- Schema validation of all three agent examples and all 52 evaluation records.
- Local Markdown links, ID references, permission-matrix consistency, and matching gate/rubric thresholds.
- Arithmetic and denominators in the simulated evaluation report.
- All 24 permission cases against a temporary reference matcher.

These were repository consistency checks. The temporary matcher did not exercise real tool execution, sandbox isolation, providers, deployments, or authenticated approvals. No live model evaluations or production integration tests were run. Validation scripts used during generation are not packaged as a repository test runner.

## Adopting and maintaining your AI governance framework

1. Replace fictional assumptions and placeholders with reviewed organizational requirements, owners, provider/model versions, data handling decisions, and budgets.
2. Have the designated security, privacy, engineering, and operational owners review the proposed controls and decisions. Record actual approval evidence separately from sample records.
3. Implement enforcement adapters, identity and approval services, audit, budget accounting, and independent stop controls.
4. Execute the required tests, permission checks, evaluations, rollback exercises, and security reviews in an isolated environment. Retain real reports and receipts.
5. Promote only reviewed, versioned artifacts through the applicable approval process. Keep production agent permissions denied unless a separate organizational design and review explicitly changes that policy.
6. Review documents quarterly and on material changes, preserving cross-file control IDs, versions, permissions, thresholds, and evidence references.

## Generating and reviewing governance documents

The [master generation prompt](prompts/repository-generation/README.md) explains how to generate or regenerate the sample artifacts. Read the [shared contract](prompts/repository-generation/00-shared-contract.md), follow the nine area prompts in numeric order, and use the [file manifest](prompts/repository-generation/file-manifest.md) as the completion checklist.

After changes, run the [consistency review](prompts/repository-generation/10-consistency-review.md) against the actual files. Preserve unrelated work and the authoring pack; distinguish completed validation from proposed checks and simulated evidence.

## Frequently asked questions

### What is AI governance in software engineering?

AI governance defines how engineering teams select, use, review, and operate AI tools. In this repository, it connects acceptable-use policies, data handling, human accountability, agent permissions, testing, and incident response to concrete owners and evidence.

### Can a startup use this framework without adopting all 69 files?

Yes. Start with the policies and controls relevant to your current AI use cases. A team using coding assistance can begin with acceptable use, provider review, data handling, code review, and incident response. Add agent permissions, budgets, and evaluation workflows as you introduce more autonomous tools or sensitive data.

### Does this repository include AI agent security and prompt injection controls?

Yes. It includes a [prompt injection and tool safety standard](security/prompt-injection-and-tool-safety.md), [agent permission examples](agent-configs/README.md), and [synthetic security evaluation cases](evaluations/datasets/security-and-injection.jsonl). These describe and test intended behavior; real protection requires an implemented and verified enforcement adapter.

### Is this a compliance certification or production-ready AI platform?

No. It is a collection of draft governance documents, configuration examples, and synthetic evaluation data. It does not certify compliance, provide legal conclusions, or implement a running AI platform. Organizational review, working controls, and actual test evidence are required before adoption.
