---
name: rust-debugging
description: >-
  Causal Rust diagnostics: failing or flaky tests, async hangs and deadlocks, wrong responses,
  mutation-test timeouts, borrow/lifetime traces, startup rejections, and teardown overruns.
license: MIT OR Apache-2.0
---

# Rust Debugging

Locate the earliest observable divergence between intended and actual behavior. Which single observation separates the competing explanations? Reproduce the failure at the narrowest layer that preserves its cause, changing one condition at a time.

- On mutation-test timeouts, verify whether the test even started — CPU oversubscription (`-j`) or build-scheduler queuing also consumes timeout budget. Reproduce at the same scope under adequate resources before classifying a hang.
- If work started, find the last completed event. Who holds the slot or pool connection, can the runtime poll the timer, who wakes waiters after leader cancellation or panic? Separate virtual Tokio `pause()` time from real blocking I/O. After a lost response or dropped commit, determine the actual operation outcome before retrying.
- On startup or request failures, trace the full `Error::source()` chain and where the panic hook is installed. Preserve secret/PII redaction in every diagnostic probe. If `[profile.dev]` uses `debug = "line-tables-only"`, build into a separate target directory with full debuginfo only when stepping through locals in `lldb`/`gdb`.
- On borrow or lifetime errors, trace the last use of each value by every owner before adding `.clone()`, `Arc`, or shared locks.

Separate pre-existing baseline failures from regressions of the current change. When a hypothesis is falsified, replace it rather than stacking retries or longer sleeps. State clearly what is proven and what remains unknown. When fixing, repair the causal owner where the wrong decision is made, replay the original reproducer, keep focused product regression coverage, and remove all temporary probes.
