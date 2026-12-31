# NOTICE

`sourcemap` (`Blood-Libs/sourcemap`) is an independent, clean-room pure Blood
implementation of ECMA-426 / Source Map Revision 3, designed for behavioral
parity with Sentry's `rust-sourcemap` crate (`sourcemap` `9.3.2`).

## Upstream Reference Studied

- **Project:** `rust-sourcemap` (`getsentry/rust-sourcemap`)
- **Repository:** <https://github.com/getsentry/rust-sourcemap>
- **Commit SHA studied:** `d861a07c4b2bf2e57eea9d6b9a2b9d218fc9121d` (v9.3.2)
- **Original Authors / Copyright:** Copyright (c) 2016 by Armin Ronacher and Sentry contributors (`Sentry <hello@sentry.io>`)
- **Original License:** BSD-3-Clause
- **Specifications studied:**
  - ECMA-426: Source Map Format Specification (Source Map Revision 3)
  - TC39 Range Mappings proposal (`rangeMappings`)
  - Sentry Debug ID RFC (`debugId` / legacy `debug_id`)
  - Chrome / ECMA-426 Ignore List (`ignoreList` / legacy `x_google_ignoreList`)
  - `src/{vlq.rs,decoder/mod.rs,encoder/mod.rs,types/mod.rs,types/index.rs,types/token.rs,types/source.rs,sourceview.rs,builder.rs,detector.rs,utils.rs,js_identifiers.rs,errors.rs}`
  - `tests/{test_decoder.rs,test_regular.rs,test_index.rs,test_encoder.rs,test_builder.rs,test_detector.rs}`

This repository contains no code copied verbatim from `getsentry/rust-sourcemap`;
all Blood source files are original implementations written in pure Blood (`caps: []`,
`0 unsafe`) and are licensed under the BSD-3-Clause License (see `LICENSE`).
