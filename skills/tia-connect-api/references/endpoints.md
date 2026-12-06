# Exact REST endpoint index

Generated from the 634-endpoint production source manifest and the closed broker route-authority catalog.

Identifiers are ordinal and case-sensitive. Routing ownership uses ordinal case-insensitive HTTP route-literal comparison with exact segment boundaries, matching production. Live Swagger and the installed build remain authoritative for runtime availability.

## ApiContract

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/contract` | Broker | Swagger | read-only | `none` | none |
| `GET /api/contract/files/{fileName}` | Broker | Swagger | read-only | `none` | string fileName |

## Artifact

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/artifacts/{artifactId}` | Project | Swagger | dangerous | `hasRemoteArtifacts` | string artifactId |
| `GET /api/artifacts` | Project | Swagger | read-only | `hasRemoteArtifacts` | [FromUri] string jobId = null |
| `GET /api/artifacts/{artifactId}` | Project | Swagger | read-only | `hasRemoteArtifacts` | string artifactId |
| `GET /api/artifacts/{artifactId}/metadata` | Project | Swagger | read-only | `hasRemoteArtifacts` | string artifactId |
| `POST /api/artifacts/cleanup-expired` | Project | Swagger | dangerous | `hasRemoteArtifacts` | none |
| `POST /api/artifacts/project-archive` | Project | Swagger | project-mutation | `hasRemoteArtifacts` | [FromBody] ArchiveProjectArtifactRequest request |

## Assets

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/assets/protocoles/{name}` | Broker | Swagger | read-only | `none` | string name |

## Assistant

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/assistant/history` | Project | Swagger | dangerous | `hasAi` | [FromUri] string projectKey = null |
| `GET /api/assistant/history` | Broker | Swagger | read-only | `hasAi` | [FromUri] string projectKey = null, [FromUri] string projectPath = null |
| `POST /api/assistant/chat` | Project | Swagger | project-mutation | `hasAi` | [FromBody] ChatRequest request |
| `POST /api/assistant/models` | Project | Swagger | project-mutation | `hasAi` | [FromBody] AssistantSettings settings |
| `POST /api/assistant/stop` | Project | Swagger | dangerous | `hasAi` | none |
| `POST /api/assistant/workplan-proposals/accept` | Project | Swagger | project-mutation | `hasAi` | [FromBody] AcceptWorkplanProposalRequest request |
| `POST /api/assistant/workplan-proposals/proposal-only/multirun` | Project | Swagger | project-mutation | `hasAi` | [FromBody] WorkplanProposalHarnessRequest request |
| `POST /api/assistant/workplan-proposals/proposal-only/multirun/export` | Project | Swagger | project-mutation | `hasAi` | [FromBody] WorkplanProposalHarnessRequest request |
| `POST /api/assistant/workplans/strict-pass-only/run` | Project | Swagger | project-mutation | `hasAi` | [FromBody] WorkplanStrictHeadlessRunnerRequest request |

## AssistantDebug

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/developer/assistant/logs` | Project | Swagger | read-only | `hasAi` | none |

## Audit

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/audit` | Project | Swagger | read-only | `none` | none |

## Block

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/blocks/folders` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] DeleteBlockFolderRequest request, [FromUri] string softwareUnit = null |
| `DELETE /api/devices/{deviceName}/blocks/{blockName}` | Project | Swagger | dangerous | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `DELETE /api/devices/{deviceName}/blocks/{blockName}/interface/members/{memberName}` | Project | Swagger | dangerous | `none` | string deviceName, string blockName, string memberName, [FromBody] RemoveInterfaceMemberRequest request, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/blocks` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/blocks/async` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/blocks/flat/page` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null, [FromUri] string path = null, [FromUri] int depth = -1, [FromUri] string type = null, [FromUri] string namePrefix = null, [FromUri] int offset = 0, [FromUri] int limit = ListPager.DefaultLimit, [FromUri] string detail = BlockListPager.SummaryDetail |
| `GET /api/devices/{deviceName}/blocks/page` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null, [FromUri] string type = null, [FromUri] string namePrefix = null, [FromUri] string folder = null, [FromUri] int offset = 0, [FromUri] int limit = BlockListPager.DefaultLimit, [FromUri] string detail = BlockListPager.SummaryDetail |
| `GET /api/devices/{deviceName}/blocks/tree` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null, [FromUri] bool flat = false, [FromUri] string path = null, [FromUri] int depth = -1 |
| `GET /api/devices/{deviceName}/blocks/tree/page` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null, [FromUri] int limit = ListPager.DefaultLimit |
| `GET /api/devices/{deviceName}/blocks/{blockName}/content` | Project | Swagger | read-only | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/blocks/{blockName}/export-xml` | Project | Swagger | read-only | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/blocks/{blockName}/protection` | Project | Swagger | read-only | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/blocks/{blockName}/source` | Project | Swagger | read-only | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody]CreateBlockRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/actions/export` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody]ExportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/actions/export-sync` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ExportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/actions/import` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody]ImportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/actions/import-sync` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ImportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/actions/protect-batch` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] BatchBlockProtectionRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/actions/rename` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] RenameBlockRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/actions/rename-async` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] RenameBlockRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/folders` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateBlockFolderRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/compile` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/create-snapshot` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/export-prodiag` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromBody] ProDIAGExportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/export-source` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromUri] string targetPath, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/load-snapshot` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/load-start-values` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/protect` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromBody] BlockProtectionRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/actions/unprotect` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromBody] BlockProtectionRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/interface/members` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromBody] AddInterfaceMemberRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/blocks/{blockName}/networks` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromBody]AddNetworksRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/blocks/{blockName}/content` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromBody]UpdateBlockContentRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/blocks/{blockName}/force-write` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, [FromBody] ForceWriteRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/blocks/{blockName}/interface/members/{memberName}` | Project | Swagger | project-mutation | `none` | string deviceName, string blockName, string memberName, [FromBody] UpdateInterfaceMemberRequest request, [FromUri] string softwareUnit = null |

## BlockGeneration

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/blockgeneration/templates` | Project | Swagger | read-only | `hasApi` | none |
| `POST /api/blockgeneration/bulk-import` | Project | Swagger | project-mutation | `hasApi` | [FromBody] BulkImportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/blockgeneration/generate-and-import` | Project | Swagger | project-mutation | `hasApi` | [FromBody] BlockGenerationRequest request, [FromUri] string softwareUnit = null |
| `POST /api/blockgeneration/generate-from-design` | Project | Swagger | project-mutation | `hasApi` | [FromBody] SclDesignRequest request, [FromUri] string softwareUnit = null |
| `POST /api/blockgeneration/generate-graph` | Project | Swagger | project-mutation | `hasApi` | [FromBody] GraphSequenceRequest request, [FromUri] string softwareUnit = null |
| `POST /api/blockgeneration/generate-graph-only` | Project | Swagger | project-mutation | `hasApi` | [FromBody] GraphSequenceRequest request, [FromUri] string softwareUnit = null |
| `POST /api/blockgeneration/generate-only` | Project | Swagger | project-mutation | `hasApi` | [FromBody] BlockGenerationRequest request, [FromUri] string softwareUnit = null |
| `POST /api/blockgeneration/import-only` | Project | Swagger | project-mutation | `hasApi` | [FromBody] BlockImportRequest request, [FromUri] string softwareUnit = null |

## BugTraceDiagnostics

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `POST /api/diagnostics/bugtrace/auto-report-test` | Unclassified | Swagger | project-mutation | `none` | none |

## CatalogImage

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/catalog/images/{orderNumber}` | Unclassified | Swagger | read-only | `none` | string orderNumber |

## Codesys

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/codesys/catalog` | Project | Swagger | read-only | `hasCodesys` | none |
| `GET /api/codesys/devices` | Project | Swagger | read-only | `hasCodesys` | none |
| `GET /api/codesys/devices/{deviceName}/blocks` | Project | Swagger | read-only | `hasCodesys` | string deviceName |
| `GET /api/codesys/devices/{deviceName}/gvl/{gvlName}/code` | Project | Swagger | read-only | `hasCodesys` | string deviceName, string gvlName |
| `GET /api/codesys/devices/{deviceName}/gvls` | Project | Swagger | read-only | `hasCodesys` | string deviceName |
| `GET /api/codesys/devices/{deviceName}/overview` | Project | Swagger | read-only | `hasCodesys` | string deviceName |
| `GET /api/codesys/devices/{deviceName}/pou/{pouName}/code` | Project | Swagger | read-only | `hasCodesys` | string deviceName, string pouName |
| `GET /api/codesys/devices/{deviceName}/pou/{pouName}/export` | Project | Swagger | read-only | `hasCodesys` | string deviceName, string pouName |
| `GET /api/codesys/diagnostics` | Project | Swagger | read-only | `hasCodesys` | none |
| `GET /api/codesys/introspect` | Project | Swagger | read-only | `hasCodesys` | string projectPath = null |
| `GET /api/codesys/project` | Project | Swagger | read-only | `hasCodesys` | none |
| `GET /api/codesys/version` | Project | Swagger | read-only | `hasCodesys` | none |
| `POST /api/codesys/devices/add` | Project | Swagger | project-mutation | `hasCodesys` | [FromBody] CodesysAddDeviceRequest request |
| `POST /api/codesys/devices/{deviceName}/build` | Project | Swagger | project-mutation | `hasCodesys` | string deviceName |
| `POST /api/codesys/devices/{deviceName}/lad/create` | Project | Swagger | project-mutation | `hasCodesys` | string deviceName, [FromBody] CodesysLadPouRequest request |
| `POST /api/codesys/devices/{deviceName}/pou/create` | Project | Swagger | project-mutation | `hasCodesys` | string deviceName, [FromBody] CodesysCreatePouRequest request |
| `POST /api/codesys/project/close` | Project | Swagger | dangerous | `hasCodesys` | none |
| `POST /api/codesys/project/create` | Project | Swagger | project-mutation | `hasCodesys` | [FromBody] CodesysProjectRequest request |
| `POST /api/codesys/project/open` | Project | Swagger | project-mutation | `hasCodesys` | [FromBody] CodesysProjectRequest request |
| `POST /api/codesys/project/save` | Project | Swagger | project-mutation | `hasCodesys` | none |
| `PUT /api/codesys/devices/{deviceName}/pou/{pouName}/code` | Project | Swagger | project-mutation | `hasCodesys` | string deviceName, string pouName, [FromBody] CodesysSetPouCodeRequest request |
| `PUT /api/codesys/devices/{deviceName}/pou/{pouName}/lad` | Project | Swagger | project-mutation | `hasCodesys` | string deviceName, string pouName, [FromBody] CodesysLadPouRequest request |

