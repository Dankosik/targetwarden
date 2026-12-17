---
name: rust-security
description: >-
  Rust security boundaries: fail-closed access control, JWT profile separation (RFC 8725),
  SSRF-safe outbound HTTP, path/subprocess containment, bounded decompression, and redaction.
license: MIT OR Apache-2.0
---

# Rust Security

Trace who can obtain data or trigger an action across every trust boundary, including retries and failures. Missing, ambiguous, expired, or unparseable credentials, tenant scope, paths, or required configuration fail closed. Express eligibility with one exhaustive positive allowlist rather than a drifting denylist, and check authorization on the concrete object and action on every request.

**Identity.** Bind each JWT class (user session, service-to-service, webhook, OIDC) to its own verification profile pinning allowed algorithms (never `none` or symmetric/asymmetric confusion), `typ`, `iss`, `aud`, clock skew, and JWKS freshness (RFC 8725 §§3.8–3.12). Never call `jsonwebtoken::dangerous::insecure_decode*` or bypass TLS certificate verification (`rustls::*::dangerous`) on trust paths. Prove with a negative test that a valid token from one profile fails another.

**Addresses and egress (SSRF).** Separate fixed trusted upstream clients from dynamic/user-supplied URL clients by type. Reject embedded userinfo, whitespace, control characters, fragments, and URLs that `cannot_be_a_base()`. After canonicalization (accounting for trailing dots on hostnames), allow only explicitly permitted schemes and addresses. Resolve DNS explicitly, validate every resolved IP — applying IPv4 policy to IPv4-mapped IPv6 (`::ffff:`) and rejecting deprecated IPv4-compatible, loopback, private, link-local, metadata, CGNAT, and translated ranges — connect directly to the validated IP to prevent DNS rebinding, and re-validate every redirect hop.

**Filesystem and subprocesses.** When handling untrusted workspaces, archives, or user paths, reject `..`, absolute paths, symlinks, hardlinks and device nodes. In a mutable tree, enforce containment when opening the file (e.g., `O_NOFOLLOW` / `openat` / `cap-std`) rather than relying on an earlier [canonical path check that can race (TOCTOU)](https://doc.rust-lang.org/std/fs/index.html#time-of-check-to-time-of-use-toctou). Invoke subprocesses via argument vectors (`Command::new` + `.arg`), never shell strings, keeping caller-controlled values out of option positions (`--` where supported).

**Failure, amplification, and redaction.** Bound input bytes, nesting depth, and decompressed size against decompression bombs (never `zstd::decode_all`, `zstd::bulk::decompress`, `tar::Archive::unpack`, or `lz4_flex::block::decompress_size_prepended`; prefer `flate2::read::MultiGzDecoder`), worker count, and post-cancel work before spending resources. Never `#[derive(Debug)]` on types holding secrets or PII. Inspect the entire error chain to logs, responses, and panic hooks: a safe outer message can still leak untrusted input via a parser's `Display` or `Error::source()`.

Back every trust boundary with a negative test, verify non-zero executed test counts explicitly, run `cargo test --doc` for `compile_fail` boundaries, and remember that lint bans alone do not prove data safety.
