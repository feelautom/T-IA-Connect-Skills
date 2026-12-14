---
name: tia-op-unified-simulate
description: Simulate a WinCC Unified HMI, alone or with a PLC simulated by PLCSIM Advanced. Use before starting any HMI simulation. Déclencheurs : simuler l'IHM, Start simulation, runtime Unified, localhost.
---

# Simulate the HMI

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The WinCC Unified Runtime component is installed, the project is compiled, saved, and a user is configured.
- Ask which test is wanted: HMI alone (internal tags), linked without program, or linked with program.

## Procedure

1. compile_device (PLC when linked, and HMI), then save_project.
2. A simulated CPU must be powered on before the HMI simulation (tia-op-plcsim-create-load). Linked tests also need it loaded, and in RUN.
3. The user starts the simulation in TIA Portal (Online > Simulation > Start). T-IA Connect has no tool that loads the HMI.
4. Once loaded once, list_unified_runtime_projects, start_unified_runtime_project and stop_unified_runtime_project act on the loaded copy.
5. Open https://localhost or the PC name in a browser and sign in to WinCC Unified RT.

## Siemens rules and pitfalls

- The download uses Ethernet port 20008: another program holding it blocks loading.
- A complete load stops a running simulation.
- After a change, load the HMI again: starting Runtime does not take new engineering data.
- Linked communication with a simulated CPU is the part to check most carefully; report it as working only when values appear.

## Verify

- Screen changes work and internal tags react. Linked: write a value with plcsim_batch_write, see it, operate a button, read it with plcsim_batch_read.

## Source

TIA Portal information system (help), topics: Simulating a project; Using PLCSIM; Starting simulation and simulating behavior.