## Command

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/command/info/{*route}` | Project | Swagger | read-only | `none` | string route |
| `GET /api/command/list` | Project | Swagger | read-only | `none` | none |

## CommunicationSettings

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/communication-settings/access-points/{name}` | Unclassified | Swagger | dangerous | `none` | string name |
| `GET /api/communication-settings/access-points` | Unclassified | Swagger | read-only | `none` | none |
| `GET /api/communication-settings/access-points/{name}` | Unclassified | Swagger | read-only | `none` | string name |
| `GET /api/communication-settings/diagnostic` | Unclassified | Swagger | read-only | `none` | none |
| `GET /api/communication-settings/parameter-sets` | Unclassified | Swagger | read-only | `none` | [FromUri] string category = null |
| `POST /api/communication-settings/access-points` | Unclassified | Swagger | project-mutation | `none` | [FromBody] CreateAccessPointRequest request |
| `PUT /api/communication-settings/access-points/{name}/mapping` | Unclassified | Swagger | project-mutation | `none` | string name, [FromBody] SetMappingRequest request |

## CpuServices

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/cpu-services/opcua/users/{username}` | Project | Swagger | dangerous | `none` | string deviceName, string username |
| `DELETE /api/devices/{deviceName}/cpu-services/webserver/users/{username}` | Project | Swagger | dangerous | `none` | string deviceName, string username |
| `GET /api/devices/{deviceName}/cpu-services/diagnostics` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/cpu-services/opcua` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/cpu-services/webserver` | Project | Swagger | read-only | `none` | string deviceName |
| `POST /api/devices/{deviceName}/cpu-services/opcua/users` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CpuServiceUserRequest request |
| `POST /api/devices/{deviceName}/cpu-services/webserver/users` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CpuServiceUserRequest request |

## CustomDocs

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/custom-docs/{documentId}` | Unclassified | Swagger | dangerous | `hasCustomDocs` | Guid documentId |
| `GET /api/custom-docs` | Unclassified | Swagger | read-only | `hasCustomDocs` | none |
| `GET /api/custom-docs/directory` | Unclassified | Swagger | read-only | `hasCustomDocs` | none |
| `GET /api/custom-docs/search` | Unclassified | Swagger | read-only | `hasCustomDocs` | [FromUri, Required] string q = null, [FromUri] int maxResults = 10 |
| `GET /api/custom-docs/stats` | Unclassified | Swagger | read-only | `hasCustomDocs` | none |
| `GET /api/custom-docs/{documentId}/chunks/{chunkIndex}` | Unclassified | Swagger | read-only | `hasCustomDocs` | Guid documentId, int chunkIndex |
| `GET /api/custom-docs/{documentId}/full-text` | Unclassified | Swagger | read-only | `hasCustomDocs` | Guid documentId |
| `POST /api/custom-docs/add` | Unclassified | Swagger | local-mutation | `hasCustomDocs` | [FromBody] AddDocumentRequest request |
| `POST /api/custom-docs/reindex-all` | Unclassified | Swagger | local-mutation | `hasCustomDocs` | none |
| `POST /api/custom-docs/{documentId}/reindex` | Unclassified | Swagger | local-mutation | `hasCustomDocs` | Guid documentId |

## DesignSpec

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/design-spec/model` | Project | Swagger | dangerous | `hasApi` | none |
| `GET /api/design-spec/model` | Project | Swagger | read-only | `hasApi` | none |
| `POST /api/design-spec/generate` | Project | Swagger | project-mutation | `hasApi` | [FromBody] GenerateSclRequest request |
| `POST /api/design-spec/generate-and-import` | Project | Swagger | project-mutation | `hasApi` | [FromBody] GenerateSclRequest request |
| `POST /api/design-spec/load` | Project | Swagger | project-mutation | `hasApi` | [FromBody] LoadFdsRequest request |
| `POST /api/design-spec/load-separate` | Project | Swagger | project-mutation | `hasApi` | [FromBody] LoadFdsSeparateRequest request |

## Device

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}` | Project | Swagger | dangerous | `none` | string deviceName |
| `GET /api/catalog/cache/status` | Project | Swagger | read-only | `none` | none |
| `GET /api/devices/compatible-slots` | Project | Swagger | read-only | `none` | [FromUri]string parentDeviceName, [FromUri]string orderNumber, [FromUri]string version = null, CancellationToken cancellationToken = default(CancellationToken) |
| `GET /api/devices/{deviceName}/cpu/attribute-dump` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/cpu/parameters` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string scope = null, [FromUri] string section = null, [FromUri] bool writableOnly = false, [FromUri] string cursor = null, [FromUri] int? limit = null |
| `GET /api/devices/{deviceName}/cpu/properties` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] bool includeAllAttributes = false |
| `GET /api/devices/{deviceName}/hardware-details` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/projects/devices` | Project | Swagger | read-only | `none` | none |
| `GET /api/projects/devices/async` | Project | Swagger | read-only | `none` | none |
| `GET /api/projects/devices/parking-lot` | Project | Swagger | read-only | `none` | none |
| `POST /api/catalog/actions/find` | Project | Swagger | project-mutation | `none` | [FromBody]FindDeviceRequest request |
| `POST /api/catalog/actions/find-sync` | Project | Swagger | project-mutation | `none` | [FromBody]FindDeviceRequest request |
| `POST /api/catalog/actions/search` | Project | Swagger | project-mutation | `none` | [FromBody]SearchCatalogRequest request |
| `POST /api/catalog/actions/search-sync` | Project | Swagger | project-mutation | `none` | [FromBody]SearchCatalogRequest request |
| `POST /api/catalog/cache/build` | Project | Swagger | project-mutation | `none` | none |
| `POST /api/catalog/cache/load` | Project | Swagger | project-mutation | `none` | none |
| `POST /api/cpu-configuration/create` | Project | Swagger | project-mutation | `none` | [FromBody] CpuCreationWorkflowRequest request |
| `POST /api/cpu-configuration/prepare` | Project | Swagger | project-mutation | `none` | [FromBody] CpuCreationWorkflowRequest request |
| `POST /api/devices/actions/rename` | Project | Swagger | project-mutation | `none` | [FromBody] RenameDeviceRequest request |
| `POST /api/devices/actions/rename-async` | Project | Swagger | project-mutation | `none` | [FromBody] RenameDeviceRequest request |
| `POST /api/devices/hardware/analog-input-channel` | Project | Swagger | project-mutation | `none` | [FromBody] ConfigureAnalogInputChannelRequest request |
| `POST /api/devices/hardware/io-start-address` | Project | Swagger | project-mutation | `none` | [FromBody] ConfigureIoStartAddressRequest request |
| `POST /api/devices/plug-module` | Project | Swagger | project-mutation | `none` | [FromBody] PlugModuleRequest request |
| `POST /api/devices/{deviceName}/actions/compile` | Project | Swagger | project-mutation | `none` | string deviceName, [FromUri] string scope = "device", [FromUri] string detail = CompilationResultSummarizer.FullDetail |
| `POST /api/devices/{deviceName}/actions/compile-sync` | Project | Swagger | project-mutation | `none` | string deviceName, [FromUri] string filter = "all", [FromUri] string scope = "device", [FromUri] string detail = CompilationResultSummarizer.FullDetail |
| `POST /api/devices/{deviceName}/actions/configure-network` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] NetworkConfigurationRequest request |
| `POST /api/devices/{deviceName}/actions/configure-network-sync` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] NetworkConfigurationRequest request |
| `POST /api/devices/{deviceName}/actions/delete-async` | Project | Swagger | dangerous | `none` | string deviceName |
| `POST /api/devices/{deviceName}/actions/export-hardware` | Project | Swagger | project-mutation | `none` | string deviceName |
| `POST /api/devices/{deviceName}/actions/export-hardware-async` | Project | Swagger | project-mutation | `none` | string deviceName |
| `POST /api/devices/{deviceName}/change-cpu-type` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ChangeCpuTypeRequest request |
| `POST /api/devices/{deviceName}/cpu/properties` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CpuPropertiesConfig config |
| `POST /api/network/configure` | Project | Swagger | project-mutation | `none` | [FromBody] NetworkConfigurationRequest request |
| `POST /api/projects/devices/actions/add` | Project | Swagger | project-mutation | `none` | [FromBody]AddDeviceRequest request |
| `POST /api/projects/devices/actions/add-sync` | Project | Swagger | project-mutation | `none` | [FromBody]AddDeviceRequest request |
| `POST /api/projects/devices/actions/import-hardware` | Project | Swagger | project-mutation | `none` | [FromBody] ImportHardwareRequest request |
| `POST /api/projects/devices/actions/import-hardware-sync` | Project | Swagger | project-mutation | `none` | [FromBody] ImportHardwareRequest request |
| `POST /api/projects/devices/parking-lot/actions/clear` | Project | Swagger | project-mutation | `none` | none |

