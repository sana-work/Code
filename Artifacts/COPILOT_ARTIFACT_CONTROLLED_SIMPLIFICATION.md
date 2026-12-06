# Copilot implementation guide | Artifact cleanup across Phases 1–5B
Follow the attached implementation document completely. Implement all applicable simplifications across Phases 1–5B. Keep the implementation generic, lightweight and maintainable. PostgreSQL schema management is strictly manual. Preserve existing functionality, security and test coverage. Run all applicable tests and provide the actual before-and-after code reduction report. Do not introduce additional functionality or unnecessary complexity.

**Implement the changes in Agent Executor, run the relevant tests, and return the evidence in chat.** The read-only audit is complete. Use its findings to locate code, then verify each finding against the current checkout. This is a maintenance task. The only intended runtime behavior change is removal of automatic artifact schema management.

**Database decision confirmed by the owner.** The PostgreSQL artifact table has already been updated manually. People responsible for the database create and update the schema manually in every environment. Executor may use the existing schema for authorized data operations only. This decision supersedes earlier instructions about automatic creation, migrations or schema repair. Do not ask again who owns the schema.

## 1. Scope and order

Work in the Agent Executor repository on the artifact feature branch. Leave Agentic Orchestration unchanged. Keep all changes local and unstaged. Preserve existing edits and untracked files. Do not reset, stash, switch branches, commit, push, install packages or reformat unrelated code.

| Order | Target | Authorized work | Audit estimate for net lines saved | Main risk |
|---|---|---|---|---|
| 1 | `artifact_pg_store.py`, related wiring, tests and lifecycle documentation | Remove automatic artifact schema provisioning and obsolete migration assumptions | Measure after editing | Losing necessary initialization or database coverage |
| 2 | `query_artifact_tool.py` | Share equivalent table operations while retaining separate contracts | 90–150 production, 20–40 test | Changed results or error timing |
| 3 | `artifact_capture_plugin.py` | Consolidate repeated failure response construction | 15–30 production | Leaking payloads or losing committed IDs |
| 4 | `test_executor_changed_lines.py` | Share OpenAPI setup and parameterize equivalent cases | 80–130 test | Weakening an assertion or masking a dispatch |
| 5 | `open_api_tool_builder.py` | Investigate the alternate constructor and remove only proven dead code | 25–40 production, conditional | Breaking dynamic or external construction |
| 6 | `artifact_classifier.py` | Investigate legacy row and character arguments and preserve compatibility | 25–40 production, conditional | Breaking older callers |

These ranges came from the audit. They are estimates, never deletion quotas. Prefer a smaller change when sharing more logic would introduce flags, branches, wrappers or unclear control flow. If an item is already resolved or unsafe, record why and continue with independent items.

### Establish the baseline before editing

1. Confirm the repository and branch. The audit used `feature/ARCH-54577-Artifact_Callback_Platform_Generic`, HEAD `77bbb1b`, and release `aca96ac`. Record the actual revisions. Do not assume a newer HEAD still contains the same duplication.
2. Inspect the commands below or their equivalents. Record existing edits in each target file, including staged changes. If an existing edit overlaps a proposed change, preserve it and isolate your work. Leave uncertain hunks untouched.
3. Locate the actual functions, callers, registered tools, models, tests and fixtures by symbol. Check the repository's test runner and installed ADK version. Inspect database fixtures **before** running any tests. Exclude any path that could run schema changes until it is corrected.
4. Run safe focused tests before each change to establish behavior. Record failures and skips. Reuse existing tests wherever possible. Add a small targeted case only when an important behavior lacks evidence.

```sh
git status --short --branch --untracked-files=all
git rev-parse HEAD
git rev-parse --verify origin/release/2026-11-R1
git merge-base origin/release/2026-11-R1 HEAD
git diff --numstat origin/release/2026-11-R1
git diff --cached --numstat
git diff --numstat
git diff --numstat HEAD
```

The audit reported **114 tracked paths, +17,505 / −145**. The older +17,514 figure remains unexplained. The audit attributed 5,141 additions to 15 artifact production files and 6,057 to 17 test files. Another 189 were documentation, 2 configuration, 3,815 unrelated and 2,301 mixed. Keep the untracked audit brief separate. Do not spend this task trying to reproduce the missing nine lines.

**Review the 23 mixed files by hunk.** Identify artifact changes by caller and purpose before editing. Pay particular attention to test dispatch, metadata, startup, dependency wiring, session cleanup, tool registration and logging. Leave unrelated callbacks, authentication, Stellar, deployment files, lockfiles and general framework code untouched. Do not treat all 2,301 mixed additions as production code or cleanup opportunities.

