---
name: tia-connect-mcp-hardware-network-and-cpu
description: Inspect and configure TIA hardware, PROFINET, PG/PC access, CPU web server, and OPC UA services.
---

# Hardware, network, and CPU services

Use this Skill for T-IA Connect MCP categories: communication-settings, cpu-services, hardware.

## Direct execution and targeted discovery

1. Call the exact tool immediately when the user request is explicit and the tool name and required arguments are already known. Do not add unrelated server, license, catalog, or project-status calls.
2. Read [references/tools.md](references/tools.md) only when the exact domain tool is unknown.
3. Call get_mcp_tool_details only when an unfamiliar schema or a sensitive operation requires its live contract; do not call it for a routine known tool.
4. Inspect only the minimum target state needed for the requested effect. Generic pre-state discovery is not required for direct reads or routine open/create operations whose inputs are complete.
5. Preserve every server scope, binding, approval, Safety, quota, and delegated-authority requirement returned by T-IA Connect.
6. For asynchronous operations, poll the returned job to a terminal state, then read back only the result needed to establish success.
7. On failure, use reasonCode, action, and operationState to select a targeted diagnostic. Never retry an uncertain mutation merely because it is marked retryable.

## Domain decisions

- Before a write, inspect only the devices, slots, interfaces, and current properties needed to validate that specific change.
- Validate order numbers, firmware, addresses, and network ownership explicitly.
- Compile hardware and read back the topology after a bounded change.

## Shared CPU configuration workflow

Read [the complete CPU workflow](references/cpu-configuration.md) before selecting a CPU or changing security. The same text is available through get_mcp_usage_guide(topic="cpu-configuration").
Discover exact identity, collect explicit questions, preserve provisional Configure proposals, create once, then diagnose/apply the existing CPU with reviewed project impacts. Creation is not configuration; never restart creation to recover a partial result.

## Authority boundary

This Skill is a routing and methodology adapter. It does not authorize a write, delete, online, physical, Safety, secret, VM, filesystem, or external-service operation. The current T-IA Connect response and the user-approved scope remain authoritative.
