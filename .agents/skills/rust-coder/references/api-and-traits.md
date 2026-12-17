# Names and type contracts

Make the cost, direction and effect of a call apparent. Use `as_` for a cheap borrow, `to_` for conversion and `into_` for consumption. Drop obvious `get_` and repeated type names. Keep distinctions between siblings. Express timing, failure caching and effects in code and tests. Apply [Comment hygiene](responsibility.md#comment-hygiene).

Validate borrowed input before allocating. Tie a returned reference to its source. Use Edition 2024 RPIT precise captures (`use<...>`) when the caller needs to release an unrelated input while keeping an opaque result.

## What the type requires

Put bounds on operations unless the type itself needs them for an associated type, `Drop`, or a closed domain. Borrow optional results through `Option<&T>` or `Result<Option<&T>, E>`. Provide safe `Debug`. Mark evolving public errors and commands `#[non_exhaustive]` and keep closed outcomes exhaustive. Seal only a closed protocol (private `Sealed` supertrait), and prefer a private enum inside the crate. Pin critical `Send + Sync` and ABI guarantees with const assertions. For repeated identifier types a small macro can take a named predicate.

Sources: [Rust API Guidelines (`C-CONV`, `C-GETTER`, `C-STRUCT-BOUNDS`, `C-SEALED`, `C-DEBUG`)](https://rust-lang.github.io/api-guidelines/), [Rust Edition 2024 Precise Capturing](https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html).
