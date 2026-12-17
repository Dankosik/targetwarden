# Full Rust workflow

Use fresh native subagents. Give each one phase, contract, immutable base SHA, checkout, scope, required outputs and paths to the relevant brief and evidence. Keep full results accessible. Pass the exact command, inputs, outcome, test counts and failure diagnostics once. Reuse matching [verification results](pipeline.md). No nested pipelines or agent launch scripts.

## Contract

If the public Rust API or wire contract changes, run [Session 0](api-architect.md) once. Preserve untouched bodies and tests. Have a fresh read-only reviewer inspect the compiling zero-logic skeleton with [api-critic](api-critic.md). Resolve confirmed findings, recheck and commit the contract. Otherwise the starting HEAD fixes the contract. Keep any required design review before implementation.

## Implementation choice

Choose two parallel branches (A & B) when there is a genuine, load-bearing internal design trade-off (such as concurrency/locking model, state representation, or recovery protocol) or when dual-branch delivery is explicitly requested.

Choose single-branch **B** when only one natural internal design exists — do not manufacture artificial opposing stances just to run two clones. Single-branch B keeps its independent `whitebox-test-author`, fresh `mech-critic`, production freeze, unified repair pass, audit Step 1, [mutation](#mutation), cold revision, and independent review, while recording cross-tests and selection as omitted. If scope grows into a real architectural fork, branch both A and B from the frozen contract.

## Independent implementations

Use isolated clones at the contract commit. For two branches, start A and B concurrently with short opposing positions on the most consequential genuine internal choice. Leave both unforced if only one natural approach exists. Use idiomatic Rust, existing dependencies and standard primitives. No unapproved dependencies, custom replacements or speculative layers.

- **A.** A fresh implementer writes production code and tests, gets green and runs [audit Step 1](post-green-audit.md). On that snapshot run one fresh read-only [mechanism critic](mech-critic.md). Repair confirmed issues with regressions.
- **B.** A fresh implementer writes only production code and commits the compiling `impl_sha`. On that commit start a fresh [white-box test author](whitebox-test-author.md) and one fresh read-only [mechanism critic](mech-critic.md) **in parallel**, giving the critic a separate clean view. Verify production freeze on the test author's changes before repair (`git status --porcelain -uall`, `git diff --name-only <impl_sha>`, and `git diff <impl_sha> -- '*.rs'`, or the repository's prod-freeze check). Retain real red tests. Combine test failures and critic findings into one repair pass, get green and run audit Step 1. This completes B's critique.

## Synthesis for two branches

1. Freeze both green candidates. For each affected crate run both cross-test directions in parallel in separate throwaway copies (exclude `.git` and `target`). Replace each copy's `<crate_dir>/tests` with its peer's suite. Run `cargo test --locked --tests --no-fail-fast -p <pkg>` with required features. Check that the peer tests actually ran. Resolve setup, compilation and missing target issues before choosing. If no transferable integration suite exists, record the gap, never claim a cross-pass, and establish equivalent contract evidence or report the gap as pending.
2. One fresh read-only [selector](design-synthesizer.md) inspects both clones and raw results. Keep the stronger coherent core whole, take at most three compatible structural transfers, delete superseded code, and import valid counterexamples with minimal fixes. Confirm the result before retiring the losing clone.

## Mutation

Cover **every changed production package** on the selected candidate. Run diff-scoped `cargo mutants --in-diff <patch> -p <pkg>` (with required features and `lints/mutants.toml` in `.cargo/mutants.toml`) for each one, or workspace-wide when a single run covers them all. [Triage](mutation-triage.md) every report. Coordinate runs with `CARGO_MUTANTS_JOBS`. Keep separate targets and reuse the shared compiler cache. Recheck affected mutations after repairs.

## Revision

Commit green and record the full test inventory by name. Give a fresh implementer an isolated clone at `green_sha` and the [revision brief](revision-pass.md). Use the integration base to identify the whole change. The reviser leaves edits uncommitted. The coordinator accepts only in-scope production Rust edits after verifying test freeze (`git status --porcelain -uall`, `git diff --name-only <green_sha>`, and `git diff <green_sha> -- '*.rs'`, or the repository's test-freeze check), identical sorted test inventory, unchanged contract and green workspace checks. Commit the accepted revision and carry the exact tree and results forward. Retire the scratch clone after preserving the outcome.

Resolve each reported suspected defect separately from the frozen revision. For confirmed defects first add a failing regression, then fix and repeat affected checks. Never reuse evidence for changed inputs.

Return to [completion](pipeline.md#completion).
