---
name: tia-op-version-control
description: Put TIA Portal objects under version control with workspaces. Use before exporting to Git. Déclencheurs : gestion de versions, Git, workspace, VCI, comparer les versions.
---

# Version control

Load this Skill at the moment of the operation. It does not authorize any change, download or online
operation: the user's request and the T-IA Connect server decide that. Tool names are MCP names; the
Copilot exposes the same operations under the same names when it advertises them.

## Before

- A folder the user chose for the workspace. TIA Portal does not talk to the version control program itself.

## Procedure

1. create_workspace on that folder, map the objects, sync_workspace to export.
2. vcs_status and vcs_diff, then vcs_commit when the user asks.
3. vcs_import or sync back to the project, then compile.

## Siemens rules and pitfalls

- Pushing to a remote publishes the code: only on an explicit request.
- Resolve differences between workspace and project before synchronizing, to avoid overwriting work.

## Verify

- Workspace and project show identical objects.

## Source

TIA Portal information system (help), topics: TIA Portal Version Control Interface basics.
