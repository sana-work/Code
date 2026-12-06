# Copilot task | Artifact functional completeness and branch scope audit

**Execute this read-only audit now. Return the completed report in Copilot Chat.** Start in the Agent Executor workspace. Inspect Agentic Orchestration where accessible. Cover Phases 1–5B and every change against `origin/release/2026-11-R1`, including local work.

The reviewer needs three decisions from your report.

1. Which approved business workflows work today, and where does each incomplete workflow stop?
2. Which exact files or parts of files belong in the smallest working artifact PR?
3. What is the first action that would close the most important gap, and how would we know it worked?

**Do not stop after a plan, a Git summary or a list of tests.** Use the report sections R1–R8 below. Cite evidence for every conclusion. If you cannot inspect something, identify the missing evidence, finish the independent checks and mark the affected conclusion unresolved.

## A. Read-only operating rules

- This task supersedes any implementation, cleanup, pilot or testing instructions in earlier briefs for this audit. Treat those documents as requirements evidence only.
- Do not edit, generate, delete, move, format, stage, stash, reset, commit or push files. Do not create a report file, patch, script, worktree, virtual environment or coverage output. Do not switch branches, fetch, install packages, update locks or change credentials.
- Use read-only Git, source, installed package and existing test-report inspection. Do not run the application, tests, test collection, project imports, database queries, model requests, network calls or business tools. These can change state. Report previous runs with their provenance. Put proposed verification commands in R7 without executing them.
- PostgreSQL schema creation and updates are **manual only**. The owner reports the table was updated. Do not propose automatic provisioning or mark missing migration scripts as a defect. Verify source and fixture behavior separately from database compatibility.
- Keep data private. Cite sanitized paths, symbols and assertions. Omit payloads, credentials, connection strings, private endpoint details and raw production records.

## B. Establish the correct comparison

Run these commands or read-only equivalents in the Executor root. Retain the initial output in chat context for the final comparison. Record failures verbatim only when safe.

```sh
git --no-optional-locks status --short --branch --untracked-files=all
git rev-parse --show-toplevel
git rev-parse HEAD
git rev-parse --verify origin/release/2026-11-R1
git merge-base origin/release/2026-11-R1 HEAD
git diff --no-ext-diff --no-textconv -M --numstat origin/release/2026-11-R1 HEAD
git diff --no-ext-diff --no-textconv -M --numstat origin/release/2026-11-R1...HEAD
git diff --no-ext-diff --no-textconv -M --numstat origin/release/2026-11-R1
git diff --no-ext-diff --no-textconv -M --numstat --cached HEAD
git diff --no-ext-diff --no-textconv -M --numstat
git diff --no-ext-diff --no-textconv -M --numstat HEAD
git ls-files --others --exclude-standard
```

Use release tip to tracked working tree as the main inventory. If release tip differs from the merge base, also inspect merge base to working tree and isolate release-only changes. Never add overlapping comparisons. Track untracked paths separately. Include renames, deletions, binary files, empty files, submodules, generated outputs and line-ending churn. Check whether `coverage.xml` is actually in the diff before assigning it a disposition.

Expected branch is `feature/ARCH-54577-Artifact_Callback_Platform_Generic`. The previous audit used HEAD `77bbb1b` and base `aca96ac`. Record any difference. If the checkout or release reference cannot be established, restrict the conclusions to accessible evidence. Do not substitute another branch or combine repository totals.

### Historical checkpoints for reconciliation only

| Earlier evidence | Reported result | Check now |
|---|---|---|
| Prior tracked comparison | 114 paths, +17,505 / −145. An older screenshot showed nine more additions. | Measure again. Do not force either total. |
| Prior ownership analysis | 15 production, 17 tests, 1 document, 1 configuration, 57 unrelated and 23 mixed paths | Revisit the 57 and split the 23 by hunk. A previous label is a hypothesis. |
| Latest cleanup | Seven files, net −27 production, −162 tests, +16 documentation, −173 overall | Locate those changes in the current snapshot. Do not subtract the net reduction from additions. |
| Previous test report | Executor 1,491 passed, 10 skipped. Affected set 586 passed, 8 skipped. Eight real PostgreSQL tests skipped because the integration URL was unset. | Identify the revision, exact tests and reports available. Keep overlapping suites separate. |
| Orchestration fallback | 52 passed, 26 failed during A2A imports. Package-index authentication blocked environment setup. | Separate environment failures from demonstrated artifact regressions. |

## C. Trace requirements to executable code

