# Implementation instructions for Executor-owned artifact capture

## Goal

Make artifact capture a reusable part of Agent Executor tool execution. When an eligible tool result crosses the applicable capture threshold, persist the qualifying value and give the running agent a compact reference. The agent can query the stored data during reasoning and then answer through its usual final-response flow.

This is a refactor across Agent Executor and Agentic Orchestration. The expected caller-facing change is that a complete captured table or text will no longer be automatically inserted into the final response. The agent can still answer with the bounded data or aggregate it retrieved.

## Agent Executor

1. Keep capture in `ArtifactCapturePlugin.after_tool_callback(...)`. Use the shared classifier and store for all eligible tools, independent of the agent’s final-response format or execution mode. Preserve the existing callback integration for normal and fixed agents.
2. Keep the existing eligibility and configuration as the initial scope. Use the use-case capture setting and agent override, registered MCP tools with text-only content, and allowed OpenAPI tools. Keep the existing exclusions, including `query_artifact` and `set_model_response`. Generic capture here means one shared policy for eligible tools. Expanding to other tool types or binary results is outside this change.
3. Keep the current table and text thresholds as the rollout baseline. A list of at least three dictionaries qualifies as table-like, and a string longer than 500 characters qualifies as text. Keep the 2,000,000-byte persistence cap separate from the capture triggers and retain the existing bounded oversized preview. Preserve depth bounds and `artifact_always_surface_fields`. Reuse the existing policy and configuration rather than introducing a second threshold system.
4. Keep the Executor-owned `ArtifactPGStore`, atomic batch persistence, retry IDs and checksums, ownership checks, expiry and cleanup. Keep current fallback behavior for missing idempotency identifiers, storage failures and classifier errors. Capture remains best effort, so the existing storage failure path can still pass a large tool result to the model.
5. After a successful save, keep `llm_context` and compact `artifact_refs` for tool-time use. Keep the opaque `artifact_id` and useful metadata such as name, kind, columns and row count. Remove the `placeholder` field, the final-output `artifact_usage_hint`, sentinel examples and any instructions to copy IDs or tokens into final answers. Check every consumer of these fields before removing them.
6. Keep the existing scoped `query_artifact` tool and query limits. Its instructions should explain how to retrieve rows, text and aggregates for reasoning. Preserve existing ID, table-name and session-based lookup. Treat `_lumen_last_displayed_artifacts` as latest-capture state for this refactor, consistent with its current behavior. Do not require any Orchestration write-back.

## Final-response paths

1. Remove calls to `apply_materialization()` and any artifact-specific arguments or routing from final response assembly. Trace `execution_response_builder.py` for direct sync and its SSE wrapper, and `message_processing_service.py` for the separately assembled Kafka async path. Verify the successful hybrid path through `SyncExecutionCoordinator` and `ResponseService`. Preserve normal response assembly, audit, sync HTTP return, SSE framing, async delivery, initiation acknowledgements and error handling.
2. Remove Orchestration’s artifact-only materializer, read-only artifact store adapter, database routing hooks and materialization metrics where they become unused. Check imports and call sites first. Preserve Executor storage and queries, and preserve database routing used by other features. Orchestration finalization should perform zero artifact-store reads.
3. Keep the agent’s normal final-response assembly, including `set_model_response` where used, and the existing response schema. Remove artifact-specific prompt guidance and placeholder or sentinel producers, including structured table examples. Leave ordinary text and structured tables on the normal response path. Avoid adding an artifact field, a post-processing step, or a final-answer sanitizer.
4. Keep normal `chat_history` handling. Older history or in-flight execution payloads can contain legacy placeholder strings during rollout. Treat those strings as ordinary content and do not resolve them. Coordinate rollout across both services to minimize old payloads reaching the new finalization path. Keep existing stored artifacts available to authorized Executor queries until expiry.

## Verification

| Scenario | Expected result |
|---|---|
| Eligible table or text below its capture threshold | Existing tool result passes through without an artifact write. |
| Eligible table or text meets its capture threshold and is within the cap | Executor saves it and returns compact metadata with a queryable ID. No final-response placeholder or sentinel is produced. |
| Oversized candidate, repeated save, or save failure | Existing preview, idempotency and failure behavior still apply. No reference is issued for an artifact that was not successfully persisted. |
| Follow-up such as “What is the total amount?” | An enabled agent can use `query_artifact` to obtain a bounded aggregate and answer through the normal response path. Scope and expiry still apply. |
| Direct sync, sync SSE, Kafka async and successful hybrid | Each delivers the normally assembled business response without artifact materialization or artifact database reads. |
| Structured response and legacy payload | Normal tables retain their existing schema. Legacy placeholder strings trigger no lookup or expansion. |

Update existing tests that assert placeholder generation or materialization so they verify the new behavior through the normal entry points. Retain coverage for capture thresholds, scoped reads and query limits, idempotency and fail-open handling. Update `artifact-lifecycle.md` to describe Executor capture and tool-time querying and remove references to final-response materialization.
