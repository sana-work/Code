# Phase 6 — Simplified artifact service and end-to-end validation

**Complete Copilot implementation instructions · Agent Executor · ARCH-54577**

Use this standalone brief for Phase 6. It replaces the earlier hardening plan and simplified draft. Where earlier phases conflict with the five settings below, follow this document. Implement the changes, run the checks and return one evidence report. Keep Orchestration unchanged.

**Goal.** Save qualifying tool results once. Retrieve the content the user needs through the agent’s existing model pipeline. Keep a saved result available even when a model cannot process it.

**Generator files are read-only.** Inspect and reuse the existing Claude, Gemini and Stellar generators. Make all artifact-specific changes upstream in Executor. Verify zero generator edits in section 6G.

## Expected behavior

1. When capture is enabled, files always qualify. Capture ordinary results at 8 KiB or more, or when a recognized table contains at least 50 data rows. Both thresholds are configurable. Keep other values inline.
2. Give the agent a compact description and a durable reference. Let the user’s question determine whether the agent needs the description, a specific answer or the full original.
3. Use the agent’s existing model and ordinary input path. A failure to attach, parse or process a result leaves the saved original available.

**Example.** A tool returns two statements and a small JSON status. Save both files, keep the status inline and return references. In `ON_DEMAND`, “Which files came back?” needs only the receipt. “Compare both statements in full” loads both IDs together. In `AUTO`, include both files on the next eligible model call. If delivery fails, retain both IDs and explain the failure. Never rerun the producing tool to recover the files.

### Implementation sequence

1. Verify the checkout and inspect the database test prerequisites in 6E. Run an early database baseline if available.
2. Resolve the five settings and simplify capture, retrieval and delivery in 6A.
3. Exercise fixed agents, resumed sessions and downstream reuse in 6B–6C.
4. Run the local checks and business scenarios in 6D. Reuse evidence across checks.
5. Complete the available database and live checks in 6E–6F. Always finish with 6G. If a target is unavailable, record the blocker and continue independent work.

## Working baseline

Use the December 6, 2026 clean-branch audit as a starting point. Verify each finding against the checkout before editing. Follow repository instructions and use the existing Python environment and test conventions.

| Item | Audit reference |
|---|---|
| Executor branch | `feature/ARCH-54577-Artifact_Callback_Platform_Generic-clean` |
| Audited Executor HEAD | `8489676` |
| December Executor release | `980c079648e6cd5ead5d164b96758b2c6609b40c` |
| December to audited HEAD | 49 paths, +13,003 / −52. Includes 24 production files, 24 test files and one lifecycle document. |
| Orchestration | Matches the December release. Keep source and configuration unchanged. |
| Prior unit run | 1,295 passed, 1 skipped, 34 warnings. Historical evidence only. |
| External evidence | Eight PostgreSQL tests were defined. The audit ran none. The model and OpenAPI evidence used recording doubles. |

Run these read-only checks from the Executor root. Use equivalent repository commands if necessary.

```sh
git status --short --branch
git rev-parse HEAD
git rev-parse --verify 980c079648e6cd5ead5d164b96758b2c6609b40c
git diff --stat 980c079648e6cd5ead5d164b96758b2c6609b40c HEAD
git diff --stat
git diff --cached --stat
```

- Confirm the December release ref and its relationship to HEAD. If HEAD has advanced on the intended branch, record the new revision and use current symbols and tests. If the base object is unavailable, use a verified equivalent local release ref or report the comparison as blocked. Never silently substitute November. If the checkout is unrelated, pause edits and identify the mismatch.
- Preserve pre-existing changes, including audit documents. Do not reset, switch branches, revert release changes, stage, commit, push or deploy. Keep generated evidence outside the tracked diff.
- Use the December comparison for scope and the starting worktree for Phase 6 attribution. Do not reapply the old 114-path removal list. If reporting file lengths, count physical lines from the same revision and distinguish them from Git additions. No line-count target.
- Locate the actual capture callback, tool factory, effective session binding, store queries, reader process, model broker, generated OpenAPI adapter and logging sinks. Treat audit line numbers as hints. For each defect, reproduce the failing behavior where feasible. When an existing test proves correct behavior, reuse it and leave production code unchanged.

