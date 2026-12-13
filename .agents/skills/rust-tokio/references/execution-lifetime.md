# When to release a permit

What does the slot bound, and at what moment may the next unit of work start? Keep the permit with the work until that moment. One owner is usually enough.

If you bound queued and running work, acquire `OwnedSemaphorePermit` **before** calling `spawn_blocking`. Once started, a blocking closure [keeps running](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) even after `abort()`, whereas a caller waiting on it can cancel early.

In the first example the slot bounds only execution. In the second it stays held until the caller decides whether to publish the result. The return type makes the contract visible: `Result<(OwnedSemaphorePermit, T), E>` passes the permit back only when there is a value to publish, whereas `(OwnedSemaphorePermit, Result<T, E>)` would keep the slot pinned on an unread error.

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

- **Compute only:** bind a named variable (`let _capacity = permit;`, never `let _ = permit;`, which drops immediately) so the slot stays held until closure exit or unwind without delaying the next caller once compute finishes.
- **Until publication decision:** return the permit alongside the staged value so the caller rechecks state and epoch, publishes or discards the result, and then drops the permit.
- **Until two independent halves finish:** when two concurrent parts of one operation (such as replay and cancelled-load cleanup) can finish in either order, `Arc<OwnedSemaphorePermit>` holds one slot until the last owner drops.

These examples define lifetime only. Separately specify who supervises completion and panics after a caller disconnects, and how queue depth and residual work are bounded. A permit does not reap the `JoinHandle` — hand supervision to an explicit lifecycle owner or `JoinSet`.

Source: [Tokio `spawn_blocking` contract](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html).