Find the applicable phase briefs, current lifecycle document, runtime configuration, registrations, tests and available reports. List sources present and absent. Use the latest owner decisions where documents disagree. Phase 3 supersedes original row/character triggers. Phase 4 uses the single optional input mode. The validation-and-pilot brief is a Phase 4 follow-up. Phase 5 covers both agent and tool reuse.

Create stable requirement IDs such as `P3-01` and `P5B-03`. Split each independently testable requirement into its own row in R2. Expand the checklist from available approved briefs. If a brief is missing, use the checklist below and disclose the coverage limitation. Distinguish approved requirements, optional extensions, declared exclusions and unresolved product decisions.

| Phase | Minimum checks |
|---|---|
| 1 · Executor ownership | Trace actual registration for normal and fixed agents, use-case and agent overrides, eligible MCP and generated OpenAPI results, disabled/ineligible bypass, internal tool exclusions, one after-tool capture decision, compact references and ordinary final delivery. Check HTTP, SSE, Kafka, hybrid, interruption and errors for residual placeholder expansion or artifact lookups. |
| 2 · Persistence | Trace file envelopes, raw responses, decoded bytes, MIME and extension conflicts, safe names, mirrored payload removal, BYTEA, size and SHA-256, single writer, tenant routing, scoped reads, expiry and cleanup. Check atomic source ordering, retry identity, conflict rollback, publication after commit, post-commit state failure, file non-disclosure and legacy text/table fallback. Inspect startup, lazy paths, shared ORM metadata and fixtures for indirect artifact DDL. |
| 3 · Byte policy | Verify one immutable request policy, strict validation and legacy precedence. Check inclusive defaults of 8 KiB structured/text, 1 byte files, 25 MiB each, 10 artifacts and 50 MiB per result. Trace UTF-8, compact JSON, nested children and residuals, rejected siblings, streaming limits and malformed or excessive inputs. |
| 4 · Queries | Trace legacy calls and explicit list, inspect, read, search, aggregate and load. Check selector conflicts, source labels, authorization, pagination, decimal correctness, nulls, scan completion, response bytes, parser isolation, timeout and cancellation. Verify supported formats separately, including XLS versus XLSX and HEIC versus HEIF. |
| 4 · Model input | Verify omitted mode resolves in code to ON_DEMAND and AUTO is opt-in. Inspect explicit single, grouped and page-specific loads, all-or-none admission, five files and 20 MiB including existing media, wire limits, route support, checksum, reauthorization, retry, cancellation and no replay. Trace primary-model input separately from storage and deterministic extraction. |
| 5A · Agent reuse | Trace a committed ID after producer cleanup through actual AgentTool handoff, trusted parent scope, disposable child session, resumed top-level session, explicit child load and cross-scope denial. An inherited ID alone must never attach bytes. |
| 5B · Tool reuse | Follow an authorized reference through registration, generated declaration, model arguments, validation, resolution, serialization, dispatch, retries, redaction and response capture. Verify exact operation and destination permission, field, MIME, raw and complete request limits, scope, SHA-256, single encoding, unchanged recorded arguments and ordinary-string bypass. |

For every path, inspect the caller and callee, including registered entry points and downstream consumers. A helper definition, an import, a mock assertion or a documentation claim alone cannot establish reachability. Include unchanged dependencies that explain why a changed hunk is necessary. Cite repository-relative path, symbol and line range at the observed revision. Use base-side locations for deletions.

### Special check for Phase 5B

Identify the first real business consumer if one is visible. Inspect generated OpenAPI, MCP, ADK-wrapped MCP and local handlers separately. Distinguish producing an artifact, querying it for an agent and delivering its content to another business tool. Identify the exact input representation, including JSON string/Base64, native reference, structured JSON, array, multipart or raw bytes. A production registration may be outside the checkout. Report that uncertainty explicitly.

The previously reported adapter supported one opt-in generated OpenAPI JSON string field per operation using a recording transport. Verify what exists now. Do not infer that all transports must support every representation. Call something missing only when an approved requirement or actual authorized consumer needs it. Never invent a destination, enable an operation or recommend generic substitution of ID-like strings.

## D. Evaluate the business scenarios

Include all IDs below in R3. For each, identify the real entry point, observable outcome, test assertion, highest evidence available and first missing link. These are audit probes. Do not execute them.

