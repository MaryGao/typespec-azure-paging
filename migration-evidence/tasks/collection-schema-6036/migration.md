# GetCollectionResponseSchema migration

## Full gap analysis

**Swagger-only: 6; TypeSpec-only: 1.** Across all 56 approved projects, three Swagger-only cases are [Storage child collections modeled as parent actions](storage-pilot.md), matching known issue [#5886](https://github.com/Azure/typespec-azure/issues/5886); one is a [Subscription Swagger false positive](full-additional-cases.md#subscription-tenant-policy); two [Service Fabric version lookups](full-additional-cases.md#service-fabric-cluster-versions) need investigation. The TypeSpec-only [MySQL LIST warning](full-additional-cases.md#mysql-flexible-server-private-link-resources) reflects the intentionally different comparison target. No confirmed shared LIST findings were observed.

| Disposition | Swagger-only | TypeSpec-only |
| --- | ---: | ---: |
| Swagger false positive | 1 | 0 |
| TypeSpec issue | 0 | 0 |
| Known issue | 3 | 0 |
| Confirmed valid finding or intentional difference | 0 | 1 |
| Needs investigation | 2 | 0 |

The cause of the three Storage results is established: the candidate does not infer a child LIST from a parent action. Whether these operations should be remodeled or handled by another explicit mapping is unresolved. Service Fabric's individual GETs return list envelopes; whether these lookups should be treated as resource LISTs is unknown. The [action-modeling issue comment](https://github.com/Azure/typespec-azure/issues/5886#issuecomment-7509185976) lists these cases and distinguishes the uncertain Service Fabric resource identity.

All seven observations have the overlapping comparison limit that TypeSpec was compiled unprojected; exact version-specific correspondence with selected Swagger was not demonstrated. Swagger README suppressions were not applied, while TypeSpec source suppressions were retained.

Raw LIST totals are 6 Swagger and 1 TypeSpec diagnostics, a Swagger-minus-TypeSpec difference of +5. Each diagnostic is counted as a separate operation case; no grouping reduces the counts. The same TypeSpec rule also emitted 24 non-LIST diagnostics, excluded from this LIST comparison. All 56 TypeSpec projects and 58 selected Swagger documents completed; no selected inputs were unassessed. Per-project working reports retain both sides and the separate non-LIST findings.

## Scope

- Swagger: [`GetCollectionResponseSchema`](https://github.com/Azure/azure-openapi-validator/blob/405e6f094fa8280e05af23327845f6202a8edc65/packages/rulesets/src/native/legacyRules/GetCollectionResponseSchema.ts).
- TypeSpec: existing `@azure-tools/typespec-azure-resource-manager/arm-resource-operation-response`.
- Candidate: [`c03cacd`](https://github.com/MaryGao/typespec-azure-paging/commit/c03cacd0f9baa21e2a803b884863fcff7e58f83a), based on Azure/typespec-azure `1fc57883c9497c5ecef2d4ca8b0ee1adf258e8e8`.
- The existing rule is enabled in the ARM ruleset. This candidate adds checks for registered GET resource LISTs exposed as unassociated provider operations when their resource model also has a resolved resource record. Explicit REST and ARM actions are excluded from these new checks.
- Population: all 56 projects in the [approved list](https://github.com/markcowl/azure-rest-api-specs/blob/30a602e9e17f834fb9de6c3f500dbc1a5f2447cb/documentation/typespec-arm-resource-data/Report_20261106/provisioning-validation-services.md#services-suitable-for-validation), using checked-in specs commit [`dc6d6b20`](https://github.com/Azure/azure-rest-api-specs/commit/dc6d6b20eef61d11208d2ea9925f66e37f5f4a0c).
- Swagger selected the latest stable version for each project, or latest preview where no stable version exists, and all root OpenAPI documents in that version folder. Selection was file-based rather than README execution, and README suppressions were not applied. AutoRest launcher `3.8.0`, core `3.10.9`, OpenAPI validator `2.2.4`, rulesets `2.2.6`, and Node `26.5.0` were used. All 58 inputs completed with the target rule active; referenced files were inventoried and hashed.
- TypeSpec compiled all 56 checked-in projects without version projection or emission, explicitly enabling the target rule and retaining source suppressions. The built candidate rule SHA-256 was `8c5daa8041e405ce2d8bab317b25e8823cb50f63578f5120b7fac54dc597a3c9`. All projects compiled without errors; per-project receipts and raw logs are retained with the working comparison reports.

## Known differences and limits

Swagger compares the collection `value` array's item definition with the individual GET response. Following [the agreed TypeSpec approach](https://github.com/Azure/typespec-azure/issues/6053#issuecomment-6839330986), the existing rule compares LIST items with the registered resource model instead. Collection envelope validation belongs to `list-response-envelope`.

The candidate does not infer a LIST from a generic action and does not check LIST-only resource models for which the resolver produces no resource record. The Storage cases demonstrate the action-encoding limitation, not population-wide parity. The Subscription case demonstrates a Swagger discovery error; the MySQL case demonstrates the different comparison targets. Broader multi-scope association remains a limitation.

## Integration regression investigation

The [previous integration run](https://github.com/Azure/typespec-azure/actions/runs/47987784885/job/147224837476) failed with four candidate-only warnings. Targeted recompilation against specs commit [`dc6d6b20`](https://github.com/Azure/azure-rest-api-specs/commit/dc6d6b20eef61d11208d2ea9925f66e37f5f4a0c) compared the parent rule, the original candidate, and the refined candidate. Three warnings were for a POST operation or explicitly marked actions and no longer occur with the refinement.

The [latest integration run](https://github.com/Azure/typespec-azure/actions/runs/48000672878/job/147254731469) failed on one remaining warning: `MetricAlertResources.listByName`, a legacy LIST registration for `MetricAlertResource` that returns `MetricAlertStatus` items. [Companion PR #48807](https://github.com/Azure/azure-rest-api-specs/pull/48807) suppresses this single operation while its modeling is reviewed. The integration checks the specs repository's `typespec-next` branch, so the suppression must also reach that branch after the companion merges. Recompiling the affected project with the refined candidate and suppression emitted no errors or rule warnings. The user authorized proceeding with the pilot despite this failure; it is not a CI pass.

## Next steps

Review the two Service Fabric lookups and the intended mapping for Storage actions. Resolve the companion dependency and rerun external integration separately. The MySQL common-type response and its example identity should be confirmed with the service owner.