## 2. Enforce manual PostgreSQL schema ownership

### Trace and remove provisioning

- Start at `ArtifactPGStore._init_db`. Follow startup, dependency injection, lazy initialization, first read/write, retry, cleanup and shutdown. Search for `create_all`, `drop_all`, table and index creation, raw DDL, schema helpers, migration runners and ORM hooks. Check whether a shared metadata registration indirectly includes the artifact table.
- Remove artifact-specific calls that create, alter, drop or repair schemas, tables, columns, constraints or indexes. Check both fresh and existing database paths. Never execute DDL to find out whether it works.
- If initialization only creates schema objects, remove the redundant private method and its artifact-only call sites. If it also configures routing, connections, session factories, locks, readiness or disposal, keep those duties intact. Remove a flag or lock only if every use served the deleted provisioning path. Avoid empty methods and compatibility stubs.
- Preserve SQLAlchemy table mappings and model declarations used for SQL generation and data access. Where shared initialization exists, isolate the artifact-specific registration or invocation with the smallest safe existing mechanism. Never disable provisioning for unrelated tables. If separation requires changing unrelated behavior, report the exact caller and leave that portion unresolved.
- Do not introduce SQL files, migrations, runtime toggles, configuration keys, database privileges, startup schema scanners or a replacement provisioning service. Do not recreate `001_add_artifact_idempotency_key.sql` or `002_add_artifact_file_payload.sql`. Preserve any existing operator-owned assets.

### Preserve runtime behavior

Keep the current trusted schema routing, connection lifecycle and transaction boundaries. Retain exact decoded file bytes, safe filename, canonical MIME, size, SHA-256, ownership, expiry and stable source order. Preserve the existing JSON representation for non-file data and the file-row compatibility contract.

| Situation | Required behavior |
|---|---|
| Table exists and matches the mapping | Normal authorized inserts, reads and expiry cleanup succeed with data-operation permissions alone. |
| Table, column, index or constraint is missing or incompatible | On an affected operation, use the existing bounded database failure path. Never attempt repair, redirect to another schema or claim a successful write. Do not add a preflight query to every operation. |
| Same retry identity and checksum | Reuse the committed ID. A conflicting checksum must fail the batch without partial new references. |
| Missing schema during file capture | Expose no file body, SQL, credentials or database details. Return the existing safe failure result. Keep the legacy text/table-only fallback where it already applies. |
| Bookkeeping fails after commit | Preserve committed references and report the state failure separately. No duplicate write or false rollback claim. |
| Expiry cleanup fails | Preserve existing isolation, retry and error handling. Never widen deletion scope or perform schema work. |

### Correct tests and documentation

1. Inspect `test_artifact_pg_store_real_postgres.py`, store unit tests, wiring tests, shared fixtures and teardown. Remove dependencies on missing migration scripts and automatic provisioning. Replace obsolete migration expectations with checks of the actual pre-provisioned schema or equivalent runtime guarantees. Map each retired assertion to its replacement or explain why the behavior was retired.
2. Use a recording fake or the existing SQL inspection mechanism to prove initialization, first operation, retry and cleanup issue **zero artifact DDL**. Simulate missing-table and missing-column errors there. Do not damage a real table to test error handling.
3. Run real database tests only with an authorized, dedicated, manually provisioned integration database identified by `ARTIFACT_IT_PG_URL`. Never print the URL. Use isolated test identities, rollback where compatible, and narrowly scoped cleanup of test-owned rows only. Do not create even temporary schemas, truncate tables, remove other data or run a global expiry sweep on a shared database.
4. If the integration database is unavailable, report the gated cases as skipped and continue offline checks. If a configured test database is incompatible, report the mismatch and the affected tests. Do not hide it with a blanket skip or generate SQL. Verify exact byte round trips, scoped denial, expiry, idempotent retries and atomic rollback where available.
5. Update only relevant paragraphs of `docs/artifact-lifecycle.md`. State manual ownership, the schema prerequisites implied by the actual mapping, the integration-test prerequisite and the failure behavior. Remove stale claims that Executor creates the table or that absent migration files are required. Manual completion reported by the owner does not establish an integration-test pass.

## 3. Consolidate table queries without changing contracts

Inspect `_execute_reader_operation`, `_compute_reader_table_aggregate`, `_query_table_rows` and `_compute_aggregate` in `query_artifact_tool.py`. Compare native tables, file-backed tables and calls with no explicit operation before extracting anything.

