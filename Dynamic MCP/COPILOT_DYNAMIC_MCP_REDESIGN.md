# Dynamic MCP redesign and live verification

**Copilot implementation brief · DEV · 9 December 2026**

Implement this change in the Dynamic MCP repository. Start with Phase 0 and continue through Phase 7. Write code, migrate test fixtures, run the tests, exercise real endpoints and produce evidence. A plan alone is incomplete. Follow repository instructions, preserve unrelated changes and keep each phase reviewable. Do not push, deploy, modify shared data or restart shared services without the corresponding authorization.

## 1. What success looks like

A team can onboard a simple HTTP API by describing one business endpoint, its inputs, its approved outputs and its access policy. The existing platform saves the definition. After a manual restart, Dynamic MCP exposes one native FastMCP tool with the expected public contract. Adding another business team requires no domain-specific Python changes.

| Owner | Responsibility |
| --- | --- |
| Agentic Platform UI and backend | Capture the definition, apply approved defaults, validate before publishing, write PostgreSQL and manage agent associations. |
| Dynamic MCP | Read published definitions once at startup, validate the complete snapshot, register tools, enforce governance and execute bounded HTTP requests. |
| Agent Executor | Discover and call tools over MCP using the existing association and identity flow. |
| Environment owner | Maintain approved destinations, authentication profiles, CA trust, secret mounts, access policies and identity integration. |
| Operations | Activate changes by manually restarting all relevant replicas and comparing snapshot revisions. |

Keep implementation changes in Dynamic MCP and its own tests, deployment configuration and documentation. Deliver a schema and examples for the existing UI/backend. If those projects are outside the checkout, document the handoff and verify their integration separately. Do not build another UI, writer, registry or workflow engine.

## 2. Decisions that govern every phase

- **One tool, one business endpoint.** Store one approved HTTPS URL or one fixed endpoint path under an approved base profile. Use one representation consistently. A token request and one existing OAuth 401 refresh/retry are authentication behavior. Never chain business calls, auto-fetch all pages or accept a destination from the caller.
- **One contract and one executor.** Replace the full and compact formats, expansion layers, separate runtime selectors and `operations[]` with one strict model. Keep a small helper for a genuinely different wire protocol when needed. No routing by tool name, domain, tags, business team, hostname or service ID.
- **DEV permits a clean cutover.** No permanent legacy readers, compatibility flags or dual execution. Preserve public MCP behavior for both current consumers. A change in storage format does not authorize a breaking change to the Agent Executor.
- **Prefer the smallest implementation.** Reuse FastMCP, Pydantic, HTTPX, SQLAlchemy and the installed Lumen library. Use ordinary functions and typed models. Avoid new frameworks, plugin systems, expression languages, arbitrary scripts, SQL in tool rows, generic transformations, DAGs and speculative abstractions.
- **Preserve intentional limits.** GET and POST only, simple response paths, explicit field projection, bounded input and response sizes, timeouts, sanitized failures and approved authentication. Keep secrets outside tool rows. Do not introduce arbitrary caller-controlled headers.
- **Keep activation simple.** No poller, notification listener, refresh API, distributed cache or cross-pod coordinator. Each replica owns its immutable snapshot, clients and token cache.
- **Measure simplification.** Compare onboarding decisions, duplicated settings, parsing paths and maintained code before and after. Keep useful descriptions, validation and regression coverage even when they add lines.

## 3. How to work and report

Create one tracked report at `docs/DYNAMIC_MCP_REDESIGN_EVIDENCE.md`. Update it after **every phase**, including failed attempts and successful reruns. Give the user a short phase summary before moving on. Continue automatically when checks pass. If an external dependency is missing, mark the affected check BLOCKED, state the exact prerequisite and continue independent work. Fix regressions before relying on the affected behavior. Never turn a blocked live check into a pass based on a mock, screenshot or earlier run.

Use this template for each phase. Replace placeholders with observed facts.

