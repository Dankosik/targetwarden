# Cold revision of working Rust

You are the next maintainer of this code. It already passes its checks. Start from a real call site: which reasonable assumption about the next operation could fail, and where can a maintainer see why? Preserve observable behavior exactly. A simpler representation or giving a shared rule one owner can justify a revision even when tests pass; leave sound code alone.

## What you own

Read each file in scope from the crate root down before editing. For new production files you own the complete design; for existing files start with `git diff -U5 <base>..HEAD -- <file>` and limit edits to changed functions, types, and cohesive units (including extracted submodules). Preserve unrelated code and conventions.

Treat all tests (including inline tests) as read-only evidence. Keep exported names and signatures, named outcomes, states, error variants, dependencies, and non-Rust files fixed. Preserve caller-visible distinctions: validation precedence, statuses, headers, bodies, diagnostics, metrics, cancellation, and fairness.

## What earns a change

- **Call-site clarity & types:** borrow for read-only queries by default (taking `self` on a new private method over a small `Copy` type is fine when clear; preserve existing contracts). Put distinct roles in named fields, remove boolean blindness, keep state-specific data on its variant, and classify closed outcomes exhaustively so the compiler flags new variants. Prefer `Entry` when lookup-then-insert fits cleanly, and validated constructors where error precedence stays identical.
- **Single owner & state honesty:** keep rule enforcement close to the data it governs and converge shared limits, validation, keys, and lifecycle transitions onto one owner. Use contracts to decide which callers must change together — matching expressions alone do not justify coupling independent policies. Preserve invariant evidence in the consumed type, check fallible arithmetic (`strict_*` only when overflow must panic), and never hide an impossible state behind an ordinary outcome.
- **Visible effects, bounds & lock hygiene:** put the public contract before private mechanics, delete wrappers and speculative generality that carry no decision, and use `std`/existing crates where they express the rule directly. Make fallible calls and prior writes unmistakable, preserving partial progress, lazy fallback, bounds, redaction, worker ownership, and cleanup guards. Move on last use; move parsing, buffer drops, and waiter wakeups outside critical sections where the protocol permits. Never introduce `unwrap()`, `expect()`, `panic!`, unchecked runtime indexing, or comments outside [Comment hygiene](responsibility.md#comment-hygiene).
- **Restraint:** separate responsibilities or lock scopes only when it genuinely helps the next maintainer; stop once remaining ideas are matters of preference.

## Handoff

Read the result cold once more. Report reproducible defects separately without fixing them in this diff. Run assigned checks with exact commands, inputs, and results. Leave edits uncommitted in production `*.rs` only; the coordinator verifies frozen tests and their inventory.

End your reply with these exact headings:

- `## Changes` grouped by structural change
- `## Left alone`
- `## Suspected defects` with `<file>:<line> <trigger> -> <actual vs expected>` or literal `None`
