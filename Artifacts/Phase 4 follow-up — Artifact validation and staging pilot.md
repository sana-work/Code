# Phase 4 follow-up — Artifact validation and staging pilot

Use this checklist for Phase 4 verification. Phase 5 covers artifact reuse across agents and tool calls.

**Copilot instructions for Agent Executor**

Verify Phase 4 first. Run the optional staging pilot only when explicitly authorized for that environment. Document review and local tests alone do not authorize a configuration change or a live provider call. Work from the current feature branch and `docs/artifact-lifecycle.md`. Use existing test runners, approved staging routes, synthetic data and the current configuration path. Fix only defects demonstrated by these checks. Reuse the two existing modes and the current PostgreSQL store, capture callback, request broker and `query_artifact` tool.

The Phase 4 report recorded 1,470 Executor tests passed, 14 skipped and 61 Orchestration delivery tests passed. Thirteen PostgreSQL tests were skipped because `ARTIFACT_IT_PG_URL` was unset. A recording model verified request assembly in a simulated run. Confirm the current branch and rerun relevant checks. Record real database results and live model results only when those targets have actually been exercised.

## 1. Confirm the Phases 1–3 cleanup

- Identify the artifact changes against the actual feature base and include relevant working-tree edits. Review removed legacy response expansion, capture normalization and shared byte-budget logic. Identify exact files or symbols removed or simplified, the callers checked and the regressions that protect them.
- If cleanup is still pending, remove only redundancy demonstrated by the diff and caller checks. Verify plugin registrations and configuration references before treating code as unused. Preserve separate checks that protect different boundaries, such as the OpenAPI streaming cap and the shared capture budget.
- Run the affected tests before and after any cleanup. Report pre-existing failures and skips separately. If no safe deletion is justified, report that finding. Keep cleanup limited to artifact code and keep edits focused on observed issues.

### Regression checks before the pilot

Run the existing Phase 3 and Phase 4 acceptance suites and map each group below to test names and observed outcomes. Reuse coverage before adding any test. Keep Orchestration read-only. Avoid unrelated cleanup, new infrastructure, configuration keys, readers or dependency upgrades.

| Area | What to verify |
|---|---|
| Capture | Test eligible MCP and generated OpenAPI calls, exclusions, disabled capture, normal and fixed agents. Check 8,191/8,192/8,193 UTF-8 bytes, compact JSON, multibyte text, nested residuals, file minimum, 25 MiB per artifact, 10 artifacts and 50 MiB combined at and beyond each default maximum. Confirm stricter overrides, mirrored content deduplication and valid siblings after rejection. |
| Failure handling | Check malformed Base64, invalid JSON values, streaming limits, rollback and post-commit state failure. Recognized files remain redacted on failure. Verify the documented text/table-only fail-open exception separately and report the context-size risk. Preserve existing behavior during this review. |
| Input modes | Test omitted and explicit `ON_DEMAND`, `AUTO`, invalid values and disabled capture. Verify same-call and reverse-order parallel pairs, prior-turn discovery, ordered batch loads, duplicate selections, PDF page ranges and unsupported routes. A fixed agent gets no extra generation. |
| Request limits | With a capable recording route, check five versus six files and 20 MiB versus one byte over, counting existing user media. Check wire limits independently. Missing, unauthorized, expired, corrupt or unsupported members prevent the entire required group from attaching. Preserve user media. |
| Queries | Exercise legacy calls plus `list`, `inspect`, `read`, `search`, `aggregate` and `load` where supported. Verify selectors, pagination, byte caps, scanned PDFs, parser limits and unavailable readers. The Phase 4 November debit fixture sums to 80.30 across three matches. A one-row display cap must not restrict the sum. Reject explicit pagination on aggregate and omit the total on interrupted scans. |
| Lifecycle and delivery | Verify retry, cancellation, timeout, concurrent sessions, cleanup and no replay. Check redaction of raw files, Base64, extracted data and signed URLs in logs and traces. Exercise unchanged HTTP, SSE, Kafka and hybrid paths. No recursive capture, placeholders or automatic response attachments. |

## 2. Run the real PostgreSQL integration suite

Use a disposable database compatible with the deployment and the repository’s normal migration or fixture setup. Inspect the fixtures for their database requirements before starting. Set `ARTIFACT_IT_PG_URL` through the existing local or CI secret mechanism. Use the repository’s test environment and select the existing `test_artifact_pg_store_real_postgres.py` suite. Record the command with the variable name visible and its value omitted.

