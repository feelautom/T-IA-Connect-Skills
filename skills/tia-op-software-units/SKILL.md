---
name: tia-op-software-units
description: Split a PLC program into software units with published objects and relations. Use before working with units. Déclencheurs : unités logicielles, software units, publier un bloc, relations.
---

# Software units

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- CPU that supports software units; an agreed split of the program.

## Procedure

1. create_software_unit, create or move the objects, publish_block for what others use, add_software_unit_relation.
2. compile_device.

## Siemens rules and pitfalls

- A unit reaches another unit's block only if the block is published and a relation exists.
- A relation is one-way: no self relation and no circular relation.

## Verify

- get_software_unit_relations matches; compile with 0 errors.

## Source

TIA Portal information system (help), topics: Basics of relations; Rules for program elements in Software Units.
