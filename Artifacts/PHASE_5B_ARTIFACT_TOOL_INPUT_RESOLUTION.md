# Phase 5B — Reuse saved artifacts as tool inputs

**Copilot implementation instructions · Agent Executor**

Implement the smallest change that lets a later business tool consume a saved artifact through its existing input contract. Prove the path through registration and dispatch. A successful `query_artifact` call proves agent access only. Phase 5B succeeds when the intended consumer receives the correct content without rerunning the producing tool.

## 1. Establish the actual gap

The previous run reported working nested `AgentTool` handoffs and no compatible registered consumer. Check the current branch, generated schemas and available runtime registrations before editing. A repository search alone cannot establish what a dynamically configured deployment registers.

1. Record the revision, working tree and relevant baseline test results. Preserve unrelated edits.
2. Trace a captured ID from `ArtifactCapturePlugin.after_tool_callback` through the committed `ArtifactPGStore` row. Locate the trusted scope resolution used by `query_artifact_tool.py`. Follow local, MCP and generated OpenAPI calls from the model-facing schema to the handler or outgoing request. Check where validation, logging and retries occur.
3. For each viable consumer, identify the registered operation, exact input field, accepted representation, cardinality, destination permission and effective limits. Check existing tool builders, including `tool_builder.py` and `open_api_tool_builder.py` where present. Confirm actual paths before editing.

| Finding | Action |
|---|---|
| An existing binding works | Demonstrate it with the current tests. Add only missing regression coverage. |
| A trusted registration declares a compatible input and authorizes artifact use | Implement the missing binding at the narrowest existing invocation boundary. Keep the downstream schema intact. |
| No production consumer is available, but the existing registration path supports an explicit opt-in | Register a test-only consumer through that path. Exercise the real Executor and adapter against a recording handler or transport. Implement only the minimal reusable binding exercised by these tests. Keep production operations unchanged by default. |
| No trusted declaration mechanism or compatible adapter exists | Demonstrate the gap with a focused contract test where feasible. Identify the smallest specific registration or adapter change needed. Do not invent a production destination, grant permission or install a global argument rewriter. Continue independent tests. |

Report the last two cases as **production consumer unverified** or **blocked**, as applicable. Do not stop at “no registered tool” when a real adapter can be exercised safely with a fixture.

## 2. Define exactly what the model can send

Reuse the repository’s existing reference convention if one exists. Otherwise use the following proposed convention only for explicitly enabled fields. A trusted registration must bind the exact tool and field to the expected content type and permitted destination. An arbitrary remote schema, tool description or model-supplied claim cannot grant permission.

A fetch operation stores a PDF once and returns a compact reference. The model calls a compatible statement processor with this illustrative input.

```json
{"statement":{"artifact_id":"art_nov"},"language":"en"}
```

For a processor that accepts an ordered array of files, the corresponding input is

```json
{"statements":[{"artifact_id":"art_nov"},{"artifact_id":"art_dec"}]}
```

For a processor that accepts an array of records as a single value, one table reference can supply the entire field.

```json
{"transactions":{"artifact_id":"art_rows"}}
```

These are model-facing examples. Use the actual operation’s field names and ID validator. The receiving endpoint gets its documented input. It never needs to understand the internal reference wrapper.

- Expose the reference alternative only on opted-in fields. Preserve existing direct values and optionality. Validate both the generated ADK schema and runtime invocation. Accept exactly one source for a supplied field. Reject extra reference keys, malformed IDs, incompatible cardinality and conflicting inputs.
- If a direct business object can already look like the wrapper, preserve its meaning. Use a distinct, mutually exclusive reference parameter in the Executor-facing schema only when unambiguous and supported. Otherwise leave the binding unavailable. Do not recursively search arbitrary objects for IDs.
- Keep ordinary strings, ID-like text, URLs, local paths, filenames and legacy placeholders literal. Never dereference URLs or read local paths. Do not bind artifacts into destinations, headers, credentials, path parameters or query strings.
- For a required list, enforce the existing count limit before processing. Preserve order and the consumer’s duplicate rules. If mixed direct/reference lists lack an explicit contract, reject them. Existing all-direct lists remain unchanged.

## 3. Resolve once at the consumer boundary

Use the existing dispatcher or adapter just before downstream validation and serialization. Validate the model-facing alternative first. Leave the original recorded arguments untouched. Do not make the model call `load`, reconstruct Base64, or relay document contents.

1. **Select the binding.** Resolve the trusted registration and destination for this invocation. Run the existing tool permission checks. If no opted-in field is being used, follow the existing direct path without artifact lookups.
2. **Authorize the whole selection.** Use trusted consumer, use case, effective storage session and receiving-agent permissions. Preserve Phase 5A’s trusted parent scope for nested children and effective resumed session for top-level calls. Never accept scope from arguments. Verify each member’s availability, expiry, kind, format and destination permission before any payload read. A denied member prevents all payload reads and dispatches for the group.
3. **Check limits.** Apply the consumer’s existing per-item, count, total, encoding, deadline and transport constraints. Reject known oversize inputs using metadata first. Account for direct siblings and actual serialized overhead. If a transfer cannot be bounded or authorized, leave it unsupported. Keep capture, reader and model-input budgets independent.
4. **Read and bind.** Use scoped store methods, including `get_file_bytes` for files. Verify original byte count and SHA-256. Use the existing typed read path for structured values. Preserve the complete requested content and validate it against the real consumer schema. Never substitute a preview, silently truncate, or supply a whole document for a selected subset.
5. **Dispatch atomically at the request boundary.** Validate every required member before sending any request body. Recheck permission, destination and expiry immediately before dispatch and on existing retries. If any member fails, dispatch nothing. Release database connections before network I/O. Preserve existing idempotency and cancellation behavior. Add no retry loop for side effects.
6. **Clean up.** Keep resolved data request-local. Prevent bytes, Base64, extracted content and credentials from reaching logs, traces, audit/Kafka, persisted arguments, session history or exception details. Check adapter debug logging and downstream error echoes. Release buffers and close streams on success, failure, cancellation and timeout.

