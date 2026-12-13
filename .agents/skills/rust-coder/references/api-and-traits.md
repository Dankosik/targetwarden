# Names and type contracts

Make the cost, direction and effect of a call apparent. Use `as_` for a cheap borrow, `to_` for conversion and `into_` for consumption. Drop obvious `get_` and repeated type names. Keep distinctions between siblings. Express timing, failure caching and effects in code and tests. Apply [Comment hygiene](responsibility.md#comment-hygiene).

## Which work does the caller pay for?

Here rejection allocates and `reached` consumes a signal.

```rust
use std::str::FromStr;

#[derive(Clone, Debug, PartialEq, Eq)]
struct TenantId(String);

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct InvalidTenantId;

impl TenantId {
    #[must_use]
    fn get_value(&self) -> &str {
        &self.0
    }
}

impl FromStr for TenantId {
    type Err = InvalidTenantId;

    fn from_str(raw: &str) -> Result<Self, Self::Err> {
        let owned = raw.to_owned();
        if owned.is_empty() || !owned.bytes().all(|b| b.is_ascii_lowercase()) {
            return Err(InvalidTenantId);
        }
        Ok(Self(owned))
    }
}

struct OneShotGate {
    armed: bool,
}

impl OneShotGate {
    fn reached(&mut self) -> bool {
        std::mem::replace(&mut self.armed, false)
    }
}
```

Validate the borrowed input first. The names now show which call takes something away.

```rust
use std::str::FromStr;

#[derive(Clone, Debug, PartialEq, Eq)]
struct TenantId(String);

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct InvalidTenantId;

impl TenantId {
    #[must_use]
    fn as_str(&self) -> &str {
        &self.0
    }
}

impl FromStr for TenantId {
    type Err = InvalidTenantId;

    fn from_str(raw: &str) -> Result<Self, Self::Err> {
        if raw.is_empty() || !raw.bytes().all(|b| b.is_ascii_lowercase()) {
            return Err(InvalidTenantId);
        }
        Ok(Self(raw.to_owned()))
    }
}

struct OneShotGate {
    armed: bool,
}

impl OneShotGate {
    fn take_signal(&mut self) -> bool {
        std::mem::replace(&mut self.armed, false)
    }
}
```

## What the type requires

Put bounds on operations unless the type itself needs them for an associated type, `Drop` or a closed domain. Borrow optional results through `Option<&T>` or `Result<Option<&T>, E>`. Provide safe `Debug`. Mark evolving public errors and commands `#[non_exhaustive]` and keep closed outcomes exhaustive. Seal only a closed protocol. Prefer a private enum inside the crate. Pin critical thread-safety and ABI guarantees with const assertions. For repeated identifier types a small macro can take a named predicate.

Here the iterator owns its prefix. Edition 2024 `use<…>` lets the caller release the borrowed query.

```rust
fn matching_lines<'a>(
    lines: &'a [&'a str],
    prefix: &str,
) -> impl Iterator<Item = &'a str> + use<'a> {
    let owned_prefix = prefix.to_owned();
    lines
        .iter()
        .copied()
        .filter(move |line| line.starts_with(&owned_prefix))
}
```

Sources: [Rust API Guidelines (`C-CONV`, `C-GETTER`, `C-STRUCT-BOUNDS`, `C-SEALED`, `C-DEBUG`)](https://rust-lang.github.io/api-guidelines/), [Rust Edition 2024 Precise Capturing](https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html).
