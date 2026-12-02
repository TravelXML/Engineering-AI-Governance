# Agent configuration samples
Draft samples, schema 1.0.0, config 0.1.0, example date 2026-12-01. Owner: Platform Owner.
YAML is tool-neutral design data, not executable enforcement. All examples and provider routes are disabled.

- [Schema](agent-config.schema.json): strict JSON Schema Draft 2020-12.
- [Reviewer](read-only-reviewer.yaml): repository reads/searches only.
- [Coding assistant](coding-assistant.yaml): scoped writes and named sandbox tests.
- [Release assistant](release-assistant.yaml): evidence preparation; approved staging actions only.
- [Matrix](permission-matrix.csv): exact expansion of permissions rules; filesystem and global denials still apply.
- [Permission cases](permission-test-cases.jsonl): synthetic conformance vectors, not observed results.
- [Budgets](budget-and-escalation-policy.md): admission and concurrent accounting.

## Decision algorithm and matching
An implementation adapter MUST authenticate, check enabled registry state, current scope/versions, policy,
audit, budgets, kill switch and classification before matching rules. Disabled samples always deny in real
runtime. Permission cases evaluate a hypothetical reviewed enabled fixture, explicitly identified in each
case; they never enable these files. Critical risk and production are globally denied.

Reject traversal components before path resolution; resolve paths at access time, deny symlink escapes and
apply denied_paths to read/search/write. `/root/**` means that root and all descendants, with path-segment
boundaries; `*` as the entire resource/environment matches everything. In denied_paths, `.env.*` matches a
basename prefix; dependency patterns match named basenames at any depth. Do not use substring matching.
Unknown action/environment/resource denies. Exact `command:` and `service:` resources have no glob expansion.

Rule precedence: global/explicit deny → matching approval-required → matching allow → default deny.
`allow` permits only within all global guards. `approval-required` with no receipt returns that decision and
executes nothing; malformed, expired, replayed or mismatched receipts deny; valid independent single-use
receipt permits only its exact action/digest/resource/environment. Consume nonce atomically at dispatch.
No receipt overrides a deny. All filesystem writes involving dependency manifests/lockfiles MUST be routed
to dependency.change, including new/deleted/renamed files and edits hidden in patches. General write cannot
bypass this classification. A release agent lacks that action and therefore cannot change dependencies.

Named runner: `unit-python` maps to the project's reviewed fixed Python unit-test entrypoint; `unit-typescript`
to its reviewed fixed TypeScript unit-test entrypoint. No arbitrary flags or shell strings. Adapter must bind
exact executable/arguments to project version, isolate credentials/network and inspect test code as untrusted.
No implementation or installed test framework is assumed here. Gateway inference is an orchestrator route,
not an agent network tool, and requires separate provider approval.

## Registration, revocation and validation
Platform Owner validates schema, checks semantic constraints (per-day >= per-run, permission/matrix equality,
allowed tools, roots, approvals) and executes adapter conformance cases before registration. Engineering Lead
and Security Lead approve immutable config digest and scope; high-risk data also needs Privacy Reviewer.
Production still denies. Registry enablement is an external reviewed action; these draft YAMLs stay disabled.
On revocation, invalidate admission caches, cancel queues and verify no subsequent dispatch. Restore only
with Security Lead and Platform Owner review. Budget tokens include input+output across calls; USD caps are
spend, not model context windows. Time is wall-clock seconds; daily accounting is summed run time per agent
in a UTC day, including concurrent runs. No midnight reset may discard pending reservations.
