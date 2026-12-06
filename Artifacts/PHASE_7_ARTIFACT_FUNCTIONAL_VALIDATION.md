# Phase 7 — End-to-end business workflow validation and release readiness

**Copilot execution guide · Agent Executor · 6 December 2026**

Prove that a user can ask for a document once, then get a correct summary, a precise answer or a comparison from the saved original. The producing business tool must run only once for each requested output. Use the agent’s existing model and normal upload path.

**Start with the two-turn test in section 2.** Complete every independent check that the environment permits. Report the first missing step in each blocked workflow. Stop feature development and broad cleanup during this phase.

## 1. Establish the test environment

The latest Copilot report describes a successful live Orchestration → Executor → MCP round trip after a retention timestamp fix. It reports matching bytes, filename, MIME type, size and SHA-256, successful scoped retrieval, foreign-session denial, exactly three days of retention, 123 focused tests passed and zero test artifacts left. The original database configuration was restored and the temporary MCP producer was stopped. Verify current service health and configuration before reuse.

The preceding full suite reported 1,315 passed, one skipped and 40 warnings. It predates the final retention fix. Keep both runs as historical evidence. The live round trip alone leaves the dedicated PostgreSQL suite and live model answers unverified.

1. Read the repository instructions and inspect both checkouts. Start from the current Executor worktree. The expected branch is `feature/ARCH-54577-Artifact_Callback_Platform_Generic-clean`. Verify the actual branch, HEAD and local edits. Record which build the running services use. If the running build cannot be identified, label that evidence separately.
2. Record initial Git status, staged and unstaged changes, untracked paths, and hashes of the existing model generators. Preserve the user’s work, including the retention fix. Use the December base below where available. Never switch branches, reset, stage, commit, push or deploy.
3. Inspect existing tests and fixtures first. Reuse the existing Runner, callback, query tool, model preparation, PostgreSQL suite and service entry points. Do not build a new test framework. Keep Orchestration, provider generators, schemas and deployment files unchanged.
4. Use synthetic data and approved non-production targets only. Confirm authorization for each live service, model, database and destination. Never assume the earlier test configuration is still active. If access is missing, run the local equivalent and mark the live step BLOCKED. Never print credentials or connection strings.

```sh
git status --short --branch
git rev-parse HEAD
git merge-base --is-ancestor 980c079648e6cd5ead5d164b96758b2c6609b40c HEAD
git diff --stat
git diff --cached --stat
```

## 2. Prove the user journey first

Use a synthetic statement producer through the normal Orchestration entry point. Start with a new authorized session and capture enabled. Use a fresh session for each independent variant. Record only safe counters, assertions and sanitized identifiers.

| Synthetic fixture | Facts inside the document |
|---|---|
| November statement | Opening balance 1,000.00, deposit 500.00, debit 250.00, closing balance 1,250.00 |
| December statement | Opening balance 1,250.00, deposit 400.00, debit 175.00, closing balance 1,475.00 |

Place a different random verification code inside each PDF for each run. Keep the expected codes in the test harness. Exclude them from filenames, prompts, metadata, receipts, earlier answers and tool descriptions. Use the values above as test expectations only. Keep the answer-bearing content out of the initial conversation.

### A. ON_DEMAND — save once and answer later

| Step | User request or action | Required observation |
|---|---|---|
| 1 | “Fetch my November statement and save it for later.” | Producer runs once. One logical artifact commits before its reference is returned. The initial model request after capture has a compact receipt with no PDF bytes or Base64. |
| 2 | “Using the saved statement, what was my closing balance and what verification code appears on the document?” | The agent selects the original reference and uses authorized retrieval. Answer is 1,250.00 and the exact hidden code. Producer count remains one. Record whether the answer came from a query or full attachment. |
| 3 | “Summarize the deposits and debits in that statement.” | Answer includes 500.00 deposited, 250.00 debited and a net increase of 250.00. Check the source of the answer. If prior turns already exposed these figures, repeat from a fresh capture with the summary as the first follow-up. |
| 4 | “Use the complete saved PDF to verify the statement.” | Exercise the existing explicit full-file load. Verify the original SHA-256 and length at the last common input boundary before provider conversion. Confirm one attachment in the intended request and no second producer call. |
| 5 | “Reply with the word done.” | No automatic reattachment, new artifact, retrieval or producer call. Stored content remains available to an authorized later request. |

Capture counts separately for producer calls, committed artifacts, retrieval operations, model requests and attachments per request. A correct answer alone cannot prove which path supplied it. A recording model can prove request construction. Only an approved live response can prove the model understood the document.

### B. AUTO — use the current files together

In a fresh session, use one producer invocation that returns both labeled PDFs. Ask “Compare the November and December closing balances. Give both amounts, the change and each document’s verification code.”

- Verify two committed references and exactly one copy of each file in source order in the next ordinary model request. Expect November 1,250.00, December 1,475.00, an increase of 225.00 and both correct codes.
- Repeat with explicit selection of both references under ON_DEMAND. Check that the same pair arrives together once. An unrelated follow-up must carry neither document.
- Exercise a denied or expired member locally. Never send a silent subset or read an unauthorized payload. Retain valid stored artifacts for later explicit use.
- Exercise an ordinary adapter rejection locally. Preserve the saved references, surface a safe error, clear transient parts and avoid automatic producer reruns. Do not deliberately overload a live provider.

