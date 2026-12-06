# Exact tool index - Project and device lifecycle

Generated domain count: 48. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `add_device` | DeviceToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `archive_project` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `archive_project_artifact` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `attach_portal` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `change_cpu_type` | DeviceToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `close_project` | ProjectToolHandler | core | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `connect_tia_portal` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_prepared_cpu` | DeviceToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_project` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_artifact` | ProjectToolHandler | core | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_device` | DeviceToolHandler | core | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_hardware` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_project_texts` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_tag_table_to_csv` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_tag_table_to_excel` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_tag_table_to_xml` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_artifact` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_device_info` | DeviceToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_installed_tia_versions` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_job_status` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_license_features` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_project_history` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_project_languages` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_project_overview` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_project_status` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_server_diagnostics` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_server_info` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_tia_operation_history` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `import_hardware` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_project_texts` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_tags_from_csv` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_tags_from_xlsx` | ExportImportToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `list_artifacts` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_devices` | DeviceToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_project_files` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_project_instances` | ProjectToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `open_project` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `prepare_cpu_configuration` | DeviceToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `reactivate_installation` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `rename_device` | DeviceToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `retrieve_project` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `run_self_test` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `save_project` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `search_tools` | SearchToolsToolHandler | core | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `select_project_instance` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_simulation_support` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `shutdown_portal` | ProjectToolHandler | core | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `sync_project` | ProjectToolHandler | core | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
