# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- `L017` (autobuild/build without `ABTYPE=self`) now states the real Autobuild4 outcome per case: with a template `ABTYPE` the pre-build QA aborts with E105; with no `ABTYPE` E105 does not fire and the build probe guesses a template that never runs the custom script (or dies with "Cannot determine build type"). Severity stays `error` in both cases. Added tests for both cases.

## [0.1.7] - 2026-11-22

### Fixed

- `aosc_scaffold_package` accepts an explicit relative `packageParent` for real ABBS and third-party section/package layouts, rejects absolute paths and parent traversal, and retains flat-fixture compatibility when it is omitted.
- Added the documented `autosetup`, `cmakeninja`, `pep517`, `dune` and `dummy` build types to lint and scaffold validation.
- Replaced inferred `non-free/` and `contrib/` section handling with an exact 193-entry Autobuild4 `sets/section` snapshot, fixing `LxQt` case and unsupported-prefix mismatches.
- Invalid `PKGSEC` now reports `E104` as an error in both default and strict lint modes.

## [0.1.6] - 2026-11-21

### Added

- Lint rule `L022` rejects a VCS tag that hard-codes the current `VER`, preventing an automatic version bump from building old source under new package metadata. Dynamic tags such as `tags/v$VER` and unrelated pinned commits remain valid.

## [0.1.5] - 2026-11-21

### Added

- Lint rule `L021` reports `REL` in `autobuild/defines` and directs the packager to keep release metadata in `spec`. The rule comes from a real WowType 0.7.3 packaging pass.

## [0.1.1] - 2026-11-13

### Fixed

- Host compatibility declaration now covers DSH `0.2.1-rc.5` and `0.2.2-rc.x`: added an explicit `engines.dsh` range (`>=0.2.1-rc.5 <0.3.0-0`) and widened the `@deepseek-ai/dsh-tools` peer range with a prerelease-aware `||` branch. DSH `0.2.1-rc.5` previously rejected 0.1.0 before installation.

## [0.1.0] - 2026-11-13

### Added

- `dsh-aosc-packaging` bundle manifest and `cordis.patch.yml` loader entry.
- `aosc_inspect_package` Host tool: parses `spec` and `autobuild/defines`, reports the `autobuild/` layout and embeds the lint result.
- `aosc_lint_package` Host tool: static package and commit-message rules (`E101`–`E104`, `L001`–`L019`, `W121`, `W122`), with optional `strict` mode.
- `aosc_scaffold_package` Host tool: validates inputs, writes `spec` and `autobuild/defines` under `<treeRoot>/<pkgname>`, and lints the result.
- `aosc_checksum_source` Host tool: streams source URLs through SHA-256, SHA-512 or SHA-1, follows redirects, caps at 256 MiB and never writes to disk.
- `aosc_topic_plan` Host tool: branch, commit message, PR title and body, BuildIt! commands and checklist for AOSC OS topics.
- `aosc_build_plan` Host tool: ordered `ciel` / `git` / `oma` / `p-vector` command plan with prerequisites, notes and checklist.
- `aosc-packaging` runtime skill with references for `spec`, `defines`, workflow commands and QA issue codes, sourced in `docs/SOURCES.md`.
- English and Simplified Chinese locale metadata (`locale/en.json`, `locale/zh.json`) with a single-image detail document (`docs/DETAIL.md`, `docs/preview.svg`).
- Plugin icon (`icon.svg`), README in English and Simplified Chinese, marketplace submission material (`docs/MARKETPLACE.md`), MIT license and this changelog.

[0.1.7]: https://github.com/HougeLangley/dsh-aosc-packaging/releases/tag/v0.1.7
[0.1.6]: https://github.com/HougeLangley/dsh-aosc-packaging/releases/tag/v0.1.6
[0.1.5]: https://github.com/HougeLangley/dsh-aosc-packaging/releases/tag/v0.1.5
[0.1.0]: https://github.com/HougeLangley/dsh-aosc-packaging/releases/tag/v0.1.0

[0.1.1]: https://github.com/HougeLangley/dsh-aosc-packaging/releases/tag/v0.1.1
