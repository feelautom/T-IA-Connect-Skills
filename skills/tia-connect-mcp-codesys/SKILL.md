---
name: tia-connect-mcp-codesys
description: Inspect and automate CODESYS projects, devices, POUs, GVLs, LAD code, builds, saves, and exports.
---

# CODESYS

Use this Skill for T-IA Connect MCP categories: codesys.

## Direct execution and targeted discovery

1. Call the exact tool immediately when the user request is explicit and the tool name and required arguments are already known. Do not add unrelated server, license, catalog, or project-status calls.
2. Read [references/tools.md](references/tools.md) only when the exact domain tool is unknown.
3. Call get_mcp_tool_details only when an unfamiliar schema or a sensitive operation requires its live contract; do not call it for a routine known tool.
4. Inspect only the minimum target state needed for the requested effect. Generic pre-state discovery is not required for direct reads or routine open/create operations whose inputs are complete.
5. Preserve every server scope, binding, approval, Safety, quota, and delegated-authority requirement returned by T-IA Connect.
6. For asynchronous operations, poll the returned job to a terminal state, then read back only the result needed to establish success.
7. On failure, use reasonCode, action, and operationState to select a targeted diagnostic. Never retry an uncertain mutation merely because it is marked retryable.

## Domain decisions

- Check for a supported CODESYS runtime only when the requested operation requires it.
- Open or create only the user-authorized project; inspect its current identity before changing an existing project.
- Build and read back POUs, GVLs, devices, and project state after writes.

## Authority boundary

This Skill is a routing and methodology adapter. It does not authorize a write, delete, online, physical, Safety, secret, VM, filesystem, or external-service operation. The current T-IA Connect response and the user-approved scope remain authoritative.
