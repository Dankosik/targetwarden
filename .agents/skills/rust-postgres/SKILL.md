---
name: rust-postgres
description: >-
  Rust PostgreSQL and SQLx boundaries: zero-downtime migrations, Type-State RLS scopes,
  PgBouncer/Odyssey transaction pooling, zero I/O in transactions, and CommitUnknown
  (ambiguous commit / disconnect) recovery.
license: MIT OR Apache-2.0
---

# Rust PostgreSQL

For any migration — including generated DDL — open [migrations.md](references/migrations.md) first. Update offline query metadata (`.sqlx/`) whenever schema or `sqlx::query*!` macros change. For every data-access change, establish who owns the checked-out connection and who can determine the write outcome after a disconnect.

## Who owns the connection?

Encode tenant and privilege scopes in Type-State pool/transaction wrappers (`TenantTx`, `ReadOnlyTx`, `SystemTx`) so handlers cannot query without establishing isolation at compile time. Retain pool lifecycle handles until shutdown and drain background tasks within the shutdown budget.

Under `TRANSACTION` pooling (PgBouncer / Odyssey), set RLS and session parameters strictly transaction-locally (`SELECT set_config('app.tenant_id', $1, true)` inside an explicit transaction — never session-level `SET`, because another tenant can reuse the same backend connection). Queue behind serialized locks before acquiring a pool connection whenever possible. Never perform external network I/O while a connection is checked out or a transaction is open (risks pool exhaustion and idle-in-transaction locks).

## When is a retry safe?

For retryable writes, record the operation key (`Idempotency-Key` or deterministic command ID) before starting the transaction, and commit the domain mutation and replay record atomically. Validate inputs, replay state, and preconditions before invalidating caches; install any write fence (such as a cache epoch/invalidation fence or lease check) immediately before `COMMIT` under an owner that can resolve the outcome even if the caller disappears.

- **`CommitFailed` (confirmed rollback):** pre-commit error or explicit DB rejection (`CHECK`, unique violation, serialization `40001`, deadlock `40P01`). Let the caller decide bounded retries within the overall deadline.
- **`CommitUnknown` (uncertain server outcome):** `tx.commit().await` fails with an I/O error, timeout, or ambiguous SQLSTATE (`57014` query_canceled, `40003` statement_completion_unknown). Reconcile against the source of truth by operation ID before retrying — never trigger a duplicate effect.
- **Cancelled commit future:** dropping `tx.commit().await` inside `select!`, timeout, or client disconnect yields no `Err`; treat and log the outcome as unknown, never as a confirmed rollback.

Do not decide retryability from an opaque HTTP `503` that conflates transient refusal with `CommitUnknown`. Verify migrations, offline query metadata, and RLS/transaction isolation against a real local PostgreSQL engine (and transaction pooler where deployed); mark unrun suites `pending CI`.
