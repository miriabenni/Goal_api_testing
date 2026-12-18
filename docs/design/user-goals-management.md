# User Goals Management — Technical Design

## Overview

This design defines a small, greenfield web application that lets a small group create, view, edit, and delete shared goals in a browser (no sign-in). The solution is a Python (Flask) JSON API backed by a SQLite file for durable persistence, with a React single-page web screen for the goal list and goal forms. It is intentionally simple: one shared goal list, no accounts, no external integrations, and no regulated-data handling.

This package is for run `user-goals-app-20261218` (requirement: `docs/requirement/user-goals-management.md`, Final v1.0, 2026-12-18). It does not replace or modify the earlier `goal-app` design/ADR artifacts in this repository, which belong to a different run/feature.

## Background / Context

### Baseline Findings (architecture-analyst, 2026-12-18)
- **No prior baseline (greenfield).** No OpenSpec baseline, SDD, C4 diagrams, standalone NFR authority, API contract/schema files, or application code exist in the workspace. The repository contains only `.git/`, `.iris/`, and `docs/`.
- **Existing artifacts belong to a different run/feature and are not this run's package.** The repo contains `docs/requirement/goal-app.md`, `docs/design/goal-app.md`, `docs/design/deployment-plan.md`, and `docs/adrs/001-005` ("Goal App CRUD", 2026-12-08, title-only goal model). `.iris/runs/user-goals-app-20261218/RUN-STATE.md` records (2026-12-18T05:23:55Z): "existing docs/design/goal-app.md and ADRs found in repo but not recorded for this run; dispatching architect for this run's design package". These artifacts are not overwritten or reused as-is.
- **Model/scope conflict with prior artifacts.** Prior goal-app artifacts model only `id,title,created_at,updated_at` and no description/due date/done state. This run's confirmed requirement requires `title` (required), `description/note` (optional), `due_date` (optional), `done` (optional, default not done) (BR-001/FR-001..FR-005). New run-scoped ADRs/design are required.
- **Governance constraints (InCode baseline-policy v4, 2026-10-19; no active customer overlay).** Applicable non-overridable constraints carried into this design: ADR required for new service boundary/persistence choice/integration style/deployment-topology change (`boundary-decision-requires-adr`); shared-database-across-service-boundaries requires explicit ADR (not used); new externally-reachable boundary requires a documented STRIDE threat model as part of its ADR (`threat-model-required-for-new-external-boundaries`); identity-provider public/self-service registration requires review (N/A — no identity provider/auth); no hardcoded secrets; parameterized queries only; auth check required for protected operations (N/A — no protected operations by confirmed product decision; shared open access); least-privilege DB credentials; tenant isolation independent of AI output (N/A — no tenants/AI query path); secrets/sensitive data redacted in logs; encryption in transit and at rest; sensitive-data classification/minimization; destructive-action confirmation independent of model; tests required for behavior change; static analysis must pass; observability minimum for new services; collection endpoints must paginate; E2E cleanup/tagging rules apply to test suites.
- **No prior baseline note:** greenfield. No C4/SDD/OpenSpec to reconcile.

### Confirmed Direction (human, 2026-12-18)
- Deployment mode: **manual** (team deploys using their usual process; IRIS will not deploy). Design includes hand-off notes; no IRIS deployment plan.
- App stack: **Python (Flask) + React web screen** (Recommended option selected).
- Data store: **SQLite in a file** (Recommended option selected).

## Goals

- Deliver a simple browser-based shared goal manager for a small group (FR-001..FR-005, NFR-UX-001).
- Support goal CRUD with the confirmed fields: `title` required; `description`/note optional; `due_date` optional; `done` optional defaulting to not done (BR-001).
- Keep access shared and simple: no sign-in, no per-user isolation, no external integrations (BR-002, SEC-001, SEC-002).
- Persist goals durably across refresh/restart until explicitly deleted (NFR-RELI-001).
- Provide a clear manual-deployment hand-off (run/configure/health/backup notes) since the team deploys.
- Make NFR targets measurable where the requirement supports them; flag gaps as Open Questions.

