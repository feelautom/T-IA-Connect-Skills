---
name: tia-op-unified-screens
description: Create WinCC Unified screens, place objects and set the start screen. Use before creating or editing a screen. Déclencheurs : créer une vue, écran IHM, champ de saisie, écran de démarrage.
---

# Create a screen

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The HMI device exists. For objects that show values, the HMI tags exist.

## Procedure

1. get_hmi_screens_tree to see what exists, then create_hmi_screen. Keep the screen size of the device.
2. add_screen_items in one call for several objects, then configure_screen_item for properties.
3. Display or enter a value with an IO field bound to a tag (set_tag_binding). Mode Input/output lets the operator write, Output only shows.
4. Set the start screen with configure_hmi_runtime.
5. Read back with get_hmi_screen_details, then compile_device.

## Siemens rules and pitfalls

- One start screen per device; compile and download require it.
- An IO field in Output mode cannot raise the Input finished event.
- In a linked project, add an alarm control so that system alarms are visible.

## Verify

- get_hmi_screen_details matches the request; compile with 0 errors.

## Source

TIA Portal information system (help), topics: IO field; Defining the start screen.
