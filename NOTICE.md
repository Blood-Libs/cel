# Third-Party Notices and Attribution

This package (`cel`) is an independent, clean-room implementation of the Google Common
Expression Language (CEL) written in Blood `v0.0.26`.

## Upstream Reference Studied

- **Project:** `cel-rust`
- **Repository:** <https://github.com/cel-rust/cel-rust>
- **Commit studied:** `bf9d201c4d80292872830b5e57a5c0544d9850d9` (2026-11-28, PR #475)
- **Original License:** MIT License
- **Original Copyright:** `Copyright (c) 2022 Tom Forbes and Contributors`

The Pratt parser structure, macro expansions, runtime value semantics, duration decimal
conversion approach, and conformance test scenarios were studied from `cel-rust` and
re-implemented idiomatically in pure Blood (`caps: []`, `0 unsafe`, algebraic effects via
`service CelExtensions` and `fails { ... }`).

## Language Specification Reference

- **Specification:** Google Common Expression Language (`cel-spec`)
- **Repository:** <https://github.com/cel-expr/cel-spec>
- **License:** Apache License 2.0

## Runtime Dependency

- Official Blood package `regex` (`source: .Blood`), used exclusively for CEL `matches()`.
