# Goal App CRUD — Technical Design

## Overview

A web application supporting full CRUD (Create, Read, Update, Delete) operations on goal records. Each goal consists of a single field — its title. The application has no authentication; anyone who opens the app in a browser can view and manage all goals. Data is classified as personal/internal.

The system is a modular monolith composed of a Python/Flask backend serving a REST API, a React frontend providing the user interface, and an SQLite file-based database for persistent storage. All components run in Docker containers orchestrated by Docker Compose.

## Background / Context

This is a greenfield project — no existing codebase, no prior architecture, no data to migrate. The workspace contains only `.git/`, `.iris/`, and `.gitignore`.

The approved design direction (Design Direction gate, 2026-12-08) has settled:

| Decision | Choice | Approved By |
| --- | --- | --- |
| Backend | Python + Flask | The person who requested this work |
| Data Store | SQLite (file-based) | The person who requested this work |
| Frontend | React | The person who requested this work |
| Infrastructure | Docker Compose (local) | The person who requested this work |
| Deployment Mode | IRIS deploys (plan) | The person who requested this work |

Governance constraints from the InCode baseline policy (v4, last reviewed 2026-10-19):

- `boundary-decision-requires-adr` — ADR mandatory for new service boundary, persistence choice, integration style, and deployment-topology decision
- `destructive-action-confirmation-independent-of-model` — Goal deletion requires user confirmation established independently of any model output
- `threat-model-required-for-new-external-boundaries` — The externally-reachable web app requires a documented STRIDE threat model as part of its ADR
- `parameterized-queries-only` — All data-access queries must use parameterization, never string concatenation
- `encryption-in-transit-and-at-rest` — TLS for all endpoints; encrypted at rest for sensitive data
- `collection-endpoints-must-paginate` — The goal listing endpoint must define pagination
- `observability-minimum-for-new-services` — Structured JSON logs and a health/readiness endpoint

No existing SDD, ADRs, C4 diagrams, or NFR documents exist in the workspace. Five ADRs are produced alongside this TDD to satisfy the `boundary-decision-requires-adr` policy.

## Goals

- Allow any user with browser access to create, view, edit, and delete goals
- Provide a clean, responsive web interface for goal management
- Persist goal data durably in a file-based database (zero operational overhead)
- Containerize the entire stack for reproducible deployment via Docker Compose
- Satisfy all non-overridable InCode governance policies without adding authentication complexity

## Non-Goals

- Authentication or authorization — no user accounts, no login
- Goal metadata — no description, due date, priority, status, or tags
- Multi-user data isolation — all goals are shared
- Real-time collaboration or notifications
- Mobile application
- Audit logging or goal history
- Data backup and restore automation (manual only)
- Localization or internationalization

## Proposed Design

### System Architecture

```
┌──────────────────────────────────────────────────────┐
│                   Docker Compose                      │
│  ┌─────────────────┐    ┌─────────────────────────┐  │
│  │   React App     │    │   Flask API Server      │  │
│  │   (nginx)       │───▶│   + SQLite              │  │
│  │   Port 80       │    │   Port 5000 (internal)  │  │
│  └─────────────────┘    └─────────────────────────┘  │
└──────────────────────────────────────────────────────┘
       ▲                              ▲
       │ Browser                      │
       │ HTTP/HTTPS                   │
```

The system has two Docker containers:

1. **Frontend container** — An nginx image serving the built React SPA on port 80 (exposed to the host). It proxies API requests to the backend.
2. **Backend container** — A Python runtime running Flask, serving the REST API on port 5000 (internal only, not exposed to the host). The SQLite database file is persisted on a Docker volume so it survives container restarts.

This is a modular monolith — the frontend and backend are separate services for independent build and deployment, but they run together as one deployable unit.

### Data Model

```
┌────────────────────┐
│  Goal              │
├────────────────────┤
│  id: UUID (PK)     │
│  title: string     │
│  created_at: datetime │
│  updated_at: datetime │
└────────────────────┘
```

**Goal entity:**
- `id` — UUID, auto-generated on creation, immutable primary key
- `title` — string, required, non-empty, user-facing goal name
- `created_at` — ISO 8601 timestamp, set on creation, immutable
- `updated_at` — ISO 8601 timestamp, set on creation and updated on every modification

The `created_at` and `updated_at` fields are infrastructure timestamps, not user-facing goal attributes. They support ordering the goal list and potential future soft-delete without changing the user model.

### API Design

