---
name: tia-op-opcua-webserver
description: Enable the CPU OPC UA server or web server and manage their users. Use before exposing data. Déclencheurs : OPC UA, serveur web automate, accès distant aux données.
---

# OPC UA and web server

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The user wants this exposure; which data, which clients. Licences required by the CPU.

## Procedure

1. get_opcua_config or get_webserver_config, then configure the server.
2. Create users with create_opcua_user or create_webserver_user; passwords come from the user.
3. compile_device and load.

## Siemens rules and pitfalls

- OPC UA endpoint: opc.tcp://<CPU address>:4840 by default.
- Publish only the data needed and prefer signed and encrypted endpoints over anonymous access.
- From firmware V3.1 (S7-1500) access is managed with users, roles and function rights.

## Verify

- A client connects with its user and sees only the intended data.

## Source

TIA Portal information system (help), topics: Access to the OPC UA server; End points of the OPC UA server; Useful information on the local user administration and access control.
