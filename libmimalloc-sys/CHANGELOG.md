# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
## [0.2.1] - 2026-12-07

### Features

- *(sys)* Add `mi_heap_get_theap` for mimalloc v3 ([#135](https://github.com/napi-rs/mimalloc-safe/pull/135))
## [0.2.0] - 2026-12-03

### Bug Fixes

- *(sys)* Update mimalloc3 to v3.7.2 and use PTHREADS TLS on macOS ([#131](https://github.com/napi-rs/mimalloc-safe/pull/131))
- *(sys)* Use v3 option values and test v3 bindings against the v3 header ([#132](https://github.com/napi-rs/mimalloc-safe/pull/132))
## [0.1.67] - 2026-11-23

### Chore

- *(deps)* Update mimalloc to v2.5.3 and mimalloc3 to v3.7.0 ([#126](https://github.com/napi-rs/mimalloc-safe/pull/126))
## [0.1.66] - 2026-11-09

### Bug Fixes

- *(sys)* Skip the libunwind check for mimalloc v3 on Android ([#121](https://github.com/napi-rs/mimalloc-safe/pull/121))

### Chore

- *(deps)* Update mimalloc3 to v3.6.1 ([#122](https://github.com/napi-rs/mimalloc-safe/pull/122))
## [0.1.65] - 2026-10-29

### Bug Fixes

- *(sys)* Use LOCAL TLS for mimalloc v3 on macOS again ([#117](https://github.com/napi-rs/mimalloc-safe/pull/117))
## [0.1.64] - 2026-10-24

### Features

- *(sys)* Add free_use_pagemap feature ([#109](https://github.com/napi-rs/mimalloc-safe/pull/109))

### Chore

- *(deps)* Update mimalloc3 to v3.6.0 ([#110](https://github.com/napi-rs/mimalloc-safe/pull/110))
## [0.1.63] - 2026-09-14

### Chore

- *(deps)* Update mimalloc to v2.5.2 and mimalloc3 to v3.5.2 + init fix ([#104](https://github.com/napi-rs/mimalloc-safe/pull/104))
## [0.1.62] - 2026-09-04

### Bug Fixes

- *(sys)* Mimalloc3 v3.5.1 + fix for the process-init thread's thread-done hook ([#97](https://github.com/napi-rs/mimalloc-safe/pull/97))

### Chore

- *(deps)* Update mimalloc (v2) submodule to v2.5.1 ([#98](https://github.com/napi-rs/mimalloc-safe/pull/98))
## [0.1.61] - 2026-08-24

### Chore

- *(deps)* Update mimalloc submodules to v2.5.0 and v3.5.0, fix wasi build ([#92](https://github.com/napi-rs/mimalloc-safe/pull/92))
## [0.1.60] - 2026-06-24

### Chore

- *(deps)* Switch mimalloc3 to upstream microsoft/mimalloc ([#82](https://github.com/napi-rs/mimalloc-safe/pull/82))
## [0.1.59] - 2026-06-16

### Chore

- *(deps)* Update mimalloc3 submodule to latest dev3 ([#78](https://github.com/napi-rs/mimalloc-safe/pull/78))
## [0.1.58] - 2026-05-26

### Bug Fixes

- *(sys)* Vendor Apple THREAD_LOCAL patch in napi-rs/mimalloc fork ([#71](https://github.com/napi-rs/mimalloc-safe/pull/71))
## [0.1.57] - 2026-05-16

### Bug Fixes

- *(sys)* Disable mimalloc v3 FIXED_SLOT TLS on Apple targets ([#67](https://github.com/napi-rs/mimalloc-safe/pull/67))
- *(sys)* Route Windows MSVC build to v3 source when v3 feature is on ([#68](https://github.com/napi-rs/mimalloc-safe/pull/68))
## [0.1.56] - 2026-05-14

### Bug Fixes

- *(sys)* Compile mimalloc as C++ on windows-msvc targets ([#65](https://github.com/napi-rs/mimalloc-safe/pull/65))
## [0.1.55] - 2026-05-09

### Chore

- *(deps)* Update mimalloc submodules to latest versions ([#62](https://github.com/napi-rs/mimalloc-safe/pull/62))
## [0.1.54] - 2026-04-25

### Chore

- *(deps)* Update mimalloc submodules to latest versions ([#60](https://github.com/napi-rs/mimalloc-safe/pull/60))
## [0.1.53] - 2026-04-16

### Bug Fixes

- Allow function_casts_as_integer lint in sys-test ([#52](https://github.com/napi-rs/mimalloc-safe/pull/52))

### Chore

- Update mimalloc submodules to v2.3.0 and v3.3.0 ([#54](https://github.com/napi-rs/mimalloc-safe/pull/54))
## [0.1.52] - 2026-01-11

### Features

- Upgrade mimalloc ([#48](https://github.com/napi-rs/mimalloc-safe/pull/48))
## [0.1.51] - 2025-10-16

### Features

- Add mimalloc v3 feature ([#40](https://github.com/napi-rs/mimalloc-safe/pull/40))

## [0.1.50](https://github.com/napi-rs/mimalloc-safe/compare/libmimalloc-sys2-v0.1.49...libmimalloc-sys2-v0.1.50) - 2025-07-10

### <!-- 0 -->Features

- *(sys)* upgrade mimalloc to v2.2.4 ([#24](https://github.com/napi-rs/mimalloc-safe/pull/24))

## [0.1.49](https://github.com/napi-rs/mimalloc-safe/compare/libmimalloc-sys2-v0.1.48...libmimalloc-sys2-v0.1.49) - 2025-06-16

### <!-- 1 -->Bug Fixes

- add MI_NO_OPT_ARCH OFF when no_opt_arch is on ([#22](https://github.com/napi-rs/mimalloc-safe/pull/22))
