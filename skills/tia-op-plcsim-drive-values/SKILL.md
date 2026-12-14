---
name: tia-op-plcsim-drive-values
description: Write and read values of a running PLCSIM Advanced instance. Use before forcing inputs or checking outputs in simulation. Déclencheurs : piloter les valeurs PLCSIM, simuler une entrée, lire une sortie, table de simulation.
---

# Drive and observe simulated values

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The instance is loaded and in RUN (tia-op-plcsim-create-load).

## Procedure

1. plcsim_connect, then plcsim_refresh_tags after any program or tag change (plcsim_list_tags shows what is reachable).
2. Write with plcsim_batch_write and read back with plcsim_batch_read.
3. For a repeatable scenario use a simulation profile (plcsim_save_profile, plcsim_start_simulation) or a test (plc_test_create, plc_test_run).
4. plcsim_stop_simulation when done; keep the instance while the user is still testing.

## Siemens rules and pitfalls

- A value written by the simulator can be overwritten by the program at the next cycle: check what writes the tag.
- A running profile rewrites its button, slider and input widgets every cycle: keep tags typed on the HMI out of it.
- Internal HMI tags are not PLC values: the simulator cannot reach them.
- These writes act on the simulator only; never present them as a test of real wiring.

## Verify

- Every written value is read back, and the expected outputs follow.

## Source

TIA Portal information system (help), topics: Working with PLCSIM.
