---
name: tia-op-diagnostics
description: Find why a CPU is in STOP or shows an error. Use for any fault. Déclencheurs : diagnostic, CPU en STOP, LED erreur, buffer de diagnostic.
---

# Diagnostics

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- An online access to the CPU (go_online), or a simulated instance.

## Procedure

1. get_cpu_state and get_cpu_online_diagnostics (plcsim_get_instance_diagnostics for a simulation).
2. Read the diagnostics buffer from the newest entry and look for the events before the STOP.
3. Fix the cause in the project, compile, load, check again.

## Siemens rules and pitfalls

- The diagnostics buffer is a ring buffer, newest entry first; it survives a power loss and is cleared only by a factory reset.
- Do not restart a CPU on a machine before the cause is understood.

## Verify

- No new error entry after the correction.

## Source

TIA Portal information system (help), topics: Basic information on the diagnostics buffer.
