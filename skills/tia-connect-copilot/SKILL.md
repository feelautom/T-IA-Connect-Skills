---
name: tia-connect-copilot
description: Route built-in T-IA Connect Copilot work to the exact domain Skill and preserve live runtime authority and schemas.
---

For CPU configuration, first read get_mcp_usage_guide(topic="cpu-configuration") or [the shared CPU workflow](../tia-connect-copilot-project-and-device/references/cpu-configuration.md). Preserve explicit questions and resume existing targets without recreation.

# T-IA Connect built-in Copilot

Use this Skill when operating or diagnosing the in-app Copilot. Select the narrowest domain Skill below, then use the exact tool name and live schema advertised by the current application instance.

- `tia-connect-copilot-project-and-device` - Inspect and manage TIA Portal instances, projects, devices, jobs, and project artifacts.
- `tia-connect-copilot-hardware-and-network` - Inspect and configure hardware catalogs, CPUs, networks, topology, and device services.
- `tia-connect-copilot-plc-blocks` - Read, generate, import, modify, protect, compile, and organize PLC software blocks.
- `tia-connect-copilot-tags-udts-and-watch` - Manage tags, constants, UDTs, watch or force tables, snapshots, and related imports.
- `tia-connect-copilot-hmi` - Work with HMI screens, items, tags, alarms, scripts, graphics, and runtime settings.
- `tia-connect-copilot-libraries-and-version-control` - Use project or global libraries, VCI workspaces, and Git source-control workflows.
- `tia-connect-copilot-online-security-and-safety` - Inspect and operate online sessions, CPU protection, users, secrets, and Safety workflows.
- `tia-connect-copilot-advanced-engineering` - Use motion, drives, ProDiag, Safety engineering, graph, specification, and software-unit tools.
- `tia-connect-copilot-knowledge-and-planning` - Search bounded documentation, use Copilot memory, and manage analysis or plan workflows.
- `tia-connect-copilot-simulation-testing-and-codesys` - Operate PLCSIM, PLC test harnesses, and CODESYS projects in dedicated disposable environments.
- `tia-connect-copilot-reports-patterns-and-settings` - Generate reports, inspect or instantiate patterns, and manage communication settings.

The current handler catalog, provider response, license, selected project, local approval, Safety state, and delegated authority are authoritative. Skills never authorize a mutation, provider call, physical action, secret access, filesystem write, installation, release, or deployment.
