# 006. Flask JSON API Backend for User Goals

## Status
Superseded by 013-static-file-hosting.md

## Context

Run `user-goals-app-20261218` requires a small greenfield web application where a small group can create, view, edit, and delete shared goals in a browser (no sign-in, no external integrations). The confirmed requirement (`docs/requirement/user-goals-management.md`, FR-001..FR-005, BR-001..BR-003, SEC-001..SEC-002) defines one Goal entity with `title` (required), `description`/note (optional), `due_date` (optional), and `done` (optional, default not done), durable persistence, and shared access.

The human selected the app stack direction: **Python (Flask) + React web screen** and **SQLite in a file** (design direction, 2026-12-18). The repository contains prior proposed ADRs (`docs/adrs/001-005`) for a different "Goal App CRUD" run (title-only model); they are not adopted for this run and are referenced only as prior context.

Baseline governance (InCode baseline-policy v4) requires an ADR for a new service boundary/persistence choice (`boundary-decision-requires-adr`), parameterized queries only, structured logs/health check for new services (`observability-minimum-for-new-services`), and pagination for collection endpoints (`collection-endpoints-must-paginate`).

## Decision

We will implement the backend as a small Python 3.12+ Flask 3.x JSON REST API service (`backend/`).

- The service exposes `/api/health`, `/api/goals` (list/create), and `/api/goals/{id}` (get/update/delete) as JSON endpoints.
- Data access uses SQLAlchemy/Flask-SQLAlchemy ORM with parameterized queries only; no raw SQL string concatenation.
- Validation is enforced server-side (title required 1..200 chars after trim; description max 2000 chars; `due_date` ISO `YYYY-MM-DD` or null; `done` boolean default false).
- `GET /api/goals` is paginated (`limit` default 50, max 100, `offset` default 0) and returns `items`, `limit`, `offset`, `total`.
- The service emits structured JSON logs for key operations and failure paths and exposes `GET /api/health`.
- The service listens on a configurable port (default 5000) and is intended to run behind a reverse proxy in deployed environments; Flask debug mode is disabled outside local development.
- No authentication/authorization layer is added, consistent with confirmed SEC-001/SEC-002 (shared open access, no regulated data). This is a product decision, not a missing control.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Python FastAPI | Viable and provides automatic schema/docs; not selected because Flask was chosen for this run and keeps the smallest CRUD footprint. |
| Node.js/Express | Viable single-language option with React; not selected because Python/Flask was chosen for this run. |
| Reuse prior ADR-001 as-is | Prior ADR targets a different run/model (title-only). This run needs a run-scoped decision covering the confirmed goal fields and API contract. |
| Django | Too heavyweight for a single-entity CRUD app with no admin/auth requirements needed. |

## Consequences

**Easier**
- Simple, well-understood stack for small CRUD APIs and local development.
- Clear service boundary: React UI consumes JSON API; backend owns validation and persistence.
- ORM supports parameterized access and straightforward SQLite integration.

**Harder / tradeoffs accepted**
- Flask does not generate OpenAPI/schema automatically; the API contract must be maintained in the design/tests.
- Two-language stack (Python + JavaScript) requires separate toolchains.
- No auth means any reachable deployment exposes shared data (accepted per SEC-001/RSK-002; mitigated by deployment hand-off).

## Related
- Requirement(s): FR-001, FR-002, FR-003, FR-004, FR-005, BR-001, BR-002, BR-003, SEC-001, SEC-002, SEC-006, NFR-MAINT-001, NFR-RELI-001
- Supersedes / Superseded by: None. Related prior context: `docs/adrs/001-python-flask-backend.md` (different run, not superseded).