## Diagnostic

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/diagnostic/cpu-services/{deviceName}` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/diagnostic/enum-values/{typeName}` | Project | Swagger | read-only | `none` | string typeName |
| `GET /api/diagnostic/namespaces` | Project | Swagger | read-only | `none` | none |
| `GET /api/diagnostic/online-download-types` | Project | Swagger | read-only | `none` | none |
| `GET /api/diagnostic/plc-services/{deviceName}` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/diagnostic/providers` | Project | Swagger | read-only | `none` | none |
| `GET /api/diagnostic/search` | Project | Swagger | read-only | `none` | string typeName |
| `GET /api/diagnostic/telemetry/context-fields` | Project | Swagger | read-only | `none` | none |
| `GET /api/diagnostic/telemetry/context-fields/markdown` | Project | Swagger | read-only | `none` | none |
| `GET /api/diagnostic/telemetry/events` | Project | Swagger | read-only | `none` | none |
| `GET /api/diagnostic/telemetry/events/markdown` | Project | Swagger | read-only | `none` | none |
| `GET /api/diagnostic/types` | Project | Swagger | read-only | `none` | [FromUri, Required] string filter = null |

## Docs

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/docs` | Broker | Swagger | read-only | `none` | none |
| `GET /api/docs/search` | Broker | Swagger | read-only | `none` | [FromUri, Required] string q = null |
| `GET /api/docs/sections` | Broker | Swagger | read-only | `none` | none |
| `GET /api/docs/sections/{sectionName}` | Broker | Swagger | read-only | `none` | string sectionName |

## ExternalSource

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/external-sources/folders` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] DeleteExternalSourceFolderRequest request, [FromUri] string softwareUnit = null |
| `DELETE /api/devices/{deviceName}/external-sources/{sourceName}` | Project | Swagger | dangerous | `none` | string deviceName, string sourceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/external-sources` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/external-sources/folders` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateExternalSourceFolderRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/external-sources/from-file` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateExternalSourceFromFileRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/external-sources/from-text` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateExternalSourceFromTextRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/external-sources/import-and-generate` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ImportAndGenerateRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/external-sources/import-and-generate-from-file` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ImportAndGenerateFromFileRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/external-sources/{sourceName}/generate` | Project | Swagger | project-mutation | `none` | string deviceName, string sourceName, [FromUri] string softwareUnit = null |

## FatSat

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `POST /api/fatsat/generate` | Project | Swagger | project-mutation | `hasReports` | [FromBody] FatSatReportRequest request |
| `POST /api/fatsat/generate-sync` | Project | Swagger | project-mutation | `hasReports` | [FromBody] FatSatReportRequest request |
| `POST /api/fatsat/support-evidence` | Project | Swagger | project-mutation | `hasReports` | [FromBody] FatSatReportRequest request |
| `POST /api/fatsat/support-evidence-sync` | Project | Swagger | project-mutation | `hasReports` | [FromBody] FatSatReportRequest request |

## Health

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/health` | Broker | Swagger | read-only | `none` | none |
| `GET /api/health/diagnostics` | Broker | Swagger | read-only | `none` | none |
| `GET /api/health/ping` | Broker | Swagger | read-only | `none` | none |
| `GET /api/health/recovery` | Broker | Hidden | read-only | `none` | none |
| `GET /api/health/resources` | Broker | Swagger | read-only | `none` | none |
| `GET /api/health/self-test` | Broker | Hidden | read-only | `none` | none |
| `GET /api/health/stable` | Broker | Swagger | read-only | `none` | none |
| `GET /api/health/versions` | Broker | Swagger | read-only | `none` | none |
| `POST /api/health/shutdown` | Broker | Swagger | dangerous | `none` | none |

## History

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/history/snapshots/{snapshotId}` | Project | Swagger | dangerous | `none` | string snapshotId |
| `GET /api/history/blocks/{deviceName}/{blockName}` | Project | Swagger | read-only | `none` | string deviceName, string blockName |
| `GET /api/history/items/{itemType}/{deviceName}/{itemName}` | Project | Swagger | read-only | `none` | string itemType, string deviceName, string itemName |
| `GET /api/history/snapshots/{snapshotId}` | Project | Swagger | read-only | `none` | string snapshotId |
| `GET /api/history/snapshots/{snapshotId}/content` | Project | Swagger | read-only | `none` | string snapshotId |
| `GET /api/history/stats` | Project | Swagger | read-only | `none` | none |
| `GET /api/history/tags/{deviceName}/{tableName}` | Project | Swagger | read-only | `none` | string deviceName, string tableName |
| `POST /api/history/actions/cleanup` | Project | Swagger | dangerous | `none` | none |
| `POST /api/history/blocks/{deviceName}/{blockName}/actions/snapshot` | Project | Swagger | local-mutation | `none` | string deviceName, string blockName |
| `POST /api/history/items/{itemType}/{deviceName}/{itemName}/actions/snapshot` | Project | Swagger | local-mutation | `none` | string itemType, string deviceName, string itemName, [FromUri] string softwareUnit = null |
| `POST /api/history/snapshots/{snapshotId}/actions/restore-sync` | Project | Swagger | local-mutation | `none` | string snapshotId |
| `POST /api/history/tags/actions/create` | Project | Swagger | local-mutation | `none` | [FromBody] ExactHistoryTagTargetRequest request |
| `POST /api/history/tags/actions/list` | Project | Swagger | local-mutation | `none` | [FromBody] ExactHistoryTagTargetRequest request |
| `POST /api/history/tags/actions/restore` | Project | Swagger | local-mutation | `none` | [FromBody] ExactHistoryRestoreRequest request |
| `POST /api/history/tags/{deviceName}/{tableName}/actions/snapshot` | Project | Swagger | local-mutation | `none` | string deviceName, string tableName |

## Hmi

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/devices/{deviceName}/hmi/graphic-lists` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/library-types/{typeName}` | Project | Swagger | read-only | `none` | string typeName |
| `GET /api/devices/{deviceName}/hmi/project-graphics` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/screens/tree` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/screens/{screenName}/details` | Project | Swagger | read-only | `none` | string deviceName, string screenName |
| `GET /api/devices/{deviceName}/hmi/screens/{screenName}/unified-symbols/{itemName}` | Project | Swagger | read-only | `none` | string deviceName, string screenName, string itemName |
| `GET /api/devices/{deviceName}/hmi/scripts/tree` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/scripts/{scriptName}/content` | Project | Swagger | read-only | `none` | string deviceName, string scriptName |
| `GET /api/devices/{deviceName}/hmi/tags/tables` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/tags/tables/{tableName}/tags/page` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string dataType = null, [FromUri] string namePrefix = null, [FromUri] int offset = 0, [FromUri] int limit = TiaPortalApi.Core.Mapping.ListPager.DefaultLimit, [FromUri] string detail = TiaPortalApi.Core.Mapping.BlockListPager.SummaryDetail |
| `GET /api/devices/{deviceName}/hmi/tags/tree` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/text-lists` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/text-lists/{listName}/xml` | Project | Swagger | read-only | `none` | string deviceName, string listName |
| `GET /api/devices/{deviceName}/hmi/unified/graphics` | Project | Swagger | read-only | `none` | string deviceName, string query = null, int offset = 0, int limit = 20 |
| `GET /api/devices/{deviceName}/hmi/unified/summary` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/hmi/unified/symbols` | Project | Swagger | read-only | `none` | string deviceName, string query = null, string group = null, int offset = 0, int limit = 20 |
| `GET /api/devices/{deviceName}/hmi/unified/tags/tree` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/hmi/library-types/detailed` | Project | Swagger | read-only | `none` | none |
| `GET /api/hmi/{deviceName}/runtime-settings` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] bool includeAllAttributes = false |
| `POST /api/devices/{deviceName}/hmi/screens/{screenName}/items` | Project | Swagger | project-mutation | `none` | string deviceName, string screenName, [FromBody] TiaPortalApi.Core.DTOs.ScreenItemDefinition request |
| `POST /api/devices/{deviceName}/hmi/screens/{screenName}/unified-symbols/{itemName}` | Project | Swagger | project-mutation | `none` | string deviceName, string screenName, string itemName, [FromBody] HmiModule.UnifiedSymbolRequest request |
| `POST /api/devices/{deviceName}/hmi/screens/{screenName}/unified-symbols/{itemName}/identify` | Project | Swagger | local-mutation | `none` | string deviceName, string screenName, string itemName, [FromBody] JObject request |
| `POST /api/devices/{deviceName}/hmi/unified/components/import` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] JObject request |
| `POST /api/devices/{deviceName}/hmi/unified/components/replace` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] JObject request |
| `POST /api/devices/{deviceName}/hmi/unified/graphics/import` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] JObject request |
| `POST /api/hmi/{deviceName}/runtime-settings` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] HmiRuntimeSettingsRequest request |
| `PUT /api/devices/{deviceName}/hmi/screens/{screenName}/components/{itemName}/parameters/{parameter}/binding` | Project | Swagger | project-mutation | `none` | string deviceName, string screenName, string itemName, string parameter, [FromBody] JObject request |
| `PUT /api/devices/{deviceName}/hmi/screens/{screenName}/components/{itemName}/parameters/{parameter}/dynamization` | Project | Swagger | project-mutation | `none` | string deviceName, string screenName, string itemName, string parameter, [FromBody] JObject request |
| `PUT /api/devices/{deviceName}/hmi/screens/{screenName}/components/{kind}/{itemName}` | Project | Swagger | project-mutation | `none` | string deviceName, string screenName, string kind, string itemName, [FromBody] HmiModule.UnifiedSymbolRequest request |
| `PUT /api/devices/{deviceName}/hmi/screens/{screenName}/items/{itemName}/events/{eventType}` | Project | Swagger | project-mutation | `none` | string deviceName, string screenName, string itemName, string eventType, [FromBody] JObject request |
| `PUT /api/devices/{deviceName}/hmi/screens/{screenName}/unified-symbols/{itemName}` | Project | Swagger | project-mutation | `none` | string deviceName, string screenName, string itemName, [FromBody] HmiModule.UnifiedSymbolRequest request |