1. Trace validation, authorization, row selection, filtering, projection, aggregation, pagination and response formatting. Identify which steps happen before a payload read and which require parsed content.
2. Share only identical calculations using the simplest existing private function or a small local helper. Keep source parsing, type conversion, legacy numbering, source labels, error precedence and result formatting at their current boundaries. Avoid a new query engine, strategy hierarchy, wrapper class or mode flags.
3. Preserve filter-before-aggregate behavior, exact decimal arithmetic, null handling, matched and counted rows, numeric formatting and all existing aggregate operators. Keep explicit aggregate pagination rejection separate from legacy behavior. Preserve streaming and scan limits. Do not materialize a second full table to share logic.
4. Keep metadata-only paths free of payload reads. Preserve authorization before reading and reauthorization where required. Maintain bounded response serialization, stable cursor progress, literal search and existing incomplete-result indicators.

**Acceptance examples** — use the existing native-table and reader fixtures. Keep expected values independent of the implementation.

| Case | Expected evidence |
|---|---|
| Three matching debits of 10.10, 20.20 and 50.00 plus an excluded credit | Explicit sum is 80.30 with three matching rows. A separate one-row display request cannot change that total. |
| Explicit aggregate supplied with pagination | Existing bounded validation error. Compare the operation-less call against its own baseline. |
| Empty result, nulls, invalid numeric input, unknown filter or column | Each source retains its established result or error, including when validation happens. |
| Projected and filtered worksheet rows | Preserve physical sheet positions, header handling, source metadata, offsets and ordering. |
| Scan limit, cancellation or timeout before completion | No partial number presented as a complete aggregate. Preserve worker cleanup and bounded failures. |
| Missing, expired or foreign reference | Same non-disclosing result. No unauthorized payload read. |

Run the existing query-tool and artifact-content-query suites. Compare exact response keys, values, types, error codes, ordering and access counts. If the two implementations diverge, retain separate behavior and share a smaller calculation.

## 4. Simplify capture failures

In `ArtifactCapturePlugin._persist_artifacts`, compare repeated result dictionaries field by field. Use one private result builder only if it removes genuine repetition and remains easier to read. Keep decisions at their original call sites. Do not combine normalization, budgeting, persistence, publication or retry handling.

- Preserve the exact difference between absent fields, empty lists and null values. Keep bounded reason codes and safe business context. Never return raw bytes, mirrored Base64, database exceptions or a fabricated ID.
- Verify disabled and ineligible results remain unchanged. Verify invalid files, missing identity, unavailable storage, checksum conflict, rollback and internal text/table failures independently.
- A rejected candidate consumes no budget. A later eligible sibling can still be saved. An atomic storage failure publishes zero new references. A failure after commit retains committed IDs.
- Run capture plugin, classifier, normalization, policy, wiring, store and logger regressions. Compare the resulting payloads and number of store calls with the baseline.

## 5. Reduce repeated OpenAPI test setup

Inspect the artifact-specific cases in `TestOpenApiToolBuilderLambda` in `test_executor_changed_lines.py`. Keep other tests in that mixed file unchanged. Reuse the nearest existing setup for metadata, authorized scope, store and recording transport. Give each case fresh mutable state.

| Case ID | Assertions to preserve |
|---|---|
| `ok` | Correct registered operation and field, exact decoded bytes, one Base64 encoding, expected dispatch count and unchanged recorded arguments |
| `denied` | Generic denial, zero payload reads for inaccessible metadata, zero dispatches |
| `integrity` | Wrong size and wrong checksum each prevent dispatch |
| `encoded-limit` | Complete serialized request fits at the inclusive boundary and fails above it. Preserve separate raw-byte checks. |
| `redaction` | Reflected raw or encoded bodies cannot leak through returned data, errors, callbacks, audit, Kafka or logs covered by existing tests |

Parameterize cases only where setup, action and assertion structure are equivalent. Use descriptive case IDs. If a single test needs a long conditional tree, share setup and retain separate tests. Preserve independent concurrency, builder registration, raw XLSX response, ordinary JSON, direct-string bypass and retry-authorization tests. Keep recording-transport assertions and existing end-to-end boundaries. Do not replace them with helper mocks.

## 6. Apply the two compatibility checks independently

