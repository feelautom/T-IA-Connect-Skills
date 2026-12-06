# Exact tool index - Tags, UDTs, and watch tables

Generated from the 514-tool source and policy inventory. Domain count: 47. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `create_constant` | tag | Write | Controlled | current-project-binding |
| `create_tag` | tag | Write | Controlled | current-project-binding |
| `create_tag_table` | tag | Write | Controlled | current-project-binding |
| `create_tag_table_folder` | tag | Write | Controlled | current-project-binding |
| `create_tags` | tag | Write | Controlled | current-project-binding |
| `delete_constant` | tag | Delete | High | current-project-binding, local-approval |
| `delete_tag` | tag | Delete | High | current-project-binding, local-approval |
| `delete_tag_table` | tag | Delete | High | current-project-binding, local-approval |
| `delete_tag_table_folder` | tag | Delete | High | current-project-binding, local-approval |
| `export_tag_table_to_csv` | tag | Write | Controlled | current-project-binding |
| `export_tag_table_to_excel` | tag | Write | Controlled | current-project-binding |
| `export_tag_table_to_xml` | tag | Write | Controlled | current-project-binding |
| `get_all_tags` | tag | Read | Informational | current-project-binding |
| `get_tag_table_tree` | tag | Read | Informational | current-project-binding |
| `get_tag_tables` | tag | Read | Informational | current-project-binding |
| `import_tags` | tag | Write | Controlled | current-project-binding |
| `import_tags_from_csv` | tag | Write | Controlled | current-project-binding |
| `import_tags_from_xlsx` | tag | Write | Controlled | current-project-binding |
| `list_constants` | tag | Read | Informational | current-project-binding |
| `list_tag_tables` | tag | Read | Informational | current-project-binding |
| `list_tags` | tag | Read | Informational | current-project-binding |
| `rename_tag` | tag | Write | Controlled | current-project-binding |
| `rename_tag_table` | tag | Write | Controlled | current-project-binding |
| `update_constant` | tag | Write | Controlled | current-project-binding |
| `update_tag` | tag | Write | Controlled | current-project-binding |
| `create_udt` | udt | Write | Controlled | current-project-binding |
| `create_udt_folder` | udt | Write | Controlled | current-project-binding |
| `delete_udt` | udt | Delete | High | current-project-binding, local-approval |
| `delete_udt_folder` | udt | Delete | High | current-project-binding, local-approval |
| `export_udt` | udt | Write | Controlled | current-project-binding |
| `get_udt` | udt | Read | Informational | current-project-binding |
| `get_udt_tree` | udt | Read | Informational | current-project-binding |
| `import_udt` | udt | Write | Controlled | current-project-binding |
| `list_udts` | udt | Read | Informational | current-project-binding |
| `update_udt` | udt | Delete | High | current-project-binding, local-approval |
| `add_watch_table_entries` | watch | Write | Controlled | current-project-binding |
| `clear_watch_table_entries` | watch | Delete | High | current-project-binding, local-approval |
| `create_watch_force_table_folder` | watch | Write | Controlled | current-project-binding |
| `create_watch_table` | watch | Write | Controlled | current-project-binding |
| `delete_watch_force_table_folder` | watch | Delete | High | current-project-binding, local-approval |
| `export_watch_table` | watch | Write | Controlled | current-project-binding |
| `get_force_table` | watch | Read | Informational | current-project-binding |
| `get_watch_table` | watch | Read | Informational | current-project-binding |
| `import_table` | watch | Write | Controlled | current-project-binding |
| `list_force_tables` | watch | Read | Informational | current-project-binding |
| `list_watch_tables` | watch | Read | Informational | current-project-binding |
| `remove_watch_table_entries` | watch | Delete | High | current-project-binding, local-approval |
