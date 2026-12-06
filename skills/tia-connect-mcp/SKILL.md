---
name: tia-connect-mcp
description: Route T-IA Connect MCP requests to the exact domain Skill while preserving runtime discovery and server-side authority.
---

# T-IA Connect MCP router

For CPU configuration, first read get_mcp_usage_guide(topic="cpu-configuration") or [the shared CPU workflow](../tia-connect-mcp-hardware-network-and-cpu/references/cpu-configuration.md). Preserve explicit questions and resume existing targets without recreation.

Use this Skill when selecting a T-IA Connect MCP workflow or when the exact tool domain is unclear.

When the request already identifies an exact MCP tool, or an unambiguous workflow whose tool and required arguments are known, call that tool directly. Follow only the operation-specific job status and readback needed to establish its result.
Do not run server, license, catalog, or project-status diagnostics as a generic preamble. Use search_mcp_tools, paged get_mcp_tool_reference, get_mcp_tool_details, or a targeted status read only when the tool, schema, capability, binding, or cause of a concrete failure is actually unknown.
search_mcp_tools matches English tool names and descriptions only: translate the user's request into English keywords before calling it, whatever language the user wrote in.
When a tool returns an error or a refusal from TIA Portal, first call suggest_llm_tips_for_error with the exact error text, then search_tia_help and get_help_topic_details, and only then correct or work around it (say so in your summary); after fixing a non-trivial error, propose a sanitized tip with submit_llm_tip.

The generated Skills are published in the public GitHub repository https://github.com/feelautom/T-IA-Connect-Skills. T-IA Connect does not embed, serve or install them: the MCP server only gives that address and the prompt tia-connect-install-skills, which the user gives to an AI to read and install the Skills. MCP itself never installs, updates, removes, or blocks on Skills.

Select one domain Skill:

- `tia-connect-mcp-discovery-and-documentation` - Discover the exact T-IA Connect MCP catalog, server state, documentation, and session capabilities.
- `tia-connect-mcp-project-lifecycle` - Open, create, inspect, save, archive, retrieve, attach, and close TIA Portal projects through T-IA Connect MCP.
- `tia-connect-mcp-hardware-network-and-cpu` - Inspect and configure TIA hardware, PROFINET, PG/PC access, CPU web server, and OPC UA services.
- `tia-connect-mcp-plc-software-and-blocks` - Read, generate, import, modify, protect, compile, and organize PLC software with exact T-IA Connect MCP tools.
- `tia-connect-mcp-tags-udts-and-watch` - Manage PLC tags, constants, UDTs, watch tables, force tables, and their import or export workflows.
- `tia-connect-mcp-hmi` - Work with WinCC Unified and Legacy HMI screens, items, tags, alarms, scripts, graphics, and runtime settings.
- `tia-connect-mcp-libraries-history-and-vcs` - Use project or global libraries, snapshots, Git source control, and VCI workspaces through T-IA Connect MCP.
- `tia-connect-mcp-online-and-diagnostics` - Connect to PLC targets, inspect diagnostics, compare states, upload, download, and control online sessions.
- `tia-connect-mcp-simulation-testing-and-fat-sat` - Operate PLCSim Advanced, PLC test harnesses, persistence, profiles, networks, and FAT/SAT evidence workflows.
- `tia-connect-mcp-security-approvals-and-safety` - Inspect and manage T-IA Connect security, secrets, CPU protection, project users, approvals, and Safety workflows.
- `tia-connect-mcp-motion-drives-and-alarms` - Inspect and configure drives, technological objects, telegrams, parameters, PLC alarms, and supervision settings.
- `tia-connect-mcp-workplans-pipelines-patterns-and-reports` - Plan, route, instantiate, execute, verify, and report T-IA Connect automation workflows.
- `tia-connect-mcp-codesys` - Inspect and automate CODESYS projects, devices, POUs, GVLs, LAD code, builds, saves, and exports.
- `tia-connect-mcp-knowledge-and-assistant` - Use custom documentation, knowledge search, assistant state, and privacy-aware LLM tip workflows.

Skills guide discovery and method only. T-IA Connect remains authoritative for license, scopes, current binding, approval, Safety, quotas, delegated authority, and execution. A Skill never grants permission to mutate a project, VM, PLC, filesystem, or external service.
