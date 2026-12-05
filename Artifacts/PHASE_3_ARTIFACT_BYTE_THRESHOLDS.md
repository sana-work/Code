# Phase 3 • Unified byte thresholds for Executor artifacts

## Copilot task

Implement this change in the existing Agent Executor repository. Inspect the current code first, edit the production paths, run tests and report the diff. The Python below is a tested policy example. Integrate it with existing models and validation. Do not create a second capture pipeline.

**Outcome.** One byte policy decides whether eligible content stays inline, gets stored or exceeds a limit. Keep tiny tables inline even with many rows. Capture large one-row tables, long multibyte strings, large nested JSON, and collections of individually small fields. Store explicit file attachments from the first byte by default. Keep agent final answers and Orchestration independent of artifacts.

## 1. Resolve one policy per request

Read the metadata model, plugin registration, effective agent configuration, classifier, file normalizer, OpenAPI adapter, query tool, database logger, store, migrations and existing tests. Locate them by symbol because paths can differ between branches. Trace normal and fixed agents. Confirm the current capture scopes, error handling and session-state behavior before changing them.

Use the following proposed use-case defaults. Values are integer bytes with inclusive bounds.

```json
{
  "enable_artifact_capture": true,
  "artifact_capture_limits": {
    "default_min_bytes": 8192,
    "file_min_bytes": 1,
    "max_artifact_bytes": 26214400,
    "max_artifacts_per_result": 10,
    "max_total_bytes_per_result": 52428800
  }
}
```

- The example shows an enabled use case. Preserve the existing enablement default and agent overrides. Resolve an immutable policy at request creation. Reuse it across adapters, callbacks and retries. Never mutate global settings.
- Remove the three-row and 500-character capture gates. Replace the 2,000,000-byte table/text cap with the shared 25 MiB maximum, subject to stricter platform or tenant constraints. This increases the maximum size of a structured write. Verify database and driver behavior above the old cap. Validate the maximum against the existing platform ceiling. Keep the 50 MiB and 10-artifact defaults as shared per-tool-result budgets across all kinds. Preserve stricter file-specific constraints.
- Read existing `artifact_file_limits` using the actual model field names. Map its minimum to the file minimum when the new field is absent. Keep its per-file maximum, file count and file total as additional file-only ceilings. A legacy file-only setting must never cap text or tables. Enforce the stricter effective maximum where limits overlap. Explicit new minimum wins over the legacy minimum. Reject contradictory effective settings during configuration validation. Test existing records, partial settings and mixed-version configurations.
- Validate strict positive integers, reject booleans, unknown keys and invalid ranges, and require each minimum ≤ its effective maximum ≤ applicable total. Preserve stricter existing transport and tenant limits. Use existing configuration error handling for invalid records. Avoid quietly disabling capture or accepting unbounded sizes. Leave `artifact_query_limits`, retention and eligibility independent.
- These are capture and persistence thresholds. Existing bounded query responses and metadata limits remain necessary. A byte threshold does not guarantee a particular model token count.

## 2. Define exactly what gets measured

| Input after normalization | Bytes used for capture decisions | Persisted representation |
|---|---|---|
| Literal text | UTF-8 of original text, without enclosing JSON quotes | Existing text artifact |
| Row collection, including one or two rows | Compact UTF-8 JSON of the original row array | Existing table with original column order and stable row IDs |
| Object, heterogeneous array or scalar array | Compact UTF-8 JSON including keys, escapes and delimiters | Existing text kind containing valid compact JSON, with a JSON content type where supported |
| Explicit file, including CSV, TXT or JSON attachment | Original decoded file bytes | Existing file row with original BYTEA and metadata |

Use the current table-shape rules apart from the row-count trigger. A nonempty list of compatible row dictionaries can qualify with one row. Preserve atypical list data as JSON if table normalization would lose information. Keep raw strings literal unless an existing transport contract identifies a JSON wrapper. Preserve the original content and source order. Reuse the existing checksum and retry identity contract. Keep storage accounting separate if the stored table envelope includes extra metadata. Never persist the overflow sentinel as a size or checksum input.

## 3. Integrate the decision in the callback

