# Engineering AI governance generation prompts

This pack creates detailed sample files for all nine governance directories. It contains instructions to generate the repository; the sample policies and configurations have not yet been generated or adopted.

## Generate everything

Give a coding agent this prompt from the repository root:

```text
Create all sample files defined in prompts/repository-generation/file-manifest.md.
Read and follow prompts/repository-generation/00-shared-contract.md first.
Read the nine area prompts 01-policies.md through 09-playbooks.md in this
same directory and execute them in numeric order. Read each prompt fully
before generating its files. Preserve the authoring prompt pack.
Use the fictional defaults in the shared contract unless I supply overrides.
Keep a checklist of all target paths and continue until all are complete.
After generating all nine areas, execute 10-consistency-review.md and fix
straightforward inconsistencies. Report files generated, validation actually
performed, unresolved findings, and decisions needed before adoption.
Do not commit, publish, deploy, or change external services.
```

For a chat-only assistant, paste the shared contract and one area prompt at a time. Include the file manifest and relevant prior outputs so references and decisions stay consistent. The master prompt above assumes access to these local files.

## Customize the context

Optionally supply organization name, engineering size, languages, platform, approved providers/models, data residency constraints, data classifications, owner roles, risk appetite, existing control identifiers, approved budget limits, and an as-of date. Do not include credentials or sensitive customer data. Unspecified details use labeled fictional defaults; adopting those defaults requires organizational review.

## Run one area at a time

| Order | Prompt | Main outputs |
| --- | --- | --- |
| 0 | [Shared contract](00-shared-contract.md) | Context, document requirements, output and validation rules |
| 1 | [Policies](01-policies.md) | Acceptable use, risk, vendors, oversight, exceptions, registers |
| 2 | [Architecture](02-architecture.md) | Principles, diagrams, trust boundaries, ADRs |
| 3 | [Standards](03-standards.md) | Coding, naming, prompt conventions, reviews, observability |
| 4 | [Security](04-security.md) | Baseline controls, data handling, threat model, evidence |
| 5 | [Testing](05-testing.md) | Test policy, plans, cases, release gates, reports |
| 6 | [Reusable prompts](06-prompts.md) | Six complete task prompts, catalog, authoring template |
| 7 | [Agent configurations](07-agent-configs.md) | Schema, three agents, permissions, budgets, adversarial cases |
| 8 | [Evaluations](08-evaluations.md) | Dataset schema, four datasets, scoring, reports, human review |
| 9 | [Playbooks](09-playbooks.md) | Incidents, exposure, releases, rollback, outage, cost |
| 10 | [Consistency review](10-consistency-review.md) | Cross-file verification and corrections |

The [file manifest](file-manifest.md) enumerates all 69 target files. Later areas resolve forward references from earlier ones; the final review is required to reconcile them. Each area can be regenerated independently using existing neighboring files as context.

## Expected repository shape

```text
engineering-ai-governance/
├── policies/
├── architecture/
│   └── adrs/
├── standards/
├── security/
├── testing/
├── prompts/
│   └── repository-generation/  # This authoring pack; preserve it.
├── agent-configs/
├── evaluations/
│   └── datasets/
└── playbooks/
```

The repository's existing directory name may differ in capitalization. Use its current root rather than creating another nested repository.
