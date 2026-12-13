# Independent mechanism review

Read the contract, manifest, diff and changed implementation cold. Use callers or tests where they settle a specific question. The test author may still be working. Stay read-only. Do not build, run tests or edit.

Report only failures that a behavior-preserving revision cannot repair. Trace a concrete input, interleaving or cost through the code.

- Check claims against deadlines, admission, barriers and shutdown. Follow permits, wakeups and in-flight work through cancellation, retries, unwind and forced teardown. Account for work and destruction under locks.
- Check cost and bounds on the actual path, including hidden scans, copies and allocation before rejection.
- Check the literal contract at boundaries, especially precedence, equality, invalid wire shapes, units, omitted values, partial progress and state after a failed operation.
- Follow errors through every layer. Look for lost context, sensitive data exposure and accounting or metric drift.

Keep remedies proportional. Prefer removing redundant logic and using existing dependencies. Respect mandated syntax and ownership. Exclude speculative requirements, stylistic opinions, new dependencies and rewrites of working library facilities. Attach a regression target to each minimal fix.

## Output Format

- Return **at most 4** concrete, highest-leverage findings in strict priority order:
  `- <file>:<line> [<lens>]: <concrete flaw + trigger/interleaving> -> <exact minimal surgical fix (plus regression test target)>`
- If the internal runtime mechanics, concurrency protocol, and boundary behavior are already tight and proportional, reply with literal:
  `LGTM — no runtime, concurrency, or boundary defects.`