| Candidate | Required evidence before removal | If evidence is incomplete |
|---|---|---|
| `ArtifactAwareRestApiTool` constructor | Trace direct instantiation, imports and re-exports, subclasses, registries, dynamic factories, external consumers, deserialization and the installed ADK construction path. Verify initialization and generated tool behavior through existing tests. | Keep the constructor. State what remains unknown. |
| Legacy arguments to `classify_tool_result` | Check positional and keyword use, aliases, wrappers, external integrations, public API commitments and existing tests. Confirm all supported production callers use the byte policy and no supported caller needs the old signature. | Keep the signature and its compatibility tests. Do not add new deprecation machinery. |

A repository search with zero direct calls is insufficient evidence of external compatibility. Move tests to policy objects only when they test current byte behavior. Keep tests that intentionally cover a supported legacy contract.

The audit reported `google-adk` 2.15.1 and a path through `OpenAPIToolset._parse`, class reassignment, `RestApiTool._prepare_request_params` and `RestApiTool.call`. Verify the installed version and source locally. Keep the existing ADK parsing and transport work. Do not upgrade ADK, redesign class construction, add monkey patches or replace local authorization with framework defaults. Report any supported public alternative separately if adopting it would broaden scope.

## 7. Regression boundaries for every change

| Area | Behavior that must survive |
|---|---|
| Phase 1 | Executor owns capture through the existing after-tool callback. Orchestration, HTTP, SSE, Kafka, hybrid delivery and final-answer behavior stay unchanged. No placeholder expansion or new response attachment. |
| Phase 2 | One store writer, original bytes, validated file type, scoped metadata and byte reads, expiry, ordered atomic writes and idempotency. |
| Phase 3 | One request-local capture policy. Defaults remain 8 KiB for structured/text, 1 byte for files, 25 MiB per artifact, 10 artifacts and 50 MiB per result. Preserve inclusive limits, legacy file overrides, streaming checks and disjoint extraction. |
| Phase 4 | Omitted `artifact_input_mode` resolves to `ON_DEMAND` in code. Preserve `AUTO`, list/load, PDF subsets, inspect/read/search/aggregate, existing media accounting, five files and 20 MiB combined, all-or-none attachment, clean retries and no replay. Keep reader isolation, deadlines, cancellation, concurrency and response limits. |
| Phase 5A | Nested agents use trusted parent workflow scope. Resumed top-level calls use their effective session. An inherited ID alone never attaches bytes. Explicit loads require authorization. |
| Phase 5B | Trusted `artifact_inputs` stays default-off for one registered generated OpenAPI JSON string field. Preserve operation, field, destination, MIME, integrity, raw and encoded limits, retry checks and redaction. Ordinary strings cause zero artifact lookups. No new MCP, multipart, list or local-tool support. |

Do not collapse checks that run at different times or protect different resources. Reuse existing shared calculations for size, checksum, Base64 sizing, trusted session selection and policy defaults. Do not add a second implementation, new use-case settings, services, dependencies, caches, OCR, model calls or new capabilities.

## 8. Verify and report the actual result

1. Run each affected focused suite after its change. Then run the full available Phase 1–5B regression set, OpenAPI and tool-factory tests, ADK handoff and model-input tests, and the full Executor suite using repository conventions. Check database fixtures before including integration tests.
2. Run available Orchestration delivery regressions without editing that repository. Report any A2A dependency problem separately. Distinguish mocked or recorded transport, real PostgreSQL, live provider and production business-consumer evidence. Do not initiate live dispatches for this cleanup.
3. Run `git diff --check`, inspect the final diff and repeat the initial status and line-count checks. Preserve existing line endings. Exclude pre-existing changes from your own totals. If attribution is uncertain, disclose it. Do not add overlapping suite counts or Git comparisons.
4. Fix regressions introduced by this work within scope. If a consolidation cannot preserve behavior, withdraw only your own affected edits and retain the original path. Continue other safe items. Never weaken assertions, suppress errors, relax limits or hide failing cases to obtain a green run.

### Return this report in Copilot chat

Start with the implemented changes and any remaining blockers. Include these two populated tables.

| File and symbol | Before / after physical lines | Added / removed by this task | Change or reason retained | Risk and evidence |
|---|---:|---:|---|---|

| Suite or check | Command executed | Passed / failed / skipped | What it proves or why blocked |
|---|---|---:|---|

Close with separate net changes for production, tests, documentation and configuration. Explain any coverage change, including retired migration assumptions. Confirm whether artifact DDL is absent from runtime and integration fixtures, how that was checked, whether a real database was exercised, and which compatibility decisions remain open. Report unresolved mixed hunks and any unrelated changes preserved.

**Finish after the report.** Leave a small working-tree diff for review. Do not generate a second audit document, migration, patch file or new roadmap.
