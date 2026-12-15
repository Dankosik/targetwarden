# Audit after the first green checks

Stay in the same session. Continue from the verified snapshot with the contract, original and current code, callers, tests and raw check results available. Pass only new evidence or pointers. Skip repeated design guides unless a decision needs them. Recover any missing context before judging. Read from the crate root through the touched production code. Leave unrelated code alone. Do only the assigned step.

## Step 1 — Challenge the implementation

Try to falsify the guarantees where mistakes would be costly.

- Can oversized input allocate before a bound is checked? Can omission, null and a wrong wire shape become indistinguishable? Check both ends of broken references, outer and inner context, single rendering of causes and redaction.
- Trace a claim through deadlines, liveness and capacity in the same critical section. Check overlapping barriers, cancellation, unwind, immediate sealing on handle drop and actual worker outcomes on forced teardown. Look for large scans, allocations, drops and wakeups under locks.
- Follow the checked value through retries, refusal, cancellation and forced exits. Check direction, equality at boundaries, call versus poll time, preview purity and partial progress. A rejected operation must leave exactly the state the next caller expects.
- Exercise any uncovered internal ceiling with a focused `#[cfg(test)]` unit test when it cannot be reached publicly. Never mount integration tests into production with `#[path]`.

Reproduce each real defect, keep the failing regression, fix the cause and show the passing result. Stop here for Step 1 assignments.

## Step 2 — Read the result as its next owner

Only for the in-session path after Step 1 is green. The full path uses [revision](revision-pass.md).

Keep behavior fixed. Start at a real call without relying on what you remember of the implementation. Would the caller mistake acceptance for completion? Give each invariant one owner. Remove machinery that adds no decision, use standard operations and separate distinct responsibilities. Put the public contract first, with named exports and clear phases. Preserve every named outcome, state and error variant. Make modes, same-type roles and effects clear at the call site. Classify closed outcomes exhaustively. Borrow for inspection, move on last use and keep resources with the work.

Preserve error order, lazy evaluation, individual writes and partial success. Protect redaction and bounds. No `unwrap()`, `expect()`, `panic!`, unchecked runtime indexing or explanatory comments outside [Comment hygiene](responsibility.md#comment-hygiene).

Recheck affected behavior, formatting and strict lints after edits. Return findings and verification for the assigned step.
