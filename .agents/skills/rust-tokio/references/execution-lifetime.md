# When to release a permit

What does the slot bound, and at what moment may the next unit of work start? Keep the permit with the work until that moment. One owner is usually enough.

If you bound queued and running work, acquire `OwnedSemaphorePermit` **before** calling `spawn_blocking`. Once started, a blocking closure [keeps running](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) even after `abort()`, whereas a caller waiting on it can cancel early.

Both jobs arrive with a permit, so queued time counts. In `compute` the slot covers the call to `build`. In `try_stage` a successful result keeps it through the publication decision. Returning `(OwnedSemaphorePermit, Result<T, E>)` would also hold it on an unread error.

```rust
use tokio::sync::OwnedSemaphorePermit;
use tokio::task::{JoinHandle, spawn_blocking};

fn compute<T: Send + 'static>(
    permit: OwnedSemaphorePermit,
    build: impl FnOnce() -> T + Send + 'static,
) -> JoinHandle<T> {
    spawn_blocking(move || {
        let _capacity = permit;
        build()
    })
}

fn try_stage<T: Send + 'static, E: Send + 'static>(
    permit: OwnedSemaphorePermit,
    build: impl FnOnce() -> Result<T, E> + Send + 'static,
) -> JoinHandle<Result<(OwnedSemaphorePermit, T), E>> {
    spawn_blocking(move || {
        let value = build()?;
        Ok((permit, value))
    })
}
```

- **Compute only:** `let _capacity = permit;` moves the permit into a local held through `build()`, including unwind. Never rely on [`let _ = permit;`](https://doc.rust-lang.org/reference/types/closure.html#wildcard-pattern-bindings) to hold the slot. If that's the only mention of `permit` in a `move` closure, the outer scope keeps it and can release it before the work starts. A temporary from `let _ = semaphore.try_acquire()?;` drops at the semicolon. Use `drop(permit)` for explicit release.
- **Until publication decision:** return the permit alongside the staged value so the caller rechecks state and epoch, publishes or discards the result, and then drops the permit.
- **Until two independent halves finish:** when two concurrent parts of one operation (such as replay and cancelled-load cleanup) can finish in either order, `Arc<OwnedSemaphorePermit>` holds one slot until the last owner drops.

These examples define lifetime only. Separately specify who supervises completion and panics after a caller disconnects, and how queue depth and residual work are bounded. A permit does not reap the `JoinHandle` — hand supervision to an explicit lifecycle owner or `JoinSet`.

Source: [Tokio `spawn_blocking` contract](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html).
