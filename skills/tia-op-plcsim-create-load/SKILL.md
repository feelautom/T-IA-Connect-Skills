---
name: tia-op-plcsim-create-load
description: Create a PLC instance in PLCSIM Advanced and load hardware and program into it. Use before any simulation of an S7-1500 program. Déclencheurs : créer un automate PLCSIM, charger dans le simulateur, mettre en RUN.
---

# Create and load a simulated PLC

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- plcsim_status first, and resolve its warnings. Do not delete, power off or load an instance you did not create without the user's agreement.
- list_devices: CPU order number and PROFINET address.

## Procedure

1. plcsim_create_instance with the exact order number as cpuType.
2. plcsim_power_on (the CPU goes to STOP), then plcsim_set_network and plcsim_get_network. Softbus mode: send subnetMask 0.0.0.0. TCP/IP modes: instance and PC adapter in the same subnet.
3. compile_device with scope device (hardware and software), then save_project.
4. download_to_plc with scope Hardware, then with scope Software. Say before calling that the CPU is stopped and restarted.
5. Confirm RUN with plcsim_status; plcsim_run starts a CPU that already holds a program. The Software load may already leave the CPU in RUN (in Softbus mode the server answers the start-modules question itself; in a TCP/IP mode you answer it); in that case plcsim_run is not needed. After a load where you answered the questions yourself, the CPU is in STOP: start_cpu, with targetPlcSimInstance if the instance name differs from the CPU name.

## Switching the network mode (Softbus to TCP/IP)

The order matters, each step refused otherwise (verified on V21.1, 15/12/2026):

1. plcsim_power_off on every instance. A mode change with an instance powered on fails (-72).
2. plcsim_set_runtime_config with networkMode TCPIPSingleAdapter.
3. plcsim_set_net_interface_bindings with pcInterfaceIndex 0. Before the mode change it fails (-19).
4. Create the instance, plcsim_power_on, then plcsim_set_network (for example 192.168.0.1 and 255.255.255.0). set_network only works while the instance is powered on.

## Siemens rules and pitfalls

- An instance created with a name already used reuses the persistence folder of the earlier instance (old program, protection, possibly a password). Use a new name for a clean start.
- plcsim_delete_instance deletes the persistence by default: pass deletePersistence=false to keep it. Never delete an instance or persistence you did not create.
- The Hardware load takes about two minutes, with a "failed to start" warning that is expected; the CPU stays in STOP until the Software load.
- Do not call plcsim_run before the first load: an empty CPU cannot run.
- In a TCP/IP mode scan_online_access may list no device although the download succeeds.
- A download whose operation state is unknown is not retried before checking the CPU with plcsim_status.
- A PLCSIM Advanced window (trial licence notice) on the simulation PC can block power on: ask the user to look.
- Loading transfers what differs between offline and online. Loading with reset returns every value, retentive ones included, to its initial value.

## Verify

- plcsim_status shows the instance in RUN without error LED.

## Source

TIA Portal information system (help), topics: Introduction to loading of blocks; General information on compiling project data.
