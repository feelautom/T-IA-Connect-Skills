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
2. download_to_plc; never answer a preview question on the user's behalf. The first call without answers returns the questions TIA asks (stop modules, consistent download, alarm text libraries, start modules, certificate check); the user chooses each answer, then the call is repeated with them. Take the choice TIA proposes only when the user said to.
3. Read the job result, then go_online and compare_online_offline.
4. The CPU is in STOP after a load. Start it with start_cpu, giving `targetPlcSimInstance` when the PLCSIM instance name differs from the CPU name in the project.

## Siemens rules and pitfalls

- With PLCSIM in a TCP/IP mode (TCPIPSingleAdapter) the server no longer answers the load questions by itself (it does so only in Softbus mode): pass every answer in `answers` (TlsVerificationConfiguration, ConsistentBlocksDownload, AlarmTextLibrariesDownload, StartModules). Verified 15/12/2026: Trusted and StartModule, chosen by the user, loaded the CPU and started it.
- A normal load transfers what differs between offline and online.
- The "stop modules" question: answering "no action" is refused by TIA ("configuration provided is invalid") when the simulated CPU is in RUN; only the stop-all answer is accepted. The result of that refused call has operation state unknown: read get_cpu_state before retrying.
- In one test, after a first download call without answers was interrupted, the next calls failed at once with "DownloadProvider service is null" until the project was closed and reopened. Cause not established (defect open); if it happens, reopen the project.
- Load and reset puts every value, retentive ones included, back to its initial value.
- An uncertain result is checked (get_cpu_state) before any retry.

## Verify

- CPU in the expected state, offline and online identical.

## Source

TIA Portal information system (help), topics: Introduction to loading of blocks; Basics of project data comparison.
