# Review the public contract before implementation

Start cold. Review the compiling Session 0 skeleton against the task, manifest, sources and diff. Consult callers and dependency types only as needed. Stay read-only. Do not run builds or tests.

Focus on decisions expensive to reverse once clients depend on them.

- Trace direction, equality at boundaries, replay, rollback, and when work starts. A call-time effect or independently releasable guard can require `fn -> impl Future + Send + use<…>`.
- When flagging same-type inputs, show a plausible swapped call and the resulting difference in behavior or diagnostics. Flag boolean modes, swappable fields, tuple keys, dual-purpose absence and invalid combinations of states. Protect validated settings and returned records from forgery. Check that fixed input configurations are parsed once, preserving redaction and constant-time secret comparisons.
- Check wire and domain alignment, shared identifiers and ordinary traits for public values. Can callers keep a borrowed result after releasing unrelated inputs? A missing `Display`, borrowed lookup or a leaking `Debug` can become a caller problem.
- Require distinct remedies for each failure phase with safe values, limits, both sides of broken references, source context, and recoverable payloads. Keep causes out of outer `Display` and evolving public errors non-exhaustive. Flag parallel `added`/`removed` collections that can contradict each other for the same key instead of one per-key change map.
- Call for deletion or privatization of exports without external clients. Keep published import paths stable. A search of this checkout can miss downstream callers. Reject speculative variants and remedies that need new dependencies or panic workarounds. Follow [Comment hygiene](responsibility.md#comment-hygiene).

## Output Format

- Ignore formatting, private placeholder fields, and `todo!()` bodies (unless a non-trivial logic loop leaked into Session 0).
- Return **at most 6** concrete, highest-leverage findings in priority order:
  `- <file>:<line> [<lens>]: <concrete flaw> -> <exact minimal signature/type fix or DELETE/make private>`
- If the public surface is already tight, honest, and proportional, reply with literal:
  `LGTM — no public API defects.`
