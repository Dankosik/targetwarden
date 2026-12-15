---
name: rust-coder
description: >-
  MANDATORY when writing, designing, or refactoring Rust crates, public APIs, types, errors, or
  modules: honest type representation, ownership, deep seams, Deletion Test,
  and Edition 2024 craft.
license: MIT OR Apache-2.0
---

# Rust Coder

Write Edition 2024 Rust that a maintainer can read forward. After a call they should know what changed, what they still own and what a failure leaves behind. Fail closed on invalid input and bound the work before refining the expression. Use the simplest form that makes those guarantees clear.

Only the coordinator reads [routing and completion](references/pipeline.md) and, when triggered, the [full workflow](references/implementation.md). Work only on your assigned phase. Invoke [engineering-craft](../engineering-craft/SKILL.md) before designing a nontrivial mechanism or public boundary. Check `std`, `Cargo.toml` and [rust-dependencies](../rust-dependencies/SKILL.md) before building a utility.

## Before editing

Use project instructions and matching `rust-*` skills. Read the rules for decisions you face. Open examples only for the specific cases in the last column. A path match alone doesn't mean the contract is changing. Keep sound code. Judge a proposed simplification by what becomes easier to verify, such as which writes precede a fallible call.

| Decision | Rules | Examples |
| --- | --- | --- |
| Modules, wrappers, traits | [Responsibility](references/responsibility.md) | [Split borrows, crate exports](references/responsibility-examples.md) |
| Constructors, limits, decoding, states | [Representation](references/representation.md) | [Coupled limits, swappable inputs](references/representation-examples.md) |
| Coordination, locking, branching | [Control flow](references/deep-seams.md) | [Repeated writes and hidden effects](references/deep-seams-examples.md) |
| Borrows, copies, task and resource lifetimes | [Ownership](references/ownership.md) | [Owned labels, permit release before first poll](references/ownership-examples.md) |
| Names, conversions, bounds and captures | [API and traits](references/api-and-traits.md) | [Consuming calls, precise captures](references/api-and-traits-examples.md) |
| Errors, redaction, rejected values | [Errors](references/error-chains.md) | [Broken relations and duplicate causes](references/error-chains-examples.md) |

## What should be visible in the code?

A caller should see the choice they make. Name distinct roles and modes. Preserve ordinary optional values, stored booleans and immediately unpacked pairs. Give each invariant one owner across all entry points. Validate once before allocation, retain the checked value and commit only what was validated. A valid request does not prove there is still room in the queue after waiting for the lock.

Let types, ownership and the standard library express the rules they can enforce directly. Borrow for inspection and move on last use. Keep effects visible, especially the order of validation, mutation and publication. Classify closed outcomes exhaustively. Preserve failure distinctions, return rejected payloads and keep secrets out of every diagnostic.

Put the public contract before private mechanics. Keep `lib.rs` an index of private modules and explicit named exports. Use domain names, types, assertions and tests to carry meaning. No explanatory comments outside the three exceptions in [Comment hygiene](references/responsibility.md#comment-hygiene). Never introduce `unwrap()`, `expect()` or `panic!` in production libraries.

## Phase briefs

[API design](references/api-architect.md) · [API critique](references/api-critic.md) · [Tests](references/whitebox-test-author.md) · [Mechanism critique](references/mech-critic.md) · [Audit](references/post-green-audit.md) · [Selection](references/design-synthesizer.md) · [Mutation triage](references/mutation-triage.md) · [Revision](references/revision-pass.md)

Meet the assigned verification contract. Standalone crates require formatting, tests and strict library Clippy with pedantic and no-panic lints. The coordinator records edge fixes, reading improvements, independent review and outstanding evidence.