```markdown
## Phase N — Title

- Status — PASS | FAIL | BLOCKED | PARTIAL
- Run — UTC timestamp, branch, commit, working-tree diff identifier, environment, tool versions
- Changes — files and symbols, behavior removed or retained, reason
- Verification — reproducible sanitized commands, exit codes, pass/fail/skip counts
- Result — expected versus observed, with a test name or sanitized artifact reference
- Live coverage — real components reached, simulated components, outstanding checks
- Recovery — rollback action, remaining risk, owner or prerequisite for any blocker
```

Record only safe metadata. Exclude raw payloads, customer or employee identifiers, internal hostnames, complete query strings, tokens, cookies, credentials, mounted file contents and authorization headers. Use synthetic examples in fixtures. Assert sensitive values in memory and emit booleans, counts and field names only. Review logs, generated evidence and Git changes before sharing.

## Phase 0 — Establish the baseline and resolve the wire contracts

1. Inspect repository guidance, the current diff, dependencies and entry points. Locate the actual files by symbol if paths differ. Read the current report and GCAD runbook. Treat the historical 83 passing tests and GCAD success as reference evidence only.
2. Run the unmodified suite in the project environment. Record pre-existing failures separately. Capture sanitized `tools/list` schemas, names, descriptions, annotations, metadata, versions and response envelopes for both tools. Inventory existing formats and tests before deleting anything.
3. With authorized read-only DEV access, inspect `gssp_agentic.tool_config` through the existing store and a scoped inventory if necessary. Count dynamic candidates, published, inactive, malformed and multi-operation rows. Identify shared metadata keys and consumers. Never dump the table. Determine whether outer `name`, `tool_type`, publication flags or other keys are required elsewhere.
4. **GCAD discrepancy.** The API owner confirms upstream GFCID filtering. The supplied DEV row shows only a local membership filter. The earlier live test returned one projected record. Neither shows the outbound parameter encoding. Inspect the API contract and actual outbound request construction. Establish method, parameter name, location, list encoding, response path and behavior for multiple and unmatched IDs. Use an approved bounded request. Never issue a broad unfiltered query to investigate.
5. **Octobot parity.** Compare the reference query builder with the current Dynamic MCP implementation. Determine filter requirement, date defaults, selected column rules, cursor semantics, count behavior, response path, identity requirements, token response key and effective timeouts. Check if the public schema requires `event_id`. A required output does not imply a required input.
6. Add characterization tests for verified behavior. Identify intentionally retired multi-operation tests and their single-endpoint replacements. If a published tool requires multiple operations, flag it for owner review. Never silently choose the first URL.

**Gate and evidence.** Provide the baseline run, sanitized inventory, two contract comparisons, unresolved assumptions and a file-by-file keep/change/remove table. Block only the dependent migration or live call when a wire detail is unresolved.

## Phase 1 — Define one authoring contract

Use the existing model module, typically `dynamic_tool_config.py`. Produce one canonical model and generate a machine-readable JSON Schema for the platform from it. Keep the shared outer metadata envelope intact. Validate owned sections strictly, reject unknown nested keys and ambiguous mappings, and prevent mutation of nested snapshot state. Parse YAML safely. Keep `tool_name` and public `description` authoritative in their existing columns.

| Setting | Authoring rule |
| --- | --- |
| `type` | The UI offers Standard HTTP (`http`, default) and Queryable HTTP (`queryable_http`). Both use HTTPS and the same executor. |
| `url`, `method` | One fixed destination per tool. Default GET only when omitted. POST must be explicit. Validate destination and profile together. |
| `inputs` | Map public name to type, description, required flag, constraints, request location and optional upstream target. Default target to the public name. Preserve string IDs and leading zeros. |
| `outputs` | Map public name to source, type, description and required flag. Default source to the public name. Support object or list results and an optional simple selection path. |
| `auth_profile`, `tls_profile` | Reference environment-owned profiles. Allow approved environment defaults. Missing required authentication must fail validation, never silently become anonymous. |
| `timeout_seconds` | Preserve current effective per-tool overrides, including the Events value of 160 seconds. Reconcile with the overall deadline and environment ceilings. Reject inconsistent settings. |
| `published` | Default false for new tools. Preserve the meaning of disabled and draft rows. Do not accidentally promote previously disabled tools during conversion. |
| `domain`, `tags` | Optional descriptive metadata only. Preserve existing values and avoid domain eligibility checks. |
| `governance` | Sibling of `dynamic_tool_config` under `tool_metadata`. Resolve as specified in Phase 4. |

