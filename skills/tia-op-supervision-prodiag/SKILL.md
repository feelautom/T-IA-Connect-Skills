---
name: tia-op-supervision-prodiag
description: Supervise a machine with ProDiag and program alarms. Use before configuring supervisions or PLC alarms. Déclencheurs : ProDiag, supervision, alarmes automate, diagnostic machine.
---

# ProDiag supervision and PLC alarms

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- S7-1500 program; the states to supervise and the texts wanted.

## Procedure

1. Define the supervisions and their settings (project-wide, under Common data); import_supervisions_xlsx for many.
2. Manage alarm texts with the PLC alarm text lists tools (get_plc_alarm_text_lists, export and import).
3. compile_device, then show the alarms on the HMI (alarm control or ProDiag objects).

## Siemens rules and pitfalls

- Settings exist only once a supervision or a GRAPH FB exists, and apply to every supervision of the project.
- Categories and subcategories are independent and can be combined.

## Verify

- Provoke each supervised state in simulation and read the alarm.

## Source

TIA Portal information system (help), topics: Overview of the ProDiag supervision settings; Overview of the subcategories.