| ID | Scenario | Observable outcome to check |
|---|---|---|
| S01 | Eligible tool returns 10,000 rows above the byte threshold | Capture follows bytes, selected rows are correct and the full table stays out of model context. Check a small below-threshold table too. |
| S02 | Tool returns a 5 MiB PDF | Original bytes round-trip through the scoped store. An eligible model receives the intended file. Evaluate these claims separately. |
| S03 | Compare November and December PDFs | ON_DEMAND can select both IDs together. AUTO stages an eligible current group. Both labeled files reach one request or neither does. Verify a denied member, an over-budget pair and no later replay. |
| S04 | Scanned image or image-only PDF | The supported primary model can receive visual input without a separate OCR service. Distinguish attachment from a correct answer about the contents. |
| S05 | Filter an Excel workbook and calculate a total | Three matching values 10.10, 20.20 and 50.00 total 80.30 despite a separate one-row display. Reject explicit aggregate pagination and incomplete scans. Check legacy behavior independently. |
| S06 | Agent A hands an ID to Agent B | B explicitly loads it in the trusted scope after A's transient state clears. No duplicate production call or automatic inheritance of bytes. |
| S07 | Tool A produces a PDF for Tool B | An approved consumer receives the correct content once on a successful attempt. A denied or corrupt reference prevents dispatch. Identify whether an actual consumer was exercised. |
| S08 | Tool A produces large JSON for Tool B | Check whether the consumer needs a structured value, selected fields or a file. Identify any mismatch with its approved schema. |
| S09 | Same-session follow-up after a later turn | Discover or select the committed ID, reauthorize it and reuse it without rerunning the producer. Check resumed-session behavior. |
| S10 | Capture disabled or tool ineligible | Existing result and delivery semantics remain intact with no artifact write or staging. |
| S11 | ID missing, expired, foreign or unauthorized | Same non-disclosing result. No unauthorized byte read, attachment or dispatch. |
| S12 | Concurrent users, parallel tools, retries and cancellation | No scope crossover, double write, incorrect file ordering, stale attachment or leaked worker. |
| S13 | Missing table or column, failed batch or failed state publication | No automatic DDL or raw body exposure. Distinguish rollback from successful commit followed by bookkeeping failure. |
| S14 | Raw or encoded content appears in tool output or a downstream echo | Inspect redaction before audit, logging, Kafka, traces, session history and final delivery. Preserve safe business fields. |

## E. Establish the smallest defensible PR

Review every changed path and the complete relevant functions. Inspect each mixed diff with context, for example `git diff --no-ext-diff --no-textconv -U3 origin/release/2026-11-R1 -- <path>`. Split independent changes inside a hunk when needed. Check registration, configuration, dynamic imports, external contracts and test coverage before recommending exclusion.

| Decision | Required justification |
|---|---|
| KEEP | Name the requirement or dependency and what would break if omitted. |
| SIMPLIFY | Show actual equivalent logic, the existing reusable symbol, behavior to preserve, affected tests and risk. |
| EXCLUDE FROM PR | Identify independent work and show why the artifact path can operate without it. Preserve it separately. |
| REMOVE | Prove an artifact change is obsolete or redundant, identify surviving behavior and coverage, and rule out supported consumers. |
| REVIEW | Identify the exact unresolved dependency, ownership question or missing external evidence. |

Use one decision per atomic change. Mark a file with multiple decisions as MIXED in the inventory and list each part separately. Count each added and removed line once. Keep unassigned lines in REVIEW. Identify prerequisite changes from other branches and explain whether they must land first. Do not recommend reverting whole mixed files.

Recheck prior cleanup conclusions only with fresh evidence. Compare legacy and reader aggregates for coercion, nulls, error timing, pagination and result shapes. Inspect existing `_apply_filters` and `_file_capture_failure_response` before claiming duplication. Check external compatibility before recommending removal of the OpenAPI constructor or classifier parameters. Review installed ADK capabilities and repository utilities only where accessible. Retain independent authorization, integrity, redaction and resource checks at distinct boundaries. Do not use line counts as deletion targets.

## F. Required final report in chat

Use the headings below in order. Fill all tables with actual findings. Use short evidence IDs to avoid repetition. Put the decision summary first and long inventories last. Every evidence ID must resolve to a source location, test assertion or identified historical report. Use “unavailable” with a reason instead of empty cells.

### R1 · Executive decision

Give separate verdicts for **functional readiness** and **PR scope readiness** using READY, NOT READY or INCONCLUSIVE. Name the highest business risk, the largest avoidable source of PR scope and the single next priority. State what evidence would change each verdict. Include the checkout, revisions, local changes, sources inspected, missing sources and whether Orchestration was accessible.

