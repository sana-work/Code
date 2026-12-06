# Phase 5 — Artifact reuse across agents and tool calls

**Copilot implementation instructions for Agent Executor**

An artifact captured once should be reusable through its existing ID. Demonstrate both a downstream agent consuming an artifact created by another agent and a downstream tool consuming an artifact created by an earlier tool call. Reuse the stored original and keep subsequent operations independent of the producer’s transient request state.

Phase 4 already provides bounded `query_artifact` discovery and reads, explicit `load`, and automatic model input for eligible current file groups. Phase 5 applies those capabilities across existing agent handoffs and adds explicit artifact consumption at the tool boundary where supported.

## 1. Trace the existing paths

**Start with evidence.** Record the feature base, revision and working tree, including untracked files. Reproduce each missing behavior with an existing test or a small failing case. If the path already passes, leave production code alone. Reuse existing fixtures and parameterize variations. Preserve unrelated edits. Do not add generic middleware, a second registry or store, new configuration, dependencies, services, extra model calls or OCR for reuse.

- Identify capture commit, compact `artifact_refs`, the actual agent handoff mechanism, and the invocation context used to build tools. Compare the scope values on both sides of an existing parent-to-child or agent-to-agent handoff. Inspect the receiving agent’s current tool permissions and store wiring.
- Trace one existing artifact consumer tool or one suitable downstream tool with a documented file or structured-data input. Confirm what the local handler or adapter can accept. Run a baseline pass through existing capture, query and delivery tests. If a described path already works end to end, cover it with the existing tests or a focused regression.
- Prefer the smallest change that works through the normal entry points. Add an artifact-specific helper only if existing code cannot support a required path. Reuse one scoped resolution path for agent and tool consumers where their needs overlap. Keep Orchestration, final-answer construction, the storage schema, Phase 3 budgets and the two input modes as established in Phases 1–4.

## 2. Reuse the existing artifact ID across agents

1. **Publish committed references.** Keep the existing `after_tool_callback` and `ArtifactPGStore` write path. Use the same ID and compact reference shape already emitted on successful capture. The reference is a locator. Access comes from the receiving invocation’s trusted context and permissions.
2. **Pass the reference through the normal handoff.** Carry compact references through the existing typed handoff/context mechanism or use existing bounded, authorized discovery when the receiving agent already has visibility. An explicit selection uses the ID. Preserve any order needed by the downstream task. Keep handoff metadata bounded by the existing limits.
3. **Resolve from the receiving agent.** Reuse `query_artifact` and the existing scoped store methods. Verify consumer, use case, session, expiry and kind before reading contents. Honor the receiving agent’s permissions and, for `load`, its model route and input budget. Restore files to the receiving model only through the Phase 4 request-local attachment path. The receiving agent can explicitly load a saved file even when the producing invocation’s automatic attachment has been cleared.
4. **Check the session boundary.** Support handoffs whose trusted runtime context already authorizes the stored scope. If the existing runtime uses distinct sessions with no established shared scope, return the existing inaccessible-artifact result and report the limitation. Keep the receiving agent’s identity and authorization checks intact. A context field copied from the model or producer cannot authorize a different tenant, use case or session.
5. **Preserve explicit access semantics.** Return the established generic `not_found` outcome for inaccessible IDs. When no ID was supplied, use authorized, bounded discovery. If several matches remain, ask for clarification before consuming any. For an explicit ID that fails lookup, stop. Never substitute the latest capture, another same-name file or a fresh producer call. Preserve `ON_DEMAND` and `AUTO` behavior. Inheriting a reference alone does not trigger automatic delivery.

## 3. Reuse captured content in a later tool call

Support explicit references only on tool inputs that declare artifact consumption. Trace the actual registered consumers and implement only the missing bindings for supported paths. Use the existing tool schema and permission mechanism. If no eligible consumer exists, report that gap and the missing contract. A synthetic consumer can test the adapter but cannot prove real tool reuse. A successful query alone does not prove that a second business tool consumed the artifact.

| Consumer | Expected path |
|---|---|
| Executor-local tool | Accept a declared artifact ID and use the current invocation’s scoped store or bounded reader. Provide the handler with the representation it already consumes, such as a row selection or a file. |
| MCP or OpenAPI operation | Use its existing documented input contract. When an operation already accepts a suitable upload or structured value and is permitted to receive it, resolve the ID inside Executor and bind the payload at that adapter boundary. Use the existing egress authorization and request limits. Report adapters with no compatible contract, including those without approved data egress. |

