# ADR-002. SQLite File-Based Data Store

## Status
Superseded by 011-local-storage-data-layer.md

## Context

The Goal App CRUD requires persistent storage for goal records. The approver chose SQLite during the Design Direction gate over PostgreSQL.

The InCode baseline policy's `boundary-decision-requires-adr` rule mandates an ADR for any new persistence choice.

The data model is minimal — a single table with four fields (id, title, created_at, updated_at). The expected data volume is small (~50–200 goals for personal use). The expected concurrency is low (~10 simultaneous users, mostly reading). The application has no multi-tenancy requirement.

## Decision

Use **SQLite** as the sole data store for the Goal App.

- The database is a single file (`goals.db`) stored on a Docker volume (`app-data`) for persistence across container restarts.
- Flask-SQLAlchemy handles schema creation on application startup (create tables if they don't exist).
- Goal IDs are UUID4 strings, stored as TEXT.
- The `goals` table is created with `id TEXT PRIMARY KEY, title TEXT NOT NULL, created_at TEXT NOT NULL, updated_at TEXT NOT NULL`.

SQLite is chosen for zero operational overhead: no separate database server to install, configure, or maintain. For the expected scale, SQLite's performance is adequate — it handles ~10 concurrent readers fine, and sequential writes (the typical pattern for goal CRUD) are fast.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| PostgreSQL | Strong relational features, handles concurrent users well, can scale later. Requires a separate database server to run and maintain — more operational overhead than justified for a small CRUD app. |
| MongoDB | Document-oriented, flexible schema. Not needed for a structured single-table model. Adds a separate server. |

## Consequences

- **Easier:** Zero setup — the database file is created automatically. No connection pooling, no replication, no backup scripts. The entire application is self-contained in one Docker Compose file.
- **Harder:** SQLite does not support concurrent writes well — only one writer at a time. For a personal goal app with mostly-read access patterns, this is acceptable.
- **Migration path documented:** If scale demands it (e.g., 100+ concurrent users, write-heavy workloads), the system can be migrated to PostgreSQL. The UUID primary key and ISO 8601 timestamps are compatible with PostgreSQL. The ORM layer (Flask-SQLAlchemy) abstracts the database dialect. The migration would require: (a) adding a PostgreSQL container to the Docker Compose file, (b) changing the SQLAlchemy connection URI, (c) running a data export/import. The API contract remains unchanged.
- **Tradeoff accepted:** The approver chose simplicity over scalability. The migration path is documented but not implemented.

## Related

- Requirement(s): BR-001
- Supersedes / Superseded by: None
