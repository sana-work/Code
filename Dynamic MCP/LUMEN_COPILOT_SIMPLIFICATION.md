# Copilot task — simplify adoption of Lumen MCP Governance

Work in the standalone `lumen-mcp-governance` repository, starting from the branch that already implements **Try a tool**, **Adopt a tool**, and **Release assessment**. Implement the remaining simplifications below. Inspect the current files first. If an item is already satisfied, cite its location in the completion report and move on. Keep the diff focused on removing repetition and making the author's next action obvious.

**Success for a consuming team:** A developer adding the next tool to an already-governed server can find one working recipe, see exactly what to change, and verify one allowed and one denied call. A maintainer setting up a new server can find the complete setup from that same recipe.

## 1. Give each explanation one home

| Location | Keep here | Simplify or remove here |
|---|---|---|
| `README.md` | Installation, three links labeled **New Python tool**, **Existing FastMCP tool**, **Configuration-backed tool**, and a demo launch command. Distinguish adding a tool from configuring a new server. | Replace repeated setup, rule tables and long troubleshooting passages with links to the exact reference section. Retain a short working example where it helps someone start. |
| `IMPLEMENTATION.md` | Authoritative field definitions, defaults, policy semantics, runtime behavior, rule IDs, migration guidance and troubleshooting. | Merge repeated explanations within the guide. Preserve existing inbound links and anchors, or update their callers when the target moves. |
| Runnable examples and live workshop | One working recipe per adoption path and one shared server setup. Keep the workshop's Copy code and source links. | Shorten the initial view to the lines the developer changes. Link to or expand the complete, tested example. Where a runnable example already exists, reuse its identifiers and values. |

Each recipe should answer one ownership question. For a **new function**, attach metadata, explicitly register it once and include it in reconciliation. For an **existing tool**, keep its handler and registration and bind the reviewed mapping by name and version. For a **configuration-backed tool**, validate the normalized declaration and match it to the handler the host has registered. Show identity verification, policy creation, reconciliation, middleware and transport assembly once for the server.

## 2. Reduce decorator boilerplate in the examples

- Inspect the decorator signature, metadata model and active profile. Identify which values the author must supply, which have actual defaults and which are needed to satisfy a release rule. Keep that distinction in the field reference. Only omit an argument when the resulting declaration has the intended meaning.
- Where several examples repeat the same service owner, ordinary timeout or response budget, reuse an existing service setting or a small named constant. Keep the complete resolved example available to copy. If a value is used once, leave it inline.
- Keep business decisions visible at the tool: purpose, read or mutate effect, applicable policy, additional scopes, risk, data classification and idempotency when relevant. Avoid macros that infer these decisions from the tool name. Use the existing public decorator and mapping APIs.
- Verify that the simplified and original versions of each **live fixture** still produce the same public declaration, annotations and effective access requirements. If a shorter example would change them, retain the explicit fields.

## 3. Teach scopes once at each level

Use a shared reader policy requiring `events:read` in the introductory explanation. Show how a normal lookup inherits that requirement. In a separate teaching example, explain how a sensitive export could require an additional `events:export` scope. This makes the policy-plus-tool check visible without introducing a fourth demo tool.

Determine whether the active rules require a nonempty tool-level scope declaration. If so, keep the explicit scope and explain why it appears at both levels. Preserve existing published `required_scopes` on the live tools. Removing a repeated string from documentation must never broaden authorization or silently change public metadata.

## 4. Simplify existing-tool migration

Show one small before/after result for the existing-tool recipe. Use the repo's actual fixture and explain where a client reads the event ID today and where it would read it if envelope wrapping were enabled. State the compatibility choice for a team whose clients already consume the original shape. Identify the setting's actual scope, especially if a middleware setting affects every tool on a server. Avoid promising a per-tool override unless the implementation supports it.

Keep the current live demo's behavior. Verify a representative existing client still receives its expected shape and the final structured response conforms to the advertised output schema. Treat a public contract migration as separate work with an explicit consumer transition.

## 5. Make the live demo the primary teaching surface

Keep the completed three-view design. Remove only repetition that still exists on the current branch:

- **Try a tool:** Keep caller, tool, Run, result and per-attempt handler count together. Show raw response JSON on demand. Remove repeated instructions that merely describe a visible button.
- **Adopt a tool:** Keep the three recipes. Replace any repeated blocks of identical server setup with one shared setup section. Preserve working copy actions and links.
- **Release assessment:** Lead with the release decision and the reason. Show corrections where a finding needs action. Keep passed checks and full assessment JSON accessible on demand. Read decisions from the evaluator.
- **Offline demo:** Keep the standalone HTML available through a secondary **Offline simulation** link. Remove duplicate promotion of it in first-time onboarding. If retiring it would be useful, report known consumers, packaging references and a migration path before proposing deletion. Preserve its current entry point in this pass.

## 6. Put advanced rules and infrastructure in the right place

In introductory material, group the rules into access and contract integrity, agent usability, and domain conventions. Link to the full catalog for rule IDs, applicability and severity. A general tool author should be able to finish the quick start without reading FX quote conventions or the scoring formula. Keep the engine's Ruleset 3.1 behavior, IDs, severity, baseline handling and non-waivable access checks intact.

Consolidate platform ownership into a short reference: the consuming service or platform owns database loading, downstream identity forwarding, production credential configuration and rate-limit enforcement. Lumen owns the governance contracts, reconciliation, request middleware and quality evaluation it exposes today. Preserve functioning integration hooks. This pass requires no new database loader, executor, gateway, public preset API, or frontend framework.

## Acceptance and handoff

1. Run the current branch tests before and after editing. The previous report listed **263 passed, 1 xfailed**; record today's actual baseline. The known expected failure concerns a cursor skipping records after response-budget trimming. Preserve and report it separately while simplifying adoption.
2. For edited examples, exercise all affected paths through the normal local MCP client. Confirm that the authorized call runs the handler once, the restricted caller's direct call yields the documented denial with zero handler entries, and discovery is filtered for that caller.
3. Check names, versions, schemas, resolved metadata, response shapes and assessment scenario decisions against the baseline. Verify edited links, copyable snippets and the documented demo command. If documentation or demo assets move, run the existing packaging checks for the wheel and source distribution.
4. Report **what was removed**, **where the authoritative version now lives**, **what was already simple**, and **which checks actually ran**. Call out unresolved issues explicitly. Finish when there is one clear path per author task and the relevant compatibility checks pass. Line-count reduction alone is not an acceptance criterion.
