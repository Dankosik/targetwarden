# Mutation triage

Separate caught, missed, timed out and unviable mutations in the diff-scoped report. A failed baseline proves nothing. Reproduce timeouts at the same scope with adequate resources and investigate persistent hangs. Keep unresolved timeouts separate.

For every significant survivor, trace the effect against the contract. Cover a missing case with a deterministic test that fails under that mutation. If production is wrong, fix the cause and add the regression. Delete dead guards or branches. Justify equivalent mutations. For an invisible performance optimization, use a focused internal check or record why it remains untouched.

Put observable behavior in `tests/`. Reserve `#[cfg(test)]` unit tests for private logic and unreachable limits. Preserve valid tests, public API, manifests, locks and immutable paths. No wall-clock sleeps.

Verify affected tests, formatting and strict Clippy. Rerun relevant mutations. Report decisions, unresolved timeouts and incomplete runs.
