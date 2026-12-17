---
name: rust-coder
description: >-
  Use for every Rust code change: writing, designing, or refactoring crates, public APIs, types
  (parse-don't-validate, typestate), ownership, Error::source() chains, deep seams, Deletion Test,
  and Edition 2024 craft.
license: MIT OR Apache-2.0
---

# Rust Coder

Write Edition 2024 Rust that a maintainer can read forward. After a call they should know what changed, what they still own, and what a failure leaves behind. Fail closed on invalid input and bound work before refining the expression. Use the simplest form that makes those guarantees clear.

For change routing, verification tiers, and multi-phase delivery, read [routing and completion](references/pipeline.md). Work only on your assigned phase. Invoke [engineering-craft](../engineering-craft/SKILL.md) before designing a nontrivial mechanism or public boundary. Check `std`, `Cargo.toml`, and [rust-dependencies](../rust-dependencies/SKILL.md) before building a utility.

## Before editing

Use project instructions and matching `rust-*` skills. Read the rules for decisions you face. Open examples only for the specific cases in the last column. A path match alone does not mean the contract is changing — keep sound code. Judge a proposed simplification by what becomes easier to verify, such as which writes precede a fallible call.

| Decision | Rules | Examples |
| --- | --- | --- |
| Modules, wrappers, traits | [Responsibility](references/responsibility.md) | [Split borrows, crate exports](references/responsibility-examples.md) |
| Constructors, limits, decoding, states | [Representation](references/representation.md) | [Coupled limits, swappable inputs](references/representation-examples.md) |
| Coordination, locking, branching | [Control flow](references/deep-seams.md) | [Repeated writes and hidden effects](references/deep-seams-examples.md) |
| Borrows, copies, task and resource lifetimes | [Ownership](references/ownership.md) | [Owned labels, permit release before first poll](references/ownership-examples.md) |
| Names, conversions, bounds and captures | [API and traits](references/api-and-traits.md) | [Consuming calls, precise captures](references/api-and-traits-examples.md) |
| Errors, redaction, rejected values | [Errors](references/error-chains.md) | [Broken relations and duplicate causes](references/error-chains-examples.md) |

## What should be visible in the code?

- **Honest types and single ownership of invariants:** let callers see the choice they make (name distinct roles and modes; preserve ordinary `Option`s, stored booleans, and immediately unpacked pairs). Give each invariant one owner across all entry points, validate once before allocation, retain the checked value, and commit only what was validated (a valid request does not prove queue capacity after waiting for a lock).
- **Explicit effects, ownership, and failures:** let types, ownership, and `std` enforce rules directly. Borrow for inspection and move on last use. Keep the order of validation, mutation, and publication visible. Classify closed outcomes exhaustively, preserve failure distinctions, return rejected payloads, and keep secrets out of every diagnostic.
- **Public contract first:** place public types and signatures before private mechanics, keep `lib.rs` an index of private modules and explicit named exports, carry meaning in names/types/tests with no explanatory comments outside [Comment hygiene](references/responsibility.md#comment-hygiene), and never introduce `unwrap()`, `expect()`, or `panic!` in production libraries.

Meet the assigned verification contract: standalone crates require `cargo fmt`, tests, and strict library Clippy with pedantic and no-panic lints.
