# Types at the boundary

Parse, don't validate: parse untrusted data into newtypes or typestate values that make illegal states unrepresentable for the rest of the module. Validate before copying, bind limits to the state they govern, and consume the exact checked result for changes to ledgers, quotas, capacities, and deadlines (avoid TOCTOU drift). Keep maintenance such as eviction invisible to callers.

A constructor must protect relationships between fields against later mutation.

## Where validation belongs

Apply the same construction rules to wire input and database reads. Bound collections incrementally during streaming deserialization (custom `serde::de::Visitor` rather than decoding an unbounded `Vec<T>` first), rejecting the first excess element. Use derived element decoders where possible. Reject unknown fields and non-object inputs where required. Preserve the difference between omission and explicit `null` with a tri-state patch enum (`Missing`/`Null`/`Value(T)`) or `Option<Option<T>>`. Wrap secrets with redacted `fmt::Debug`.

Keep invariant-bearing values private with getters; passive input records may expose fields until conversion. Avoid boolean blindness and positional ambiguity: name tuple keys, swappable pairs, mode arguments, and ambiguous absence, and prefer distinct operations for fixed modes. Keep simple `Option`s, immediate destructuring, and stored booleans plain. Use positive exhaustive allowlists and store state-specific fields on their variants. Use `BTreeMap` or sorted vectors when deterministic key order matters (`IndexMap` tracks insertion/removal history). Only offer `Default` for a neutral state.

Sources: [Alexis King, *Parse, Don't Validate*](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/), [Rust API Guidelines (`C-CUSTOM-TYPE`)](https://rust-lang.github.io/api-guidelines/type-safety.html#arguments-convey-meaning-through-types-not-bool-or-option-c-custom-type), [Serde `#[serde(try_from)]`](https://serde.rs/container-attrs.html#serdetry_from--fromtype).
