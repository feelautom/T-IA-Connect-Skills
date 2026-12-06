# Exact tool index - Reports, patterns, and communication settings

Generated domain count: 16. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `create_access_point` | CommunicationSettingsToolHandler | commsettings | Write | Controlled | explicit-mutation-scope, runtime-authority-checks |
| `delete_access_point` | CommunicationSettingsToolHandler | commsettings | Delete | High | explicit-mutation-scope, runtime-authority-checks |
| `get_pgpc_diagnostic` | CommunicationSettingsToolHandler | commsettings | Read | Informational | runtime-authority-checks |
| `list_access_points` | CommunicationSettingsToolHandler | commsettings | Read | Informational | runtime-authority-checks |
| `list_parameter_sets` | CommunicationSettingsToolHandler | commsettings | Read | Informational | runtime-authority-checks |
| `set_access_point_mapping` | CommunicationSettingsToolHandler | commsettings | Write | Controlled | explicit-mutation-scope, runtime-authority-checks |
| `get_pattern_details` | PatternToolHandler | patterns | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_pattern_guide` | PatternToolHandler | patterns | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `instantiate_pattern` | PatternToolHandler | patterns | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `list_patterns` | PatternToolHandler | patterns | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `search_patterns` | PatternToolHandler | patterns | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `fat_generate_report` | FatSatToolHandler | reports | Write | Controlled | current-project-or-runtime-context, reports-license-and-reviewed-output-path, explicit-mutation-scope, runtime-authority-checks |
| `generate_project_deliverable` | ReportsToolHandler | reports | Write | Controlled | current-project-or-runtime-context, reports-license-and-reviewed-output-path, explicit-mutation-scope, runtime-authority-checks |
| `generate_project_report` | ReportsToolHandler | reports | Write | Controlled | current-project-or-runtime-context, reports-license-and-reviewed-output-path, explicit-mutation-scope, runtime-authority-checks |
| `sat_generate_report` | FatSatToolHandler | reports | Write | Controlled | current-project-or-runtime-context, reports-license-and-reviewed-output-path, explicit-mutation-scope, runtime-authority-checks |
| `support_generate_evidence_report` | FatSatToolHandler | reports | Write | Controlled | current-project-or-runtime-context, reports-license-and-reviewed-output-path, explicit-mutation-scope, runtime-authority-checks |
