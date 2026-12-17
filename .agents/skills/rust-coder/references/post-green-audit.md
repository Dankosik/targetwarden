# Audit after the first green checks

Stay in the same session. Continue from the verified snapshot with the contract, diff, callers, tests, and raw check results already in context — skip re-reading design guides unless a specific decision needs one. Read from the crate root through touched production code, leave unrelated code alone, and run only the assigned step.

## Step 1 — Falsify the implementation

Try to break the guarantees where mistakes are costly:

- **Boundaries & errors:** can oversized input allocate before bounds checking? Can omission, explicit `null`, and invalid wire shapes collapse? Do errors preserve both ends of broken relations, outer/inner context, single cause rendering, and full-chain redaction?
- **Concurrency & locks:** are claims, deadlines, liveness, and capacity checked in one critical section (no TOCTOU)? Check barrier starvation, cancellation, unwind, handle-drop/teardown semantics, and scans, allocations, drops, or wakeups under held locks.
- **Post-failure state:** follow checked values through retries, rejection, cancellation, and forced exits (direction, boundary equality, call vs poll time, read-only query purity, partial progress). Does a rejected operation leave the exact state the next caller expects?
- **Internal ceilings:** exercise uncovered internal ceilings with a focused `#[cfg(test)]` unit test when unreachable publicly; never mount integration tests into production with `#[path]`.

Reproduce each real defect red, keep the regression, fix the causal owner, and show green. Stop here for Step 1 assignments.

## Step 2 — Read cold as the next maintainer

Only for the in-session path after Step 1 is green (the full workflow uses [revision](revision-pass.md)).

Keep observable behavior fixed. Start at a real call site without relying on implementation memory: would a caller mistake acceptance for completion, or fail to see which writes precede a fallible call? Give each invariant one owner, delete machinery that carries no decision, put public contracts first, and preserve all error precedence, lazy evaluation, partial progress, redaction, bounds, no-panic rules, and [Comment hygiene](responsibility.md#comment-hygiene). Leave sound code alone.

Recheck affected tests, formatting, and strict lints after edits. Return findings and verification for the assigned step.
