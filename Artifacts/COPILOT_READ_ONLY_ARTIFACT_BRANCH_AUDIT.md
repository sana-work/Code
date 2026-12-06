# Copilot task · Read-only artifact architecture and complexity audit

**Execute this audit now in the Agent Executor workspace. Return the completed findings in chat.** Review the entire artifact feature branch across Phases 1–5B against `origin/release/2026-11-R1`. Include committed changes, staged changes, unstaged changes and relevant untracked files. Review all changed paths, including files whose names do not contain “artifact”.

**No implementation during this audit.** This task supersedes any instruction to perform cleanup. Do not write code, patches, scripts, reports or other files in the repository. Do not refactor, format, stage, stash, switch branches, fetch, install packages, run migrations or run tests that write state. Use existing read-only inspection tools. Return evidence and recommendations only. Stop after the report.

## 1. Reconcile the branch numbers

The screenshot reports **+17,514 / −145** against the release base, a net increase of **17,369**. Establish which comparison produced those numbers. The smaller figures below describe a separate local comparison. They are arithmetic checks from the screenshot, not measurements of the current checkout.

| Reported local scope | Added | Removed | Net |
|---|---:|---:|---:|
| Production | 396 | 128 | 268 |
| Tests | 675 | 0 | 675 |
| Documentation | 14 | 0 | 14 |
| Configuration | 0 | 0 | 0 |
| Local total | 1,085 | 128 | 957 |

The earlier local total was +1,097 / −7, or +1,090 net. The reported cleanup reduced that net change by 133 lines. Do not subtract these local totals from branch totals to infer committed work.

Use the following read-only Git commands from the repository root or equivalent inspection tools. Record the current branch, release SHA, HEAD SHA, merge base and initial working-tree status. Confirm the intended branch against the screenshot’s `feature/ARCH-54577-Artifact_Callback_Platform_Generic`. If the names differ, explain which checkout you can verify. Do not switch branches.

```sh
git --no-optional-locks status --short --branch --untracked-files=all
git rev-parse --show-toplevel
git rev-parse --verify HEAD
git rev-parse --verify origin/release/2026-11-R1
git merge-base origin/release/2026-11-R1 HEAD
git diff --no-ext-diff --no-textconv -M --numstat origin/release/2026-11-R1 HEAD
git diff --no-ext-diff --no-textconv -M --numstat origin/release/2026-11-R1...HEAD
git diff --no-ext-diff --no-textconv -M --numstat --cached HEAD
git diff --no-ext-diff --no-textconv -M --numstat
git diff --no-ext-diff --no-textconv -M --numstat HEAD
git diff --no-ext-diff --no-textconv -M --numstat origin/release/2026-11-R1
git ls-files --others --exclude-standard
```

- Use **release tip to current tracked working tree** as the primary comparison. Compare it with release tip to HEAD, merge base to HEAD and HEAD to working tree. If the release tip advanced, identify release-only differences before attributing changes to this feature. Inspect the merge base to working tree as needed.
- Show staged and unstaged counts separately for diagnosis. Never add overlapping comparisons. A line introduced in a commit and later removed can disappear from the final diff.
- List relevant untracked text files separately with current line counts. Include them once in a clearly labeled expanded total. Flag binaries, symlinks, submodules, renames, line-ending churn and generated artifacts. Do not invent numeric counts for binary changes or expose secrets.
- If no comparison reproduces +17,514 / −145, give the observed counts, variance and supported explanation or unresolved cause. If the base is unavailable, report that limitation and continue inspecting available files. Do not silently substitute a different base.

## 2. Account for every changed line and file

Assign each change once. Classify unrelated hunks first, then generated content, tests and fixtures, documentation, configuration and dependencies, and production code including runtime SQL. Split mixed files by hunk where feasible. Flag uncertain attribution separately. Show how category totals reconcile to both additions and deletions. Keep unrelated work out of artifact simplification estimates.

Return these tables populated with actual results. Keep tracked and untracked counts distinct.

| Category | Files touched | Added | Removed | Net | Evidence or uncertainty |
|---|---:|---:|---:|---:|---|
| Production | | | | | |
| Tests and fixtures | | | | | |
| Documentation | | | | | |
| Configuration and dependencies | | | | | |
| Generated files | | | | | |
| Unrelated changes | | | | | |
| Unresolved attribution | | | | | |
| Total | | | | | |

