# `cel` — Google Common Expression Language (CEL) for Blood `v0.0.26`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/cel/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/cel/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/cel@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/cel/](https://blood-libs.github.io/cel/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.666 ms | 5.815 ms | **Blood 3.49× faster** |
| WASM32 `Oz` gz | 264.9 KiB | 493.5 KiB | -46% |
| Native ELF / RSS | 1165.8 KiB / 2764 KiB | 2919.2 KiB / 5060 KiB | -60% ELF |
| LLVM Tests | 29/29 passed (3.98s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A pure, non-Turing-complete Google Common Expression Language (CEL) parser and evaluator
written idiomatically in Blood `v0.0.26`, ported from [`cel-rust/cel-rust`](https://github.com/cel-rust/cel-rust)
and aligned with the official [`cel-spec`](https://github.com/cel-expr/cel-spec).

## Highlights

- **Pure & zero-capability (`caps: []`, `0 unsafe`):** No filesystem, network, OS, FFI, or `std.Unsafe`. Runs identically on native, the Blood BIR VM, and `wasm32-unknown-unknown`.
- **Non-Turing-complete with hard budgets:**
  - Parse-time limits via `ParserOptions` (`max_recursion_depth`, `max_expression_nodes`).
  - Eval-time limits via `EvalLimits` (`max_steps`, `max_iterations`, `max_depth`). Budget violations are fatal and **cannot** be absorbed by `|| true` or `&& false`.
- **HashDoS-safe maps & contexts:** Backed by `std.SecureMap` (SipHash-1-3), with optional caller-supplied entropy via `Context.with_seed` and `CelMap.with_key`.
- **Algebraic extensibility without stored closures:** Custom global, namespaced (`math.clamp`), and receiver (`tag.shout()`) functions are plugged in via Blood's `service CelExtensions` / `layer` + `provide`.
- **Linear-time regex `matches()`:** Powered by Blood's official `pkg/regex` (`BudgetMode.Runtime`), safe against catastrophic backtracking.
- **Overflow-safe arithmetic:** `i64`/`u64` arithmetic and `Timestamp`/`Duration` math use checked operations and return typed `ExecError.Overflow` / `DivisionByZero` / `RemainderByZero` errors instead of trapping.

## Installation

Add `cel` as a Git dependency in your `package.blood` (replace the URL/rev with your local or hosted mirror):

```blood
Package {
    name: "my-policy-engine",
    version: "0.1.0",
    caps: [],
    deps: [
        Dep { name: "cel", source: .Git { url: "https://github.com/Blood-Libs/cel.git", tag: "v0.2.0" } },
    ],
}
```

Then lock dependencies:

```sh
blood pkg lock
```

## Quick Start

### 1. Compile once, execute many times

```blood
namespace my_app

pub fn check_access(ctx: cel.Context) -> bool fails { cel.CelError } {
    let policy: cel.Program = try {
        cel.compile(
            "auth.claims.email_verified && request.time - resource.created_at < duration('24h') && ('admin' in auth.roles || request.method == 'GET')"
        )?
    } catch {
        e => fail cel.CelError.Parse(move e),
    }

    let result: cel.Value = try {
        policy.execute(ctx)?
    } catch {
        e => fail cel.CelError.Exec(move e),
    }

    result == cel.Value.Bool(true)
}
```

### 2. One-shot evaluation & typed context values

```blood
let ctx: cel.Context = cel.Context.new()
ctx.set_string("env", "prod")
ctx.set_int("retries", 3)
ctx.set_list("tags", [cel.Value.String("core"), cel.Value.String("edge")])

let allowed: cel.Value = cel.eval("env == 'prod' && retries <= 5 && 'core' in tags", ctx)?
```

### 3. Custom host functions via `service CelExtensions`

No function pointers or captured closures in structs—define a `layer` for `cel.CelExtensions` and `provide` it around `execute_with_extensions` / `eval_with_extensions`:

```blood
priv layer MathExt: cel.CelExtensions {
    fn call_global(name: str, args: [cel.Value]) -> cel.ExtOutcome fails { cel.ExecError } {
        if name == "math.clamp" && args.len == 3 {
            match (args[0], args[1], args[2]) {
                (.Int(v), .Int(lo), .Int(hi)) => {
                    let clamped: i64 = if v < lo { lo } else if v > hi { hi } else { v }
                    return cel.ExtOutcome.Handled(cel.Value.Int(clamped))
                },
                _ => fail cel.ExecError.function_error("math.clamp", "expected three ints"),
            }
        }
        cel.ExtOutcome.NotFound
    }

    fn call_member(target: cel.Value, name: str, args: [cel.Value]) -> cel.ExtOutcome fails { cel.ExecError } {
        if name == "shout" && args.len == 0 {
            if target is .String(s) {
                return cel.ExtOutcome.Handled(cel.Value.String("${s}!!!"))
            }
        }
        cel.ExtOutcome.NotFound
    }
}

pub fn run_with_ext(ctx: cel.Context) -> cel.Value fails { cel.CelError } {
    provide { MathExt } {
        cel.eval_with_extensions("math.clamp(score, 0, 100) >= 50 && tag.shout() == 'ok!!!'", ctx)?
    }
}
```

### 4. Static inspection & execution budgets

```blood
let prog: cel.Program = cel.compile("size(items) > 0 && items.all(x, x > threshold)")?
let refs: cel.ProgramReferences = prog.references()
// refs.has_variable("items") == true
// refs.has_variable("threshold") == true
// refs.has_variable("x") == false (bound comprehension variable)
// refs.has_function("size") == true

let ctx: cel.Context = cel.Context.new()
ctx.set_limits(cel.EvalLimits { max_steps: 5000, max_iterations: 256, max_depth: 32 })
```

## Module Layout

| File | Responsibility |
| --- | --- |
| `error.blood` | `ParseError`, `ParseErrors`, `ExecError` (with `is_fatal()`), `CelError` |
| `time.blood` | `Timestamp` (`0001..9999`), `Duration` (`±315576000000.999999999s`), RFC 3339, exact base-10^9 duration parser/formatter, timezones & extractors |
| `value.blood` | `Value`, `MapKey` (`SipHash`), `CelMap` (`SecureMap`), `CelStruct`, heterogeneous `cel_eq`/`cel_cmp`, checked arithmetic |
| `ast.blood` | `Expr`, `ExprKind`, `Literal`, `ComprehensionExpr`, canonical CEL operators, `ProgramReferences` |
| `lexer.blood` | Full CEL lexer: numbers, strings/bytes (single/double/triple/raw), escapes, comments, backtick idents |
| `parser.blood` | Pratt parser with CEL precedence, balanced logical trees, negative literal folding, standard macro expansion, recursion/node limits |
| `context.blood` | `Context`, `EvalLimits`, `ExtOutcome`, `service CelExtensions` + `layer CelExtensions.None` |
| `stdlib.blood` | `size`, `contains`, `startsWith`, `endsWith`, `matches` (`pkg/regex`), conversions, type constants, timestamp/duration extractors |
| `eval.blood` | AST evaluator with 3-valued logic & error absorption, deferred comprehension errors, container/qualified resolution, budgets |
| `cel.blood` | Public facade: `Program`, `compile`, `compile_with`, `eval`, `eval_with_extensions` |
| `*_tests.blood` | 25 test suites (`lexer_parser_tests`, `eval_logic_math_tests`, `macros_stdlib_time_tests`) |

## Parity & Coverage vs `cel-rust` / `cel-spec`

| Area | Status | Notes |
| --- | --- | --- |
| **Lexer** | Complete | Decimal & hex `int`, `u`/`U` `uint`, floats (`.5`, `1e-3`, `2E+3`), `'...'`, `"..."`, `'''...'''`, `"""..."""`, `r`/`R` raw, `b`/`B`/`rb`/`br` bytes, full CEL escapes (UTF-8 `\x`/`\ooo`/`\u`/`\U` in strings vs raw bytes in `b"..."`), `//` comments, CRLF normalization, opt-in backtick escaped idents, reserved keyword rejection. |
| **Parser & AST** | Complete | Pratt parser matching exact CEL precedence (`?:`, `||`, `&&`, `== != < <= > >= in`, `+ -`, `* / %`, unary `! -`, `.field`, `a[b]`, global/receiver calls, list/map/struct literals, trailing commas, `-9223372036854775808` folding, unary collapse, configurable recursion & node limits). |
| **Standard Macros** | Complete | `has(e.f)`, `all(x, p)`, `exists(x, p)`, `exists_one(x, p)` / `existsOne(x, p)`, `map(x, t)` & `map(x, p, t)`, `filter(x, p)`, `cel.bind(v, init, expr)`. Nested comprehensions, `.x` absolute ident escape, deferred error absorption in `all`/`exists`, strict evaluation in `exists_one`. |
| **Values & Math** | Complete | `Null`, `Bool`, `Int`, `UInt`, `Float`, `String`, `Bytes`, `List`, `Map`, `Struct`, `Timestamp`, `Duration`, `Type`. Checked `i64`/`u64` arithmetic (no traps), IEEE-754 `NaN`/`Inf`, CEL heterogeneous `==`/`!=`/`<`/`<=`/`>`/`>=` & lossless numeric map key lookup, duplicate map key detection. |
| **Logic Semantics** | Complete | 3-valued CEL `&&` / `||` short-circuiting and left-error/wrong-type absorption when right yields the absorbing boolean; fatal budget errors never absorbed. |
| **Standard Library** | Complete | `size`, `contains`, `startsWith`, `endsWith`, `matches` (both global and receiver via `pkg/regex`), `int`, `uint`, `double`, `string`, `bytes`, `bool`, `type`, `dyn`, `timestamp`, `duration`, built-in type constants (`int`..`type`, `null_type`, `google.protobuf.Timestamp`, `google.protobuf.Duration`). |
| **Timestamps & Durations** | Complete (core) | Full `0001..9999` timestamp range and `±10,000` year duration range; exact decimal-to-nanosecond duration parsing (zero f64 drift, `ns`/`us`/`µs`/`ms`/`s`/`m`/`h`, scientific notation, signed components); RFC 3339 parsing/formatting; checked `+`/`-` arithmetic; all 10 timestamp extractors (UTC, fixed offsets `±HH:MM`/`HH:MM`, and built-in IANA table) + all 4 duration extractors. |
| **Context & Extensibility** | Complete | `Context` variables (`SecureMap`), container namespace prefix (`set_container`), `set_error_on_duplicate_map_keys`, `EvalLimits`, `Program` compile-once/execute-many, `Program.references()`, custom functions/methods via `service CelExtensions`. |

### Known Limitations / Phase 2

1. **Optional syntax & `cel.opt` (`e.?field`, `m[?k]`, `[?x]`):** Not enabled yet; planned for Phase 2.
2. **Two-variable comprehensions (`all(i, v, p)`, `map(k, v, t)`):** Standard 1-variable CEL macros are fully implemented; CEL v2 two-variable comprehension extensions are deferred to Phase 2.
3. **Protobuf wire reflection:** Struct literals (`pkg.Msg{field: val}`) and `google.protobuf.{Timestamp,Duration}` are supported natively, but binary protobuf descriptors / `google.protobuf.Any` unpacking are out of scope for this zero-dependency core.
4. **IANA Timezone Database:** Fixed offsets (`Z`, `UTC`, `GMT`, `±HH:MM`, `HH:MM`) work universally, and a pure-Blood built-in table covers major global zones (including US & EU DST rules for `America/New_York`, `America/Chicago`, `America/Denver`, `America/Los_Angeles`, `Europe/London`, `Europe/Berlin`, `Europe/Paris`, `America/Sao_Paulo`, `Asia/Tokyo`, `Asia/Kolkata`, `Asia/Shanghai`, `Australia/Sydney`, etc.). Arbitrary obscure/historical TZDB zones require a full TZif database in Phase 2.
5. **Optional extension libraries (`strings.*`, `math.*`, `sets.*`, `encoders.*`):** Not bundled into the default stdlib; hosts can supply any subset cleanly via a `layer` implementing `service CelExtensions`.

## Running Checks, Tests, and Lint

Blood `v0.0.26` requires `BLOOD_DB` and `BLOOD_PKG_CACHE` to point outside the package directory:

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `cel-rust/cel-rust` 0.16.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4899110383177890573`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Compile 12 realistic authorization CEL expressions (`all`/`exists`/`filter`/`map`, `matches` regex, lists/maps, arithmetic, ternaries) and evaluate all 12 across 150 contexts (1,800 evaluations).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.666 ms/call | 5.815 ms/call | **Blood 3.49× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `4.333 ms` → **`1.666 ms`** | — | **2.60× faster** (2.82× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2764 KiB | 5060 KiB | -45% |
| **Native ELF binary** (stripped release) | 1165.8 KiB | 2919.2 KiB | -60% |
| **Release build time** (cold) | 6.6s | 16.5s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 3.698 ms/call | 10.977 ms/call | **Blood 2.97× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 935.9 KiB / **340.9 KiB** | 1918.8 KiB / 584.4 KiB | -42% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 611.5 KiB / **264.9 KiB** | 1386.8 KiB / 493.5 KiB | -46% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=29 executed=29 passed=29 failed=0 skipped=0 refused=0` (3.98s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, comprehension/evaluator optimizations and compiled-regex caching delivered a **2.60× speedup** (`4.333 ms` → `1.666 ms`), putting Blood **3.49× faster natively** and **2.97× faster in WASM32**, with 45% lower RSS, 60% smaller ELF, and 46% smaller `Oz` gzipped WASM. (Rust `chrono` feature disabled to keep Rust freestanding in WASM32; workload uses non-timestamp expressions.)
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution to `cel-rust/cel-rust` (`Copyright (c) 2022 Tom Forbes and Contributors`) and Google's `cel-spec`.
