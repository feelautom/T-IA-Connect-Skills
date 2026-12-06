# CPU configuration: prepare, create and resume

Use this common workflow from REST, MCP or built-in Copilot. Read the current tool schemas and project state before acting.
This guide describes a procedure, not permission to mutate hardware or evidence that a native operation has passed.

## Discover the target and ask before creating

1. Read `get_project_status` and `list_devices`. Determine whether the requested CPU already exists. If it does, use its exact existing route and skip creation.
2. For a new CPU, use `search_hardware_catalog` to discover candidates. Show the exact article, firmware, TIA version and TypeIdentifier returned by the server. A search match is not an accepted selection.
3. Ask which exact candidate and station name the user wants. Preserve identifier spelling, spaces and firmware notation. Never choose a newer firmware, truncated article or similarly named CPU silently.
4. Call `prepare_cpu_configuration` with the selection and name to obtain the questions. An incomplete preparation can return a questionnaire with `Success=false` and no token; inspect its data instead of guessing missing answers.
5. Ask the user to Preserve, Configure or Defer each setting below. Record the values in the common `choices` object and the decisions in `answers`. Do not translate display text back into invented identifiers.

| Exact capabilityId | Question to ask | Scope |
| --- | --- | --- |
| `confidentialDataProtection` | Keep confidential CPU data protection, change it, or decide later? | CPU, separate from login |
| `hardwareSecurePgHmi` | Keep the hardware secure PG/HMI setting, propose a change, or decide later? | CPU, not session TLS |
| `accessControl` | Keep or change the CPU access-control mode? | CPU |
| `legacyAccessLevels` | Keep or change the legacy level and its credential references? | CPU |
| `anonymousUser` | Keep or change Anonymous access for the whole project? | Project |
| `projectUsers` | Keep project users or request explicit user changes? | Project |
| `projectRoleMembership` | Keep role associations or request explicit membership changes? | Shared project roles |
| `cpuRuntimeRights` | Keep or change runtime rights for an exact custom-role/device pair? | Device target with project consumers |

`Preserve` means no value or setter is requested for that setting; it does not prove the native default is suitable.
`Configure` records the desired values. Before creation, Unknown support can be collected provisionally with
`NativeQualificationPending=true`: show that qualification is pending, never call the proposal applicable or configured.
Proven Unsupported remains blocked. `Defer` explicitly leaves configuration unfinished. A missing answer is not Preserve.
False is a real proposed boolean value. Do not pair Preserve with a proposed value. Unknown or duplicate capability keys are errors.

Repeat preparation with the explicit answers. The server re-reads its own catalogue and accepts only an exact unambiguous
identity. The client cannot supply catalogue authority or infer CPU family from an article prefix.

## Create once, then review what actually exists

Submit the unchanged prepared request and its returned `preparationToken` to `create_prepared_cpu` only after the user approves creation.
Preparation is Read+Admin+ProjectScoped; creation is Write+Admin+ProjectScoped+RequiresLocalApproval in MCP policy.
All existing server license, binding, delegated-authority and approval requirements remain in force.

The server checks the project, identity, requested answers and target name again under its STA/exclusive scope.
It consumes the token before one native creation attempt. It performs no automatic fallback, retry, save or security setter.
Pending tokens expire after 15 minutes and rotate in a bounded cache; an expired, consumed or evicted token cannot be replayed.
Obtain a new preparation when needed, with another current native target check, rather than reconstructing an old token.

Read these fields separately:

| Result | Meaning |
| --- | --- |
| `Created=false` | No creation attempt by this request. |
| `Created=true` | A new native station was observed; inspect target identity and diagnostic reasons. |
| `Created=null` | Effects of an attempt remain uncertain. An exception does not prove absence of creation. |
| `Configured=false` | Prepare/create have not applied the proposed configuration. |
| `ExistingDeviceName`, `ObservedNewDevices` | Observed targets to inspect, not names to recreate. |
| `Questionnaire.ProposedChoices` | Previous values, with credential-reference fields removed; not a complete apply payload. |
| `Questionnaire.Questions[].ReviewRequired` | Missing or invalidated answers, newly blocked settings or pending native qualification needing targeted review. |

The postcreation diagnostic retains the earlier answers and proposals. Keep answers that remain coherent; do not restart
the entire questionnaire. Explain newly observed defaults, blockers and project impacts, and ask only for new decisions or invalidated choices.
An earlier Configure answer is not acknowledgement of impacts that had not yet been shown.

## Resume an existing CPU without duplication

Use `prepare_cpu_configuration` with `existingDeviceName`, `choices` and `answers`, omitting the new selection/name/token.
It delegates to the same diagnostic engine as `diagnose_cpu_configuration`. Never call create to resume an existing target.
Alternatively call `diagnose_cpu_configuration` directly with that exact `deviceName` and proposed `request.choices`.

