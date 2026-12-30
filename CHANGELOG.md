# Changelog

All notable changes to `cel` (Blood) are documented in this file.

## [0.2.0] - 2026-12-30

### Performance

Evaluator, comprehension, map hashing, and regex optimization pass preserving 100% public API compatibility, CEL spec semantics, `caps: []`, and `0 unsafe`:

- **Compile-time constant regex caching (`cel.blood`, `stdlib.blood`, `eval.blood`):**
  - Precompiles constant literal patterns passed to `matches()` once during `compile`/`compile_with` into `Program.regex_cache`, avoiding repeated `regex.Matcher.compile` work across executions while preserving runtime `ExecError.FunctionError` semantics for invalid patterns.
- **Zero-copy identifier, field select, `in`, index, and `size` paths (`eval.blood`, `context.blood`, `ast.blood`):**
  - Added `Context.has_dotted_vars` tracking and `context_container_view` to unlock zero-copy `eval_select` (`a.b`, `a.b.c`, `has(...)`) via `view` borrows without cloning intermediate `CelMap`/`CelStruct` containers or allocating `qualified_segments`/`container_candidates` vectors.
  - Eliminated `container_candidates` allocation in `resolve_ident` when `container` is empty.
  - Rewrote `Expr.qualified_segments` to walk AST views recursively with in-place reversal instead of deep-cloning the AST subtree.
  - Borrowed unshadowed `Context` lists/maps directly in `OP_IN`, `OP_INDEX`, global `size()`, and receiver `.size()`, and bypassed `eval_args: Vec<Value>` allocation and `CelExtensions` namespace probing on hot stdlib calls (`size`, `matches`, `contains`, `startsWith`, `endsWith`) when executing via `Program.execute`.
- **O(N) list-builder comprehensions & zero-copy range iteration (`eval.blood`):**
  - Added a fast path for standard `filter`/`map` list-building comprehensions that pushes directly into a single pre-sized `Vec<Value>` instead of O(N²) `@result + [elem]` list cloning, while preserving `max_steps`/`max_iterations` budgets.
  - Borrowed unshadowed `Context` list ranges directly via view in `eval_comprehension`, eliminating upfront `Vec<Value>` cloning (especially beneficial for short-circuiting `all`/`exists`).
- **Stack-buffered `MapKey` hashing & ASCII string sizing (`value.blood`, `stdlib.blood`):**
  - Replaced heap `std.bytes.Bytes` allocations in `MapKey.sip_hash` with stack `[u8; 9]` for `Int`/`UInt` and stack `[u8; 64]` for `String` keys up to 63 bytes.
  - Added an `std.text.is_ascii` fast path in `size_of_value(.String)` avoiding UTF-8 scalar iteration for ASCII strings.

### Infrastructure & Tests

- Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, `blood test --engine vm`, `blood test --engine native`, `blood lint`, and purity checks (`caps: []`, `0 unsafe`).
- Added `perf_fastpath_tests.blood` covering nested/dotted/container select, precompiled regex caching and invalid-pattern runtime errors, O(N) comprehension builders with iteration budgets, zero-copy `in`/`index`/`size`, stack-buffered `MapKey` hashing, and `CelExtensions`.

## [0.1.0] - 2026-12-29

- Initial pure-Blood (`caps: []`, `0 unsafe`) CEL parser and interpreter for Blood `v0.0.26`: lexer, Pratt/recursive-descent parser, macro expansion (`has`, `all`, `exists`, `exists_one`, `map`, `filter`, `cel.bind`), spec-compliant short-circuit and error absorption, HashDoS-safe `CelMap`/`CelStruct`, RFC 3339 timestamps & durations, `regex` `matches()`, `service CelExtensions`, resource budgets (`EvalLimits`), and 25 test suites.
