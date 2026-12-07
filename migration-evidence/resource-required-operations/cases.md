# PUT/PATCH migration case evidence

Candidate: `be1f156b22993585a20e5dfd53a0c2648246a19c`. TypeSpec was assessed against specs commit `1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea`; historical Swagger output was reused only after checking recorded input hashes. See [migration.md](migration.md) for run settings.

The comparison groups by service, model, and verb, then checks whether the selected Swagger version is present in the TypeSpec warning. A shared key is not proof of operation-level equivalence. The eight Swagger-only findings below are false positives; the TypeSpec-only findings remain classified separately.

## Swagger-only false positives

**8 cases.** Swagger reported a diagnostic; TypeSpec did not report the same case key.

| Service / resource | Verb | Swagger version | Evidence and cause |
|---|---|---|---|
| Attestation / AttestationProvider | PATCH | `2021-06-01` | Swagger associates the model first with the read-only [default-provider GET](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/attestation/resource-manager/Microsoft.Attestation/Attestation/stable/2021-06-01/attestation.json#L155-L188), then checks that path for PATCH. The actual resource instance has a [PATCH](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/attestation/resource-manager/Microsoft.Attestation/Attestation/stable/2021-06-01/attestation.json#L230-L390). |
| BotService / ConnectionSetting | PATCH | `2022-09-15` | The first associated response is the [listWithSecrets action](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/botservice/resource-manager/Microsoft.BotService/BotService/stable/2022-09-15/botservice.json#L905-L950), not the instance path. The instance has a [PATCH](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/botservice/resource-manager/Microsoft.BotService/BotService/stable/2022-09-15/botservice.json#L1009-L1072). |
| PostgreSQL / Server | PUT | `2026-10-01` | [PUT exists](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/postgresql/resource-manager/Microsoft.DBforPostgreSQL/PostgreSql/stable/2026-10-01/openapi.json#L473-L580), but has a 202 response rather than a 200 or 201 response. Swagger's resource association therefore does not include that PUT. |
| ResourceHealth / availabilityStatus | PUT, PATCH | `2026-07-01` | The [GET](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/resourcehealth/resource-manager/Microsoft.ResourceHealth/ResourceHealth/stable/2026-07-01/ResourceHealth.json#L132-L185) returns the current health status of another resource, not a tracked resource requiring PUT or PATCH; TypeSpec explicitly describes the current endpoints as [non-resource operations](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/resourcehealth/resource-manager/Microsoft.ResourceHealth/ResourceHealth/AvailabilityStatus.tsp#L14-L36). Swagger selects the response because its [proxy base has `location`](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/resourcehealth/resource-manager/Microsoft.ResourceHealth/ResourceHealth/stable/2026-07-01/ResourceHealth.json#L2209-L2230). The [TypeSpec base also has `location`](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/resourcehealth/resource-manager/Microsoft.ResourceHealth/ResourceHealth/models.tsp#L1475-L1500); the earlier claim that it lacks `location` was incorrect. |
| ServiceFabric / ApplicationResource | PUT | `2021-06-01` | [PUT exists](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/servicefabric/resource-manager/Microsoft.ServiceFabric/ServiceFabric/stable/2021-06-01/application.json#L432-L532), but its only success response is 202, so Swagger does not associate it with the resource. |
| ServiceFabric / ApplicationTypeVersionResource | PUT | `2021-06-01` | [PUT exists](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/servicefabric/resource-manager/Microsoft.ServiceFabric/ServiceFabric/stable/2021-06-01/application.json#L230-L327), but its only success response is 202, so Swagger does not associate it with the resource. |
| ServiceFabric / ServiceResource | PUT | `2021-06-01` | [PUT exists](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/servicefabric/resource-manager/Microsoft.ServiceFabric/ServiceFabric/stable/2021-06-01/application.json#L685-L789), but its only success response is 202, so Swagger does not associate it with the resource. |

Swagger's [resource helper](https://github.com/Azure/azure-openapi-validator/blob/e1b8b207a196cf2fc288593efec22e6e38ab98d5/packages/rulesets/src/native/utilities/arm-helper.ts#L94-L135) associates operations using only their 200 or 201 response schema. The [PUT check](https://github.com/Azure/azure-openapi-validator/blob/e1b8b207a196cf2fc288593efec22e6e38ab98d5/packages/rulesets/src/native/functions/arm-resource-validation.ts#L6-L17) tests the associated operations, while the [PATCH check](https://github.com/Azure/azure-openapi-validator/blob/e1b8b207a196cf2fc288593efec22e6e38ab98d5/packages/rulesets/src/native/functions/arm-resource-validation.ts#L51-L65) checks the first associated path. The 202-only PUTs may raise separate response-code concerns; the false positive here is the claim that PUT is missing.

The Swagger documents for BotService and ServiceFabric are not paired by API version with the TypeSpec run: TypeSpec contains [BotService `2023-09-15-preview`](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/botservice/resource-manager/Microsoft.BotService/BotService/main.tsp#L40-L49) and [ServiceFabric `2023-11-01-preview` and `2026-03-01-preview`](https://github.com/Azure/azure-rest-api-specs/blob/1f7b3bc4a5cf19f3752ed70796b1d5d2f334bdea/specification/servicefabric/resource-manager/Microsoft.ServiceFabric/ServiceFabric/main.tsp#L40-L53), respectively. The false-positive conclusions above rely on each selected Swagger document itself, not on treating those versions as equivalent. The [ResourceHealth Bicep index](https://learn.microsoft.com/en-us/azure/templates/microsoft.resourcehealth/allversions) has no `availabilityStatuses` entry; that absence is corroboration, not proof.

The [linked Swagger PATCH implementation](https://github.com/Azure/azure-openapi-validator/blob/e1b8b207a196cf2fc288593efec22e6e38ab98d5/packages/rulesets/src/native/functions/arm-resource-validation.ts#L51-L65) checks for an operation on the selected path, not tags in the request body. The tags wording does not explain the two PATCH discrepancies.

[Swagger issue #799](https://github.com/Azure/azure-openapi-validator/issues/799) also reports a PATCH false positive, but does not establish its cause; these cases are not claimed as matches to that known issue.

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
