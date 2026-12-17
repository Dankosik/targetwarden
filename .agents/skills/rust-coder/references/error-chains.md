# Errors callers can use

A caller should know what failed, where and what to do next. Separate remedies with variants and keep disjoint failure phases distinct. Internal causes with one remedy can share a variant. Use an opaque wrapper if callers only need queries. Mark evolving public errors `#[non_exhaustive]`. Keep driver errors inside the crate.

Keep both ends of a broken relation and the relevant location. Render a cause only once.

Carry outer context such as a file path through parse errors too. Keep the inner entry, field, or line and the original cause. Let `source()` own that cause and omit it on leaf errors. Use transparent routing (`#[error(transparent)]`) only when adding no context. Avoid blanket `#[from]` / `impl From<E>` conversions that lose which operation failed. Keep messages lowercase without trailing punctuation and stable metric labels separate.

Return rejected owned data through `into_payload(self)`. Implement redacted `Debug` without requiring `T: Debug`. Exclude secrets, PII and raw untrusted values from every layer, including deserialization, `Display` and the entire source chain.

Sources: [Sabrina Jewson, *Modular Errors in Rust*](https://sabrinajewson.org/blog/errors), [BurntSushi, *Error Handling in Rust*](https://blog.burntsushi.net/rust-error-handling/), [Rust API Guidelines (`C-GOOD-ERR`)](https://rust-lang.github.io/api-guidelines/).
