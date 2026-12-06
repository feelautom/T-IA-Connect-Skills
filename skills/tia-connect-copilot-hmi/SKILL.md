---
name: tia-connect-copilot-hmi
description: Work with HMI screens, items, tags, alarms, scripts, graphics, and runtime settings.
---

# HMI engineering

Use this Skill for built-in Copilot runtime categories: hmi.

1. Confirm the current provider, model, license, project binding, conversation, and required runtime dependency.
2. Read [references/tools.md](references/tools.md) only when the exact domain index is needed.
3. Use the exact case-sensitive name and the live JSON schema; never infer parameters from the Skill index.
4. Capture pre-state and obtain the exact approval required for every change or deletion of existing items, external call, physical effect, secret, or filesystem output; never ask for confirmation to create what the user explicitly asked for.
5. Read back the functional result independently and report blocked prerequisites explicitly.

- Identify Unified versus Legacy and inspect supported target properties first.
- WinCC Unified PC panel: one add_device call with the full catalogue type identifier including its version (shape OrderNumber:6AV2 155-xxxxx-xxxx/<version>: replace xxxxx-xxxx and <version> with the exact values returned by search_hardware_catalog, never send the placeholders), no ParentDeviceName. deviceName names the PC station; the result field hmiDeviceName gives the Runtime software name, which is read-only. Proven on installed V20 and V21; V17 to V19 are not proven.
- A new Unified panel or PC Runtime has encrypted transfer activated without a password, so its first compile fails because no password is set. Openness exposes no setting for it (probed on V21): the user unchecks Activate encrypted transfer in TIA Portal under Runtime settings > General > Encrypted transfer, then compile again.
- Unified Runtime: a project appears in list_unified_runtime_projects only after TIA Portal has loaded it once (start simulation by hand in TIA Portal). Then start_unified_runtime_project and stop_unified_runtime_project act by that project ID, without any TIA project binding. A missing WinCC Unified Runtime licence starts it in demo mode (this is not the T-IA Connect licence).
- Unified graphic symbols: use the identifier returned by list_unified_hmi_symbols, which can differ from the graphic file name. Identifying an existing symbol can answer unknown: report unknown, never infer an identity from the item name.
- Read back screen items, bindings, events, tags, and runtime settings before claiming success.

This Skill is guidance only. It does not bypass T-IA Connect licensing, local approval, Runtime Enrollment, project binding, provider policy, Safety, quotas, cancellation, or delegated-authority checks.
