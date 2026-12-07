# Lumen MCP Governance | Simple adoption, unchanged protections

Apply the compatibility rules on every change. Execute the implementation brief only when asked to simplify Lumen or implement a named phase. For unrelated requests, stay within scope.

## Primary goal

Make a native FastMCP server easy to govern. Keep the team's existing registration and business code. Provide one public async entry point, govern(), with one reusable service configuration and one explicit profile assignment per tool. Keep all current low-level APIs. The short path must produce the same complete declarations, public schemas, access decisions, audit behavior and release obligations as an equivalent manual integration.

**Implementation order** — Baseline, thin setup helper, parity tests, then the additional assurance work below. Start by inspecting actual source, exports, tests and CI. Reuse existing capabilities. These names describe a proposed API, not evidence of an existing implementation. Do not build a new framework.

## Non-negotiable rules

- Keep existing imports, defaults, validation, serialization, error contracts, supported versions, explicit registration, native mappings, configuration declarations and Ruleset 3.1 behavior. Leave legacy consumers unchanged. No new required fields on existing APIs.
- Admit exactly one binding for every registered tool/version. Catch omissions, duplicates, stale mappings, ambiguous versions and policy conflicts before serving. Reject the complete invalid candidate. Preserve any previously active snapshot.
- Keep verified request-local identity, independent discovery and direct-call authorization, all policy AND tool scopes, literal-True entitlement approval when configured, timeouts, mutation retry safety, output redaction, typed errors, sanitized audit, HTTP Origin and binding checks. A denied call must enter the handler zero times.
- Never invent authorization, ownership, effect, risk, classification, entitlement, idempotency, trusted identity, business purpose or evidence. Never infer that a read is low risk. A shorter declaration must resolve to the complete validated contract. Fail clearly on missing required facts.
- Keep mandatory failed or unverified checks blocking promotion. No automatic certification. Keep network-based observation, benchmarking, reporting and optional tooling outside normal imports and request handling.
- No mandatory dependency additions, new background workers, import-time I/O, per-request schema generation, duplicate middleware, global registries, new central service or database access. Reuse the existing policy engine and request path. Resolve static configuration once per candidate. Always check current caller and resource access on every applicable request.
- Run the baseline before changes, add characterization tests, then rerun the full available suite and compare old versus new behavior. Never weaken tests, silently replace approved snapshots or hide a security defect for compatibility. Keep unrelated work intact. Do not commit, publish, deploy, push or modify production settings. Preserve REGISTRATION_RULES and enforced_rules=None semantics. Keep the original policy storage and transaction responsibilities with the host.

## First example teams should see

Proposed quickstart inside a service that already registers its tools. The shared settings and profile come from the consuming service. They are real configuration, not library globals. Provide the complete runnable definitions in the repository example.

~~~python
from lumen_mcp_governance import govern
from .governance import settings, account_read

async def build_app(server):
    return await govern(
        server, settings,
        tools={"accounts_get_account": account_read},
    )
~~~

Serve the returned ASGI app using the existing host. The business function remains registered once with native FastMCP. Never start a listener inside govern(). Do not expose the original ungoverned app on another route.

## Implementation plan

Complete Phases 0 and 1 first. For a request to simplify the library, deliver that path and the regression matrix first. Preserve all existing protections. Run or extend the tests needed for parity and production safety in that change. Do not make optional scanners, reporting, benchmarking infrastructure or unrelated enhancements prerequisites for adoption. For a full roadmap request continue with Phases 2–5 as independent changes.

### Phase 0 — Establish the baseline

1. Read repository instructions, README, DEVELOPER_GUIDE.md, package metadata, lockfiles, CI workflows, examples, public exports and tests. Locate models, standalone registration, registry, identity, middleware, transport, redaction, audit and quality code by symbol. Do not assume filenames from the guide are current.
2. Record the starting revision, supported Python and FastMCP versions, dependency versions and normal test commands. Prefer repository commands. If applicable, run python -m pytest -q, the configured lint and type checks, and the package build. Distinguish existing failures from new regressions. Use the approved internal dependency source. Never substitute an unrelated public package.
3. Inventory public exports and signatures, model field aliases and defaults, serialized declarations, errors, audit event keys, public tool schemas and annotation values. Record representative Ruleset 3.1 reports for passing, failing, unverified and inapplicable cases. Use synthetic fixtures. Normalize only volatile values such as timestamps and correlation IDs.
4. Add unchanged-consumer tests for a decorated server, a native mapped server, a configuration-backed server and a mixed server with different tools. Test one tool with two versions where supported. Include a caller with no visible tools. Capture the real observed behavior before refactoring.
5. Compare actual code to the guide. The guide describes Python 3.12–3.14, compatible FastMCP 3, timeout and redaction enabled, automatic envelopes disabled, optional entitlement, and missing Origin allowed by default. Verify each against the installed build. Report discrepancies. Never change a default just to match this file.

