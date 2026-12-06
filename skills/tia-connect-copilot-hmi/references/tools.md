# Exact tool index - HMI engineering

Generated domain count: 66. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `add_screen_item` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `add_screen_items` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `configure_hmi_runtime` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `configure_hmi_screen` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `configure_screen_item` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `configure_unified_component` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `configure_unified_hmi_symbol` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_graphic_list` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_alarm` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_connection` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_cycle` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_screen` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_script` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_tag` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_tag_table` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_hmi_tags` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_text_list` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_hmi_alarm` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_hmi_connection` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_hmi_screen` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_hmi_tag` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_hmi_tag_table` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_hmi_tags` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_screen_item` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_hmi_alarm_classes` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_analog_alarms` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_connections` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_cycles` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_discrete_alarms` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_library_items` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_logs` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_plant_views` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_runtime_settings` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_screen_details` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_screen_global_elements` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_screen_overview` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_screens_tree` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_script_content` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_scripts_tree` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_hmi_tags_tree` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_screen_item_properties` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `identify_unified_hmi_symbol` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_unified_component` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `import_wincc_graphic` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `list_hmi_project_graphics` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_hmi_tag_tables` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_hmi_tags` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_hmi_text_graphic_lists` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_unified_hmi_symbols` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_unified_runtime_projects` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_wincc_graphics` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `modify_hmi_script` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `place_unified_hmi_symbol` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `read_unified_hmi_symbol` | HmiToolHandler | hmi | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `remove_animation` | HmiToolHandler | hmi | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `replace_unified_component` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_appearance_animation` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_event_handler` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_flashing` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_script_dynamization` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_tag_binding` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_unified_component_binding` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_unified_component_dynamization` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_visibility_animation` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `start_unified_runtime_project` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `stop_unified_runtime_project` | HmiToolHandler | hmi | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
