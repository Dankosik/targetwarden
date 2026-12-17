---
name: rust-testing
description: >-
  Rust testing strategy and audit: minimal proving layer, Mutation Mental Test & cargo-mutants,
  compile_fail doctests, paused Tokio time vs real I/O, deterministic sync, and nextest/filtered
  zero-test traps.
license: MIT OR Apache-2.0
---

# Rust Testing

Apply the Mutation Mental Test: which plausible contract violation would break this test? Pick the narrowest layer where the distinction is observable. Keep the decisive input, event order, and an expected result derived independently of the implementation visible in the test body. A small local helper can hide transport wiring and return the real response. Respect role boundaries and file freezes.

- Verify pure logic directly by passing clocks, IDs, or seeds as parameters (no mock `Clock`/`Rng` traits); verify public contracts through the public API or client. Reserve inline `#[cfg(test)]` for private algorithms and unreachable internal ceilings.
- Verify HTTP middleware, auth precedence, and extractors on a mounted `Router` via `tower::ServiceExt::oneshot`. Verify sockets, framing, and cancellation over local loopback (`127.0.0.1:0`).
- Verify database RLS, constraints, transactions, and broker delivery against a real local engine or pooler. Never mock internal seams or drop shared external streams.

After a failure, check the state left for the next caller (follower departure and leader panic have different consequences in singleflight; rejected mutations must not evict warm cache entries). Never weaken assertions on RLS, DB constraints, money/overflow arithmetic, auth order, SSRF, rollback, or redaction. When uncertain, confirm that breaking the invariant turns the test red. Targeted `cargo mutants --package <pkg> --file <path>` complements phase checks.

`tokio::time::pause()` freezes Tokio's monotonic clock. That clock can advance explicitly or automatically while real time continues independently. Auto-advance can exhaust a connection acquire timeout before real blocking I/O finishes. Wait for an observable event (`oneshot`, `watch`, `Barrier`, `Notify`), then test deadlines without wall-clock sleeps, and join test-owned tasks on exit.

Filtered test commands (`cargo test <filter>`, `cargo nextest run <filter>`) can exit `0` with zero executed tests — always check executed test names and non-zero counts. `cargo nextest` and `--tests`/`--lib` skip doctests; run `cargo test --doc -p <pkg>` explicitly for `compile_fail` boundaries. For utility scripts, CI workflows, infrastructure, and test helpers, use [native validators and live runs](../engineering-craft/SKILL.md#utility-scripts-and-verification) with zero unit tests.
