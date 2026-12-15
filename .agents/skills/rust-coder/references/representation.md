# Types at the boundary

Parse untrusted data into values the rest of the module can rely on. Validate before copying, bind limits to the state they govern and use the exact checked result for changes to ledgers, quotas, capacities and deadlines. Keep maintenance such as eviction invisible to callers.

A constructor must protect relationships between fields against later mutation.

## Where validation belongs

Apply the same construction rules to wire input and database reads. Bound collections incrementally during decoding, rejecting the first excess element. Use derived element decoders where possible. Reject unknown fields and non-object inputs where required. Preserve the difference between omission and explicit null. Keep sensitive data out of `Debug`.

Keep invariant-bearing values private with getters. Passive input records may expose fields until conversion. Name tuple keys, swappable pairs, mode arguments and ambiguous absence. Prefer distinct operations for fixed modes. Keep simple options, immediate destructuring and stored booleans plain. Use positive exhaustive allowlists and store state-specific fields in their variants. Use `BTreeMap` or sorted vectors for key order. `IndexMap` follows insertion and removal history. Only offer `Default` for a neutral state.

Sources: [Alexis King, *Parse, Don't Validate*](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/), [Rust API Guidelines (`C-CUSTOM-TYPE`)](https://rust-lang.github.io/api-guidelines/type-safety.html#arguments-convey-meaning-through-types-not-bool-or-option-c-custom-type), [Serde `#[serde(try_from)]`](https://serde.rs/container-attrs.html#serdetry_from--fromtype).
