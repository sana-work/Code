# Copilot instructions for small, maintainable changes

**Use Part A for every code change. Apply Part B once to the existing artifact implementation across Phases 1–5B.** When given this document as a task, perform the cleanup, run the checks and report the result. For a review-only request, report findings without editing.

## Part A · Standing instructions for all changes

**Make the smallest readable change that fully meets the requirement.** Keep each rule in one clear place. Keep behavior, public contracts and safeguards intact unless the task explicitly changes them. Every added line should serve a current requirement, explain a necessary decision or verify behavior.

### Before editing

1. State the required behavior and how to verify it in one or two sentences. Trace the actual caller, implementation and existing tests. Inspect the working tree so you can preserve unrelated work.
2. Check whether an existing function, framework feature, validator or test already solves the problem. If the behavior already works, demonstrate it and leave production code alone.
3. Establish a baseline with the smallest relevant test. For a defect, reproduce it. For a refactor, pin down existing behavior where coverage is missing. Continue directly into implementation.

### While coding

| Decision | Default |
|---|---|
| Where to edit | Change the existing owner of the behavior. Avoid adding a parallel path or changing unrelated callers. |
| How to keep it generic | Use existing types, schemas and data to handle supported cases. Avoid branches keyed to a specific customer, tool name, sample value or filename. Keep protocol-specific logic in its adapter. |
| When to extract a helper | Extract a repeated rule or isolate a complex operation when a clear name makes the caller easier to follow. Inline trivial pass-through wrappers. Avoid generic utilities that require many flags or callbacks. |
| When to add structure | Prefer a direct function or existing module. Add a class, file, dependency, setting, migration or service only for a concrete need the existing code cannot meet simply. Explain that need briefly. |
| Control flow | Use clear names, early returns and straightforward conditionals. Avoid deep nesting, clever one-liners, redundant conversions, unnecessary copies and speculative fallback paths. |
| Errors and cleanup | Handle expected failures where recovery is possible. Reuse existing error contracts. Preserve cancellation, resource cleanup and useful diagnostics. Never hide failures to make tests pass. |
| Tests and docs | Extend the nearest relevant suite. Parameterize cases that exercise the same behavior. Keep distinct failure assertions. Document only changed behavior or a non-obvious constraint. |

**Example.** If three adapters normalize the same MIME alias, reuse one existing mapping. If one check caps bytes while streaming and another caps the combined result, keep both. They prevent different failures.

### Before finishing

- Review the complete diff, including staged, unstaged and new files. Remove incidental formatting, dead branches, duplicate tests, unused imports, debug output and abstractions introduced without a current caller. Check indirect callers, registrations and configuration before deleting existing code.
- Ask of each changed block, “Which required behavior, failure case or readability improvement would disappear if I removed this?” Remove it if there is no clear answer. Avoid arbitrary line-count targets, compressed code and deletions that merely move complexity elsewhere.
- Run affected tests and repository checks. Run broader regressions when shared paths change. Check whitespace with `git diff --check` and `git diff --cached --check` where applicable. Report pre-existing failures and unrun checks accurately.
- Stop when the requested behavior is covered and the diff is clean. Do not add future features, unrelated cleanup, generated reports or a new test framework.

## Part B · One-time artifact cleanup

**Scope:** Simplify existing Executor artifact code and tests. Keep Orchestration read-only. Leave agent final-answer generation and delivery unchanged. Defer new artifact capabilities and production registrations.

### 1. Measure before deleting

Identify the actual feature base and inspect committed changes plus local edits. Review Phase 5B first, then trace the earlier phases it depends on. The reported **+917 / −8 across four files** includes tests and documentation. Confirm the breakdown with the actual diff. Separate production, tests, documentation and configuration. Track the cleanup delta separately from the original feature delta.

Start with `tool_metadata.py`, `open_api_tool_builder.py`, `test_executor_changed_lines.py` and `docs/artifact-lifecycle.md`. Locate their current equivalents if renamed. Check the relevant prior-phase code only. Preserve unrelated changes in the same files. Do not reset the branch, revert whole files or recreate missing migrations.

### 2. Simplify only where the evidence supports it

| Area | What to inspect and preserve |
|---|---|
| 5B · Tool inputs | Check for duplicated scope, checksum, MIME, byte-limit, serialization and redaction logic. Reuse equivalent code. Keep trusted, default-off `artifact_inputs` registration and explicit destination permission. A string schema alone cannot authorize file transfer. Preserve direct strings with zero lookups, one Base64 encoding at dispatch, unchanged recorded arguments and retry authorization. |
| 5A · Agent handoff | Reuse trusted scope resolution where identical. Preserve nested child access through the parent workflow and top-level resumed-session behavior. An inherited ID alone never triggers attachment. |
| 4 · Model input and queries | Check for duplicate selectors, readers and request bookkeeping. Preserve the coded `ON_DEMAND` default, optional `AUTO`, complete-group admission, scoped reads, parser isolation, cancellation and no replay. |
| 3 · Capture limits | Consolidate identical byte measurements and repeated policy lookups. Preserve decoded file sizes, UTF-8 measurement, shared count and byte limits, streaming caps and stricter existing overrides. |
| 2 · File persistence | Reuse existing format mappings and remove avoidable decoding or copies. Preserve exact bytes, atomic writes, idempotency, expiry, integrity and redaction. |
| 1 · Ownership | Remove proven dead Executor placeholder or response-expansion code. Keep compact references, ordinary delivery and existing query behavior. |

Make one coherent simplification at a time and rerun the relevant tests. If two checks happen at different times or protect different boundaries, demonstrate equivalence before merging them. If nothing is safely removable, explain why and leave the code intact.

### 3. Verify and report in chat

Run the focused artifact, OpenAPI, tool-factory and handoff suites, then the full Executor suite and available Orchestration delivery regressions. Run real PostgreSQL checks against a disposable integration database when configured. Report missing migrations, unavailable environments and skipped tests separately. Keep fixture evidence separate from production verification.

Return a short summary with the following items.

- **Changes** — Each simplified file or symbol, the redundancy removed and the behavior preserved.
- **Diff** — Added and removed lines for production, tests, documentation and configuration. Distinguish the original feature from this cleanup.
- **Evidence** — Commands and pass, fail, skip or blocked results. Avoid double-counting overlapping suites.
- **Remaining limits** — Any unverified path or complexity retained for a specific reason. Do not claim generic tool support from the single OpenAPI string-field fixture.
