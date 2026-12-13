# Hot-path idioms without premature complexity

Consult the section that matches a measured cost. Choose the simplest form that meets it.

## Outlining generic entry points and zero-alloc lookups

A concrete inner function may reduce code size when a large generic entry point is instantiated for many types. Check the binary before adding the seam. For frequent hits with borrowed keys, `get_mut` saves a key allocation. On a miss it adds a lookup. Compare `entry(key)` when keys are owned or misses dominate.

```rust
use std::collections::BTreeMap;
use std::path::Path;

fn count_extension(counts: &mut BTreeMap<String, usize>, path: impl AsRef<Path>) {
    count_extension_inner(counts, path.as_ref());
}

fn count_extension_inner(counts: &mut BTreeMap<String, usize>, path: &Path) {
    let ext = path
        .extension()
        .and_then(|raw| raw.to_str())
        .unwrap_or("");
    if let Some(slot) = counts.get_mut(ext) {
        *slot += 1;
        return;
    }
    counts.insert(ext.to_owned(), 1);
}
```

## Boxing cold variants, streaming formatters, and explicit flushes

Boxing a rare large variant can reduce hot frame size at the cost of allocation and indirection. Check layout and frequency before changing representation. For output consumed once, `fmt::from_fn` can stream items without building a `Vec<String>`.

```rust
use std::fmt;

struct Diagnostics {
    header: [u8; 256],
}

enum DecodeError {
    Empty,
    Corrupt(Box<Diagnostics>),
}

fn join_comma(items: &[&str]) -> impl fmt::Display {
    fmt::from_fn(move |f| {
        for (index, item) in items.iter().enumerate() {
            if index > 0 {
                f.write_str(",")?;
            }
            f.write_str(item)?;
        }
        Ok(())
    })
}
```

Reuse caller buffers with `dst.clone_from(&src)`, drop spare capacity on long-lived uniquely owned collections with `Box<[T]>` / `Box<str>`, and use `Arc<str>` only when ownership is shared. Flush buffered writers explicitly: `.flush()` on `std::io::BufWriter` (drop ignores flush errors), `.flush().await` on `tokio::io::BufWriter` (drop silently discards buffered bytes), and `.shutdown().await` only when owning stream EOF (never on a temporary wrapper around a borrowed/reused `TcpStream`, where it performs a TCP half-close).

**When to stay plain:** keep direct unboxed representations and non-outlined helpers on cold paths when neither measurements nor clear variant skew justify indirection.

Sources: [Nicholas Nethercote, *The Rust Performance Book*](https://nnethercote.github.io/perf-book/), [Clippy `large_enum_variant`](https://rust-lang.github.io/rust-clippy/master/index.html#large_enum_variant), and [`std::fmt::from_fn`](https://doc.rust-lang.org/std/fmt/fn.from_fn.html).
