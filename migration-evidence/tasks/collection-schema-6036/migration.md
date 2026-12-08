# GetCollectionResponseSchema migration

## Gap analysis

Swagger-only and TypeSpec-only cases are **unassessed**. No real-spec comparison has been run for this candidate; no parity or coverage counts are claimed.

## Scope

- Swagger: [`GetCollectionResponseSchema`](https://github.com/Azure/azure-openapi-validator/blob/405e6f094fa8280e05af23327845f6202a8edc65/packages/rulesets/src/native/legacyRules/GetCollectionResponseSchema.ts).
- TypeSpec: existing `@azure-tools/typespec-azure-resource-manager/arm-resource-operation-response`.
- Candidate: [`d2f526a`](https://github.com/MaryGao/typespec-azure-paging/commit/d2f526a5e568fc18c3c12a396f3307815a5c1b0f), based on Azure/typespec-azure `1fc57883c9497c5ecef2d4ca8b0ee1adf258e8e8`.
- The existing rule is enabled in the ARM ruleset. This candidate adds checks for registered resource LISTs exposed as unassociated provider operations when their resource model also has a resolved resource record.

## Known differences and limits

Swagger compares the collection `value` array's item definition with the individual GET response. Following [the agreed TypeSpec approach](https://github.com/Azure/typespec-azure/issues/6053#issuecomment-6839330986), the existing rule compares LIST items with the registered resource model instead. Collection envelope validation belongs to `list-response-envelope`.

The candidate does not infer a LIST from a generic action and does not check LIST-only resource models for which the resolver produces no resource record. Multi-scope association, action encoding, Swagger discovery differences, and real-spec impact remain to be assessed.

## Next steps

The proposed pilot is Edge/Site and EventHub, followed, only after review and approval, by the suitable-services population. No pilot or full-population run is authorized by the draft PR alone.
