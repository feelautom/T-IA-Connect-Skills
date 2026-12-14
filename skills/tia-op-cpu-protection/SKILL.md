---
name: tia-op-cpu-protection
description: Set CPU properties, access levels, passwords and user rights. Use before touching protection or CPU properties. Déclencheurs : protection CPU, niveau d'accès, mot de passe automate, utilisateurs et rôles.
---

# CPU properties and protection

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- CPU family and firmware: the access control model depends on them.
- Never invent, generate or echo a password: the user provides it or stores it with store_secret.

## Procedure

1. diagnose_cpu_configuration or get_cpu_properties to read the current state.
2. configure_cpu_properties and set_protection_level for the requested settings, passwords by secret reference when supported.
3. compile_device, then load.

## Siemens rules and pitfalls

- S7-1500 up to firmware V3.0 (S7-1200 up to V4.6) uses access levels with passwords. From V3.1 (V4.6) users and roles with function rights can be used.
- With users and roles, a configuration compiles and loads only if at least one user has full access (including fail-safe for F-CPUs).
- Complete protection without a password blocks HMI access too.

## Verify

- get_protection_level matches; an HMI that must connect still can.

## Source

TIA Portal information system (help), topics: Configuring access levels; From the access level to the function right of users.
