# Exact tool index - Simulation, testing, and CODESYS

Generated domain count: 69. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `codesys_add_device` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_build` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_close_project` | CodesysToolHandler | codesys | Delete | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_create_lad_pou` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_create_pou` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_create_project` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_export_pou` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_get_blocks` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_get_devices` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_get_gvl_code` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_get_pou_code` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_get_project` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_get_project_overview` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_get_version` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_introspect` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_list_catalog` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_list_gvls` | CodesysToolHandler | codesys | Read | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, runtime-authority-checks |
| `codesys_open_project` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_save_project` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_set_pou_code` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `codesys_update_lad_pou` | CodesysToolHandler | codesys | Write | High | current-project-or-runtime-context, codesys-license-and-dedicated-environment, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_batch_read` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_batch_set_widgets` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_batch_write` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_connect` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_create_instance` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_delete_instance` | SimulationToolHandler | simulation | Delete | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_delete_persistence` | SimulationToolHandler | simulation | Delete | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_delete_profile` | SimulationToolHandler | simulation | Delete | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_disconnect` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_get_instance_config` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_get_instance_diagnostics` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_get_instance_state` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_get_network` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_get_persistence` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_get_runtime_config` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_get_simulation_state` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_get_virtual_adapter` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_list_instances` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_list_persistence` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_list_profiles` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_list_tags` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_load_profile` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_memory_reset` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_power_off` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_power_on` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_read_tag` | SimulationToolHandler | simulation | Read | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, runtime-authority-checks |
| `plcsim_refresh_tags` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_repair_instance` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_run` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_save_profile` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_set_instance_config` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_set_network` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_set_runtime_config` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_set_runtime_port` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_set_virtual_adapter_ipv4` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_set_widget_value` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_start_runtime` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_start_simulation` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_status` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_stop` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_stop_simulation` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_update_profile` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plcsim_write_tag` | SimulationToolHandler | simulation | Write | High | current-project-or-runtime-context, plcsim-license-and-owned-instance, explicit-mutation-scope, runtime-authority-checks |
| `plc_test_create` | TestHarnessToolHandler | testing | Write | High | current-project-or-runtime-context, test-harness-license-and-owned-fixture, explicit-mutation-scope, runtime-authority-checks |
| `plc_test_delete` | TestHarnessToolHandler | testing | Write | High | current-project-or-runtime-context, test-harness-license-and-owned-fixture, explicit-mutation-scope, runtime-authority-checks |
| `plc_test_get_results` | TestHarnessToolHandler | testing | Write | High | current-project-or-runtime-context, test-harness-license-and-owned-fixture, explicit-mutation-scope, runtime-authority-checks |
| `plc_test_list` | TestHarnessToolHandler | testing | Write | High | current-project-or-runtime-context, test-harness-license-and-owned-fixture, explicit-mutation-scope, runtime-authority-checks |
| `plc_test_run` | TestHarnessToolHandler | testing | Write | High | current-project-or-runtime-context, test-harness-license-and-owned-fixture, explicit-mutation-scope, runtime-authority-checks |