**Exit condition** — A reproducible baseline exists. Document unavailable dependencies or jobs. If the package cannot run, continue safe inspection, documentation and test preparation. Mark runtime-dependent changes unverified and do not declare them ready for release.

### Phase 1 — Deliver the simple integration path

Keep the advanced APIs intact. Use the existing startup order. Load validated policies, inventory registered handlers, expand profiles into bindings, validate and reconcile the complete candidate, verify production settings, attach existing middleware once and build the hardened HTTP app. Work on an unserved candidate. If rollback of native handler changes is unsafe, use a fresh instance for refresh. Await the helper inside the host lifecycle without starting another event loop.



#### One setup call per server

- Prefer a single public helper named govern. Keep the normal import short. If the repository already has a suitable helper, adapt or alias it without creating several parallel setup styles. Do not rename the package, legacy functions or already published tools.
- Accept an existing FastMCP server, typed settings and a mapping of tool references to approved profiles. Return the hardened HTTP ASGI application for this convenience path. Preserve existing in-memory and non-HTTP integration APIs. Do not imply HTTP protections cover other transports.
- No new required configuration format, YAML file, environment variable, SQL table, plugin registry, base class, module scan or second decorator. Use existing Python models. Add at most one small settings model and one immutable profile model if no equivalent exists. Prefer familiar names such as Settings and Profile where they do not collide. Reuse existing validators.
- Use one source of truth for each fact. A service team supplies reviewed policies, verifier, entitlement implementation where required, HTTP settings, team ownership and approved profile defaults once. Tool authors supply their normal typed FastMCP function, useful public description and one profile selection. Make per-tool exceptions explicit. Avoid putting full duplicate tool inventories into settings and the call.
- Provide a ready-to-copy example configuration with synthetic data. Show where every value comes from, including the verifier, policy, enterprise ID and entitlement callback. Supply separate test-only and production wiring. Production must never quietly select a static identity or unapproved allow-all rule. Keep any local example in memory and away from a network listener.
- Include a complete minimal production integration example with a real approved validator interface, typed policy, application entitlement dependency and ASGI lifecycle. Identify required host inputs clearly. Keep secrets out of examples. Do not move the same 15 settings into a mandatory per-tool dictionary and call that simplification.

#### One binding per tool

- Use actual registered names, versions, descriptions, input and output schemas. A simple name is accepted only when exactly one registered version matches. For multiple versions support an explicit (name, version) reference using existing version semantics. Never guess the latest version or assume every tool has version "1". Detect duplicates before converting an inventory to a dictionary.
- Where an approved existing helper provides a safe handle to a registered native function, allow reuse of that handle instead of typing a name again. Do not depend on undocumented FastMCP attributes. Avoid exposing multiple equivalent public aliases.
- For an existing native tool, use mapping_from_tool or its current equivalent. For new tools, show ordinary FastMCP registration plus the same mapping. Preserve the Lumen decorator path and its metadata-only semantics. For configuration-backed tools, accept already validated declarations through the existing path. Mixed servers must reconcile all sources together exactly once. Never silently prefer one binding over another.
- A reusable profile is shared by tools with the same reviewed controls. Example names account_read and account_update are service-owned, not mandatory global constants. A read profile must never be selected automatically for an unknown tool. A mutation needs reviewed write semantics. Provide one example where two reads share a profile and a write requires its own policy and subject.
- Read purpose from a reviewed existing description when it satisfies the current contract. Otherwise require the missing guidance. Derive an optional display title from a name only on explicit request. Do not replace existing descriptions, insert filler, rewrite public names to satisfy naming rules or silently fabricate example inputs. Preserve existing enterprise IDs. A new ID must come from an approved stable assignment or a service-owned persistent ID strategy. Do not regenerate an ID on rename.
- Resolve static settings in one place. Use server defaults, then the selected profile, then permitted tool-specific overrides. Reject unknown or contradictory options. Enforce protected requirements after resolution. Required scopes are additive, effective deadlines and budgets cannot exceed approved limits, and a profile cannot disable mandatory redaction or entitlement. Preserve original policy references and explicit tool scope semantics. If metadata requires a repeated value, populate it from the reviewed source once without changing existing semantics.
- Never expose internal profile objects, verifier settings or private policies on the wire. Reuse existing public metadata serialization. Provide sanitized startup diagnostics that identify the tool, version, offending setting, its source and a concrete fix. Example — “accounts_update_account v2 requires a verified subject. Select a write policy with requires_subject enabled.” Aggregate independent errors in one validation pass where possible. Preserve legacy exception types on old APIs.