## Instance

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/instances` | Broker | Swagger | read-only | `none` | none |

## InstanceActions

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/instance/diagnostics` | Project | Swagger | read-only | `none` | none |
| `GET /api/instance/status` | Project | Swagger | read-only | `none` | none |
| `GET /api/instance/tia-processes` | Project | Swagger | read-only | `none` | none |
| `GET /api/instance/version` | Project | Swagger | read-only | `none` | none |
| `POST /api/instance/actions/attach` | Project | Swagger | project-mutation | `none` | [FromBody] AttachToInstanceRequest request |
| `POST /api/instance/actions/detach` | Project | Swagger | project-mutation | `none` | none |
| `POST /api/instance/actions/launch` | Project | Swagger | interactive | `none` | none |
| `POST /api/instance/actions/restart-unresponsive` | Project | Swagger | dangerous | `none` | [FromBody] RestartUnresponsiveRequest request |
| `POST /api/instance/actions/shutdown` | Project | Swagger | dangerous | `none` | none |

## Job

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/jobs/{jobId}` | Project | Swagger | read-only | `none` | string jobId |
| `POST /api/jobs/execute-sync` | Project | Swagger | project-mutation | `none` | [FromBody] ExecuteSyncRequest request |
| `POST /api/jobs/{jobId}/cancel` | Project | Swagger | project-mutation | `none` | string jobId |

## Library

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/libraries/global/master-copies` | Project | Swagger | dangerous | `none` | [FromUri] string libraryPath, [FromUri] string mcPath |
| `DELETE /api/libraries/global/types/{typeName}` | Project | Swagger | dangerous | `none` | [FromUri] string libraryPath, string typeName |
| `DELETE /api/project/library/master-copies/{*mcPath}` | Project | Swagger | dangerous | `none` | string mcPath |
| `DELETE /api/project/library/types/{typeName}` | Project | Swagger | dangerous | `none` | string typeName |
| `GET /api/devices/{deviceName}/blocks/{blockName}/cross-references` | Project | Swagger | read-only | `none` | string deviceName, string blockName, string softwareUnit = null |
| `GET /api/libraries/global` | Project | Swagger | read-only | `none` | none |
| `GET /api/libraries/global/master-copies` | Project | Swagger | read-only | `none` | [FromUri, Required] string libraryPath = null |
| `GET /api/libraries/global/tree` | Project | Swagger | read-only | `none` | [FromUri, Required] string libraryPath = null |
| `GET /api/libraries/global/types` | Project | Swagger | read-only | `none` | [FromUri, Required] string libraryPath = null |
| `GET /api/project/library` | Project | Swagger | read-only | `none` | none |
| `GET /api/project/library/master-copies` | Project | Swagger | read-only | `none` | none |
| `GET /api/project/library/tree` | Project | Swagger | read-only | `none` | none |
| `GET /api/project/library/types` | Project | Swagger | read-only | `none` | none |
| `POST /api/libraries/global` | Project | Swagger | project-mutation | `none` | [FromBody] CreateGlobalLibraryRequest request |
| `POST /api/libraries/global/actions/archive` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, [FromBody] ArchiveLibraryRequest request |
| `POST /api/libraries/global/actions/archive/async` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, [FromBody] ArchiveLibraryRequest request |
| `POST /api/libraries/global/actions/close` | Project | Swagger | dangerous | `none` | [FromBody] OpenGlobalLibraryRequest request |
| `POST /api/libraries/global/actions/open` | Project | Swagger | project-mutation | `none` | [FromBody] OpenGlobalLibraryRequest request |
| `POST /api/libraries/global/actions/save` | Project | Swagger | project-mutation | `none` | [FromBody] OpenGlobalLibraryRequest request |
| `POST /api/libraries/global/master-copies` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, [FromBody] CreateMasterCopyRequest request |
| `POST /api/libraries/global/master-copies/actions/instantiate` | Project | Swagger | project-mutation | `none` | [FromBody] CreateFromMasterCopyRequest request |
| `POST /api/libraries/global/master-copies/folders` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, [FromBody] CreateLibraryFolderRequest request |
| `POST /api/libraries/global/types/actions/compare` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, [FromBody] CompareLibraryTypeVersionsRequest request |
| `POST /api/libraries/global/types/actions/instantiate` | Project | Swagger | project-mutation | `none` | [FromBody] CreateFromLibraryTypeRequest request |
| `POST /api/libraries/global/types/versions` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, [FromBody] CreateLibraryTypeVersionRequest request |
| `POST /api/libraries/global/types/versions/async` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, [FromBody] CreateLibraryTypeVersionRequest request |
| `POST /api/libraries/global/types/{typeName}/actions/set-default` | Project | Swagger | project-mutation | `none` | [FromUri] string libraryPath, string typeName, [FromBody] SetDefaultVersionRequest request |
| `POST /api/project/library/master-copies` | Project | Swagger | project-mutation | `none` | [FromBody] CreateMasterCopyRequest request |
| `POST /api/project/library/master-copies/actions/instantiate` | Project | Swagger | project-mutation | `none` | [FromBody] CreateFromMasterCopyRequest request |
| `POST /api/project/library/master-copies/folders` | Project | Swagger | project-mutation | `none` | [FromBody] CreateLibraryFolderRequest request |
| `POST /api/project/library/types/actions/compare` | Project | Swagger | project-mutation | `none` | [FromBody] CompareLibraryTypeVersionsRequest request |
| `POST /api/project/library/types/actions/instantiate` | Project | Swagger | project-mutation | `none` | [FromBody] CreateFromLibraryTypeRequest request |
| `POST /api/project/library/types/versions` | Project | Swagger | project-mutation | `none` | [FromBody] CreateLibraryTypeVersionRequest request |
| `POST /api/project/library/types/versions/async` | Project | Swagger | project-mutation | `none` | [FromBody] CreateLibraryTypeVersionRequest request |
| `POST /api/project/library/types/{typeName}/actions/copy-to-global` | Project | Swagger | project-mutation | `none` | string typeName, [FromBody] CopyLibraryTypeRequest request |
| `POST /api/project/library/types/{typeName}/actions/release-version` | Project | Swagger | project-mutation | `none` | string typeName, [FromBody] ReleaseLibraryTypeVersionRequest request |
| `POST /api/project/library/types/{typeName}/actions/set-default` | Project | Swagger | project-mutation | `none` | string typeName, [FromBody] SetDefaultVersionRequest request |
| `POST /api/project/library/types/{typeName}/actions/update-project` | Project | Swagger | project-mutation | `none` | string typeName, [FromBody] UpdateProjectFromLibraryTypeRequest request |

