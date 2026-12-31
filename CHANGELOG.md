# Changelog

All notable changes to `sourcemap` (`Blood-Libs/sourcemap`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Base64 VLQ Codec (`vlq.blood`):** static 256-byte `B64_DECODE: [i8; 256]` and 64-byte
  `B64_ENCODE: [u8; 64]`, 1-byte/2-byte fast paths, `i64` and ECMA-426 `i32`/`u32` VLQ
  decoders and encoders with strict shift/overflow protection, proved allocation-free via
  `@budget(max_heap_allocs: 0)`.
- **Streaming Zero-AST Source Map v3 Decoder (`decoder.blood`):** anti-XSSI header stripping
  (`)]}'\n`), strict `"version": 3` enforcement, zero-copy `mappings` scanning, `file`,
  `sourceRoot`, `sources`, `sourcesContent`, `names`, TC39 `rangeMappings`, `ignoreList` and
  legacy `x_google_ignoreList`, Sentry `debugId` / `debug_id`, `sections` (including nested
  indices), `decode_data_url`, and `is_sourcemap_slice`.
- **Core Types & Fast Lookup (`types.blood`):** compact `@derive(Copy)` `RawToken` with
  `NO_ID = std.u32.MAX`, O(1)+O(log K) `line_starts` index with automatic global binary-search
  fallback preserving exact `greatest_lower_bound` parity, `SourceMap`, `SourceMapIndex`,
  `DecodedMap`, `flatten()`, `rewrite()`, `adjust_mappings()`, `find_common_prefix()`, and
  `make_relative_path()`.
- **`SourceView` (`sourceview.blood`):** bit-packed line-end index (`\n`, `\r\n`, `\r`),
  JavaScript UTF-16 column slicing (`get_line_slice`), JS identifier tokenization,
  `get_original_function_name()`, and `locate_sourcemap_reference()`.
- **Builder & Canonical Serializer (`builder.blood`, `encoder.blood`):** `SourceMapBuilder`
  with `(name, contents)` source deduplication and name deduplication, delta-encoded VLQ
  `write_mappings`, `rangeMappings` bitfield encoding, `to_writer`, `to_json_bytes`,
  `to_json_str`, and `to_data_url`.
- **Test Suite (`vlq_tests.blood`, `sourcemap_tests.blood`, `property_tests.blood`):**
  29 tests covering ECMA-426 vectors, VLQ overflow/truncation/zero-alloc budget, upstream
  `rust-sourcemap` parity cases, `std.Tape` builder-JSON round-trips + linear oracle checks,
  and malformed-byte fuzzing.
