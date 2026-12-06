# Exact tool index - Libraries, history, and version control

Generated from the 514-tool source and policy inventory. Domain count: 54. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `create_snapshot` | history | Write | Controlled | current-project-binding |
| `get_history_stats` | history | Read | Informational | current-project-binding |
| `list_snapshots` | history | Read | Informational | current-project-binding |
| `restore_snapshot` | history | Delete | High | current-project-binding, local-approval |
| `archive_global_library` | library | Write | Controlled | current-project-binding |
| `close_global_library` | library | Write | Controlled | current-project-binding |
| `compare_library_type_versions` | library | Read | Informational | current-project-binding |
| `copy_library_type_to_global_library` | library | Write | Controlled | current-project-binding |
| `create_from_library_type` | library | Write | Controlled | current-project-binding |
| `create_from_master_copy` | library | Write | Controlled | current-project-binding |
| `create_global_library` | library | Write | Controlled | current-project-binding |
| `create_library_type_version` | library | Delete | High | current-project-binding, local-approval |
| `create_master_copy` | library | Write | Controlled | current-project-binding |
| `create_master_copy_folder` | library | Write | Controlled | current-project-binding |
| `delete_library_type` | library | Delete | High | current-project-binding, local-approval |
| `delete_master_copy` | library | Delete | High | current-project-binding, local-approval |
| `get_cross_references` | library | Read | Informational | current-project-binding |
| `get_global_library_tree` | library | Read | Informational | current-project-binding |
| `get_library_types` | library | Read | Informational | current-project-binding |
| `get_master_copies` | library | Read | Informational | current-project-binding |
| `get_project_library` | library | Read | Informational | current-project-binding |
| `get_project_library_tree` | library | Read | Informational | current-project-binding |
| `list_global_libraries` | library | Read | Informational | current-project-binding |
| `open_global_library` | library | Write | Controlled | current-project-binding |
| `release_library_type_version` | library | Write | Controlled | current-project-binding |
| `save_global_library` | library | Write | Controlled | current-project-binding |
| `set_library_type_default_version` | library | Write | Controlled | current-project-binding |
| `update_project_from_library_type` | library | Write | Controlled | current-project-binding, local-approval |
| `vcs_branch_checkout` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_branch_create` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_branch_delete` | source-control | Delete | High | mcp-admin-scope, local-approval |
| `vcs_branch_list` | source-control | Read | Controlled | mcp-admin-scope |
| `vcs_commit` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_config` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_diff` | source-control | Read | Controlled | mcp-admin-scope |
| `vcs_import` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_init` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_log` | source-control | Read | Controlled | mcp-admin-scope |
| `vcs_merge` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_pull` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_push` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_remote_add` | source-control | Write | Controlled | mcp-admin-scope, local-approval |
| `vcs_remote_list` | source-control | Read | Controlled | mcp-admin-scope |
| `vcs_remote_remove` | source-control | Delete | High | mcp-admin-scope, local-approval |
| `vcs_restore` | source-control | Delete | High | mcp-admin-scope, local-approval |
| `vcs_scan` | source-control | Read | Controlled | mcp-admin-scope |
| `vcs_status` | source-control | Read | Controlled | mcp-admin-scope |
| `create_workspace` | vci | Write | Controlled | current-project-binding |
| `create_workspace_group` | vci | Write | Controlled | current-project-binding |
| `delete_workspace` | vci | Delete | High | current-project-binding, local-approval |
| `get_workspace_groups` | vci | Read | Informational | current-project-binding |
| `get_workspace_mappings` | vci | Read | Informational | current-project-binding |
| `get_workspaces` | vci | Read | Informational | current-project-binding |
| `sync_workspace` | vci | Write | Controlled | current-project-binding |
