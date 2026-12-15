# Can you see what changes?

**Counterexample.** The catch-all counts `Rejected` as cancelled. The repeated push and the write inside `and_then` work, but make the common effects harder to spot.

Both versions count one bounded batch from zero. Rejections before execution should leave run counters alone. Here `.ok()` is intentional because missing and malformed terms are both skipped. If callers need the error, `candidate.map(str::parse::<u32>).transpose()` preserves it.

```rust
#[derive(Clone, Copy)]
enum Priority {
    Normal,
    Expedited,
}

#[derive(Clone, Copy)]
enum JobError {
    Rejected,
    Failed,
    Panicked,
    Cancelled,
}

struct Counters {
    failed: u64,
    panicked: u64,
    cancelled: u64,
}

fn push_priority(priority: Priority, out: &mut Vec<&'static str>) {
    match priority {
        Priority::Normal => out.push("normal"),
        Priority::Expedited => out.push("expedited"),
    }
}

fn record_term(candidate: Option<&str>, used: &mut Vec<u32>) -> Option<u32> {
    candidate.and_then(|text| {
        let term = text.parse::<u32>().ok()?;
        used.push(term);
        Some(term)
    })
}

fn count_job_error(err: JobError, counters: &mut Counters) {
    match err {
        JobError::Failed => counters.failed += 1,
        JobError::Panicked => counters.panicked += 1,
        _ => counters.cancelled += 1,
    }
}
```

Compute the value first and write once where ordering permits. Match the same input exhaustively so a new case requires a decision.

```rust
#[derive(Clone, Copy)]
enum Priority {
    Normal,
    Expedited,
}

#[derive(Clone, Copy)]
enum JobError {
    Rejected,
    Failed,
    Panicked,
    Cancelled,
}

struct Counters {
    failed: u64,
    panicked: u64,
    cancelled: u64,
}

fn push_priority(priority: Priority, out: &mut Vec<&'static str>) {
    let label = match priority {
        Priority::Normal => "normal",
        Priority::Expedited => "expedited",
    };

    out.push(label);
}

fn record_term(candidate: Option<&str>, used: &mut Vec<u32>) -> Option<u32> {
    let term = candidate?.parse::<u32>().ok()?;

    used.push(term);
    Some(term)
}

fn count_job_error(err: JobError, counters: &mut Counters) {
    match err {
        JobError::Rejected => {}
        JobError::Failed => counters.failed += 1,
        JobError::Panicked => counters.panicked += 1,
        JobError::Cancelled => counters.cancelled += 1,
    }
}
```
