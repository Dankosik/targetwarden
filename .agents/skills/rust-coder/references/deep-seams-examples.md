# Can you see what changes?

Here branches repeat a write, a conversion changes a collection, and the catch-all silently classifies new failures.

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

Compute the value first and write once where ordering permits. The smaller failure type lets the compiler flag new cases.

```rust
#[derive(Clone, Copy)]
enum Priority {
    Normal,
    Expedited,
}

#[derive(Clone, Copy)]
enum RunFailure {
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
    let text = candidate?;
    let Ok(term) = text.parse::<u32>() else {
        return None;
    };

    used.push(term);
    Some(term)
}

fn count_run_failure(err: RunFailure, counters: &mut Counters) {
    match err {
        RunFailure::Failed => counters.failed += 1,
        RunFailure::Panicked => counters.panicked += 1,
        RunFailure::Cancelled => counters.cancelled += 1,
    }
}
```
