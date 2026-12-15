# Who releases the slot?

**Counterexample.** A caller with only a borrowed prefix has to copy it. The tag also copies the key on its last use.

```rust
struct Entry {
    key: String,
    label: String,
}

fn format_tag(prefix: Option<String>, name: &str) -> Entry {
    let key = name.trim().to_owned();
    let label = match prefix {
        Some(prefix) => format!("{prefix}:{key}"),
        None => key.clone(),
    };
    Entry {
        key: key.clone(),
        label,
    }
}
```

Borrow the prefix and move the key. Without a prefix, the label needs a clone because both fields own the same text.

For queued and running Tokio work, move the permit into the future before scheduling. Abort before first poll and join to observe release. Dropping the handle alone detaches the task. Replacing the named binding with `let _ = permit;` would leave the permit with the spawner.

```rust
use tokio::sync::OwnedSemaphorePermit;
use tokio::task::JoinHandle;

struct Entry {
    key: String,
    label: String,
}

fn format_tag(prefix: Option<&str>, name: &str) -> Entry {
    let key = name.trim().to_owned();
    let label = match prefix {
        Some(prefix) => format!("{prefix}:{key}"),
        None => key.clone(),
    };
    Entry { key, label }
}

fn spawn_work(
    permit: OwnedSemaphorePermit,
    work: impl Future<Output = ()> + Send + 'static,
) -> JoinHandle<()> {
    tokio::spawn(async move {
        let _permit = permit;
        work.await;
    })
}
```