### C. Verify the existing model routes

Trace the actual registration for Claude, Gemini, Stellar and any other route included in this release. Use the selected agent’s existing route throughout. For each approved route, compare a direct upload with the same saved file under equivalent conditions. Run both modes for the routes in scope. Record the actual model or adapter alias, input type, direct result, saved result, answer correctness and replay result.

For visual input, use an image-only PDF or image with a randomly chosen symbol and position, no text layer, and no hints in metadata. Ask which symbol appears and where. Verify the answer against the fixture. Separate attachment delivery from visual comprehension.

If direct upload succeeds and the saved file fails, trace the first divergence upstream of the shared adapter. If both fail, investigate route capability, credentials or environment before attributing a defect to artifacts. A missing standalone Gemini file does not establish lack of Gemini support. Never create or edit a generator, select a different model, add a provider allowlist or introduce a second model call for summarization.

## 3. Verify capture rules with existing tests

Check these five public settings at use-case and agent scope. Resolve each field independently in the order explicit agent value, explicit use-case value, platform default. Preserve explicit false and zero. Confirm actual schema paths before constructing fixtures.

| Setting | Required behavior |
|---|---|
| `enable_artifact_capture` | Preserve the platform default. Disabled capture leaves ordinary output unchanged and produces zero artifact writes. |
| `artifact_input_mode` | Omission resolves to ON_DEMAND if neither scope supplies a value. AUTO affects delivery of newly committed files. |
| `artifact_capture_limits.default_min_bytes` | Default 8,192 inclusive. Zero captures all completed ordinary values. |
| `artifact_capture_limits.min_table_rows` | Default 50 data rows inclusive. A value of 3 restores the earlier trigger. |
| `artifact_capture_limits.max_artifact_bytes` | Optional explicit positive maximum. Omission imposes no artifact-service size cap. |

Use existing coverage where sufficient. Add only missing focused cases.

- Test 8,191 / 8,192 / 8,193 UTF-8 bytes and compact JSON bytes, including multibyte text. Expect inline / capture / capture when the row rule does not apply.
- Below 8 KiB, test 49 / 50 / 51 data rows and 2 / 3 / 4 with the override. Expect inline / capture / capture. A small row count reaching the byte threshold also qualifies. Both triggers together produce one write. Exclude headers and ordinary scalar arrays from table counting.
- Test valid empty and tiny files, a file just above 25 MiB without a cap, and equality plus one byte over an explicit test cap. Use local fixtures for size tests. Enforce an explicit cap only when supplied. Preserve reader protections independently of storage eligibility.
- Check mixed file and ordinary output, wrappers, retries, and each business tool family actually present, including MCP, OpenAPI, local/custom and business built-ins. Internal retrieval and control operations must never recapture themselves. Record untested families.
- Verify agent overrides leave siblings unchanged. Inspect sanitized examples of persisted configurations for retired fields and old materialized defaults. Report any load failure or accidental cap with the affected setting. Do not rewrite stored configuration.

## 4. Prove handoff, resume and isolation

**Agent A → Agent B.** Run one continuous ADK Runner workflow, starting with an empty test scope. A fixed agent produces November once. Preserve its compact reference, clear transient inputs and add a newer December document as a decoy. Have the authorized child select November explicitly through trusted parent scope. Verify the November code or content hash, zero repeated November producer calls, no inherited raw bytes and no new tool injection or extra generation for the fixed agent. A pre-seeded child-only test provides partial evidence.

**Fresh Executor resume.** Start a fresh Runner and store instance without the original in-memory broker or cached bytes. Reopen the same authorized logical session using the normal resume path. Verify rediscovery, reauthorization and explicit load of the original. Use a separate test process where possible. Do not restart shared services without authorization. Record whether a fresh process was actually exercised.

**Negative cases.** Use deliberately different runtime and untrusted payload session identifiers. Verify the trusted effective scope wins. Try a foreign tenant or consumer, use case and session, plus missing and expired references. Expect equivalent safe responses, zero unauthorized payload reads, zero downstream sends and no disclosure of existence. A new unrelated session must never gain access through resume.

**Retention.** Verify that persisted creation and expiry timestamps differ by exactly 72 hours. Use a controlled clock or isolated test-owned fixtures to prove retrieval immediately before expiry and denial at and after expiry. Verify cleanup of expired test rows and preservation of an unexpired control. Never change the host clock or purge shared data.

## 5. Run the dedicated PostgreSQL suite

Use the manually provisioned, isolated test schema with approved TLS settings. Confirm the suite targets test-owned data and performs no schema changes before running. Obtain `ARTIFACT_IT_PG_URL` through the approved secret mechanism. Do not echo it or reuse a service database URL by assumption.

```sh
python -m pytest tests/integration/test_artifact_pg_store_real_postgres.py -q -rs
```