## Five settings for use cases and agents

Use the same optional metadata fields at use-case and agent scope. Resolve each field independently for the current agent. An explicit agent value wins over the use-case value, then the default applies. A partial nested override inherits other fields. Preserve explicit `false` and `0`. Mandatory privacy and tenant controls always apply. Resolve once per agent invocation, reuse on retries and never mutate shared config.

| Setting | Default | Effect |
|---|---|---|
| `enable_artifact_capture` | Preserve current platform default | When false, forward the normal result without new writes or automatic attachment. Neither mode enables capture or grants access. |
| `artifact_capture_limits.default_min_bytes` | 8192 (8 KiB) | Capture ordinary text and structured data at or above this size. Zero captures every completed value. Files bypass this minimum. |
| `artifact_capture_limits.min_table_rows` | 50 data rows | Capture a recognized table when its row count reaches this value, even below the byte threshold. Set `3` to restore the earlier three-row trigger. |
| `artifact_input_mode` | `ON_DEMAND` | Return references and let the agent request content. `AUTO` includes newly committed files together on the next ordinary model request. Both modes support explicit retrieval. |
| `artifact_capture_limits.max_artifact_bytes` | No artifact-service maximum when omitted at both levels | Optional explicit per-artifact storage cap. A value of 26214400 applies a 25 MiB limit only where configured. Never use it as a model attachment limit. |

### Use-case example

```json
{
  "enable_artifact_capture": true,
  "artifact_input_mode": "ON_DEMAND",
  "artifact_capture_limits": {
    "default_min_bytes": 8192,
    "min_table_rows": 50
  }
}
```

### Agent override for document comparison

```json
{"artifact_input_mode": "AUTO"}
```

This agent inherits capture enablement and both thresholds. An agent that needs every small result saved can override just `artifact_capture_limits.default_min_bytes` to `0`. A use case that explicitly needs a storage cap can set `max_artifact_bytes` inside the same limits object. No new configuration is required.

### Agent override for the earlier three-row trigger

```json
{"artifact_capture_limits": {"min_table_rows": 3}}
```

This agent inherits the 8 KiB byte threshold and `ON_DEMAND`. A small three-row table qualifies. A two-row table also qualifies if it reaches 8 KiB. Other agents keep the 50-row use-case threshold.

### Agent override with an explicit storage cap

```json
{
  "artifact_input_mode": "AUTO",
  "artifact_capture_limits": {
    "default_min_bytes": 4096,
    "max_artifact_bytes": 26214400
  }
}
```

With the use-case example above, this agent inherits enabled capture and the 50-row threshold. It captures ordinary results at 4 KiB or tables at 50 rows, whichever condition is met. Its explicit 25 MiB cap still applies. Other agents inherit 8 KiB and 50 rows with no artifact-service maximum.

Use strict validation on supplied values. Accept a nonnegative integer byte minimum, a positive integer row threshold and an optional positive integer byte maximum. Reject booleans, fractions and numeric strings. Compare the byte maximum only with byte sizes. Reject contradictory effective byte bounds and unknown modes through existing configuration validation. Resolve inheritance from explicitly supplied fields before applying defaults. A legacy schema’s injected 25 MiB default must not become an explicit cap. Check persisted values separately and flag ambiguous materialized defaults for review. Do not rewrite stored configuration automatically.

### Capture decision

For enabled business outputs, use inclusive **OR** logic. Apply any explicit storage maximum after determining eligibility. A qualifying output produces one artifact even when both triggers match.

```python
qualifies = (
    is_file
    or size_bytes >= default_min_bytes
    or (is_table and data_row_count >= min_table_rows)
)
```

Reuse the existing table classifier. Count actual data rows in each recognized table before preview or pagination. Exclude headers, metadata and advertised totals from other pages. Do not add unrelated tables together or treat arbitrary arrays as tables. A nested table can qualify on its own. Preserve source order and avoid duplicating captured rows in a parent artifact. Files such as CSV and XLSX qualify without opening them to count rows.

