# Rust change workflow

Match rigor to stakes — not moving parts. Record the integration base SHA before substantive work.

1. **Small mechanical edit** (typo, rename, constant, formatting, local non-behavioral tweak): implement, get green, and verify affected behavior and lints.
2. **Standard substantive change (default):** when public API or wire contracts change and are costly to reverse, settle the compiling contract first ([Session 0](api-architect.md) + fresh [api-critic](api-critic.md)). Implement with falsifiable tests, get green, and run both [in-session audit steps](post-green-audit.md). Add targeted [mutation triage](mutation-triage.md) and [independent review](../../rust-review/SKILL.md) proportional to risk (concurrency, security, persistence, wire/public API).
3. **High-stakes / irreversible seam or explicit multi-branch delivery:** use the [full workflow](implementation.md) when introducing an irreversible public/wire/persistence/concurrency protocol with a genuine internal design trade-off, or when the user or project policy explicitly requests multi-branch delivery. If scope grows into this tier, switch from the recorded base SHA.

Green means `cargo fmt --check`, strict Clippy, and passing tests for affected packages and required features, including relevant boundary checks. Follow repository validation policy and verify non-zero executed test names and counts.

Reuse a verification result only when tree, base, command, package and feature scope, dependencies, configuration, toolchain, and environment all match; recheck changed or uncertain inputs. Give reviewers primary sources and raw results without author rationale. Apply the [refutation bar](../../rust-review/SKILL.md) to every finding: reproduce failures, keep regressions, and refute false positives with direct code evidence.

## Completion

Apply [independent review](../../rust-review/SKILL.md) to the assembled diff when triggered by risk or project policy (including both parallel axes in multi-agent delivery); earlier phase critics do not replace it. Recheck repairs on the delta.

Run the repository's pre-push gate once per final candidate plus scoped checks. Report edge fixes, structural improvements, mutation outcomes, review verdicts, and pending checks.
