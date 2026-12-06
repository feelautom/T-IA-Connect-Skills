---
name: tia-connect-copilot-libraries-and-version-control
description: Use project or global libraries, VCI workspaces, and Git source-control workflows.
---

# Libraries, VCI, and source control

Use this Skill for built-in Copilot runtime categories: library, vci, vcs-scm.

1. Confirm the current provider, model, license, project binding, conversation, and required runtime dependency.
2. Read [references/tools.md](references/tools.md) only when the exact domain index is needed.
3. Use the exact case-sensitive name and the live JSON schema; never infer parameters from the Skill index.
4. Capture pre-state and obtain the exact approval required for every change or deletion of existing items, external call, physical effect, secret, or filesystem output; never ask for confirmation to create what the user explicitly asked for.
5. Read back the functional result independently and report blocked prerequisites explicitly.

- Inspect library versions, repository state, branch, and workspace mapping first.
- Restore, checkout, merge, deletion, network publication, and archive operations require explicit scope.

This Skill is guidance only. It does not bypass T-IA Connect licensing, local approval, Runtime Enrollment, project binding, provider policy, Safety, quotas, cancellation, or delegated-authority checks.
