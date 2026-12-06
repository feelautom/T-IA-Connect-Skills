# Exact tool index - Simulation, testing, and FAT/SAT

Generated from the 514-tool source and policy inventory. Domain count: 53. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `fat_generate_report` | fat-sat | Write | Controlled | current-project-binding |
| `sat_generate_report` | fat-sat | Write | Controlled | current-project-binding |
| `support_generate_evidence_report` | fat-sat | Write | Controlled | current-project-binding |
| `plcsim_batch_read` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_batch_set_widgets` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_batch_write` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_connect` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_create_instance` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_delete_instance` | simulation | Delete | High | mcp-admin-scope, local-approval |
| `plcsim_delete_persistence` | simulation | Delete | High | mcp-admin-scope, local-approval |
| `plcsim_delete_profile` | simulation | Delete | High | mcp-admin-scope, local-approval |
| `plcsim_disconnect` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_get_instance_config` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_instance_diagnostics` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_instance_state` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_net_interfaces` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_network` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_persistence` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_runtime_config` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_simulation_state` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_get_virtual_adapter` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_list_instances` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_list_persistence` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_list_profiles` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_list_tags` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_load_profile` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_memory_reset` | simulation | Delete | High | mcp-admin-scope, local-approval |
| `plcsim_power_off` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_power_on` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_read_tag` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_refresh_tags` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_repair_instance` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_run` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_save_profile` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_set_instance_config` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_set_net_interface_bindings` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_set_network` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_set_runtime_config` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_set_runtime_port` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_set_virtual_adapter_ipv4` | simulation | Write | Controlled | mcp-admin-scope |
| `plcsim_set_widget_value` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_start_runtime` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_start_simulation` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_status` | simulation | Read | Controlled | mcp-admin-scope |
| `plcsim_stop` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_stop_simulation` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_update_profile` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plcsim_write_tag` | simulation | Write | Controlled | mcp-admin-scope, local-approval |
| `plc_test_create` | test-harness | Write | Controlled | mcp-admin-scope, local-approval |
| `plc_test_delete` | test-harness | Delete | High | mcp-admin-scope, local-approval |
| `plc_test_get_results` | test-harness | Read | Controlled | mcp-admin-scope |
| `plc_test_list` | test-harness | Read | Controlled | mcp-admin-scope |
| `plc_test_run` | test-harness | Write | Controlled | mcp-admin-scope, local-approval |
