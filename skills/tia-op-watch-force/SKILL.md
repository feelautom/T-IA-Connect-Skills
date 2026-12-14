---
name: tia-op-watch-force
description: Monitor, modify and force values with watch and force tables. Use before writing any value online. Déclencheurs : table de visualisation, table de forçage, forcer une sortie, modifier une variable.
---

# Watch and force tables

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- Online connection. On a real machine, the user confirms that no dangerous situation can result.

## Procedure

1. create_watch_table and add_watch_table_entries; get_watch_table reads it.
2. Modify changes a value once or at a trigger point; the program can overwrite it.
3. Forcing keeps a value until it is stopped. TIA Portal forces only peripheral inputs and outputs.

## Siemens rules and pitfalls

- Modifying or forcing can move a machine: never do it without an explicit request.
- Controlling peripheral outputs from a watch table can cause a time-out and put the CPU in STOP.
- A force stays active after the table is closed: stop it in TIA Portal when done.

## Verify

- Values read back; no force left active.

## Source

TIA Portal information system (help), topics: Introduction to modifying tags; Modify now command for tags; Introduction to forcing tags.
