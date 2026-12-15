---
name: tia-op-project-lifecycle
description: Create, open, save, archive or close a TIA Portal project safely. Use before any project operation. Déclencheurs : créer un projet, ouvrir, enregistrer, archiver, fermer le projet.
---

# Project lifecycle

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- get_project_status and list_project_instances: which project is open, in which instance, with unsaved changes or not.

## Procedure

1. create_project or open_project; select_project_instance (instance id and port) when several instances run. These calls are asynchronous: they return a jobId, poll get_job_status until it is Completed (creating a project took about a minute). Say whether TIA Portal shows its window (showGui); the server setting may ask.
2. save_project after every meaningful step and before anything that can close TIA Portal or start a simulation.
3. archive_project before a risky change or an upgrade; retrieve_project restores an archive.
4. close_project only when the user asked for it: unsaved work is lost.

## Siemens rules and pitfalls

- Never switch or close an instance that another user or agent is working in.
- Opening a project made with an older TIA version upgrades it: keep the original or an archive.

## Verify

- get_project_status shows the expected project and no pending modification.

## Source

TIA Portal information system (help), topics: Working with project archives; Protection concept for project data.
