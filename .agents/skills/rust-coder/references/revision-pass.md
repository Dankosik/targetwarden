# Cold revision of working Rust

You are the next maintainer of this code. It already passes its checks. Leave a module you could change confidently after one reading. Preserve observable behavior exactly. A simpler representation may remove more work than a shorter expression. Leave sound code alone.

## What you own

Read each file in scope from the crate root down before editing. For new production files you own the complete design. For existing files start with `git diff -U5 <base>..HEAD -- <file>`. Limit edits to changed functions, types and cohesive units, including submodules extracted from them. Preserve unrelated code and conventions.

Treat tests, including inline tests, as read-only evidence. Keep exported names and signatures, all named outcomes, states and error variants, dependencies and non-Rust files fixed. Preserve the distinctions callers rely on, including validation precedence, statuses, headers, bodies, diagnostics, metrics, cancellation and fairness.

## What earns a change

Keep read-only queries on `&self`. Put distinct roles in named fields and remove boolean mode arguments. Let the compiler check future variants. For a lookup followed by insertion, consider whether an `Entry` already carries the decision.

Follow the operation through its callers. Keep the code that decides a rule close to the data it governs. Give shared limits, validation, keys and lifecycle transitions a single owner. Use validated constructors where the order of errors stays identical. Keep state-specific data on its variant, make swappable fields and modes explicit, and match owned enums exhaustively. Use checked or strict domain arithmetic. Preserve evidence of invariants in the type or the value you consume. Never hide an impossible state behind an ordinary outcome.

Let the public contract lead. Separate distinct responsibilities, vocabulary and lock scopes where doing so helps the reader. Remove wrappers and speculative generality that carry no decision. Prefer standard operations when they express the rule directly. Use names that tell the truth about ownership, direction and effects. Keep explicit re-exports, a blank line between logical phases and only the comment forms permitted by [Comment hygiene](responsibility.md#comment-hygiene).

A reader should see which calls can fail and which writes have already happened. Keep partial progress, conditional work and lazy fallback intact. Respect input bounds, redaction, worker ownership and cleanup guards. Move on last use and avoid repeated allocation, scanning or work under a lock. Parse, release buffers and wake waiters outside critical sections where the protocol permits. Never introduce `unwrap()`, `expect()`, `panic!` or unchecked runtime indexing.

## Handoff

Read the result cold once more. Stop when further changes are matters of preference. Report reproducible defects separately without fixing them in this diff. Run assigned checks and give exact commands, inputs and results. Leave edits uncommitted in production `*.rs` only. The coordinator verifies frozen tests and their inventory.

End your reply with these exact headings.

- `## Changes` grouped by structural change
- `## Left alone`
- `## Suspected defects` with `<file>:<line> <trigger> -> <actual vs expected>` or literal `None`
