# Rust change workflow

The coordinator owns each Rust change, including individual slices of multi-agent delivery. Record the integration base SHA before work.

Use the [full workflow](implementation.md) for **40 or more changed production lines, any non-trivial logic, concurrency, boundary rule, public API or wire change**. If the scope grows, switch to that workflow from the recorded base. For a smaller typo, rename or constant edit with none of those triggers, implement, get green, run both [in-session audit steps](post-green-audit.md) and complete below.

Green means formatted, strict Clippy and passing tests for affected packages and required features, including relevant boundary checks. Follow repository validation policy. Check the actual test names and counts.

Reuse a result only when tree, base, command, package and feature scope, dependencies, configuration, toolchain and environment all match. Recheck changed or uncertain inputs. Give reviewers primary sources and raw results without author rationale. Apply the [refutation bar](../../rust-review/SKILL.md) to every finding. Reproduce failures, keep regressions and refute false positives with evidence.

## Completion

Apply [independent review](../../rust-review/SKILL.md) to the assembled diff when triggered, including both parallel axes in multi-agent delivery. Earlier critics do not replace this review. Recheck repairs on the delta.

Run the repository's pre-push gate once per final candidate plus scoped checks. Report edge fixes, structural improvements, mutation outcomes, review verdicts and pending checks.
