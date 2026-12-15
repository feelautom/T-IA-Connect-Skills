---
name: tia-op-network-profinet
description: Configure subnets, IP addresses, PROFINET device names and IO systems. Use before any network change. Déclencheurs : adresse IP, PROFINET, nom d'appareil, sous-réseau, périphérie décentralisée.
---

# PROFINET network

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- list_subnets and get_device_network_info: existing subnet, addresses and names.

## Procedure

1. create_subnet if needed, then configure_network for each interface. It needs the interface path and node index: read them first with get_device_network_info. A device with two interfaces (a Unified panel has two): configure the one the connection will use.
2. An IO system needs an IO controller (CPU or CP) and at least one IO device connected through their PROFINET interfaces; list_io_systems reads it back.
3. configure_profinet_identity for the device name.
4. Real hardware: the device name configured offline must also be assigned online to each IO device (TIA Portal: Assign PROFINET device name).
5. compile_device and load the hardware.

## Siemens rules and pitfalls

- S7-1500 CPUs with several interfaces: ring redundancy and IRT are limited to X1; some settings are read-only on the others.
- Compiling does not prove the device names are assigned on the plant.

## Verify

- get_device_network_info matches; scan_online_access on real hardware when online.

## Source

TIA Portal information system (help), topics: Creating a PROFINET IO system; Rules for CPUs with several PROFINET interfaces; Assign device name via communication table.