Use sensible defaults only where semantics are clear. Preserve validated path, query and JSON body mappings, static parameters, supported generated headers and response selection where needed. Reject conflicting parameter destinations, unsupported methods, missing path bindings, unsafe URLs and reserved header overrides. Do not expose internal connection or pagination controls as arbitrary MCP arguments.

### UI contract for the HTTP type

Present one **HTTP type** dropdown. Standard HTTP can still send ordinary query parameters. Select **Queryable HTTP** for APIs that support field selection and offset pagination with the conventions below. Use it for Events. Never infer the type from a URL, tool name, team or domain.

The following is the entire preset selection inside an otherwise complete definition.

```yaml
dynamic_tool_config:
  type: queryable_http
```

Implement these defaults once in the typed configuration model. Display them in a collapsed **Advanced query settings** panel. The UI saves only the selected type and explicit overrides. The backend validator, CLI, startup, schema preview and snapshot revision must agree on the effective settings. Do not duplicate constants across services.

| Advanced field | Code default | How the request uses it |
| --- | --- | --- |
| `query.select_parameter` | `$select` | Translate permitted requested fields into upstream column names. |
| `query.offset_parameter` | `skip` | Start at zero and derive later offsets from validated cursors. |
| `query.limit_parameter` | `take` | Use the validated page size within the configured bounds. |
| `query.constants.skipCount` | `true` | Send the literal query value `true` unless overridden. |

Example of a partial override for a different compatible API. Both omitted names still use their defaults. Resetting a field in the UI removes its override.

```yaml
dynamic_tool_config:
  type: queryable_http
  query:
    limit_parameter: pageSize
    constants:
      skipCount: false
```

- Merge at the individual field level. Preserve explicit false. Reject null, blank names, unknown settings and collisions among generated, constant and mapped parameters. Never accept preset overrides as MCP call arguments.
- Apply the preset only to `queryable_http`. For `http`, omit generated selection and paging keys and reject preset-only settings. Keep normal input-to-query mappings available for both types.
- These defaults define parameter names and one constant. They do not determine authentication, entitlement, method, response layout, page limits or data classification. Preserve existing Events behavior separately. Keep the original type and overrides distinct from resolved values when editing.
- Test omitted and explicit `http`, preset alone, single override, false override, reset, invalid keys and collisions. Compare the actual serialized Events request with the Phase 3 golden test. Confirm only intended fields change and that a standard HTTP call receives no preset parameters.

### Illustrative authoring examples

These examples show the intended shape of **tool_metadata**. They are design fixtures, not deployment payloads. Replace placeholders with verified values in environment-specific inputs. Finalize and test the exact schema in this phase. Document every deviation and ship complete sanitized samples that validate against it. The public tool name and description live in database columns.

**Banker Intelligence** — `banker_intel_gcad_search`. The query location below is provisional. Prove where and how the upstream expects the list before publishing.

```yaml
dynamic_tool_config:
  type: http
  url: https://gcad.example.invalid/api/v1/datasets/gcad/records
  method: GET
  published: false
  tags:
    - banker-intelligence
    - gcad
  inputs:
    gfcids:
      type: string_list
      description: Global Financial Client IDs to retrieve.
      required: true
      min_items: 1
      max_items: 50
      location: query
      target: REPLACE_WITH_VERIFIED_PARAMETER
  response:
    collection: true
  outputs:
    gfcid:
      type: string
      required: true
      description: Global Financial Client ID.
    account_number:
      type: string
      source: accountNumber
    account_type:
      type: string
      source: accountType
    kyc_status:
      type: string
      source: kycStatus
      description: KYC status.
    kyc_expiry_date:
      type: string
      source: kycExpiryDate
      description: KYC expiry date.
    pending_action:
      type: string
      source: pendingAction
    action_due_date:
      type: string
      source: actionDueDate
    status:
      type: string
      description: Record status.
```

