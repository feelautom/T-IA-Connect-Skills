---
name: tia-connect-mcp-hmi
description: Work with WinCC Unified and Legacy HMI screens, items, tags, alarms, scripts, graphics, and runtime settings.
---

# HMI

Use this Skill for T-IA Connect MCP categories: hmi.

## Direct execution and targeted discovery

1. Call the exact tool immediately when the user request is explicit and the tool name and required arguments are already known. Do not add unrelated server, license, catalog, or project-status calls.
2. Read [references/tools.md](references/tools.md) only when the exact domain tool is unknown.
3. Call get_mcp_tool_details only when an unfamiliar schema or a sensitive operation requires its live contract; do not call it for a routine known tool.
4. Inspect only the minimum target state needed for the requested effect. Generic pre-state discovery is not required for direct reads or routine open/create operations whose inputs are complete.
5. Preserve every server scope, binding, approval, Safety, quota, and delegated-authority requirement returned by T-IA Connect.
6. For asynchronous operations, poll the returned job to a terminal state, then read back only the result needed to establish success.
7. On failure, use reasonCode, action, and operationState to select a targeted diagnostic. Never retry an uncertain mutation merely because it is marked retryable.

## Domain decisions

- Resolve Unified versus Legacy only when the selected operation differs between those targets.
- Before creating a WinCC Unified panel, propose two routes and let the user choose, with no default. From scratch: add_device, then manually in TIA Portal Runtime settings > General > Encrypted transfer uncheck Activate encrypted transfer, or enter matching Password and Confirm password (minimum 8 characters, uppercase, lowercase, number and special character), then press Enter to confirm. From a model: create_from_master_copy with libraryType=BundledUnified, masterCopyPath=Unified_Panel_EncryptedTransferOff, newDeviceName and targetTypeIdentifier; the station and panel take newDeviceName and the HMI software is named <newDeviceName>_RT. The supplied version-specific MTP1000 Unified Comfort is factory default, with one empty factory Default tag table and no screens, variables or connections; ONLY encrypted transfer is disabled, so downloads to the panel are unencrypted. Openness V20/V21 cannot set those encrypted-transfer fields.
- BundledUnified supports standard Unified Comfort MTP700/1000/1200/1500/1900/2200 and ships libraries for V20/V21 only. Basic, SIPLUS, PC Runtime and a missing version/model are refused with the from-scratch alternative. The panel reference is changed with ChangeType and read back; station, panel DeviceItem and HmiSoftware names are renamed and read back. Never automatically replace an existing panel after a compile failure.
- Encryption can later be activated manually on the same page; obtain a compliant password, store it with store_secret and use secretRef. Current download_to_plc targets PLC software, not Unified HMI: do not claim that a stored secret enables HMI download.
- WinCC Unified PC panel: one add_device call with the full catalogue type identifier including its version (shape OrderNumber:6AV2 155-xxxxx-xxxx/<version>: replace xxxxx-xxxx and <version> with the exact values returned by search_hardware_catalog, never send the placeholders), no ParentDeviceName. deviceName names the PC station; the result field hmiDeviceName gives the Runtime software name, which is read-only. Proven on installed V20 and V21; V17 to V19 are not proven.
- A Unified panel or PC Runtime created from scratch has encrypted transfer activated without a password, so its first compile fails because no password is set. Openness exposes no setting for it (probed on V21): the user unchecks Activate encrypted transfer in TIA Portal under Runtime settings > General > Encrypted transfer, then compile again.
- Unified Runtime: a project appears in list_unified_runtime_projects only after TIA Portal has loaded it once (start simulation by hand in TIA Portal). Then start_unified_runtime_project and stop_unified_runtime_project act by that project ID, without any TIA project binding. A missing WinCC Unified Runtime licence starts it in demo mode (this is not the T-IA Connect licence).
- Unified graphic symbols: use the identifier returned by list_unified_hmi_symbols, which can differ from the graphic file name. Identifying an existing symbol can answer unknown: report unknown, never infer an identity from the item name.
- Inspect only the supported properties and target-specific limitations required before configuring an item.
- Read back screens, items, tags, bindings, events, and runtime settings before compiling.

## Authority boundary

This Skill is a routing and methodology adapter. It does not authorize a write, delete, online, physical, Safety, secret, VM, filesystem, or external-service operation. The current T-IA Connect response and the user-approved scope remain authoritative.
