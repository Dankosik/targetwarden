---
name: engineering-craft
description: >-
  Design deep modules and clean seams before writing code, scripts, CI glue, or non-trivial
  refactors: Native-First leverage, Deletion Test, Design It Twice, zero scripts-on-scripts,
  and zero unit tests on scripts, CI, infrastructure, or test utilities.
license: MIT OR Apache-2.0
---

# Engineering Craft & Deep-Module Design

Design deep modules and stable seams before writing code. For Rust types, errors, ownership, and the change pipeline, use [rust-coder](../rust-coder/SKILL.md); for crate and feature selection, use [rust-dependencies](../rust-dependencies/SKILL.md); for independent two-axis verification, use [rust-review](../rust-review/SKILL.md).

## Shared Design Vocabulary

Use these terms consistently across design, implementation, and review:

- **Deep module:** substantial behavior and proven invariants hidden behind a narrow, stable interface.
- **Interface:** everything a caller must know — types, invariants, step order, failures, cancellation, and recovery guarantees.
- **Seam:** where a module's interface lives and where tests verify it. Extend the highest existing seam until a new one is justified by the Deletion Test, an independent reason to change, or a dependency wall.
- **Adapter:** a concrete implementation behind a seam (a role, not a size). A single production adapter is legitimate on a real dependency boundary (such as isolating a third-party parser, database, or external transport), never for a test mock.
- **Leverage & Locality:** depth is measured not by implementation-to-interface line ratio, but by capability per unit of interface complexity (`leverage`) and concentration of edits under one owner (`locality`).
- **Deletion Test & Human Reading:** if removing a module, type, trait, config key, or wrapper does not scatter complexity across callers or break a dependency wall, delete it. Every new public item, method, wrapper, or mechanism must earn its place through a live consumer, an enforced invariant, or a dependency boundary. Simplicity lives in few concepts, states, and branches rather than compressed text — a caller sees mode, ownership, and side effects at the call site, and an engineer during an incident reads inputs, invariants, and failures top-to-bottom on one screen (no code-golf with cryptic names or mutations tucked inside chains, and no pass-through DTO/wrapper boilerplate over existing primitives).

## Utility Scripts and Verification

- **Direct native stack tools over scripts-on-scripts:** invoke native tools directly (`cargo`, `git`, `docker compose`, `hyperfine`, `rg`, `jq`). A custom script, flag, or task target is justified only when the native command cannot cover a live maintainer or CI scenario — instead of wrapping a wrapper or building a multi-mode script framework, remove the layer and keep the minimal linear invocation.
- **Prove behavior with what actually runs it:** verify scripts, CI workflows, and infrastructure with native validators (`actionlint`, `zizmor`, `shellcheck`, `ruff`, `cargo fmt`, `cargo clippy`, `docker compose config`), real product tests, and live smoke runs on real inputs.
- **Zero unit tests on scripts, CI, infrastructure, or test utilities:** do not write or keep unit, grep, or mock tests for utility scripts, CI workflows, infrastructure configs, build glue, or test helpers; do not introduce command mocks, fake clocks, or DI hooks solely to test harness code. Instead, verify with native validators and live runs on real inputs; when removing glue, delete all its fixtures, flags, and callers in the same change.

## Design Order Before Code

1. **Native-First and Existing Owner (Brownfield & Greenfield):** check `std`, the database/platform primitives, `Cargo.toml`, and existing workspace owners first. In existing code, extend or converge consumers onto one owner of the rule (tracing the invariant across every caller, decoder, and sibling path) instead of creating a parallel copy. For new work, study mature prior art and adapt it to repository boundaries ([rust-dependencies](../rust-dependencies/SKILL.md)).
2. **Narrow Seam, Positive Admission, and Linear Flow:** at an admission or state-transition boundary, one exhaustive positive rule (allowlist) decides validity, and protected operations consume the proven type of that decision. Ensure callers on success, failure, or cancellation do not coordinate hidden step order or resource lifetimes; verify at the narrowest honest layer ([rust-testing](../rust-testing/SKILL.md)).
3. **Design It Twice on Irreversible Seams:** for a database schema, public contract, recovery protocol, or cross-module seam, compare materially different designs (using contrasting read-only `architect` passes on larger tasks) on `leverage`, `locality`, and failure/cancellation resilience.
4. **Locality, Zero Residue, and Ratchet:** split files by independent reasons to change (Rule of Two at the second consumer of the same invariant), delete superseded code and stale references in the same change, and promote recurring deterministic defects into Clippy lints, `clippy.toml`, or CI checks.

## Done When

- The solution builds on native primitives or mature dependencies with one owner per invariant, passes the Deletion Test and dependency boundaries, and every protected invariant has a falsifiable check at its public seam.
