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
2. Linked tests need the simulated CPU loaded and in RUN (tia-op-plcsim-create-load). For an HMI alone, the tests made so far powered on an empty simulated CPU first; this is an observation, not a Siemens rule, and the case without any CPU is not verified.
3. The user starts the simulation in TIA Portal (Online > Simulation > Start). In the published catalogue (2.8.589) no MCP tool loads the HMI.
4. Once loaded once, list_unified_runtime_projects, start_unified_runtime_project and stop_unified_runtime_project act on the loaded copy.
5. Open https://localhost or the PC name in a browser and sign in to WinCC Unified RT.

## Siemens rules and pitfalls

- Rule from the product owner (15/12/2026): the link must be completely green in TIA Portal (network view, online access dialog: no red cross, no error icon) before any simulation test. If anything is not green, communication will not work: fix it first. Never call the link good from tool readbacks alone, and never ask the user to run a test while something is red.
- The download uses Ethernet port 20008: another program holding it blocks loading.
- A complete load stops a running simulation.
- After a change, load the HMI again: starting Runtime does not take new engineering data.
- Linked simulation was seen working on a PC station and on a Unified panel once the HMI connection was disabled at startup (see tia-op-unified-connect-plc: create it with `online=false`). With a connection created enabled at startup the screen stayed greyed out and the driver opened no connection. Report the link as working only when values appear.
- One Unified Runtime project runs at a time on a machine: starting the simulation of another HMI stops the running one. Give each screen a distinct title text so you can tell which HMI is on screen.
- start_unified_runtime_project refuses a project with unsaved changes (save_project first) and needs the source project open and selected in T-IA Connect.

## Verify

- Screen changes work and internal tags react. Linked: write a value with plcsim_batch_write, see it, operate a button, read it with plcsim_batch_read.

## Source

TIA Portal information system (help), topics: Simulating a project; Using PLCSIM; Starting simulation and simulating behavior.