| Content or destination | Binding rule |
|---|---|
| File | Preserve original bytes, safe filename and canonical MIME where required. Use the existing upload mechanism. Encode exactly once only when the declared contract requires encoded content. |
| Text and JSON | Preserve literal text. Decode trusted JSON text only for a declared JSON input. Preserve booleans, nulls, numbers and arrays. Avoid guessing from the string contents. |
| Table | Supply compatible typed rows in source order. Use bounded selections only when expressly supported. If a complete input is required and cannot be supplied, reject it. |
| Local handler | Pass a private invocation-local value in the handler’s declared type. |
| MCP | Bind only to a supported declared argument representation. Exercise the actual client serialization. Do not assume a generic string accepts a file. |
| Generated OpenAPI | Use an existing supported request-body or upload contract. Verify content type, field names and serialized bytes. Do not change the remote API specification. |

Use the existing generic `not_found` result for missing, expired or inaccessible sources. Use established bounded errors for invalid selection, unsupported binding, size, integrity and transport failures. No fallback to another ID, the latest capture, raw arguments or a producer rerun.

Reading a source must leave its row, checksum, expiry, ownership and latest-capture state intact. A qualifying downstream output may create a new artifact through the existing callback. Never recapture the resolved input merely because it was passed to a tool.

## 4. Prove the behavior

Start with existing tests. Add small parameterized cases only for uncovered behavior. Use synthetic content. Run real registration, schema validation and invocation through each supported adapter. Inspect payloads in memory at the handler or transport boundary. A resolver mock alone is insufficient.

| Case | Required assertions |
|---|---|
| Same-agent reuse | Fetch once, commit one source, clear transient model state and invoke the processor. One consumer dispatch receives identical bytes or typed values. No additional source write, producer call, OCR or inference for resolution. |
| Cross-agent reuse | A captures, B receives the ID through the real handoff and invokes the consumer. Check nested and resumed scopes, both input modes, changed latest capture and same-name files. No inherited automatic attachment. |
| Local, MCP and OpenAPI | Record each path separately. Verify exact outgoing field, encoding and unchanged siblings. Check that no internal reference wrapper reaches a payload-consuming endpoint. Prove a direct call still works. |
| Content fidelity | Exercise PDF or binary bytes, Unicode text, JSON with null and false, and ordered rows with leading-zero identifiers. Check matching and incompatible input types. |
| Required group | Use two distinct PDFs, reversed order, duplicates, an unavailable second member and a late checksum failure. No partial dispatch. Initial denial reads zero payloads. |
| Invalid arguments | Exercise unknown fields, both sources, missing required input, malformed IDs, literal lookalikes, ambiguous objects and forged scope. Verify zero unintended lookups or dispatches. |
| Access and limits | Vary tenant, use case, session, receiving agent and destination independently. Check expiry before read and before send. Test exact and one-over count, raw size and encoded request size. Reject incomplete reader output. |
| Isolation and errors | Interleave concurrent requests, inject store failure, timeout, cancellation, transport error and retry. Verify clean arguments, no cross-request reuse, no added side effects, no leaked content and complete resource cleanup. |
| Regression | Check disabled capture and existing read permissions independently. Preserve legacy queries, fixed agents, ordinary tool calls, Phase 3 budgets, Phase 4 model loading, Phase 5A handoff and unchanged final delivery. |

## 5. Keep the diff small and report evidence

- Keep Orchestration and final-answer generation untouched. Add no new use-case keys, input modes, database columns, artifact stores, generic middleware, model calls or services. Do not add a production sample tool. Keep `artifact_input_mode` independent of tool permissions.
- Run focused tests, the full Executor suite, affected delivery regressions and available PostgreSQL tests. Use the repository’s runners. Check staged, unstaged and untracked files and run `git diff --check`. Remove incidental changes. Update only the relevant section of `docs/artifact-lifecycle.md`.
- Separately verify the reported missing migrations against the current branch and deployment migration source. Check `001_add_artifact_idempotency_key.sql` and `002_add_artifact_file_payload.sql` or their replacements. Record unavailable database evidence if `ARTIFACT_IT_PG_URL` is unset. Do not fabricate migrations, weaken tests or change database infrastructure in this task.
- Report each changed file and why it was necessary. Give exact commands, observed results, failures, skips and blockers. Keep overlapping test counts separate. Distinguish **real registered consumer verified**, **adapter verified with fixture**, **unsupported** and **not run** for each path.

**Completion criterion:** Claim end-to-end tool reuse only for a registered business consumer that actually received the expected authorized source through normal dispatch. If only fixture evidence exists, identify the precise operation, field contract, destination permission or limit still needed for production verification.
