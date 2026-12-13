# What survives cancellation

## Sending

Distinguish non-blocking rejection (`try_send` failing immediately on a full queue without extending a lock) from reserved delivery (reserving a slot, sending a command, and awaiting acknowledgment separately — where a timeout does not clear an already-installed write fence).

When cancellation must return the unsent value to the caller, wait for a [channel permit](https://docs.rs/tokio/latest/tokio/sync/mpsc/struct.Sender.html#method.reserve) inside `select!`. A losing `send(value)` arm would drop `value`. Here shutdown wins a simultaneous tie:

```rust
use tokio::sync::{mpsc, oneshot};

async fn offer<T>(
    tx: &mpsc::Sender<T>,
    value: T,
    stop: oneshot::Receiver<()>,
) -> Result<(), T> {
    tokio::select! {
        biased;
        _ = stop => Err(value),
        slot = tx.reserve() => match slot {
            Ok(permit) => {
                permit.send(value);
                Ok(())
            }
            Err(_) => Err(value),
        }
    }
}
```

Closing `stop` also signals shutdown here. `Ok(())` confirms handoff into the channel, not downstream processing. Dropping the entire future drops the local `value` with it; an already-committed duty requires an independent owner or recovery path.

Do not hold a channel permit while awaiting upstream input if doing so starves peer senders. Whenever holding a permit across an `.await`, poll `tx.closed()` so a closing receiver does not block waiting for the slot to return. Pin `reserve()` or `Mutex::lock()` across iterations when FIFO fairness matters.

## Timers and partial progress

Compute a deadline once and clamp against overflow (`Instant::now() + limit.min(max)`). Pin the timer outside `loop { select! }` and reset it only on events that actually extend the window. For periodic ticks, use `tokio::time::interval` with an explicit `MissedTickBehavior`.

When deadline expiration closes admission, put `&mut deadline` first under `biased;`. For a finite set after closing admission, drain already-ready completions even at zero remaining budget if the contract requires it. An unbounded stream of ready events can starve shutdown — verify priority under both `biased;` and `CancellationToken::run_until_cancelled`.

Never race unguarded partial-progress futures (`read_exact`, `write_all`, open SQL queries, `Transaction::commit()`). Account for bytes already consumed and external side effects: cancelling an `.await` never proves rollback.

## Claims and wakeups

Arm claim cleanup at publication (before the first poll if spawned). Keep happy-path completion explicit; let abnormal exits retire only the claim this task still owns (checked by channel/token identity so an old owner can never evict a newer claim for the same key). Use plain `Drop` when every exit releases identically, and `std::mem::DropGuard` (Rust 1.100+, or a small local RAII guard on earlier MSRVs) when completion and abandonment differ.

Under a short synchronous lock (`parking_lot::Mutex` or non-awaited `std::sync::Mutex`), publish coherent state and move retired buffers and wakeup channels out. Drop the guard before freeing collections or notifying waiters. Prefer `watch` when waiters need both latest state and notification; with `Notify`, prove no lost wakeup can occur (avoid `notify_waiters()` before a waiter enables `notified()`). Test leader abandonment before first poll, leader panic, and single follower departure.

Sources: [Oxide RFD 400: Cancel Safety in Async Rust](https://rfd.shared.oxide.computer/rfd/400), [Alice Ryhl, *Actors with Tokio*](https://ryhl.io/blog/actors-with-tokio/), [Mara Bos, *Rust Atomics and Locks* (Ch. 1–4)](https://marabos.nl/atomics/).
