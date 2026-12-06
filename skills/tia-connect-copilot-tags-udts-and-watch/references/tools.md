# Exact tool index - Tags, UDTs, watch tables, and history

Generated domain count: 36. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `add_watch_table_entries` | DiagnosticToolHandler | tags | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `clear_watch_table_entries` | DiagnosticToolHandler | tags | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_snapshot` | DiagnosticToolHandler | tags | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_watch_force_table_folder` | DiagnosticToolHandler | tags | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_watch_table` | DiagnosticToolHandler | tags | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_watch_force_table_folder` | DiagnosticToolHandler | tags | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_watch_table` | DiagnosticToolHandler | tags | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_force_table` | DiagnosticToolHandler | tags | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_history_stats` | DiagnosticToolHandler | tags | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_watch_table` | DiagnosticToolHandler | tags | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_force_tables` | DiagnosticToolHandler | tags | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_snapshots` | DiagnosticToolHandler | tags | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_watch_tables` | DiagnosticToolHandler | tags | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `remove_watch_table_entries` | DiagnosticToolHandler | tags | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `restore_snapshot` | DiagnosticToolHandler | tags | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_constant` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_tag_table_folder` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_udt` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_udt_folder` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_constant` | UdtToolHandler | udt | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_tag_table_folder` | UdtToolHandler | udt | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_udt` | UdtToolHandler | udt | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_udt_folder` | UdtToolHandler | udt | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_udt` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_all_tags` | UdtToolHandler | udt | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_tag_table_tree` | UdtToolHandler | udt | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_udt` | UdtToolHandler | udt | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_udt_details` | UdtToolHandler | udt | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_udt_tree` | UdtToolHandler | udt | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `import_udt` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `list_constants` | UdtToolHandler | udt | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_udts` | UdtToolHandler | udt | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `rename_tag_table` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `update_constant` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `update_tag` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `update_udt` | UdtToolHandler | udt | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
