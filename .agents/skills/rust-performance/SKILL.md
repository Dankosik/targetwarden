---
name: rust-performance
description: >-
  Rust profiling and performance verification: tail latency, throughput, allocations, retained
  memory, mmap vs anonymous RSS, enum/struct layout, hot-path idioms, and build profiles.
license: MIT OR Apache-2.0
---

# Rust Performance

Establish the workload, baseline measurement, target metric, and resource bounds before changing code. Growth in `VmRSS` on memory-mapped workloads can reflect page-cache `mmap` pages rather than heap leaks — check anonymous RSS (`RssAnon`) and heap profiles before diagnosing a leak, and remember even anonymous growth alone does not prove an unbounded leak.

Measure release-profile builds repeatedly on comparable hardware with identical inputs, toolchain, and Cargo features. Report variance, profiler overhead, and material side effects. Distinguish p99 tail latency from throughput, allocation count, retained memory, startup time, binary size, and peak RSS. When clients wait for the final byte, measuring only until handler return misses body streaming cost.

Preserve all queue, cache, buffer, and background-task bounds, backpressure, and panic isolation. Inspect scans, allocations, and buffer drops under held locks. For a measured bottleneck, consult [hot-path idioms and their costs](references/hot-path-idioms.md). Keep the simpler correct form whenever measurements are inconclusive.

When profiling stripped release binaries, build a comparable optimized profile with debug symbols (`strip = "none"` or line tables) for stack attribution. Weigh allocator, LTO, `codegen-units`, and panic-strategy changes against compile time, binary size, and startup latency. Label static audits as hypotheses, and state the regression threshold that would revert the change.
