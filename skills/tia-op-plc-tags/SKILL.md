---
name: tia-op-plc-tags
description: Declare PLC tags, tag tables and constants. Use before creating tags. Déclencheurs : variables automate, table de variables, constantes, adresses %I %Q %M.
---

# PLC tags

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- list_tag_tables and list_tags: avoid duplicate names and overlapping addresses.

## Procedure

1. create_tag_table if needed, then create_tags in one call with name, data type and address.
2. create_constant for global constants.
3. Change with update_tag or rename_tag instead of delete and create.
4. compile_device.

## Siemens rules and pitfalls

- PLC tags and constants are declared per CPU.
- Check the free address areas of the hardware before assigning %I and %Q.
- A tag written by both program and HMI is a conflict: separate request and output.

## Verify

- list_tags shows the tags with types and addresses.

## Source

TIA Portal information system (help), topics: Opening the PLC tag tables; Structure of the PLC tag tables; Declaring PLC tags.
