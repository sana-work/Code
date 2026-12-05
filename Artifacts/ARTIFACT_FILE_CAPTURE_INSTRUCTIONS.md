# Copilot implementation brief • Capture files from MCP and OpenAPI tools

Implement this change in Agent Executor on top of the completed capture-only refactor. Read both repositories to establish file support. Keep Orchestration out of artifact storage, lookup and final-response assembly. Run the tests and report the evidence.

## Expected behavior

When an eligible MCP or OpenAPI tool returns a supported file within the configured capture range, save its original bytes in the existing Executor-owned PostgreSQL artifact table. Return compact metadata to the agent. A PDF must be recoverable as the same PDF, and an Excel workbook must retain its sheets, formatting and formulas. Apply the same mechanism to every supported format, including explicitly attached text-based files.

For example, an MCP tool returns a status message and a 5 MiB PDF. If the platform permits that size and the file meets the capture threshold, persist one file row, preserve the status, and give the model the committed ID, safe filename, MIME type and decoded byte count. An OpenAPI response containing an XLSX body follows the same path. The final answer uses the normal agent flow. No placeholders, automatic attachments, download endpoint or Orchestration file reads are required.

## 1. Establish the file contract before editing

- Read both repositories’ instructions, dependency locks, upload and attachment validators, MIME maps, extension aliases, size limits, per-use-case restrictions and conversion utilities. Trace file acceptance separately from model-input support. A format can be stored even if the selected model cannot interpret it.
- Build a matrix in the existing lifecycle documentation with extension, canonical MIME type, accepted aliases, source module, applicable limits, MCP and OpenAPI representations, and test fixture. Cover the union of supported formats subject to the calling tenant’s applicable restrictions. Resolve differences explicitly. Reuse the existing registry or derive one Executor policy from the verified definitions. Avoid a runtime dependency on Orchestration. PDF and Excel are required cases. Verify XLS, XLSX and any other workbook variants individually.
- Inspect the installed versions of Google ADK, google-genai and the MCP SDK. Trace representative responses from the transport through the adapter, ADK plugin manager, fixed-agent path, session events and model request. Use synthetic fixtures. Verify which fields and bytes survive at each boundary. Document actual shapes before coding. Inspect earlier database logging callbacks as well as the capture plugin.

## 2. Use ADK’s callback and binary representation

Keep the existing request-scoped `ArtifactCapturePlugin.after_tool_callback` as the capture decision point. Preserve agent overrides, eligible runtime names, successful-result checks, built-in exclusions and the fixed-agent callback path. Replace the blanket skip for mixed MCP content with per-part handling. Retain the established ADK replacement contract for the installed version.

ADK represents inline bytes and a MIME type with a GenAI Part. Where the pinned SDK supports it, use `types.Part.from_bytes(data=payload, mime_type=mime_type)` at an ADK boundary and read `part.inline_data.data` and `part.inline_data.mime_type` from incoming Parts. Keep the filename separately. A Part is a transport representation. Avoid encoding it as JSON just to persist it.

ADK’s `save_artifact` uses a configured artifact service and has filename/version semantics. The existing `ArtifactPGStore.save_artifacts_batch` already supplies the required atomicity, scoped IDs and retry behavior. Use that store as the single writer for this capture path. Do not add a parallel ADK save, an in-memory store or a cloud bucket. A custom `BaseArtifactService` implementation is unnecessary for this change. If the installed adapter already saves files before the callback, trace that path and integrate at the earliest lossless boundary to prevent duplicate writes.

## 3. Normalize attachments before text and table classification

| Source | Required handling |
|---|---|
| MCP content | Handle typed SDK objects and their actual serialized aliases. Recognize embedded resource blobs, inline image/audio data and supported file envelopes. Preserve text siblings and original part ordering. Decode explicit Base64 fields exactly once. |
| MCP structured content | Handle declared attachments in structured responses and documented JSON-in-text wrappers. When the same attachment is mirrored in text and structured content, consume both representations and save one logical file. Keep independently supplied files distinct even when filenames match. |
| OpenAPI | Inspect raw response bytes, Content-Type, Content-Disposition and the operation’s response schema. Support binary bodies and declared encoded file fields. If the adapter calls text decoding, JSON parsing or string conversion first, add a minimal Executor-side adapter hook before that conversion. Carry the original bytes to the callback through a request-local, invocation-and-call-scoped mechanism and clear it on success, failure and cancellation. |
| Inline ADK data | Accept a Part or Blob where the runtime actually delivers it. Preserve raw bytes. Distinguish SDK byte values from wire-format Base64 strings. |
| References only | A URL, resource link, file path or external URI alone supplies no file bytes. Use an existing authorized resolver only where the platform already supports it. Otherwise report the reference as unresolved without minting a saved ID. Avoid arbitrary URL downloads and local path reads. |

Use a shared internal candidate containing source position, safe filename, canonical MIME type, bytes and decoded size. Normalize filenames to a safe basename and use a deterministic fallback when absent. Validate against the platform policy and use existing content checks. Generic binary MIME can use trusted schema and validated filename evidence. Handle conflicting or malformed declarations explicitly. Avoid guessing from a long string or treating every Base64-looking value as a file.

Classify the remaining JSON, tables and ordinary strings through the existing classifier. Remove recognized file bodies and duplicate encodings from the model-facing copy, including nested fields, previews and always-surfaced fields. Preserve bounded business fields and sibling outcomes. Explicit file attachments take precedence over the long-string classifier. Preserve ordinary JSON and string behavior outside file envelopes.

