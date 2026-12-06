# Exact tool index - HMI

Generated from the 514-tool source and policy inventory. Domain count: 69. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `add_screen_item` | hmi | Write | Controlled | current-project-binding |
| `add_screen_items` | hmi | Write | Controlled | current-project-binding |
| `configure_hmi_runtime` | hmi | Write | Controlled | current-project-binding |
| `configure_hmi_screen` | hmi | Write | Controlled | current-project-binding |
| `configure_screen_item` | hmi | Write | Controlled | current-project-binding |
| `configure_unified_component` | hmi | Write | Controlled | current-project-binding |
| `configure_unified_hmi_symbol` | hmi | Write | Controlled | current-project-binding |
| `create_graphic_list` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_alarm` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_connection` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_cycle` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_screen` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_script` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_tag` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_tag_table` | hmi | Write | Controlled | current-project-binding |
| `create_hmi_tags` | hmi | Write | Controlled | current-project-binding |
| `create_text_list` | hmi | Write | Controlled | current-project-binding |
| `delete_hmi_alarm` | hmi | Delete | High | current-project-binding, local-approval |
| `delete_hmi_connection` | hmi | Delete | High | current-project-binding, local-approval |
| `delete_hmi_screen` | hmi | Delete | High | current-project-binding, local-approval |
| `delete_hmi_tag` | hmi | Delete | High | current-project-binding, local-approval |
| `delete_hmi_tag_table` | hmi | Delete | High | current-project-binding, local-approval |
| `delete_hmi_tags` | hmi | Delete | High | current-project-binding, local-approval |
| `delete_screen_item` | hmi | Delete | High | current-project-binding, local-approval |
| `get_hmi_alarm_classes` | hmi | Read | Informational | current-project-binding |
| `get_hmi_analog_alarms` | hmi | Read | Informational | current-project-binding |
| `get_hmi_connections` | hmi | Read | Informational | current-project-binding |
| `get_hmi_cycles` | hmi | Read | Informational | current-project-binding |
| `get_hmi_discrete_alarms` | hmi | Read | Informational | current-project-binding |
| `get_hmi_library_items` | hmi | Read | Informational | current-project-binding |
| `get_hmi_logs` | hmi | Read | Informational | current-project-binding |
| `get_hmi_plant_views` | hmi | Read | Informational | current-project-binding |
| `get_hmi_runtime_settings` | hmi | Read | Informational | current-project-binding |
| `get_hmi_screen_details` | hmi | Read | Informational | current-project-binding |
| `get_hmi_screen_global_elements` | hmi | Read | Informational | current-project-binding |
| `get_hmi_screen_overview` | hmi | Read | Informational | current-project-binding |
| `get_hmi_screens_tree` | hmi | Read | Informational | current-project-binding |
| `get_hmi_script_content` | hmi | Read | Informational | current-project-binding |
| `get_hmi_scripts_tree` | hmi | Read | Informational | current-project-binding |
| `get_hmi_tags_tree` | hmi | Read | Informational | current-project-binding |
| `get_screen_item_properties` | hmi | Read | Informational | current-project-binding |
| `identify_unified_hmi_symbol` | hmi | Write | Controlled | current-project-binding, local-approval |
| `import_unified_component` | hmi | Write | Controlled | current-project-binding, local-approval |
| `import_wincc_graphic` | hmi | Write | Controlled | current-project-binding |
| `list_hmi_library_types` | hmi | Read | Informational | current-project-binding |
| `list_hmi_project_graphics` | hmi | Read | Informational | current-project-binding |
| `list_hmi_tag_tables` | hmi | Read | Informational | current-project-binding |
| `list_hmi_tags` | hmi | Read | Informational | current-project-binding |
| `list_hmi_text_graphic_lists` | hmi | Read | Informational | current-project-binding |
| `list_unified_hmi_symbols` | hmi | Read | Informational | current-project-binding |
| `list_unified_runtime_projects` | hmi | Read | Informational | none |
| `list_wincc_graphics` | hmi | Read | Informational | current-project-binding |
| `modify_hmi_script` | hmi | Write | Controlled | current-project-binding |
| `place_unified_hmi_symbol` | hmi | Write | Controlled | current-project-binding |
| `read_unified_hmi_symbol` | hmi | Read | Informational | current-project-binding |
| `remove_animation` | hmi | Delete | High | current-project-binding, local-approval |
| `replace_unified_component` | hmi | Write | Controlled | current-project-binding, local-approval |
| `run_hmi_device_wizard` | hmi | Write | Controlled | current-project-binding |
| `set_appearance_animation` | hmi | Write | Controlled | current-project-binding |
| `set_event_handler` | hmi | Write | Controlled | current-project-binding |
| `set_flashing` | hmi | Write | Controlled | current-project-binding |
| `set_movement_animation` | hmi | Write | Controlled | current-project-binding |
| `set_script_dynamization` | hmi | Write | Controlled | current-project-binding |
| `set_tag_binding` | hmi | Write | Controlled | current-project-binding |
| `set_unified_component_binding` | hmi | Write | Controlled | current-project-binding |
| `set_unified_component_dynamization` | hmi | Write | Controlled | current-project-binding |
| `set_visibility_animation` | hmi | Write | Controlled | current-project-binding |
| `start_unified_runtime_project` | hmi | Write | Controlled | none |
| `stop_unified_runtime_project` | hmi | Write | Controlled | none |
