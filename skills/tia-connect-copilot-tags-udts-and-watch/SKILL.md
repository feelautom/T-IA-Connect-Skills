---
name: tia-connect-copilot-tags-udts-and-watch
description: Manage tags, constants, UDTs, watch or force tables, snapshots, and related imports.
---

# Tags, UDTs, watch tables, and history

Use this Skill for built-in Copilot runtime categories: tags, udt.

1. Confirm the current provider, model, license, project binding, conversation, and required runtime dependency.
2. Read [references/tools.md](references/tools.md) only when the exact domain index is needed.
3. Use the exact case-sensitive name and the live JSON schema; never infer parameters from the Skill index.
4. Capture pre-state and obtain the exact approval required for every change or deletion of existing items, external call, physical effect, secret, or filesystem output; never ask for confirmation to create what the user explicitly asked for.
5. Read back the functional result independently and report blocked prerequisites explicitly.

- Preserve exact Siemens names, data types, addresses, and table identity.
- Before creating PLC tags, read the existing tags of every table with get_all_tags: the default tag table holds the tags TIA Portal creates for the clock and system memory (for example Clock_1Hz on %M100.5). Reuse such a tag, or rename it with rename_tag, instead of adding a second name on the same address.
- create_tag and create_tags never refuse an address that is already used: the created tag then carries a notice naming the other tag. compile_device lists these addresses in shared_addresses, because TIA Portal marks them in yellow but does not report them at compilation. Decide from that information; nothing is imposed.
- Use run-owned fixture names and prove readback and cleanup after mutations.

This Skill is guidance only. It does not bypass T-IA Connect licensing, local approval, Runtime Enrollment, project binding, provider policy, Safety, quotas, cancellation, or delegated-authority checks.