**Octobot Events** — `query_as_events_entitlements_v2`. Resolve the trusted service ID at authoring or deployment time. Selecting the queryable preset supplies the four query defaults without a query block. The helper must preserve the public field-selection and pagination contract.

```yaml
dynamic_tool_config:
  type: queryable_http
  url: https://data.example.invalid/api/services/REPLACE_WITH_APPROVED_ID/filter
  method: GET
  published: false
  tags:
    - asset_services
    - events
  auth_profile: approved_data_access
  tls_profile: approved_uat
  timeout_seconds: 160
  inputs:
    event_id:
      type: string
      description: Ten-digit corporate action event identifier.
      pattern: ^[0-9]{10}$
      location: query
      target: CORP
  outputs:
    event_id:
      type: string
      source: CORP
      required: true
      description: Corporate action event identifier.
```

Do not invent a default Events response layout, unbounded search or permissive policy from this illustration. Preserve the existing public result envelope and verified subject requirement. Capture the actual upstream response shape and document how the approved profile and query settings supply these behaviors.

**Gate and evidence.** Show resolved preset defaults and override tests, including preservation of false. Parse both replacement fixtures, validate generated schemas, and demonstrate rejection of invalid examples, including a second URL, legacy formats, extra keys, conflicting mappings and invalid bounds. Show a field-by-field mapping from both old rows to the new contract, default, profile or intentional removal.

## Phase 2 — Simplify startup and native registration

- Update `tool_config_store.py`, `server.py`, `dynamic_tool.py` and related validation. Read only dynamic candidates. Ignore unrelated platform rows. Apply the verified publication rules before activating a tool. Fail the candidate snapshot on invalid eligible rows. A legacy published dynamic row must produce an actionable error rather than disappear.
- Validate the complete snapshot before exposure. Check schemas, profile resolution, approved destinations, governance declarations, quality and collisions. Generate deterministic revisions over the effective tool definitions including governance. Keep stable ordering.
- Register each definition as a native FastMCP tool. Preserve generated input/output schemas, annotations, metadata, per-tool deadline and standard discovery. Remove operation names, operation aggregation and dispatcher-style interfaces.
- Preserve rollback of additions from a failed registration. Keep the prior governance catalog intact on failure. Replace it only after successful registration. Keep readiness unavailable until complete startup. Close the store and clients on shutdown and failed startup.
- Preserve the existing MCP path, readiness endpoint, stateless transport and supported route variants. Do not query PostgreSQL on each tool call.

**Gate and evidence.** Run store, startup and registration tests. Show deterministic revisions, mixed-table handling, disabled rows, invalid snapshot refusal, collision rollback, readiness and cleanup. Prove startup does not write to the database or leak partially registered tools.

## Phase 3 — Consolidate execution without losing behavior

Refactor `executor.py`, `http_client.py`, runtime validation and schema generation around one call path. Validate inputs and identity, build one request, apply the approved profile, send it, select the response, project approved fields and return the existing structured result. Reuse the same HTTP client, authentication, deadline and failure handling throughout.

### GCAD acceptance

- Accept only 1–50 string GFCIDs. Reject unexpected properties, empty lists, invalid item types and 51 items before outbound access. Preserve the published input and output descriptions.
- Send the requested identifiers using the verified API encoding. Prove the exact outbound mapping in a transport test with synthetic values. Test single, multiple and unmatched identifiers. Do not infer upstream filtering from a locally filtered result.
- Keep the existing membership safeguard until upstream filtering is proven. If a response contains an unrelated identifier, fail safely or discard the unrelated record according to the verified public contract. Never expose it. Avoid a general-purpose filter language.
- Return the existing `structured_content.tool_output` list. Allow only the eight fields in Phase 1. A missing required field or invalid type fails safely. Preserve optional missing/null behavior. Show that extra upstream fields disappear.