### R2 · Requirements and evidence

| Requirement ID and source | Approved behavior | Runtime path and evidence ID | Implementation status | Test and exact assertion | Strongest evidence and gap |
|---|---|---|---|---|---|

Use **Implemented**, **Partial**, **Missing**, **Unsupported by design** or **Unknown**. Give a reason for each. Keep implementation status independent from verification. Use evidence labels such as source only, test inspected, mocked unit, recording transport, ADK Runner fixture, real PostgreSQL, live provider or real business workflow. Identify historical results and revision mismatches. A test definition is not a passing execution. An inaccessible environment alone does not prove missing code.

### R3 · Business scenarios and tool support

| Scenario ID | Requirement IDs | Entry point → observable result | Evidence | First unproven or broken step | Verdict |
|---|---|---|---|---|---|

Include S01–S14. Add a separate table for each relevant adapter and representation combination.

| Adapter and representation | Actual operation and field if visible | Trusted permission and limits | Resolution and dispatch evidence | Product requirement or optional extension | Gap |
|---|---|---|---|---|---|

### R4 · Minimal artifact PR

Give the measured current tracked file count and +/− totals, then the proposed included paths and lines, independent work, proven redundant changes and unresolved scope. Separate production, tests, documentation, configuration, generated and unrelated work. Show unique path counts and avoid double-counting mixed files. A simplification estimate is separate from the measured diff. If scope is uncertain, give a confirmed subset and unresolved remainder.

### R5 · Prioritized findings

| Priority and ID | File, symbol and lines | Requirement or scenario | Observed problem and consequence | Smallest corrective action | Risk and affected tests |
|---|---|---|---|---|---|

Use P0 for release blockers, data exposure or integrity failures, P1 for required workflow gaps and P2 for maintainability. Separate confirmed defects, verification blockers, optional extensions and safe simplifications. Do not propose an implementation for an unconfirmed business requirement.

### R6 · Complete file and hunk inventory

| Path | Current lines | + / − | Category | Requirement or dependency | Decision | Evidence and consequence of omission |
|---|---:|---|---|---|---|---|

List every changed path, sorted by production additions descending, then path. Include untracked items separately. For each mixed path, add the following detail. Provide exact ranges for every proposed exclusion or removal, including in otherwise single-purpose files.

| Path and base/current hunk range | + / − | Purpose and owner | Decision | Required caller, test or reason for independence |
|---|---|---|---|---|

### R7 · Verification gaps and next actions

| Evidence source or suite | Revision and prior outcome | What it proves | What remains unverified | Next command or manual check | Prerequisite and pass condition |
|---|---|---|---|---|---|

State that no tests were run during this audit. Distinguish skipped, failed, blocked and never exercised. Identify the smallest next checks for the manually provisioned integration database, actual two-file model comparison, real downstream registration and Orchestration environment. Use repository-supported commands where discoverable. Close with a ranked sequence of actions, each tied to a finding and an observable acceptance criterion.

### R8 · Compliance and reconciliation

Before sending, correct missing rows and arithmetic. Report each check as PASS, PARTIAL or BLOCKED with counts and evidence. Do not mark a check PASS merely because it was attempted.

- [ ] Initial and final read-only Git status compared in every inspected repository. Report drift without undoing it.
- [ ] Changed paths reviewed / discovered. Missing paths named. Category additions and deletions reconcile separately to Git with any variance explained.
- [ ] Mixed files fully attributed / mixed files found. Unresolved paths and +/− lines listed. Prior 57 unrelated and 23 mixed paths accounted for where identifiable.
- [ ] Requirements traced / identified, by phase. Missing source documents and unresolved product decisions listed.
- [ ] Scenario rows present / 14. Every scenario has an evidence level and first gap or supported outcome.
- [ ] All exclusion, removal and simplification recommendations have caller evidence and risks. All evidence IDs resolve.
- [ ] Real database, provider and consumer evidence separated from simulated and historical results. No changes or external actions performed.

Finish with **AUDIT COMPLETE** only if all required sections and inventories are present and reconciled. A complete audit may still find the implementation unready. Otherwise use **AUDIT PARTIAL** and list exactly which checks, paths or sources remain outstanding.

If the response is long, use numbered chat parts with compact tables and stable IDs. Do not omit files with “etc.” or replace the report with a summary. If a hard response limit prevents completion, state the last completed row, remaining sections and exact next row to resume. Never claim completion for a truncated report.
