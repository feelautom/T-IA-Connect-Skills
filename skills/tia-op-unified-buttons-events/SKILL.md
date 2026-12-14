---
name: tia-op-unified-buttons-events
description: Program WinCC Unified buttons and object events with JavaScript. Use before configuring any event. Déclencheurs : bouton marche arrêt, événement, appui, relâchement, script IHM.
---

# Buttons and events

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The screen, the button and the tags exist.

## Procedure

1. set_event_handler on the object with the event and a JavaScript body.
2. Toggle on click: let t = Tags("HMI_Motor"); t.Write(!t.Read());
3. Momentary command: write true on Press and false on Release (not verified in execution).
4. compile_device after the handlers.

## Siemens rules and pitfalls

- set_event_handler refuses to replace an existing handler of the same event.
- Available events depend on the object. Activated only detects selection and does not ask for a password: do not put protected functions there. Functions on Deactivated do not run on a screen change.
- SetBitInTag, ResetBitInTag and InvertBitInTag need a current valid value: established connection, cyclic acquisition, tag used by an object.
- Do not let the HMI and the PLC program write the same value: the HMI writes a request, the program writes the output.

## Verify

- Operate the button in the simulation and read the value back.

## Source

TIA Portal information system (help), topics: Basics on the events; ResetBitInTag; Triggering the Press key and Release key events.
