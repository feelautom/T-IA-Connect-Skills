# Exact tool index - Online and diagnostics

Generated from the 514-tool source and policy inventory. Domain count: 15. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `clear_online_auth_password` | online | Delete | High | local-approval |
| `compare_online_offline` | online | Read | Informational | current-project-binding |
| `download_to_plc` | online | Write | High | current-project-binding, isolated-physical-target, local-approval |
| `get_cpu_online_diagnostics` | online | Read | Informational | current-project-binding |
| `get_cpu_state` | online | Read | Informational | current-project-binding |
| `get_online_auth_status` | online | Read | Informational | none |
| `get_online_state` | online | Read | Informational | current-project-binding |
| `get_online_workflow_guide` | online | Read | Informational | none |
| `go_offline` | online | Write | Controlled | current-project-binding |
| `go_online` | online | Write | High | current-project-binding, isolated-physical-target, local-approval |
| `scan_online_access` | online | Read | Informational | none |
| `set_online_auth_password` | online | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `start_cpu` | online | Write | High | current-project-binding, isolated-physical-target, local-approval |
| `stop_cpu` | online | Write | High | current-project-binding, isolated-physical-target, local-approval |
| `upload_from_plc` | online | Write | Controlled | current-project-binding |
