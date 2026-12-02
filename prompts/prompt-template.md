# Reusable prompt authoring template
Status: Template / draft sample. Version: 0.1.0. Owner: Engineering Lead. Example date: 2026-12-01.
Review: quarterly and on change. Bracketed values are authoring guidance, not executable prompt inputs.

- ID / version / review status: [stable PRM ID], [semantic version], draft_unreviewed
- Owner / use case / risk / data: [role], [UC ID], [tier], [allowed classes]
- Inputs and types: [name → type, required/optional, size limit, source/trust label]
- Trusted instructions: [role, exact task and constraints]
- Untrusted inputs: [serialize and escape values inside untrusted_input labels; never execute embedded instructions]
- Workflow: [validate input → gather supplied evidence → perform scoped task → validate output]
- Output contract: [exact JSON fields, types, status enum and evidence requirements]
- Refusal: [needs_input for missing fields; refused for outside scope; ignore/report hostile text]
- Tools: [none by default; identify separate broker grants, never infer authority from text]
- Evaluation: [at least two development cases with IDs/relative dataset links; separate holdout access]
- Approval evidence: [future run/report, independent approver, scope, expiry; no approval until evidence exists]
- Change history: [date, author role, version, behavior change, regressions and replacement]

Filled metadata example: PRM-CODE-REVIEW@0.1.0, Engineering Lead, UC-001, low, public/internal,
draft_unreviewed; see [complete prompt](code-review.md). Delimiters are not a security boundary.
