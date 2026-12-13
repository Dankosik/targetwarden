# Ownership and resource lifetime

Borrow for inspection and move on last use. Keep owned data for stored or spawned work. A clone is justified when two owners still need the value. Preserve a settled API if changing it would save only a cheap clone.

## Who releases the slot?

The first task updates its counter only on normal completion. The tag also copies the key after its last use.

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

trait Executor {
    fn spawn(&self, job: Box<dyn FnOnce() -> usize + Send + 'static>);
}

struct Entry {
    key: String,
    label: String,
}

fn format_tag(prefix: Option<String>, name: &str) -> Entry {
    let owned = name.trim().to_owned();
    let label = match prefix {
        Some(p) => format!("{p}:{owned}"),
        None => owned.clone(),
    };
    Entry {
        key: owned.clone(),
        label,
    }
}

fn spawn_work(exec: &impl Executor, in_flight: &Arc<AtomicUsize>, bytes: Vec<u8>) {
    in_flight.fetch_add(1, Ordering::AcqRel);
    let counter = Arc::clone(in_flight);
    exec.spawn(Box::new(move || {
        let len = bytes.len();
        counter.fetch_sub(1, Ordering::AcqRel);
        len
    }));
}
```

The second task owns a permit before scheduling. Dropping the task releases it even before the first poll. A separate label still needs its own string.

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

trait Executor {
    fn spawn(&self, job: Box<dyn FnOnce() -> usize + Send + 'static>);
}

struct Entry {
    key: String,
    label: String,
}

struct SlotPermit(Arc<AtomicUsize>);

impl Drop for SlotPermit {
    fn drop(&mut self) {
        self.0.fetch_sub(1, Ordering::AcqRel);
    }
}

fn format_tag(prefix: Option<&str>, name: &str) -> Entry {
    let owned = name.trim().to_owned();
    let label = match prefix {
        Some(p) => format!("{p}:{owned}"),
        None => owned.clone(),
    };
    Entry { key: owned, label }
}

fn spawn_work(exec: &impl Executor, in_flight: &Arc<AtomicUsize>, bytes: Vec<u8>) {
    in_flight.fetch_add(1, Ordering::AcqRel);
    let permit = SlotPermit(Arc::clone(in_flight));
    exec.spawn(Box::new(move || {
        let _permit = permit;
        bytes.len()
    }));
}
```

## Shared work

When can the next operation start? Keep the permit with the work until then. Prefer one owner. A result awaiting publication may need to carry the permit back. Share a permit only when independent parts of one operation can each finish last. See [execution lifetime](../../rust-tokio/references/execution-lifetime.md).

Use `DropGuard` when completion and abandonment differ. Offer explicit async close when teardown can fail or suspend. See [cancellation and leases](../../rust-tokio/references/cancel-and-leases.md).

Borrow disjoint fields directly under `&mut self` or one coherent lock. On frequent hits try `get_mut` before copying a key. Expose read-only streams by reference. Prepare fallible work outside locks. Use `take` or `replace` only when the replacement stays valid on every exit. Drop retired buffers and wake waiters after unlocking.

Use `impl AsRef<Path>` at boundaries with multiple caller types and a concrete `&Path` inside.

Sources: [Jon Gjengset, *Rust for Rustaceans* (Ch. 3)](https://nostarch.com/rust-rustaceans), [Mara Bos, *Rust Atomics and Locks* (Ch. 1)](https://marabos.nl/atomics/), [Oxide RFD 400](https://rfd.shared.oxide.computer/rfd/400).
