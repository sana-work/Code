# GitHub Copilot implementation brief — Lumen MCP Governance

Use this as a one-time implementation task in the standalone `lumen-mcp-governance` checkout. Read the repository instructions and inspect the current branch before editing. The implementation guide and demo screenshots describe the intended starting point. Resolve file names, method signatures, defaults and test commands from the checkout.

## Outcome

A developer opening the live demo should be able to answer three questions in about two minutes:

1. How do I govern a new Python function, an existing FastMCP tool, or a declaration supplied from configuration?
2. What happens when an authorized caller and a denied caller request the same tool?
3. Why can this revision be promoted, or what specific finding prevents promotion?

Deliver a short adoption guide, a redesigned **existing live demo**, and regression evidence. Work in small, independently verifiable changes. Prefer edits to the examples, documentation and their tests. Make a production-library change only for a reproduced, in-scope defect with a compatible fix. A documentation or demo improvement is a successful outcome on its own.

## 1. Establish the baseline before editing

- Read `README.md`, `IMPLEMENTATION.md`, the package exports in `src/lumen_mcp_governance/__init__.py`, `examples/decorated_server.py`, `examples/local_governance_demo.py`, its HTML, and the relevant tests. Trace a real Run action from browser to MCP client, middleware and business handler. Trace the assessment scenario separately. Identify which values come from live calls, test fixtures or browser presentation.
- Use the repository's supported Python environment and CI commands. Run the existing suite once. Capture existing failures separately so the final comparison is meaningful. Start the demo, record the launch command, routes, three tool names and versions, existing JSON shapes, selected scenario and how to reach the workshop. Preserve unrelated working-tree changes.
- Capture a small before/after comparison for the three public tools. Compare their names, versions, schemas, public metadata and representative results. Normalize timestamps and correlation IDs. Compare the four assessment fixtures by rule status, blocker count and promotion decision. Reuse existing fixtures where available.

### Compatibility constraints for this task

| Surface | Behavior to preserve |
|---|---|
| Public library | Existing package imports, callable signatures, defaults, supported Python/FastMCP versions, configuration sources and serialized contracts. Existing consumers should work without edits. |
| Catalog admission | Exactly one binding per registered tool. Missing, duplicate, conflicting or stale bindings still fail. A failed candidate reload retains the previously admitted registry catalog. Initial reconciliation completes before serving. |
| Quality | Ruleset 3.1 IDs, severities, applicability, scores, baselines, waivers and promotion logic. Preserve the distinction between the default registration subset and the full quality assessment. A mandatory access-enforcement finding under GOV016 retains its existing blocking behavior. |
| Runtime | Verified request identity, policy and tool-specific scopes, entitlement behavior, timeouts, redaction, response budgets and sanitized audit records. Keep current HTTP Origin and bind protections. Preserve existing envelope and typed-error behavior, including `UNKNOWN_OUTCOME` for timeouts. |
| Demo and packaging | Keep the documented loopback launch, Streamable HTTP endpoint at `/mcp`, existing demo routes and response shapes, runnable examples, offline HTML entry point, wheel contents and package versioning process. Use local dummy data. Avoid new runtime dependencies for this redesign. |

## 2. Make adoption simpler with the APIs already shipped

Edit the quick-start section of the README and link to the detailed implementation guide. Lead with this flow: **choose one binding for each tool → configure the server once → prove the result with a client**. Use one corporate-action example throughout. Clearly mark the few lines an author adds for each path.

| Author's starting point | Instructions to show | Evidence the example should produce |
|---|---|---|
| **I am writing a Python tool** | Attach metadata with `@governed_mcp_tool`. Call `register_governed_tool(server, function)` once. Include the function in `decorated_functions` at reconciliation. Use a typed input and a concrete return contract consistent with the effective public schema. | The tool is present once. An authorized client can discover and call it. |
| **My FastMCP tool already exists** | Keep its native registration and handler. At startup select the registered native tool by exact name and version, build its reviewed `mapping_from_tool(...)`, and pass that binding in `mappings`. Show how a changed schema is compared to the previously reviewed declaration or fixture. | The old name and compatible result still work. A deliberately stale *reviewed* mapping is rejected. |
| **My tool comes from configuration** | The host service registers the executable handler. Validate the normalized reviewed record with `ToolDeclaration.model_validate(...)` and include it in `mappings`. Match the registered name, version and schemas. Label the local example as a fixture with `source="postgres"`. | The fixture-backed tool runs through the same middleware. Loading from a real database and constructing dynamic handlers belong to the host service. |