1. **Check eligibility.** Use the existing configured MCP and OpenAPI scopes. Preserve disabled, ineligible, built-in, tool-error and recursive-query exclusions. Never repeat the external tool call to recover from a capture failure.
2. **Normalize files first.** Reuse the existing attachment normalizer, mirror deduplication, filename and MIME validation, one-time Base64 decoding and OpenAPI byte preservation. Use original bytes, exclude envelopes and encoded copies from subsequent measurement, and sanitize every model-facing copy. Preserve the existing platform streaming ceiling and enforce tighter effective limits as early as possible. Keep raw binary out of debug, audit, events and history. Do not treat arbitrary strings as files.
3. **Measure the logical business payload.** Strip transport wrappers using existing adapter knowledge. Count each logical occurrence once. Exclude generated references, internal transport keys and duplicated representations. Preserve platform-required status and control fields. For a root string or array, apply its own rule directly. For an object, measure the whole sanitized object, then inspect its children when it reaches the threshold. A small object cannot contain a larger child under these encoding rules.
4. **Select disjoint candidates.** Visit object members in stable source order. Treat a table or array as one unit. When a nested object reaches the minimum, inspect its children before falling back to compact JSON. Extract qualifying child values once. Build the residual object from fields that stayed inline. Never save the original parent again after removing a child. Use existing source paths and unambiguous escaped keys to identify candidates. Preserve separate values with duplicate leaf names. Avoid splitting a row array, fabricating nulls or changing row positions.
5. **Catch aggregate overflow.** At each object, measure the residual compact JSON including keys and delimiters. When it reaches the minimum, capture its remaining business data together as one JSON text artifact. This handles many individually small fields. Preserve bounded status and configured always-surfaced fields in context. Count surfaced data toward the inline budget and avoid duplicate unbounded previews. If a surfaced value alone exceeds the budget, retain its key with a bounded truncation indicator and store its full value when eligible. Report any unavoidable overflow explicitly. Capture a residual once, including when an earlier child was captured. If all business values were removed, omit the empty residual.
6. **Enforce budgets once.** Merge file and structured candidates in stable original source order. Give a residual the first remaining member’s position. Enforce applicable file-only quotas and shared count and byte budgets. Reserve only accepted candidates. Reject an over-limit candidate with bounded reason metadata and continue with smaller siblings that fit. Keep a bounded rejection summary with counts. Do not drop filters, emit a fake ID or silently truncate stored content. An empty file or a file below a configured minimum gets a bounded reason without a body or ID.
7. **Persist once.** Call the existing atomic batch writer once per result. Publish only the committed effective IDs, in source order, and update latest-capture session state after commit. For identical retry identity and checksum reuse the stored IDs. Preserve checksum-conflict rollback. Keep the effective policy stable across a replay where the execution configuration is snapshotted. Never change candidate ordering based on async completion order.
8. **Return bounded context.** Return the existing compact `llm_context` and `artifact_refs` contract, plus existing bounded rejection metadata as applicable. If nothing was captured or stripped and there is no rejection, return `None` to preserve the original result. After any file stripping or rejection, explicitly return a sanitized replacement. Keep file queries metadata-only. Existing table operations and bounded text queries continue to work. No final-answer hints, placeholders, attachment assembly, content interpretation or Orchestration changes.

### Worked cases with the proposed defaults

| Tool result | Decision |
|---|---|
| 500 rows of `{"x":1}` | Compact array is 4,001 bytes. Keep inline. |
| One row containing 9,000 ASCII characters | Store a table. Preserve row lookup. |
| 4,096 occurrences of “é” as a raw string | Exactly 8,192 UTF-8 bytes. Store text. |
| 100 small fields totaling more than 8 KiB | Store the compact residual object as JSON text. |
| Large table, small status, 5 MiB PDF and 9 KiB note | Save table, file and text atomically. Keep the status visible. |
| Two 25 MiB files plus a qualifying table in that order | Files consume the exact shared budget. Report the table’s total-limit rejection. |
| Large child and a further 10 KiB of small sibling fields | Store the child and one disjoint residual. No repeated child body. |

## 4. Failure handling and resource bounds

Preserve the current Phase 2 failure contract for this threshold-only release. Record the following cases in tests.

