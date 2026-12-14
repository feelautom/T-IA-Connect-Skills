---
name: tia-op-unified-connect-plc
description: Connect a WinCC Unified HMI to an S7 PLC and diagnose a connection that stays grey. Use before creating an HMI connection. Déclencheurs : liaison IHM automate, connexion HMI, valeurs hachurées, pupitre grisé.
---

# Connect the HMI to the PLC

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- HMI and PLC exist. Know whether the PLC is real or simulated.

## Procedure

1. Put both interfaces in the same subnet (configure_network).
2. create_hmi_connection, then read it back with get_hmi_connections: partner, PLC address and access point.
3. The access point configured in engineering (usually S7ONLINE) must lead to the PLC on the Runtime station.
4. compile_device for the PLC and for the HMI, save_project, load the PLC first, then the HMI.

## Siemens rules and pitfalls

- S7-1500 from firmware 2.9: a Unified HMI uses secure communication and the CPU needs a certificate. It reaches the HMI with its download: load the HMI again after a certificate or CPU change.
- A CPU with access protection needs a password in the connection. Never invent one. With complete protection and no password, not even HMI access is possible.
- A Software Controller and Runtime on the same PC communicate over its virtual network interface.
- Without an alarm control on a screen, connection errors are not visible in Runtime.

## Verify

- A successful compile does not prove communication: see live values on the screen.
- With a simulated CPU the link has not been seen working: in the one test made, the screen stayed greyed out. Tell the user before starting.
- Hatched values: no valid value. Quality code 0x18 means never received, 0x14 means lost after reception.
- System alarm 537526273: connection not established. 537526274: CPU not in RUN. 537526276: PLC monitoring resources exceeded.

## Source

TIA Portal information system (help), topics: HMI connection; Configuring an internal HMI connection; Using secure HMI communication; Access password for the HMI connection; Quality codes of HMI tags; System alarms S7Plus; Configuring access levels.
