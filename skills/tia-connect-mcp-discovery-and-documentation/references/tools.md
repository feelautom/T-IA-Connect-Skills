# Exact tool index - Discovery and documentation

Generated from the 514-tool source and policy inventory. Domain count: 22. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `diagnose_mcp_catalog` | discovery | Read | Informational | none |
| `get_mcp_tool_details` | discovery | Read | Informational | none |
| `get_mcp_tool_reference` | discovery | Read | Informational | none |
| `get_mcp_usage_guide` | discovery | Read | Informational | none |
| `search_mcp_tools` | discovery | Read | Informational | none |
| `get_doc_section` | documentation | Read | Informational | none |
| `list_doc_sections` | documentation | Read | Informational | none |
| `search_docs` | documentation | Read | Informational | none |
| `get_installed_tia_versions` | system | Read | Controlled | mcp-admin-scope |
| `get_license_features` | system | Read | Controlled | mcp-admin-scope |
| `get_mcp_approval_registry` | system | Read | Informational | none |
| `get_server_info` | system | Read | Controlled | mcp-admin-scope |
| `get_server_logs` | system | Read | Controlled | mcp-admin-scope |
| `get_tia_error_report` | system | Read | Controlled | mcp-admin-scope |
| `get_tia_operation_history` | system | Read | Controlled | mcp-admin-scope |
| `list_log_files` | system | Read | Controlled | mcp-admin-scope |
| `list_project_instances` | system | Read | Controlled | mcp-admin-scope |
| `list_tia_error_reports` | system | Read | Controlled | mcp-admin-scope |
| `open_mcp_approval_center` | system | Write | Controlled | none |
| `reactivate_installation` | system | Write | Controlled | none |
| `run_self_test` | system | Read | Controlled | mcp-admin-scope |
| `select_project_instance` | system | Write | Controlled | none |