## License

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/license` | Broker | Hidden | dangerous | `none` | none |
| `GET /api/license` | Broker | Hidden | auth-sensitive | `none` | none |
| `GET /api/license/clone-guard` | Broker | Hidden | auth-sensitive | `none` | none |
| `GET /api/license/features` | Broker | Hidden | auth-sensitive | `none` | none |
| `GET /api/license/hardware-id` | Broker | Hidden | auth-sensitive | `none` | none |
| `POST /api/license/activate` | Broker | Hidden | auth-sensitive | `none` | [FromBody] ActivateLicenseRequest request |
| `POST /api/license/clone-guard/reactivate` | Broker | Hidden | auth-sensitive | `none` | none |
| `POST /api/license/deactivate` | Broker | Hidden | auth-sensitive | `none` | none |
| `POST /api/license/refresh` | Broker | Hidden | auth-sensitive | `none` | none |

## Mcp

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /mcp` | Unclassified | Swagger | dangerous | `hasMcp` | none |
| `GET /mcp` | Unclassified | Swagger | auth-sensitive | `hasMcp` | none |
| `GET /mcp/config` | Unclassified | Swagger | auth-sensitive | `hasMcp` | none |
| `GET /mcp/info` | Unclassified | Swagger | auth-sensitive | `hasMcp` | none |
| `GET /mcp/instance` | Unclassified | Swagger | auth-sensitive | `hasMcp` | none |
| `GET /mcp/sessions` | Unclassified | Swagger | auth-sensitive | `hasMcp` | none |
| `GET /mcp/sessions/{sessionId}` | Unclassified | Swagger | auth-sensitive | `hasMcp` | string sessionId |
| `GET /mcp/sse` | Unclassified | Swagger | streaming-sse | `hasMcp` | none |
| `POST /mcp` | Unclassified | Swagger | auth-sensitive | `hasMcp` | [FromBody] JsonRpcRequest request |
| `POST /mcp/messages` | Unclassified | Swagger | auth-sensitive | `hasMcp` | [FromUri] string sessionId, [FromUri] string sessionToken, [FromBody] JsonRpcRequest request |
| `POST /mcp/sessions/cleanup` | Unclassified | Swagger | dangerous | `hasMcp` | [FromUri] int olderThanMinutes = 30 |

## Motion

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/technological-objects/{objectName}` | Project | Swagger | dangerous | `none` | string deviceName, string objectName |
| `GET /api/devices/{deviceName}/drives` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/drives/detailed` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/drives/{driveName}/parameters` | Project | Swagger | read-only | `none` | string deviceName, string driveName |
| `GET /api/devices/{deviceName}/drives/{driveName}/parameters/{parameterName}` | Project | Swagger | read-only | `none` | string deviceName, string driveName, string parameterName |
| `GET /api/devices/{deviceName}/drives/{driveName}/telegrams` | Project | Swagger | read-only | `none` | string deviceName, string driveName |
| `GET /api/devices/{deviceName}/technological-objects` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/technological-objects/{objectName}` | Project | Swagger | read-only | `none` | string deviceName, string objectName |
| `GET /api/devices/{deviceName}/technological-objects/{objectName}/parameters/{parameterName}` | Project | Swagger | read-only | `none` | string deviceName, string objectName, string parameterName |
| `PUT /api/devices/{deviceName}/drives/{driveName}/parameters/{parameterName}` | Project | Swagger | project-mutation | `none` | string deviceName, string driveName, string parameterName, [FromBody] SetParameterRequest request |
| `PUT /api/devices/{deviceName}/technological-objects/{objectName}/parameters/{parameterName}` | Project | Swagger | project-mutation | `none` | string deviceName, string objectName, string parameterName, [FromBody] SetParameterRequest request |

## Network

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/network/subnets/{subnetName}` | Project | Swagger | dangerous | `none` | string subnetName |
| `GET /api/devices/{deviceName}/network/topology` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/network/devices` | Project | Swagger | read-only | `none` | none |
| `GET /api/network/io-systems` | Project | Swagger | read-only | `none` | none |
| `GET /api/network/subnets` | Project | Swagger | read-only | `none` | none |
| `GET /api/network/topology` | Project | Swagger | read-only | `none` | none |
| `GET /api/network/views` | Project | Swagger | read-only | `none` | none |
| `POST /api/network/subnets` | Project | Swagger | project-mutation | `none` | [FromBody] CreateSubnetRequest request |

## OAuth

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /oauth/authorize` | Unclassified | Swagger | read-only | `none` | none |
| `POST /oauth/authorize` | Unclassified | Swagger | project-mutation | `none` | none |
| `POST /oauth/register` | Unclassified | Swagger | project-mutation | `none` | [FromBody] ClientRegistrationRequest request |
| `POST /oauth/revoke` | Unclassified | Swagger | project-mutation | `none` | none |
| `POST /oauth/token` | Unclassified | Swagger | project-mutation | `none` | none |

## Online

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/online` | Project | Swagger | dangerous | `none` | string deviceName |
| `DELETE /api/devices/{deviceName}/online/auth-password` | Project | Swagger | dangerous | `none` | string deviceName |
| `GET /api/devices/{deviceName}/cpu/status` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/online-diagnostics` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/online/auth-password/status` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/online/status` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/online-access/scan` | Project | Swagger | read-only | `none` | [FromUri] string deviceName = null, [FromUri] string pcInterface = null, [FromUri] int timeoutSeconds = 10 |
| `POST /api/devices/{deviceName}/actions/compare` | Project | Swagger | project-mutation | `none` | string deviceName |
| `POST /api/devices/{deviceName}/actions/download` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] DownloadOptionsDto options |
| `POST /api/devices/{deviceName}/actions/download-sync` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] DownloadOptionsDto options |
| `POST /api/devices/{deviceName}/actions/upload` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] UploadOptionsDto options |
| `POST /api/devices/{deviceName}/actions/upload-sync` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] UploadOptionsDto options |
| `POST /api/devices/{deviceName}/cpu/actions/start` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] CpuOperatingStateRequestDto request |
| `POST /api/devices/{deviceName}/cpu/actions/stop` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] CpuOperatingStateRequestDto request |
| `POST /api/devices/{deviceName}/online` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] GoOnlineRequestDto request |
| `POST /api/devices/{deviceName}/online/auth-password` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] SetOnlineAuthPasswordRequest request |
| `POST /api/online/workflow-guide` | Project | Swagger | project-mutation | `none` | [FromBody] OnlineWorkflowGuideRequestDto request |

## OpenApi

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /openapi.json` | Unclassified | Swagger | read-only | `hasOpenApi` | none |

## OperationHistory

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/operation-history` | Project | Swagger | dangerous | `hasApi` | none |
| `GET /api/operation-history` | Project | Swagger | read-only | `hasApi` | [FromUri] int limit = 50, [FromUri] string operation = null, [FromUri] string deviceName = null |

## Pattern

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/patterns` | Project | Swagger | read-only | `hasPatterns` | [FromUri] string category = null |
| `GET /api/patterns/guide` | Project | Swagger | read-only | `hasPatterns` | none |
| `GET /api/patterns/{patternId}` | Project | Swagger | read-only | `hasPatterns` | string patternId |
| `POST /api/patterns/{patternId}/instantiate` | Project | Swagger | local-mutation | `hasPatterns` | string patternId, [FromBody] InstantiatePatternRequest request |

## Pipeline

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/pipelines/{name}` | Project | Swagger | dangerous | `hasPipelines` | string name |
| `GET /api/pipelines` | Project | Swagger | read-only | `hasPipelines` | none |
| `GET /api/pipelines/executions` | Project | Swagger | read-only | `hasPipelines` | [FromUri] string name = null, [FromUri] int limit = 20 |
| `GET /api/pipelines/executions/{id}` | Project | Swagger | read-only | `hasPipelines` | string id |
| `GET /api/pipelines/templates` | Project | Swagger | read-only | `hasPipelines` | none |
| `GET /api/pipelines/templates/{id}` | Project | Swagger | read-only | `hasPipelines` | string id |
| `GET /api/pipelines/{name}` | Project | Swagger | read-only | `hasPipelines` | string name |
| `POST /api/pipelines` | Project | Swagger | local-mutation | `hasPipelines` | [FromBody] PipelineDefinition pipeline |
| `POST /api/pipelines/run-inline` | Project | Swagger | local-mutation | `hasPipelines` | [FromBody] PipelineRunInlineRequest body |
| `POST /api/pipelines/templates/{id}/instantiate` | Project | Swagger | local-mutation | `hasPipelines` | string id, [FromBody] JObject body |
| `POST /api/pipelines/{name}/run` | Project | Swagger | local-mutation | `hasPipelines` | string name, [FromBody] PipelineRunRequest body |

## PlcAlarm

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/plc-alarms/text-lists/{textlistName}` | Project | Swagger | dangerous | `none` | string deviceName, string textlistName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/plc-alarms/text-lists` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/plc-alarms/instance-texts/export-xlsx` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ExportImportPathRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/plc-alarms/text-lists` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateAlarmTextlistRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/plc-alarms/text-lists/export-xlsx` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ExportImportPathRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/plc-alarms/text-lists/import-xlsx` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ExportImportPathRequest request, [FromUri] string softwareUnit = null |

