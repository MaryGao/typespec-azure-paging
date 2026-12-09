# ARM resource LIST migration

## One-sided observations

**2 Swagger-only and 18 TypeSpec-only** after matching 5 shared contracts. These are not all rule bugs. [Case evidence, next checks, and project inventory](./cases.md).

| Disposition                           | Swagger-only | TypeSpec-only |
| ------------------------------------- | -----------: | ------------: |
| Intentional policy difference         |            1 |             4 |
| TypeSpec issue                        |            0 |             2 |
| Needs investigation                   |            1 |            12 |
| Swagger false positive or known issue |            0 |             0 |

Three TypeSpec-only cases have lifecycle operations absent from the chosen Swagger version. They remain in **Needs investigation**; a version mismatch is not evidence that the declaration-view rule is incorrect. The Recovery Services certificate warnings share a path but target different resource identities; they remain separate pending review.

## Scope and coverage

- [Implementation PR #6258](https://github.com/Azure/typespec-azure/pull/6258), [design](https://github.com/Azure/typespec-azure/issues/6187#issuecomment-7505872910), candidate `6fe67492e61d604739a9161b1ec3764ede73fc37`, core `c2b1bf62972de761df5aefe4337d611dc5e25c34`, built LIST module SHA-256 `a179d3bcd4bbbe3005d97591d1530b3690a5394a6d82276a4033a37fad3bc59c`.
- Public [specs main revision](https://github.com/Azure/azure-rest-api-specs/commit/f6c215fb612de6a85e634023c7816be0ae80acfb), [pinned suitable-services list](https://github.com/markcowl/azure-rest-api-specs/blob/30a602e9e17f834fb9de6c3f500dbc1a5f2447cb/documentation/typespec-arm-resource-data/Report_20261106/provisioning-validation-services.md#services-suitable-for-validation). All **56 of 56** projects and **58 of 58** selected Swagger documents assessed; none unassessed. Latest stable per mapped project, otherwise latest preview; all root Swagger documents in that selected directory. This is not a full public population or enablement run.
- TypeSpec: Node 26.5.0, compiler 1.18.1, checked-in declaration view with only `@azure-tools/typespec-azure-resource-manager/resource-missing-list` enabled, no emit, source suppressions retained. The candidate remains default-off.
- Swagger: Node 24.20.0, AutoRest 3.8.0, `@microsoft.azure/openapi-validator` 2.2.4, validator core 1.0.7, rulesets 2.2.6. ARM validation, README suppressions not applied. **57** historical per-document results reused after verifying referenced input hashes, command/runtime identity, completion, log hashes and activation of all three rules; **1** document run fresh. The Bot Service receipt validated two related documents and neither produced a LIST finding.

## Diagnostic reconciliation

| Observation           | Swagger | TypeSpec |
| --------------------- | ------: | -------: |
| Raw diagnostics       |       7 |       23 |
| Shared contract cases |       5 |        5 |
| One-sided cases       |       2 |       18 |
| Grouped total         |       7 |       23 |

Signed raw difference (Swagger minus TypeSpec): **−16**. Shared cases match on project, actual instance GET route and response resource identity at a represented Swagger version. The TypeSpec run is unprojected; this is not a claim of per-version or suppression-equivalent parity.

## Behavior coverage

| Swagger rule                           | Observed findings | TypeSpec outcome                                                                                                                                  |
| -------------------------------------- | ----------------: | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NestedResourcesMustHaveListOperation` |                 7 | Five shared child contracts. The candidate checks the exact parent collection path rather than accepting a LIST for the same model elsewhere.     |
| `TopLevelResourcesListByResourceGroup` |                 0 | The candidate checks the required collection path for resource-group instances.                                                                   |
| `TopLevelResourcesListBySubscription`  |                 0 | The candidate checks subscription-scoped instance paths, but does not require an additional subscription-wide LIST for a resource-group instance. |

[Microsoft.Edge Site Manager](https://github.com/Azure/azure-rest-api-specs/blob/f6c215fb612de6a85e634023c7816be0ae80acfb/specification/edge/resource-manager/Microsoft.Edge/sites/main.tsp) had zero warnings on both sides. The candidate resolved one Site shape into independent resource-group, subscription and service-group instance routes, each with a matching registered GET. The App Service Site/deployment-slots case is not in this population and was not validated here.