| Check | Expected evidence |
|---|---|
| Original bytes | Capture an MCP PDF and a generated OpenAPI XLSX through the real callback. Include one file over 2 MiB. Query from a fresh authorized invocation in the same session. Compare bytes, length and SHA-256, verify workbook rows and assert zero payload reads for metadata. |
| Ownership and expiry | Foreign consumer, use-case or session reads and expired artifacts are rejected through the scoped store. Model-facing calls return the existing generic inaccessible-artifact result. |
| Batch and retry behavior | An unsuccessful batch leaves no partially committed artifacts. Same-key/same-checksum retries reuse the ID. A checksum conflict rolls back the batch. A state-update failure after commit preserves committed IDs without rewriting. Check migration and fresh-schema parity using existing fixtures. |
| Test outcome | Record passed, failed and skipped counts. Confirm the tests skipped previously for a missing URL now execute. Explain any remaining skip. |

Use existing coverage first. Add a focused test only if a specific behavior above is missing. If a database is unavailable, record the PostgreSQL check as blocked and continue independent checks.

## 3. Verify live delivery with two synthetic PDFs

When authorized, use an approved staging model route and an existing or disposable staging MCP or OpenAPI tool that can return two small PDFs in one model step. Keep the answer facts inside the PDF bodies. Record the exact provider, model ID, route and SDK versions. Verify support for multimodal tool responses using that exact route.

Create one-page PDFs with distinct facts. For example, November could contain reference `K7-M4` and total `1450.00`, and December could contain reference `Q2-R9` and total `1275.00`. Ask the agent for both references, both totals and the change from November to December. The expected result is a decrease of `175.00`. Keep expected values out of the prompt, filenames, tool metadata and prior conversation. Use fresh sessions for the mode comparison.

| Case | Expected outcome |
|---|---|
| `AUTO` | With capture enabled and `artifact_input_mode` set to `AUTO`, both labeled files reach the same live request. The answer uses both facts and reports the correct difference. The agent completes this path without an explicit `load` call or a separate inference to select the files. |
| Default `ON_DEMAND` | With the mode key omitted, the first model request after capture contains references only. One explicit `query_artifact(operation="load", artifact_ids=[...])` stages both files for the next request. The answer uses both, and the original tool runs only as needed for the initial capture. |
| Combined budget exceeded | Use a pair that fits the capture limits and exceeds the effective model input budget together. Both can be stored. The request contains neither PDF, preserves the metadata and reports a bounded reason. Reuse a recording-model or adapter test for this negative case to avoid submitting oversized payloads to the provider. |
| Request isolation | Send an unrelated follow-up in the same session. Previously attached PDF parts stay out of its outbound request. Capture references remain available for a later explicit load. |

Rule out alternate evidence paths such as a text reader or a second fetch. An accurate answer alone cannot prove native PDF delivery. Use the existing safe telemetry or test hooks to confirm part counts, source labels, tool calls and request order. Keep bytes, Base64, credentials and extracted document text out of persistent logs and audit payloads. Record request construction and the answer check as separate evidence. If a live route is unavailable, record **live provider blocked** and keep the simulated results labeled accordingly.

## 4. Pilot one staging use case

For an authorized pilot, start only after the targeted regressions, real PostgreSQL checks and live model comparison pass. Record the prior staging configuration. For one document-comparison use case with capture already enabled, set `artifact_input_mode` to `AUTO` using the existing config mechanism. Use the existing request and error metrics to compare successful attachments, rejected groups, request latency and unexpected tool retries against the `ON_DEMAND` baseline.

Stop on unexplained rejections, partial or incorrect comparisons, data exposure or request failures. Restore the prior setting on exit, including after a successful trial, unless retention was authorized. Check for concurrent changes before restoring. If previously omitted, remove the key. Verify the original mode in a fresh request and confirm explicit loading still works.

Track XLS and HEIC independently of the PDF pilot. Run real format-specific fixtures where available. Keep each unverified until a content query succeeds. Check the full Orchestration suite against its existing A2A SDK issue and record its current status. Keep changes within the artifact scope.

## 5. Report the outcome

Run the full Executor suite, focused regressions, available integration suites and affected delivery tests. Review the final diff including new files and run `git diff --check`. Summarize the branch revision, files cleaned up or fixed, exact test commands, pass/fail/skip counts, live model route and the test evidence for both modes. Include the staging configuration change and rollback result if exercised. Do not add focused counts to a full suite that includes them. Use **passed**, **failed**, **skipped**, **blocked** or **not run** for each verification item and give the precise reason for a blocker. Update the existing lifecycle documentation only where verification status or supported behavior changed.
