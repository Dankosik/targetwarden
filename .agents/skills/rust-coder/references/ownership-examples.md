# Who releases the slot?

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
