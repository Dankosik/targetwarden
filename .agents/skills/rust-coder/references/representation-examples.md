# What can a caller get wrong?

**Counterexample.** After validation a caller can still set the delay to zero. A tuple key, a change pair and a mode flag leave roles implicit.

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

Only the retry module and its descendants can build the checked value directly. Route decoders through the same constructor. Here static configurations need a `const fn`, so compare exact nanoseconds. At runtime prefer `max_delay < base_delay`.

The price list records events in order, including repeated keys. Dotted mode allows a dot anywhere, even by itself.

```rust
use std::num::NonZeroUsize;
use std::time::Duration;

#[derive(Clone, Copy, Debug)]
struct RetrySettings {
    max_attempts: NonZeroUsize,
    base_delay: Duration,
    max_delay: Duration,
}

mod retry {
    use super::RetrySettings;

    #[derive(Clone, Copy, Debug)]
    pub(super) struct RetryConfig(RetrySettings);

    #[derive(Clone, Copy, Debug, PartialEq, Eq)]
    pub(super) enum RetryConfigError {
        ZeroBaseDelay,
        MaxDelayBelowBase,
    }

    impl RetryConfig {
        pub(super) const fn try_new(settings: RetrySettings) -> Result<Self, RetryConfigError> {
            if settings.base_delay.is_zero() {
                return Err(RetryConfigError::ZeroBaseDelay);
            }
            if settings.max_delay.as_nanos() < settings.base_delay.as_nanos() {
                return Err(RetryConfigError::MaxDelayBelowBase);
            }
            Ok(Self(settings))
        }

        pub(super) const fn settings(&self) -> &RetrySettings {
            &self.0
        }
    }
}

#[derive(Clone, Debug, PartialEq, Eq)]
struct AccountKey {
    tenant: String,
    code: String,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct PriceChange {
    before: u64,
    after: u64,
}

struct PriceDiff {
    changed: Vec<(AccountKey, PriceChange)>,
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
