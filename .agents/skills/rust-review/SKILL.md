---
name: rust-review
description: >-
  Review or audit a Rust PR, diff, crate, or module independently on two axes: Axis 1 spec and
  test falsifiability (Mutation Mental Test); Axis 2 production invariants, Deletion Test, and
  deep seams.
license: MIT OR Apache-2.0
---

# Rust Falsification Review

Perform an independent, read-only, two-axis falsification review of a fixed diff, design, or standalone Rust module against [rust-coder](../rust-coder/SKILL.md), [engineering-craft](../engineering-craft/SKILL.md), and the specialist `rust-*` skills matching the touched risk. Do not edit files, and do not run speculative exploratory builds when a defect is already proven in source.

## Independence Rules

1. **Fresh read-only context:** give the reviewer only the fixed diff or module, file paths, original goal/contract, and raw verification receipts — never the author's rationale or self-review.
2. **Unmerged axes:** publish `## Axis 1` and `## Axis 2` separately without collapsing or re-ranking across them.
3. **Refutation bar:** reproduce every finding in code (`red`) before editing and verify the fix against the Deletion Test; refute false positives with direct code evidence. Treat `PASS` (zero blocking findings) as a complete, high-value outcome.

## Audit Order

1. **Read alongside real callers:** never judge an isolated hunk in a vacuum; trace reachable failure paths, resource ownership, and brittle seams through actual call sites.
2. **Inspect behind the public seam:** check *every* construction path (`Deserialize`, DB decoders, `From`/`TryFrom`, field visibility — can any path bypass an invariant?), borrowed vs owned parameters per call, exhaustive `match` where a new variant needs a decision, and whether `std` or an existing crate already owns the utility ([rust-dependencies](../rust-dependencies/SKILL.md)).

## Axis 1 — Spec and Test Falsifiability

- Missed requirements, scope drift, silent error swallowing (`let _ =`, discarded `Result`), or broken `Producer <-> Pipeline <-> Consumer` parity across types, routes, schemas, and metrics.
- **Mutation Mental Test:** inverting or deleting each guarded branch must break a test. Require independent expected values, no mocking of the tested boundary, no wall-clock sleeps, no weakened security or isolation assertions, and verified non-zero executed test counts.

## Axis 2 — Production Invariants and Seam Depth

Apply the boundary probes relevant to the touched diff:

- **HTTP & security:** mounted-route auth precedence (`401` ahead of `400`/`422`, and `404`/`405` where contracted), one positive allowlist vs drifting denylists, `Idempotency-Key` `422`/`409` without spurious warm-cache eviction, and secret/PII redaction across `Display`, `Debug`, and `Error::source()`.
- **Async, DB & locks:** zero external I/O inside open transactions, `CommitUnknown` / dropped `tx.commit().await` reconciliation, cancel-safety and unwind cleanup across `.await`, unlock-before-drop and unlock-before-wake (`Notify`/`watch`/`oneshot`), no shared pool slot held while waiting on an exclusive lock, recheck preconditions after waiting, and bounded ready-event drains.
- **Boundary & representation:** no allocation before validation, honest `C-CONV`/consuming names, no positional tuples or boolean blindness with impossible states, no hidden mutations in predicates/`.and_then()`/`Drop`, sibling paths (`PUT`/`DELETE`, `recover`/`scan`) sharing one pipeline, no leaked driver errors, and zero residue when replacing old code.
- **Mandatory Axis 2 question:** *who now has to know step order, cancellation, and recovery, and across how many callers is that knowledge duplicated?* Flag `Middle Man` (Deletion Test), `Divergent Change`, `Shotgun Surgery`, multiple owners of one rule, speculative boilerplate, prohibited comments ([Comment hygiene](../rust-coder/references/responsibility.md#comment-hygiene)), and scripts-on-scripts or unit/mock tests on utility scripts, CI, infrastructure, or test helpers ([engineering-craft](../engineering-craft/SKILL.md#utility-scripts-and-verification)).

For a duplication finding, identify the contract requiring both paths to change together and what a maintainer could miss by editing just one; similar code can serve independent policies.

## Verdict

- **`Blocking`:** `<file>:<line>` + reachable counterexample (or two independently edited copies of one rule) + minimal compilable fix. Omit cosmetic preferences owned by `rustfmt` / `clippy`.
- **`Advisory`:** non-blocking improvements kept separate from blockers.
- End with exactly one verdict: **`PASS`** (`0` Blocking findings and sufficient evidence), **`FAIL`** (`>= 1` anchored Blocking finding), or **`NEEDS_PARENT`** (missing spec, policy, or authority — name the decision owner). Mark unrun checks `pending CI`.
