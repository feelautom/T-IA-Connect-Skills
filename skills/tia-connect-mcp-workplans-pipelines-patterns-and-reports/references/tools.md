# Exact tool index - Workplans, pipelines, patterns, and reports

Generated from the 514-tool source and policy inventory. Domain count: 31. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `get_pattern_details` | pattern | Read | Informational | none |
| `get_pattern_guide` | pattern | Read | Informational | none |
| `instantiate_pattern` | pattern | Write | Controlled | current-project-binding |
| `list_patterns` | pattern | Read | Informational | none |
| `search_patterns` | pattern | Read | Informational | none |
| `pipeline_delete` | pipeline | Delete | High | mcp-admin-scope, local-approval |
| `pipeline_get` | pipeline | Write | Controlled | mcp-admin-scope, local-approval |
| `pipeline_get_template` | pipeline | Read | Controlled | mcp-admin-scope |
| `pipeline_history` | pipeline | Read | Controlled | mcp-admin-scope |
| `pipeline_instantiate_template` | pipeline | Write | Controlled | mcp-admin-scope, local-approval |
| `pipeline_list` | pipeline | Read | Controlled | mcp-admin-scope |
| `pipeline_list_templates` | pipeline | Write | Controlled | mcp-admin-scope, local-approval |
| `pipeline_run` | pipeline | Write | Critical | mcp-admin-scope, current-project-binding, isolated-physical-target, local-approval, continuous-delegated-authority |
| `pipeline_save` | pipeline | Write | Controlled | mcp-admin-scope, local-approval |
| `generate_project_deliverable` | reports | Write | Controlled | current-project-binding |
| `generate_project_report` | reports | Write | Controlled | current-project-binding |
| `add_workplan_artifact` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `add_workplan_execution_log` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `add_workplan_phase` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `archive_workplan` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `create_workplan` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `get_active_workplan_phase` | workplan | Read | Controlled | mcp-admin-scope |
| `get_workplan` | workplan | Read | Controlled | mcp-admin-scope |
| `get_workplan_progress` | workplan | Read | Controlled | mcp-admin-scope |
| `list_workplans` | workplan | Read | Controlled | mcp-admin-scope |
| `mark_workplan_phase_implemented` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `resolve_workplan_conflict` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `set_active_workplan_phase` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `update_workplan` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `update_workplan_phase` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
| `update_workplan_verification` | workplan | Write | Controlled | mcp-admin-scope, local-approval |