## Non-Goals

- User accounts, sign-in, authentication, roles, or per-user/private goals (SEC-001, SEC-002).
- External integrations (calendar, email, spreadsheet, webhooks, third-party APIs).
- Notifications/reminders, categories/tags/priorities/sub-goals/attachments, reporting/analytics/export.
- Mobile native app, offline mode, real-time collaboration, multi-tenancy.
- Admin console, audit-history/compliance-grade logging, regulated-data handling.
- IRIS-managed deployment plan/execution (manual mode selected).
- Public-internet hardening beyond standard controls stated here; the app is intended for a trusted small group (RSK-002).

## Proposed Design

### Architecture Summary

A small two-component web application (modular monolith style, no distributed services):

| Component | Responsibility | Technology |
| --- | --- | --- |
| `frontend/` (React SPA) | Browser UI: goal list, add/edit form, delete confirmation, done toggle, empty/loading/error states. Calls backend JSON API. | React 18 (Vite build), JavaScript/TypeScript per implementation choice, `fetch` for API calls |
| `backend/` (Flask API) | JSON REST API for goal CRUD, validation, persistence, structured logging, health/readiness. Serves no HTML in production except optionally static build if team chooses single-host handoff. | Python 3.12+, Flask 3.x, Flask-SQLAlchemy/SQLAlchemy, SQLite |
| `data/` (SQLite file) | Durable goal storage in a single file (e.g. `data/goals.db`) on a persistent volume/path. | SQLite 3 |

The design keeps one deployable backend service plus static frontend assets. This is a new externally-reachable web/API boundary (browser -> frontend -> backend API) and is covered by a STRIDE threat model in ADR-009.

### Component & Data Flow

1. **View goals (FR-002, Journey 2).** Browser loads React SPA. SPA requests `GET /api/goals?limit=50&offset=0`. Backend validates pagination params, reads goals from SQLite via parameterized ORM query, returns JSON list + pagination metadata. SPA renders list (title, description/note, due date, done/not-done) or an empty state.
2. **Add goal (FR-001, Journey 1).** User submits form. SPA sends `POST /api/goals` with JSON body. Backend validates (`title` required, non-empty after trim, max lengths; `due_date` ISO date or null; `done` boolean or default false). Backend inserts row with generated UUID id and timestamps, returns `201` with created goal. SPA refreshes list / appends item.
3. **Edit goal / mark done (FR-003/FR-005, Journeys 3/5).** User edits fields or toggles done. SPA sends `PATCH /api/goals/{id}` with changed fields. Backend validates, updates row, returns `200` with updated goal. SPA reflects new values.
4. **Delete goal (FR-004, Journey 4).** User clicks delete; SPA shows explicit confirmation (BR-004). On confirm, SPA sends `DELETE /api/goals/{id}`. Backend deletes row, returns `204`. SPA removes item. No undo/trash (ASM-003/DEC-005 recommendation).

### API Contract (internal to this app; single-repo)

All endpoints are under `/api`. JSON request/response. No authentication (SEC-001). The backend is the system of record.

| Method | Path | Purpose | Request | Success response |
| --- | --- | --- | --- | --- |
| GET | `/api/health` | Health/readiness check | none | `200 {"status":"ok"}` |
| GET | `/api/goals` | List goals (paginated) | query: `limit` (int, default 50, max 100), `offset` (int, default 0, min 0) | `200 {"items":[Goal],"limit":50,"offset":0,"total":<n>}` |
| POST | `/api/goals` | Create goal | JSON GoalCreate | `201 Goal` |
| GET | `/api/goals/{id}` | Get one goal | path id (UUID) | `200 Goal` or `404` |
| PATCH | `/api/goals/{id}` | Update goal fields | JSON GoalUpdate (partial) | `200 Goal` or `404` |
| DELETE | `/api/goals/{id}` | Delete goal | path id (UUID) | `204` or `404` |

**Goal JSON shape:**
```json
{
  "id": "uuid",
  "title": "string",
  "description": "string|null",
  "due_date": "YYYY-MM-DD|null",
  "done": false,
  "created_at": "ISO-8601 UTC",
  "updated_at": "ISO-8601 UTC"
}
```

