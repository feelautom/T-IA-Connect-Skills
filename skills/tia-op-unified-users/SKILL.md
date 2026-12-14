---
name: tia-op-unified-users
description: Set up users and roles for a WinCC Unified Runtime. Use before protecting HMI functions. Déclencheurs : utilisateurs IHM, rôles, droits, connexion opérateur.
---

# Unified users and access rights

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- Who may do what. Passwords are entered by the user.

## Procedure

1. create_project_user and create_custom_role, then assign_role_to_user.
2. Set the required function right on the protected objects.
3. compile_device and load; users are managed locally or centrally.

## Siemens rules and pitfalls

- In the load preview, choose Reset to start values for Runtime values only on the first load of the user data; later loads use Keep current values, or users changed at runtime are lost.
- On the runtime device the user management belongs to the device and serves every project on it.
- The Activated event does not ask for a password: protect another event.

## Verify

- Sign in with each role and try an allowed and a refused action.

## Source

TIA Portal information system (help), topics: Downloading local user management; Loading central user management; Basics on the events.
