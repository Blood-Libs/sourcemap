# `sourcemap` (`Blood-Libs/sourcemap`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/sourcemap/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/sourcemap/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/sourcemap@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/sourcemap/](https://blood-libs.github.io/sourcemap/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.404 ms | 0.497 ms | **Blood 1.23× faster** |
| WASM32 `Oz` gz | 32.4 KiB | 69.8 KiB | -54% |
| Native ELF / RSS | 260.1 KiB / 2708 KiB | 462.9 KiB / 2984 KiB | -44% ELF |
| LLVM Tests | 29/29 passed (1.53s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure **Blood `v0.0.26`** implementation of **ECMA-426 / Source Map Revision 3** —
Base64 VLQ codec, streaming single-pass decoder, Indexed Source Maps (`sections` + `flatten`),
O(1)+O(log K) `lookup_token`, `SourceView` (UTF-16 column slicing & function-name resolution),
`SourceMapBuilder`, `rewrite`, `adjust_mappings`, and canonical JSON serializer.

Designed for behavioral parity with Sentry's [`getsentry/rust-sourcemap`](https://github.com/getsentry/rust-sourcemap)
(`sourcemap` `9.3.2`) with **`caps: []`**, **`0 unsafe`**, **zero external dependencies**, and full
compatibility across native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).

## Features

- **Zero-Allocation Base64 VLQ Codec (`vlq.blood`)**
  - Static 256-byte `B64_DECODE: [i8; 256]` and 64-byte `B64_ENCODE: [u8; 64]` lookup tables.
  - Inline 1-byte and 2-byte fast paths covering 95%+ of real-world mapping deltas.
  - Signed/unsigned `i64` and ECMA-426 32-bit VLQ encoders & decoders with strict overflow
    protection (`shift >= 64` / `shift >= 32`), negative-zero `MIN` parity, and `@budget(max_heap_allocs: 0)` proof.
- **Streaming Zero-AST Decoder (`decoder.blood`)**
  - RFC 8259 JSON streaming parser with recursion depth limit (`64`), surrogate-pair `\uXXXX`
    decoding, and anti-XSSI prefix stripping (`)]}'\n` / `)]}...\r\n`).
  - Strict Source Map Revision 3 validation (`"version": 3`).
  - Zero-copy `mappings` scan: when `"mappings"` contains no JSON `\` escapes, VLQ segments
    are decoded directly from the input `[u8]` slice without copying.
  - Supports `file`, `sourceRoot`, `sources`, `sourcesContent`, `names`, `mappings`,
    TC39 `rangeMappings`, `ignoreList` & legacy `x_google_ignoreList`, Sentry `debugId` &
    legacy `debug_id` (camelCase precedence), and `data:application/json;...;base64,...` URLs.
- **Indexed Source Maps (`SourceMapIndex`)**
  - Parses `sections: [{ offset: { line, column }, map | url }]` (including nested indices),
    sorts sections by offset, supports direct `lookup_token(line, col)` without flattening,
    `flatten()` (adjusting line/column offsets, deduplicating `sources`/`names`, remapping
    `ignoreList`), and overflow-safe `adjust_sections_offset_rows`.
- **Compact Flat Tokens & Fast `lookup_token` (`types.blood`)**
  - `@derive(Copy)` `RawToken` using sentinel `NO_ID = std.u32.MAX` (zero `Option` overhead
    and zero per-token heap allocations).
  - Dense `line_starts: Vec<u32>` index built in O(N) for O(1) line dispatch + O(log K)
    within-line binary search, falling back automatically to global binary search when
    `dst_line > 262,144` — bit-for-bit identical to `rust-sourcemap`'s `greatest_lower_bound`.
  - Zero-allocation `Token` view with `get_dst()`, `get_src()`, `get_src_line()`, `get_src_col()`,
    `get_source_name()`, `get_name()`, `has_name()`, `is_range()`, `is_source_ignored()`.
- **`SourceView` & Detector (`sourceview.blood`)**
  - Bit-packed line-end offset table supporting `\n`, `\r\n`, and `\r`.
  - JavaScript UTF-16 column slicing (`get_line_slice`), JS identifier scanning,
    `get_original_function_name`, and `//#`/`//@ sourceMappingURL=` detection.
- **Builder, Transforms & Canonical Serializer (`builder.blood`, `encoder.blood`)**
  - `SourceMapBuilder` with `(name, contents)` source deduplication and name deduplication.
  - `SourceMap.rewrite(RewriteOptions)` and `SourceMap.adjust_mappings(adjustment)`.
  - `to_writer`, `to_json_bytes`, `to_json_str`, and `to_data_url` with exact round-trip parity.

## Installation

Add `sourcemap` as a pure Blood dependency in your `package.blood`:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    src: "."
    caps: []
    deps: [
        Dep { name: "sourcemap", caps: [] }
    ]
}
```

## Quick Start

```blood
namespace example