**GoalCreate:** `title` (required, string, 1..200 chars after trim), `description` (optional string, max 2000 chars, null/empty -> null), `due_date` (optional `YYYY-MM-DD` or null), `done` (optional boolean, default false).
**GoalUpdate:** any subset of `title`, `description`, `due_date`, `done`; at least one field required; same validation rules; `title` cannot be set to empty.

**Validation/error responses:** `400 {"error":"validation_error","details":[...]}` for invalid input (missing title, bad date format, out-of-range limit, unknown fields as needed). `404 {"error":"not_found"}` for missing goal. `500 {"error":"internal_error"}` without internal details.

**Pagination (required by baseline):** `GET /api/goals` always paginates. Default `limit=50`, max `100`. Response includes `total` for simple UI paging. This is a bounded small-group list (ASM-002) but the endpoint still defines pagination explicitly per policy.

**Date handling:** `due_date` is a calendar date (`YYYY-MM-DD`) with no time zone; stored as DATE/text in that format. UI uses a date input and displays unambiguously.

### UI/UX Behavior (minimal)

- **List view:** shows all goals (paged) with title, description preview, due date, done/not-done indicator. Empty state: "No goals yet" + clear "Add goal" action.
- **Add/Edit form:** fields for title (required), description/note (optional), due date (optional), done/not-done (checkbox/toggle). Missing title shows inline clear error; save disabled or rejected with message (BR-003).
- **Delete:** explicit confirmation dialog/message before calling DELETE (BR-004).
- **Done state:** visible in list; toggleable via edit (or a direct control that issues PATCH) (FR-005).
- **States:** loading indicator during fetch/save; error message on API failure; no silent failure.
- **Accessibility (basic, per NFR-ACCESS-001):** keyboard-operable controls, visible labels, visible focus, readable contrast; no WCAG level mandated.
- **Responsive:** usable on modern desktop/mobile browsers (NFR-PORT-001/NFR-ACCESS-001 assumptions).

### Security & Privacy Design

- **No auth by product decision (SEC-001/SEC-002).** All endpoints are open; no user identity/ownership. The deployment hand-off warns that public exposure makes goals visible to anyone who can reach the app (RSK-002).
- **No identity provider.** No Cognito/Auth0/Firebase/Auth signup flow is introduced; `identity-provider-public-registration-requires-review` is not applicable.
- **Input validation:** server-side validation for all fields (type, required title, lengths, date format, boolean). Reject unknown/malformed payloads with 400.
- **Injection prevention:** SQLAlchemy ORM parameterized queries only; no string-concatenated SQL (baseline `parameterized-queries-only`).
- **Secrets:** no secrets required for core app. DB path/config via environment variables; no credentials hardcoded (baseline `no-hardcoded-secrets`).
- **Transport:** HTTPS/TLS required for any deployed non-local access (SEC-003/NFR-SEC-001). TLS termination is a deployment concern (team hand-off); app listens on HTTP behind reverse proxy.
- **Data classification:** non-sensitive personal notes/goals (SEC-004). No regulated data. Logs must not contain secrets/sensitive personal data beyond minimal operational context; do not log full goal descriptions in error logs by default.
- **Destructive action:** delete requires explicit UI confirmation before API call (BR-004, baseline `destructive-action-confirmation-independent-of-model` for agent actions; user confirmation for UX).
- **Threat model:** STRIDE threat model for the externally-reachable web/API boundary is documented in ADR-009 (required by `threat-model-required-for-new-external-boundaries`).

### Observability & Operations (minimum)

- Structured JSON logs for key operations (create/update/delete/list errors) and failure paths (baseline `observability-minimum-for-new-services`, `coding.overridableDefaults.logging-format`).
- `GET /api/health` returns 200 when the service is up and can reach the DB.
- Basic error handling returns safe error codes/messages (no stack traces to clients).

## Alternatives Considered

