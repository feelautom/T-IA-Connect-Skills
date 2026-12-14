---
name: tia-op-unified-parameter-sets
description: Manage recipes with Unified parameter set types and parameter sets. Use before building recipes on an HMI. Déclencheurs : recettes, jeux de paramètres, parameter control.
---

# Recipes (parameter sets)

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The parameters of one product and their data types, ideally one PLC or HMI user data type.

## Procedure

1. Create the parameter set type from simple tags or from an unlocked user data type; its items take the names and types of the elements.
2. Create parameter sets (records) in engineering or at runtime.
3. Add the parameter set control to a screen and configure the exchange with the PLC (list_parameter_sets reads them).

## Siemens rules and pitfalls

- Changing the structure goes through a new version of the user data type.
- Loading a parameter set writes values to the machine: protect the action with user rights.

## Verify

- In simulation, activate a set and read the values on the PLC side.

## Source

TIA Portal information system (help), topics: Basics of parameter control; Configuring parameter sets without parameter set control.
