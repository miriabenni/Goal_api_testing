# 007. SQLite Persistence for User Goals

## Status
Superseded by 011-local-storage-data-layer.md

## Context

Run `user-goals-app-20261218` requires durable storage for shared goals across page reload and normal service restart (NFR-RELI-001). The confirmed data model (BR-001) is one `Goal` entity: `title` (required), `description`/note (optional), `due_date` (optional), `done` (optional, default not done). Expected scale is small (small group, ~1-10 concurrent users, tens to low hundreds of goals; ASM-002). No regulated/sensitive-data classification requires specialized storage controls (SEC-004).

The human selected **SQLite in a file** (design direction, 2026-12-18). Deployment mode is manual (team deploys); the storage location must be configurable and placed on persistent storage by the deploying team.

Baseline governance requires an ADR for persistence choice (`boundary-decision-requires-adr`) and parameterized queries only (`parameterized-queries-only`). Shared-database access across service boundaries is not introduced (single backend service owns the DB).

## Decision

We will persist goals in a SQLite 3 database file, owned exclusively by the Flask backend service.

- **Storage:** single file at a configurable path (`GOALS_DB_PATH`, default `./data/goals.db`), placed on persistent storage in deployed environments.
- **Schema:** table `goals` with columns `id` (TEXT UUID4 PK), `title` (TEXT NOT NULL), `description` (TEXT NULL), `due_date` (TEXT NULL, ISO `YYYY-MM-DD`), `done` (BOOLEAN/INTEGER NOT NULL DEFAULT 0), `created_at` (TEXT NOT NULL UTC ISO-8601), `updated_at` (TEXT NOT NULL UTC ISO-8601).
- **Access:** SQLAlchemy ORM parameterized queries only. No raw SQL string concatenation.
- **Initialization:** schema created on startup if missing (`create_all()` or equivalent idempotent migration step). No initial data migration (greenfield).
- **Lifecycle:** delete is hard delete (row removed) after explicit user confirmation in UI (BR-004). No audit history.
- **Backup:** team is responsible for file backup/restore per manual deployment hand-off; SQLite-safe backup recommended.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| PostgreSQL | Better for growth/concurrency/managed DB features, but adds setup/operational cost unnecessary for small-group low-volume scope. Kept as upgrade path. |
| In-memory store | Not durable across restart; violates NFR-RELI-001 / durable-persistence requirement. |
| JSON/flat file | Simple but risks corruption/concurrency issues and lacks query/validation support; SQLite provides safer durable storage with minimal overhead. |
| Reuse prior ADR-002 as-is | Prior ADR models only `id,title,created_at,updated_at` for a different run. This run requires the confirmed goal fields and default `done=false`. |

## Consequences

**Easier**
- Zero external database service to provision; simple local/dev setup.
- Durable single-file persistence fits small-group scale and manual deployment.
- Easy backup (copy SQLite file with safe backup practice).

**Harder / tradeoffs accepted**
- Limited concurrent write scaling; acceptable for 1-10 users (ASM-002).
- File must be on persistent storage; ephemeral containers/filesystems would lose data (called out in hand-off).
- Future multi-instance deployment would require migration to a shared DB (PostgreSQL path).
- Encryption at rest is provided by deployment/platform disk controls where available; application-level DB encryption is not added for non-regulated data (SEC-004).

## Related
- Requirement(s): FR-001, FR-002, FR-003, FR-004, FR-005, BR-001, BR-003, BR-004, BR-005, NFR-RELI-001, SEC-004, SEC-006
- Supersedes / Superseded by: None. Related prior context: `docs/adrs/002-sqlite-data-store.md` (different run, not superseded).