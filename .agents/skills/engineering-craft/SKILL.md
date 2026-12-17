---
name: engineering-craft
description: >-
  Design deep modules, clean seams, and minimal tooling before writing code, abstractions,
  non-trivial refactors, or build/CI glue: Native-First leverage, Deletion Test, Design It Twice,
  and native validators over wrapper scripts or harness unit tests.
license: MIT OR Apache-2.0
---

# Engineering Craft & Deep-Module Design

Design deep modules and stable seams before writing code. For Rust types, errors, ownership, and change routing, use [rust-coder](../rust-coder/SKILL.md); for crate and feature selection, use [rust-dependencies](../rust-dependencies/SKILL.md); for independent two-axis verification, use [rust-review](../rust-review/SKILL.md).

## Shared Design Vocabulary

Use these terms consistently across design, implementation, and review:

- **Deep module:** substantial behavior and proven invariants hidden behind a narrow, stable interface.
- **Interface:** everything a caller must know — types, invariants, step order, failures, cancellation, and recovery guarantees.
- **Seam:** where a module's interface lives and where tests verify it. Extend the highest existing seam until a new one is justified by the Deletion Test, an independent reason to change, or a dependency wall.
- **Adapter:** a concrete implementation behind a seam (a role, not a size). A single production adapter is justified on a real dependency boundary (third-party parser, database, external transport), never solely for a test mock.
- **Leverage & Locality:** depth is capability per unit of interface complexity (`leverage`) and concentration of edits under one owner (`locality`), not line-count ratio.
- **Deletion Test & Human Reading:** if removing a module, type, trait, config key, or wrapper does not scatter complexity across callers or break a dependency wall, delete it. Ask what each caller would have to validate or sequence after removal, and whether a maintainer starting at a failure can decide whether to retry without reconstructing hidden internals. Every new public item or mechanism needs a live consumer, enforced invariant, or dependency wall.

## Utility Scripts and Verification

- **Native tools over scripts-on-scripts:** invoke native tools directly (`cargo`, `git`, `docker compose`, `hyperfine`, `rg`, `jq`). Add a custom script, flag, or task target only when the native command cannot cover a live maintainer or CI scenario; remove wrapper layers rather than expanding them.
- **Zero unit tests on scripts, CI, infrastructure, or test utilities:** verify glue with native validators (`actionlint`, `zizmor`, `shellcheck`, `ruff`, `cargo clippy`, `docker compose config`), real product tests, and live smoke runs on real inputs — never unit, grep, or mock tests, fake clocks, or DI hooks added solely to test harness code. When removing glue, delete its fixtures, flags, and callers in the same change.

## Design Order Before Code

1. **Native-First & Single Owner:** check `std`, platform/DB primitives, `Cargo.toml`, and existing workspace owners first ([rust-dependencies](../rust-dependencies/SKILL.md)). Converge consumers onto one owner of each invariant instead of creating parallel copies.
2. **Narrow Seam & Positive Admission:** decide validity with one exhaustive positive allowlist at the boundary and pass the proven type inward so callers never coordinate hidden step order or resource lifetimes; verify at the narrowest honest layer ([rust-testing](../rust-testing/SKILL.md)).
3. **Design It Twice on Irreversible Seams:** for database schemas, public/wire contracts, recovery protocols, or cross-module seams with real trade-offs, compare materially different designs on `leverage`, `locality`, and failure/cancellation resilience before committing.
4. **Zero Residue & Mechanical Ratchet:** split files only by independent reasons to change (Rule of Two on the second consumer of an invariant), delete superseded code in the same change, and promote recurring deterministic defects into Clippy lints, `clippy.toml`, or CI checks.

## Done When

- The solution builds on native primitives or mature dependencies with one owner per invariant, passes the Deletion Test and dependency boundaries, and has falsifiable checks at its public seam.
