# Exact tool index - Knowledge, memory, specifications, and plans

Generated domain count: 28. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `get_doc_section` | DocumentationToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `get_help_topic_details` | KnowledgeToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `get_llm_tips` | KnowledgeToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `list_analysis_reports` | AnalysisToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `list_doc_sections` | DocumentationToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `read_analysis_report` | AnalysisToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `read_memory` | MemoryToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `request_continuation` | MemoryToolHandler | knowledge | Write | Controlled | explicit-mutation-scope, runtime-authority-checks |
| `save_analysis_report` | AnalysisToolHandler | knowledge | Write | Controlled | explicit-mutation-scope, runtime-authority-checks |
| `search_docs` | DocumentationToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `search_online_docs` | KnowledgeToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `search_tia_help` | KnowledgeToolHandler | knowledge | Read | Informational | runtime-authority-checks |
| `submit_llm_tip` | KnowledgeToolHandler | knowledge | Write | Controlled | explicit-mutation-scope, runtime-authority-checks |
| `suggest_llm_tips_for_error` | KnowledgeToolHandler | knowledge | Write | Controlled | explicit-mutation-scope, runtime-authority-checks |
| `write_memory` | MemoryToolHandler | knowledge | Write | Controlled | explicit-mutation-scope, runtime-authority-checks |
| `add_workplan_execution_log` | WorkplanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `add_workplan_phase` | WorkplanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `cancel_plan` | PlanToolHandler | plan | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `complete_plan` | PlanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_plan` | PlanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_workplan` | WorkplanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_current_plan` | PlanToolHandler | plan | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_workplan` | WorkplanToolHandler | plan | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_workplan_progress` | WorkplanToolHandler | plan | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `mark_workplan_phase_implemented` | WorkplanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_active_workplan_phase` | WorkplanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `update_plan_step` | PlanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `update_workplan_verification` | WorkplanToolHandler | plan | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
