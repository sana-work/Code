# Phase 6 — Artifact functional hardening and end-to-end validation

**Copilot implementation instructions · Agent Executor · ARCH-54577**

Implement the smallest corrections needed to make the existing artifact workflows reliable. Start with a focused reproduction, edit the owning code, run the relevant tests and report evidence. Continue through every independent step in this brief. A missing database, provider or consumer blocks only the checks that depend on it.

**The key acceptance test** is a single tool execution that produces an artifact, followed by an authorized consumer retrieving the correct content after the producer’s temporary state is gone. A denied consumer must receive no content and cause no outbound dispatch.

## 1. Establish the working baseline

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
- Locate the actual capture callback, tool factory, effective session binding, store queries, reader process, model broker, generated OpenAPI adapter and logging sinks. Treat audit line numbers as hints. For each defect, show the failing behavior first. When an existing test proves correct behavior, reuse it and leave production code unchanged.

## 2. Preserve the existing contracts

| Boundary | Required behavior |
|---|---|
| Capture | Keep one decision in `ArtifactCapturePlugin.after_tool_callback` for successful eligible configured MCP and generated OpenAPI results. Preserve agent overrides, fixed and normal agents, disabled bypass and internal-tool exclusions. |
| Persistence | Store exact original bytes, MIME, size and SHA-256. Keep ordered atomic writes, retry identity, ownership, expiry and publication after commit. A post-commit state error must preserve committed references. |
| Failure | Recognized file failures on an enabled path return a bounded safe result. Never expose original bytes or invent a reference after rollback. Preserve the legacy text/table-only failure policy. Flag any observed large-data exposure separately. |
| Capture budgets | Keep inclusive defaults of 8 KiB for UTF-8 text or compact structured data and 1 byte for files. Preserve 25 MiB per artifact, 10 artifacts and 50 MiB combined per tool result, subject to stricter existing limits. |
| Query | Preserve legacy calls and explicit list, inspect, read, search, aggregate and load. Keep bounded responses, stable selectors, scoped authorization and exact Decimal totals. |
| Model input | Omitted `artifact_input_mode` resolves to `ON_DEMAND`. Only explicit `AUTO` can stage the current committed group for the next eligible model step. Count existing media toward five files and 20 MiB decoded, plus stricter route and wire limits. Preserve user media on rejection. |
| Reuse | A reference identifies content. Authority comes from trusted runtime identity, consumer, use case, session and expiry checks. Never accept a model-supplied owner or session as authority. |
| Delivery | Preserve ordinary HTTP, SSE, Kafka and hybrid response contracts. Keep artifact bytes out of persistent model history, event streams and final response reconstruction. |

Keep the existing owners, settings and schemas. Extend the nearest tests with synthetic fixtures. Avoid new services, flags, provider registries, dependencies, migration files, generic adapter frameworks, extra OCR or LLM calls and broad formatting changes. Update `docs/artifact-lifecycle.md` only where verified behavior or operator instructions need correction.

## 3. Execute in this order

Check PostgreSQL availability at the start using section 6E. If the approved test environment is ready, run the baseline integration suite early and repeat it on the final changes. Continue 6A–6D while external checks are blocked. Run the live checks in 6F only when their prerequisites hold. Always finish with 6G.

### 6A · Correct demonstrated defects

#### F-04 · Keep payloads out of metadata reads

In `artifact_pg_store.py`, inspect the SQL emitted by metadata discovery, list, authorization, group admission and retry lookups. A mock that counts calls to `get_file_bytes` cannot detect an ORM query that already loaded `file_data`.

1. Select only the columns each metadata operation needs. Preserve existing scope and expiry predicates, ordering and return contracts. Avoid implicit lazy loads during mapping or serialization.
2. Complete group authorization and limit checks before fetching any member payload. Keep authorized content reads on the existing scoped path. Preserve the integrity check when bytes are used.
3. Assert the selected columns and subsequent statements through the existing SQL inspection mechanism. Capture statement structure only. A denied or over-budget group must cause zero payload reads, including when the last member fails. A permitted explicit load must return the expected bytes.
4. Distinguish metadata inspection from content inspection that genuinely needs a file. Align lifecycle documentation with verified SQL behavior.

#### F-03 · Protect cleanup errors

Trace `session_cleanup_service.py` through the admin route. Replace any exposed exception text with the existing safe error contract. Preserve the failure status, useful counts and cancellation behavior. Keep diagnostics sanitized and correlated through existing logging.

Inject a synthetic database exception containing a distinctive schema name, SQL text and secret marker. Assert that the response and ordinary logs contain none of them. Verify success, empty cleanup and failure. Do not broaden deletion criteria or change authentication.

#### F-05 · Bound DOCX and XLSX expansion

In `artifact_readers.py`, enforce the documented **100 MiB expanded data limit per call** inside the isolated reader before unbounded extraction or parsing. Use the existing byte budget for both formats. Check individual entries and aggregate expansion, account for actual decompressed bytes and prevent a parser from bypassing the bound. Declared archive sizes alone are insufficient. Avoid holding a second expanded copy in memory.