Read `Snapshot.Identity`, `Snapshot.ProjectSessionId`, `Snapshot.DeviceIdentifier`, per-setting differences/steps and
`Snapshot.ProjectImpact`. Failed reads, Unknown, Unsupported, blocked requests and already-conforming values are distinct.
Use the freshly observed binding for the later `apply_cpu_configuration` request, without replacing the user's proposed values.
Explain the project consumers and exact changes first. Supply `expectedProjectImpactToken` only after explicit acknowledgement
of that returned impact snapshot. Never invent or automatically accept a token to bypass a blocked project operation.

`allowPartial` is false unless partial execution is explicitly requested. Preflight covers every requested change before mutation.
A blocked requested setting prevents global success by default. Read each applied/failed/skipped step and actual readback;
do not turn a successful native command, hardware creation or compile into a claim of configured access or successful download.
There is no atomic rollback. Re-diagnose the same CPU after a partial result; preserve existing successes and request only remaining changes.
Save, compile, online connection and download remain separate operations requiring their own scope and evidence.

## Reconcile uncertain creation

After a completed uncertain attempt, explicit preparation triggers read-only reconciliation. An in-flight native call cannot be released.
The same project and a complete stable inventory must retain all earlier native identities and their identity shape.
No observed addition permits a fresh preparation only; it does not prove absence of every possible native effect.
One exact newly observed CPU returns existing-target continuation without a new creation token.
Partial non-CPU creation, unrelated or multiple additions, earlier object replacement/deletion, failed reads or a changed project remain ambiguous.
Read `ReconciliationReasonCode`, `ReconciliationInventoryConfirmed`, nullable Created and observed targets. Do not clear the uncertainty
by restarting a session or automatically submitting another create call. Creation remains a root operation, but reconciliation and project impact inventory traverse root stations, UngroupedDevicesGroup and recursive DeviceGroups/DeviceUserGroup.Groups. The returned full containment path includes native ancestor identifiers and provider identity, so ancestor replacement or movement at the same index changes the observed shape. Do not infer a destination group for a new station. Incomplete getters, cycles, duplicate identities including root/group overlap, ambiguous multiCPU owners or a changed containment path block continuation. The existing homonymous read-owner resolver remains the authority for target selection; inventory coverage does not imply route selection coverage.

## References, authentication and actual limits

Use opaque secret references obtained through the existing authorized vault workflow. Never request, print or copy a real secret into chat,
logs, examples or the proposed-values projection. Preparation, creation and diagnosis do not resolve vault values. Keep the original
reference-bearing choices privately for the separately approved apply call; public ProposedChoices deliberately omits those fields.
Confidential-data MasterSecret is not ProjectUser authentication. Name, authentication type and login secret form a separate tuple.
Before protected online connection/download, also read `get_mcp_usage_guide(topic="online-protected-cpu")`.

Anonymous affects the project. Runtime rights apply to an exact CustomRole/Device pair and may affect other consumers of that shared role.
No ordinary active user is automatically deactivated. The common engine supports explicit local-user creation, inactive/no-op role associations, and direct active-user role deltas only on the qualified Siemens V20 path with activation state preserved
through ProjectUsers and ProjectRoleMemberships. All users, exact role Identifiers and required references preflight before mutation.
New-user activation and default roles remain unknown before creation. Review that qualification dependency before approving the operation.
After creation, inspect the individual user readback. An activation mismatch or blocked active-user association leaves the created user in place
and returns partial failure, never configured success. Existing passwords are preserved when no reference is supplied; replacement is not qualified.
An explicit activation value may match the observed state but cannot request an automatic transition. Unrequested users, memberships and other
CPU consumers must remain unchanged. A thrown Create triggers individual observation, not a retry or implicit recreation.
Ordinary active-user role changes remain unqualified. Hardware secure PG/HMI remains Unknown, distinct from online TLS.
Do not infer S7-1200 G2 support from S7-1500 or invent a family/firmware contract. Central user modes and incomplete project inventories remain explicit limits.
Legacy password setters have no password getter: native acknowledgement is not secret verification, and a failed password write may leave
the explicitly changed level visible. Never substitute a transient NoAccess mode or promise a rollback of secrets.

## REST and assistant request shapes

| Phase | REST POST | MCP/Copilot |
| --- | --- | --- |
| Prepare or existing review | `/api/cpu-configuration/prepare`, body is the shared request | `prepare_cpu_configuration`, wrap shared request in `request` |
| Create once | `/api/cpu-configuration/create`, same request plus token | `create_prepared_cpu`, wrap shared request in `request` |
| Diagnose existing CPU | `/api/devices/{deviceName}/security/configuration/diagnose`, body is reconfiguration request | `diagnose_cpu_configuration`, `deviceName` plus `request` |
| Apply explicit deltas | `/api/devices/{deviceName}/security/configuration/apply`, body is reconfiguration request | `apply_cpu_configuration`, `deviceName` plus `request` |

Use live schemas for exact field names and supported values. The compatibility `add_device` path remains available for generic hardware;
it is not the prepared CPU security workflow and must not be used to bypass its questions or imply security success.
