# What belongs together?

Keep a helper, wrapper or public symbol when it serves a live caller, protects an invariant or separates dependencies. Check `std`, installed dependencies and workspace crates first. Remove unused tokens and mock-only traits.

Borrow independent fields directly. Give each new export one named path.

Extract an owner for related transitions, paired cleanup or a shared projection. Use a trait for a dependency boundary or multiple adapters. Otherwise consider a concrete type, standard trait or closure. Reserve `Arc<Inner>` for genuine shared handles.

Keep published import paths stable. A small crate may stay in one file.

## Comment hygiene

Express invariants, units, ownership, and failure contracts in types, names, assertions, and tests (including tests pinning any deviation from `std` or a dependency). Reserve comments strictly for three forms: (1) user- or operator-facing output (`utoipa`/OpenAPI, CLI `clap` help, public crate rustdoc, operator config notes), (2) a one-line link to an external constraint (RFC section, provider limit, upstream issue) or a one-line non-obvious concurrency/ordering invariant (lock order, `Ordering::Release`/`Acquire` pairing, cancel-safety) that types and tests cannot encode, without restating the code, and (3) mechanical contracts (`// SAFETY:` for `unsafe`, `#[expect(lint, reason = "...")]`, and tool markers). Delete commented-out code and all other explanatory `//`, `///`, and `//!` comments in touched code.

Sources: [rust-analyzer Style — Order of Items](https://rust-analyzer.github.io/book/contributing/style.html), [Niko Matsakis on interprocedural conflicts](https://smallcultfollowing.com/babysteps/blog/2018/11/01/after-nll-interprocedural-conflicts/).
