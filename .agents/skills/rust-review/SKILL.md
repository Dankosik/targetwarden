---
name: rust-review
description: >-
  Independent two-axis falsification review of a Rust PR, diff, crate, or module: Axis 1 spec and
  test falsifiability (Mutation Mental Test); Axis 2 invariants, Deletion Test, and deep seams.
license: MIT OR Apache-2.0
---

# Rust Falsification Review

Perform an independent, read-only, two-axis falsification review of a fixed diff, design, or standalone Rust module against [rust-coder](../rust-coder/SKILL.md) and [engineering-craft](../engineering-craft/SKILL.md). Load [rust-audit.md](references/rust-audit.md) on every Rust diff or standalone audit. Do not edit files during review.

## Independence Rules

1. **Fresh read-only context:** give the reviewer only the fixed diff or module, file paths, original goal/contract, and raw verification receipts — never the author's rationale or self-review.
2. **Unmerged axes:** publish `## Axis 1` and `## Axis 2` separately without collapsing or re-ranking across them.
3. **Refutation bar:** reproduce every finding in code (`red`) before editing and verify the fix against the Deletion Test; refute false positives with direct code evidence. Treat `PASS` (zero blocking findings) as a complete, high-value outcome.

## Axis 1 — Spec and Test Falsifiability

- Missed requirements, scope drift, silent error swallowing (`let _ =`, discarded `Result`), or broken `Producer <-> Pipeline <-> Consumer` parity across types, routes, schemas, and metrics.
- **Mutation Mental Test:** inverting or deleting each guarded branch must break a test. Require independent expected values, no mocking of the tested boundary, no wall-clock sleeps, and no weakened security or isolation assertions.

## Axis 2 — Production Invariants and Seam Depth

1. Check non-lintable stack boundaries: auth precedence per mounted route contract (`401` ahead of `400`/`422` and `404`/`405` where contracted), zero external I/O inside open transactions, `CommitUnknown` reconciliation, `Idempotency-Key` `422`/`409` without spurious cache eviction, cancel-safety and unwind cleanup across `.await`, unlock-before-wake, secret redaction across `Error::source()`, and zero residue when replacing old code.
2. **Mandatory Axis 2 question:** *who now has to know step order, cancellation, and recovery, and across how many callers is that knowledge duplicated?* Flag `Middle Man` (Deletion Test), `Divergent Change`, `Shotgun Surgery`, multiple owners of the same rule, drifting denylists, explanatory `//`/`///`/`//!` comments outside [Comment hygiene](../rust-coder/references/responsibility.md#comment-hygiene), and speculative boilerplate. Block as Deletion Test violations ([engineering-craft](../engineering-craft/SKILL.md#utility-scripts-and-verification)) any scripts-on-scripts wrappers, tests-on-tests, unit/grep/mock tests on utility scripts, CI, infrastructure, or test helpers, and DI hooks/mocks added solely for them.

For a duplication finding, identify the contract that requires both paths to change together. Show what a maintainer could miss by editing just one. Similar code can serve independent policies.

## Verdict

- **`Blocking`:** `<file>:<line>` + reachable counterexample (or two independently edited copies of one rule) + minimal compilable fix. Omit cosmetic preferences owned by `rustfmt` / `clippy`.
- **`Advisory`:** non-blocking improvements kept separate from blockers.
- End with exactly one verdict: **`PASS`** (`0` Blocking findings and sufficient evidence), **`FAIL`** (`>= 1` anchored Blocking finding), or **`NEEDS_PARENT`** (missing spec, policy, or authority — name the decision owner). Mark unrun checks `pending CI`.
