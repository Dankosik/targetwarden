# Ownership and resource lifetime

Borrow for inspection and move on last use. Keep owned data for stored or spawned work. A clone is justified when two owners still need the value. Preserve a settled API if changing it would save only a cheap clone.

Arm the release guard before scheduling so cancellation before the first poll also returns capacity.

## Shared work

When can the next operation start? Keep the permit with the work until then. Prefer one owner. A result awaiting publication may need to carry the permit back. Share a permit only when independent parts of one operation can each finish last. See [execution lifetime](../../rust-tokio/references/execution-lifetime.md).

Use `DropGuard` when completion and abandonment differ. Offer explicit async close when teardown can fail or suspend. See [cancellation and leases](../../rust-tokio/references/cancel-and-leases.md).

Borrow disjoint fields directly (split borrows) under `&mut self` or one coherent lock. On frequent hits try `get_mut` before copying a key. Expose read-only streams by reference. Prepare fallible work outside locks. Use `take` or `replace` only when the replacement stays valid on every exit. Drop retired buffers and wake waiters after unlocking.

Temporary lifetime extension in an [`if let` / `match` scrutinee](https://doc.rust-lang.org/edition-guide/rust-2024/temporary-if-let-scope.html) can keep a temporary lock guard alive across the whole branch. To unlock before `.await`, extract the owned item in a separate `let` statement. Releasing the lock on cancellation does not put the item back.

Use `impl AsRef<Path>` at boundaries with multiple caller types and outline to a concrete `&Path` inner function to limit monomorphization bloat.

Sources: [Jon Gjengset, *Rust for Rustaceans* (Ch. 3)](https://nostarch.com/rust-rustaceans), [Mara Bos, *Rust Atomics and Locks* (Ch. 1)](https://marabos.nl/atomics/), [Oxide RFD 400](https://rfd.shared.oxide.computer/rfd/400).
