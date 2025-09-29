# PostgreSQL Schema & Naming Guide

A practical standard for organizing schemas, objects, security, and governance in PostgreSQL. Designed for production use with clean namespacing and least-privilege access.

## Table of contents

* [[Schema strategy](https://github.com/REVREBEL/strategydb/wiki/_new#schema-strategy)](#schema-strategy)
* [[Search path](https://github.com/REVREBEL/strategydb/wiki/_new#search-path)](#search-path)
* [[Naming conventions](https://github.com/REVREBEL/strategydb/wiki/_new#naming-conventions)](#naming-conventions)
* [[Security & roles](https://github.com/REVREBEL/strategydb/wiki/_new#security--roles)](#security--roles)
* [[Object layout examples](https://github.com/REVREBEL/strategydb/wiki/_new#object-layout-examples)](#object-layout-examples)
* [[Migrations & lifecycle rules](https://github.com/REVREBEL/strategydb/wiki/_new#migrations--lifecycle-rules)](#migrations--lifecycle-rules)
* [[Data governance](https://github.com/REVREBEL/strategydb/wiki/_new#data-governance)](#data-governance)
* [[Multitenancy](https://github.com/REVREBEL/strategydb/wiki/_new#multitenancy)](#multitenancy)
* [[Conventions checklist](https://github.com/REVREBEL/strategydb/wiki/_new#conventions-checklist)](#conventions-checklist)
* [[Roll-out plan](https://github.com/REVREBEL/strategydb/wiki/_new#roll-out-plan)](#roll-out-plan)

---

## Schema strategy

**Recommended schemas**

* `auth` → users, roles, sessions, permissions
* `app` → core domain tables (e.g., hotels, stays, bookings, rates)
* `config` → reference/config data (countries, currencies, feature flags)
* `system` → migrations, jobs/queues, audit logs, KV, maintenance
* `reporting` → read-only views, marts, materialized views for BI
* `util` (optional) → shared helper functions, extension wrappers
* `public` → empty or utilities-only (lock down by default)

> Principle: organize by **function/ownership**. Prefer schema qualification over table-name prefixes (`auth.users` instead of `auth_users`).

---

## Search path

Production apps should **fully qualify** object names and not rely on search path order.

```sql
-- Example: dev convenience only
ALTER ROLE app_user SET search_path = app, public;
```

---

## Naming conventions

**General**

* All lowercase, `snake_case`.
* Avoid abbreviations unless widely understood.

**Tables & views**

* Tables: plural nouns → `users`, `bookings`, `rate_plans`
* Views in `reporting` (or suffix if needed): `reporting.bookings_daily`
* Materialized views: suffix `_mv` → `reporting.revenue_mv`

**Primary keys**

* Surrogate PK column: `id` (`bigserial`, `bigint`, or `uuid`)
* Natural keys: unique indexes; avoid as PK unless immutable

**Foreign keys**

* Column name: `<referenced_table>_id` → `user_id`, `hotel_id`

**Constraints**

* Primary key: `tablename_pkey`
* Foreign key: `tablename_<col>_fkey`
* Unique: `tablename_<col>_key`
* Check: `tablename_<rule>_check`

**Indexes**

* Single column: `idx_<table>_<col>`
* Multi-column: `idx_<table>_<col1>_<col2>`
* Partial: `idx_<table>_<col>_where_<hint>`
* Include method if helpful: `gin_idx_bookings_metadata`

**Functions / procedures**

* `verb_object[_qualifier]` → `grant_role`, `sync_rates`, `rebuild_reporting`
* Place in `util` or nearest data-owning schema

**Enums / domains**

* Prefer validated `text` + `CHECK` (lookup tables) over enums
* If used: `enum_<domain>_<name>`

---

## Security & roles

Use role layering and default privileges. Lock down `public`.

```sql
-- Lock down `public`
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE ALL ON DATABASE mydb FROM PUBLIC;

-- Role model (examples, no-login roles own/aggregate privileges)
-- owner_role owns schema objects; reader_role / writer_role get usage & DML
CREATE SCHEMA IF NOT EXISTS app AUTHORIZATION owner_role;

GRANT USAGE ON SCHEMA app TO reader_role, writer_role;
GRANT SELECT ON ALL TABLES IN SCHEMA app TO reader_role;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO writer_role;

ALTER DEFAULT PRIVILEGES IN SCHEMA app
  GRANT SELECT ON TABLES TO reader_role;
ALTER DEFAULT PRIVILEGES IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO writer_role;
```

> Create separate login roles (e.g., `app_ro`, `app_rw`) and **GRANT** them the non-login roles above.

---

## Object layout examples

```sql
-- AUTH
CREATE EXTENSION IF NOT EXISTS pgcrypto; -- for gen_random_uuid()

CREATE TABLE auth.users (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email         citext UNIQUE NOT NULL,
  password_hash text NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE auth.sessions (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  created_at    timestamptz NOT NULL DEFAULT now(),
  expires_at    timestamptz NOT NULL
);

-- CONFIG
CREATE TABLE config.countries (
  iso_code  char(2) PRIMARY KEY,
  name      text NOT NULL
);

CREATE TABLE config.feature_flags (
  key       text PRIMARY KEY,
  enabled   boolean NOT NULL DEFAULT false
);

-- APP (hotel domain sample)
CREATE TABLE app.hotels (
  id         bigserial PRIMARY KEY,
  name       text NOT NULL,
  brand_code text,
  timezone   text NOT NULL DEFAULT 'America/Los_Angeles'
);

CREATE TABLE app.bookings (
  id          bigserial PRIMARY KEY,
  hotel_id    bigint NOT NULL REFERENCES app.hotels(id),
  user_id     uuid   REFERENCES auth.users(id),
  check_in    date   NOT NULL,
  check_out   date   NOT NULL,
  room_nights int    GENERATED ALWAYS AS (GREATEST((check_out - check_in), 0)) STORED,
  status      text   NOT NULL CHECK (status IN ('pending','confirmed','cancelled')),
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_bookings_hotel_id ON app.bookings (hotel_id);
CREATE INDEX idx_bookings_status   ON app.bookings (status);

-- SYSTEM
CREATE TABLE system.migrations (
  id          bigserial PRIMARY KEY,
  name        text NOT NULL UNIQUE,
  applied_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE system.audit_logs (
  id          bigserial PRIMARY KEY,
  actor_id    uuid,
  action      text NOT NULL,
  target      text,
  payload     jsonb,
  created_at  timestamptz NOT NULL DEFAULT now()
);

-- REPORTING
CREATE MATERIALIZED VIEW reporting.revenue_mv AS
SELECT
  b.hotel_id,
  date_trunc('day', b.created_at) AS day,
  count(*) AS bookings,
  sum((b.status = 'confirmed')::int) AS confirmed
FROM app.bookings b
GROUP BY 1,2
WITH NO DATA;

CREATE INDEX idx_revenue_mv_hotel_day ON reporting.revenue_mv (hotel_id, day);
```

---

## Migrations & lifecycle rules

* One migration per feature; never edit objects ad-hoc outside migrations.
* Use **default privileges** so new objects inherit correct grants.
* Provide safe deprecation paths for drops/renames (compat views, staged rollout).
* Avoid cross-schema FKs unless clearly justified; document when used.

---

## Data governance

* Isolate sensitive data (PII/payment) in tighter schemas (`auth`, `app_private`).
* Consider **Row Level Security (RLS)** when using shared app roles.
* Treat `config` as read-mostly; mutate via controlled deployments.
* Centralize auditing in `system.audit_logs` (via triggers or app events).

---

## Multitenancy

**Single DB, tenant column + RLS** (common pattern):

```sql
-- Example: tenant isolation on app.bookings
ALTER TABLE app.bookings ADD COLUMN tenant_id uuid NOT NULL;
ALTER TABLE app.bookings ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON app.bookings
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

Application sets the tenant context per session:

```sql
SET app.tenant_id = '00000000-0000-0000-0000-000000000000';
```

> Keep `config` mostly global; add tenant override tables as needed.

---

## Conventions checklist

* [ ] Schemas by function: `auth`, `app`, `config`, `system`, `reporting`
* [ ] All names `snake_case`, lowercase
* [ ] Tables plural, PK `id`
* [ ] FK columns named `<table>_id`
* [ ] Explicit `CHECK` constraints for types/status
* [ ] Index names `idx_<table>_<col...>`
* [ ] Default privileges set per schema
* [ ] `public` locked down
* [ ] BI surfaces live in `reporting` (views/MVs only)
* [ ] Document schema purpose in `docs/db/SCHEMAS.md`

---

## Roll-out plan

1. **Create schemas** (`auth`, `app`, `config`, `system`, `reporting`).
2. **Set roles & default privileges** before creating tables.
3. **Migrate tables**: `ALTER TABLE … SET SCHEMA …` (mind FKs/views).
4. **Update application code** to use fully qualified names (or per-role search path).
5. **Lock down `public`** after references are updated.
6. **Add CI checks**