## 4. Apply size limits to decoded bytes

- Keep the existing table/text triggers and 2,000,000-byte cap for those kinds. A separate file policy must allow larger PDFs and workbooks up to the applicable platform file limit.
- Reuse the repository’s file capture threshold where one exists. If absent, implement a configurable minimum in decoded bytes with a proposed default of 1 byte so every nonempty supported attachment is captured initially. Use inclusive lower and upper bounds. Validate positive limits and minimum ≤ maximum. Derive the upper limit from the applicable platform file-size policy. If no finite limit exists, require an explicit bounded file maximum in configuration and document it.
- Enforce existing per-response count and cumulative byte limits. Where absent, define finite, configurable limits consistent with the platform request budget. Preflight encoded length, enforce actual decoded length, and bound streaming reads before buffering. Do not decompress workbooks or parse documents during capture.
- Below the minimum, preserve the existing small-file behavior where supported. An empty, malformed, unsupported or oversized candidate gets a bounded reason and no persisted ID. For an enabled capture path, keep rejected binary data out of model text and logs. Keep valid siblings eligible for the same batch.

## 5. Extend the existing artifact table

Inspect the actual table definition, constraints, migrations and tenant schema initialization. Use an additive migration following repository conventions. The names below describe the intended fields and can follow local naming.

| Field | File row |
|---|---|
| Existing kind | Extend valid kinds with `file`. Retain existing table and text rows. |
| Binary payload | Use PostgreSQL `BYTEA` for original bytes, reusing a compatible column if present. Keep large encoded bodies out of JSON metadata. |
| Filename and MIME type | Store safe display name and canonical MIME type. Reuse existing metadata fields where suitable. |
| Existing size and SHA-256 | Compute over decoded original bytes. |
| Existing scope and lifecycle | Preserve consumer COIN, use case, session, invocation, function call, tool, sequence, idempotency key, creation and expiry. |

Handle any existing non-null JSON payload or kind constraints explicitly. Enforce valid payload combinations for each kind. Upgrade existing routed schemas as well as fresh installations. Verify legacy reads and writes after migration. Avoid destructive table recreation or dropping saved rows.

Save eligible files and existing table/text candidates from one result in one transaction. Use stable source order across retries. Preserve existing checksum-conflict handling, rollback and retry ID reuse. Publish references and session state only after commit. Route all file reads through the same tenant, use-case, session and expiry checks. Provide an internal authorized byte read for round-trip verification and permitted Executor consumers. Metadata queries should select only needed columns.

## 6. Bound what reaches the agent

Example of a successful internal tool result, using illustrative values and the existing reference structure

```json
{
  "llm_context": {"status": "completed"},
  "artifact_refs": [
    {
      "artifact_id": "art_example",
      "kind": "file",
      "name": "statement.pdf",
      "mime_type": "application/pdf",
      "size_bytes": 5242880
    }
  ]
}
```

Keep file queries metadata-only for this change. Return a bounded unsupported-operation result for tabular operations on files. Exclude file references from implicit row selection. Verify that a file-only capture cannot misdirect a later row query. File persistence alone does not establish what a document contains. Avoid claiming that the agent read or summarized a saved file.

Preserve legacy text/table fail-open behavior for results containing no files. For a recognized file in an enabled capture path, use a bounded failure result if storage, routing, identifiers or decoding fail. Never fall back to the original binary or encoded body for that path. Check the current plugin-registration guard when routing is unavailable. A rolled-back mixed batch yields zero new references. Preserve safe context and report capture failure separately from tool execution to avoid repeating a successful tool action.

Check pre-capture logging, traces, session events, error strings and model requests for raw payloads, encoded copies and signed URLs. Record only safe counts, decoded sizes, outcomes and latency. Preserve normal agent final responses and all sync, SSE, Kafka and hybrid delivery paths.

## 7. Prove the implementation

1. Run an end-to-end test through the real Executor tool adapters and callback with a valid large MCP PDF and an OpenAPI XLSX workbook. Include a fixture larger than 2,000,000 bytes within the verified platform limit. Exercise reverse transports where supported. Read the file back from real PostgreSQL under the correct scope and compare bytes, digest, MIME type, filename and size.
2. Parameterize the registry tests over every verified type and alias. Exercise mixed text plus files, multiple files with duplicate names, mirrored payloads, SDK objects, JSON wrappers, raw binary HTTP, missing names, malformed Base64, type conflicts and reference-only responses. Verify ordinary long text remains text.
3. Test minimum and maximum boundaries on decoded bytes, cumulative limits, retries, concurrent duplicate calls, checksum conflicts, partial-write rollback, missing IDs, unavailable storage, cancellation, expired access, foreign scope, cleanup and legacy rows. Verify both migrated and fresh schemas.
4. Inspect actual model requests, session history and logs with synthetic byte markers. Verify compact results, no binary leakage on capture failures, no bogus references and no placeholder or final-response integration. Exercise enabled, disabled, fixed and non-fixed agents and the existing table/text query tests.
5. Update `artifact-lifecycle.md` with the verified format matrix, limits, migration and failure behavior. Report changed files, test commands and pass/skip/failure counts, any unsupported transport cases, and evidence of byte-for-byte recovery. Flag any unverified repository formats explicitly.

## Official references

- [Google ADK artifacts and service interfaces](https://adk.dev/artifacts/)
- [Google ADK plugins and callback lifecycle](https://adk.dev/plugins/)
- [Google ADK callback types](https://adk.dev/callbacks/types-of-callbacks/)
- [MCP tool result content and embedded resources](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
