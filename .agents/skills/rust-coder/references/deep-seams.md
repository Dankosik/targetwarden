# Coordination and visible effects

Let the coordinator show the order of decisions and actions. Put each transition with the state it changes. Keep payload, charge and retry information together. Use variants for exclusive phases such as `Running(handle)` and `Finished(outcome)`. Share transitions that must stay in sync. Two paths may accept the same input but owe different cleanup after a failed handoff. Keep that difference visible.

Check eligibility, deadlines and shutdown under the lock that claims work. Give overlapping barriers fixed monotonic targets so later arrivals cannot starve them. Keep critical sections small. On forced teardown join active workers and retain their actual outcomes before cancelling queued work. Dropping the coordinator seals admission with an immediate deadline. Pass time directly to a pure decision when it needs independent testing.

Compute the value first and write once where ordering permits. If a later failure must leave earlier writes visible, delaying them until the end loses that progress.

## Reading a loop

A search can stop at the first hit. A broadcast may need to reach every subscriber even if the first reply settles the result. Keep pure transformations direct. Show required calls and writes outside predicates, in the order they run. Never publish success from `Drop`. Preserve progress on early return and avoid manufacturing an `Option` solely to move a value out again.

Match closed enums exhaustively when a new variant needs a decision, as in accounting, retries or recovery. A test for one named variant can use `matches!` if all other variants, including future ones, should return false.

Sources: [John Ousterhout, *A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php), [matklad, *Push Ifs Up and Fors Down*](https://matklad.github.io/2023/11/15/push-ifs-up-and-fors-down.html), [Thomas Eizinger, *sans-IO in Rust*](https://www.firezone.dev/blog/sans-io).
