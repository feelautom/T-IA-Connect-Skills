---
name: tia-op-download-online
description: Load a PLC and go online safely, then compare offline and online. Use before any download or online access. Déclencheurs : charger l'automate, télécharger, passer en ligne, comparer en ligne.
---

# Download and online

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The user asked for it and knows the CPU is stopped. A real machine needs a safe state.
- Compile with 0 errors, project saved, right access path (get_pgpc_diagnostic, list_access_points).

## Procedure

1. scan_online_access when the target is not known.
2. download_to_plc; never answer a preview question on the user's behalf.
3. Read the job result, then go_online and compare_online_offline.

## Siemens rules and pitfalls

- A normal load transfers what differs between offline and online.
- Load and reset puts every value, retentive ones included, back to its initial value.
- An uncertain result is checked (get_cpu_state) before any retry.

## Verify

- CPU in the expected state, offline and online identical.

## Source

TIA Portal information system (help), topics: Introduction to loading of blocks; Basics of project data comparison.