### Events acceptance

Use the following synthetic request as a golden test for the query builder. Its URL represents a single business endpoint. Keep the base URL and service ID fixed by trusted configuration.

```text
GET /api/services/<approved-service-id>/filter?skip=0&take=50&skipCount=true&%24select=CORP&CORP=0000000042
```

- Map `event_id` to `CORP`, preserve all ten digits and encode values exactly once. Compare decoded parameters and check for double encoding. Query order need only match if the upstream requires it.
- Resolve `requested_fields` against the output allowlist. Translate approved field names to provider columns for selection and back to public names on return. Reject unknown columns, invalid limits and malformed cursors before network access.
- Preserve opaque cursor to offset conversion, existing page bounds, optional date windows and supported filter semantics. Verify the existing handling of `$query`, `from` and `to` before exposing anything. Never accept raw query fragments from an agent. Preserve single-page behavior.
- Preserve the existing public fields `data`, `total_count`, `truncated`, `next_cursor`, `as_of`, `source` and `data_classification` with their actual types, nullability and outer wrapper. Do not manufacture a count when the provider omits one.
- Keep required verified delegated identity. Resolve the token endpoint, client credentials, issuer, audience, token response key and client ID header through an environment-owned profile. Preserve correlation IDs and derive `X-SOEID` only from a verified subject. Do not accept it as a tool input.
- If simple mappings cannot express the protocol, isolate a small request/response helper selected by explicit protocol settings. Keep its functionality tested and reusable. Do not recreate a second execution engine or encode Octobot business rules in the shared path.

### Shared transport acceptance

Preserve approved HTTPS hosts and suffix boundaries, named CA profiles, certificate verification, disabled redirects, client reuse, authentication modes and bounded token and data response streams. Check declared length and actual bytes. Preserve token caching with per-key async locks, expiry handling and a single forced refresh on OAuth 401. Bound the entire call including retry by the tool deadline. Avoid new automatic retries, especially for non-idempotent requests. Sanitize all failures.

**Gate and evidence.** Supply a before/after public schema diff, synthetic request assertions, projected field-set checks and tests for malformed responses, timeout, oversized streams, redirects, invalid host suffixes, concurrent refresh and repeated 401. Prove an unrelated synthetic team can register and invoke an ordinary tool without edits to Python routing.

## Phase 4 — Preserve Lumen governance and simplify profiles

Reuse the installed Lumen package and existing registry, middleware and CLI. Confirm the installed package version and its actual validation rules. Keep governance independent from business metadata. Allow users to supply all seven fields. Apply approved defaults for omissions through the existing backend or shared validation path and verify the effective declaration at startup.

| Field | Resolution and validation |
| --- | --- |
| `owner` | Use a validated explicit owner or approved onboarding ownership. |
| `effect` | Use the approved action classification. A POST may be a read. Never infer permission from the HTTP verb alone. |
| `policy_ref` | Resolve an approved policy. Reject unknown or unauthorized references. |
| `required_scopes` | Derive from the approved policy when omitted. Explicit values cannot weaken enforced access. |
| `risk_tier` | Use an approved risk classification or require a value. |
| `data_class` | Use approved data classification or require a value. |
| `lumen_tool_id` | Derive from the exact database `tool_name`. Accept an explicitly matching value and reject mismatches. Check uniqueness and rename implications. |

### UI contract for policy and scopes

Treat these as tool onboarding settings. The caller never supplies its own authorization requirements. Reuse the platform’s existing approved policies and onboarding data. Do not build a new policy service.