| Result with default settings | Decision | Reason |
|---|---|---|
| 49 rows, 5 KiB | Inline | Both thresholds missed |
| 50 rows, 5 KiB | Capture | Row threshold met |
| 2 rows, 8 KiB | Capture | Byte threshold met |
| 50 rows, 8 KiB | Capture once | Both thresholds met |
| 100 scalar values, 1 KiB | Inline | Ordinary array below byte threshold |
| 2 KiB PDF | Capture | File bypasses both minimums |

### What reaches the model

- **No trigger met** — pass the ordinary value unchanged, with no artifact write or extra call.
- **Either threshold met** — store once and return a compact description or safe preview with a reference. Both modes keep large text and structured results queryable.
- **Files** — always attempt capture, including tiny and zero-byte files. Apply only an explicitly configured maximum and genuine platform constraints. A file is never inlined as raw Base64 because it is small.
- **Explicit cap exceeded** — equality is allowed. Above the cap, return a safe capture failure identifying the affected output, preserve the existing group atomicity contract and never claim unsaved content is available. Never bypass the cap by sending the raw result to the model.
- **AUTO delivery** — include the current committed file group in source order once. Never attach old references automatically, attach a silent subset, or create an extra generation for a fixed agent. A rejected group remains stored for an explicit later request.

## 6A · Simplify the existing service

Use the existing callback, store, readers, query tool and request pipeline. Keep each decision in its owning module. Do not add an artifact service process, provider registry, second query tool, extra model call, configuration fields beyond the five above or database schema changes.

### 1. Save once at the common tool boundary

Start at `ArtifactCapturePlugin.after_tool_callback`. Trace one call for each actual tool path, including configured MCP, ADK-wrapped MCP, generated OpenAPI, local/custom and business built-ins, with normal and fixed agents. Remove producer-type allowlists. Where a path bypasses the callback, reuse the same capture function at its nearest completed-result boundary. Test exactly one write per qualifying logical output across wrappers and retries.

- Handle scalars, text, JSON, lists, tables, files and mixed results. Measure text by UTF-8 byte length and structured data by its existing compact UTF-8 JSON encoding. Extract files first. Apply the OR rule to recognized tables and measure the remaining ordinary result once, excluding any table already selected. Exclude file encodings and generated references from that size. Preserve false, zero, empty values and explicit null. Distinguish a returned null from no completed result. Keep thrown exceptions, credentials and transport internals out of artifacts.
- Use existing typed envelopes. Save one original per distinct output position, preserve order and meaningful accompanying data, and avoid storing mirrored copies of the same SDK part. Preserve original file bytes, names, media types and integrity metadata. Store unknown binary formats as opaque files. Never require a reader or model to recognize the file before saving it.
- Exclude the artifact service’s own retrieval and internal control operations to prevent recursion. A wrapper that merely forwards an existing reference must not duplicate the original. Leave business inputs, deterministic fixed-agent handoffs and ordinary delivery contracts intact.
- Replace scattered size decisions with the single policy above. Remove the hardcoded 25 MiB ceiling, 10-item and 50 MiB combined gates and separate file minimum. Trace early exits in adapters, normalization, traversal and persistence. Preserve independent platform transport controls. Never silently truncate an original.
- Decide capture without consulting model names, input mode, file readers or model request budgets. Respect the effective enablement switch and mandatory data-handling exclusions.
- Reuse the existing scoped, idempotent store and commit before publishing a usable reference. Preserve atomic group writes. If a file or mixed-batch write fails, distinguish “tool completed, result could not be saved” from tool failure. Return a safe error, no fabricated ID and no raw-file fallback. Do not repeat a side-effecting call.

### 2. Let the query determine how much to return

Keep one existing `query_artifact` entry point. Reuse its existing operations and argument names. Avoid a new query language, mode setting, keyword router or separate summarization model.

| User intent | What the agent receives |
|---|---|
| “What did the tool return?” | Use the inline value or compact receipt with ID, type, name, size, available counts and a short safe preview where appropriate. |
| “Summarize this report.” | Use the existing reader for relevant content or the original via the normal attachment path. The selected agent writes the summary. State when only part of the source was available. |
| “What is the total for December?” | Use the existing filter and aggregate operation. Return the exact result and source ID. Never label a partial scan as a complete total. |
| “Read the whole result” or “Compare both originals.” | Resolve the requested IDs in order. Deliver complete text or structured data through the normal content path and original files through the normal attachment path. Never silently substitute a preview or omit a selected file. |