| Condition | Expected behavior |
|---|---|
| Known policy rejection, including excessive size | Bounded reason, no ID for rejected data. Keep valid siblings eligible. |
| Recognized file or mixed result with missing routing, IDs, storage failure or rollback | Bounded sanitized failure. Zero new references for a failed transaction. Never reintroduce bytes or encoded copies. |
| Text/table-only persistence or classifier failure | Preserve the existing documented fail-open behavior. This can put the original large result into model context. Track it separately from policy rejection. |
| Cyclic, unsupported, non-finite, malformed Unicode or excessive-depth data | Detect before writing. Use a bounded invalid-payload result for data that cannot safely be serialized. Avoid leaking raw input in diagnostics. |
| Timeout, cancellation or disconnected request | Roll back an open transaction, clear request-local buffers in finally and propagate cancellation. For uncertain commit outcomes, rely on existing idempotent replay. |
| Failure after commit while updating session state | Preserve committed references where possible. Report state-update failure separately. Avoid a second write or rollback claim. |

Use the existing depth guard and add bounded traversal work where missing. Avoid repeated serialization of every ancestor, unbounded recursive descent, eagerly decoding huge Base64 values, or constructing multiple full copies. Compute capped sizes bottom-up for nested objects, including escaped keys, separators and braces. Only serialize the selected residual once for storage. Use incremental counting for large strings and enforce upstream response limits. The standard encoder can allocate a full escaped scalar even when iterating. Preflight pathological scalar and key sizes before invoking it. Keep the database transaction short. Avoid logging content, signed URLs, credentials or decoded bodies.

## 5. Reference Python policy and tests

The two blocks below run together as one standard-library Python file. They cover measurement, strict policy validation and a shared immutable budget. The repository integration must supply normalization, JSON-tree validation, depth and work limits, file-specific legacy limits, disjoint traversal, bounded fallback, and transactional persistence. Use the JSON measurement mode for residuals and persist them through the existing text path. Apply the budget only once per selected candidate.

```python
from dataclasses import dataclass
import json

MiB = 1024 * 1024
ENCODER = json.JSONEncoder(ensure_ascii=False, separators=(",", ":"),
                           allow_nan=False, check_circular=True)


@dataclass(frozen=True)
class Limits:
    default_min_bytes: int = 8192
    file_min_bytes: int = 1
    max_artifact_bytes: int = 25 * MiB
    max_artifacts_per_result: int = 10
    max_total_bytes_per_result: int = 50 * MiB

    def __post_init__(self):
        for name, value in vars(self).items():
            if type(value) is not int or value <= 0:
                raise ValueError(name)
        if max(self.default_min_bytes, self.file_min_bytes) > self.max_artifact_bytes:
            raise ValueError("minimum exceeds maximum")
        if self.max_artifact_bytes > min(25 * MiB, self.max_total_bytes_per_result):
            raise ValueError("invalid per-artifact maximum")


def bounded_size(value, *, kind, cap):
    """Return exact bytes through cap, or the sentinel cap + 1 on overflow."""
    if kind == "file":
        if not isinstance(value, (bytes, bytearray, memoryview)):
            raise TypeError("expected decoded file bytes")
        return min(memoryview(value).nbytes, cap + 1)
    if kind == "text":
        if not isinstance(value, str):
            raise TypeError("expected text")
        chunks = (value,)
    elif kind in ("table", "json"):
        # Require a validated JSON tree with string keys at the adapter boundary.
        chunks = ENCODER.iterencode(value)
    else:
        raise ValueError("unknown kind")
    total = 0
    for chunk in chunks:
        for start in range(0, len(chunk), 8192):
            total += len(chunk[start:start + 8192].encode("utf-8"))
            if total > cap:
                return cap + 1
    return total


@dataclass(frozen=True)
class Budget:
    count: int = 0
    used: int = 0


def decide(kind, value, policy, budget):
    """Call once per disjoint candidate in stable order after normalization."""
    size = bounded_size(value, kind=kind, cap=policy.max_artifact_bytes)
    minimum = policy.file_min_bytes if kind == "file" else policy.default_min_bytes
    if size > policy.max_artifact_bytes:
        return "too_large", budget
    if size < minimum:
        if kind == "file":
            return ("empty" if size == 0 else "below_file_min"), budget
        return "inline", budget
    if budget.count >= policy.max_artifacts_per_result:
        return "count_limit", budget
    if size > policy.max_total_bytes_per_result - budget.used:
        return "total_limit", budget
    return "capture", Budget(budget.count + 1, budget.used + size)
```