## Project

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/projects/history` | Project | Swagger | dangerous | `none` | [FromUri] string path |
| `GET /api/projects` | Project | Swagger | read-only | `none` | none |
| `GET /api/projects/files` | Project | Swagger | read-only | `none` | none |
| `GET /api/projects/history` | Project | Swagger | read-only | `none` | none |
| `GET /api/projects/infrastructure` | Project | Swagger | read-only | `none` | none |
| `GET /api/projects/languages` | Project | Swagger | read-only | `none` | none |
| `GET /api/projects/overview` | Project | Swagger | read-only | `none` | none |
| `POST /api/projects/actions/archive` | Project | Swagger | project-mutation | `none` | [FromBody]ArchiveProjectRequest request |
| `POST /api/projects/actions/close` | Project | Swagger | dangerous | `none` | none |
| `POST /api/projects/actions/close-sync` | Project | Swagger | dangerous | `none` | none |
| `POST /api/projects/actions/create` | Project | Swagger | project-mutation | `none` | [FromBody]CreateProjectRequest request |
| `POST /api/projects/actions/create-from-archive` | Project | Swagger | project-mutation | `none` | [FromBody]CreateProjectFromArchiveRequest request |
| `POST /api/projects/actions/create-from-archive-sync` | Project | Swagger | project-mutation | `none` | [FromBody]CreateProjectFromArchiveRequest request |
| `POST /api/projects/actions/create-sync` | Project | Swagger | project-mutation | `none` | [FromBody]CreateProjectRequest request |
| `POST /api/projects/actions/export-texts` | Project | Swagger | project-mutation | `none` | [FromBody] ExportProjectTextsRequest request |
| `POST /api/projects/actions/export-texts-async` | Project | Swagger | project-mutation | `none` | [FromBody] ExportProjectTextsRequest request |
| `POST /api/projects/actions/import-texts` | Project | Swagger | project-mutation | `none` | [FromBody] ImportProjectTextsRequest request |
| `POST /api/projects/actions/index` | Project | Swagger | project-mutation | `none` | none |
| `POST /api/projects/actions/open` | Project | Swagger | project-mutation | `none` | [FromBody]OpenProjectRequest request |
| `POST /api/projects/actions/save` | Project | Swagger | project-mutation | `none` | none |
| `POST /api/projects/actions/save-sync` | Project | Swagger | project-mutation | `none` | none |
| `POST /api/projects/actions/simulation-support` | Project | Swagger | project-mutation | `none` | [FromBody] SetSimulationSupportRequest request |
| `POST /api/projects/languages` | Project | Swagger | project-mutation | `none` | [FromBody] SetProjectLanguagesRequest request |

## ProjectInstances

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `POST /api/project-instances/actions/select` | Broker | Swagger | project-mutation | `none` | [FromBody] SelectProjectInstanceRequest request |
| `POST /api/project-instances/actions/start` | Broker | Swagger | project-mutation | `none` | none |

## Prompt

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/prompts/contextual` | Broker | Swagger | read-only | `none` | [FromUri] string scenario = "mcp-local", [FromUri] string objective = null |
| `POST /api/prompts/contextual` | Broker | Swagger | local-mutation | `none` | [FromBody] ContextualPromptRequest request |
| `POST /api/prompts/usage` | Broker | Swagger | local-mutation | `none` | [FromBody] PromptUsageTelemetryRequest request |

## Report

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `POST /api/reports/deliverable` | Project | Swagger | project-mutation | `hasReports` | [FromBody] ReportRequest request |
| `POST /api/reports/generate` | Project | Swagger | project-mutation | `hasReports` | [FromBody] ReportRequest request |
| `POST /api/reports/generate-sync` | Project | Swagger | project-mutation | `hasReports` | [FromBody] ReportRequest request |

## Safety

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/safety/runtime-groups/{groupName}` | Project | Swagger | dangerous | `none` | string deviceName, string groupName |
| `GET /api/devices/{deviceName}/safety/runtime-groups` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/safety/settings` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/safety/signatures` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/safety/summary` | Project | Swagger | read-only | `none` | string deviceName |
| `POST /api/devices/{deviceName}/safety/login` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] SafetyLoginRequest request |
| `POST /api/devices/{deviceName}/safety/logoff` | Project | Swagger | project-mutation | `none` | string deviceName |
| `POST /api/devices/{deviceName}/safety/password` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] SafetyLoginRequest request |
| `POST /api/devices/{deviceName}/safety/runtime-groups` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateRuntimeGroupRequest request |

## Security

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/security/password/{accessLevel}` | Project | Swagger | dangerous | `none` | string deviceName, string accessLevel |
| `DELETE /api/security/cpu-passwords` | Broker | Swagger | dangerous | `none` | [FromUri] string projectFolder = null, [FromUri] string projectNamePrefix = null |
| `DELETE /api/security/default-cpu-master-secret` | Broker | Swagger | dangerous | `none` | none |
| `DELETE /api/security/roles/{roleName}` | Project | Swagger | dangerous | `none` | string roleName |
| `DELETE /api/security/secrets/{idOrLabel}` | Broker | Swagger | dangerous | `none` | string idOrLabel |
| `DELETE /api/security/users/{userName}` | Project | Swagger | dangerous | `none` | string userName |
| `DELETE /api/security/users/{userName}/roles/{roleName}` | Project | Swagger | dangerous | `none` | string userName, string roleName |
| `GET /api/devices/{deviceName}/security/protection-level` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/security/summary` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/security/default-cpu-master-secret` | Broker | Swagger | read-only | `none` | none |
| `GET /api/security/roles` | Project | Swagger | read-only | `none` | none |
| `GET /api/security/secrets` | Broker | Swagger | auth-sensitive | `none` | string kind = null, string projectPath = null, string deviceName = null, string ticketRef = null |
| `GET /api/security/secrets/{idOrLabel}/metadata` | Broker | Swagger | auth-sensitive | `none` | string idOrLabel |
| `GET /api/security/users` | Project | Swagger | read-only | `none` | none |
| `POST /api/devices/{deviceName}/security/configuration/apply` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CpuReconfigurationRequest request |
| `POST /api/devices/{deviceName}/security/configuration/diagnose` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CpuReconfigurationRequest request |
| `POST /api/devices/{deviceName}/security/configure` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ConfigureSecurityRequest request |
| `POST /api/devices/{deviceName}/security/display-password` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] SetDisplayPasswordRequest request |
| `POST /api/devices/{deviceName}/security/master-secret/actions` | Project | Swagger | auth-sensitive | `none` | string deviceName, [FromBody] ManageMasterSecretRequest request |
| `POST /api/devices/{deviceName}/security/password` | Project | Swagger | auth-sensitive | `none` | string deviceName, [FromBody] SetPasswordRequest request |
| `POST /api/devices/{deviceName}/security/protection-level` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] SetProtectionLevelRequest request |
| `POST /api/security/default-cpu-master-secret` | Broker | Swagger | project-mutation | `none` | [FromBody] SetMasterSecretRequest request |
| `POST /api/security/roles` | Project | Swagger | project-mutation | `none` | [FromBody] CreateCustomRoleRequest request |
| `POST /api/security/secrets` | Broker | Swagger | auth-sensitive | `none` | [FromBody] SecretVaultStoreRequest request |
| `POST /api/security/users` | Project | Swagger | project-mutation | `none` | [FromBody] CreateUmacUserRequest request |
| `POST /api/security/users/{userName}/roles` | Project | Swagger | project-mutation | `none` | string userName, [FromBody] RoleAssignmentRequest request |

## Settings

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/settings` | Broker | Swagger | read-only | `none` | none |
| `POST /api/settings` | Broker | Swagger | local-mutation | `none` | [FromBody] SettingsPatchDto patch |
| `POST /api/settings/security/headless-harness` | Broker | Swagger | auth-sensitive | `none` | [FromBody] HeadlessHarnessSettingsRequest request |
| `PUT /api/settings/assistant/providers/{providerId}` | Broker | Swagger | local-mutation | `none` | string providerId, [FromBody] AssistantProviderRegistrationRequest request |

