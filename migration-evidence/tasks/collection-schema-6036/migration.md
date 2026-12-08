# GetCollectionResponseSchema migration

## Gap analysis

Swagger-only and TypeSpec-only cases are **unassessed**. No real-spec comparison has been run for this candidate; no parity or coverage counts are claimed.

## Scope

- Swagger: [`GetCollectionResponseSchema`](https://github.com/Azure/azure-openapi-validator/blob/405e6f094fa8280e05af23327845f6202a8edc65/packages/rulesets/src/native/legacyRules/GetCollectionResponseSchema.ts).
- TypeSpec: existing `@azure-tools/typespec-azure-resource-manager/arm-resource-operation-response`.
- Candidate: [`c03cacd`](https://github.com/MaryGao/typespec-azure-paging/commit/c03cacd0f9baa21e2a803b884863fcff7e58f83a), based on Azure/typespec-azure `1fc57883c9497c5ecef2d4ca8b0ee1adf258e8e8`.
- The existing rule is enabled in the ARM ruleset. This candidate adds checks for registered GET resource LISTs exposed as unassociated provider operations when their resource model also has a resolved resource record. Explicit REST and ARM actions are excluded from these new checks.

## Known differences and limits

Swagger compares the collection `value` array's item definition with the individual GET response. Following [the agreed TypeSpec approach](https://github.com/Azure/typespec-azure/issues/6053#issuecomment-6839330986), the existing rule compares LIST items with the registered resource model instead. Collection envelope validation belongs to `list-response-envelope`.

The candidate does not infer a LIST from a generic action and does not check LIST-only resource models for which the resolver produces no resource record. Multi-scope association, action encoding, Swagger discovery differences, and real-spec impact remain to be assessed.

## Integration regression investigation

The [previous integration run](https://github.com/Azure/typespec-azure/actions/runs/47987784885/job/147224837476) failed with four candidate-only warnings. Targeted recompilation against specs commit [`dc6d6b20`](https://github.com/Azure/azure-rest-api-specs/commit/dc6d6b20eef61d11208d2ea9925f66e37f5f4a0c) compared the parent rule, the original candidate, and the refined candidate. Three warnings were for a POST operation or explicitly marked actions and no longer occur with the refinement.

The remaining warning is `MetricAlertResources.listByName`, a legacy LIST registration for `MetricAlertResource` that returns `MetricAlertStatus` items. [Companion PR #48807](https://github.com/Azure/azure-rest-api-specs/pull/48807) suppresses this single operation while its modeling is reviewed. The integration checks the specs repository's `typespec-next` branch, so the suppression must also reach that branch after the companion merges. Recompiling the affected project with the refined candidate and suppression emitted no errors or rule warnings. The built refined rule used in this reproduction had SHA-256 `8c5daa8041e405ce2d8bab317b25e8823cb50f63578f5120b7fac54dc597a3c9`; this targeted investigation is not a paired migration comparison.

## Next steps

Once CI succeeds, run the approved five-project paired pilot and review its gaps. Expand to the approved suitable-services population only after pilot review and approval.
