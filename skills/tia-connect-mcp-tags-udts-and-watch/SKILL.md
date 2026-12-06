---
name: tia-connect-mcp-tags-udts-and-watch
description: Manage PLC tags, constants, UDTs, watch tables, force tables, and their import or export workflows.
---

# Tags, UDTs, and watch tables

Use this Skill for T-IA Connect MCP categories: tag, udt, watch.

## Direct execution and targeted discovery

1. Call the exact tool immediately when the user request is explicit and the tool name and required arguments are already known. Do not add unrelated server, license, catalog, or project-status calls.
2. Read [references/tools.md](references/tools.md) only when the exact domain tool is unknown.
3. Call get_mcp_tool_details only when an unfamiliar schema or a sensitive operation requires its live contract; do not call it for a routine known tool.
4. Inspect only the minimum target state needed for the requested effect. Generic pre-state discovery is not required for direct reads or routine open/create operations whose inputs are complete.
5. Preserve every server scope, binding, approval, Safety, quota, and delegated-authority requirement returned by T-IA Connect.
6. For asynchronous operations, poll the returned job to a terminal state, then read back only the result needed to establish success.
7. On failure, use reasonCode, action, and operationState to select a targeted diagnostic. Never retry an uncertain mutation merely because it is marked retryable.

## Domain decisions

- Resolve only the table, folder, tag, UDT, or watch-table identities required by the requested mutation.
- Preserve exact data types, logical addresses, and string identifiers.
- Before creating PLC tags, read the existing tags of every table with get_all_tags: the default tag table holds the tags TIA Portal creates for the clock and system memory (for example Clock_1Hz on %M100.5). Reuse such a tag, or rename it with rename_tag, instead of adding a second name on the same address.
- create_tag and create_tags never refuse an address that is already used: the created tag then carries a notice naming the other tag. compile_device lists these addresses in data.SharedAddresses, because TIA Portal marks them in yellow but does not report them at compilation. Decide from that information; nothing is imposed.
- Read back created or updated entries and use run-owned names for cleanup.

## Authority boundary

This Skill is a routing and methodology adapter. It does not authorize a write, delete, online, physical, Safety, secret, VM, filesystem, or external-service operation. The current T-IA Connect response and the user-approved scope remain authoritative.