## Simulation

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/simulation/instances/{name}` | Broker | Swagger | dangerous | `hasPLCSim` | string name, bool deletePersistence = true |
| `DELETE /api/simulation/persistence/{name}` | Broker | Swagger | dangerous | `hasPLCSim` | string name |
| `DELETE /api/simulation/profiles/{fileName}` | Project | Swagger | dangerous | `hasPLCSim` | string fileName |
| `GET /api/simulation/instances` | Broker | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/instances/{name}/config` | Broker | Swagger | read-only | `hasPLCSim` | string name |
| `GET /api/simulation/instances/{name}/diagnostics` | Broker | Swagger | read-only | `hasPLCSim` | string name |
| `GET /api/simulation/instances/{name}/network` | Broker | Swagger | read-only | `hasPLCSim` | string name, string iface = "PROFINET_1" |
| `GET /api/simulation/instances/{name}/state` | Broker | Swagger | read-only | `hasPLCSim` | string name |
| `GET /api/simulation/persistence` | Broker | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/persistence/{name}` | Broker | Swagger | read-only | `hasPLCSim` | string name |
| `GET /api/simulation/plcsim-adapter` | Broker | Swagger | read-only | `hasPLCSim` | string instanceName = null |
| `GET /api/simulation/profiles` | Project | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/profiles/{fileName}` | Project | Swagger | read-only | `hasPLCSim` | string fileName |
| `GET /api/simulation/runtime/config` | Broker | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/runtime/net-interfaces` | Broker | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/runtime/status` | Broker | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/state` | Project | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/status` | Project | Swagger | read-only | `hasPLCSim` | none |
| `GET /api/simulation/tags` | Project | Swagger | read-only | `hasPLCSim` | string area = null, string type = null, string filter = null |
| `GET /api/simulation/tags/{*tagName}` | Project | Swagger | read-only | `hasPLCSim` | string tagName |
| `POST /api/simulation/connect` | Project | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimConnectRequest request |
| `POST /api/simulation/disconnect` | Project | Swagger | project-mutation | `hasPLCSim` | none |
| `POST /api/simulation/import-legacy` | Project | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimLegacyImportRequest request |
| `POST /api/simulation/instances/create` | Broker | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimCreateInstanceRequest request |
| `POST /api/simulation/instances/{name}/memory-reset` | Broker | Swagger | dangerous | `hasPLCSim` | string name |
| `POST /api/simulation/instances/{name}/power-off` | Broker | Swagger | dangerous | `hasPLCSim` | string name |
| `POST /api/simulation/instances/{name}/power-on` | Broker | Swagger | dangerous | `hasPLCSim` | string name |
| `POST /api/simulation/instances/{name}/repair` | Broker | Swagger | project-mutation | `hasPLCSim` | string name, [FromBody] PlcSimInstanceRepairRequest request |
| `POST /api/simulation/instances/{name}/run` | Broker | Swagger | project-mutation | `hasPLCSim` | string name |
| `POST /api/simulation/instances/{name}/stop` | Broker | Swagger | dangerous | `hasPLCSim` | string name |
| `POST /api/simulation/profiles` | Project | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimulationProfile profile |
| `POST /api/simulation/runtime/net-interface-bindings` | Broker | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimNetInterfaceBindingsRequest request |
| `POST /api/simulation/runtime/port` | Broker | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimSetPortRequest request |
| `POST /api/simulation/runtime/start` | Broker | Swagger | project-mutation | `hasPLCSim` | none |
| `POST /api/simulation/start` | Project | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimulationProfile profile |
| `POST /api/simulation/stop` | Project | Swagger | dangerous | `hasPLCSim` | none |
| `POST /api/simulation/tags/batch-read` | Project | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimBatchReadRequest request |
| `POST /api/simulation/tags/batch-write` | Project | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimBatchWriteRequest request |
| `POST /api/simulation/tags/refresh` | Project | Swagger | project-mutation | `hasPLCSim` | none |
| `POST /api/simulation/widgets/batch-set` | Project | Swagger | project-mutation | `hasPLCSim` | [FromBody] SimBatchWidgetRequest request |
| `PUT /api/simulation/instances/{name}/config` | Broker | Swagger | project-mutation | `hasPLCSim` | string name, [FromBody] PlcSimInstanceConfig config |
| `PUT /api/simulation/instances/{name}/network` | Broker | Swagger | project-mutation | `hasPLCSim` | string name, [FromBody] SimNetworkRequest request |
| `PUT /api/simulation/plcsim-adapter/ipv4` | Broker | Swagger | project-mutation | `hasPLCSim` | [FromBody] PlcSimAdapterChangeRequest request |
| `PUT /api/simulation/runtime/config` | Broker | Swagger | project-mutation | `hasPLCSim` | [FromBody] PlcSimRuntimeConfigUpdate config |
| `PUT /api/simulation/tags/{*tagName}` | Project | Swagger | project-mutation | `hasPLCSim` | string tagName, [FromBody] SimWriteRequest request |
| `PUT /api/simulation/widgets/{widgetId}/value` | Project | Swagger | project-mutation | `hasPLCSim` | string widgetId, [FromBody] SimWidgetValueRequest request |

## SoftwareUnit

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/software-units/{unitName}` | Project | Swagger | dangerous | `none` | string deviceName, string unitName |
| `GET /api/devices/{deviceName}/software-units` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/software-units/{unitName}/relations` | Project | Swagger | read-only | `none` | string deviceName, string unitName |
| `POST /api/devices/{deviceName}/software-units` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateSoftwareUnitRequest request |
| `POST /api/devices/{deviceName}/software-units/{unitName}/relations` | Project | Swagger | project-mutation | `none` | string deviceName, string unitName, [FromBody] AddUnitRelationRequest request |
| `PUT /api/devices/{deviceName}/software-units/{unitName}/namespace` | Project | Swagger | project-mutation | `none` | string deviceName, string unitName, [FromBody] SetNamespaceRequest request |

## SourceControl

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/source-control/branches/{branchName}` | Project | Swagger | dangerous | `hasVcs` | string branchName |
| `DELETE /api/source-control/remotes/{name}` | Project | Swagger | dangerous | `hasVcs` | string name |
| `GET /api/source-control/branches` | Project | Swagger | read-only | `hasVcs` | none |
| `GET /api/source-control/config` | Project | Swagger | read-only | `hasVcs` | none |
| `GET /api/source-control/diff` | Project | Swagger | read-only | `hasVcs` | string from, string to = "HEAD" |
| `GET /api/source-control/file-content` | Project | Swagger | read-only | `hasVcs` | string commitSha, string filePath |
| `GET /api/source-control/log` | Project | Swagger | read-only | `hasVcs` | int count = 50 |
| `GET /api/source-control/remotes` | Project | Swagger | read-only | `hasVcs` | none |
| `GET /api/source-control/status` | Project | Swagger | read-only | `hasVcs` | none |
| `POST /api/source-control/branches` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlBranchRequest request |
| `POST /api/source-control/branches/checkout` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlBranchRequest request |
| `POST /api/source-control/commit` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlCommitRequest request |
| `POST /api/source-control/export-preview` | Project | Swagger | local-mutation | `hasVcs` | none |
| `POST /api/source-control/import` | Project | Swagger | local-mutation | `hasVcs` | none |
| `POST /api/source-control/init` | Project | Swagger | local-mutation | `hasVcs` | none |
| `POST /api/source-control/merge` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlBranchRequest request |
| `POST /api/source-control/pull` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlPushPullRequest request |
| `POST /api/source-control/push` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlPushPullRequest request |
| `POST /api/source-control/remotes` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlRemoteRequest request |
| `POST /api/source-control/restore` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlRestoreRequest request |
| `PUT /api/source-control/config` | Project | Swagger | local-mutation | `hasVcs` | [FromBody] SourceControlConfigRequest request |

## System

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/system/browse-file` | Broker | Swagger | interactive | `none` | string filter = "Tous les fichiers\|*.*", string initialDirectory = null, bool interactive = false |
| `GET /api/system/browse-folder` | Broker | Swagger | interactive | `none` | string initialDirectory = null, bool interactive = false |
| `GET /api/system/browse-project` | Broker | Swagger | interactive | `none` | string initialDirectory = null, bool interactive = false |

## Tag

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/tag-tables/{tableName}/tags/{tagName}` | Project | Swagger | dangerous | `none` | string deviceName, string tableName, string tagName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/{tableName}/export-xml` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/{tableName}/tags` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/{tableName}/tags/async` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/{tableName}/tags/page` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null, [FromUri] string dataType = null, [FromUri] string namePrefix = null, [FromUri] int offset = 0, [FromUri] int limit = ListPager.DefaultLimit, [FromUri] string detail = BlockListPager.SummaryDetail |
| `GET /api/devices/{deviceName}/tags/all` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tags/all/page` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null, [FromUri] string dataType = null, [FromUri] string namePrefix = null, [FromUri] int offset = 0, [FromUri] int limit = ListPager.DefaultLimit, [FromUri] string detail = BlockListPager.SummaryDetail |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/export-csv` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagTableExportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/export-csv-sync` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagTableExportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/export-excel` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagTableExportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/export-excel-sync` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagTableExportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/import-csv` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagImportFromFileRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/import-csv-sync` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagImportFromFileRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/import-xlsx` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagImportFromFileRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/actions/import-xlsx-sync` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] TagImportFromFileRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/tags/{tagName}/actions/rename` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, string tagName, [FromBody] UpdateTagRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tags` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] AddSingleTagRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tags/actions/import` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] TagImportRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tags/actions/import-sync` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] TagImportRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/tag-tables/{tableName}/tags/{tagName}` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, string tagName, [FromBody] UpdateTagRequest request, [FromUri] string softwareUnit = null |

## TagTable

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/tag-tables/folders` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] DeleteTagTableFolderRequest request, [FromUri] string softwareUnit = null |
| `DELETE /api/devices/{deviceName}/tag-tables/{tableName}/actions/delete` | Project | Swagger | dangerous | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `DELETE /api/devices/{deviceName}/tag-tables/{tableName}/actions/delete-sync` | Project | Swagger | dangerous | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `DELETE /api/devices/{deviceName}/tag-tables/{tableName}/constants/{constantName}` | Project | Swagger | dangerous | `none` | string deviceName, string tableName, string constantName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/async` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/tree` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/{tableName}/constants` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/{tableName}/constants/system` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/tag-tables/{tableName}/constants/user` | Project | Swagger | read-only | `none` | string deviceName, string tableName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/actions/create` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateTagTableRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/actions/create-sync` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateTagTableRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/folders` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateTagTableFolderRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/tag-tables/{tableName}/constants` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] CreateConstantRequest request, [FromUri] string softwareUnit = null |
| `POST /api/tag-tables/actions/create` | Project | Swagger | project-mutation | `none` | [FromBody] ExactTagTableCreateRequest request |
| `POST /api/tag-tables/actions/delete` | Project | Swagger | dangerous | `none` | [FromBody] ExactTagTableTargetRequest request |
| `POST /api/tag-tables/actions/list` | Project | Swagger | project-mutation | `none` | [FromBody] ExactTagTableParentRequest request |
| `POST /api/tag-tables/actions/rename` | Project | Swagger | project-mutation | `none` | [FromBody] ExactTagTableRenameRequest request |
| `PUT /api/devices/{deviceName}/tag-tables/{tableName}/actions/update` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] UpdateTagTableRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/tag-tables/{tableName}/actions/update-sync` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] UpdateTagTableRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/tag-tables/{tableName}/constants/{constantName}` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, string constantName, [FromBody] UpdateConstantRequest request, [FromUri] string softwareUnit = null |

## Test

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/tests/benchmark/history` | Project | Swagger | dangerous | `none` | none |
| `GET /api/tests/benchmark/current` | Project | Swagger | read-only | `none` | none |
| `GET /api/tests/benchmark/history` | Project | Swagger | read-only | `none` | none |
| `GET /api/tests/status` | Project | Swagger | read-only | `none` | none |
| `POST /api/tests/benchmark/cpus` | Project | Swagger | project-mutation | `none` | [FromBody] BenchmarkOptionsDto options |
| `POST /api/tests/benchmark/stop` | Project | Swagger | dangerous | `none` | none |
| `POST /api/tests/local` | Project | Swagger | project-mutation | `none` | [FromBody] RunTestsRequestDto request |
| `POST /api/tests/stop` | Project | Swagger | dangerous | `none` | none |

