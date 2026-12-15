# Coordination and visible effects

Let the coordinator show the order of decisions and actions. Put each transition with the state it changes. Keep payload, charge and retry information together. Use variants for exclusive phases such as `Running(handle)` and `Finished(outcome)`. Share lifecycle logic across sibling paths.

Check eligibility, deadlines and shutdown under the lock that claims work. Give overlapping barriers fixed monotonic targets so later arrivals cannot starve them. Keep critical sections small. On forced teardown join active workers and retain their actual outcomes before cancelling queued work. Dropping the coordinator seals admission with an immediate deadline. Pass time directly to a pure decision when it needs independent testing.

Compute the value first and write once where ordering permits.

## Reading a loop

Use the form that exposes the unit of work and the stopping rule. Keep simple pure transformations direct. A plain loop often reads best when a call has effects, updates two outputs or combines optional results with errors. Keep writes visible outside conditions and combinators. Never publish success from `Drop`. Preserve progress on early return and avoid manufacturing an `Option` solely to move a value out again. Match your own variants exhaustively. Reserve catch-alls for foreign or numeric types.

Sources: [John Ousterhout, *A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php), [matklad, *Push Ifs Up and Fors Down*](https://matklad.github.io/2023/11/15/push-ifs-up-and-fors-down.html), [Thomas Eizinger, *sans-IO in Rust*](https://www.firezone.dev/blog/sans-io).
