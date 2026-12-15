# Which data changes together?

Borrow independent fields directly. Each batch starts with a fresh report and is inspected once.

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

**Counterexample for a new crate with one intended import path.** Both versions store the supplied price in cents. A public module and a glob expose two paths and can leak future exports.

```rust
pub mod tariff {
    #[derive(Debug)]
    pub struct Tariff {
        monthly_cents: u64,
    }

    impl Tariff {
        #[must_use]
        pub const fn new(cents: u64) -> Self {
            Self {
                monthly_cents: cents,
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

Export only `Tariff`. Preserve both paths if clients already use them.

```rust
mod tariff {
    #[derive(Debug)]
    pub struct Tariff {
        monthly_cents: u64,
    }

    impl Tariff {
        #[must_use]
        pub const fn new(cents: u64) -> Self {
            Self {
                monthly_cents: cents,
            }
        }

        #[must_use]
        pub const fn monthly_cents(&self) -> u64 {
            self.monthly_cents
        }
    }
}

pub use tariff::Tariff;
```
