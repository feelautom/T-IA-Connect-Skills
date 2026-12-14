---
name: tia-op-data-blocks-udt
description: Create data blocks and PLC data types and choose optimized or standard access. Use before creating a DB or a UDT. Déclencheurs : bloc de données, DB, UDT, accès optimisé.
---

# Data blocks and data types

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- Who reads the data: program only, HMI, or a partner that needs fixed offsets.

## Procedure

1. create_udt for repeated structures, then the DB that uses it.
2. Global DB: free structure, accessible from any block. Instance DB: structure given by the FB interface. ARRAY DB: one array (S7-1500).
3. Choose optimized access by default; standard access only when absolute offsets are required.
4. compile_device.

## Siemens rules and pitfalls

- Optimized blocks have no fixed offsets: data is reachable only by symbolic name.
- Changing a DB structure can reset its values at the next load: say it before loading.

## Verify

- get_block_details matches; compile with 0 errors.

## Source

TIA Portal information system (help), topics: Basic principles for programming of data blocks; Basics of block access; Global data blocks (DB).
