---
name: rust-dependencies
description: >-
  Choose or upgrade Rust crates, Cargo.toml and Cargo.lock, features, MSRV, edition, and vendor
  forks: std/existing-crate checks, minimal features, coupled families, and supply-chain verification.
license: MIT OR Apache-2.0
---

# Rust Dependencies

Check `std`, `Cargo.toml`, and resolved dependencies in `Cargo.lock` before adding or replacing a crate or writing a non-domain helper. Identify what is actually missing from the pinned version with its current features; enabling one feature on an existing consumer crate often closes the gap. Prefer a maintained crate for non-trivial generic mechanics while keeping domain policy local.

Declare shared crate versions once in `[workspace.dependencies]` with `default-features = false` where supported, and enable only needed features per consumer crate. Update coupled families together (`aws-*`, `opentelemetry*` + `tracing-opentelemetry*`, `prost` + `tonic`, `ra_ap_*` + `rowan`, `serde` + `serde_json`). For any fork in `vendor/`, maintain `PATCHES.md` recording the upstream commit, reviewed upstream version, reason, patch scope, and removal condition.

Prefer standard-library facilities over redundant crates within your crate's MSRV (`std::sync::OnceLock` / `LazyLock` on Rust 1.70 / 1.80 instead of `once_cell` / `lazy_static`; `core::fmt::from_fn` on Rust 1.93+; `std::mem::DropGuard` on Rust 1.100+ instead of `scopeguard`). Keep code generators or heavyweight maintainer tooling in their own manifest or `xtask` package so they never leak into production runtime dependency trees.

When moving the Rust toolchain, `rust-version` (MSRV), or `edition`, align `rust-toolchain.toml`, `Cargo.toml`, CI workflows, and container build definitions in one reviewed change, verifying behavior beyond Cargo metadata. Review advisories, license compatibility, transitive bloat, build scripts, and proc-macros in proportion to trust impact.

Update `Cargo.lock` deliberately through Cargo, inspect its diff, and verify with `--locked`, `cargo clippy`, `cargo test`, `cargo deny check`, and unused-dependency checks (`cargo-shear` / `cargo-udeps`) where configured; mark unexecuted CI checks `pending CI`.
