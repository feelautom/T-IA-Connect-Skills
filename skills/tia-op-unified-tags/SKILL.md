---
name: tia-op-unified-tags
description: Create WinCC Unified HMI tags, internal or linked to PLC values. Use before creating or changing any HMI tag. Déclencheurs : variables IHM, variables internes, variables externes, accès absolu, cycle d'acquisition.
---

# Create HMI tags

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- Decide per tag: internal (no PLC link, value exists only while Runtime runs) or external (reads and writes a PLC value through a connection).
- External tags need the connection first (tia-op-unified-connect-plc) and the PLC tag or address.

## Procedure

1. Internal tag: create_hmi_tags with tagName and dataType, initialValue if wanted. No connection, address, plcTag, accessMode or acquisitionCycle.
2. External tag: add connection plus plcTag (symbolic access) or address (absolute access). For absolute access on an integrated connection give plcTag together with accessMode=AbsoluteAccess, so that the PLC tag column stays filled.
3. Set acquisitionMode and acquisitionCycle only as needed: CyclicOnUse updates while the tag is displayed or logged, OnDemand only through a function or script.
4. Read the result of each tag, not only the count, and have the tag table checked in TIA Portal when the link matters.

## Siemens rules and pitfalls

- Symbolic access is the default and follows address changes. Elements of optimized data blocks are reachable only symbolically.
- After an absolute address change, compile PLC and HMI and load the HMI again: nothing reports the mismatch.
- The tag name is unique in the project.
- An internal tag is system-wide by default. The Local session scope limits it to one user session: it cannot trigger alarms or tasks, cannot be logged and has no persistence.

## Verify

- list_hmi_tags lists the tags (it does not return access mode or cycle).

## Source

TIA Portal information system (help), topics: Basics of tags; Creating internal tags; Creating external tags; Addressing external tags; Defining the acquisition cycle for a tag; Specify Local session scope.
