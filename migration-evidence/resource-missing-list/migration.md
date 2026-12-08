# ARM resource list migration

## Status

The LIST rule is an initial draft. No paired Swagger/TypeSpec comparison has run:
Swagger-only and TypeSpec-only cases, counts, and dispositions are unassessed.
A real-spec pilot has not been approved.

## Scope

- Swagger rules: `NestedResourcesMustHaveListOperation`, `TopLevelResourcesListByResourceGroup`, and `TopLevelResourcesListBySubscription`.
- TypeSpec rule: `@azure-tools/typespec-azure-resource-manager/resource-missing-list`.
- [Design](https://github.com/Azure/typespec-azure/issues/6187#issuecomment-7505872910).
- [Implementation branch](https://github.com/MaryGao/typespec-azure-paging/tree/feat/resource-missing-list).

The rule requires a list at the resource's containing or immediate parent scope,
including each extension scope and singletons. An additional subscription-wide list
for every resource-group resource is deferred. Resources without a resolvable read
or create identity, or an inferable collection path, are not assessed.

The existing PUT/PATCH migration report does not assess LIST.
