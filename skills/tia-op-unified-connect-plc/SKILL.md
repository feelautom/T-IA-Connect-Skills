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
- Both interfaces are in the same subnet (configure_network). The PLC program is loaded and the CPU is in RUN.

## Procedure

1. create_hmi_connection with `online=false`. On current versions this is the default on WinCC Unified, so the parameter can be omitted; give it explicitly anyway, because older versions created the connection enabled at startup and the Runtime driver never opened a connection to the PLC in the tests made (see the pitfall below).
2. Read it back with get_hmi_connections: partner, PLC address, access point, and `DisabledAtStartup` which must be `True`.
3. The access point configured in engineering (usually S7ONLINE) must lead to the PLC on the Runtime station.
4. Create the HMI tags on this connection (absolute address, acquisition 100 ms). Tags bound to a connection are lost when that connection is deleted: create them again after any change of connection.
5. compile_device for the PLC and for the HMI, save_project, load the PLC first, then the HMI (Start simulation in TIA Portal, a user gesture).
6. Verify communication (below) before building more on top of it.

## Siemens rules and pitfalls

- A link must be completely green in TIA Portal (network view, online access dialog: no red cross, no error icon) before any simulation test. If anything is not green, communication will not work: fix it first. Never call the link good from tool readbacks alone, and never ask the user to run a test while something is red.
- **Connection created enabled at startup does not communicate (seen in five tests, one project, V21.1).** A connection created with an explicit `online=true` has `DisabledAtStartup=False` (older versions of T-IA Connect also used `online=true` as the default; current versions default to `online=false` on WinCC Unified). The Runtime started, the screens loaded, but the S7 driver process opened no connection to the PLC (port 102) and the fields stayed hatched. A connection created by hand in the TIA Portal network view (HMI connection mode) has `DisabledAtStartup=True` and worked at once: the driver opened its connections and values appeared. The same connection created by the tool with `online=false` also has `DisabledAtStartup=True` and worked on a PC station Runtime. Treat `DisabledAtStartup=True` as the working state until proven otherwise; the exact mechanism is not explained.
- The same behaviour was seen on a Unified panel with a connection created by hand. A connection created by the tool with `online=false` was proven on the PC station Runtime only.
- Connection names are unique across the whole project, not per HMI device: a name already used on another HMI device is refused ("name is not unique").
- On Unified, a connection by address (not integrated, created when the requested HMI address differs from the device address) accepts absolute addresses only, and is refused while an integrated connection to the same PLC exists.
- Memory bits (%M) are valid for the test: what matters is that the connection is established, not the area read.
- S7-1500 from firmware 2.9: a Unified HMI uses secure communication and the CPU needs a certificate. It reaches the HMI with its download: load the HMI again after a certificate or CPU change.
- A CPU with access protection needs a password in the connection. Never invent one. With complete protection and no password, not even HMI access is possible.
- A Software Controller and Runtime on the same PC communicate over its virtual network interface.
- Without an alarm control on a screen, connection errors are not visible in Runtime.
- A new SIMATIC PC station with a Unified Runtime refuses to compile the HMI while "Activate encrypted transfer" is checked; Openness cannot change it: the user unchecks it in Runtime settings > General.

## Verify

- A successful compile does not prove communication: see live values on the screen.
- Reliable check on the Runtime machine: the S7 communication driver process (`WCCILS7pComDrv`) must own established TCP connections to the PLC address on port 102. None means the connection is not working, whatever the readbacks say.
- Show which HMI is running by giving each screen a distinct title text: a panel and a PC station can look identical.
- One Unified Runtime project runs at a time on a machine: the Runtime log shows a stop before each start. Start only the HMI under test.
- Hatched values: no valid value. Quality code 0x18 means never received, 0x14 means lost after reception.
- System alarm 537526273: connection not established. 537526274: CPU not in RUN. 537526276: PLC monitoring resources exceeded.

## Source

TIA Portal information system (help), topics: HMI connection; Configuring an internal HMI connection; Using secure HMI communication; Access password for the HMI connection; Quality codes of HMI tags; System alarms S7Plus; Configuring access levels. The `DisabledAtStartup` behaviour comes from tests on one machine and is not in the help.
