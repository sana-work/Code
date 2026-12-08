Perform a comprehensive READ-ONLY implementation analysis of the
Dynamic MCP Server repository.

Do not modify any source code, configuration, tests, dependencies
or deployment files.

The objective is to explain exactly what has been implemented,
how it works internally, and what is currently unsupported.

Use actual source code as the primary evidence.
Cross-check documentation against implementation.

Generate the following sections in your response.

1. REPOSITORY STRUCTURE
- Complete production source tree.
- Responsibility of each module.
- Production LOC per file.
- Separate production, tests, documentation and deployment code.

2. APPLICATION STARTUP
- Exact execution sequence from application entry point.
- Classes, functions and filenames involved.
- Configuration loading.
- PostgreSQL snapshot loading.
- Compact configuration expansion.
- Validation and registration.
- Governance integration.
- Readiness and shutdown.
- Failure and rollback behaviour.

3. DATABASE CONFIGURATION
- Existing tool_config table structure.
- Columns read by Dynamic MCP.
- How dynamic and legacy rows are distinguished.
- Complete sanitized examples of:
  a. Simple HTTP GET tool.
  b. HTTP POST tool.
  c. Multi-operation HTTP tool.
  d. Provider-query tool.
  e. Governance-enabled tool.

For each example show:
- Minimum compact configuration.
- Expanded runtime configuration.
- Mandatory and optional fields.
- Automatically inferred values.
- Generated MCP input and output schemas.

4. DYNAMIC TOOL REGISTRATION
- Exact implementation mechanism.
- How handlers are constructed.
- How typed schemas are generated.
- How native FastMCP registration works.
- How configuration is retained in memory.
- How tool invocation reaches the runtime executor.

5. RUNTIME EXECUTION
- Trace one actual HTTP tool end to end.
- Trace one actual provider tool end to end.
- Include sample MCP request, upstream request,
  upstream response and final MCP response.
- Explain input validation, mapping, filtering,
  projection and error handling.
- Explain multi-operation dependencies, ordering,
  response chaining and partial failures.
- Document unsupported capabilities explicitly.

6. AUTHENTICATION AND AUTHORIZATION
- Incoming headers and identity verification.
- X-SOEID extraction and propagation.
- COIN integration status.
- OAuth token lifecycle and caching.
- Authentication profiles.
- Access policy enforcement.
- Resource-level entitlement responsibility.
- Production versus local/test behaviour.

7. LUMEN MCP GOVERNANCE
- Installed package version and dependency declaration.
- Every integration point with the governance library.
- Exact imported classes and functions.
- Registration-time checks.
- Runtime enforcement.
- Quality assessment and evidence handling.
- Identify responsibilities implemented locally
  versus provided by the shared library.
- Identify any duplicated governance logic.

8. PERFORMANCE AND RESILIENCE
- HTTP client lifecycle and connection pooling.
- PostgreSQL connection usage.
- Async execution.
- Concurrency limits.
- Timeouts, retries and cancellation.
- Memory usage considerations.
- Multi-pod behaviour.
- Snapshot consistency and refresh behaviour.

9. CONFIGURATION INVENTORY
- Every environment variable and YAML configuration.
- Purpose, default value and mandatory status.
- Database-owned versus deployment-owned configuration.
- Minimum configuration needed for a working service.

10. DEVELOPER ONBOARDING
- Explain the exact steps to onboard a new REST API.
- Identify every file, database row and deployment
  change required.
- Explain what requires Python code changes.
- Explain what requires an application restart.

11. IMPLEMENTATION LIMITATIONS
- Fully implemented capabilities.
- Partially implemented capabilities.
- Unsupported capabilities.
- Production blockers.
- Missing integration evidence.
- Known technical debt.

12. ARCHITECTURE DIAGRAMS
Provide Mermaid diagrams for:
- Overall architecture.
- Startup and registration.
- HTTP execution.
- Provider execution.
- Governance integration.
- Authentication and identity propagation.

For every technical claim provide the source filename,
class/function name and relevant line numbers.

Clearly distinguish:
- Implemented and tested.
- Implemented with limited test coverage.
- Documented only.
- Planned.
- Unsupported.
- Cannot be determined from this repository.

Do not assume functionality from class names or documentation.
Do not invent configuration examples that violate the actual schema.
Sanitize all credentials, tokens, internal hostnames and sensitive data.

Do not recommend refactoring or implement changes at this stage.
The objective is to establish an accurate implementation baseline.