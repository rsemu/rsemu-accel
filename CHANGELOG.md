# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

`rsemu-accel` was split out of [`rsemu`](https://github.com/rsemu/rsemu) after
rsemu 0.0.29. For the history of this code before 0.1.0, see
[rsemu's changelog](https://github.com/rsemu/rsemu/blob/master/CHANGELOG.md).

## [Unreleased]
## [0.2.4](https://github.com/rsemu/rsemu-accel/compare/v0.2.3...v0.2.4) - 2026-12-13

### Other

- build sibling crates only for components that need them
- publish releases using crates.io trusted publishing
- import APIs directly from their owning crates
- align contributor guidance with the split repositories
- check KVM availability in the README
## [0.2.3](https://github.com/rsemu/rsemu-accel/compare/v0.2.2...v0.2.3) - 2026-12-13

### Added

- expose the crate version for snapshot metadata
## [0.2.2](https://github.com/rsemu/rsemu-accel/compare/v0.2.1...v0.2.2) - 2026-12-13

### Other

- move to rsemu-cpu-x86 0.4
- pin the cpu.x86 chunk at v11, and say why IA32_TSC_AUX is not carried yet
- move to rsemu-cpu-arm 0.3 and rsemu-cpu-x86 0.3
## [0.2.1](https://github.com/rsemu/rsemu-accel/compare/v0.2.0...v0.2.1) - 2026-12-12

### Other

- move the x86 KVM architectural-state test from rsemu
- point the usage snippet at the 0.2 series
## [0.2.0](https://github.com/rsemu/rsemu-accel/compare/v0.1.0...v0.2.0) - 2026-12-11

### Other

- start the 0.2 series with rsemu-core 0.2
- ask for every rsemu crate at 0.2
## [0.1.0](https://github.com/rsemu/rsemu-accel/releases/tag/v0.1.0) - 2026-12-09

### Added

- First release as a crate of its own, split out of [rsemu](https://github.com/rsemu/rsemu) (`docs/split/design.md`, Phase B). The code's history is rsemu's: see its changelog.
