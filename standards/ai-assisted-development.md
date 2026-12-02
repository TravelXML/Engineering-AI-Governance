# AI-assisted development workflow

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Engineering Lead.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: ai-assisted development workflow for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Required workflow
| Step | Actor / action | Evidence / stop condition |
| --- | --- | --- |
| Intake | Service Owner links issue, use case, data and risk | stop if unclassified or outside config |
| Design | Engineering Lead reviews boundaries against ADR-0001/0002/0003 | design record; unresolved high-risk design blocks |
| Generate | Developer uses approved prompt/model and scoped sandbox | versioned prompt/config and source provenance; no secrets |
| Verify | Developer runs relevant deterministic tests, dependency and secret scans | real command/results; missing required check blocks |
| Review | Human Approver reads full diff and limitations | comments and artifact digest; model self-review is insufficient |
| Release | Service Owner collects gates and bound staging approval | release record; production remains denied to agents |

Generated code belongs to the owning service team for maintenance and incident response. Developer MUST
review external snippets and dependencies for provenance; licensing questions go to designated organizational
review, not model assurances. Dependency changes require independent approval and a pinned lockfile before
use. PRs disclose AI assistance, exact artifacts and commands actually run, including failures and skips.

## Worked change
UC-002 fixes division-by-zero in `src/ratio.py` in an isolated workspace. Issue states denominator zero
must raise ValueError. Developer supplies internal code to PRM-UNIT-TESTS, adds deterministic zero/positive
cases, runs named `unit-python` through the runner and records actual result. Human Approver checks full diff
and guard ordering. No result is supplied here; until attached, the release remains blocked.

## Reviewer checklist
- [ ] Issue requirements map to assertions; generated code ownership is explicit.
- [ ] Full diff, source provenance, licenses/dependencies and secret scan reviewed.
- [ ] Permission tests and required evaluation cohort pass with no skipped required cases.
- [ ] Rollback, operational owner and immutable version evidence recorded.

Related: [gateway ADR](../architecture/adrs/ADR-0001-central-model-gateway.md),
[broker ADR](../architecture/adrs/ADR-0002-brokered-tool-execution.md),
[retrieval ADR](../architecture/adrs/ADR-0003-retrieval-provenance.md), [PR template](pull-request-template.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