Keep the initial receipt cheap. Metadata reads must omit payload columns and avoid lazy loading. A filename and size describe a file. They cannot support a summary of its contents. In ON_DEMAND, use the existing query tool for explicit selection. In AUTO, reuse files already staged for this generation to avoid attaching a second copy. No extra model call solely to classify intent or create a receipt.

### 3. Hand off to the model already selected (F-07)

Locate `claude_generator.py`, `gemini_generator.py` and `stellar_generator.py` or their actual equivalents via runtime registration. Record each resolved path, existing callable and initial worktree file hash before editing. If a route uses an SDK directly, trace that entry point. Do not create missing generator files, edit existing generators, patch their methods, copy provider conversion logic or add parallel provider wrappers.

Trace how a normal user-supplied attachment reaches the selected agent. Feed an authorized saved file through that same interface, with its original MIME and name. Reuse existing request assembly, conversion and error handling. Make no second model choice.

- Remove model-name substring checks, provider-specific branches, duplicate MIME tables, the five-file and 20 MiB artifact-only gates, and artifact-specific token or wire estimators. Keep limits genuinely owned by the shared adapter or platform. Do not add Claude, Gemini or Stellar code to the artifact service.
- Allow the existing adapter or provider to report an unsupported format or oversized request. If normal uploads work but saved files fail, correct the artifact handoff before it enters the shared pipeline. If normal uploads also fail or the generator silently drops content, report the route and format as unsupported or blocked with the observed evidence. Leave the generator unchanged and continue other checks. Never switch models, inject Base64 into prompt text, blindly retry a rejected request or claim full processing after failure.
- Keep selected bytes transient. Preserve the user’s existing attachments. Clear staged data on completion, cancellation and failure. Do not automatically resend files on later turns. A fixed agent can hand off a reference without an extra generation.
- A parser timeout, unsupported format or expansion limit affects only that read. It must never prevent capture or delete an original. Retain isolated parsing and bounded decompression. Avoid avoidable whole-file copies and eager Base64 conversions. Use existing streaming support where available.

### 4. Preserve failure and delivery contracts

Preserve exact file bytes, MIME, size, SHA-256, trusted ownership, expiry, write ordering and retry identity. Validate file size on decoded bytes. A failed recognized file or mixed batch must never expose the original bytes. Preserve the existing legacy text/table-only fallback for genuine classifier or storage failures where documented. An explicit policy rejection must never trigger that fallback. After a successful commit, a state-update failure must preserve valid references.

Keep ordinary HTTP, SSE, Kafka and hybrid delivery intact. Never reconstruct full artifacts in the final-response layer. Protect logs and history at every sink, including callbacks that execute before capture.

### 5. Remove obsolete complexity safely

Work from the December release comparison on the clean branch. Record starting status and protect unrelated edits. Inspect the actual symbols before deleting anything.

| Existing area | Simplification |
|---|---|
| Capture policy, classifier, feature flags and metadata | Keep one enablement decision, one inclusive byte-or-row decision and an optional explicit maximum. Remove redundant gates and unused validators. |
| Model input and request wiring | Collapse duplicate routing and admission logic into the normal attachment handoff. Keep only the request-local selection and cleanup actually needed. |
| Existing configuration | Retain both modes and the override rules above. Check existing configurations for retired fields. Preserve deserialization where needed and report changed behavior. Keep authorization, cleanup, parser protection and model limits with their existing owners. |
| Readers, query tool and store | Keep useful query operations, scoped authorization, expiry, integrity and cleanup. Remove duplicate checks only after verifying their callers. |
| Downstream business-tool input | Leave existing opt-in resolution and destination permissions intact. Capturing any tool’s output never grants another tool permission to receive it. No new consumer registration is needed for this change. |

