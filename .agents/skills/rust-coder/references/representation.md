# Types at the boundary

Parse untrusted data into values the rest of the module can rely on. Validate before copying, bind limits to the state they govern and use the exact checked result for changes to ledgers, quotas, capacities and deadlines. Keep maintenance such as eviction invisible to callers.

## What can a caller get wrong?

A mutable config can change after validation. The tuple key, change pair and boolean call also require remembering argument order.

```rust
use std::time::Duration;

type AccountKey = (String, String);

#[derive(Clone, Copy, Debug)]
struct RetryConfig {
    pub max_attempts: usize,
    pub base_delay: Duration,
    pub max_delay: Duration,
}

impl RetryConfig {
    fn validate(&self) -> Result<(), &'static str> {
        if self.max_attempts == 0 || self.base_delay.is_zero() || self.max_delay < self.base_delay {
            return Err("invalid retry config");
        }
        Ok(())
    }
}

struct PriceDiff {
    changed: Vec<(AccountKey, (u64, u64))>,
}

fn check_code(raw: &str, allow_dot: bool) -> bool {
    !raw.is_empty() && raw.bytes().all(|b| b.is_ascii_lowercase() || (allow_dot && b == b'.'))
}
```

A constructor establishes the relationship between the fields. Names preserve the roles at the call site.

```rust
use std::num::NonZeroUsize;
use std::time::Duration;

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum RetryConfigError {
    ZeroBaseDelay,
    MaxDelayBelowBase,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct RetryConfig {
    max_attempts: NonZeroUsize,
    base_delay: Duration,
    max_delay: Duration,
}

impl RetryConfig {
    const fn try_new(
        max_attempts: NonZeroUsize,
        base_delay: Duration,
        max_delay: Duration,
    ) -> Result<Self, RetryConfigError> {
        if base_delay.is_zero() {
            return Err(RetryConfigError::ZeroBaseDelay);
        }
        if max_delay.as_nanos() < base_delay.as_nanos() {
            return Err(RetryConfigError::MaxDelayBelowBase);
        }
        Ok(Self {
            max_attempts,
            base_delay,
            max_delay,
        })
    }

    const fn max_attempts(&self) -> NonZeroUsize {
        self.max_attempts
    }
}

#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord)]
struct AccountKey {
    tenant: String,
    code: String,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct Change<T> {
    before: T,
    after: T,
}

struct PriceDiff {
    changed: Vec<(AccountKey, Change<u64>)>,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum CodeGrammar {
    Plain,
    Dotted,
}

fn is_valid_code(raw: &str, grammar: CodeGrammar) -> bool {
    if raw.is_empty() {
        return false;
    }
    match grammar {
        CodeGrammar::Plain => raw.bytes().all(|b| b.is_ascii_lowercase()),
        CodeGrammar::Dotted => raw.bytes().all(|b| b.is_ascii_lowercase() || b == b'.'),
    }
}
```

## Where validation belongs

Apply the same construction rules to wire input and database reads. Bound collections incrementally during decoding, rejecting the first excess element. Use derived element decoders where possible. Reject unknown fields and non-object inputs where required. Preserve the difference between omission and explicit null. Keep sensitive data out of `Debug`.

Keep invariant-bearing values private with getters. Passive input records may expose fields until conversion. Name tuple keys, swappable pairs, mode arguments and ambiguous absence. Prefer distinct operations for fixed modes. Keep simple options, immediate destructuring and stored booleans plain. Use positive exhaustive allowlists and store state-specific fields in their variants. Give deterministic results with `BTreeMap` or sorted vectors, never `IndexMap`. Only offer `Default` for a neutral state.

Sources: [Alexis King, *Parse, Don't Validate*](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/), [Rust API Guidelines (`C-CUSTOM-TYPE`)](https://rust-lang.github.io/api-guidelines/type-safety.html#arguments-convey-meaning-through-types-not-bool-or-option-c-custom-type), [Serde `#[serde(try_from)]`](https://serde.rs/container-attrs.html#serdetry_from--fromtype).
