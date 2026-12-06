---
name: tia-connect-api
description: Use and troubleshoot the T-IA Connect REST API through its stable broker, exact generated endpoint catalog, and project-instance routing contract.
---

# T-IA Connect REST API

Use this Skill when an agent or integration must discover, call, explain, or diagnose the T-IA Connect REST API.

## Stable entry point

- Keep ordinary REST and MCP clients on the configured stable broker, `http://localhost:9000` by default.
- Managed project listeners use the configured dynamic range, `9001` through `9100` by default. They are not ports such as `90001`.
- The broker forwards explicit project route families to the currently selected ready project. Broker-owned and unclassified routes stay local.
- The current closed routing catalog classifies 521 endpoints as project-proxied, 77 as explicitly broker-owned, and 36 as broker-local unclassified. Check the generated owner before assuming project forwarding.
- Direct project-port REST calls remain supported for explicit diagnostics or compatibility. Never configure an MCP client on a project port.
- Read [references/broker-routing.md](references/broker-routing.md) before diagnosing ports, selection, multi-project behavior, or HTTP 409/502/503.

## Endpoint discovery

- This build declares 634 exact method/route endpoints: 623 visible through ApiExplorer/Swagger and 11 intentionally hidden.
- Read [references/endpoints.md](references/endpoints.md) only when the exact method, route, owner, risk, feature, or parameter contract is needed.
- Reconcile the installed build through `/swagger/docs/v1` or `/openapi.json` before execution. Source documentation does not prove that a different installed build exposes the same contract.
- Treat endpoint identifiers as ordinal machine identifiers. Preserve HTTP method, route-template case, placeholders, constraints, catch-all markers, and separators exactly.

## Safe calling workflow

1. Verify `/api/health/ping` on the stable broker and record the exact product/build identity.
2. Authenticate `GET /api/instances`, then use `POST /api/project-instances/actions/select` with the exact `instanceId`. If needed, start a listener with `POST /api/project-instances/actions/start`, select it, and open the project before ready-project operations.
3. Confirm API-key or bearer authentication, license, feature, scope, project state, and local approval prerequisites for the exact endpoint.
4. Capture a read-only pre-state before any mutation and obtain the approval required by the surrounding workflow.
5. Call the exact route through the stable broker unless a bounded direct-port diagnostic is explicitly intended.
6. For a mutation, verify the effect through independent readback and prove bounded cleanup. Never infer success from HTTP status alone.

## Authority boundary

This Skill is generated documentation, not execution authority. T-IA Connect remains authoritative for authentication, license, feature gates, scopes, project binding, approvals, quotas, Runtime capability, Safety, and current endpoint availability. A documented endpoint without matching runtime evidence is not certified as working.