| Alternative | Why not chosen |
| --- | --- |
| Reuse existing `goal-app` TDD/ADRs (001-005) as-is | They belong to a different run and model a different scope (title-only, no description/due_date/done). Reuse-as-is would fail FR-001/003/005 and create drift (architecture-analyst finding). |
| Node.js/Express + React | Viable; rejected for this run because Python/Flask was selected by the human and is simple for small CRUD scope. |
| FastAPI + React | Viable; slightly more structure than needed for this small scope. Flask selected. |
| PostgreSQL | Strong for growth, but adds operational/setup cost unnecessary for a small-group low-volume app. SQLite selected; PostgreSQL remains upgrade path. |
| Single-file server-rendered app (no React SPA) | Would work for small scope, but React SPA was selected and gives clear UI state handling for list/form/delete-confirm flows. |
| Add auth / per-user goals | Explicitly out of scope and contrary to SEC-001/SEC-002/BR-002 confirmed decisions. |

## Data Model / API Changes

### Data Model (SQLite, table `goals`)

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | TEXT (UUID4) | PRIMARY KEY | generated server-side |
| `title` | TEXT | NOT NULL | 1..200 chars after trim |
| `description` | TEXT | NULL | max 2000 chars |
| `due_date` | TEXT | NULL | ISO date `YYYY-MM-DD` |
| `done` | INTEGER/BOOLEAN | NOT NULL DEFAULT 0 | false=0, true=1 |
| `created_at` | TEXT | NOT NULL | ISO-8601 UTC |
| `updated_at` | TEXT | NOT NULL | ISO-8601 UTC |

**Indexes:** primary key on `id`. Optional index on `created_at` for default ordering (not required at this scale).

**Schema evolution:** greenfield, created on startup via SQLAlchemy `create_all()` or an equivalent migration step. No migration/backfill needed for initial delivery (DEP-001/DEC-005 migration not applicable). Future schema changes should use explicit migrations.

**Data lifecycle:** hard delete removes row permanently (DEC-005 recommended; BR-004 requires confirmation before delete). No soft-delete/audit history.

### API Changes

New API (greenfield). No existing endpoints. See "API Contract" above.

## Non-Functional Requirements

The measurable targets below carry forward the requirement baseline NFR table (`docs/requirement/user-goals-management.md`). QA resolves SLOs from this TDD and the ADRs; where the source does not support a number, the gap is listed in Open Questions rather than invented.

| Category | Target | Measured how | Source (stated / clarified / inferred) |
| --- | --- | --- | --- |
| Latency | p95 < 2 s for goal list/load and initial page data render; p95 < 1 s for save (create/edit) and delete API responses | Browser-observed UI action completion / API timing at 1-10 concurrent users, typical goal payload (< 10 KB), 50 stored goals | Recommended (NFR-PERF-001) |
| Throughput / scale | Support 1-10 concurrent users and 500 stored goals without functional degradation; pagination default 50 / max 100 per list request | Load/functional test with 10 concurrent users and 500-goal dataset | Recommended (NFR-PERF-001, ASM-002) |
| Error rate | < 1% server errors (5xx) across CRUD operations under target load; validation errors (4xx) are correct responses, not failures | API/load test result counts | Recommended (derived from NFR-PERF-001 small-group target) |
| Availability | No uptime SLA required (best-effort for small-group app). Deployed service restarts cleanly and serves `/api/health` within 30 s of process start. | `/api/health` smoke check after start/restart | Recommended/clarified (NFR-AVAIL-001) |
| Data durability | A goal that receives a successful create/edit response remains stored after page reload and after service restart until explicitly deleted. | Functional test: create goal, restart service, reload list, confirm present | Recommended (NFR-RELI-001) |
| Accessibility | Core CRUD screens keyboard-operable with visible labels and visible focus; color not sole indicator of done/error state; no WCAG conformance level mandated. | Manual accessibility smoke check (keyboard traversal, labels, focus, contrast spot check) | Recommended (NFR-ACCESS-001); no WCAG level mandated by source |
| Browser compatibility | Core CRUD flows work on current stable Chrome, Edge, Firefox, and Safari (latest at test time) on desktop; mobile browser usable for same flows. | Cross-browser smoke test | Recommended (NFR-PORT-001, ASM-001) |
| Security / privacy | HTTPS/TLS for all deployed non-local access; no hardcoded secrets; no sensitive/regulated data stored (goal notes are non-regulated personal notes per SEC-004); no auth by confirmed decision; input validation on all goal fields. | Config/code review; TLS check in deployed env; dependency/static checks | Confirmed/Recommended (SEC-001..007, NFR-SEC-001) |
| Maintainability / test coverage | Automated tests cover goal CRUD happy paths and key validation (missing/empty title, invalid date, invalid done value) and pass in CI/local run. | Test run passes | Recommended (NFR-MAINT-001) |
| Resource ceiling | No numeric CPU/memory ceiling mandated by source for this small-group app. | Not measured as a pass/fail SLO in this run | Open (see Open Questions) |

