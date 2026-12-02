# Pull request review template
Status: Draft sample template. Version: 0.1.0. Owner: Engineering Lead. Example date: 2026-12-01.
Review: on every change. Replace bracketed guidance; use “not applicable: reason” explicitly.

## Problem and change
- Issue / use-case ID: [link and intended behavior]
- Before / after: [concrete trigger and behavior]
- Owner and risk tier: [role, score vector and overrides]
- AI assistance: [prompt/model/config versions, generated portions, provenance and limitations]
- Affected controls and ADRs: [IDs and boundary changes]

## Evidence
- Tests: [commands actually run, run IDs, results, failures and skips]
- Evaluations: [dataset/split/trials, denominators, veto counts, gate report]
- Security: [secret scan, dependency review, permission tests and residual risks]
- Documentation: [updated relative links, source decisions and assumptions]
- Operations: [latency/cost impact, monitoring, owner and rollout plan]
- Rollback: [known-good versions, trigger, actor and verification]
- Exceptions: [active eligible exception ID/expiry or none; no security veto waiver]

## Human reviewer evidence
- [ ] I inspected the exact artifact digest [digest] and full affected diff.
- [ ] Required tests/gates are present; skips or missing metrics block acceptance.
- [ ] Findings and uncertainties are resolved or independently accepted within policy.
- Reviewer identity / role / timestamp: [record separately from requester]
- Decision and rationale: [approve artifact or request changes; deployment needs separate bound approval]

Related: [done](definition-of-done.md), [release gates](../testing/release-gates.yaml).