Test exact limit, one byte over, many individually small members crossing the total, corrupt input, timeout and cancellation. Use small fixtures with a reduced test budget where practical and assert the production default independently. A rejected read returns a bounded error, no partial aggregate and no surviving worker. Preserve normal valid reads and existing concurrency limits.

#### F-07 · Admit only supported model inputs

Trace the resolved model route and the installed adapter in `artifact_model_input.py`. Reuse trusted route capabilities and explicit supported MIME types. A model name containing `gemini` or a MIME beginning with `image/` alone cannot establish support. Where capability is unknown, decline the artifact load safely and preserve the compact references. Do not expand provider support in this phase.

Test one supported PDF and image, an unsupported image subtype, a misleading model alias, a route that drops native parts and a mixed group with one unsupported member. Assert all-or-none attachment, an actionable safe reason and unchanged existing user parts. Retest count, decoded size, wire overhead and stricter route constraints.

#### F-08 · Protect downstream echoes without corrupting responses

Trace the generated OpenAPI response and exception paths before logging, tracing, session storage, capture and delivery. Exercise reflected raw and Base64 values in the body and any response headers that reach those sinks. Check a short value that also occurs in unrelated business text. Prefer omitting unnecessary sensitive fields or headers at the existing boundary. Avoid broad substring replacement that damages unrelated values.

Use synthetic markers to prove that success, rejection, downstream error and retry paths emit no sensitive echoes. Preserve legitimate returned files for the ordinary capture path. Verify that an unrelated operation and a direct-string call retain existing behavior. Record any untested sink explicitly.

**F-09** is optional. Remove only an extra final blank line in files already touched when appropriate. Leave unrelated whitespace alone.

### 6B · Prove fixed-agent and session behavior

**F-02 working decision** — preserve eligible fixed-agent capture and allow a deterministic producer to hand a compact reference to an authorized downstream consumer. A fixed agent with no next model step requires no extra model invocation. Do not inject a query tool into every fixed agent or silently disable capture.

- Follow `tool_factory.py`, `main.py`, the actual fixed-agent runner and the downstream caller. Test through factory construction and execution with capture enabled and disabled. Check that normal eligible agents receive the supported query tool as configured.
- If the fixed workflow has no consumer able to use the reference, document the exact configuration and first failed step. If the expected final output is ambiguous, mark that workflow as an owner decision. Keep unrelated fixed workflows unchanged.
- Deliberately make the payload session ID differ from the runtime session ID. Trace capture, query, model load and OpenAPI resolution through their real builders. Verify that all use the same trusted effective artifact scope for the intended workflow. Test a legitimate resumed session and an unrelated session with the same reference.
- If a mismatch reproduces, correct it where trusted scope is established and propagated. Never retry a failed lookup against a second session, weaken ownership predicates or equate unrelated in-memory sessions. A new session without trusted resume identity must be denied.

### 6C · Exercise both reuse paths through the Executor

**Agent A to Agent B.** Use the actual ADK Runner and registered tools with a recording model. Start with an empty isolated store. A invokes an eligible producer exactly once. Let the real callback commit and publish a compact reference. Clear request-local buffers, create a newer capture with a different marker and have B select the original ID through trusted parent scope. Verify explicit query and load, correct original content and no duplicate producer call. Repeat through a fresh Executor context using legitimate persisted resume state. Inherited IDs alone must add zero parts in either mode. Deny a foreign consumer, use case or session and an expired ID without revealing existence.

**Tool A to Tool B.** Pass the reference from a real capture to the generated OpenAPI builder through the existing trusted `ToolMetadata.artifact_inputs` registration path. Use a test-only recording transport for local tests. Verify the exact approved operation, destination, JSON string field, permitted agent, MIME, raw size and serialized request size. Decode the outbound field once and compare with source bytes. The original recorded arguments must retain the reference. A normal direct string must cause zero artifact lookups.

Test missing identity under an agent restriction, unregistered binding, wrong field or destination, foreign scope, expiry, corruption and oversize. Assert zero disallowed dispatches. For an existing permitted retry, rebuild from clean arguments, reauthorize and recheck integrity. Revoke access between attempts and prove no second send. Preserve the existing operation’s retry and idempotency rules. Never introduce a retry for a side-effecting operation.

### 6D · Close the scenario gaps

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
| S10 | Through an ordinary entry point, disabled and ineligible tools keep prior results and cause zero artifact writes. Check unrelated OpenAPI responses for regressions. |
| S11 | Missing, expired and foreign references have equivalent safe external results. No unauthorized payload reads or dispatch. |
| S12 | Concurrent duplicates, conflicts, retry and cancellation preserve one logical write, isolate requests and release workers and buffers. Verify real database concurrency separately. |
| S13 | Failed batches publish no new references. A post-commit state error preserves committed references. Simulate a missing table without dropping anything. No DDL or raw file fallback. |
| S14 | Inspect synthetic markers across audit logs, traces, headers, history, Kafka events and final delivery. Distinguish actual sink checks from simulated ones. |