#### Keep the runtime lightweight

1. Perform inventory, profile resolution, schema inspection and full catalog reconciliation at assembly or explicit refresh. Reuse the existing runtime registry and middleware without an extra per-request wrapper. Do not cache user authorization decisions globally.
2. Keep the evaluator independent of evidence gathering. Load optional test clients, scanners, benchmarks and report exporters only when invoked. Keep existing public re-exports working. No shell commands, configuration polling, disk reads or new network calls on the tool hot path.
3. Measure the old and new integration with identical controls, tool catalogs and fake dependencies. Report required dependency changes, built wheel size, cold import time, setup time, peak memory, tools/list and tools/call p50 and p95. Compare representative small and large catalogs. Document hardware, versions, repetitions and variance. Investigate reproducible regressions before recommending adoption. Do not invent throughput or zero-overhead claims.
4. Prefer deleting duplicate internal glue covered by tests to adding abstraction layers. Keep currently supported user-facing features intact. Avoid bundling deployment infrastructure, dashboards, policy storage, custom token crypto or business transaction logic.

#### Acceptance test for simplicity

A consumer starting with a registered native server and approved shared settings can integrate with one Lumen import, one setup call and one profile selection per tool. Adding a second tool using the same profile requires only its ordinary FastMCP implementation and one new binding. The consumer does not construct the registry, enumerate native tools, reconcile, install middleware, or build the HTTP wrapper manually. The library still performs each required step.

Compare the short example against a manually assembled equivalent. Verify exact public names, versions, schemas, metadata, annotations, allowed and denied tool sets, typed errors, handler counts, sanitized audit fields and quality decisions. Include missing profile, ambiguous version, unknown policy, absent entitlement, scope weakening, duplicate initialization, cross-request isolation, two independent servers and a failed refresh. Exercise the returned ASGI route through a real client with synthetic identities. Verify a second setup attempt cannot double-register middleware or leave partially configured handlers.

#### Simplify examples without breaking contracts

- Consolidate repeated routing prose in examples. Preserve routing_guidance, purpose and their existing precedence. Keep title, lumen_tool_id, tool version and governance contract version distinct. Preserve the existing seven-field envelope and server-wide envelope_responses behavior. Introduce a smaller single-record response only as a separately versioned opt-in contract with matching schema and client tests.
- Keep approved verbs and five-section description rules unchanged under Ruleset 3.1. Propose alternate advisory treatment under a separately named future ruleset. Do not reclassify blockers in place.

**Phase 1 deliverable** — Put a short before-and-after example at the top of the README. Include one complete, executable, dependency-minimal sample and a migration table mapping each legacy step to the helper. Show how to revert to manual setup on a fresh server. Keep advanced configuration and release CI in separate sections. Report service setup lines and repeated lines per tool before and after, including the shared settings definition so the comparison is honest.

## Further improvements for the full roadmap

### Phase 2 — Collect real release evidence

Build or extend a test-only collector adjacent to the quality engine. Keep it out of request processing and normal package imports. Prefer the repository's existing test client and evidence models.

- Start an isolated candidate through its actual supported MCP transport. Initialize the client, record negotiated capabilities and read every tools/list page until the cursor ends. Detect repeated cursors, incomplete reads and failures. Inspect the exact visible names and versions for each identity, not only counts. Use a trusted complete inventory to detect tools that no test covered.
- Exercise an allowed identity and a restricted one with the same valid business inputs. Establish a successful positive control first. Directly call a hidden tool and verify the expected authorization error plus zero handler entries using a request-scoped spy at the first line of the synthetic handler. A timeout, unknown tool, malformed input or failed connection is not proof of authorization.
- Cover wrong issuer, wrong audience, invalid signature, expiry, future not-before, invalid and duplicate Origin, malformed arguments, entitlement denial and outage, output redaction, collection limits, typed errors and slow handlers. Only use synthetic data and isolated side-effect-free fixtures. Never invoke real payment or mutation endpoints.
- Populate existing evidence fields from observations. Associate the report with the candidate revision, catalog and policy revisions, dependency versions, Ruleset, identity label, transport and run identifier. Use a companion manifest if changing an existing model would affect consumers. Do not store access tokens or sensitive payloads.
- Call evaluate_observed_catalog using its actual signature. Preserve evaluate_quality. In the new release job, reject absent, incomplete, stale or mismatched evidence and evaluator failures. Enforce assessment.promotion_allowed and emit useful rule ID, tool, field and correction details. Never replace missing observations with True or zero.
- Keep existing release jobs unchanged until the new collector has been compared against representative builds. Supply a separate example job or explicitly invoked command. A required job must fail on missing evidence, never skip to success.