The Flask backend exposes a RESTful API at `/api/goals`:

| Method | Path | Description | Request Body | Response |
| --- | --- | --- | --- | --- |
| `GET` | `/api/goals` | List all goals (paginated) | — | `200` + array |
| `POST` | `/api/goals` | Create a new goal | `{title}` | `201` + object |
| `GET` | `/api/goals/{id}` | Get one goal by ID | — | `200` + object |
| `PUT` | `/api/goals/{id}` | Update a goal's title | `{title}` | `200` + object |
| `DELETE` | `/api/goals/{id}` | Delete a goal | — | `204` |

All API responses use JSON. All request bodies use `application/json`.

#### Pagination

Per the `collection-endpoints-must-paginate` governance policy, the goal listing endpoint uses limit/offset pagination:

- `GET /api/goals?limit=50&offset=0`
- Default `limit`: 50, maximum `limit`: 200
- Response: `{"data": [...], "total": 127, "limit": 50, "offset": 0}`

Rationale: cursor-based pagination would require an extra `sort_by` parameter and is overkill for a single small table with a known maximum row count (~thousands for personal goal lists).

#### Error Responses

| Status Code | When | Body |
| --- | --- | --- |
| `400` | Invalid request body (missing title, empty title, title too long) | `{"error": "description"}` |
| `404` | Goal not found (GET, PUT, DELETE) | `{"error": "Goal not found"}` |
| `422` | Title exceeds maximum length (256 chars) | `{"error": "Title too long"}` |
| `500` | Unexpected server error | `{"error": "Internal server error"}` |

#### Example: Create a Goal

```
POST /api/goals
Content-Type: application/json

{"title": "Learn Python"}

---
201 Created
Content-Type: application/json

{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Learn Python",
  "created_at": "2026-12-08T12:00:00Z",
  "updated_at": "2026-12-08T12:00:00Z"
}
```

#### Example: List Goals

```
GET /api/goals?limit=10&offset=0

---
200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "title": "Learn Python",
      "created_at": "2026-12-08T12:00:00Z",
      "updated_at": "2026-12-08T12:00:00Z"
    }
  ],
  "total": 1,
  "limit": 10,
  "offset": 0
}
```

### Frontend Design

The React frontend provides a single-page application with:

- **Goal List** — displays all goals, ordered by most recently updated first. Shows pagination controls for large lists.
- **Create Goal** — a text input with a "Add" button. Empty input disables the button. On submit, posts to the API and refreshes the list.
- **Edit Goal** — clicking a goal's title enters inline edit mode. A "Save" and "Cancel" appear. On save, puts to the API. On cancel, reverts the title.
- **Delete Goal** — each goal row has a delete button. Clicking it opens a confirmation dialog: "Delete goal 'Learn Python'? This cannot be undone." On confirm, deletes via the API.

The frontend is built with React and served by nginx. API calls use `fetch()` to the relative path `/api/goals`, which nginx proxies to the backend.

### Delete Behavior

Per BR-002 (assumed), goal deletion requires user confirmation in the UI. The backend enforces this by using the `DELETE` HTTP method (a destructive action that browsers and HTTP clients treat differently from `GET`/`POST`). The confirmation dialog in the frontend is the user-facing confirmation; the use of `DELETE` is the server-side enforcement.

The deletion is **hard delete** — the row is permanently removed from the database. Rationale: the requirement says "delete" and the data model is title-only with no business logic depending on historical records. If soft delete is later required, it adds a column and changes the API; the hard-delete baseline is simpler and matches the stated requirement.

### Deployment

The deployment plan is documented separately at `docs/design/deployment-plan.md`. In summary:

- Three environments: dev → staging → production
- Each environment runs its own Docker Compose stack
- IRIS automates the deployment pipeline (plan mode)
- Recreate rollout strategy (stop old containers, start new ones)
- Final-only approval policy (production deployment is gated)

## Alternatives Considered

| Alternative | Why not chosen |
| --- | --- |
| Node.js + Express backend | Chosen for Python/Flask by the approver. Node.js was recommended but Python was preferred. |
| PostgreSQL data store | SQLite chosen for zero operational overhead. PostgreSQL would require a separate database server. |
| Vue or Svelte frontend | React chosen for largest ecosystem and easiest extensibility. |
| Cloud deployment (AWS/Azure/GCP) | Docker Compose chosen for simplicity. Cloud would require accounts, billing, and more configuration. |
| Microservices architecture | Modular monolith chosen per InCode governance `default-architecture-style`. Microservices are not justified for a single CRUD domain with no team size or scale pressure. |
| Server-side rendering (SSR) | SPA with client-side React chosen for simplicity. SSR would require a server-side rendering framework (Next.js) and add complexity. |

