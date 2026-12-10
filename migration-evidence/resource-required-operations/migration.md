# Migration report: `tracked-resource-required-operations`

## One-sided cases

The approved full run found **8 Swagger-only** and **11 TypeSpec-only** service/model/verb cases. All eight Swagger-only findings are false positives. Five TypeSpec-only findings are confirmed TypeSpec issues (`ProxyResource` with `location`, tracked in [#6305](https://github.com/Azure/typespec-azure/issues/6305)), six are confirmed known spec-authoring issues ([#6301](https://github.com/Azure/typespec-azure/issues/6301), [#6303](https://github.com/Azure/typespec-azure/issues/6303), [#6304](https://github.com/Azure/typespec-azure/issues/6304)), and zero remain unresolved.

| Disposition | Swagger-only | TypeSpec-only |
|---|---:|---:|
| Confirmed Swagger false positive | [8](cases.md#swagger-only-false-positives) | 0 |
| Confirmed TypeSpec issue (`#6305`) | 0 | [5](cases.md#typespec-only-confirmed-issues) |
| Confirmed known issue — spec authoring (`#6301`, `#6303`, `#6304`) | 0 | [6](cases.md#typespec-only-known-issues) |
| Confirmed known issue — version-aware linting (`#5875`)* | 0 | [3*](cases.md#typespec-only-confirmed-issues) |
| Confirmed valid finding or intentional difference | 0 | 0 |
| Needs investigation | 0 | 0 |
| **Total (unique cases)** | **8** | **11** |

*\*Overlap note:* The 3 preview-only cases (`ExportPipeline`, `ImportPipeline`, `FabricShortcut`) are listed under both `#6305` (`ProxyResource` with `location`) and `#5875` (version-aware linting, since they exist only in preview versions not in the stable Swagger baseline). They are counted once in the **Total (unique cases)** row (**11**, not 14).

- **Swagger-only:** Two PATCH findings check an unrelated response path, four PUT findings overlook existing 202-only operations, and two ResourceHealth findings treat a read-only status response as a tracked resource. BotService and ServiceFabric also use different Swagger and TypeSpec API versions.
- **TypeSpec-only issues:** Five `ProxyResource` models with an explicit `location` property (`ExportPipeline`, `ImportPipeline`, `FabricShortcut` lacking PATCH in preview; `EventHubs/AuthorizationRule`, `ServiceBus/SBAuthorizationRule` lacking PUT on read-only disaster-recovery alias paths) are selected because the rule checks `location` rather than `TrackedResource` kind ([Azure/typespec-azure#6305](https://github.com/Azure/typespec-azure/issues/6305)).
- **Known issues:** RecoveryServices/Vault PATCH binds the aults/certificates proxy child PUT to parent TrackedResource Vault ([Azure/typespec-azure#6301](https://github.com/Azure/typespec-azure/issues/6301)); Search/SearchService PUT and PATCH author the createQueryKey POST action with CreateOrUpdateSync<SearchService> instead of ActionSync ([Azure/typespec-azure#6303](https://github.com/Azure/typespec-azure/issues/6303)); three HealthcareApis resources (DicomService, FhirService, IotConnector) author manually routed PATCH operations in undecorated interfaces exposed under providerOperations ([Azure/typespec-azure#6304](https://github.com/Azure/typespec-azure/issues/6304)).
- **Needs investigation — three unpaired preview warnings:** ExportPipeline, ImportPipeline and FabricShortcut lack PATCH in the inspected preview contracts. The rule selects them because they have `location`; whether this is the intended policy for these proxy resources remains unknown. Their preview Swagger documents were inspected, not run through the Swagger linter.

Separately, six of the eleven TypeSpec-only cases have an unpaired API version: the three `HealthcareApis` known-issue PATCH cases and the three proxy-with-`location` TypeSpec issues. These counts overlap the disposition table and are not additional cases. Version mismatch alone is not evidence of a Swagger miss or a known versioning bug. Parity is not established.

## Scope

- Swagger rules: `TrackedResourcesMustHavePut`, `TrackedResourcePatchOperation`
- TypeSpec rule: `tracked-resource-required-operations`
- Activation: opt-in in the central `resource-manager` ruleset and package `all` ruleset
- Implementation: [PR #6188](https://github.com/Azure/typespec-azure/pull/6188)

## Coverage

All 56 approved suitable-service projects were assessed, with no compiler errors or ambient diagnostics. All 57 selected Swagger documents have completed historical validator runs whose recorded input hashes matched the assessed specs revision when verified. No selected project or document is unassessed.

| Evidence | PUT diagnostics | PATCH diagnostics | Total |
| -------- | --------------: | ----------------: | ----: |
| Swagger  |               7 |                27 |    34 |
| TypeSpec |               5 |                32 |    37 |

Candidate: [`a1dd351`](https://github.com/Azure/typespec-azure/commit/a1dd351ea958f6ea2e7c1f2484c128de5ab96603). Public specs `main`: [`78a3ae5`](https://github.com/Azure/azure-rest-api-specs/commit/78a3ae572e8cc365591cf14bdf92561d8b094c73). [Pinned suitable-services population](https://github.com/markcowl/azure-rest-api-specs/blob/30a602e9e17f834fb9de6c3f500dbc1a5f2447cb/documentation/typespec-arm-resource-data/Report_20261106/provisioning-validation-services.md#services-suitable-for-validation).

## Why diagnostic counts differ

| Comparison | Swagger | TypeSpec | Explanation |
|---|---:|---:|---|
| Raw diagnostics | 34 | 37 | Swagger reports per document; TypeSpec checks the unversioned declaration view from `resolveArmResources(program)` and deduplicates per model. |
| [Shared case keys](cases.md#shared-servicemodelverb-cases) | 26 | 26 | Grouped by service, model and verb. |
| [Swagger-only cases](cases.md#swagger-only-false-positives) | 8 | 0 | Reported only by Swagger for the grouped key. |
| TypeSpec-only cases | 0 | 11 | [5 confirmed issues](cases.md#typespec-only-confirmed-issues) ([#6305](https://github.com/Azure/typespec-azure/issues/6305)); [6 known issues](cases.md#typespec-only-known-issues) ([#6301](https://github.com/Azure/typespec-azure/issues/6301), [#6303](https://github.com/Azure/typespec-azure/issues/6303), [#6304](https://github.com/Azure/typespec-azure/issues/6304)); 0 unresolved. |
| Total grouped cases | 34 | 37 | Swagger: 26 + 8; TypeSpec: 26 + 11. |
| Raw difference | | | Swagger minus TypeSpec: **34 − 37 = −3**. |

Matching raw and grouped totals do not imply individual diagnostics pair. Shared case keys do not establish operation-level or version-level parity.

## Function-level coverage

| Swagger behavior                                          | TypeSpec outcome and limit                                                                                                                                   |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Select tracked-resource schemas                           | Filters resolved ARM resources (excluding synthetic ancestors without identity operations) by presence of `location`, including inherited properties. Swagger discovers models from response schemas, so the populations can differ. |
| Require PUT and PATCH                                     | Collects `put` and `patch` operations across each resource's `lifecycle` and `actions` (not unassociated `providerOperations`) by normalized path and checks each resolved resource entry from `resolveArmResources(program)` (declaration view, not per API version). |
| Exempt private endpoint connection proxy paths from PATCH | Preserved and covered by a focused test.                                                                                                                     |
| PATCH tag support                                         | The [Swagger implementation linked from the PR](https://github.com/Azure/azure-openapi-validator/blob/e1b8b207a196cf2fc288593efec22e6e38ab98d5/packages/rulesets/src/native/functions/arm-resource-validation.ts#L51-L65) mentions tags in the diagnostic but does not inspect the PATCH payload. |

## Run settings and evidence

- TypeSpec: Node `v26.5.0`, compiler `1.18.1`, core commit [`c2b1bf6`](https://github.com/microsoft/typespec/commit/c2b1bf62972de761df5aefe4337d611dc5e25c34), target-only no-emit compilation, candidate packages mapped without editing the shared specs checkout, rule explicitly enabled, source suppressions retained; 56/56 projects assessed with no compiler errors or ambient diagnostics. Built rule SHA-256: `99406698a0fa1d3ae4d112a6c730af6adf7148825b29f579b7453fafa55974ae`.
- Swagger: AutoRest `3.8.0`, validator `2.2.4`, rulesets `2.2.6`, validator core `1.0.7`; README suppressions not applied.
- Swagger output is reused from specs [`1775cd6`](https://github.com/Azure/azure-rest-api-specs/commit/1775cd6359369f2e5092d08ada94b4b4c1b8acba), not a new execution. Both target-rule activation markers and completion were checked; all 57 receipt and log hashes and all 2,618 recorded input hashes matched `78a3ae5`.
- Selection: latest stable Swagger version per listed service, or latest preview if no stable exists; root documents with paths in that version folder. Shared-only files without paths, such as BotService's `privatelinks.json`, are not separate root documents. Service Fabric contributes two documents.
- TypeSpec checks declarations without per-version projection, while selected Swagger documents cover one version per service. Some documents are not marked TypeSpec-generated. Version-matched and suppression-inclusive parity are not claimed.
- Per-project receipts and detailed run metadata are retained in local validation storage, not committed to the PR. [Case evidence](cases.md) links pinned public TypeSpec and Swagger declarations.

The PR remains draft; all one-sided gaps are accounted for and tracked in #6301, #6303, #6304, and #6305.