| UI control | What the author sees and supplies | Default when omitted |
| --- | --- | --- |
| **Access policy** (`policy_ref`) | Searchable single-select of approved policies the author may use. Show the label, stable key, purpose and allowed action. Save only the stable key. | Use the explicitly designated approved default for this onboarding context and action. If none applies or the choice is ambiguous, require a selection before publication. |
| **Required scopes** (`required_scopes`) | Show mandatory scopes as locked chips. Allow authorized authors to add approved restrictions through an optional multi-select. Save scope identifiers as a YAML list. | Inherit the selected policy’s mandatory scopes. Omission never means unrestricted access. |

**Example user journey.** Suppose onboarding designates “Example lookup — read” as the default policy. Its key is `example_lookup_read` and its mandatory scope is `example:read`. Show both values immediately with an “Inherited” label. The author can publish without typing either value when the rest of the declaration validates. These are examples only. Never hardcode them as global fallbacks or derive scopes from the tool name.

1. Resolve the policy against trusted onboarding information. Reject invalid explicit selections instead of silently replacing them. If no approved default exists, allow draft saving but block governed publication and activation until resolved.
2. Show mandatory scopes from the selected policy and any approved additional restrictions. Enforce every mandatory scope and all additional required scopes. Preserve any other Lumen policy predicates. Reject attempts to remove mandatory scopes, unknown scopes and explicit empty lists that would weaken access.
3. On policy change, refresh inherited scopes and revalidate additional selections. Show the effective result before publication. Validate on the backend even for direct submissions. Persist resolved values for published rows so the read-only server can revalidate them against the current approved policy. Reject stale conflicts at startup.
4. Test defaulted and explicit equivalent declarations, additional restrictions, missing or ambiguous defaults, policy changes, unauthorized overrides and tampered submissions. Demonstrate that a caller lacking an additional required scope cannot discover or invoke the tool. Record the policy source and effective scope count without recording identities or tokens.

Example sibling declaration with synthetic policy values. The platform must validate these against an approved policy before use.

```yaml
governance:
  owner: example_team
  effect: read
  policy_ref: example_lookup_read
  required_scopes:
    - example:read
  risk_tier: medium
  data_class: confidential
  lumen_tool_id: banker_intel_gcad_search
```

If the installed library rejects exact tool names as IDs, record the failing test and required library change. Do not invent a prefix, bypass validation or silently change the ID. Missing mandatory policy information blocks governed publication or startup. A missing declaration must never switch governance off automatically.

- Test authorized discovery and calls, hidden discovery and denied direct calls. Verify missing scopes, disallowed actors and unverified subjects produce zero business requests. For required delegated identity, also verify zero token requests when the subject is missing.
- Preserve quality modes `off`, `audit` and `enforce`. Exact baseline exceptions must never override access-enforcement failures. Exercise candidate and live CLI validation, pagination auditing and meaningful exit codes.
- Review `environment.py`, Helm values/templates and sample profiles. Wire existing governance controls consistently. Keep external exposure disabled by default. Verify missing credentials, profiles or required verifiers fail safely. Keep test verifiers isolated from production.
- Keep production COIN integration and resource-level entitlement lookup explicitly unverified unless implemented and tested against an approved integration. Never treat a scope check as proof of record-level access.

**Gate and evidence.** Include the policy and scope resolution tests and the UI handoff. Show all seven explicit fields, default resolution, mismatched ID rejection, unknown policy failure, negative access checks, quality-mode outcomes and sanitized rendered deployment settings. Identify the verifier used in each test.

## Phase 5 — Prepare and rehearse the DEV cutover