- Treat ordinary string and JSON arguments literally. Resolve only the declared field at dispatch. For a dual-input tool, require exactly one of direct input and reference. Validate the exposed ADK schema and runtime arguments. Never infer references from filenames, URLs, paths, arbitrary JSON, placeholders or ID-like text. Reject ambiguous input or incompatible kinds before calling the downstream tool. Use existing error shapes.
- Check the calling invocation and receiving tool independently. Validate authorization, expiry, kind and allowed format before payload retrieval. Enforce the consumer’s request and payload limits. Use existing file integrity checks. For a required group, authorize all metadata before reading any payload. Preserve declared order and multiplicity. Verify sizes, checksums and actual encoded request limits before dispatch. Recheck scope, expiry and destination permission immediately before sending, including retries. If any member fails, send none. Never pass a truncated result as a complete input, expand a selected range to the whole file, or fall back to raw input on a resolution error.
- Bind resolved content only to the invocation-local handler input or outbound request. Leave the original arguments, tool schema shared by other invocations and recorded events unchanged. Never forward internal IDs to an external endpoint as a substitute for its documented input. Model access alone cannot authorize tool egress. Do not add tool-specific settings to the use case.
- Keep bytes in authorized request-local memory or existing bounded streaming paths. Use compact references for handoff. Keep resolved data out of logs, audit/Kafka, history, traces and exceptions. Leave final-answer generation and delivery unchanged. Never require an ID, placeholder or attachment in the answer. Preserve existing payload redaction at the consumer boundary and clean transient state on completion, failure and cancellation.
- Reading or passing a source reuses the committed row and leaves its original bytes, expiry and ownership intact. The downstream tool’s own result follows the existing capture policy. Do not recapture a lookup, update latest capture on read or rerun the producer. Preserve the consumer’s existing retry and idempotency rules without adding retries.

### Example to reproduce

A fetch tool captures a statement PDF as `art_nov`. A downstream agent in the same authorized workflow receives `art_nov` through the existing handoff. It can inspect the statement or explicitly load it using `query_artifact`.

```json
{"operation":"load","artifact_id":"art_nov"}
```

The downstream agent also calls an existing registered statement processor whose schema explicitly supports a reference. The argument below is illustrative. Use the actual consumer’s field name and contract.

```json
{"source_artifact_id":"art_nov"}
```

Executor authorizes the reference at dispatch and supplies the input the processor expects. Assert one producer execution, one original committed artifact and reuse of the same artifact ID by both consumers. Allow a distinct output artifact if the processor returns new content that qualifies for capture.

## 4. Verify through existing entry points

| Case | Expected evidence |
|---|---|
| Agent A to Agent B | Exercise the real handoff with distinct agent identities. Clear A’s transient state and change the latest capture. B still resolves the selected ID. Test a later turn and a fresh Executor context using persisted state. In both modes inherited references alone add zero parts. Explicit loading works on a supported route. |
| Tool 1 to Tool 2 | Through normal registration and dispatch, check one producer call and one source write. Compare the original digest or exact selected values in memory. Exercise same-agent reuse and a downstream agent calling the consumer. Verify each supported local, MCP or OpenAPI binding and report gaps separately. |
| Content and identity | Cover file, table, text and JSON where supported. Check same-name files with different IDs, ordered pairs, missing selection, ambiguous discovery, stale references and a rejected or rolled-back source. No substitution or provisional ID. A qualifying new output follows normal capture once. |
| Access denied | Vary consumer, use case, session, agent permission, destination permission, missing ID and expiry. Try forged scope fields and a mixed authorized/denied pair. Initial denial causes zero payload reads and zero consumer dispatches. Hide inaccessible entries from discovery. |
| Binding and limits | Exercise literal ID-like text, direct input, both/neither on dual-input tools, malformed IDs, incompatible kind/MIME and unsupported destinations. Test exact and one-over limits for applicable counts, payload and wire size. Invalid references never reach the consumer. |
| Failures after admission | Inject storage timeout, checksum or length mismatch, lost permission, expiry during resolution and failure of the last required member. No partial dispatch, data fallback or new source write. Preserve cancellation and bounded errors. |
| Isolation and retry | Interleave two agents in one session and separate tenants. Check timeout, cancellation, consumer failure and retries. Assert no cross-request state, duplicate binding, extra side effect from reuse or leaked content in instrumented logs, events and later requests. |
| Regressions | Preserve unchanged direct calls, tool schemas for unrelated tools, fixed agents, disabled capture, Phase 3 budgets, Phase 4 queries and model limits, and HTTP, SSE, Kafka and hybrid delivery. |

## 5. Completion criteria

Run the focused cases, full Executor suite, affected Orchestration delivery tests and available PostgreSQL integration tests. Use the repository runners. Review staged, unstaged and new files and run `git diff --check` on the relevant diffs. Remove only unnecessary edits introduced by this work. Map each changed file to a verified gap. Update only affected sections of `docs/artifact-lifecycle.md`.

Report agent handoff and downstream tool reuse separately. For each row, cite the test name or command, observed outcome and any unsupported paths. Give passed, failed, skipped and blocked counts without double-counting overlapping suites. A mock-only path, a skipped test or a blocked integration cannot establish end-to-end success. Keep the Phase 4 staging pilot independent of this implementation.
