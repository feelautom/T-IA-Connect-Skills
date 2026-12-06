# Exact tool index - Knowledge and assistant

Generated from the 514-tool source and policy inventory. Domain count: 28. Generation is not runtime or parity validation.

Names are ordinal and case-sensitive. Descriptions and schemas are intentionally not copied here; call get_mcp_tool_details only when the live declaration is needed.

| Tool | Category | Effect | Risk | Server prerequisites |
|---|---|---|---|---|
| `copilot_chat` | assistant | Delete | Critical | mcp-admin-scope, current-project-binding, isolated-physical-target, local-approval, continuous-delegated-authority |
| `copilot_clear_history` | assistant | Delete | High | mcp-admin-scope, local-approval |
| `copilot_export_history` | assistant | Write | Controlled | mcp-admin-scope, local-approval |
| `copilot_get_history` | assistant | Read | Controlled | mcp-admin-scope |
| `copilot_get_last_response` | assistant | Read | Controlled | mcp-admin-scope |
| `copilot_get_settings` | assistant | Read | Controlled | mcp-admin-scope |
| `copilot_list_providers` | assistant | Read | Controlled | mcp-admin-scope |
| `copilot_select_provider` | assistant | Write | Controlled | mcp-admin-scope, local-approval |
| `copilot_stop` | assistant | Write | Controlled | mcp-admin-scope, local-approval |
| `get_custom_doc_chunk` | custom-docs | Read | Informational | none |
| `get_custom_doc_full_text` | custom-docs | Read | Informational | none |
| `get_custom_docs_stats` | custom-docs | Read | Informational | none |
| `list_custom_docs` | custom-docs | Read | Informational | none |
| `search_custom_docs` | custom-docs | Read | Informational | none |
| `get_help_topic_details` | knowledge | Read | Informational | none |
| `search_online_docs` | knowledge | Read | Informational | none |
| `search_tia_help` | knowledge | Read | Informational | none |
| `draft_llm_tip_bugtrace_ticket` | llm-tip | Write | Controlled | mcp-admin-scope, local-approval |
| `get_llm_tip_dashboard` | llm-tip | Read | Controlled | mcp-admin-scope |
| `get_llm_tip_stats` | llm-tip | Read | Controlled | mcp-admin-scope |
| `get_llm_tips` | llm-tip | Read | Controlled | mcp-admin-scope |
| `preview_llm_tip_feedback` | llm-tip | Read | Controlled | mcp-admin-scope |
| `record_llm_tip_feedback` | llm-tip | Write | Controlled | mcp-admin-scope, local-approval |
| `submit_llm_tip` | llm-tip | Write | Controlled | mcp-admin-scope, local-approval |
| `submit_llm_tip_to_vendor` | llm-tip | Write | Controlled | mcp-admin-scope, local-approval |
| `suggest_llm_tips_for_error` | llm-tip | Read | Controlled | mcp-admin-scope |
| `update_llm_tip_lifecycle` | llm-tip | Write | Controlled | mcp-admin-scope, local-approval |
| `upvote_llm_tip` | llm-tip | Write | Controlled | mcp-admin-scope, local-approval |
