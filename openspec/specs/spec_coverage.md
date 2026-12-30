# Openspec Coverage Report

Generated: 2026-12-23 by `openspec-coverage` (second run, after improvements).
This file is a generated report, not a spec. It has no `## Covered Code` section and is excluded from spec counts.

## Total Score: 90 / 100 (previous run: 67)

| Category | Weight | Previous | Now |
|---|---|---|---|
| Code to Spec Coverage | 40 | 40 | 40 |
| Architecture HLA Specification | 10 | 5 | 10 |
| External Interface Specification | 10 | 8 | 9 |
| Security Specification | 10 | 0 | 9 |
| Versioning & Compatibility Specification | 10 | 8 | 10 |
| Conformance Testing Automation and Validation | 10 | 6 | 6 |
| Performance Specification | 10 | 0 | 6 |
| **Total** | **100** | **67** | **90** |

## Scope

- Specs scanned: `openspec/specs/userpreferences-plugin/spec.md` (1 spec).
- Code scanned: `plugin/UserPreferences.cpp`, `plugin/UserPreferences.h`, `plugin/Module.cpp`, `plugin/Module.h`, and test code under `Tests/`.
- Non-spec docs (`ARCHITECTURE.md`, `PRODUCT.md`, `plugin/README.md`, `Tests/README.md`) were used only as evidence. Specification-category scores are based on the content of the spec itself.
- `// Spec: <spec_name>` comments: none found in any code file, so only the `## Covered Code` signal is used.

## Code to Spec Coverage (40 / 40)

| Sub-criterion | Weight | Score | Evidence |
|---|---|---|---|
| Reference Coverage | 20 | 20 | 30 of 30 production methods and 14 of 14 test-code methods are named in Covered Code |
| Spec Existence | 10 | 10 | 1 of 1 referenced specs exists in `openspec/specs/` |
| Spec Completeness | 5 | 5 | 1 of 1 specs has Overview, Description, Requirements |
| No Orphaned Code | 5 | 5 | 0 orphaned methods |

Orphaned-code check, by file:

| File | Methods | Named in Covered Code |
|---|---|---|
| plugin/UserPreferences.cpp | 28 | 28 |
| plugin/UserPreferences.h | 2 inline (`Notification` ctor and dtor) | 2 (now listed by name; previously class-level only) |
| plugin/Module.cpp, plugin/Module.h | 0 (macro only) | listed as module registration |
| Tests/L1Tests/tests/test_UserPreferences.cpp | 6 (fixture ctor, dtor, 4 tests) | 6 |
| Tests/L1Tests/tests/test_UtilsFile.cpp | 1 | 1 (previously missing) |
| Tests/L2Tests/tests/UserPreferences_L2Test.cpp | 7 (mock ctor, fixture ctor and dtor, 2 helpers, matcher, 1 test) | 7 (helpers and fixture were previously missing) |

`MOCK_METHOD` declarations in `AsyncHandlerMock` are generated mock stubs and are not counted as methods.

## Architecture HLA Specification (10 / 10)

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of HLA spec | 3 | 3 | `Architecture / Design` section |
| Clarity of diagrams | 3 | 3 | ASCII component diagram added to the spec |
| Component/module mapping | 2 | 2 | Seven components named, each with its responsibility |
| Traceability to code | 2 | 2 | Component to code mapping table added |

## External Interface Specification (9 / 10)

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence | 3 | 3 | `External Interfaces` section present |
| Defined inputs/outputs | 3 | 3 | Table of input, output type and failure response per method |
| Documentation completeness | 2 | 1 | Spec is complete and matches the code; `plugin/README.md` was left unchanged (source files are out of scope) and still shows a `language` parameter with invalid values |
| Validation/examples | 2 | 2 | Request and response examples in the spec; L1 and L2 tests validate the interface |

## Security Specification (9 / 10)

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence | 3 | 3 | Security section with content |
| Threat model/analysis | 3 | 3 | Six threats with mitigations |
| Security requirements | 2 | 2 | New "Fixed storage location" requirement; links to format validation and UserSettings dependency |
| Validation/testing | 2 | 1 | Only the L1 `paramsMissing` test applies; no negative-format test |

## Versioning & Compatibility Specification (10 / 10)

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence | 3 | 3 | Section present |
| Versioning scheme defined | 3 | 3 | `Major.Minor.Patch` (currently 1.0.0), major version in callsign, breaking-change rule |
| Backward/forward compatibility | 2 | 2 | Legacy names and formats preserved |
| Migration/upgrade path | 2 | 2 | Migration requirements and scenarios |

## Conformance Testing Automation and Validation (6 / 10)

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence of tests | 3 | 3 | L1 (4 tests) and L2 (1 test) exist |
| Test coverage | 3 | 1 | Tests exercise 3 of 13 requirements (mapping table added to the spec) |
| Test documentation | 2 | 2 | `Tests/README.md` and spec reference to how to run |
| Validation results | 2 | 0 | No tracked results |

## Performance Specification (6 / 10)

| Sub-criterion | Weight | Score | Finding |
|---|---|---|---|
| Presence | 3 | 3 | Performance section with content |
| Defined metrics | 3 | 3 | Four measurable targets (5 ms, 20 ms, 100 ms, 10 ms) taken from `PRODUCT.md` |
| Test coverage for performance | 2 | 0 | No performance tests |
| Results & validation | 2 | 0 | No results documented |

## Missing / Mismatched Specs

- None.

## Orphaned Code

- None.

## Remaining Gaps (to reach 100)

1. Conformance test coverage (+2 to +3): add L1 tests for format validation, migration cases, file sync, fixed storage location and initialization retry.
2. Validation results (+2): record test results, for example a CI link or result summary.
3. Performance tests and results (+4): add tests or measurements for the four targets in the spec.
4. Security validation (+1): add a negative-format test for `setUILanguage`.
5. Interface documentation (+1): correct the examples in `plugin/README.md` (outside the scope of this work).

## Notes

- The performance targets are taken from `PRODUCT.md` and are not verified by tests; this is recorded as an Open Query in the spec.
- The active change `add-userpreferences-plugin-spec` still holds the earlier delta spec, which now differs from the main spec. Update the delta before archiving to avoid a conflict.
