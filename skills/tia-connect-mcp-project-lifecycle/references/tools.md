# Exact tool index - Project lifecycle

Generated from the 514-tool source and policy inventory. Domain count: 25. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `archive_project` | project | Write | Controlled | current-project-binding |
| `archive_project_artifact` | project | Write | Controlled | current-project-binding |
| `attach_portal` | project | Write | Controlled | mcp-admin-scope, local-approval |
| `cancel_job` | project | Write | Controlled | none |
| `close_project` | project | Write | Controlled | current-project-binding |
| `create_project` | project | Write | Controlled | none |
| `delete_artifact` | project | Delete | High | current-project-binding, local-approval |
| `detach_portal` | project | Write | Controlled | mcp-admin-scope, local-approval |
| `export_project_texts` | project | Write | Controlled | current-project-binding |
| `get_artifact` | project | Read | Informational | current-project-binding |
| `get_job_status` | project | Read | Informational | none |
| `get_project_history` | project | Read | Informational | none |
| `get_project_languages` | project | Read | Informational | current-project-binding |
| `get_project_overview` | project | Read | Informational | current-project-binding |
| `get_project_status` | project | Read | Informational | none |
| `import_project_texts` | project | Write | Controlled | current-project-binding |
| `list_artifacts` | project | Read | Informational | current-project-binding |
| `list_project_files` | project | Read | Informational | none |
| `open_project` | project | Write | Controlled | none |
| `retrieve_project` | project | Write | Controlled | none |
| `save_project` | project | Write | Controlled | current-project-binding |
| `set_project_languages` | project | Write | Controlled | current-project-binding |
| `set_simulation_support` | project | Write | Controlled | current-project-binding |
| `shutdown_portal` | project | Write | Controlled | mcp-admin-scope, local-approval |
| `sync_project` | project | Write | Controlled | current-project-binding |
