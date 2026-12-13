# Errors callers can use

A caller should know what failed, where and what to do next. Separate remedies with variants and keep disjoint failure phases distinct. Internal causes with one remedy can share a variant. Use an opaque wrapper if callers only need queries. Mark evolving public errors `#[non_exhaustive]`. Keep driver errors inside the crate.

## What survives a failure?

Here the missing relation disappears into a reason string. Printing the cause here also duplicates it when the boundary walks the chain.

```rust
use std::error::Error;
use std::fmt;

#[derive(Debug)]
enum RoutingError {
    Invalid { id: String, reason: &'static str },
    Io(std::io::Error),
}

impl fmt::Display for RoutingError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::Invalid { id, reason } => write!(f, "invalid entry {id}: {reason}"),
            Self::Io(err) => write!(f, "read routing table: {err}"),
        }
    }
}

impl Error for RoutingError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            Self::Invalid { .. } => None,
            Self::Io(err) => Some(err),
        }
    }
}
```

Keep both ends of a broken relation and the relevant location. Assume identifiers and paths below are safe to display.

```rust
use std::error::Error;
use std::fmt;
use std::path::PathBuf;

#[derive(Debug)]
#[non_exhaustive]
enum RoutingError {
    DuplicateEntry {
        index: usize,
        id: String,
    },
    UnknownTarget {
        entry_id: String,
        missing_target: String,
    },
    ReadFile {
        path: PathBuf,
        source: std::io::Error,
    },
}

impl fmt::Display for RoutingError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::DuplicateEntry { index, id } => {
                write!(f, "duplicate routing entry `{id}` at index {index}")
            }
            Self::UnknownTarget {
                entry_id,
                missing_target,
            } => write!(
                f,
                "routing entry `{entry_id}` references unknown target `{missing_target}`"
            ),
            Self::ReadFile { path, .. } => write!(f, "read routing table {}", path.display()),
        }
    }
}

impl Error for RoutingError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            Self::ReadFile { source, .. } => Some(source),
            Self::DuplicateEntry { .. } | Self::UnknownTarget { .. } => None,
        }
    }
}
```

Carry outer context such as a file path through parse errors too. Keep the inner entry, field or line and the original cause. Let `source()` own that cause and omit it on leaf errors. Use transparent routing only when adding no context. Avoid blanket conversions that lose the operation. Keep messages lowercase without trailing punctuation and stable metric labels separate.

Return rejected owned data through `into_payload(self)`. Implement redacted `Debug` without requiring `T: Debug`. Exclude secrets, PII and raw untrusted values from every layer, including deserialization, `Display` and the entire source chain.

Sources: [Sabrina Jewson, *Modular Errors in Rust*](https://sabrinajewson.org/blog/errors), [BurntSushi, *Error Handling in Rust*](https://blog.burntsushi.net/rust-error-handling/), [Rust API Guidelines (`C-GOOD-ERR`)](https://rust-lang.github.io/api-guidelines/).
