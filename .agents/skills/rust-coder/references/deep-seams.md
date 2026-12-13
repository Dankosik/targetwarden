# Coordination and visible effects

Let the coordinator show the order of decisions and actions. Put each transition with the state it changes. Keep payload, charge and retry information together. Use variants for exclusive phases such as `Running(handle)` and `Finished(outcome)`. Share lifecycle logic across sibling paths.

Check eligibility, deadlines and shutdown under the lock that claims work. Give overlapping barriers fixed monotonic targets so later arrivals cannot starve them. Keep critical sections small. On forced teardown join active workers and retain their actual outcomes before cancelling queued work. Dropping the coordinator seals admission with an immediate deadline. Pass time directly to a pure decision when it needs independent testing.

## Can you see what changes?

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

## Reading a loop

Use the form that exposes the unit of work and the stopping rule. Keep simple pure transformations direct. A plain loop often reads best when a call has effects, updates two outputs or combines optional results with errors. Keep writes visible outside conditions and combinators. Never publish success from `Drop`. Preserve progress on early return and avoid manufacturing an `Option` solely to move a value out again. Match your own variants exhaustively. Reserve catch-alls for foreign or numeric types.

Sources: [John Ousterhout, *A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php), [matklad, *Push Ifs Up and Fors Down*](https://matklad.github.io/2023/11/15/push-ifs-up-and-fors-down.html), [Thomas Eizinger, *sans-IO in Rust*](https://www.firezone.dev/blog/sans-io).
