---
name: rust-tokio
description: >-
  Tokio async cancellation and ownership: select!, mpsc::reserve(), pinned timers, locks,
  singleflight/claims, spawn_blocking permit custody, bounded fan-out, and task shutdown.
license: MIT OR Apache-2.0
---

# Rust Tokio

When can the next unit of work be accepted? Who can still write or publish a result after the caller cancels? A refactor must preserve both answers.

**Admission.** Bound work before launching it. Move blocking and CPU-heavy operations — synchronous I/O, `Condvar` waits, heavy compute — off async worker threads to prevent executor starvation. For `spawn_blocking` and work that can outlive the caller, read [execution lifetime](references/execution-lifetime.md) first: compute completion and permission to start the next job can occur at different moments.

**Shared state.** When writes serialize behind an exclusive lock, wait your turn before acquiring a shared pool connection whenever possible. Recheck admission, cache state, and epoch after waiting. The moment other tasks can observe a claimed key or singleflight slot, arm RAII / `DropGuard` release on cancel or unwind — even before the task's first poll. On failure, cancellation, or unwind, retire only the claim you still own and give waiting followers either a terminal outcome or a clean retry. For database writes, also consult [rust-postgres](../rust-postgres/SKILL.md).

Preserve transition integrity. Separate dropping retired buffers and waking waiters (`Notify`, `watch`, `oneshot`, `Semaphore::close`) from the critical section. Never suspend with a broken invariant or await shared shutdown while holding a mutex. Recover a poisoned `std::sync::Mutex` only if invariants survive unwind. Use `Relaxed` for independent counters, `Release`/`Acquire` to publish related state, and `SeqCst` only when multiple atomics require a single global order.

**Waiting.** For `select!`, channels, timers, claims, and wakeups, read the matching section of [cancellation and leases](references/cancel-and-leases.md). Cap consecutive ready-event drains so timers and shutdown still run.

**Tasks.** Bound concurrent tasks before spawning (`buffer_unordered(limit)` with `limit >= 1`, never `0`, or `JoinSet` + `Semaphore`). Reap completions continuously. Distinguish unexpected worker exit or panic from requested shutdown. Stop or join task producers before calling `TaskTracker::close()`.
