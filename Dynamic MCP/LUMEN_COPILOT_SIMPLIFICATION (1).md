# Copilot task — simplify the production Python library

Work on the current branch of `lumen-mcp-governance`. Edit the implementation under `src/lumen_mcp_governance/`. This task supersedes the earlier instruction that limited production edits to defect fixes. A behavior-preserving refactor is the requested deliverable. The README, examples and demo work is complete.

## Start with the tool registration path

Trace one decorated tool and one existing FastMCP tool from their public entry points in `standalone.py` to the admitted declaration. Follow the configuration-backed path where it joins them. Read the relevant tests and inspect the current diff so you can preserve existing work.

Find the clearest instance of code that makes a maintainer update the same behavior in two places, follow a pass-through wrapper, or reason about unnecessary intermediate state. **Implement the smallest change that removes that burden.** A good first candidate, if the code confirms it, is duplicated construction of the same governance metadata by the decorator and mapping paths. Reuse the existing model or construction routine where possible. Keep each path's source, schema provenance, defaults, version resolution and explicit registration semantics.

If registration is already straightforward, inspect these candidates in order. They are places to look, not assertions that duplication exists.

| Look in | Simplification worth making if confirmed | Distinction to preserve |
|---|---|---|
| `registry.py` and `middleware.py` | Reuse the existing policy decision when the same actor/scope predicate is implemented twice. | Discovery filters tools. Direct calls independently authorize each request and can also require record-level entitlement. |
| `contracts.py` and `middleware.py` | Replace duplicate envelope detection or typed-error construction with an existing function that has the same semantics. | Keep redaction, response shaping, error mapping, audit and timeout behavior in their current order. |
| `validation.py` and `quality.py` | Reuse a genuinely identical deterministic predicate, or remove a private wrapper or branch whose callers already guarantee its condition. | Catalog admission and release assessment make different decisions. Preserve diagnostic details, evidence handling, rule IDs and promotion results. |

## Keep the patch small

- Prefer deleting a redundant step or reusing existing logic. A short private helper is appropriate only when it removes real duplication and makes both callers easier to read. Leave two similar paths separate if their failure behavior differs.
- Keep the current public imports, signatures, defaults, schema and response shapes. Preserve atomic catalog admission, identity checks and request isolation. Check exports, call sites, framework hooks and tests before removing private code.
- Skip new features, public wrappers, manager classes, registries, dependencies, configuration switches and broad file reorganizations. Avoid formatting churn or a shorter implementation that is harder to read.
- Make one coherent refactor, run its tests, and continue only for another clear reduction. A documentation-only diff, a plan, or a line-count reduction by itself does not fulfill this task. If inspection yields no defensible source change, identify the exact functions examined and the behavioral differences that made consolidation unsafe.

## Verify and report

Run the current branch's suite before editing and after the refactor, plus focused tests for the path touched. The latest reported result was **265 passed and 1 xfailed**. Record the actual baseline. Use existing tests first and add a focused regression test only where they would miss a behavior affected by this diff. Keep the known pagination-after-trimming issue visible as a separate contract concern.

Check the real entry points affected by the patch. For registration changes, compare all three adoption paths and verify that stale or duplicate bindings still fail. For access changes, verify authorized execution, filtered discovery and a denied direct call with zero handler entries. For contract or quality changes, compare the actual outputs and findings on the same fixtures.

Finish with the production files and functions changed, the specific duplication or indirection removed, and before/after test results. Explain in one sentence what a future maintainer now needs to change in only one place or can follow more directly.
