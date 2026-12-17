---
name: rust-http-api
description: >-
  Rust HTTP and Axum contracts: auth-before-decode extractor precedence, outer Router::layer,
  RFC 9457 errors, body limits, Idempotency-Key, conditional requests, SSE/streaming, and OpenAPI.
license: MIT OR Apache-2.0
---

# Rust HTTP API

## What response does the client see?

For protected routes, place a typed proven principal (`VerifiedPrincipal` or a private `FromRequestParts` extractor with narrow trusted construction) as the **first (leftmost)** handler argument ahead of `Path`, `Query`, other header extractors, and body (`Json`/`Form`) extractors. `Extension<T>` alone neither proves authentication nor prevents middleware drift from turning into a `500`.

Verify failure precedence on the mounted `Router`. An unauthenticated request with a malformed body must return `401` with `WWW-Authenticate: Bearer` ahead of `400`/`422`, while preserving RFC 6750 `400 invalid_request` for syntactically malformed `Authorization` headers and documented protocol exceptions (such as OAuth2 client-authenticated token endpoints under RFC 6749 §5.2). When auth protects unknown paths and disallowed methods, verify `401` ahead of `404`/`405`: `Router::route_layer` skips unmatched routes, so wrap fallbacks with an outer `Router::layer`. Distinguish `403 Forbidden` from concealing `404 Not Found`.

Normalize all `4xx`/`5xx` application and framework rejections (`Path`, `Query`, `Json`, fallbacks) into sanitized RFC 9457 `application/problem+json` with stable error codes and zero raw internal errors, SQL, stack traces, or secrets (preserving `Allow` on `405`).

## What survives a retry?

Re-check current permissions on idempotent replays too. For `Idempotency-Key` writes, use `#[serde(deny_unknown_fields)]` for closed request shapes [without flattening](https://serde.rs/container-attrs.html#deny_unknown_fields), bind the key to `(tenant, caller, method, route, canonical body, preconditions)`, return `422` on mismatch (without mutating state or evicting warm caches) and `409` on an in-flight duplicate, and cache only terminal outcomes (`2xx` and deterministic failures). Distinguish omitted fields from explicit `null` on partial updates (`Option<Option<T>>` or a tri-state `PATCH` enum).

For `If-Match`, verify `404` vs `412` precedence per [RFC 9110 §13.2.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.2.1). For `If-None-Match`, support tag lists, `*`, and weak tags (`W/"..."`). Align transport body limits (`DefaultBodyLimit`) with domain payload budgets including JSON framing and escaping, rejecting oversized bodies before unbounded allocation.

## Who owns work after headers flush?

Request-admission layers (such as Tower `ConcurrencyLimitLayer`) often release their permit when response headers flush. Separate that permit from streaming lifetimes: on SSE responses, tie a `CancellationToken` drop guard to the response body while keeping the backend bulkhead permit on a deadline-bounded producer task. On streaming downloads holding downstream connections or cursors, enforce poll-independent wall-clock reclamation even if the client stops reading. Once headers flush, signal failure through the stream's error event and close cleanly — the HTTP status code can no longer change.

## How to verify compatibility

Generate or check OpenAPI specs against live routes in CI, run breaking-change diffs against the base spec, and verify rolling upgrade and rollback compatibility (`N` / `N-1`) for supported clients.
