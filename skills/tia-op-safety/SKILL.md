---
name: tia-op-safety
description: Work with a Safety program on an F-CPU. Use before anything on Safety. Déclencheurs : sécurité, F-CPU, programme de sécurité, mot de passe safety.
---

# Safety program

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- The user is authorized for Safety and knows that changes may need a new acceptance.
- Never invent or disable a Safety protection; passwords come from the user.

## Procedure

1. get_safety_summary, get_safety_settings and get_safety_signatures to record the state before.
2. Make only the requested change, compile_device, and load with the user.
3. Record the signatures after and report any difference.

## Siemens rules and pitfalls

- Separate passwords protect the F-CPU and the safety program; use different ones.
- Changes to F-blocks loaded in RUN require deactivated safety mode (Fast Commissioning): the plant is then not protected. After Fast Compile do not switch the CPU to STOP; finish with a consistent download and a STOP to RUN transition.
- A simulation or a test is not a safety validation.

## Verify

- Safety mode active again and signatures documented.

## Source

TIA Portal information system (help), topics: CPU-wide access protection for the safety-related project data; Access protection through the use of protection levels; Safety program in RUN mode.
