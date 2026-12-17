# Coordination and visible effects

Let the coordinator show the order of decisions and actions. Put each transition with the state it changes. Keep an operation's payload, accounting/quota charge, and retry state together. Use state-machine enum variants for exclusive phases such as `Running(handle)` and `Finished(outcome)`. Share transitions that must stay in sync. Two paths may accept the same input but owe different cleanup after a failed handoff — keep that difference visible.

Recheck eligibility, deadlines, and shutdown under the lock that claims work (avoid TOCTOU). Snapshot or fix barrier/drain targets at creation so later arrivals cannot starve an in-progress barrier (livelock). Keep critical sections small. Specify teardown ordering and `Drop` semantics explicitly (whether forced teardown joins active workers before cancelling queued work, and whether `Drop` seals admission, aborts, or requires explicit async close). Separate pure decision logic from I/O and clocks (sans-IO state machine) by passing time directly when independent testing matters.

Compute the value first and write once where ordering permits. If a later failure must leave earlier writes visible, delaying them until the end loses that progress.

## Reading a loop

A search can stop at the first hit. A broadcast may need to reach every subscriber even if the first reply settles the result. Keep pure transformations direct. Show required calls and writes outside predicates, in the order they run. Never publish success from `Drop`. Preserve progress on early return and avoid manufacturing an `Option` solely to move a value out again.

Match closed enums exhaustively when a new variant needs a decision, as in accounting, retries or recovery. A test for one named variant can use `matches!` if all other variants, including future ones, should return false.

Sources: [John Ousterhout, *A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php), [matklad, *Push Ifs Up and Fors Down*](https://matklad.github.io/2023/11/15/push-ifs-up-and-fors-down.html), [Thomas Eizinger, *sans-IO in Rust*](https://www.firezone.dev/blog/sans-io).