pub fn resolve_frame(map_bytes: [u8], line: u32, col: u32) -> Option<str> fails { sourcemap.SourceMapError } {
    let dm: sourcemap.DecodedMap = sourcemap.decode_slice(map_bytes)?
    let sm: sourcemap.SourceMap = dm.into_sourcemap()?
    let .Some(tok) = sm.lookup_token(line, col) else { return .None }
    let src: view str = tok.get_source_name() ?? "<unknown>"
    let name: view str = tok.get_name() ?? "<anonymous>"
    .Some("${src}:${tok.get_src_line()}:${tok.get_src_col()} (${name})")
}
```

Building and serializing a source map:

```blood
namespace example

pub fn build_example() -> str {
    let b: sourcemap.SourceMapBuilder = sourcemap.SourceMapBuilder.new(.Some("bundle.min.js"))
    b.set_source_root(.Some("/app"))
    let src_id: u32 = b.add_source(.Some("src/index.ts"), .Some("export function add(a, b) { return a + b }\n"))
    let name_id: u32 = b.add_name("add")
    let _ = b.add_raw(0u32, 0u32, 0u32, 16u32, .Some(src_id), .Some(name_id), false)
    let sm: sourcemap.SourceMap = b.into_sourcemap()
    sm.to_json_str()
}
```

## Parity & Coverage vs `getsentry/rust-sourcemap` (`9.3.2`)

| Area | `sourcemap` (Blood v0.1.0) | `rust-sourcemap` (`9.3.2`) |
|---|---|---|
| Base64 VLQ encode/decode (`i32` & `i64`, overflow checks, `B` -> `MIN`) | Full (`@budget(max_heap_allocs: 0)`) | Full (`i32`/`u32`) |
| Source Map v3 JSON decode & anti-XSSI `)]}'` header stripping | Full (strict `version == 3`) | Full (`version` optional) |
| `file`, `sourceRoot` prefixing, `sources`, `sourcesContent`, `names` | Full parity | Full |
| `ignoreList` & legacy `x_google_ignoreList` | Full (`ignoreList` + `x_google_ignoreList`) | `ignoreList` |
| `debugId` & legacy `debug_id` (camelCase precedence & serialization) | Full parity (`DebugId`) | Full (`debugid::DebugId`) |
| TC39 `rangeMappings` decode, `lookup_token` offset & encode | Full parity | Full |
| `lookup_token(line, col)` (`greatest_lower_bound` semantics) | Full parity (O(1) + O(log K) `line_starts`) | Full (O(log N)) |
| `SourceMapIndex` (`sections`), direct `lookup_token`, `flatten()`, `adjust_sections_offset_rows` | Full parity (incl. nested indices) | Full |
| `SourceView` (`get_line`, UTF-16 `get_line_slice`, `get_original_function_name`) | Full (ASCII + broad Unicode JS ID ranges) | Full (`unicode-id-start`) |
| `SourceMapBuilder`, `rewrite`, `adjust_mappings`, `to_writer`, `to_data_url`, `decode_data_url` | Full parity | Full |
| `locate_sourcemap_reference`, `is_sourcemap_slice`, `make_relative_path`, `find_common_prefix` | Full parity | Full |
| ECMA-426 Scopes proposal (`scopes`/`ranges`), React Native RAM bundles, Hermes `x_facebook_sources`, local FS loading | Not included in v0.1.0 (pure `caps: []` core; planned for future phase) | Included (RAM bundles behind `ram_bundle` feature) |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

All 29 tests (unit, upstream parity, `@budget(max_heap_allocs: 0)` VLQ proof, `std.Tape`
round-trip & lookup-oracle properties, and untrusted-byte fuzzing) pass with `0` failures
and `0` lint findings.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `sourcemap` 9.3.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`11446546762748514953`), ABBA interleaving, and `5×` liveness gates. Full harness and all 134 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 125-sourcemap Benchmark Workload (ECMA-426 / Source Map v3 Decode + Index Flatten + `lookup_token`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.404 ms/call | 0.497 ms/call | **Blood 1.23× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2708 KiB | 2984 KiB | -9% |
| **Native ELF binary** (stripped release) | 260.1 KiB | 462.9 KiB | -44% |
| **Release build time** (cold) | 3.4s | 9.6s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.568 ms/call | 0.728 ms/call | **Blood 1.28× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 131.9 KiB / **41.4 KiB** | 209.5 KiB / 84.5 KiB | -51% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 80.7 KiB / **32.4 KiB** | 159.0 KiB / 69.8 KiB | -54% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=29 executed=29 passed=29 failed=0 skipped=0 refused=0` (1.53s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.23× faster natively** (`0.404 ms` vs `0.497 ms`) and **Blood is 1.28× faster in WASM32** (-54% `Oz` gz), with `0 unsafe`, `caps: []`, -44% native ELF, and -9% Peak RSS.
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

## Credits & License

Independent clean-room pure Blood implementation conforming to ECMA-426 / Source Map
Revision 3 and designed for behavioral parity with
[`getsentry/rust-sourcemap`](https://github.com/getsentry/rust-sourcemap)
(Copyright (c) 2016 Armin Ronacher & Sentry contributors, BSD-3-Clause).

Licensed under the **BSD-3-Clause License** — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