## Testing Strategy

- **Unit tests (backend):** validation rules (title required/trim/length, description length, due_date format, done boolean/default), goal model serialization, pagination parameter bounds.
- **Integration/API tests (backend):** CRUD happy paths (create/list/get/update/delete), default `done=false`, missing-title 400, invalid date 400, not-found 404, pagination limit/offset/total behavior, health endpoint.
- **Frontend component/UI tests:** list renders goals/empty state; add form requires title; edit updates fields; delete shows confirmation before calling API; done state displayed.
- **End-to-end smoke (optional but recommended):** browser flow add/edit/mark done/delete against running app.
- **Security checks:** dependency scan, static checks, no-secrets check; confirm no raw SQL string concatenation.
- **Non-functional smoke:** manual timing for list/save/delete; restart durability check; browser compatibility smoke; keyboard/focus smoke.
- **Test data:** sample goals covering title only; all fields populated; done=true; missing title (validation); invalid date. Automated E2E tests that write data must use a discoverable marker and clean up within suite code (baseline `test-created-data-is-tagged`, `e2e-suite-self-contained-cleanup`).

## Rollout Plan

Deployment mode is **manual** (team deploys). No IRIS deployment plan.

- **Phase 1 — Local/dev run:** run backend (Flask) and frontend (Vite dev or built static) locally; SQLite file in local `data/` path.
- **Phase 2 — Team deployment:** team deploys using their usual process following `## Deployment (manual)` hand-off notes below. Recommended simple shape: reverse proxy serves frontend static build and proxies `/api/*` to Flask service; SQLite file on persistent volume.
- **Data migration:** none (greenfield). Schema created on startup.
- **Rollback:** redeploy previous version / fix forward. SQLite schema is backward-compatible for additive field changes; destructive schema changes need explicit migration (out of scope).
- **Feature flags:** none needed (small scope).

## Risks & Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| RSK-002: Shared no-auth app exposed publicly leaks goals/notes | Medium | Manual deployment hand-off states trusted-network/small-group exposure expectation; do not expose publicly without adding auth. No auth is a confirmed product decision (SEC-001). |
| RSK-003: Accidental deletion causes data loss | Medium | Delete requires explicit confirmation (BR-004). Hard delete is permanent; backup guidance included in hand-off. |
| RSK-001: Scope creep beyond simple CRUD | Medium | Scope locked to FR-001..FR-005/out-of-scope list; no integrations/auth. |
| Data loss on ephemeral filesystem | Medium | Hand-off requires SQLite file on persistent path/volume; backup recommendation. |
| Invalid/oversized input | Low | Server-side validation and length limits; 400 responses. |
| Unclear NFR acceptance (recommended targets) | Low | Measurable targets recorded with source=Recommended; NFR-UX-001 confirmed. Open Questions flag unmeasured ceilings. |
| Different-run `goal-app` artifacts confused with this run | Medium | Distinct file names/paths (`user-goals-management`); this TDD/ADRs explicitly reference run and do not supersede 001-005. |

## Deployment (manual)

