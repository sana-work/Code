# Copilot task — finish simplifying the production Lumen library

Continue on the current branch of `lumen-mcp-governance`. This is a package-wide implementation pass. The earlier single-refactor prompt and demo brief are superseded for this task. The shared `_decorated_binding()` implementation and its regression tests are completed work. Start with the remaining code.

**Completion means every production module has been inspected and every confirmed, behavior-preserving simplification that improves readability has been implemented and tested.** Work in small batches and move directly to the next area after each focused test run. There is no target number of edits. Keep a module as it is when the current design is already the simplest correct implementation.

## Work through every area

Enumerate the actual Python modules in `src/lumen_mcp_governance/` first. Use the following table to guide inspection, including any additional modules present in the checkout. Look at real call sites before deciding that two operations are equivalent.

| Area | Look for concrete reductions | Behavior to retain |
|---|---|---|
| Registration and reconciliation · `standalone.py`, `registry.py` | Repeated native tool lookup, key construction, schema comparison, or intermediate collections that can safely be eliminated. Continue beyond the completed decorator binding. | All three adoption paths, provenance, version resolution, actionable stale/duplicate errors and validation of the entire candidate before activation. |
| Authorization and identity · `registry.py`, `middleware.py`, `identity.py` | Repeated actor/scope decisions or needless forwarding methods. Reuse an existing decision function only when its inputs, trust level and failure behavior match. | Independent authorization for direct calls, filtered discovery, record-level entitlements, request-local context cleanup, issuer/audience and time checks. |
| Call and response handling · `middleware.py`, `contracts.py` | Duplicate envelope detection, repeated construction of identical errors, unnecessary conversions, or branching that obscures the successful call path. Prefer existing functions with matching semantics. | Timeout and retry semantics, redaction across returned representations, shaping order, typed errors, budgets and one sanitized audit outcome per attempt. |
| Validation, assessment and evidence · `validation.py`, `quality.py`, `audit.py` | Repeated deterministic checks, repeated result assembly, or multiple passes over the same data that serve no distinct purpose. | Admission and promotion decisions, all Ruleset 3.1 IDs, severity, applicability, findings and corrections, scoring, baselines, missing-evidence handling and GOV016. |
| Models, transport and package surface · `models.py`, `transport.py`, `__init__.py`, remaining source files | Dead private code, pass-through wrappers, redundant temporary state and parallel representations of the same value. Check public exports, framework callbacks, decorators and serialization hooks before deletion. | Public imports, signatures, defaults, schemas, strict model validation, Origin handling, bind defaults and compatibility with existing callers. |

## How to choose and implement changes

For each candidate, identify the exact function, the redundant work and which callers depend on it. Apply the reduction when it removes a maintenance burden or makes execution easier to follow. Prefer deletion or an existing implementation. A small private helper is worthwhile when its callers clearly share the same responsibility. Keep two short functions separate if combining them would require mode flags or hide different failure paths.

Keep work inside the production package and directly relevant tests. Leave the finished demo and documentation alone. Avoid new public APIs, optional features, configuration switches, dependencies, manager classes, broad file moves or formatting churn. Preserve unrelated changes in the working tree. If one candidate would require a public contract change, explain the specific incompatibility in the handoff and continue with the remaining candidates.

## Verify as you go

1. Record the actual branch baseline. The latest Copilot report shows **267 passed, 1 xfailed**. Keep the existing cursor-after-budget-trimming issue visible as a separate contract decision.
2. Run the closest existing tests after each coherent edit. Add a focused regression test only for a specific behavior the existing tests miss. Preserve failure-path assertions and fixtures.
3. Run the full suite and existing package checks after the final batch. Verify affected public paths: decorator, mapping and configuration-backed registration; denied discovery and direct calls with zero handler entries; typed and redacted outputs; assessment outcomes on the same evidence. Investigate any new failure before completion.
4. In the final chat response, list every inspected production module, the relevant functions, and either the implemented reduction or a concrete reason for retaining the code. Group related modules for readability. Give the source diff summary and actual test results. Do not add an audit document to the repository.

A passing test run after one edit is a checkpoint. Finish the remaining source review and changes in the same task.
