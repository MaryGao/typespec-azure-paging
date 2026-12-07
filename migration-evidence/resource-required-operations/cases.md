# PUT/PATCH migration case evidence

Candidate: `be1f156b22993585a20e5dfd53a0c2648246a19c`. TypeSpec was assessed against specs commit `1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea`; historical Swagger output was reused only after checking recorded input hashes. See [migration.md](migration.md) for run settings.

The comparison groups by service, model, and verb, then checks whether the selected Swagger version is present in the TypeSpec warning. A shared key is not proof of operation-level equivalence. There are no confirmed Swagger false positives, TypeSpec defects, or matches to tracked known issues in this evidence.

## Swagger-only needs investigation

**8 cases.** Swagger reported a diagnostic; TypeSpec did not report the same case key.

| Service / resource | Verb | Swagger version | What we know / next check |
|---|---|---|---|
| Attestation / AttestationProvider | PATCH | `2021-06-01` | TypeSpec [declares PATCH](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/attestation/resource-manager/Microsoft.Attestation/Attestation/AttestationProvider.tsp#L67-L75). Check the historical Swagger document for PATCH on the exact instance path selected by the validator. |
| BotService / ConnectionSetting | PATCH | `2022-09-15` | TypeSpec [declares PATCH](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/botservice/resource-manager/Microsoft.BotService/BotService/ConnectionSetting.tsp#L18-L98). Check the historical Swagger document for PATCH on the exact instance path selected by the validator. |
| PostgreSQL / Server | PUT | `2026-10-01` | TypeSpec [declares PUT](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/postgresql/resource-manager/Microsoft.DBforPostgreSQL/PostgreSql/Server.tsp#L18-L62). Check whether Swagger associates the selected schema with that PUT. |
| ResourceHealth / availabilityStatus | PUT, PATCH | `2026-07-01` | Swagger selected a schema with `location`; the [TypeSpec proxy model](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/resourcehealth/resource-manager/Microsoft.ResourceHealth/ResourceHealth/AvailabilityStatus.tsp#L14-L20) lacks it. Compare the exact Swagger response and the resolved TypeSpec resource role to determine whether they represent the same tracked resource. |
| ServiceFabric / ApplicationResource, ApplicationTypeVersionResource, ServiceResource | PUT | `2021-06-01` | TypeSpec declares PUT for [the application resources](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/servicefabric/resource-manager/Microsoft.ServiceFabric/ServiceFabric/ApplicationResource.tsp#L18-L80) and [the service resource](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/servicefabric/resource-manager/Microsoft.ServiceFabric/ServiceFabric/ServiceResource.tsp#L18-L80). Verify version availability and PUT/schema association in both selected Swagger documents. |

The [linked Swagger PATCH implementation](https://github.com/Azure/azure-openapi-validator/blob/e1b8b207a196cf2fc288593efec22e6e38ab98d5/packages/rulesets/src/native/functions/arm-resource-validation.ts#L51-L65) checks for an operation on the selected path, not tags in the request body. The tags wording does not explain the two PATCH discrepancies.

## TypeSpec-only needs investigation

**5 cases.** Each TypeSpec warning includes the API version selected on the Swagger side; equivalent resource paths and schemas are not yet established.

See the [original case evidence](https://github.com/MaryGao/typespec-azure-paging/blob/8f24d3f83fd27d7b7974ea7b41a773e79f5a8c3b/migration-evidence/resource-required-operations/cases.md#typespec-only-combinations) for all versions listed in each diagnostic.

| Service / resource | Verb | Selected version | Next check |
|---|---|---|---|
| EventHubs / AuthorizationRule | PUT | `2026-01-01` | Compare the PUT paths and resource association with the TypeSpec resolver's result. |
| RecoveryServices / Vault | PATCH | `2026-11-01` | Compare the Swagger instance PATCH with the resolved TypeSpec update operation and path. |
| Search / SearchService | PUT, PATCH | `2026-11-01` | Check both operations for exact path, lifecycle registration, and tracked-schema selection. |
| ServiceBus / SBAuthorizationRule | PUT | `2026-01-01` | Compare the PUT paths and resource association with the TypeSpec resolver's result. |

## TypeSpec-only other API versions

**6 comparison-only cases.** The TypeSpec warning does not include the selected Swagger version. This explains why the observed warning has no same-version counterpart in this comparison; it does not establish whether the warned version violates the contract.

| Service / resource | Verb | TypeSpec warning version | Selected Swagger version |
|---|---|---|---|
| ContainerRegistry / ExportPipeline, ImportPipeline | PATCH | `2026-10-15-preview` | `2026-11-01` |
| EventHubs / FabricShortcut | PATCH | `2026-07-01-preview` | `2026-01-01` |
| HealthcareApis / DicomService, FhirService, IotConnector | PATCH | `2025-04-01-preview` | `2024-03-31` |

## Shared service/model/verb cases

**26 cases** share the same service/model/verb key (2 PUT and 24 PATCH). The TypeSpec warning includes the selected Swagger version for 23.

| Service | PUT | PATCH | Swagger version represented in the TypeSpec warning |
|---|---|---|---|
| EventHubs | NetworkSecurityPerimeterConfiguration | ApplicationGroup, ArmDisasterRecovery, AuthorizationRule, ConsumerGroup, Eventhub, NetworkRuleSet, NetworkSecurityPerimeterConfiguration, PrivateEndpointConnection, SchemaGroup | All 10: `2026-01-01` |
| ServiceBus | NetworkSecurityPerimeterConfiguration | ArmDisasterRecovery, MigrationConfigProperties, NetworkRuleSet, PrivateEndpointConnection, Rule, SBAuthorizationRule, SBQueue, SBSubscription, SBTopic, NetworkSecurityPerimeterConfiguration | All 11: `2026-01-01` |
| HealthcareApis | — | IotFhirDestination | No: TypeSpec `2025-04-01-preview`, Swagger `2024-03-31` |
| MachineLearning | — | PrivateEndpointConnection | Yes: `2026-09-01` |
| Redis | — | RedisPatchSchedule | Yes: `2024-11-01` |
| ServiceFabric | — | ApplicationTypeResource, ApplicationTypeVersionResource | No: TypeSpec `2023-11-01-preview` and `2026-03-01-preview`, Swagger `2021-06-01` |
