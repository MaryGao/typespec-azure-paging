# Resource envelope schema — public ARM coverage

**Status: incomplete.** Snapshot 2026-12-14T07:25:57.868Z. This is an enablement-phase evidence report, not an enablement change or approved parity claim. It replaces neither the full eligible-population requirement in [#6355](https://github.com/Azure/typespec-azure/issues/6355) nor its parent [#6344](https://github.com/Azure/typespec-azure/issues/6344).

## Gap disposition

| Disposition | Swagger observed cases | TypeSpec observed cases | Evidence / next check |
| --- | ---: | ---: | --- |
| Swagger false positives | 2 | 0 | [Resource Health collection/operation wrappers](cases.md#resource-health-three-reproduced-swagger-identity-findings) |
| Policy unresolved | 1 | 0 | Resource Health `current` status singleton: confirm ARM policy |
| Provisional direction; comparison still needs investigation | 0 | 0 | Verify candidate mapping, exact model/route/scope, selected Swagger version, and suppression |
| Possible overlap; not a confirmed match | 0 | 0 | Match actual property behavior, resource identity, and contract rather than project counts |
| Counterpart unassessed; direction unknown | 0 | 0 | Do not interpret a missing, failed, or unrun counterpart as zero |

**Unresolved observed cases:** 1 Swagger and 0 TypeSpec. This includes observed findings whose counterpart is unassessed; it does not include unassessed inputs with no observation. Only the directly investigated Resource Health targets are assigned a bounded disposition here. A count of additional confirmed migration defects is not established. See the [case evidence](cases.md) and [diagnostic ledger](diagnostic-ledger.csv).

## Scope and run

Specs: [`9996ffa6a62e665a11e5acb40beee696ab46c5b5`](https://github.com/Azure/azure-rest-api-specs/tree/9996ffa6a62e665a11e5acb40beee696ab46c5b5). Candidate: [merged #6164](https://github.com/Azure/typespec-azure/pull/6164), source `60dc16ca36e463713ef2b3f69d4f5280edb92584`, isolated ARM development build on core `123e997958ced3b632caa0a4486e306d1487ca82`. See [inventory rules, exact artifact hash, validator pins, controls and reuse checks](scope.md). Only inventory/dependencies were reused; no previously observed diagnostics were attributed to the fresh run. TypeSpec ran on declarations with source suppressions retained. AutoRest ran explicit documents without README directives. This is not suppression-inclusive or version-matched parity evidence.

| Candidate input | Inventory | Assessed | Failed | Unrun |
| --- | ---: | ---: | ---: | ---: |
| Provisional ARM TypeSpec projects | 497 | 161 | 0 | 336 |
| Eligibility-uncertain TypeSpec entrypoints (separate) | 14 | 0 | 3 | 11 |
| Path-bearing Swagger roots (including unmapped) | 1046 | 1 | 0 | 1045 |

1 provisional project mappings had TypeSpec and all their inferred roots assessed; 496 did not. 296 Swagger roots lack an inferred TypeSpec mapping, irrespective of validator outcome. Mapping and API-version correspondence are not generally proven. Resource Health was verified at the named route/model boundary in [case evidence](cases.md), not through a complete version projection. The selection audit also retains alternate config and non-root reference candidates.

## Diagnostic reconciliation

| Measure | Swagger | TypeSpec |
| --- | ---: | ---: |
| Raw target diagnostics from assessed executions | 3 | 0 |
| Grouped observed targets | 3 | 0 |
| Targets on failed runs (not counted above) | 0 | 0 |

Signed raw difference (Swagger minus TypeSpec): **3**; it is not a gap count. Swagger grouping uses source document, rule and exact JSON target, preserving the API version. TypeSpec groups by project, declaration location and behavior. Swagger raw emissions from secondary documents: 0; unattributed: 0. No unverified overlaps were counted as shared cases.

## Function-level coverage

| Original Swagger member | Native behavior verified | Comparison limit |
| --- | --- | --- |
| `RequiredPropertiesMissingInResourceModel` | Registered non-virtual models are checked for inherited JSON `name`, `id`, and `type` with read-only visibility. Positive and compliant controls passed; the native probe explains the current Resource Health findings. | Swagger association includes successful GET/list/body candidates beyond registered ARM resources. A response-shaped path or model is not policy evidence. |
| `AzureResourceTagsSchema` | If a registered non-virtual resource envelope has `tags`, its indexer must have string-valued types; positive and compliant checks passed on both validator runtimes. | Swagger uses a separate ARM resource discovery path and tests schema `additionalProperties.type`. Controls are not evidence of population-wide parity. |

Next: close the remaining run and receipt gaps, verify root eligibility/README tags and emitted version mappings, and assess non-wrapper cases with HTTP contract, direct resolver decisions, and independent ARM policy evidence. See the [standalone workflow improvement](scope.md#missing-step-in-the-full-report-workflow).
