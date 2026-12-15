---
name: tia-op-unified-create-hmi
description: Create a WinCC Unified HMI device (Comfort Panel or Unified PC Runtime). Use before adding any HMI to a TIA Portal project. Déclencheurs : créer un IHM, ajouter un pupitre, station PC Unified.
---

# Create a WinCC Unified HMI

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- Know the kind of device wanted: Unified Comfort Panel (fixed screen size) or PC station running WinCC Unified PC Runtime. Ask when the request does not say it.
- For a panel, offer both routes and let the user choose: from the catalogue (encrypted transfer must then be unchecked or given a password by hand), or from the bundled model with encrypted transfer already off (create_from_master_copy, libraryType=BundledUnified, standard MTP700 to MTP2200, V20 and V21).

## Procedure

1. search_hardware_catalog, then add_device with the exact identifier and version returned. PC station: no ParentDeviceName; the result gives hmiDeviceName, the Runtime software name.
2. Panel created from the catalogue: ask the user to open Runtime settings > General > Encrypted transfer and uncheck Activate encrypted transfer, or to enter a compliant password there. Openness cannot set these fields.
3. compile_device with scope device, then save_project.
4. Define a start screen (see tia-op-unified-screens): a project without start screen cannot be compiled and loaded.

## Siemens rules and pitfalls

- Bundled model (create_from_master_copy): use the exact master copy path the catalogue lists (for example `Unified_Panel_EncryptedTransferOff`, not the panel name) and the target type identifier with version `21.0.0.0` even when the hardware catalogue shows 21.1. The result is an empty device: no tag table content, no screen, no connection. The device is named HMI_1 and its software HMI_1_RT; use the names returned.
- PC station: add_device with the Runtime order number creates the station and the HMI software together; plug the Ethernet interface and set its address (tia-op-hardware-add-device), then create the connection (tia-op-unified-connect-plc).
- A Unified device created from scratch fails its first compile while encrypted transfer is activated without a password.
- Never replace an existing panel automatically after a compile error.
- A missing WinCC Unified Runtime licence starts Runtime in demo mode: tell the user.

## Verify

- list_devices shows the station and the HMI software; the compile reports 0 errors.

## Source

TIA Portal information system (help), topics: Defining the start screen; Simulating a project.
