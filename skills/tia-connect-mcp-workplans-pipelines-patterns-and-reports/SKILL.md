---
name: tia-connect-mcp-workplans-pipelines-patterns-and-reports
description: Plan, route, instantiate, execute, verify, and report T-IA Connect automation workflows.
---

# Workplans, pipelines, patterns, and reports

Use this Skill for T-IA Connect MCP categories: pattern, pipeline, reports, workplan.

## Direct execution and targeted discovery

1. Call the exact tool immediately when the user request is explicit and the tool name and required arguments are already known. Do not add unrelated server, license, catalog, or project-status calls.
2. Read [references/tools.md](references/tools.md) only when the exact domain tool is unknown.
3. Call get_mcp_tool_details only when an unfamiliar schema or a sensitive operation requires its live contract; do not call it for a routine known tool.
4. Inspect only the minimum target state needed for the requested effect. Generic pre-state discovery is not required for direct reads or routine open/create operations whose inputs are complete.
5. Preserve every server scope, binding, approval, Safety, quota, and delegated-authority requirement returned by T-IA Connect.
6. For asynchronous operations, poll the returned job to a terminal state, then read back only the result needed to establish success.
7. On failure, use reasonCode, action, and operationState to select a targeted diagnostic. Never retry an uncertain mutation merely because it is marked retryable.

## Domain decisions

- Inspect the active phase, template, pattern, or report prerequisites only when the requested operation depends on them.
- Do not confuse planning metadata or generated reports with functional PLC evidence.
- Preserve explicit approvals and verify every generated artifact or delegated execution.

## Authority boundary

This Skill is a routing and methodology adapter. It does not authorize a write, delete, online, physical, Safety, secret, VM, filesystem, or external-service operation. The current T-IA Connect response and the user-approved scope remain authoritative.
