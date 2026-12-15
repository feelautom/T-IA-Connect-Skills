---
name: tia-op-program-blocks
description: Create OB, FB, FC blocks and their interface in LAD, FBD, SCL or GRAPH. Use before writing PLC code. Déclencheurs : créer un bloc, FB, FC, OB, programme SCL, langage contact, GRAPH.
---

# Program blocks

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- list_blocks and get_block_details for existing blocks and numbering.
- get_block_generation_guide before generating a block.

## Procedure

1. Choose: OB called by the system, FB with its own memory (instance DB), FC without memory, DB for data.
2. create_program_block (language SCL, code in the networks list) or generate_and_import_block; create_scl_block is deprecated. create_udt first for shared structures. Read get_block_generation_guide before the first generation.
3. compile_block, then compile_device.
4. On a compile or import error, look up suggest_llm_tips_for_error and search_tia_help before changing the logic.

## Siemens rules and pitfalls

- The same output should be written in one place only.
- Keywords and reserved identifiers cannot be used as names.
- Replacing a block that was never compiled is refused (it cannot be exported while inconsistent): compile it first.
- Do not replace an existing block without the user's agreement: snapshot it first (create_block_snapshot).

## Verify

- Compile with 0 errors; get_block_details shows the expected interface and networks.

## Source

TIA Portal information system (help), topics: Overview of the block types; Blocks in the user program; Keywords and reserved identifiers.