Show shared setup once. Define the policy and approved verifier, register all handlers, reconcile the complete catalog, attach `GovernanceMiddleware`, then expose the governed transport. Show runtime evidence collection and release evaluation as a separate activity against the running candidate. If illustrating remote or non-Python tools, explain that a client can collect observable evidence while the host supplies equivalent runtime enforcement.

Add a compact field reference derived from the real signatures, models and rule definitions. Distinguish **needed to construct**, **defaults to**, and **checked at admission or promotion**. Explain why `policy_ref` must resolve and when a tool needs scopes beyond the policy. Use ordinary example constants for duplicated service values if useful. Keep policy decisions, side effects and risk visible to reviewers. Introduce a public convenience API only under a separate, justified change.

## 3. Redesign the live demo around three user actions

The current page already has three working tool cards, an adoption workshop with Copy code, and a findings/JSON view. Build on those assets. The oversized heading, competing controls and large raw JSON areas currently separate actions from their consequences. Use a compact header with **Lumen MCP Governance**, live connection status and the local MCP endpoint. Give the page three clearly labeled destinations: **Try a tool**, **Adopt a tool**, **Release assessment**. Simple sections with anchor links or accessible tabs are sufficient. Keep the existing styling and frontend stack where practical.

### Try a tool — default view

1. Start with an authorized local fixture identity and a prefilled valid example. Put caller selection, the tools returned by discovery, and the Run action together. Keep the three adoption paths recognizable through short labels: **Decorator**, **Existing tool**, **Configuration**. Show scope and tool name in the details. At desktop size the primary action and result summary should fit within the first viewport.
2. Run discovery and calls through the actual local MCP transport and middleware. Show the latest result as a small human-readable event table or a concise error, with caller, tool, outcome and **handler invocations for this attempt**. Count entry at the dummy business handler and correlate observations with that attempt. A lifetime process counter cannot establish what happened on a specific request. Keep the complete sanitized response behind **View response JSON**.
3. Offer a second verified demo caller with insufficient scope. Switching callers refreshes discovery and clears results from the previous caller. When the restricted tool disappears, explain why and offer **Try the known demo tool directly**. Invoke one fixed dummy fixture tool through the ordinary MCP call path under that same caller. Show the observed denial and measured handler count of zero. Keep fixture descriptions for teaching visually distinct from tools returned by discovery.
4. Keep caller selection inside the loopback showcase. Use a server-side mapping of the two fixed demo personas to separate, request-scoped test identities or clients. The browser sends only the persona choice and permitted demo inputs. Preserve the production verifier, tool schemas and request-local identity handling. Overlapping browser sessions must keep their identities and results independent.
5. Make pending, disconnected, empty discovery, denied and failed states distinguishable. Clear or label stale data when a request fails. A missing measurement displays **Unavailable**. Use text for outcomes, visible focus, keyboard-operable controls, readable contrast and a single-column mobile layout. Render returned strings as text. Avoid large nested scrolling panes on the default screen.

### Adopt a tool — adapt the workshop that is already on the page

Keep the three existing path selectors. Each reveals **When to use this**, **What you change**, and one short example taken from the runnable demo or a tested example. Keep Copy code for complete snippets, including imports or a clearly identified surrounding example. If the displayed snippet is abbreviated, link to the complete example. Put shared setup beneath the paths in one expandable section. Move the long metadata listing and rule glossary into details. Make the selected card in Try a tool link directly to its adoption recipe.

### Release assessment — put the reason next to the decision

Move **Pass / Review / Fail / Block** into this section and label the selector **Assessment scenario**. Each selection loads its corresponding fixture and the existing evaluator's output. Keep the caller selector independent. Display the evaluated revision, ruleset version, promotion allowed/blocked, blocker count, and the leading reason together. Put the quality percentage second.

| Scenario | What the viewer should learn |
|---|---|
| Pass | The selected fixture has verified its applicable checks and promotion is allowed. |
| Review | An advisory finding needs attention. Promotion is allowed when no blockers remain. |
| Fail | A mandatory check has evidence of failure and this fixture is blocked. Show the finding and its correction. |
| Block | Required evidence is missing. Show the unverified rule and the observation needed to resolve it. |

