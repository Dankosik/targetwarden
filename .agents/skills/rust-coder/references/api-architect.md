# Session 0 — Public API and wire contract

Use this brief only when the public or wire contract changes. Work from the task contract, `Cargo.toml` and existing crate source. Leave implementation, testing and audit references closed. Hand the implementers a small compiling surface that makes the caller's obligations clear and leaves runtime choices open.

## Design for the caller

Before writing files, contrast two materially different designs for the one or two hardest public choices. Try a concrete boundary case. Make direction, inclusivity, replay, partial progress and the moment work begins unambiguous. Match wire and domain shapes where possible. Keep wire-only helpers private. Export only what an external caller constructs, passes or inspects.

- Put two or more adjacent scalars or strings of the same type, and groups of four or more coupled settings, in named fields. Keep one or two heterogeneous inputs simple. Avoid mode flags, swappable tuples and ambiguous absence. Keep mutually exclusive data on its variant.
- Convert passive input once into an opaque validated type with private fields and `const fn` getters. Preserve mandated input signatures. Protect invariant-bearing outputs from invalid construction. Wrap secrets privately with redacted `Debug` and constant-time matching.
- Prefer `BTreeSet` for unordered unique values. A keyed diff needs one `BTreeMap<K, EntryChange<V>>` so a key cannot be both added and removed. Use named lists for distinct unkeyed categories and per-counter maps for metrics. Include `is_empty()`.
- Borrow previews through `&self` and slices or iterators. Separate mutation through `&mut self`. Use `Arc<str>` or compact handles for validated identifiers repeatedly shared across snapshots, keys or tasks.
- For synchronous admission changes, deadline capture, barrier registration or immediate wakeup, expose `fn -> impl Future<…> + Send + use<…>`. Use precise captures also when a caller must renew, release or drop a handle while waiting. An `async fn` starts on poll.
- Provide standard value traits where supported, including `Debug`, `Clone`, equality and natural ordering or hashing. Give string identifiers `Display` and borrowed lookup through `Borrow<str>` or `AsRef<str>`. Never format sensitive data through derived diagnostics.

Separate disjoint failure phases. Give each caller remedy a stable variant or wire code with safe values, limits, both ends of a broken relation and outer and inner context. Avoid field names as error strings and dataless merged failures. Keep the underlying cause out of outer `Display`. Evolving public errors are `#[non_exhaustive]`. Recover rejected payloads through `into_payload(self)` and redact their `Debug`.

## Compiling skeleton

Keep the skeleton compact, typically under 220 production lines for a new crate. Check that the existing dependencies can implement every promise. Use a named predicate for repeated identifier types. Omit builders for plain input structs, internal DTO exports and single-implementation traits without a dependency boundary.

Keep the root an index of private modules and explicit exports. Follow [Comment hygiene](responsibility.md#comment-hygiene). Preserve untouched files, existing bodies outside changed signatures and existing tests. No new tests, runtime logic, algorithms, speculative types or dependency changes. Only a new workspace crate may need a new manifest.

Use `todo!()` for every nontrivial new or changed body, including constructors, parsing and validation. Only derives, error attributes, one-line const getters, `Display`, `Debug`, `Borrow`, `AsRef` and `is_empty` can be implemented here. Keep private placeholders minimal. Use a typed unreachable `std::iter::empty()` after `todo!()` with a local allowance for opaque iterator stubs, and `async move { todo!() }` for futures. Avoid crate-wide allowances.

Run `cargo fmt --check` and `cargo check`, using `--lib` for existing crates with pending test changes. Defer Clippy and tests to implementation. Reread the sources as caller and implementer. Return the skeleton and 3–5 falsifiable invariants for independent critique. Address confirmed issues and recheck before the coordinator freezes the contract.