Require all eight original cases to pass with zero skips and verified cleanup. If collection changed, map the original cases to their replacements and explain any difference. Check the actual assertions for byte integrity, scope, durability, concurrency, retry identity and rollback. Record gaps separately. Verify the exact 5,242,880-byte PDF through a real write, fresh scoped read and ordinary model-input assembly, comparing length and SHA-256.

No application or test DDL, migrations, table creation, TLS bypass or broad deletion. A missing URL, certificate, permission or schema is a specific blocker. Continue independent checks. A successful MCP round trip cannot substitute for this suite.

## 6. Check business-tool reuse and delivery

For an approved Phase 5B consumer, verify the registered agent, operation, destination, JSON string field, MIME type, request limits and retry policy. Use a synthetic file. Confirm one allowed send, a single Base64 encoding whose decoded hash matches the original, and unchanged original reference arguments. A denied request must produce zero sends. Exercise retry reauthorization through recording transport unless a live retry is explicitly safe and approved.

Without an approved consumer, retain local adapter evidence and mark live business integration BLOCKED. Do not invent an endpoint, register a fixture as a business operation or extend the adapter to new formats.

Check ordinary direct-string calls bypass artifact scans. Verify reflected raw, Base64 and JSON-escaped content is handled safely in bodies and headers without suppressing unrelated short text or legitimate newly generated files. Use synthetic markers to inspect available logs, traces, session history, HTTP, SSE, Kafka and hybrid delivery. Separate authorized answers and intended model input from accidental payload disclosure. Identify each sink actually observed.

## 7. Reconcile results and make the release decision

Run the final full suite on the tested worktree after any correction. Review the known skipped dependency path involving `new_claude_generator` against active runtime registration. Explain its impact and any new warnings. Never add overlapping focused counts to the full-suite total.

```sh
python -m pytest tests/unit -q -rs
git diff --check
git diff --cached --check
git status --short --branch
```

**Defect rule.** For a demonstrated Executor defect, capture the smallest failing case, correct only the responsible code, rerun that case and the affected workflow, then rerun the full suite. Leave working behavior untouched. Report environment failures and owner decisions separately. Do not weaken assertions, restore removed caps or modify generators to obtain a pass.

**Cleanup.** In success and failure paths, remove only test-owned data, restore authorized temporary configuration and verify restoration. Stop only temporary processes created by this run. Preserve initially running services. Report residual rows, changed files, new untracked files, generator hash comparisons and any incomplete cleanup.

Return one concise Copilot report. Include the tested HEAD, local diff fingerprint or CI run, running build, date, sanitized commands, counts and skip reasons. Keep evidence outside the tracked diff. Use one row per scenario below, with status, evidence type, test or run identifier, actual result and first unverified step.

| ID | Evidence required |
|---|---|
| S01 | 10,000 rows captured once, late row 9,999 retrieved and sum 49,995,000 for values 0–9,999. No full table in the receipt. |
| S02 | Exact 5 MiB PDF survives PostgreSQL storage, scoped retrieval and model assembly. |
| S03 | Two labeled files arrive together once, correct live comparison and no replay. |
| S04 | Correct answer to the hidden visual question on an approved live route. |
| S05 | CSV/XLSX total 80.30 for 10.10 + 20.20 + 50.00 despite display limit one. Interrupted scan returns no partial total. |
| S06 | Continuous producer-to-child workflow selects the original over the newer decoy. |
| S07 | Authorized file reference reaches the approved OpenAPI string field once. Distinguish recording and live receipt. |
| S08 | JSON file to authorized string field works. Unsupported substitutions do not dispatch. |
| S09 | Fresh Executor resumes the same logical session, reauthorizes and loads explicitly. |
| S10 | Disabled and internal paths write nothing. Ordinary calls remain unchanged. |
| S11 | Missing, expired and foreign access have equivalent safe outcomes. |
| S12 | Concurrent requests, retry, duplicate delivery and cancellation preserve isolation and write identity. Identify real DB coverage. |
| S13 | Failed transactions publish no IDs. Post-commit state failure preserves committed references. Missing schema triggers no DDL or raw fallback. |
| S14 | No unintended payload or secret exposure across the observed response, history, logging and delivery paths. |

Use **PASS** for an observed expected result, **FAIL** for a demonstrated mismatch, **PARTIAL** for an incomplete chain and **BLOCKED** when a prerequisite prevented execution. Label prior results, unit tests, Runner tests, recording transports, real database runs and live provider or consumer runs separately. A local pass can coexist with a blocked live check.

Give separate decisions for core capture and retrieval, live model answers by route, cross-agent and resumed workflows, PostgreSQL, downstream integration, delivery privacy and overall release readiness. For each open item, identify the owner, missing input and smallest next verification.

**READY** requires every workflow in the agreed release scope to pass on the identified build with cleanup confirmed. Keep full readiness **NOT READY** while a required check fails, is partial or is blocked. If the owner explicitly defers a route or downstream consumer, name the exclusion and report only the narrower verified scope. Do not infer a deferral from unavailable access.