**Acceptance** — A measured successful call followed by a denied call produces one allowed entry and zero denied entries. Removing mandatory evidence blocks promotion. A measured denial that entered a handler fails. A report from another revision cannot authorize this build. Identical evaluator inputs produce identical results.

### Phase 3 — Add production configuration checks

Provide an explicit production validation entry point or reuse an existing production configuration model. Keep legacy constructors and local test helpers usable. Validate before serving traffic. Report all actionable configuration errors without exposing credentials.

- Reject StaticIdentityVerifier and TestHeaderIdentityVerifier in the production path. Require a recognized approved verifier or an explicitly trusted application adapter. Check configured issuer, intended audience, expiry enforcement and an approved signature/key validation path. Do not interpret an arbitrary object or raw header as proof of authentication. Do not add a custom cryptography implementation.
- Preserve actor, actor type, subject and tenant as distinct concepts. Keep claim mapping configurable because issuers differ. Verify delegated subjects and tenant context where the domain policy requires them. Do not assume sub is universally an employee ID. Keep HTTP authentication failures distinct from authenticated tool denials.
- Flag policies with no effective restrictions for review. Retain empty actor allowlist semantics in existing APIs. Compute effective scopes as the union of policy and tool requirements. The caller must have every required scope. Never let an override subtract policy scopes.
- For tools marked by an approved service policy as requiring resource checks, reject missing enforcement in the new production path. Support an explicitly reviewed downstream enforcement contract only when its tests demonstrate equivalent protection. Never use a default callback that grants access. Preserve sync and async callback support. Only literal True permits access. Test False, None, 1, exceptions and timeouts.
- Exercise actor, subject, tenant, action and resource together. For search tools demonstrate that the service filters rows, counts and continuation tokens before disclosure. Keep domain decisions in the application.
- Validate declared timeouts and required redaction against effective middleware settings. Require explicit reviewed remote binding, an approved gateway and an Origin policy appropriate for actual clients. Test allowed, denied, duplicate and missing Origin separately. Do not force all server-to-server clients to send Origin or weaken invalid-Origin rejection.

**Acceptance** — Existing development examples continue to run. Explicit production assembly rejects unsafe settings before traffic. Parallel requests and cancellation do not transfer identity between callers.

### Phase 4 — Protect results, errors and mutations

- Retain typed governance_error payloads, documented retry semantics and protocol-level error handling. Provide an opt-in safe exception boundary for unexpected application errors. Return a generic typed INTERNAL response with safe correlation information where supported. Preserve cancellation and control-flow exceptions. Do not expose raw database messages, stack traces, tokens or request arguments. Keep legacy exception propagation available for existing integrations.
- Inspect actual serialized tools/list metadata. Define a reviewed public-field projection for new hardened integrations. Keep private policy internals and secrets out of new metadata. Preserve fields needed by legitimate clients and the observed-catalog evaluator. If projection would remove an existing public field, use a new explicit contract and migration tests.
- Check text blocks, structuredContent, nested arrays, error paths and duplicated representations after redaction. Preserve the application redactor extension point. Use synthetic markers to verify no leakage into logs, traces or audit events. Do not claim generic secret detection covers every business identifier.
- Validate the final serialized structured success result against its advertised outputSchema after redaction, formatting, wrapping and budget enforcement. Test required nullable fields, false, zero, empty lists, existing envelopes and non-structured results. Prevent double wrapping. Keep legacy formatting unchanged by default. In strict mode, fail safely on incompatible output. Do not expose invalid raw content as a fallback.
- Verify list budgeting with multibyte strings, nested results, a single oversized record and opaque pagination. If only rows 1–30 of a 100-row backend page fit, continuation must resume at 31. Never invent or reinterpret an opaque cursor. Require a service-resumable strategy, smaller source pages or a controlled error in the new mode. Document supported payload types and estimation limits.
- Verify read timeouts remain retryable under the existing contract and mutation timeouts remain non-retryable. Demonstrate a committed synthetic write followed by a lost response. Provide a service-owned operation-ID and status-lookup example. Do not add transparent retries or imply an idempotent annotation ensures exactly-once execution.

**Acceptance** — Existing success and error snapshots remain compatible. New strict-path tests catch output drift and leaked synthetic markers. Denied writes have zero entries. A write timeout after entry cannot cause automatic replay.

