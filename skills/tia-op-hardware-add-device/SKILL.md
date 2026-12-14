---
name: tia-op-hardware-add-device
description: Add a PLC or device and plug modules into its rack. Use before adding hardware. Déclencheurs : ajouter un automate, ajouter une CPU, insérer une carte, configuration matérielle.
---

# Add devices and modules

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- Order number and firmware of the real hardware, when it exists.

## Procedure

1. search_hardware_catalog, then add_device with the exact identifier returned.
2. get_compatible_slots, then plug_module in a free and permitted slot.
3. get_device_hardware_details to read back slots and addresses.
4. compile_device with scope device, then save_project.

## Siemens rules and pitfalls

- Slot rules depend on the family: modules can only go to slots the catalogue allows.
- S7-1500: up to 31 modules besides the CPU on one rack; at most three power supply modules, each feeding the modules to its right.
- change_cpu_type changes the configuration: check the program and addresses afterwards.

## Verify

- The hardware tree matches the request and the compile has 0 errors.

## Source

TIA Portal information system (help), topics: Rack: Inserting a module; Rack: General slot rules; Slot rules for S7-1500 modules.
