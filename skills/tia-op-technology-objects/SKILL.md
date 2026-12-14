---
name: tia-op-technology-objects
description: Create and tune technology objects: PID and motion axes. Use before adding a PID or an axis. Déclencheurs : objet technologique, PID_Compact, régulation, axe, motion.
---

# Technology objects

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- CPU that supports the object; signals and units of the process or drive.

## Procedure

1. create_technological_object, then set_technological_parameter for scaling, limits and signals.
2. Call the instruction cyclically from the block type it requires (a cyclic interrupt OB for PID).
3. compile_device and load.
4. Commissioning and tuning are done with the user in TIA Portal (pretuning, fine tuning, axis commissioning).

## Siemens rules and pitfalls

- Never tune or move an axis on a real machine without the user present.
- Manual mode bypasses the controller: say it when you use it.

## Verify

- get_technological_object_detail matches; compile with 0 errors.

## Source

TIA Portal information system (help), topics: PID_Compact pretuning and manual mode; Guidelines on use of motion control.