1. Provide the two sanitized replacement definitions, schema, approved profile example, platform field guide and a reversible operator runbook. Keep the actual credentials and environment-specific values outside Git. Confirm the complete dynamic inventory again before cutover.
2. Use a temporary isolated database or disposable schema for migration rehearsal. Test a mixed catalog, unchanged unrelated rows and metadata, disabled entries, invalid definitions and deterministic startup. Rehearse restoring the old rows **and** old code together.
3. Use the existing backend for publication where available. If manual SQL is needed, deliver a reviewed, parameterized, transaction-based script for the authorized operator. Scope it to exact keys and expected previous versions or hashes. Assert row counts, preserve unrelated metadata and abort on drift. Never grant Dynamic MCP write access.
4. Coordinate the breaking storage change with consumers. Keep a protected rollback copy outside the repository. Validate all candidate definitions and environment profiles before the write. Avoid mixing incompatible readers during restarts. Coordinate a DEV maintenance window if necessary.
5. After authorized publication, manually restart every affected instance. Confirm identical expected revisions and tool lists on all replicas. If validation, readiness or parity fails, stop the rollout, restore the matching previous definitions and application version, restart and recheck.

**Gate and evidence.** Record rehearsal counts, unchanged-row checks, rollback results, authorized DEV change reference if performed, and per-replica readiness/revision comparison. If only rehearsal was possible, label the shared cutover BLOCKED. Never claim that a local fixture proves a DEV write.

## Phase 6 — Run live tests, including both business APIs

**Execute the tests yourself in the authorized development environment.** Implement a repeatable, opt-in integration test using the existing repository conventions. Keep live tests out of normal offline runs. Require explicit DEV/UAT targets, approved test IDs and credentials supplied through the existing protected mechanism. Fail the requested live run if prerequisites are missing or required tests are skipped. Never target production, fabricate identity, log business data or weaken TLS to make a test pass.

### Run procedure

1. Verify network access, trusted CA, read-only DEV database access, UAT profiles, permitted test identities and sample data. Bind a locally started service to loopback. Check the actual project CLI and environment names before using these PowerShell examples. Do not print environment dumps.
2. Run the project suite and candidate validator. Use the same interpreter for server and client. Confirm that the candidate is the version loaded by the running process. Validate policy and quality evidence under the appropriate mode.
3. Start the server in one terminal. In another terminal, use a real FastMCP client with Streamable HTTP. Assert readiness, initialization, `tools/list` and `tools/call`. Exercise the installed `validate-server` command with its verified arguments.
4. Run the matrix below. Store protected test inputs outside evidence. Use a sanitized correlation reference or authorized upstream telemetry to distinguish an actual UAT invocation from a fixture or cache. Record component-level outcomes separately.
5. Stop only the process you started. Restore temporary settings, verify cleanup and inspect tracked changes for sensitive content.

```powershell
# Repository root, after approved process-scoped settings have been loaded
$py = ".\.venv\Scripts\python.exe"
& $py -m pytest -q
& $py -m dynamic_mcp_server.cli validate-config --help
& $py -m dynamic_mcp_server.cli validate-server --help
& $py -m uvicorn dynamic_mcp_server.server:app --host 127.0.0.1 --port 8080
```

```powershell
# Second terminal, same repository and approved environment
$py = ".\.venv\Scripts\python.exe"
(Invoke-WebRequest -Uri "http://127.0.0.1:8080/ready").StatusCode
# Implement this file or use the repository equivalent and document the exact command.
& $py -m pytest -q tests/live/test_dynamic_mcp_live.py
```

Check each native command's exit code before proceeding. Do not pass identifiers or secrets on the command line. The proposed live test file must explicitly opt in and refuse unexpected hosts. For MCP calls use `http://127.0.0.1:8080/dynamic-mcp/mcp` for the local server or the separately approved DEV endpoint.

### Required test matrix

