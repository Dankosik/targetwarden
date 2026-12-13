# What belongs together?

Keep a helper, wrapper or public symbol when it serves a live caller, protects an invariant or separates dependencies. Check `std`, installed dependencies and workspace crates first. Remove unused tokens and mock-only traits.

## Which data changes together?

Borrow independent fields directly. Here `Item` and `Report::observe` belong to the surrounding module.

```rust
struct Item;

struct Report {
    seen: usize,
}

impl Report {
    fn observe(&mut self, _item: &Item) {
        self.seen += 1;
    }
}

struct Batch {
    items: Vec<Item>,
    report: Report,
}

impl Batch {
    fn inspect(&mut self) {
        for item in &self.items {
            self.report.observe(item);
        }
    }
}
```

Extract an owner for related transitions, paired cleanup or a shared projection. Use a trait for a dependency boundary or multiple adapters. Otherwise consider a concrete type, standard trait or closure. Reserve `Arc<Inner>` for genuine shared handles.

## What does the crate export?

This example assumes the rounded amount fits. The public module and glob expose two paths.

```rust
pub mod tariff {
    const fn round_up(cents: u64) -> u64 {
        cents.div_ceil(100) * 100
    }

    pub struct Tariff {
        monthly_cents: u64,
    }

    impl Tariff {
        #[must_use]
        pub const fn new(cents: u64) -> Self {
            Self {
                monthly_cents: round_up(cents),
            }
        }

        #[must_use]
        pub const fn monthly_cents(&self) -> u64 {
            self.monthly_cents
        }
    }
}

pub use tariff::*;
```

Keep the public contract first and expose one named path.

```rust
mod tariff {
    pub struct Tariff {
        monthly_cents: u64,
    }

    impl Tariff {
        #[must_use]
        pub const fn new(cents: u64) -> Self {
            Self {
                monthly_cents: round_up(cents),
            }
        }

        #[must_use]
        pub const fn monthly_cents(&self) -> u64 {
            self.monthly_cents
        }
    }

    const fn round_up(cents: u64) -> u64 {
        cents.div_ceil(100) * 100
    }
}

pub use tariff::Tariff;
```

Keep published import paths stable. A small crate may stay in one file.

## Comment hygiene

Express invariants, units, ownership, and failure contracts in types, names, assertions, and tests (including tests pinning any deviation from `std` or a dependency). Reserve comments strictly for three forms: (1) user- or operator-facing output (`utoipa`/OpenAPI, CLI `clap` help, public crate rustdoc, operator config notes), (2) a one-line link to an external constraint (RFC section, provider limit, upstream issue) without restating the code, and (3) mechanical contracts (`// SAFETY:` for `unsafe`, `#[expect(lint, reason = "...")]`, and tool markers). Delete commented-out code and all other explanatory `//`, `///`, and `//!` comments in touched code.

Sources: [rust-analyzer Style — Order of Items](https://rust-analyzer.github.io/book/contributing/style.html), [Niko Matsakis on interprocedural conflicts](https://smallcultfollowing.com/babysteps/blog/2018/11/01/after-nll-interprocedural-conflicts/).
