---
name: tia-op-compile
description: Compile hardware and software with the right scope. Use before loading or after any change. Déclencheurs : compiler, compilation, erreurs de compilation.
---

# Compile

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Procedure

1. compile_device with scope device to compile hardware and software; compile_block for one block.
2. Read every error and warning; fix the first causes first.
3. save_project after a successful compile.

## Siemens rules and pitfalls

- Project data must be compiled before loading.
- A software-only compile does not take hardware changes into account.
- Only one compile can run on a device at a time: wait for the job (get_job_status).

## Verify

- 0 errors, and the warnings have been read.

## Source

TIA Portal information system (help), topics: Compiling project data; General information on compiling project data.