### Phase 5 — Detect drift and improve operating visibility

- Generate a deterministic, sanitized manifest of registered tool names and versions, public schemas, descriptions, annotations, stable identifiers and reviewed policy revisions. Compare with an independently approved baseline in CI. A regenerated mapping from a changed handler cannot serve as its own approval. Preserve meaningful array order and distinguish absent values from explicit nulls.
- Add an advisory scanner for suspicious model-facing descriptions, titles, examples and nested schema text. Reuse existing scanning facilities. Flag misleading instructions, concealed text, requests for credentials and conflicts with declared effects. Report the field path and a safe finding. Test normal domain language and false positives. Never execute text, call an LLM, auto-rewrite descriptions or treat scanning as proof of safety. Keep the scanner outside Ruleset 3.1 scoring unless a new ruleset is explicitly selected.
- Expose the active catalog and policy revision through a safe optional diagnostic hook. Test failed refresh, concurrent reads, request consistency and cancellation. Distinguish an atomic in-process registry update from fleet-wide consistency. Document how the host compares pod revisions, handles stale policy and urgently revokes access. Do not implement a cluster coordinator inside this library.
- Use existing telemetry hooks where possible. Measure discovery and call latency, denials, timeouts, redaction failures and catalog rejection. Avoid raw arguments, tokens, user identifiers and unbounded metric labels. Provide an opt-in benchmark comparing ungoverned and governed runs under the same load, with p50, p95 and p99 and separate entitlement latency. Never report invented performance figures.
- Document where rate limits, concurrency limits and downstream deadlines are enforced. Integrate with existing platform hooks if present. A RATE_LIMITED error enum does not implement a quota. Avoid adding a second retry loop or a process-local counter marketed as a distributed limit.
- Prefer a thin test or CLI entry point over an additional service. Keep a central dashboard, external policy store and automatic production rollout outside this change. Supply sanitized machine-readable examples for future reporting.

**Acceptance** — A reviewed schema or description change produces a visible diff. A rejected candidate does not advance the active revision. Optional telemetry can be disabled without behavioral changes. Baseline tests remain green.

## Regression matrix and delivery

Exercise each applicable row in existing modes and the new opt-in path. Use the project's supported dependency matrix. Track an unavailable environment as unverified.

| Area | Minimum regression cases |
|---|---|
| Package | Public imports, signatures, defaults, wheel installation, clean import without I/O |
| Catalog | Decorator, native mapping, configuration, mixed, missing, orphaned, duplicate, stale and conflicting bindings |
| Registry | Failed first startup, failed refresh, metadata rollback, successful swap, version matching |
| Authorization | Allowed, missing policy scope, missing tool scope, wrong actor, missing subject, same tool with a different tenant or account |
| Identity | Invalid signature, issuer, audience, expiry, not-before, spoofed reserved arguments, concurrent identities and cleanup |
| Transport | Real client initialization, paginated listing, direct call, HTTP authentication, Origin and remote-binding cases |
| Results | Typed errors, unexpected errors, cancellation, read/write timeouts, redaction, schema validity, pagination and cursor continuity |
| Release | All four statuses, advisory-only finding, mandatory failure, missing evidence, mismatched revision, high score with a blocker |
| Adoption | Legacy and helper equivalence, explicit profile overrides, repeated startup, unchanged consumer examples |

For tests that affect access, assert the precise denial category and handler entry count. Include successful controls so a broken client cannot masquerade as a working restriction. Never use production credentials or operate against live customer records.

Update the developer guide and runnable examples in the same change as each new API. Include a new-tool example, an existing-tool mapping, a configuration-backed declaration and a mixed server. Use distinct tool/version pairs in the mixed example. Show a real release observation workflow with synthetic data, an expected denial and an intentionally missing mandatory observation. Identify service-owned placeholders explicitly. Document how to restore the previous integration with no storage migration.

Before finishing, review the diff against the starting revision, run the complete available test suite, configured static checks and package verification, and compare the baseline artifacts. Do not mark the work complete while a new failure remains unexplained. Report the following items.

1. The shortest working integration example, capabilities already present, changes made and files touched by phase.
2. Public API, default, schema, error, authorization and Ruleset 3.1 compatibility findings.
3. Exact commands run, baseline versus final results and supported versions actually exercised.
4. Failed, skipped or unavailable checks, security concerns and remaining service-owned work.
5. Opt-in instructions, rollback steps and any proposals deferred because they need a versioned change.

Do not claim zero regressions merely because tests pass. State what was verified and what remains uncertain.
