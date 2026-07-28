# ADR-065 — The Supabase Data API is not part of the architecture: deny-all RLS on `public`

**Status:** Accepted 2026-07-28 · **Extends** [ADR-002](002-supabase-pgvector-for-index.md)
(Supabase Postgres + pgvector) · **Relates to** [ADR-007](007-auth-password-session-cloudflare.md)
(the server owns auth), [ADR-011](011-alembic-migrations-plain-sql-no-orm.md) (schema changes are
Alembic revisions), CLAUDE.md rule 11 (secrets discipline) · **Landed as** migration `023`.

## Context

A security-advisor sweep of the hosted project returned five ERROR-class findings — `rls_disabled_in_public`
on 24 tables, `security_definer_view` on `capture_interactions`, `sensitive_columns_exposed` on the chat
tables. Reading them as "we forgot to switch RLS on" understates the problem. The root cause is that
**Supabase's PostgREST Data API was enabled and `public` was exposed through it**, and Supabase's stock
grants hand `anon` and `authenticated` full `SELECT/INSERT/UPDATE/DELETE` on every table in `public`.
The publishable (`anon`) key is *public by design* — it ships in any frontend, and it authenticates as
`anon`.

This was not theoretical. An unauthenticated request with only the publishable key returned data:

```
GET /rest/v1/alembic_version   →   200   [{"version_num":"022"}]
```

Anyone holding that key could read — or `DELETE` — `nodes` / `edges` / `chunks` (the whole index),
`captures`, `chat_sessions` / `chat_messages`, and the bearer tokens in `mcp_tokens` and `auth_sessions`.
Rule 1 (the graph store is truth) softens the *index* half of that: a wiped `nodes`/`edges`/`chunks` is
rebuildable via `POST /admin/reindex`. It does nothing for the rest — chat history, operational state,
and live session/MCP tokens are not rebuildable, and **read** exposure is not undone by any rebuild.

Two details made it worse than a one-time misconfiguration:

* **It regenerated itself.** `ALTER DEFAULT PRIVILEGES` in `public` granted the same full DML to `anon`
  on *every future table*. Each Alembic revision that added a table silently re-opened the hole. Fixing
  only today's tables would have been a fix with a half-life.
* **A view read straight through the intended fix.** `capture_interactions` was `SECURITY DEFINER`, so
  it executes as its creator (the owner role, which carries `BYPASSRLS`) and would have kept serving
  `agent_runs` no matter what RLS said about the underlying table.

## Decision

**§1 — The Data API is not an architectural surface, so the posture is deny-all, not per-row policy.**
Braindan is single-tenant. The server owns its own auth (ADR-007) and reaches Postgres directly over
`asyncpg` as the table owner, which carries `BYPASSRLS`; nothing in `server/`, `web/`, or `deploy/`
uses PostgREST or `supabase-js`. There are **no Supabase Auth users**, so `auth.uid()` is null in every
session that matters — policies keyed on it would be theatre, and would imply a multi-tenant model that
does not exist. The correct answer is that the API roles get nothing.

**§2 — RLS on every table in `public`, with zero policies.** No policies *is* the deny-all: any role
without `BYPASSRLS` sees no rows. Deliberately **not** `FORCE ROW LEVEL SECURITY` — the owner role the
server connects as must keep reading through it.

**§3 — Grants revoked.** `anon` and `authenticated` lose all privileges on tables, sequences, and
functions in `public`, so the tables are not merely empty to them, they are not addressable.

**§4 — Default privileges revoked. This is the clause that makes it durable** — without it §2 and §3
are a snapshot and the next migration leaks again.

**§5 — Views run as the invoker.** `capture_interactions` moves to `security_invoker = true` so the
deny-all applies *through* the view.

**§6 — It lives in an Alembic revision, not a console click** (ADR-011). Migration `023` is idempotent
and role-guarded (`anon` / `authenticated` / `supabase_admin` don't exist on the local dev Postgres, so
every role-dependent statement no-ops there). A rebuilt or restored database is therefore locked **by
construction**, not by remembering to re-click something.

**§7 — Standing rule.** Every new table in `public` inherits deny-all. Re-enabling any part of the Data
API requires a new ADR *plus* an explicit `GRANT` *plus* real policies — the friction is the point.

## Consequences

- ✅ The publishable key now yields `42501 permission denied` on every table and on the view. Verified
  post-migration alongside a data-integrity check (row counts unchanged, server read path unaffected).
- ✅ All ERROR-class advisories cleared.
- ✅ The server is untouched: an owner with `BYPASSRLS` is not subject to RLS, and its grants were never
  in scope.
- ⚠️ **The advisor now reports 24 × INFO `rls_enabled_no_policy`. That is the expected steady state** —
  it is what deny-all looks like to a linter that assumes you want a multi-tenant app. Do **not** "fix"
  it by adding permissive policies; that would re-open exactly what §1–§3 closed.
- ⚠️ **Residual (accepted):** `supabase_admin`'s default privileges still name `anon`. The owner role is
  not a member of `supabase_admin`, so the revision cannot revoke them — it degrades with a `NOTICE`
  rather than failing. This only bites for objects **`supabase_admin` itself creates** in `public`;
  Alembic runs as the owner, whose defaults are now clean, so it does not fire in practice.
- ⚠️ **Residual (accepted):** `public` carries `USAGE` for the `PUBLIC` pseudo-role, which the API roles
  inherit. Revoking the *named* schema grants is therefore tidying, not a lock — the table grants (§3)
  and RLS (§2) are what actually deny access.
- ⚠️ **Deferred:** the `vector` extension remains in `public` (advisor WARN). Moving it risks type and
  operator-class resolution in the existing HNSW indexes and in migration replay, for close to zero gain
  now that the API roles have no reach into the schema. Worth doing as its own change with a test, not
  as a drive-by.
- ⚠️ **Operational, not expressible as a migration:** disabling the Data API in project settings is the
  belt-and-braces kill switch and should be done. Nothing uses it.
- ⚠️ **Treat the pre-`023` window as an exposure.** The publishable key is not a secret, so rule 11's
  "rotate immediately" clause does not attach to the *key* — the exposed **data** is the issue. The API
  logs are the only evidence of whether anyone reached it.

### Rejected

- ❌ **Per-row policies keyed on `auth.uid()`** — no Supabase Auth users exist; see §1.
- ❌ **`REVOKE USAGE ON SCHEMA public FROM PUBLIC`** — closes the §-residual above, but reaches well
  beyond the API roles for a gain already covered twice over by grants + RLS.
- ❌ **Fixing it in the dashboard only** — invisible to the repo, lost on any rebuild, and a direct
  contradiction of ADR-011.