```python
import unittest


class TestPolicy(unittest.TestCase):
    def test_boundaries(self):
        for n, outcome in [(8191, "inline"), (8192, "capture"), (8193, "capture")]:
            self.assertEqual(decide("text", "a" * n, Limits(), Budget())[0], outcome)

    def test_unicode_and_escaping(self):
        self.assertEqual(bounded_size("é🙂", kind="text", cap=20), 6)
        obj = {"a": ["é", '"', "\n", None, True]}
        raw = json.dumps(obj, ensure_ascii=False, separators=(",", ":")).encode()
        self.assertEqual(bounded_size(obj, kind="json", cap=100), len(raw))

    def test_table_shape_does_not_trigger_capture(self):
        self.assertEqual(decide("table", [{"x": 1}] * 500, Limits(), Budget())[0], "inline")
        self.assertEqual(decide("table", [{"x": "a" * 8200}], Limits(), Budget())[0], "capture")

    def test_collective_size(self):
        obj = {str(i): "a" * 100 for i in range(100)}
        self.assertEqual(decide("json", obj, Limits(), Budget())[0], "capture")

    def test_file_decoded(self):
        self.assertEqual(decide("file", b"", Limits(), Budget())[0], "empty")
        self.assertEqual(decide("file", b"x", Limits(), Budget())[1], Budget(1, 1))
        self.assertEqual(decide("file", b"x", Limits(file_min_bytes=2), Budget())[0], "below_file_min")
        with self.assertRaises(TypeError):
            decide("file", "eA==", Limits(), Budget())

    def test_inclusive_limits_and_no_reservation_on_rejection(self):
        p = Limits(2, 1, 5, 2, 8)
        _, first = decide("file", b"12345", p, Budget())
        self.assertEqual(first, Budget(1, 5))
        self.assertEqual(decide("text", "1234", p, first), ("total_limit", first))
        _, full = decide("text", "123", p, first)
        self.assertEqual(full, Budget(2, 8))
        self.assertEqual(decide("file", b"x", p, full), ("count_limit", full))
        self.assertEqual(decide("text", "123456", p, Budget()), ("too_large", Budget()))

    def test_invalid_values(self):
        for value in (True, 0, -1, 1.1, "1"):
            with self.assertRaises(ValueError):
                Limits(default_min_bytes=value)
        with self.assertRaises(ValueError):
            Limits(max_artifact_bytes=26 * MiB)
        with self.assertRaises(ValueError):
            bounded_size([float("nan")], kind="json", cap=100)
        cycle = []
        cycle.append(cycle)
        with self.assertRaises(ValueError):
            bounded_size(cycle, kind="json", cap=100)


if __name__ == "__main__":
    unittest.main()
```

## 6. Required repository verification

- Replace obsolete tests tied to row or character counts. Test each kind at minimum − 1, minimum, minimum + 1, maximum − 1, maximum and maximum + 1. Include UTF-8 emoji, escaped controls, large keys, nested objects, booleans, nulls, empty containers, deep data, repeated names, heterogeneous lists and rows with inconsistent columns. Verify exact compact bytes against an independent serialization oracle.
- Exercise the production callback through normal and fixed agents, text and structured MCP mirrors, raw OpenAPI files, duplicate filenames, mixed results, disabled capture, self-query exclusion and legacy metadata. Verify individually small fields cannot collectively bypass capture. Check body removal in actual model requests, history, logger output and Kafka events.
- Test 9, 10 and 11 candidates, exact total, one byte over, a rejected large candidate followed by a smaller valid one, stricter legacy file quotas and both forms of configuration. Exercise simultaneous requests with different policies, reordered async completion, repeated retries and rollbacks. Verify that rejected items do not consume budget and that references never precede commit.
- Run the existing real PostgreSQL suite with `ARTIFACT_IT_PG_URL` pointing to a disposable integration database. Verify byte-for-byte file reads, JSON text recovery, table queries, a structured write above the old cap, legacy rows, ownership checks, expiry and concurrent retries. Report skipped tests explicitly. Never use production data.
- Check peak memory and latency for a near-limit mixed result under concurrent calls. Verify repeated rejections do not create unbounded error lists. Run the affected Executor suite and existing delivery regression tests, then `git diff --check`. Update `artifact-lifecycle.md` and configuration examples. Report files changed, test counts, blockers, measured resource use and any compatibility changes.

**Completion criterion.** Demonstrate the worked cases through the real callback. Show the committed rows and compact model-facing results using synthetic data. Distinguish reference-policy tests, repository tests and PostgreSQL integration evidence in the completion report.
