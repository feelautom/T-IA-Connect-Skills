# Stable broker and project routing

This reference is generated from the production broker route-authority catalog. Do not maintain a second route list by hand.

## Runtime topology

- The configured broker port is the stable client origin: `9000` by default.
- Each managed open project owns one isolated API listener selected from `broker port + 1` through the configured range end: `9001-9100` by default.
- Port allocation chooses the next available allowed port; a project is not permanently bound to a particular number across restarts.
- WPF project selection is routing authority. A project route sent to the broker is forwarded only to the currently selected ready project instance.
- WPF and REST selection share global state, not per-client state. Selection followed by a call is not atomic; coordinate clients. Open/create and instance attach/launch need a selected running listener, not an already loaded project. Job status/cancel routes resolve the unique job owner rather than the current selection.
- Authenticate `GET /api/instances` even when optional API-key enforcement is disabled. Use a master API key or a Bearer token with `api.read` or `mcp.read`; restricted discovery can omit project metadata. Only `GET /api/health/ping` and `GET /api/health/recovery` are public health probes.
- Direct REST calls to a known project listener remain supported, but ordinary clients should retain the stable broker address. MCP must always target the broker.
- Current generated endpoint ownership: 521 project-proxied, 77 explicitly broker-owned, 36 broker-local unclassified.

## Broker-owned route families

- `/api/health`
- `/api/instances`
- `/api/project-instances`
- `/api/license`
- `/api/settings`
- `/api/docs`
- `/api/prompts`
- `/api/system`
- `/api/assets`
- `/api/security`
- `/api/contract`

## Project-owned route families

- `/api/artifacts`
- `/api/assistant`
- `/api/audit`
- `/api/blockgeneration`
- `/api/catalog/actions`
- `/api/catalog/cache`
- `/api/codesys`
- `/api/command`
- `/api/cpu-configuration`
- `/api/design-spec`
- `/api/developer/assistant`
- `/api/devices`
- `/api/diagnostic`
- `/api/fatsat`
- `/api/history`
- `/api/hmi`
- `/api/instance`
- `/api/jobs`
- `/api/libraries`
- `/api/network`
- `/api/online`
- `/api/online-access`
- `/api/operation-history`
- `/api/patterns`
- `/api/pipelines`
- `/api/project/library`
- `/api/projects`
- `/api/reports`
- `/api/security/roles`
- `/api/security/users`
- `/api/simulation`
- `/api/source-control`
- `/api/tag-tables`
- `/api/testharness`
- `/api/tests`
- `/api/vci`
- `/api/workplans`

Exact PLCSim machine templates take precedence over the simulation project family. Runtime, registered instances and persistence execute locally without project selection; tag connections, profiles and simulation engine state retain project ownership. Other project ownership is tested before broker ownership so narrow project security routes remain project-bound. Unknown families remain local and diagnosed as unclassified; unknown simulation actions retain project admission.

## Diagnostic decisions

| Observation | Meaning | Next check |
|---|---|---|
| Broker health succeeds on `9000`, but a project operation has no project context | The stable broker is alive; no ready project is selected or the route stayed local | Inspect `GET /api/instances`, start/select the intended instance, open its project if needed, then retry through `9000` |
| HTTP `409` on open/create/save/close or another project mutation | The broker refused to host project state locally because no project target was selected | Start or select a project instance on `9001+`; keep the client base URL on `9000` |
| HTTP `502` from a routed project call | The selected project listener did not answer | Check target process/listener health and transition state; do not silently fall back to another project |
| HTTP `503` from routing | Selection changed, target is transitioning/unavailable, admission is closed, or the managed endpoint is invalid | Refresh project-instance state and select one exact ready target |
| HTTP `401` or `403` | Authentication, scope, license, feature, Runtime capability, or approval rejected the call | Inspect the returned safe code and the exact endpoint prerequisites; changing ports is not a remedy |
| HTTP `404` or Swagger mismatch | Wrong route spelling, hidden endpoint, incompatible installed build, or source/runtime drift | Reconcile exact installed Swagger and build identity against the generated endpoint index |

Never diagnose a healthy stable broker as removed merely because a project-scoped call failed. Conversely, broker health alone does not prove that a selected TIA project or every API endpoint is functional.
