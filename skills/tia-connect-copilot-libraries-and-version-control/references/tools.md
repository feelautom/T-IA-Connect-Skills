# Exact tool index - Libraries, VCI, and source control

Generated domain count: 48. Names are exact ordinal identifiers. Descriptions and schemas remain in the live handler declaration.

| Tool | Handler | Category | Effect | Risk | Prerequisite hints |
|---|---|---|---|---|---|
| `archive_global_library` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `close_global_library` | LibraryToolHandler | library | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `compare_library_type_versions` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `copy_library_type_to_global_library` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_from_library_type` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_from_master_copy` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_global_library` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_library_type_version` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_master_copy` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_master_copy_folder` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_library_type` | LibraryToolHandler | library | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_master_copy` | LibraryToolHandler | library | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_cross_references` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_global_library_tree` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_library_types` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_master_copies` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_project_library` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_project_library_tree` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `list_global_libraries` | LibraryToolHandler | library | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `open_global_library` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `release_library_type_version` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `save_global_library` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `set_library_type_default_version` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `update_project_from_library_type` | LibraryToolHandler | library | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_workspace` | VciToolHandler | vci | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `create_workspace_group` | VciToolHandler | vci | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `delete_workspace` | VciToolHandler | vci | Delete | High | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `get_workspace_groups` | VciToolHandler | vci | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_workspace_mappings` | VciToolHandler | vci | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `get_workspaces` | VciToolHandler | vci | Read | Informational | current-project-or-runtime-context, runtime-authority-checks |
| `sync_workspace` | VciToolHandler | vci | Write | Controlled | current-project-or-runtime-context, explicit-mutation-scope, runtime-authority-checks |
| `vcs_branch_checkout` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_branch_create` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_branch_delete` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_branch_list` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_commit` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_config` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_diff` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_init` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_log` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_merge` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_pull` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_push` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_remote_add` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_remote_list` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_remote_remove` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_restore` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
| `vcs_status` | SourceControlToolHandler | vcs-scm | Write | Controlled | current-project-or-runtime-context, vcs-license-and-owned-repository, explicit-mutation-scope, runtime-authority-checks |