### How this is deployed today
Not documented in the repository. The workspace is greenfield and contains no README deploy/run section, no `docs/deploy*` runbook, and no CI/CD deploy workflow. Existing `docs/design/deployment-plan.md` and `docs/adrs/004-docker-compose-deployment.md` describe a Docker Compose plan for the different `goal-app` run; they are not deployment instructions for this run and are not adopted by this package.

### What this change asks of whoever deploys it

**Runtime shape (recommended, team may adapt):**
- One Python web service (Flask) exposing `/api/*` and `/api/health` on a configurable port (default `5000`).
- One static frontend build (React/Vite output) served by a web server/reverse proxy; proxy `/api/*` to the backend service.
- One persistent writable directory for the SQLite file.

**Build/start commands (to be confirmed in implementation README):**
- Backend: install Python deps; run with a production WSGI server (e.g. `gunicorn`) binding `0.0.0.0:$PORT`; do not use Flask debug server in deployed environments.
- Frontend: `npm ci && npm run build`; serve `dist/` as static files.

**Configuration / secret names (no values):**
- `GOALS_DB_PATH` (or equivalent) — filesystem path to SQLite database file (must be on persistent storage). Example default: `./data/goals.db`.
- `PORT` — backend listen port (default `5000`).
- `FLASK_ENV` / `APP_ENV` — runtime environment name (`production`/`staging`/`development` as used by team); must not enable debug in deployed env.
- `LOG_LEVEL` — optional, default `INFO`.
- `CORS_ORIGINS` — optional; only needed if frontend and backend are served from different origins in dev. Prefer same-origin proxy in deployment.
- No API keys, passwords, or external-service secrets are required.

**Before deployment:**
- Provision persistent storage for the SQLite file path.
- Ensure the process user can read/write the DB directory.
- Decide exposure scope (trusted small group/network). Do not expose publicly without adding authentication (SEC-001/RSK-002).
- Configure HTTPS/TLS termination at reverse proxy/load balancer/platform for any non-local access (SEC-003).

**Ordering / migrations:**
- No database migration step required for initial release; app creates schema on startup if missing.
- Deploy backend and frontend together when API contract changes; for this initial release either order is safe but same-release deploy is recommended.
- If SQLite file path changes, copy/migrate the file before starting new version.

**Health/verification after deploy:**
- `GET /api/health` returns `200 {"status":"ok"}`.
- Open web UI, create/edit/delete a goal, refresh page, confirm goal persists.

**Backup/restore (recommended):**
- Back up the SQLite DB file while writes are quiesced or using SQLite-safe backup. Restore by replacing file before start.

**Observability:**
- Collect structured JSON stdout/stderr logs from backend.
- Monitor health endpoint.

## Open Questions

| # | Question | Owner | Why it matters / measurement blocked |
| --- | --- | --- | --- |
| 1 | Which exact browsers/devices must be supported for the small group? | Requester / UX | NFR-PORT-001 assumes current major browsers; specific matrix affects test pass criteria. |
| 2 | Is basic accessibility sufficient, or is a specific WCAG level required? | Requester / UX | NFR-ACCESS-001 has no mandated WCAG level; a required level would add measurable audit criteria. |
| 3 | Is a numeric CPU/memory resource ceiling required? | DevOps / Requester | "Resource ceiling" NFR cannot be measured as pass/fail without a stated limit. |
| 4 | Should delete be hard-delete with confirmation (recommended) or soft-delete/trash? | Requester / Architect | Affects data lifecycle/restore behavior (BR-004/DEC-005 assume hard delete + confirmation). |
| 5 | Is any basic backup schedule/retention required for the deployed environment? | DevOps / Requester | Durability beyond single-file persistence depends on backup practice. |
| 6 | Should the goal list have a default sort (e.g., newest first, due date)? | UX / Architect | Affects list query and UI expectation; not specified. |
| 7 | Where will the team deploy (specific host/platform/network) and who owns operation? | DevOps / Requester | Manual hand-off is generic; TLS/backup/monitoring responsibilities depend on target environment. |
| 8 | Should API `POST`/`PATCH` accept unknown fields (ignore) or reject (400)? | Architect / Dev | Minor contract detail; recommend reject/ignore consistently and document in API tests. |