### 6E · Verify the manually provisioned PostgreSQL contract

**F-01 is the first release verification priority.** The operator manages the schema manually. Use only an approved dedicated non-production database with the existing table and indexes. No application or test DDL, migrations, automatic provisioning, truncation or broad cleanup.

1. Inspect the integration fixtures before running. Confirm the target is isolated, the test records are uniquely owned, cleanup is narrowly scoped and the existing secret mechanism supplies `ARTIFACT_IT_PG_URL`. Never print the URL, credentials, certificate contents or payloads.
2. Verify the test connection uses the repository-approved TLS setup. If a missing CA path becomes the literal string `None`, reproduce it and correct the test setup using approved trust configuration. Do not disable certificate verification. Report missing credentials or trust material as an environment blocker.
3. Run the existing suite from the Executor root in the supported environment.

```sh
python -m pytest tests/integration/test_artifact_pg_store_real_postgres.py -q -rs
```

4. Require all eight audited cases to pass with zero skips and no failures. If collection has changed, reconcile test names and prove equivalent coverage. Count additional cases separately. Verify schema and index compatibility, byte fidelity, durability, scoped and expired reads, rollback, retries and concurrent writes against actual assertions. List any uncovered condition.
5. Confirm test-owned rows were cleaned up even after failures. If a schema mismatch exists, report the expected and observed contract safely for the operator. Leave the database schema untouched. A URL-gated skip, mock or connection failure cannot close F-01.

### 6F · Validate approved external integrations

Use synthetic documents only. Run each live check solely with explicit authorization for its specific non-production target and existing credentials. A configured secret alone grants no permission. Never change production configuration, discover endpoints by guessing, or send customer files. If unavailable, finish local checks and report the exact missing input.

| Check | Procedure and pass condition |
|---|---|
| Live model | Use the approved route with two labeled synthetic PDFs containing distinct known values. Request a comparison. Verify both values, labels and expected difference, one copy of each file in the intended request and no automatic replay on a follow-up. Run the S04 visual check separately. Keep only sanitized evidence. |
| F-06 downstream consumer | Check approved runtime registration because a repository search may miss dynamic configuration. Obtain the actual operation, permitted destination and agent, field, MIME, limits, retry policy and safe test procedure. Use an approved existing binding or an explicitly authorized staging-only registration. Verify one allowed receipt and a denied case with zero sends. Use recording transport for fault injection unless live retry testing is specifically authorized and safe. |
| Delivery | Run existing relevant regression checks in a supported environment. Report package or import failures separately. Leave Orchestration source unchanged. |

If no business consumer is identified, report **Phase 5B adapter verified locally** only when its tests passed, and **business integration blocked**. Never promote the fixture operation to production. Restore any authorized temporary staging setting to its recorded prior value and verify restoration. No rollout is part of this task.

### 6G · Run regressions and return the evidence

Run focused tests after each correction. Run the complete Executor unit suite on the final worktree. Use repository equivalents if the active environment requires them.

```sh
python -m pytest tests/unit -q -rs
git diff --check
git diff --cached --check
git diff --check 980c079648e6cd5ead5d164b96758b2c6609b40c HEAD
git status --short --branch
```

Review the final worktree against December as well as the starting state. Separate baseline warnings from new warnings. Inspect untracked files explicitly. Record the tested HEAD, whether local edits were present, and a reproducible identifier for the tested diff or CI run. Keep any sanitized test reports outside the PR. Never attribute results from a modified checkout to an unmodified commit.

Return one concise completion report in the Copilot response. Include the following sections.

1. **Decision.** State PR scope, local regression status, real PostgreSQL status, live model status, Phase 5B business status and overall functional readiness separately.
2. **Changes.** For F-01 through F-09 give the observed behavior, file and symbol, smallest change or reason for leaving it unchanged, test name and remaining risk. Separate owner decisions from implementation defects.
3. **Scenarios.** For S01 through S14 give status, strongest evidence, observed result and first unverified step. Use PASS, FAIL, BLOCKED or PARTIAL. Use OUT OF SCOPE only for explicitly excluded behavior. Label evidence as static, unit, Runner, recording transport, real PostgreSQL, live provider or approved consumer.
4. **Execution.** List sanitized commands, revision, passed, failed and skipped counts, skip reasons, cleanup status and pre-existing failures. Explain any material change in test collection.
5. **Remaining actions.** For each blocked check, name the missing input, responsible role, exact next check and measurable pass condition. Include any unresolved fixed-agent behavior and the smallest required consumer registration details.

**Release decision:** keep full functional readiness at **NOT READY** while required fixes fail, the fixed-agent workflow remains unresolved, or required database, provider or consumer evidence is absent. Report a narrower verified capability separately if appropriate. A deliberate product deferral must identify the excluded workflow and owner decision. Never infer a pass from a completed audit, a test definition, a skipped suite or a recording double.