## TestHarness

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/testharness/tests/{name}` | Project | Swagger | dangerous | `hasTestHarness` | string name |
| `GET /api/testharness/results` | Project | Swagger | read-only | `hasTestHarness` | none |
| `GET /api/testharness/tests` | Project | Swagger | read-only | `hasTestHarness` | none |
| `GET /api/testharness/tests/{name}` | Project | Swagger | read-only | `hasTestHarness` | string name |
| `POST /api/testharness/run` | Project | Swagger | project-mutation | `hasTestHarness` | [FromBody] JObject body, [FromUri] string testName = null |
| `POST /api/testharness/tests` | Project | Swagger | project-mutation | `hasTestHarness` | [FromBody] JObject body |

## Udt

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/udts/folders/{*folderPath}` | Project | Swagger | dangerous | `none` | string deviceName, string folderPath, [FromUri] string softwareUnit = null |
| `DELETE /api/devices/{deviceName}/udts/{udtName}` | Project | Swagger | dangerous | `none` | string deviceName, string udtName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/udts` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/udts/tree` | Project | Swagger | read-only | `none` | string deviceName, [FromUri] string softwareUnit = null |
| `GET /api/devices/{deviceName}/udts/{udtName}` | Project | Swagger | read-only | `none` | string deviceName, string udtName, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/udts` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateUdtRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/udts/actions/import` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ImportUdtRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/udts/actions/import/async` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ImportUdtRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/udts/async` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateUdtRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/udts/folders` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateUdtFolderRequest request, [FromUri] string softwareUnit = null |
| `POST /api/devices/{deviceName}/udts/{udtName}/actions/export` | Project | Swagger | project-mutation | `none` | string deviceName, string udtName, [FromBody] ExportUdtRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/udts/{udtName}` | Project | Swagger | project-mutation | `none` | string deviceName, string udtName, [FromBody] UpdateUdtRequest request, [FromUri] string softwareUnit = null |
| `PUT /api/devices/{deviceName}/udts/{udtName}/async` | Project | Swagger | project-mutation | `none` | string deviceName, string udtName, [FromBody] UpdateUdtRequest request, [FromUri] string softwareUnit = null |

## UnifiedRuntime

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `GET /api/hmi/unified-runtime/projects` | Broker | Swagger | read-only | `none` | none |
| `POST /api/hmi/unified-runtime/projects/{projectId}/start` | Broker | Swagger | runtime-mutation | `none` | string projectId, [FromUri] int? waitSeconds = null |
| `POST /api/hmi/unified-runtime/projects/{projectId}/stop` | Broker | Swagger | runtime-mutation | `none` | string projectId, [FromUri] int? waitSeconds = null |

## Vci

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/vci/workspaces/{workspaceName}` | Project | Swagger | dangerous | `none` | string workspaceName |
| `GET /api/vci/workspace-groups` | Project | Swagger | read-only | `none` | none |
| `GET /api/vci/workspaces` | Project | Swagger | read-only | `none` | none |
| `GET /api/vci/workspaces/{workspaceName}/mappings` | Project | Swagger | read-only | `none` | string workspaceName |
| `POST /api/vci/workspace-groups` | Project | Swagger | project-mutation | `none` | [FromBody] CreateWorkspaceGroupRequest request |
| `POST /api/vci/workspaces` | Project | Swagger | project-mutation | `none` | [FromBody] CreateWorkspaceRequest request |
| `POST /api/vci/workspaces/{workspaceName}/sync` | Project | Swagger | project-mutation | `none` | string workspaceName, [FromBody] SyncWorkspaceRequest request |

## WatchForceTable

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/devices/{deviceName}/force-tables/{tableName}` | Project | Swagger | dangerous | `none` | string deviceName, string tableName |
| `DELETE /api/devices/{deviceName}/watch-force-tables/folders` | Project | Swagger | dangerous | `none` | string deviceName, [FromBody] DeleteWatchForceTableFolderRequest request |
| `DELETE /api/devices/{deviceName}/watch-tables/{tableName}` | Project | Swagger | dangerous | `none` | string deviceName, string tableName |
| `GET /api/devices/{deviceName}/force-tables` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/force-tables/{tableName}` | Project | Swagger | read-only | `none` | string deviceName, string tableName |
| `GET /api/devices/{deviceName}/watch-tables` | Project | Swagger | read-only | `none` | string deviceName |
| `GET /api/devices/{deviceName}/watch-tables/{tableName}` | Project | Swagger | read-only | `none` | string deviceName, string tableName |
| `POST /api/devices/{deviceName}/force-tables` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateForceTableRequest request |
| `POST /api/devices/{deviceName}/force-tables/{tableName}/actions/export` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] ExportWatchForceTableRequest request |
| `POST /api/devices/{deviceName}/watch-force-tables/actions/import` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] ImportWatchForceTableRequest request |
| `POST /api/devices/{deviceName}/watch-force-tables/folders` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateWatchForceTableFolderRequest request |
| `POST /api/devices/{deviceName}/watch-tables` | Project | Swagger | project-mutation | `none` | string deviceName, [FromBody] CreateWatchTableRequest request |
| `POST /api/devices/{deviceName}/watch-tables/{tableName}/actions/export` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] ExportWatchForceTableRequest request |
| `POST /api/devices/{deviceName}/watch-tables/{tableName}/entries` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName, [FromBody] AddWatchTableEntriesRequest request |
| `POST /api/devices/{deviceName}/watch-tables/{tableName}/entries/actions/clear` | Project | Swagger | project-mutation | `none` | string deviceName, string tableName |
| `POST /api/devices/{deviceName}/watch-tables/{tableName}/entries/actions/remove` | Project | Swagger | dangerous | `none` | string deviceName, string tableName, [FromBody] RemoveWatchTableEntriesRequest request |

## Workplan

| Endpoint | Owner | Visibility | Risk | Feature | Parameters |
|---|---|---|---|---|---|
| `DELETE /api/workplans/{id:guid}/phases/{phaseId:guid}` | Project | Swagger | dangerous | `hasApi` | Guid id, Guid phaseId, [FromUri] string projectPath = null, [FromUri] int? expectedRevision = null |
| `GET /api/workplans` | Project | Swagger | read-only | `hasApi` | [FromUri] string projectKey = null |
| `GET /api/workplans/{id:guid}` | Project | Swagger | read-only | `hasApi` | Guid id |
| `GET /api/workplans/{id:guid}/active-phase` | Project | Swagger | read-only | `hasApi` | Guid id |
| `GET /api/workplans/{id:guid}/progress` | Project | Swagger | read-only | `hasApi` | Guid id |
| `PATCH /api/workplans/{id:guid}` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] UpdateWorkplanRequest request |
| `PATCH /api/workplans/{id:guid}/phases/{phaseId:guid}` | Project | Swagger | project-mutation | `hasApi` | Guid id, Guid phaseId, [FromBody] WorkplanPhaseRequest request |
| `POST /api/workplans` | Project | Swagger | project-mutation | `hasApi` | [FromBody] CreateWorkplanRequest request |
| `POST /api/workplans/{id:guid}/active-phase` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] SetActiveWorkplanPhaseRequest request |
| `POST /api/workplans/{id:guid}/artifacts` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] AddWorkplanArtifactRequest request |
| `POST /api/workplans/{id:guid}/design-spec-links` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] AddWorkplanDesignSpecLinkRequest request |
| `POST /api/workplans/{id:guid}/execution-logs` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] AddWorkplanExecutionLogRequest request |
| `POST /api/workplans/{id:guid}/phases` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] WorkplanPhaseRequest request |
| `POST /api/workplans/{id:guid}/phases/reorder` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] ReorderWorkplanPhasesRequest request |
| `POST /api/workplans/{id:guid}/phases/{phaseId:guid}/verification` | Project | Swagger | project-mutation | `hasApi` | Guid id, Guid phaseId, [FromBody] UpdateWorkplanVerificationRequest request |
| `POST /api/workplans/{id:guid}/resolve-conflict` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] ResolveWorkplanConflictRequest request |
| `POST /api/workplans/{id:guid}/sync-snapshot` | Project | Swagger | project-mutation | `hasApi` | Guid id, [FromBody] SyncWorkplanSnapshotRequest request |
