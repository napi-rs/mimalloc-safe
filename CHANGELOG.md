# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
## [0.2.1] - 2026-12-07

### Features

- Re-export libmimalloc-sys2 as `ffi` ([#134](https://github.com/napi-rs/mimalloc-safe/pull/134))
- *(sys)* Add `mi_heap_get_theap` for mimalloc v3 ([#135](https://github.com/napi-rs/mimalloc-safe/pull/135))
## [0.2.0] - 2026-12-03

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.71] - 2026-11-23

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.70] - 2026-11-09

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.69] - 2026-10-29

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.68] - 2026-10-24

### Features

- *(sys)* Add free_use_pagemap feature ([#109](https://github.com/napi-rs/mimalloc-safe/pull/109))

### Bug Fixes

- *(ci)* Locate armv7 GCC runtime when using Clang ([#111](https://github.com/napi-rs/mimalloc-safe/pull/111))

### Chore

- *(deps)* Update mimalloc3 to v3.6.0 ([#110](https://github.com/napi-rs/mimalloc-safe/pull/110))
- *(deps)* Update emnapi to v2.0.0-beta.2 ([#108](https://github.com/napi-rs/mimalloc-safe/pull/108))
- *(deps)* Update yarn to v4.18.1 ([#107](https://github.com/napi-rs/mimalloc-safe/pull/107))
- *(deps)* Update dependency @napi-rs/cli to v3.10.9 ([#103](https://github.com/napi-rs/mimalloc-safe/pull/103))
- *(deps)* Update dependency @napi-rs/cli to v3.10.9 ([#114](https://github.com/napi-rs/mimalloc-safe/pull/114))
## [0.1.67] - 2026-09-14

### Chore

- *(deps)* Update mimalloc to v2.5.2 and mimalloc3 to v3.5.2 + init fix ([#104](https://github.com/napi-rs/mimalloc-safe/pull/104))
- *(deps)* Update @napi-rs/cli and emnapi, group emnapi in renovate ([#106](https://github.com/napi-rs/mimalloc-safe/pull/106))
## [0.1.66] - 2026-09-04

### Bug Fixes

- *(sys)* Mimalloc3 v3.5.1 + fix for the process-init thread's thread-done hook ([#97](https://github.com/napi-rs/mimalloc-safe/pull/97))

### Chore

- *(deps)* Update dependency @napi-rs/cli to v3.9.0 ([#94](https://github.com/napi-rs/mimalloc-safe/pull/94))
- *(deps)* Update dependency @emnapi/core to v2.0.0-alpha.5 ([#95](https://github.com/napi-rs/mimalloc-safe/pull/95))
- *(deps)* Update dependency @emnapi/runtime to v2.0.0-alpha.5 ([#96](https://github.com/napi-rs/mimalloc-safe/pull/96))
- *(deps)* Update mimalloc (v2) submodule to v2.5.1 ([#98](https://github.com/napi-rs/mimalloc-safe/pull/98))
## [0.1.65] - 2026-08-24

### Chore

- *(deps)* Update actions/setup-node action to v7 ([#89](https://github.com/napi-rs/mimalloc-safe/pull/89))
- *(deps)* Update yarn to v4.18.0 ([#87](https://github.com/napi-rs/mimalloc-safe/pull/87))
## [0.1.64] - 2026-06-24

### Chore

- *(deps)* Update actions/checkout action to v7 ([#81](https://github.com/napi-rs/mimalloc-safe/pull/81))
- *(deps)* Switch mimalloc3 to upstream microsoft/mimalloc ([#82](https://github.com/napi-rs/mimalloc-safe/pull/82))
## [0.1.63] - 2026-06-16

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.62] - 2026-05-26

### Bug Fixes

- *(sys)* Vendor Apple THREAD_LOCAL patch in napi-rs/mimalloc fork ([#71](https://github.com/napi-rs/mimalloc-safe/pull/71))

### Chore

- *(deps)* Update yarn to v4.15.0 ([#70](https://github.com/napi-rs/mimalloc-safe/pull/70))
## [0.1.61] - 2026-05-16

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.60] - 2026-05-14

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.59] - 2026-05-09

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.58] - 2026-04-25

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.57] - 2026-04-16

### Chore

- Updated the following local packages: libmimalloc-sys2
## [0.1.56] - 2026-01-11

### Features

- Upgrade mimalloc ([#48](https://github.com/napi-rs/mimalloc-safe/pull/48))

### Chore

- *(deps)* Update dependency node to v24 ([#42](https://github.com/napi-rs/mimalloc-safe/pull/42))
- *(deps)* Update dependency @napi-rs/cli to v3.5.0 ([#46](https://github.com/napi-rs/mimalloc-safe/pull/46))
- *(deps)* Update actions/checkout action to v6 ([#45](https://github.com/napi-rs/mimalloc-safe/pull/45))
- *(deps)* Update yarn to v4.12.0 ([#43](https://github.com/napi-rs/mimalloc-safe/pull/43))
- *(deps)* Update dependency @napi-rs/cli to v3.5.1 ([#47](https://github.com/napi-rs/mimalloc-safe/pull/47))
## [0.1.55] - 2025-10-16

### Features

- Add mimalloc v3 feature ([#40](https://github.com/napi-rs/mimalloc-safe/pull/40))

### Chore

- Upgrade NAPI-RS to 3.0 stable ([#26](https://github.com/napi-rs/mimalloc-safe/pull/26))
- *(deps)* Update dependency @napi-rs/cli to v3.0.4 ([#28](https://github.com/napi-rs/mimalloc-safe/pull/28))
- *(deps)* Update dependency @napi-rs/cli to v3.1.3 ([#29](https://github.com/napi-rs/mimalloc-safe/pull/29))
- *(deps)* Update dependency @napi-rs/cli to v3.1.4 ([#31](https://github.com/napi-rs/mimalloc-safe/pull/31))
- *(deps)* Update actions/checkout action to v5 ([#30](https://github.com/napi-rs/mimalloc-safe/pull/30))
- *(deps)* Update actions/setup-node action to v5 ([#34](https://github.com/napi-rs/mimalloc-safe/pull/34))
- *(deps)* Update yarn to v4.9.4 ([#33](https://github.com/napi-rs/mimalloc-safe/pull/33))
- *(deps)* Update dependency @napi-rs/cli to v3.1.5 ([#32](https://github.com/napi-rs/mimalloc-safe/pull/32))
- *(deps)* Update dependency @napi-rs/cli to v3.2.0 ([#35](https://github.com/napi-rs/mimalloc-safe/pull/35))
- *(deps)* Update yarn to v4.10.3 ([#36](https://github.com/napi-rs/mimalloc-safe/pull/36))
- *(deps)* Update dependency @napi-rs/cli to v3.3.0 ([#37](https://github.com/napi-rs/mimalloc-safe/pull/37))
- *(deps)* Update actions/setup-node action to v6 ([#39](https://github.com/napi-rs/mimalloc-safe/pull/39))
- *(deps)* Update dependency @napi-rs/cli to v3.3.1 ([#38](https://github.com/napi-rs/mimalloc-safe/pull/38))

## [0.1.54](https://github.com/napi-rs/mimalloc-safe/compare/mimalloc-safe-v0.1.53...mimalloc-safe-v0.1.54) - 2025-07-10

### <!-- 0 -->Features

- *(sys)* upgrade mimalloc to v2.2.4 ([#24](https://github.com/napi-rs/mimalloc-safe/pull/24))

## [0.1.53](https://github.com/napi-rs/mimalloc-safe/compare/mimalloc-safe-v0.1.52...mimalloc-safe-v0.1.53) - 2025-06-16

### <!-- 1 -->Bug Fixes

- add MI_NO_OPT_ARCH OFF when no_opt_arch is on ([#22](https://github.com/napi-rs/mimalloc-safe/pull/22))