Keep the existing PostgreSQL schema manually managed. No runtime or test DDL. A single PostgreSQL field has a [documented physical size limit](https://www.postgresql.org/docs/current/limits.html). Check the actual driver and transport path. If an existing approved large-object or blob path is available, reuse it for content beyond the existing store’s capacity. Otherwise report the precise unresolved storage boundary. Never claim unlimited storage, save a truncated file as complete or introduce new infrastructure without a concrete requirement.

### 6. Verify the remaining audit findings

Treat these checks as internal safeguards. They introduce no additional agent-facing settings. Apply fixes only where the current checkout demonstrates a gap.

#### F-04 · Keep payloads out of metadata reads

In `artifact_pg_store.py`, inspect the SQL emitted by metadata discovery, list, authorization, group admission and retry lookups. A mock that counts calls to `get_file_bytes` cannot detect an ORM query that already loaded `file_data`.

1. Select only the columns each metadata operation needs. Preserve existing scope and expiry predicates, ordering and return contracts. Avoid implicit lazy loads during mapping or serialization.
2. Complete group authorization and any existing shared preflight checks available from metadata before fetching any member payload. Keep authorized content reads on the existing scoped path. Preserve the integrity check when bytes are used.
3. Assert the selected columns and subsequent statements through the existing SQL inspection mechanism. Capture statement structure only. A group denied during metadata preflight must cause zero payload reads, including when the last member fails. A permitted explicit load must return the expected bytes.
4. Distinguish metadata inspection from content inspection that genuinely needs a file. Align lifecycle documentation with verified SQL behavior.

#### F-03 · Protect cleanup errors

Trace `session_cleanup_service.py` through the admin route. Replace any exposed exception text with the existing safe error contract. Preserve the failure status, useful counts and cancellation behavior. Keep diagnostics sanitized and correlated through existing logging.

Inject a synthetic database exception containing a distinctive schema name, SQL text and secret marker. Assert that the response and ordinary logs contain none of them. Verify success, empty cleanup and failure. Do not broaden deletion criteria or change authentication.

#### F-05 · Bound DOCX and XLSX expansion

In `artifact_readers.py`, enforce the documented **100 MiB expanded data limit per call** inside the isolated reader before unbounded extraction or parsing. Use the existing byte budget for both formats. Check individual entries and aggregate expansion, account for actual decompressed bytes and prevent a parser from bypassing the bound. Declared archive sizes alone are insufficient. Avoid holding a second expanded copy in memory.

Test exact limit, one byte over, many individually small members crossing the total, corrupt input, timeout and cancellation. Use small fixtures with a reduced test budget where practical and assert the production default independently. A rejected read returns a bounded error, no partial aggregate and no surviving worker. Preserve normal valid reads and existing concurrency limits.

#### F-08 · Protect downstream echoes without corrupting responses

Trace the generated OpenAPI response and exception paths before logging, tracing, session storage, capture and delivery. Exercise reflected raw and Base64 values in the body and any response headers that reach those sinks. Check a short value that also occurs in unrelated business text. Prefer omitting unnecessary sensitive fields or headers at the existing boundary. Avoid broad substring replacement that damages unrelated values.

Use synthetic markers to prove that success, rejection, downstream error and retry paths emit no sensitive echoes. Preserve legitimate returned files for the ordinary capture path. Verify that an unrelated operation and a direct-string call retain existing behavior. Record any untested sink explicitly.

**F-09** is optional. Remove only an extra final blank line in files already touched when appropriate. Leave unrelated whitespace alone.

## 6B · Prove fixed-agent and session behavior

**F-02** — preserve eligible fixed-agent capture and allow a deterministic producer to hand a compact reference to an authorized downstream consumer. A fixed agent with no next model step requires no extra model invocation. Do not inject a query tool into every fixed agent or silently disable capture.

- Follow `tool_factory.py`, `main.py`, the actual fixed-agent runner and the downstream caller. Test through factory construction and execution with capture enabled and disabled. Check that normal eligible agents receive the supported query tool as configured.
- If the fixed workflow has no consumer able to use the reference, document the exact configuration and first failed step. If the expected final output is ambiguous, mark that workflow as an owner decision. Keep unrelated fixed workflows unchanged.
- Deliberately make the payload session ID differ from the runtime session ID. Trace capture, query, model load and OpenAPI resolution through their real builders. Verify that all use the same trusted effective artifact scope for the intended workflow. Test a legitimate resumed session and an unrelated session with the same reference.
- If a mismatch reproduces, correct it where trusted scope is established and propagated. Never retry a failed lookup against a second session, weaken ownership predicates or equate unrelated in-memory sessions. A new session without trusted resume identity must be denied.

## 6C · Exercise both reuse paths through the Executor

**Agent A to Agent B.** Use the actual ADK Runner and registered tools with a recording model. Start with an empty isolated store. A invokes an eligible producer exactly once. Let the real callback commit and publish a compact reference. Clear request-local buffers, create a newer capture with a different marker and have B select the original ID through trusted parent scope. Verify explicit query and load, correct original content and no duplicate producer call. Repeat through a fresh Executor context using legitimate persisted resume state. Inherited IDs alone must add zero parts in either mode. Deny a foreign consumer, use case or session and an expired ID without revealing existence.

**Tool A to Tool B.** Pass the reference from a real capture to the generated OpenAPI builder through the existing trusted `ToolMetadata.artifact_inputs` registration path. Use a test-only recording transport for local tests. Verify the exact approved operation, destination, JSON string field, permitted agent, MIME, raw size and serialized request size. Decode the outbound field once and compare with source bytes. The original recorded arguments must retain the reference. A normal direct string must cause zero artifact lookups.

Test missing identity under an agent restriction, unregistered binding, wrong field or destination, foreign scope, expiry, corruption and oversize. Assert zero disallowed dispatches. For an existing permitted retry, rebuild from clean arguments, reauthorize and recheck integrity. Revoke access between attempts and prove no second send. Preserve the existing operation’s retry and idempotency rules. Never introduce a retry for a side-effecting operation.

## 6D · Verify the simplified behavior

Extend the closest existing tests. Replace tests that enforce retired policies with positive cases. Keep independent authorization, integrity, retry and isolation coverage.

| Check | Required observation |
|---|---|
| Every producer | Exercise each reachable business-tool family and both agent types. One capture per qualifying output. Internal retrieval produces no new artifact. |
| Byte threshold | Test 8191, 8192 and 8193 bytes for UTF-8 text and compact JSON, including multibyte characters. A zero byte threshold captures tiny values, false, zero and empty results. Test mixed files and small inline status. |
| Row threshold | Use tables below 8192 bytes with 49, 50 and 51 data rows. Expect inline, capture and capture. Repeat with an agent override of 3 at 2, 3 and 4 rows. Verify the next agent still uses 50. |
| Independent triggers | Verify a two-row table at 8192 bytes qualifies, both conditions together cause one write, and a row-qualified table exceeding an explicit cap fails safely. Check a header, nested table, ordinary array and a paginated result with a larger advertised total. |
| Row validation | Omission inherits the configured value or defaults to 50. Reject zero, negative, boolean, fractional and string row thresholds. Verify both input modes make the same capture decision. |
| Configuration | Verify omitted defaults, partial agent inheritance, explicit false and zero overrides, invalid inputs, concurrent agents with different overrides and no configuration leakage. |
| Files and optional cap | With no cap, save tiny, empty and unknown files, a file over 25 MiB, and a group over 10 items and 50 MiB. With an explicit 25 MiB cap test exactly at and one byte above the cap. Verify original bytes and order. Separate simulated checks from database writes. |
| Modes | Use the same producer for both modes. Assert identical persistence, zero unsolicited attachments in ON_DEMAND and one complete current group in AUTO. Explicit retrieval works in both. Verify disabled capture, rejection, retries, no later replay and no extra fixed-agent generation. |
| Query selection | A listing fetches no file payload. A targeted query returns the expected answer. A full request receives all selected content, including text beyond the preview. A content summary uses actual content. |
| Model independence | Parameterize the available Claude, Gemini, Stellar and other configured routes. Compare saved-file delivery with a direct upload on the same route. Check the actual outbound representation with a recording transport. Report any unavailable or unsupported route individually. |
| Rejection after storage | Simulate a provider size error, unsupported type and parser failure. The original remains readable by ID, the producer runs once and the next turn receives no automatic replay. |
| Scope and durability | Capture with different payload and runtime IDs. An authorized child and resumed session can retrieve the original after transient state clears. Foreign and expired requests disclose nothing. No fallback lookup across sessions. |
| Failure and privacy | Rollback publishes no ID. Retry creates no duplicate. Synthetic sensitive bytes stay out of logs, traces, session history and ordinary delivery. |

### Business acceptance matrix

Use this matrix as the final checklist. Reuse existing evidence where it covers the exact case. One workflow can satisfy multiple rows. Record a separate verdict for each row and identify the strongest boundary actually exercised.

| ID | Acceptance condition |
|---|---|
| S01 | Generate exactly 10,000 deterministic rows. Capture once, return a compact reference, retrieve a known late row and verify a full expected total. No full table enters the ordinary model result on successful capture. |
| S02 | Generate a valid PDF of exactly 5,242,880 bytes. Compare length and SHA-256 at capture, scoped PostgreSQL retrieval and authorized model-part assembly. Report each boundary separately. |
| S03 | Two distinct labeled PDFs reach one eligible request exactly once each, or neither when one fails admission. No automatic replay next turn. Separate live and recording evidence. |
| S04 | Use a synthetic image or image-only PDF with a known visible value absent from prompts, filenames and metadata. Verify the live answer against that value. |
| S05 | Filter a spreadsheet and obtain the exact Decimal total 80.30 from 10.10, 20.20 and 50.00 even with display limit one. A stopped scan returns no partial total. Compare null and coercion behavior where legacy and explicit contracts overlap. |
| S06 | Complete the A-to-B Runner workflow in 6C, including producer cleanup and explicit child load. |
| S07 | Complete the OpenAPI flow in 6C. Record the approved destination check in 6F separately. |
| S08 | Distinguish an allowed JSON file encoded into a string field from structured JSON substitution. Keep structured objects, arrays, multipart, raw bytes and new MCP/local consumers outside this phase. Record unresolved product fit. |
| S09 | Resume a legitimate later turn, rediscover and reauthorize the selected ID, then explicitly load it. No inherited payload or producer rerun. |
| S10 | Through an ordinary entry point, disabled capture and excluded internal operations keep prior results and cause zero artifact writes. Check unrelated OpenAPI responses for regressions. |
| S11 | Missing, expired and foreign references have equivalent safe external results. No unauthorized payload reads or dispatch. |
| S12 | Concurrent duplicates, conflicts, retry and cancellation preserve one logical write, isolate requests and release workers and buffers. Verify real database concurrency separately. |
| S13 | Failed batches publish no new references. A post-commit state error preserves committed references. Simulate a missing table without dropping anything. No DDL or raw file fallback. |
| S14 | Inspect synthetic markers across audit logs, traces, headers, history, Kafka events and final delivery. Distinguish actual sink checks from simulated ones. |

## 6E · Verify the manually provisioned PostgreSQL contract

**F-01 is the first release verification priority.** The operator manages the schema manually. Use only an approved dedicated non-production database with the existing table and indexes. No application or test DDL, migrations, automatic provisioning, truncation or broad cleanup.

1. Inspect the integration fixtures before running. Confirm the target is isolated, the test records are uniquely owned, cleanup is narrowly scoped and the existing secret mechanism supplies `ARTIFACT_IT_PG_URL`. Never print the URL, credentials, certificate contents or payloads.
2. Verify the test connection uses the repository-approved TLS setup. If a missing CA path becomes the literal string `None`, reproduce it and correct the test setup using approved trust configuration. Do not disable certificate verification. Report missing credentials or trust material as an environment blocker.
3. Run the existing suite from the Executor root in the supported environment.

```sh
python -m pytest tests/integration/test_artifact_pg_store_real_postgres.py -q -rs
```

4. Require all eight audited cases to pass with zero skips and no failures. If collection has changed, reconcile test names and prove equivalent coverage. Count additional cases separately. Verify schema and index compatibility, byte fidelity, durability, scoped and expired reads, rollback, retries and concurrent writes against actual assertions. List any uncovered condition.
5. Confirm test-owned rows were cleaned up even after failures. If a schema mismatch exists, report the expected and observed contract safely for the operator. Leave the database schema untouched. A URL-gated skip, mock or connection failure cannot close F-01.

## 6F · Validate approved external integrations

Use synthetic documents only. Run each live check solely with explicit authorization for its specific non-production target and existing credentials. A configured secret alone grants no permission. Never change production configuration, discover endpoints by guessing, or send customer files. If unavailable, finish local checks and report the exact missing input.

| Check | Procedure and pass condition |
|---|---|
| Live model | Use the approved route with two labeled synthetic PDFs containing distinct known values. Request a comparison. Verify both values, labels and expected difference, one copy of each file in the intended request and no automatic replay on a follow-up. Run the S04 visual check separately. Keep only sanitized evidence. |
| F-06 downstream consumer | Check approved runtime registration because a repository search may miss dynamic configuration. Obtain the actual operation, permitted destination and agent, field, MIME, limits, retry policy and safe test procedure. Use an approved existing binding or an explicitly authorized staging-only registration. Verify one allowed receipt and a denied case with zero sends. Use recording transport for fault injection unless live retry testing is specifically authorized and safe. |
| Delivery | Run existing relevant regression checks in a supported environment. Report package or import failures separately. Leave Orchestration source unchanged. |

If no business consumer is identified, report **Phase 5B adapter verified locally** only when its tests passed, and **business integration blocked**. Never promote the fixture operation to production. Restore any authorized temporary staging setting to its recorded prior value and verify restoration. No rollout is part of this task.

## 6G · Run regressions and return the evidence

Run focused tests after each correction. Run the complete Executor unit suite on the final worktree. Use repository equivalents if the active environment requires them.

```sh
python -m pytest tests/unit -q -rs
git diff --check
git diff --cached --check
git diff --check 980c079648e6cd5ead5d164b96758b2c6609b40c HEAD
git status --short --branch
```

**Generator verification.** Compare the final worktree hashes and staged, unstaged and untracked status of all resolved generator paths with the starting snapshot. Check for newly introduced provider modules too. Preserve any pre-existing user changes. Report each route, reused entry point, direct-upload versus saved-file result and whether the generator stayed unchanged. Phase 6 requires zero generator edits attributable to this task.

Review the final worktree against December as well as the starting state. Separate baseline warnings from new warnings. Inspect untracked files explicitly. Record the tested HEAD, whether local edits were present, and a reproducible identifier for the tested diff or CI run. Keep any sanitized test reports outside the PR. Never attribute results from a modified checkout to an unmodified commit.

Include the removed rules, retained safeguards and before/after production and test diff sizes. Return one concise completion report in the Copilot response. Include the following sections.

1. **Decision.** State PR scope, local regression status, real PostgreSQL status, live model status, Phase 5B business status and overall functional readiness separately.
2. **Changes.** For F-01 through F-09 give the observed behavior, file and symbol, smallest change or reason for leaving it unchanged, test name and remaining risk. Separate owner decisions from implementation defects.
3. **Scenarios.** For S01 through S14 give status, strongest evidence, observed result and first unverified step. Use PASS, FAIL, BLOCKED or PARTIAL. Use OUT OF SCOPE only for explicitly excluded behavior. Label evidence as static, unit, Runner, recording transport, real PostgreSQL, live provider or approved consumer.
4. **Execution.** List sanitized commands, revision, passed, failed and skipped counts, skip reasons, cleanup status and pre-existing failures. Explain any material change in test collection.
5. **Remaining actions.** For each blocked check, name the missing input, responsible role, exact next check and measurable pass condition. Include any unresolved fixed-agent behavior and the smallest required consumer registration details.

**Release decision.** keep full functional readiness at **NOT READY** while required fixes fail, the fixed-agent workflow remains unresolved, or required database, provider or consumer evidence is absent. Report a narrower verified capability separately if appropriate. A deliberate product deferral must identify the excluded workflow and owner decision. Never infer a pass from a completed audit, a test definition, a skipped suite or a recording double.
