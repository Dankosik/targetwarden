# Independent tests for a frozen implementation

Read the contract and implementation directly. For existing code, start from `git diff <base>..HEAD`. Your job is to find behavior the implementation could get wrong. Keep production, existing immutable tests, manifests and lockfiles unchanged.

Write deterministic tests that would fail if each material contract rule or production branch were broken. Cover transitions and their exits, including rejection, cancellation, unwind and cleanup where applicable. Check the return and what the next caller can observe. Choose a case that disproves a plausible misreading of the contract. The same error can leave a retry facing the pending item, skipping it or repeating an earlier success. Include boundaries, order of errors, units and canary values for redaction. For rules over many possible inputs, add a small deterministic sequence or input generator when examples cannot establish the property. Avoid wall-clock sleeps and unnecessary frameworks.

Put observable contracts in `tests/`. Reserve focused `#[cfg(test)]` unit tests in `src/` for private algorithms and unreachable internal limits. No nested manifests. Preserve failing tests that expose genuine defects. Correct a test only when the contract disproves its expectation. Do not repair production yourself.

Run formatting, test compilation with `--no-run` and strict all-target Clippy with `-D warnings`. Report what each red test falsifies. Verify production is unchanged through the assigned freeze check.
