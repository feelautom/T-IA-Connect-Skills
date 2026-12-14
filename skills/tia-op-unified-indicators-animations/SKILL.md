---
name: tia-op-unified-indicators-animations
description: Make WinCC Unified objects change colour, flash, move or hide according to a tag, and raise alarms. Use before configuring an indicator or an animation. Déclencheurs : voyant, animation, couleur, clignotement, alarme IHM.
---

# Indicators, animations and alarms

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The objects and the tags exist.

## Procedure

1. On/off indicator: a coloured shape over a grey one, Visible bound to the Bool tag with set_tag_binding. set_visibility_animation and set_appearance_animation are for Basic and Comfort (Legacy) panels only, not for Unified.
2. Colour by value: tag dynamization with evaluation type Range, one colour per range.
3. Flashing: dynamization type Flashing, choose condition, colours and rate. set_flashing adds it on Unified items but never replaces an existing dynamization, and is proven on some object types only: read the result.
4. Discrete alarm: create_hmi_alarm with a trigger tag and a trigger bit.

## Siemens rules and pitfalls

- set_script_dynamization creates a script run when the property changes: it does not compute the value, so it cannot drive an indicator colour.
- Range conditions evaluate integers only: a decimal value is rounded down. Avoid overlapping ranges.
- Flashing is visible only if the two colours differ; the Range violation condition needs a PLC-linked tag.
- A trigger tag is Bool, Byte, Word, DWord, LWord or an array of them, and each alarm needs its own bit.

## Verify

- Change the tag value in the simulation and watch every state.

## Source

TIA Portal information system (help), topics: Dynamizing an object property with Range evaluation type; Dynamizing object property via flashing; Configuring discrete alarms; Configure trigger.
