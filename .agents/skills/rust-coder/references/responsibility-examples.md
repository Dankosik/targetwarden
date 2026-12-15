# Which data changes together?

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
