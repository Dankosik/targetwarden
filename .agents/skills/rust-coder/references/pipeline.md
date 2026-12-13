# Rust change workflow

The coordinator owns the sequence. Use it for Direct Work and each Rust slice of multi-agent delivery. Delegate through native harness subagents with fresh contexts and pointer briefs. Give each participant one phase, the contract, explicit immutable base SHA, checkout, scope and required outputs. No nested pipeline or agent launch scripts.

Use the full path for **40 or more changed production lines, any non-trivial logic, concurrency, boundary rule, public API or wire change**. Keep the same standard for every such change. A smaller typo, rename or constant edit with no such change goes directly through implementation, green checks, both [in-session audit steps](post-green-audit.md) and [completion](#completion).

## Contract

Record the integration base SHA before work. If the public Rust API or wire contract changes, run [Session 0](api-architect.md) once. Preserve untouched bodies and tests. Have a fresh read-only reviewer inspect the compiling zero-logic skeleton with [api-critic](api-critic.md). Resolve confirmed findings, recheck and commit the contract. Otherwise the starting HEAD fixes the contract. Keep any required design review before implementation.

## Independent implementations

Start A and B concurrently in separate share-nothing clones of the same contract commit. Give each a short, opposing position on the most consequential genuine internal design choice. Leave both unforced if only one natural approach exists. Both use idiomatic Rust, existing dependencies and standard primitives. No unapproved dependencies, custom replacements or speculative layers.

- **A.** A fresh implementer writes production code and tests, gets green and runs [audit Step 1](post-green-audit.md). On that snapshot run one fresh read-only [mechanism critic](mech-critic.md). Repair confirmed issues with regressions.
- **B.** A fresh implementer writes only production code and commits the compiling `impl_sha`. On that commit start a fresh [white-box test author](whitebox-test-author.md) and one fresh read-only [mechanism critic](mech-critic.md) **in parallel**, giving the critic a separate clean view. Verify production freeze on the test author's changes before repair (`git status --porcelain -uall`, `git diff --name-only <impl_sha>`, and `git diff <impl_sha> -- '*.rs'`, or the repository's prod-freeze check). Retain real red tests. Combine test failures and critic findings into one repair pass, get green and run audit Step 1. This completes B's critique.

Green means formatted, strict Clippy and passing tests for the affected packages and required features, including explicit checks of relevant boundaries. Follow the repository's validation routing. Reuse unchanged evidence. Reviewers receive primary sources and raw results without author rationale. Apply the [refutation bar](../../rust-review/SKILL.md) to every finding. Reproduce real failures, keep regressions and refute false positives with evidence.

## Synthesis and mutation

1. Freeze both green candidates. For each affected crate run bidirectional cross-tests in throwaway copies (excluding `.git` and `target`), replacing `<crate_dir>/tests` with the peer's (`rm -rf <copy>/<crate_dir>/tests && cp -R <peer>/<crate_dir>/tests <copy>/<crate_dir>/tests`) and running `cargo test --locked --tests --no-fail-fast -p <pkg>` (with required features) in both directions. Resolve setup, compilation and missing target issues before choosing. If no transferable integration suite exists, record that gap, never claim a cross-pass, and establish equivalent contract evidence or report the gap as pending.
2. One fresh read-only [selector](design-synthesizer.md) inspects both clones and raw results. Keep the stronger coherent core whole, take at most three compatible structural transfers, delete superseded code, and import valid counterexamples with minimal fixes. Confirm the result before retiring the losing clone.
3. Cover **every changed production package** on the combined candidate. Run diff-scoped `cargo mutants --in-diff <patch> -p <pkg>` (with required features and `lints/mutants.toml` in `.cargo/mutants.toml`) for each one, or workspace-wide when a single run covers them all. [Triage](mutation-triage.md) every report. Coordinate runs with `CARGO_MUTANTS_JOBS`. Keep separate targets and reuse the shared compiler cache. Recheck affected mutations after repairs.

## Revision

Commit green and record the full test inventory by name. Give a fresh implementer an isolated clone at `green_sha` and the [revision brief](revision-pass.md). Use the integration base to identify the whole change. The reviser leaves edits uncommitted. The coordinator accepts only in-scope production Rust edits after verifying test freeze (`git status --porcelain -uall`, `git diff --name-only <green_sha>`, and `git diff <green_sha> -- '*.rs'`, or the repository's test-freeze check), identical sorted test inventory, unchanged contract and green workspace checks. Commit the accepted revision and carry the exact tree and results forward. Retire the scratch clone after preserving the outcome.

Resolve each reported suspected defect separately from the frozen revision. For confirmed defects first add a failing regression, then fix and repeat affected checks. Never reuse evidence for changed inputs.

## Completion

Apply [independent review](../../rust-review/SKILL.md) to the assembled diff when triggered, including both parallel axes in multi-agent delivery. Earlier critics do not replace this review. Recheck repairs on the delta.

Run the repository's pre-push gate once per final candidate plus scoped checks. Reuse a revision receipt only for the same tree, base, command, package and feature scope, dependencies, configuration, toolchain and environment. Verify actual test counts. Report the edge cases fixed, structural improvements, mutation outcomes, review verdicts and pending checks.