Use the existing assessment's `promotion_allowed`, blockers and rule results. Keep presentation labels distinct from native `pass`, `fail`, `unverified` and `inapplicable`. List actual blockers first, then advisory findings. Collapse passed and inapplicable checks by default. Show corrective instructions on actionable findings; the current screenshot shows advice to shorten descriptions under an already-passing token-budget check. Keep the full **Assessment JSON** available. Label fixture evidence and live observations accurately, including the identity used. A successful Run should not turn an assessment into Pass.

## 4. Verify the few behaviors a simplification could accidentally break

Use the normal server and client entry points. Reuse existing tests. Add focused tests only for gaps relevant to this change.

| Exercise | Acceptance condition |
|---|---|
| Start up and discover | All three expected tools appear for the authorized fixture, once each. Complete every discovery page. A bad candidate cannot partially replace the previous catalog. |
| Run each adoption path | The client receives the expected business result. Where an output schema is advertised, validate the final structured result after middleware against that schema. Include an empty result and a field the schema requires but permits to be null. |
| Switch callers and make a direct call | A denied caller has the expected filtered catalog. Its direct call returns the real denial with zero measured business-handler entries. Switch back and verify normal results. Overlap requests from two callers and verify the correct attribution. |
| Inspect results and errors | A synthetic secret fixture is redacted wherever the demo displays returned content, including any companion text content. Invalid input produces the documented safe error. The UI displays connection failure separately from policy denial. |
| Switch all four assessment scenarios | Each view matches its backend assessment, including blocker count, rule status, revision and promotion decision. Changing the scenario leaves the selected runtime caller intact. |
| Exercise workshop and navigation | Each path opens the correct recipe. Copy code matches the chosen path. Run and expand details using the keyboard. At narrow width, controls and results can be read without horizontal page scrolling. |

Check the existing tests around response-budget trimming. If the code trims a 25-record page to five, determine how a caller retrieves record six. If an existing contract could skip items, capture the failing example and its compatibility implications. Handle a fix that changes public cursor semantics as a separately reviewed change. Apply the same treatment to an existing envelope/schema mismatch. Keep regression tests that expose a real issue distinct from failures introduced by this work.

Use the repository's actual runner. Commands documented in the guide include:

```sh
python -m pytest tests/test_local_demo.py tests/test_standalone_governance.py -q
python -m pytest tests/test_governance_middleware.py tests/test_quality.py tests/test_transport.py -q
python test_runner.py --cov=lumen_mcp_governance --cov-report=xml
python -m pytest tests/test_package.py -q
python examples/local_governance_demo.py
```

Verify the current commands before use. Exercise the running page at the documented loopback address and make at least one independent MCP client discovery and call against `/mcp`. Run the repository's existing build and package checks locally or in CI. Keep publishing separate. Record any unavailable check and the exact reason.

## 5. Keep broader platform decisions visible

In the completion report, mark each relevant item **covered** with a code/test reference, **owned by the consuming service**, or **follow-up**. Carry out the quick-start, demo and verification work above in this change. Use the following ownership boundaries for larger items:

- **Release evidence.** Reuse an existing collector if present. Show the hook where a consuming CI job supplies revision-bound evidence and gates on `promotion_allowed`. Production OAuth, tenant/record entitlement, paging, denied discovery and direct-call tests must identify their actual evidence source. Local fixture results are scoped to the local showcase.
- **Dynamic MCP integration.** The host owns PostgreSQL loading, provider execution, trusted downstream identity forwarding such as `X-SOEID`, and coordinating handler/policy revisions across pods. Document the handoff when relevant. Keep the standalone demo reproducible with dummy data.
- **Rate limits and mutating tools.** Identify the gateway or service that actually enforces limits. A `RATE_LIMITED` payload describes an outcome. For a timed-out mutation, document the owning service's status lookup or idempotency mechanism if one exists.
- **Rule simplification.** Group rules by access/contract integrity, agent usability and domain-specific conventions in the guide. Changes to effective severities, domain profiles, defaults, or public contracts require their own versioned proposal and migration analysis. Keep the offline demo available until its users and replacement path are known.

## Definition of done

Return a concise change summary with the affected files, baseline and final test results, and any compatibility findings. Include the launch command and a short walkthrough a reviewer can repeat: run the same tool as both callers, inspect the handler counts, open its adoption recipe, then compare Review with Block. Include desktop and narrow-width screenshots if the environment supports capture. State which outcomes were observed live and which came from assessment fixtures. Report pre-existing failures and unverified behavior explicitly.
