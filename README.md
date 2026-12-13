# rsemu-accel

[![CI](https://github.com/rsemu/rsemu-accel/actions/workflows/ci.yml/badge.svg)](https://github.com/rsemu/rsemu-accel/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/rsemu-accel.svg)](https://crates.io/crates/rsemu-accel)
[![docs.rs](https://img.shields.io/docsrs/rsemu-accel)](https://docs.rs/rsemu-accel)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

KVM hardware acceleration for the rsemu emulator's x86 machines.

Part of [rsemu](https://github.com/rsemu/rsemu), a multiplatform emulator in
pure Rust built bottom-up on a generic framework. rsemu is split into one
crate per family (CPU cores, device families, buses, host frontends), each in
its own repository under [github.com/rsemu](https://github.com/rsemu), so a
program can depend on exactly the parts it runs. `rsemu` itself is the CLI and
browser frontend over all of them.

## Using it

```toml
[dependencies]
rsemu-accel = "0.2"
```

On Linux x86-64, check access to `/dev/kvm` before offering KVM as an
execution backend. The backend is compiled only for that target.

```rust
fn main() {
    #[cfg(all(target_os = "linux", target_arch = "x86_64"))]
    println!("KVM available: {}", rsemu_accel::kvm::Kvm::is_available());
}
```

The default `accel-kvm` feature enables `std`. Use `Kvm::open()` for a
handle or a diagnostic error. Enable `cpu-x86` as well for the CPU
adapter and architectural state conversion.

## Developing

Clone [rsemu-dev](https://github.com/rsemu/rsemu-dev) and run these commands
from its root.

```sh
./clone-all.sh
cd crates/rsemu-accel
cargo test --all-features
```

The script checks out the crates side by side and writes
`crates/.cargo/config.toml`. Run Cargo inside the crate directory to use
the local dependencies. Each checkout has its own Git history.

See [the project guidelines](https://github.com/rsemu/rsemu/blob/master/CLAUDE.md)
for design rules, source provenance and commit conventions.

## License

MIT. See [LICENSE](LICENSE).
