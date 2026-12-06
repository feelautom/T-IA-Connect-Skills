# Exact tool index - Advanced engineering and software units

Generated domain count: 50. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `create_design_spec` | BlueprintToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_plc_alarm_textlist` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_safety_runtime_group` | SafetyToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_technological_object` | MotionToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_plc_alarm_textlist` | ProDiagToolHandler | advanced | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_safety_runtime_group` | SafetyToolHandler | advanced | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_technological_object` | MotionToolHandler | advanced | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_plc_alarm_instance_texts_xlsx` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_plc_alarm_text_lists_xlsx` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_prodiag_info` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_supervision_settings` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `export_supervisions_xlsx` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `generate_and_import_phase` | BlueprintToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `generate_graph_block` | GraphToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `generate_phase_scl` | BlueprintToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_drive_parameter` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_drive_parameters` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_drive_telegrams` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_drives` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_drives_detailed` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_plc_alarm_text_lists` | ProDiagToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_safety_runtime_groups` | SafetyToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_safety_settings` | SafetyToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_safety_signatures` | SafetyToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_safety_summary` | SafetyToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_spec_model` | BlueprintToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_specification_context` | SpecificationToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_technological_object_detail` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_technological_objects` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_technological_parameter` | MotionToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `import_plc_alarm_text_lists_xlsx` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_supervision_settings` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_supervision_settings_xlsx` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_supervisions_xlsx` | ProDiagToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `list_phases` | BlueprintToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_specifications` | SpecificationToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `load_design_spec` | BlueprintToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `load_specification` | SpecificationToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `login_safety_program` | SafetyToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `logoff_safety_program` | SafetyToolHandler | advanced | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `read_spec_chunk` | SpecificationToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `search_spec_text` | SpecificationToolHandler | advanced | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `set_drive_parameter` | MotionToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_technological_parameter` | MotionToolHandler | advanced | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `add_software_unit_relation` | SoftwareUnitToolHandler | software-unit | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_software_unit` | SoftwareUnitToolHandler | software-unit | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_software_unit` | SoftwareUnitToolHandler | software-unit | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_software_unit_relations` | SoftwareUnitToolHandler | software-unit | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_software_units` | SoftwareUnitToolHandler | software-unit | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `set_software_unit_namespace` | SoftwareUnitToolHandler | software-unit | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