| ID | Exercise | Evidence required for PASS |
| --- | --- | --- |
| L1 | DEV PostgreSQL to running server | Real read-only snapshot revision matches expected candidate, readiness returns 200, authorized client discovers both expected names and schemas. Compare the current inventory rather than hardcoding a total of two. |
| L2 | GCAD single approved match | Real UAT call succeeds, structured list is present, expected match verified in memory, only approved fields returned. Record count and field names. |
| L3 | GCAD multiple and unmatched IDs | Confirm actual upstream mapping, ensure all returned IDs were requested and compare to known fixture expectations. Verify the no-match contract. |
| L4 | Negative MCP calls | Reject empty and oversized lists, extra property, invalid Events ID, invalid cursor and unknown tool. Check sanitized errors and prove zero upstream calls with instrumentation where available. |
| L5 | Events with verified identity | Real authorized token flow and UAT data call, correct selected columns and leading zeros, approved output mapping and pagination envelope. Record no token or identifier values. |
| L6 | Events pagination | With approved multi-page data, request a small page and use the returned cursor for the next call. Verify bounds, expected continuation and end behavior. If data cannot exercise continuation, mark that subcase BLOCKED and show deterministic coverage separately. |
| L7 | Lumen positive and negative paths | With governance enabled, authorized identity discovers and calls. Unauthorized identity cannot discover or directly invoke. Record verifier type and evidence of no denied upstream access. |
| L8 | Manual activation | In an isolated environment publish a harmless revision through the permitted writer. Confirm running snapshot stays unchanged until restart, then verify the new revision and restore the test state. Report shared replica checks separately. |
| L9 | Existing Agent Executor | Through an approved DEV agent association, demonstrate actual discovery and invocation for both tools. Record the association outcome and sanitized result shape. If unavailable, report this integration separately as BLOCKED. |

Exercise forced 401, malicious destinations, corrupted payloads, timeouts and oversize streams against a controlled test server. Do not induce outages or credential failures on shared services. Separate real upstream, local HTTP integration and mocked transport results in the evidence.

The earlier GCAD run used DEV PostgreSQL and UAT GCAD with governance disabled on loopback. It demonstrated functional execution only. If an equivalent isolated diagnostic is permitted, label it explicitly. It cannot satisfy L7. Do not use an unverified subject for a live provider call.

**Gate and evidence.** Supply a row per live case with UTC time, target class, application and snapshot revision, identity mode, expected and observed results, evidence reference and status. For a blocker, identify the missing access or data and the exact safe rerun command. A real database plus mocked API is only partial coverage.

## Phase 7 — Remove obsolete code and perform final regression

- Remove obsolete format expanders, multi-operation aggregation, duplicate execution branches, unused settings, stale examples and dead imports after the replacement tests pass. Inspect dependent CLI, deployment, schema and documentation references. Keep necessary protocol behavior and shared platform metadata.
- Run the full offline suite, repository lint/type checks and Helm rendering/tests where configured. Run `git diff --check`. Review skipped tests, dependency changes and deleted tests with reasons. Re-run affected live checks against the final revision. If a late change affects execution, repeat both business paths.
- Update onboarding instructions with one minimal example, both complete sanitized tool definitions, the seven governance rules, policy and scope inheritance, both HTTP types and partial overrides, profile responsibilities, publication/restart steps, verification commands and rollback. Include how to add a third unrelated tool without code changes.
- Verify no new database writer, production route, domain branch, workflow engine or compatibility parser remains. Confirm the generated authoring schema matches runtime validation.

**Gate and evidence.** Provide final test counts, before/after complexity measurements, remaining exceptions, the final live matrix and a concise list of changed files. Explain any behavior change visible to existing consumers.

## Final response required from Copilot

Return a short decision summary and link the evidence report, generated schema, both examples, migration/rollback runbook and live test harness. Include the following table with actual outcomes.

| Area | Verdict | Evidence or next action |
| --- | --- | --- |
| Phases 0–7 | One row per phase | Test command, exit code and report section |
| Public contract parity | Separate result per tool | Schema comparison and fixture assertions |
| Live GCAD and Events | Separate result per tool | UAT evidence and limitations |
| Governed access | Explicit verifier and result | Allowed and denied cases |
| Platform integration and restart | Separate results | Agent Executor, writer and replica checks |
| Release readiness | DEV outcome and remaining production gaps | Outstanding prerequisite and owner |

Use **implementation complete** only when the code and required regression checks pass. Use **live verification complete** only when every required live case has passed against the final applicable revision. Otherwise state exactly what passed and what remains. Never claim production readiness from DEV/UAT tests.
