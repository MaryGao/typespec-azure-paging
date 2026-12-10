# Migration report: `tracked-resource-required-operations`

## One-sided cases

The approved full run found **8 Swagger-only** and **8 TypeSpec-only** service/model/verb cases. All eight Swagger-only findings are false positives. Five TypeSpec-only findings are confirmed TypeSpec issues (`ProxyResource` with `location`, tracked in [#6305](https://github.com/Azure/typespec-azure/issues/6305)), three are confirmed known spec-authoring issues ([#6304](https://github.com/Azure/typespec-azure/issues/6304)), and zero remain unresolved. Filtering on `lifecycle.read` eliminated the earlier `RecoveryServices/Vault` (#6301) and `Search/SearchService` (#6303) warnings.

| Disposition | Swagger-only | TypeSpec-only |
|---|---:|---:|
| Confirmed Swagger false positive | [8](cases.md#swagger-only-false-positives) | 0 |
| Confirmed TypeSpec issue (`#6305`) | 0 | [5](cases.md#typespec-only-confirmed-issues) |
| Confirmed known issue — spec authoring (`#6304`) | 0 | [3](cases.md#typespec-only-known-issues) |
| Confirmed known issue — version-aware linting (`#5875`)* | 0 | [3*](cases.md#typespec-only-confirmed-issues) |
| Confirmed valid finding or intentional difference | 0 | 0 |
| Needs investigation | 0 | 0 |
| **Total (unique cases)** | **8** | **8** |

*\*Overlap note:* The 3 preview-only cases (`ExportPipeline`, `ImportPipeline`, `FabricShortcut`) are listed under both `#6305` (`ProxyResource` with `location`) and `#5875` (version-aware linting, since they exist only in preview versions not in the stable Swagger baseline). They are counted once in the **Total (unique cases)** row (**8**, not 11).

- **Swagger-only:** Two PATCH findings check an unrelated response path, four PUT findings overlook existing 202-only operations, and two ResourceHealth findings treat a read-only status response as a tracked resource. BotService and ServiceFabric also use different Swagger and TypeSpec API versions.
- **TypeSpec-only issues:** Five `ProxyResource` models with an explicit `location` property (`ExportPipeline`, `ImportPipeline`, `FabricShortcut` lacking PATCH in preview; `EventHubs/AuthorizationRule`, `ServiceBus/SBAuthorizationRule` lacking PUT on read-only disaster-recovery alias paths) are selected because the rule checks `location` rather than `TrackedResource` kind ([Azure/typespec-azure#6305](https://github.com/Azure/typespec-azure/issues/6305)).
- **Known issues:** Three `HealthcareApis` resources (`DicomService`, `FhirService`, `IotConnector`) author manually routed PATCH operations in undecorated interfaces exposed under `providerOperations` ([Azure/typespec-azure#6304](https://github.com/Azure/typespec-azure/issues/6304)).

Separately, six of the eight TypeSpec-only cases have an unpaired API version: the three `HealthcareApis` known-issue PATCH cases and the three proxy-with-`location` preview cases. These counts overlap the disposition table and are not additional cases. Version mismatch alone is not evidence of a Swagger miss or a known versioning bug.

## Scope

- Swagger rules: `TrackedResourcesMustHavePut`, `TrackedResourcePatchOperation`
- TypeSpec rule: `tracked-resource-required-operations`
- Activation: opt-in in the central `resource-manager` ruleset and package `all` ruleset
- Implementation: [PR #6188](https://github.com/Azure/typespec-azure/pull/6188) (targeting `release/december-2026`)

## Coverage

All 56 approved suitable-service projects were assessed, with no compiler errors or ambient diagnostics. All 57 selected Swagger documents have completed historical validator runs whose recorded input hashes matched the assessed specs revision when verified. No selected project or document is unassessed.

| Evidence | PUT diagnostics | PATCH diagnostics | Total |
| -------- | --------------: | ----------------: | ----: |
| Swagger  |               7 |                27 |    34 |
| TypeSpec |               4 |                35 |    39 |

Candidate: [`e7cfd74`](https://github.com/Azure/typespec-azure/commit/e7cfd7442d3d3d04bfe6296a66cf862fba7fccae). Public specs `main`: [`78a3ae5`](https://github.com/Azure/azure-rest-api-specs/commit/78a3ae572e8cc365591cf14bdf92561d8b094c73). [Pinned suitable-services population](https://github.com/markcowl/azure-rest-api-specs/blob/30a602e9e17f834fb9de6c3f500dbc1a5f2447cb/documentation/typespec-arm-resource-data/Report_20261106/provisioning-validation-services.md#services-suitable-for-validation).

## Why diagnostic counts differ

| Comparison | Swagger | TypeSpec | Explanation |
|---|---:|---:|---|
| Raw diagnostics | 34 | 39 | Swagger reports per document; TypeSpec reports per resolved resource path/scope on the `get` interface (`AuthorizationRule` PATCH fires on 3 scopes and `SBAuthorizationRule` PATCH fires on 4 scopes, adding +5 raw warnings to shared grouped cases). |
| [Shared case keys](cases.md#shared-servicemodelverb-cases) | 26 | 26 | Grouped by service, model and verb. |
| [Swagger-only cases](cases.md#swagger-only-false-positives) | 8 | 0 | Reported only by Swagger for the grouped key. |
| TypeSpec-only cases | 0 | 8 | [5 confirmed issues](cases.md#typespec-only-confirmed-issues) ([#6305](https://github.com/Azure/typespec-azure/issues/6305); 3 overlap [#5875](https://github.com/Azure/typespec-azure/issues/5875)); [3 known issues](cases.md#typespec-only-known-issues) ([#6304](https://github.com/Azure/typespec-azure/issues/6304)); 0 unresolved. |
| Total grouped cases | 34 | 34 | Swagger: 26 + 8; TypeSpec: 26 + 8. |
| Raw difference | | | Swagger minus TypeSpec: **34 − 39 = −5**. |

Matching grouped totals do not imply individual diagnostics pair. Shared case keys do not establish operation-level or version-level parity.

## Function-level coverage

| Swagger behavior                                          | TypeSpec outcome and limit                                                                                                                                   |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Select tracked-resource schemas                           | Filters resolved ARM resources with `lifecycle.read` by presence of `location`, including inherited properties. Swagger discovers models from response schemas, so the populations can differ. |
| Require PUT and PATCH                                     | Collects `put` and `patch` operations across each resource's `lifecycle` and `actions` (not unassociated `providerOperations`) by normalized path and checks each resolved resource path/scope from `resolveArmResources(program)` (declaration view), targeting the `get` operation's interface. |
| Exempt private endpoint connection proxy paths from PATCH | Preserved and covered by a focused test.                                                                                                                     |
| PATCH tag support                                         | The [Swagger implementation linked from the PR](https://github.com/Azure/azure-openapi-validator/blob/e1b8b207a196cf2fc288593efec22e6e38ab98d5/packages/rulesets/src/native/functions/arm-resource-validation.ts#L51-L65) mentions tags in the diagnostic but does not inspect the PATCH payload. |

## Run settings and evidence

- TypeSpec: Node `v26.5.0`, compiler `1.18.1`, core commit [`c2b1bf6`](https://github.com/microsoft/typespec/commit/c2b1bf62972de761df5aefe4337d611dc5e25c34), target-only no-emit compilation, candidate packages mapped without editing the shared specs checkout, rule explicitly enabled, source suppressions retained; 56/56 projects assessed with no compiler errors or ambient diagnostics. Built rule SHA-256: `7615c31618672900c7bb3f169fab194e07c86513fa214f81bddfac0ea86fa72b`.
- Swagger: AutoRest `3.8.0`, validator `2.2.4`, rulesets `2.2.6`, validator core `1.0.7`; README suppressions not applied.
- Swagger output is reused from specs [`1775cd6`](https://github.com/Azure/azure-rest-api-specs/commit/1775cd6359369f2e5092d08ada94b4b4c1b8acba), not a new execution. Both target-rule activation markers and completion were checked; all 57 receipt and log hashes and all 2,618 recorded input hashes matched `78a3ae5`.
- Selection: latest stable Swagger version per listed service, or latest preview if no stable exists; root documents with paths in that version folder. Shared-only files without paths, such as BotService's `privatelinks.json`, are not separate root documents. Service Fabric contributes two documents.
- TypeSpec checks declarations without per-version projection, while selected Swagger documents cover one version per service. Some documents are not marked TypeSpec-generated. Version-matched and suppression-inclusive parity are not claimed.
- Per-project receipts and detailed run metadata are retained in local validation storage, not committed to the PR. [Case evidence](cases.md) links pinned public TypeSpec and Swagger declarations.

All one-sided gaps are accounted for and tracked in #6304, #6305, and #5875.