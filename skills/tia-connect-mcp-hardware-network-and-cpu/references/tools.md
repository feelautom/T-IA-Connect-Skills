# Exact tool index - Hardware, network, and CPU services

Generated from the 514-tool source and policy inventory. Domain count: 49. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `create_access_point` | communication-settings | Write | Controlled | mcp-admin-scope, local-approval |
| `delete_access_point` | communication-settings | Delete | High | mcp-admin-scope, local-approval |
| `get_pgpc_diagnostic` | communication-settings | Read | Controlled | mcp-admin-scope |
| `list_access_points` | communication-settings | Read | Controlled | mcp-admin-scope |
| `list_parameter_sets` | communication-settings | Read | Controlled | mcp-admin-scope |
| `set_access_point_mapping` | communication-settings | Write | Controlled | mcp-admin-scope, local-approval |
| `create_opcua_user` | cpu-services | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `create_webserver_user` | cpu-services | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `delete_opcua_user` | cpu-services | Delete | High | current-project-binding, local-approval |
| `delete_webserver_user` | cpu-services | Delete | High | current-project-binding, local-approval |
| `get_opcua_config` | cpu-services | Read | Informational | current-project-binding |
| `get_webserver_config` | cpu-services | Read | Informational | current-project-binding |
| `inspect_cpu_device_services` | cpu-services | Read | Informational | current-project-binding |
| `add_device` | hardware | Write | Controlled | current-project-binding |
| `change_cpu_type` | hardware | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `clear_parking_lot` | hardware | Delete | High | current-project-binding, local-approval |
| `compile_device` | hardware | Write | Controlled | current-project-binding |
| `configure_analog_input_channel` | hardware | Write | Controlled | current-project-binding |
| `configure_cpu_properties` | hardware | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `configure_io_start_address` | hardware | Write | Controlled | current-project-binding |
| `configure_network` | hardware | Write | Controlled | current-project-binding |
| `configure_profinet_identity` | hardware | Write | Controlled | current-project-binding |
| `create_prepared_cpu` | hardware | Write | Controlled | mcp-admin-scope, current-project-binding, local-approval |
| `create_subnet` | hardware | Write | Controlled | current-project-binding |
| `delete_device` | hardware | Delete | High | current-project-binding, local-approval |
| `delete_subnet` | hardware | Delete | High | current-project-binding, local-approval |
| `export_hardware` | hardware | Write | Controlled | current-project-binding |
| `get_compatible_slots` | hardware | Read | Informational | current-project-binding |
| `get_cpu_properties` | hardware | Read | Informational | current-project-binding |
| `get_device_hardware_details` | hardware | Read | Informational | current-project-binding |
| `get_device_network_info` | hardware | Read | Informational | current-project-binding |
| `get_device_topology` | hardware | Read | Informational | current-project-binding |
| `get_parking_lot_devices` | hardware | Read | Informational | current-project-binding |
| `get_profinet_identity_attribute_dump` | hardware | Read | Informational | current-project-binding |
| `get_project_topology` | hardware | Read | Informational | current-project-binding |
| `get_tia_engineering_views` | hardware | Read | Informational | current-project-binding |
| `import_hardware` | hardware | Write | Controlled | current-project-binding |
| `inspect_eplan_aml` | hardware | Read | Informational | none |
| `inspect_gsd_file` | hardware | Read | Informational | none |
| `list_cpu_parameters` | hardware | Read | Informational | current-project-binding |
| `list_devices` | hardware | Read | Informational | current-project-binding |
| `list_io_systems` | hardware | Read | Informational | current-project-binding |
| `list_subnets` | hardware | Read | Informational | current-project-binding |
| `plug_module` | hardware | Write | Controlled | current-project-binding |
| `prepare_cpu_configuration` | hardware | Read | Controlled | mcp-admin-scope, current-project-binding |
| `reconcile_eplan_aml` | hardware | Read | Informational | current-project-binding |
| `rename_device` | hardware | Write | Controlled | current-project-binding |
| `search_hardware_catalog` | hardware | Read | Informational | current-project-binding |
| `start_compatible_slots_job` | hardware | Write | Controlled | current-project-binding |
