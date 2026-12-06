# Exact tool index - Motion, drives, and alarms

Generated from the 514-tool source and policy inventory. Domain count: 23. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `create_technological_object` | motion | Write | Controlled | current-project-binding |
| `delete_technological_object` | motion | Delete | High | current-project-binding, local-approval |
| `get_drive_parameter` | motion | Read | Informational | current-project-binding |
| `get_drive_parameters` | motion | Read | Informational | current-project-binding |
| `get_drive_telegrams` | motion | Read | Informational | current-project-binding |
| `get_drives` | motion | Read | Informational | current-project-binding |
| `get_drives_detailed` | motion | Read | Informational | current-project-binding |
| `get_technological_object_detail` | motion | Read | Informational | current-project-binding |
| `get_technological_objects` | motion | Read | Informational | current-project-binding |
| `get_technological_parameter` | motion | Read | Informational | current-project-binding |
| `set_drive_parameter` | motion | Write | Controlled | current-project-binding |
| `set_technological_parameter` | motion | Write | Controlled | current-project-binding |
| `create_plc_alarm_textlist` | plc-alarm | Write | Controlled | current-project-binding |
| `delete_plc_alarm_textlist` | plc-alarm | Delete | High | current-project-binding, local-approval |
| `export_plc_alarm_instance_texts_xlsx` | plc-alarm | Write | Controlled | current-project-binding |
| `export_plc_alarm_text_lists_xlsx` | plc-alarm | Write | Controlled | current-project-binding |
| `export_supervision_settings` | plc-alarm | Write | Controlled | current-project-binding |
| `export_supervisions_xlsx` | plc-alarm | Write | Controlled | current-project-binding |
| `get_plc_alarm_text_lists` | plc-alarm | Read | Informational | current-project-binding |
| `import_plc_alarm_text_lists_xlsx` | plc-alarm | Write | Controlled | current-project-binding |
| `import_supervision_settings` | plc-alarm | Write | Controlled | current-project-binding |
| `import_supervision_settings_xlsx` | plc-alarm | Write | Controlled | current-project-binding |
| `import_supervisions_xlsx` | plc-alarm | Write | Controlled | current-project-binding |