## Non-Functional Requirements

The following targets are carried forward from the requirement document's NFR table. All are marked "Recommended (unconfirmed)" — the user has not confirmed these as binding targets. They serve as default thresholds for QA measurement; the approver should confirm or adjust them at the Design gate.

| Category | Target | Measured how | Source |
| --- | --- | --- | --- |
| Latency | `p95 < 500ms` on all CRUD endpoints | Load test at target throughput | Recommended (unconfirmed) |
| Throughput / scale | 10 concurrent users, 50 goals in the database | Load test with 10 virtual users | Recommended (unconfirmed) |
| Error rate | `< 1%` under target load | Load test response analysis | Derived from latency target |
| Availability | `99.9% monthly` uptime | Health check monitoring | Recommended (unconfirmed) |
| Encryption at rest | SQLite file encrypted at filesystem level | Configuration audit | Recommended (unconfirmed) — see Open Questions |
| Page load | `< 2s` initial load, cold cache on 4G | Lighthouse / Browser DevTools | Recommended (unconfirmed) |
| TLS | HTTPS on all public endpoints | Certificate inspection | Governance-mandated (non-overridable) |

## Testing Strategy

| Test Type | What it covers | How |
| --- | --- | --- |
| Unit tests | Flask route handlers, input validation, database queries | `pytest` in the backend container |
| Unit tests | React components, event handlers, form validation | `jest` + `react-testing-library` in the frontend container |
| Integration tests | Full API flow: create → list → edit → delete | `pytest` with in-memory or test SQLite database |
| E2E tests | Browser interactions: add goal, edit goal, delete goal with confirmation | `playwright` or `cypress` against the running Docker stack |

All E2E and integration tests must:
- Clean up their own test data (teardown hooks) — per `e2e-suite-self-contained-cleanup`
- Tag created records (e.g., prefix titles with `[test-]`) — per `test-created-data-is-tagged`

## Rollout Plan

1. **Schema creation** — The first deployment creates the `goals` table. This is not a migration; it is the initial schema.
2. **Backend deployment** — Flask API server starts, creates tables on startup if they don't exist.
3. **Frontend deployment** — React SPA builds, nginx serves the static files.
4. **Health check** — IRIS verifies `/health` responds `200` before marking the environment deployed.
5. **Production gate** — Human approves the production deployment before it starts.

No data migration is needed (greenfield). No feature flags are needed (full scope in one release).

## Risks & Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| SQLite file corruption | Data loss | Docker volume persists the file. Manual backup is the only safety net — documented in the deployment plan. |
| Concurrent write contention | One user's write blocks another | SQLite supports sequential writes; with ~10 users the contention is negligible. If it becomes a problem, migrate to PostgreSQL (ADR-002 documents the migration path). |
| No authentication means anyone can modify goals | Data integrity if app is exposed to the internet | The app is personal/internal. If public exposure becomes a requirement, authentication must be added — this is a significant change tracked in Future Scope. |
| Single point of failure (one machine) | Full downtime if the machine goes down | Acceptable for personal/internal use. A production deployment on more reliable hardware mitigates this. |
| Title-only model may be insufficient | Users want more goal attributes | The data model can be extended later (add columns). The API contract already uses UUIDs and timestamps, so adding fields is backward-compatible. |

## Open Questions

| # | Question | Impact | Blocked By |
| --- | --- | --- | --- |
| 1 | Confirm or adjust NFR targets (performance, availability, scale) | QA cannot resolve SLOs without confirmed targets | Approver confirmation |
| 2 | Hard delete vs. soft delete (DEC-005) | Determines whether goals are permanently removed or retained with a flag | Approver confirmation |
| 3 | How is "encryption at rest" satisfied for SQLite? | Governance policy mandates encryption at rest; SQLite has no built-in AES-256 (SEE is commercial-only). Options: filesystem-level encryption (LUKS, dm-crypt), or accepting that the personal/internal classification means the file is on a trusted machine. | Architect + approver |
| 4 | What is the production machine's host and port? | IRIS needs the base URL to hand off to the user | Infrastructure team |
| 5 | Is TLS termination handled at the host or in nginx? | Determines where the certificate is installed and managed | Infrastructure team |
