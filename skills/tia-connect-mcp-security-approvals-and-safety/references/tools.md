# Exact tool index - Security, approvals, and Safety

Generated from the 514-tool source and policy inventory. Domain count: 35. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `create_safety_runtime_group` | safety | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `delete_safety_runtime_group` | safety | Delete | High | current-project-binding, local-approval |
| `get_safety_runtime_groups` | safety | Read | Informational | current-project-binding |
| `get_safety_settings` | safety | Read | Informational | current-project-binding |
| `get_safety_signatures` | safety | Read | Informational | current-project-binding |
| `get_safety_summary` | safety | Read | Informational | current-project-binding |
| `login_safety_program` | safety | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `logoff_safety_program` | safety | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `apply_cpu_configuration` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `assign_role_to_user` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `clear_default_cpu_master_secret_password` | security | Delete | High | mcp-admin-scope, local-approval |
| `configure_security` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `create_custom_role` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `create_project_user` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `delete_custom_role` | security | Delete | High | mcp-admin-scope, current-project-binding, local-approval |
| `delete_project_user` | security | Delete | High | mcp-admin-scope, current-project-binding, local-approval |
| `delete_secret` | security | Delete | High | mcp-admin-scope, local-approval |
| `diagnose_cpu_configuration` | security | Read | Controlled | mcp-admin-scope, current-project-binding |
| `get_default_cpu_password_status` | security | Read | Controlled | mcp-admin-scope |
| `get_project_roles` | security | Read | Controlled | mcp-admin-scope, current-project-binding |
| `get_project_users` | security | Read | Controlled | mcp-admin-scope, current-project-binding |
| `get_protection_level` | security | Read | Controlled | mcp-admin-scope, current-project-binding |
| `get_secret_metadata` | security | Read | Controlled | mcp-admin-scope |
| `get_security_summary` | security | Read | Controlled | mcp-admin-scope, current-project-binding |
| `get_server_diagnostics` | security | Read | Controlled | mcp-admin-scope |
| `list_secrets` | security | Read | Controlled | mcp-admin-scope |
| `manage_master_secret` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `remove_role_from_user` | security | Delete | High | mcp-admin-scope, current-project-binding, local-approval |
| `reset_plc_password` | security | Delete | High | mcp-admin-scope, current-project-binding, local-approval |
| `run_cpu_configuration_wizard` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `set_default_cpu_master_secret_password` | security | Write | Controlled | mcp-admin-scope, local-approval |
| `set_display_password` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `set_plc_password` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `set_protection_level` | security | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `store_secret` | security | Write | Controlled | mcp-admin-scope, local-approval |
