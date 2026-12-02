# ADR template
Status: Template / draft sample. Version: 0.1.0. Owner: Engineering Lead. Example date: 2026-12-01.
Review cadence: quarterly and when drivers change. Copy and replace bracketed field guidance.

- ID: [next unused ADR-NNNN]
- Title: [decision in one sentence]
- Status: proposed; acceptance requires recorded independent review
- Date / deciders: [UTC date and accountable roles]
- Problem / scope: [trigger, affected systems and excluded environments]
- Drivers: [security, availability, cost and operational constraints]
- Alternatives: [at least two; compare costs, benefits and rejection reasons]
- Decision: [selected approach, boundaries, owner and enforcement]
- Consequences: [positive and negative effects, residual risk and migration]
- Security/privacy: [data classes, identities, threats, controls and deletion]
- Cost: [estimated units, cap and uncertainty; no invented measurements]
- Validation: [measurable checks, evidence location and failure behavior]
- Rollback: [actor, trigger, reversible steps and verification]
- Exceptions: [eligible controls only; link to exception record or none]
- Supersedes / superseded by: [relative ADR links or none]
- Related: [policy/control references]

Deciders MUST attach evidence before changing status. Missing validation keeps the decision proposed.
Use the [exception policy](../policies/exception-management.md); no ADR overrides non-waivable controls.
