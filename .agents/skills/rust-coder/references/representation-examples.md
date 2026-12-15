# What can a caller get wrong?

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