**File inventory.** Sort by production additions descending, then total additions descending, then path. Include deleted and renamed files. Current lines means the current file’s total physical lines, including unchanged lines. Use zero for deleted files and “N/A” for binaries. Count distinct paths for the total.

| File name | Current lines | Production added | All added / removed | Phase and category | Responsibility | Necessary? Why? |
|---|---:|---:|---|---|---|---|

## 3. Inspect architecture, duplication and reuse

Trace actual callers from registration through execution and cleanup. Include unchanged artifact modules needed to explain the design, with zero added lines where applicable. For every module, distinguish the responsibility that must remain from the implementation that could change. Check these areas as hypotheses. Do not presume that previous cleanup left duplicates.

| Phase | Inspect | Preserve |
|---|---|---|
| 1 · Ownership | Plugin registration, remaining response helpers and obsolete placeholder handling | Executor ownership, unchanged Orchestration and ordinary final responses |
| 2 · Storage | File normalizer, MIME maps, decoding, byte copies, hashing, store wiring, persistence and migrations | Exact bytes, atomic writes, idempotency, expiry and scoped reads |
| 3 · Thresholds | Classifier, policy defaults, repeated measurement, residual JSON and mixed-result budgeting | UTF-8 and decoded-byte semantics, streaming protection, aggregate caps and existing failure behavior |
| 4 · Model and readers | Query dispatch, reader declarations, parsing, selection, retry cleanup and redaction | Bounded readers, complete file groups, no replay, default ON_DEMAND and optional AUTO |
| 5A · Agent reuse | Shared scope selection and session-history lookup | Trusted parent scope for nested agents and correct top-level resumed scope |
| 5B · Tool reuse | Tool metadata, OpenAPI request binding, Base64 sizing, response echoes and repeated test setup | Explicit destination authorization, direct strings without lookups, one encoding, integrity checks and retry reauthorization |

For each candidate, cite the exact file, symbol, source lines, callers and relevant tests. Inspect the full function and call path before judging a changed hunk.

- Identify deep nesting, repeated traversal or serialization, excessive branching, wrappers with no distinct job, overlapping classes and modules, duplicate validators and unnecessary configuration or dependencies. Check dynamic registration, serialized configuration, legacy callers and indirect imports before declaring anything unused.
- Name existing repository utilities that could replace custom code. Check the installed ADK version and the actual available API or package source. Record the exact symbol, behavior, compatibility gaps and tests needed. If the installed version is inaccessible, label the suggestion unverified. Do not assume a framework default preserves custom PostgreSQL ownership or request isolation.
- Compare repeated validations by timing, data representation and trust boundary. Initial authorization and reauthorization before dispatch can both be necessary. Raw-byte, encoded-request and aggregate limits protect different resources. Explain which checks can safely share a calculation and which must execute independently.
- Group duplicate tests by setup, invocation and assertion. Name the test functions and proposed parameter values or shared fixture. Preserve distinct negative cases, failure timing, transport boundaries and independent expectations. Identify tests that assert only mock internals. Keep fixture evidence separate from real database, provider and business-consumer evidence.

## 4. Return prioritized findings and stop

Start with the verified totals, the source of any discrepancy and the highest-value simplifications. Include the category and file inventories above, then this findings table. Use one row per concrete finding. Include evidence for retaining complex code where removing it would weaken behavior.

| File name and symbol | Current lines | Responsibility | Identified issue | Recommended simplification | Estimated net reduction | Risk and reason | Affected tests |
|---|---:|---|---|---|---:|---|---|

Estimate **net** lines saved after replacement code, using the observed duplicate blocks. Give a range and brief basis. Use “unknown” when evidence is insufficient. Separate production and test estimates and avoid overlapping savings. Rank low-risk, well-supported changes first. Preserve authorization, security, integrity, compatibility, resource limits, cancellation, failure handling and test coverage. Do not set a deletion quota.

Close with unresolved evidence, the smallest safe next review decision, and the result of repeating the initial read-only status check. Do not present prior test totals as fresh runs. Do not implement recommendations or produce a patch.
