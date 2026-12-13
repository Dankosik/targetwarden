# Zero-Downtime PostgreSQL Migrations

Never rewrite applied migration history. Keep timestamps strictly monotonic (`YYYYMMDDHHMMSS_<slug>.sql`). Run migration runners over a direct or session-affine DSN (never a `TRANSACTION`-mode pooler) when holding session-level `pg_advisory_lock`.

During rolling deployments, preserve compatibility for both old and new readers and writers (`expand -> migrate -> contract`). Expand the schema before switching writes, and account for stored data, in-flight retries, and the last rollback-safe version. Under a bounded `lock_timeout`, split `CHECK`, foreign-key, and `NOT NULL` constraints (PostgreSQL 18 supports `NOT NULL NOT VALID`) into `ADD ... NOT VALID` and a separate transaction/migration running `VALIDATE CONSTRAINT`.

End every multi-tenant table definition with both `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY`. Define tenant views with `WITH (security_invoker = true)` (PostgreSQL 15+). Avoid materialized views over tenant-scoped data.

Protect append-only audit and ledger tables with `REVOKE UPDATE, DELETE, TRUNCATE`. In `SECURITY DEFINER RETURNS SETOF` functions, bound the final output with `LIMIT` or `FETCH FIRST` (a limit inside a subquery does not bound rows after a join).

For a single idempotent `CREATE INDEX CONCURRENTLY` or `DROP INDEX CONCURRENTLY IF EXISTS`, place any runner non-transactional directive (such as `-- no-transaction`) at byte 0, line 1 with no BOM or leading comments. After a failed concurrent index build, check for and drop the resulting `INVALID` index (`pg_index.indisvalid = false`) via `DROP INDEX CONCURRENTLY` before retrying.

Verify migration ordering, SQL linting (such as Squawk), and schema parity against a real PostgreSQL instance. Checking RLS flags and grants statically does not prove cross-tenant query isolation — prove isolation with real negative queries.
