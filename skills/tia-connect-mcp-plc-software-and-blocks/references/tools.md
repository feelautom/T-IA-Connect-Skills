# Exact tool index - PLC software and blocks

Generated from the 514-tool source and policy inventory. Domain count: 43. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `create_program_block` | block-generation | Write | Controlled | current-project-binding |
| `generate_and_import_block` | block-generation | Write | Controlled | current-project-binding |
| `generate_graph` | block-generation | Write | Controlled | current-project-binding |
| `get_block_generation_guide` | block-generation | Read | Informational | current-project-binding |
| `add_block_networks` | software | Write | Controlled | current-project-binding, local-approval |
| `add_interface_member` | software | Write | Controlled | current-project-binding |
| `compile_block` | software | Write | Controlled | current-project-binding |
| `create_block_folder` | software | Write | Controlled | current-project-binding |
| `create_block_snapshot` | software | Write | Controlled | current-project-binding |
| `create_external_source_folder` | software | Write | Controlled | current-project-binding |
| `create_scl_block` | software | Write | Controlled | current-project-binding |
| `delete_block` | software | Delete | High | current-project-binding, local-approval |
| `delete_block_folder` | software | Delete | High | current-project-binding, local-approval |
| `delete_external_source` | software | Delete | High | current-project-binding, local-approval |
| `delete_external_source_folder` | software | Delete | High | current-project-binding, local-approval |
| `export_block` | software | Write | Controlled | current-project-binding |
| `export_block_source` | software | Write | Controlled | current-project-binding |
| `export_prodiag_info` | software | Write | Controlled | current-project-binding |
| `get_block_details` | software | Read | Informational | current-project-binding |
| `get_block_protection_status` | software | Read | Informational | current-project-binding |
| `get_block_tree` | software | Read | Informational | current-project-binding |
| `import_scl_source` | software | Write | Controlled | current-project-binding |
| `import_scl_source_from_file` | software | Write | Controlled | current-project-binding |
| `list_blocks` | software | Read | Informational | current-project-binding |
| `list_external_sources` | software | Read | Informational | current-project-binding |
| `load_block_snapshot` | software | Delete | High | current-project-binding, local-approval |
| `load_block_start_values` | software | Write | Controlled | current-project-binding |
| `move_block` | software | Write | Controlled | current-project-binding |
| `protect_block` | software | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `protect_blocks` | software | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `remove_interface_member` | software | Delete | High | current-project-binding, local-approval |
| `rename_block` | software | Write | Controlled | current-project-binding |
| `set_block_namespace` | software | Write | Controlled | current-project-binding |
| `unprotect_block` | software | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `update_block_content` | software | Write | Controlled | current-project-binding |
| `update_interface_member` | software | Write | Controlled | current-project-binding |
| `add_software_unit_relation` | software-unit | Write | Controlled | current-project-binding |
| `create_software_unit` | software-unit | Write | Controlled | current-project-binding |
| `delete_software_unit` | software-unit | Delete | High | current-project-binding, local-approval |
| `get_software_unit_relations` | software-unit | Read | Informational | current-project-binding |
| `get_software_units` | software-unit | Read | Informational | current-project-binding |
| `publish_block` | software-unit | Write | Controlled | current-project-binding |
| `set_software_unit_namespace` | software-unit | Write | Controlled | current-project-binding |
