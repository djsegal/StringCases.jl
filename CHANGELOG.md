# Changelog

## 0.1.1

- `decamelize`, `underscore` and `dasherize` work on Julia 1.x. Version 0.1.0 called `matchall`, which Julia 1.0 removed (#4, #6).
- `Pkg.test("StringCases")` runs without extra packages (#5).
- The project file declares Julia 1 as the minimum version. The old `REQUIRE` file and the empty `Manifest.toml` are gone.

No function was renamed or removed.
