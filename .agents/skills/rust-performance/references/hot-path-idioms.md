# Hot-path idioms without premature complexity

Consult the section that matches a measured cost. Choose the simplest form that meets it.

## Outlining generic entry points and zero-alloc lookups

Count a bounded batch of nonempty tags from zero. On a hit `get_mut` avoids making an owned key. A miss needs another search for insertion. Compare with `*counts.entry(tag.to_owned()).or_default() += 1;` at your hit rate. For an owned tag start with `entry(tag)`.

```rust
use std::collections::BTreeMap;

fn count_tag(counts: &mut BTreeMap<String, usize>, tag: &str) {
    if let Some(slot) = counts.get_mut(tag) {
        *slot += 1;
        return;
    }
    counts.insert(tag.to_owned(), 1);
}
```

A large generic function used with many types may benefit from a concrete inner function. Compare binary size before keeping the split.

## Boxing cold variants, streaming formatters, and explicit flushes

Boxing a rare large variant can reduce hot frame size at the cost of allocation and indirection. Check layout and frequency before changing representation. For plain comma separation on Rust 1.93+, `fmt::from_fn` can write directly to an existing sink. Use `items.join(",")` when you need a `String`. Neither escapes CSV fields.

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
