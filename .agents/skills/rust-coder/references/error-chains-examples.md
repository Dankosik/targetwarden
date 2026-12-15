# What survives a failure?

**Counterexample.** A reason string hides the missing relation. A reporter walking the chain prints the I/O cause twice.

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

Keep both IDs for a broken link, the repeat index for a duplicate and the path for a read failure. This internal reporter can safely render the IDs, paths and source chain.

```rust
use std::error::Error;
use std::fmt;
use std::path::PathBuf;

#[derive(Debug)]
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
