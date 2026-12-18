# Feature Decomposition: User Goals Management

**Format version:** 3
**Requirement:** docs/requirement/user-goals-management.md

## Summary
This decomposition covers the greenfield User Goals Management web application for a small shared group (run `user-goals-app-20261218`). It delivers goal CRUD (create, view/list, edit, delete) with the confirmed Goal fields (title required; description/note, due date, done/not-done optional; done defaults to not done), a Flask JSON API backed by SQLite, and a React + Vite single-page UI following the approved UI inventory/contract. Scope is limited to FR-001..FR-005; no authentication, no external integrations, and no regulated-data handling.

## Source Documents
- Requirement (approved): `docs/requirement/user-goals-management.md` (Final v1.0, 2026-12-18)
- Technical design (approved): `docs/design/user-goals-management.md`
- ADRs (approved): `docs/adrs/006-flask-backend-for-user-goals.md`, `docs/adrs/007-sqlite-persistence-for-user-goals.md`, `docs/adrs/008-react-frontend-for-user-goals.md`, `docs/adrs/009-user-goals-runtime-topology-and-external-boundary.md`
- UI inventory (required authority, generate): `docs/design/ui-inventory.md`
- UI contract (required authority): `docs/design/ui-contract.md`
- UI mockups (reference): `docs/design/mockup/goals-list.html`, `docs/design/mockup/goal-form.html`
- Run state: `.iris/runs/user-goals-app-20261218/RUN-STATE.md`

## Brainstorm Notes
- Greenfield project (no existing app code, no prior OpenSpec specs for this run). Existing `goal-app` docs/ADRs 001-005 in repo belong to a different run/model (title-only) and are not reused; this run uses `user-goals-management` artifacts and ADRs 006-009.
- Confirmed product decisions (from requirement): shared access, no sign-in (SEC-001/SEC-002); standalone, no external integrations; non-regulated personal notes only (SEC-004); web browser UI (DEC-003); manual deployment by team (no IRIS deployment plan). Acceptance: small group can add, edit, and delete goals successfully (NFR-UX-001).
- Confirmed data model (BR-001): Goal = `id` (UUID), `title` required (1..200 chars after trim), `description` optional (max 2000, null/empty -> null), `due_date` optional (ISO `YYYY-MM-DD` or null), `done` boolean default false, `created_at`/`updated_at` UTC ISO-8601. Delete is hard delete after explicit confirmation (BR-004, assumed/recommended).
- UI scope is driven by UI inventory (generate): SCR-1 Shared goals list (`/`, paginated, empty/loading/error/delete-confirm states, CMP-1..CMP-5) and SCR-2 Add/edit goal (`/goals/new`, `/goals/:id/edit`, add/edit/validation/submitting/save-error/not-found states, CMP-6/CMP-7/CMP-3). No screen is left uncovered.
- Cross-check (overlapping specs / existing code): no `openspec/specs/**/spec.md` found and no application code exists. Edge cases are taken from the approved requirement/TDD/ADRs: missing/empty title -> 400 validation error; invalid due_date/boolean/pagination bounds -> 400; missing goal -> 404; delete requires confirmation; done defaults false; duplicate submit prevented by busy state; edit not-found recovery.
- NFR handling: NFR-SEC-001 (HTTPS/TLS deployed access) and NFR-PORT-001 (cross-browser matrix) are recorded as `deferred` with the named requester/approver (Decomposition gate approver) because TLS is a manual deployment-environment concern and cross-browser smoke is a QA/environment activity; both have explicit verification points. All other NFRs are assigned to capabilities with measurable implementation/test obligations.
- No blocking contradictions with earlier increments (no earlier increments exist). Open non-blocking items carried from TDD/requirement (default sort confirmation, browser matrix, WCAG level, backup schedule, public exposure/owner, unknown-field handling) do not block decomposition; defaults/assumptions are recorded.

---

## CAP-1 — Backend Foundation and Goal CRUD API

**Depends on:** none (foundation capability)
**Owning service:** backend
**Satisfies:** FR-001, FR-002, FR-003, FR-004, FR-005, BR-001, BR-002, BR-003, BR-004, BR-005, SEC-001, SEC-002, SEC-004, SEC-006
**Governed by:** ADR-006 (Flask JSON API Backend for User Goals), ADR-007 (SQLite Persistence for User Goals), ADR-009 (User Goals Runtime Topology and External Boundary)
**Domain:** `backend-goal-crud-api`

### Summary
Establishes the Python/Flask backend project scaffold and implements the shared Goal JSON REST API with SQLite persistence, validation, pagination, structured logging, and health check. Covers server-side goal create/list/get/update/delete behavior and tests; does not include the React UI or deployment automation.

### Requirements (ADDED)

- **Requirement: Backend project scaffold and runtime configuration**
  - The backend SHALL provide a runnable Python 3.12+ Flask 3.x service scaffold with environment-based configuration and no hardcoded secrets.
  - Scenario: Service starts with configuration
    - **WHEN** the backend is started with `GOALS_DB_PATH`, `PORT`, `APP_ENV`/`FLASK_ENV`, and `LOG_LEVEL` configured (or defaults applied)
    - **THEN** the service listens on the configured port, uses the configured SQLite path, disables Flask debug outside local development, and emits structured JSON logs for key operations and failure paths

- **Requirement: Health endpoint**
  - The backend SHALL expose a health endpoint for service/readiness checks.
  - Scenario: Health check succeeds
    - **WHEN** a client sends `GET /api/health`
    - **THEN** the service returns `200` with JSON `{"status":"ok"}` when the service is up and can reach the database

- **Requirement: Create goal API**
  - The backend SHALL allow creating a shared goal with validated fields and durable storage.
  - Scenario: Successful goal creation
    - **WHEN** a client sends `POST /api/goals` with JSON containing a non-empty `title` (1..200 chars after trim) and optional `description` (max 2000 chars or null), `due_date` (`YYYY-MM-DD` or null), and `done` (boolean)
    - **THEN** the service stores a new goal with a server-generated UUID, defaults `done` to false when omitted, sets `created_at` and `updated_at` UTC timestamps, and returns `201` with the created Goal JSON

- **Requirement: Title required validation**
  - The backend SHALL reject goal creation or update requests that omit or empty the title.
  - Scenario: Missing or empty title
    - **WHEN** a client sends `POST /api/goals` without a title or with a blank/whitespace-only title, or sends `PATCH /api/goals/{id}` setting `title` to empty
    - **THEN** the service returns `400` with JSON `{"error":"validation_error","details":[...]}` and does not create or modify the goal

- **Requirement: Field validation for goal inputs**
  - The backend SHALL validate goal field types and formats.
  - Scenario: Invalid due date or done value
    - **WHEN** a client sends a create or update request with `due_date` not matching `YYYY-MM-DD` (or null) or `done` not a boolean
    - **THEN** the service returns `400` with JSON `{"error":"validation_error","details":[...]}` and does not persist the invalid value

- **Requirement: List goals API with pagination**
  - The backend SHALL return the shared goal list as a paginated collection.
  - Scenario: List goals with defaults
    - **WHEN** a client sends `GET /api/goals` without pagination params
    - **THEN** the service returns `200` JSON with `items`, `limit` 50, `offset` 0, and `total`, containing stored goals and their fields

- **Requirement: Pagination bounds**
  - The backend SHALL enforce pagination parameter bounds.
  - Scenario: Invalid pagination parameters
    - **WHEN** a client sends `GET /api/goals` with `limit` greater than 100, `limit` less than 1, or `offset` less than 0
    - **THEN** the service returns `400` with JSON `{"error":"validation_error","details":[...]}` 

- **Requirement: Get goal by id**
  - The backend SHALL return a single goal by identifier.
  - Scenario: Goal not found
    - **WHEN** a client sends `GET /api/goals/{id}` for an unknown id
    - **THEN** the service returns `404` with JSON `{"error":"not_found"}`

- **Requirement: Update goal API**
  - The backend SHALL allow updating an existing goal's editable fields.
  - Scenario: Successful partial update
    - **WHEN** a client sends `PATCH /api/goals/{id}` with a valid subset of `title`, `description`, `due_date`, or `done`
    - **THEN** the service persists the changes, updates `updated_at`, and returns `200` with the updated Goal JSON

- **Requirement: Delete goal API**
  - The backend SHALL allow deleting an existing goal permanently.
  - Scenario: Successful delete
    - **WHEN** a client sends `DELETE /api/goals/{id}` for an existing goal
    - **THEN** the service removes the goal row from SQLite and returns `204` with no body

- **Requirement: Shared no-auth access**
  - The backend SHALL not require authentication or user identity for goal CRUD operations.
  - Scenario: Unauthenticated request
    - **WHEN** a client calls any `/api/goals` or `/api/health` endpoint without credentials
    - **THEN** the request is handled according to endpoint rules with no login or authorization check

### Requirement Coverage
- `docs/requirement/user-goals-management.md` FR-001 (create goal, required title, optional description/due_date/done, default not done), FR-002 (display shared list of goals), FR-003 (edit goal fields), FR-004 (delete goal), FR-005 (done/not-done state default/persist/displayed via API) — "Functional Requirements" table.
- BR-001 (Goal fields/constraints), BR-002 (shared access), BR-003 (title required), BR-004 (delete requires explicit confirmation — API supports delete; UI confirmation covered by CAP-3), BR-005 (no edit history).
- SEC-001/SEC-002 (no auth, no per-user isolation), SEC-004 (non-regulated data), SEC-006 (input validation). NFR-RELI-001 (durable persistence), NFR-AVAIL-001 (health/startup), NFR-MAINT-001 (backend automated tests), NFR-PERF-001 (API response timing).
- `docs/design/user-goals-management.md` "API Contract (internal to this app)", "Data Model / API Changes", "Security & Privacy Design", "Observability & Operations", "Testing Strategy".

### Evidence
- Automated backend tests pass covering: create (all fields, title only, default done=false), list pagination/default/bounds/total, get 404, patch update fields and updated_at, delete 204 then 404, missing/empty title 400, invalid due_date 400, invalid done type 400, health 200.
- Manual/API smoke: `POST /api/goals` then `GET /api/goals` shows stored goal; restart service and `GET /api/goals` still returns the goal (durability). `GET /api/health` returns `{"status":"ok"}`.
- Code inspection confirms SQLAlchemy ORM parameterized access (no raw SQL string concatenation), env-based config, structured JSON logging, no debug mode in non-dev config, and no auth middleware.

### Demonstrates Reference Scenarios
Not applicable — backend API capability is not a UI-facing or decision-output-facing surface for a human walkthrough; end-to-end UI demonstration is covered by CAP-3 and CAP-4.

### NFR Assignments
| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-001 | built_and_tested | owner | Goal create/update/delete API responses complete in < 1 s p95 and list in < 2 s p95 under small-group load profile (1-10 concurrent users, <10 KB payload, 50 goals); backend integration/perf smoke test records API timing for CRUD endpoints and fails on gross regression. Browser-observed end-to-end timing is verified by QA. |
| NFR-AVAIL-001 | built_and_tested | owner | Service starts cleanly and serves `GET /api/health` with `200 {"status":"ok"}` within 30 s of start; automated test/smoke checks health endpoint. |
| NFR-RELI-001 | built_and_tested | owner | A goal that receives a successful create/edit response remains stored after service restart/reopen until explicitly deleted; integration test creates a goal, restarts/reinitializes app context against same DB, and confirms goal is returned. |
| NFR-MAINT-001 | built_and_tested | owner | Automated backend tests cover CRUD happy paths and key validation (missing/empty title, invalid date, invalid done, pagination bounds, not found) and pass in local/CI run. |

### Constraints
- Python 3.12+, Flask 3.x, SQLAlchemy/Flask-SQLAlchemy, SQLite 3 per ADR-006/ADR-007.
- No authentication/authorization, no per-user isolation (SEC-001/SEC-002).
- No external integrations, no third-party services.
- No hardcoded secrets; config via env vars only.
- Parameterized ORM queries only; no raw SQL string concatenation.
- No regulated/sensitive data handling; do not log full goal descriptions or secrets.
- Collection endpoint must paginate (limit default 50, max 100).

### Assumptions
- Default list ordering is newest first by `created_at` unless implementation chooses an equally simple documented order; sort confirmation remains open (TDD Open Question 6).
- Unknown JSON fields on POST/PATCH are either rejected or ignored consistently and covered by tests (TDD Open Question 8; recommend reject for clarity).
- SQLite file is on persistent writable storage in deployed environments (deployment hand-off).

### Contracts / Interfaces
- Provides JSON REST API consumed by CAP-2/CAP-3/CAP-4 frontend:
  - `GET /api/health` -> `200 {"status":"ok"}`
  - `GET /api/goals?limit=&offset=` -> `200 {"items":[Goal],"limit":n,"offset":n,"total":n}`
  - `POST /api/goals` (GoalCreate) -> `201 Goal`
  - `GET /api/goals/{id}` -> `200 Goal` | `404`
  - `PATCH /api/goals/{id}` (GoalUpdate partial) -> `200 Goal` | `404`
  - `DELETE /api/goals/{id}` -> `204` | `404`
- Error contract: `400 {"error":"validation_error","details":[...]}`, `404 {"error":"not_found"}`, `500 {"error":"internal_error"}` (no internals).

### API Surface (indicative)
- `GET /api/health`
- `GET /api/goals`
- `POST /api/goals`
- `GET /api/goals/{id}`
- `PATCH /api/goals/{id}`
- `DELETE /api/goals/{id}`

### Data owned
- SQLite `goals` table (id, title, description, due_date, done, created_at, updated_at) at `GOALS_DB_PATH`.

### Events published
None.

### Events consumed
None.

### Implementation Notes
- Use UUID4 string ids generated server-side; timestamps UTC ISO-8601.
- Normalize empty description to null; validate due_date as calendar date `YYYY-MM-DD`.
- Return 400 for invalid pagination bounds and malformed input; do not expose stack traces.
- Keep Flask debug disabled outside local development.
- The repo has a pre-existing modified/untracked docs/design-system state from prior pipeline steps; do not revert unrelated changes.

### Out of scope for this capability
- React UI, routing, token wiring, or browser interactions.
- Authentication, user ownership, roles, or audit history.
- Soft delete/trash/undo.
- External integrations, notifications, imports/exports.
- IRIS deployment automation or TLS/proxy configuration (manual deployment hand-off only).

---

## CAP-2 — Frontend Foundation, App Shell, and Token Wiring

**Depends on:** CAP-1
**Owning service:** frontend
**Satisfies:** BR-002, SEC-001, NFR-ACCESS-001 (baseline)
**Governed by:** ADR-008 (React Web Frontend for User Goals), ADR-009 (User Goals Runtime Topology and External Boundary)
**Domain:** `frontend-app-shell`

### Summary
Scaffolds the React 18 + Vite frontend, wires the approved design tokens, establishes app routing and shared UI primitives/layout used by goal screens, and provides an API client for `/api/*`. Covers cross-cutting UI foundation (no sign-in, shared access, visible focus/labels baseline) but not the goal-specific screen behaviors beyond shell/navigation.

### Requirements (ADDED)

- **Requirement: Frontend scaffold and token wiring**
  - The frontend SHALL provide a runnable React 18 + Vite SPA scaffold with the approved design tokens loaded first.
  - Scenario: Token stylesheet wired at app entry
    - **WHEN** the frontend application is built or started
    - **THEN** `frontend/src/index.css` imports `design-system/user-goals/tokens.css` before component styles and the app root loads that stylesheet so token variables are available globally

- **Requirement: App routing and navigation shell**
  - The frontend SHALL provide browser-history routes for the goal screens with no authentication boundary.
  - Scenario: Routes resolve to screens
    - **WHEN** a user opens `/`, `/goals/new`, or `/goals/:id/edit`
    - **THEN** the SPA renders the appropriate screen within the shared app shell and allows navigation back to `/` via browser back or an in-app back/cancel control

- **Requirement: Shared UI primitives**
  - The frontend SHALL provide shared button and layout primitives consistent with the UI contract for use by goal screens.
  - Scenario: Shared controls expose accessible states
    - **WHEN** primary, secondary, ghost, or danger buttons are rendered
    - **THEN** they are keyboard operable, show visible focus, and expose disabled/busy states as appropriate

- **Requirement: API client foundation**
  - The frontend SHALL provide a small API client for JSON requests to the backend.
  - Scenario: API client calls same-origin backend
    - **WHEN** a screen issues a goal API request in local development or deployed same-origin setup
    - **THEN** the client uses `fetch` against `/api/*` (or configured dev proxy/base URL), sends/receives JSON, and surfaces non-2xx responses as errors for screen-level handling

- **Requirement: No sign-in UI**
  - The frontend SHALL not present sign-in, account, or ownership UI.
  - Scenario: Shared access
    - **WHEN** a user opens the app
    - **THEN** goal screens are available without login and no user identity or per-user isolation is shown

### Requirement Coverage
- `docs/requirement/user-goals-management.md` DEC-003/Batch 1 Q4 (web browser app), BR-002/SEC-001/SEC-002 (shared access, no sign-in), NFR-ACCESS-001 baseline expectations. (NFR-PORT-001 is deferred project-wide per NFR Coverage; QA cross-browser smoke.)
- `docs/design/user-goals-management.md` "Component & Data Flow" (SPA loads, calls `/api/*`), "UI/UX Behavior" (states/accessibility/responsive baseline), "Rollout Plan" Phase 1.
- `docs/design/ui-contract.md` Platform/Tokens/Theme Entry Point/wiring status, Craft Bindings (anti-ai-slop, accessibility-baseline, state-coverage, animation-discipline), Standard Rules.
- `docs/design/ui-inventory.md` Navigation Model and CMP-3 shared controls.

### Evidence
- Running `npm run dev`/`npm run build` succeeds for the frontend scaffold.
- Manual check: opening `/`, `/goals/new`, `/goals/:id/edit` renders expected shell/screen routes; browser back works; no login UI exists.
- Inspection confirms `frontend/src/index.css` imports `../../design-system/user-goals/tokens.css` (or equivalent correct relative path) before component styles and is loaded by the app root.
- Keyboard tab reaches buttons/links with visible focus; disabled/busy button state is visible.

### Demonstrates Reference Scenarios
Not applicable — foundation shell capability; user-visible goal workflows are demonstrated by CAP-3 and CAP-4. (Cites no RS IDs because the requirement provides no concrete RS scenarios.)

### NFR Assignments
| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-ACCESS-001 | built_and_tested | conform | App shell and shared controls provide keyboard operability, visible focus, and visible labels as the baseline for SCR-1/SCR-2; component smoke test verifies focusable controls render. |

### Constraints
- React 18 + Vite per ADR-008; no Next.js or alternate framework.
- Use `fetch` for API calls; same-origin `/api/*` proxy preferred.
- No auth/identity UI or external service integrations.
- Follow ui-contract bindings: anti-ai-slop, accessibility-baseline, state-coverage, animation-discipline, form-validation.
- Use design tokens from `design-system/user-goals/tokens.css`; do not invent a parallel token system.

### Assumptions
- TypeScript or JavaScript is acceptable (TDD allows either); pick one consistently at scaffold time.
- The Vite dev server proxies `/api` to `http://localhost:5000` for local development.

### Contracts / Interfaces
- Consumes CAP-1 JSON API under `/api/*`.
- Provides route/shell primitives used by CAP-3 and CAP-4 (app layout, routing, shared button/form-field primitives, API client helper).

### API Surface (indicative)
None (frontend). Consumes `/api/*` from CAP-1.

### Data owned
None (UI state only).

### Events published
None.

### Events consumed
None.

### Implementation Notes
- The design-system token file already exists at `design-system/user-goals/tokens.css`; wire it, do not duplicate values.
- Respect `prefers-reduced-motion` for any transitions (animation-discipline).
- Keep shell simple: header/content container and route outlet; avoid decorative UI that conflicts with anti-ai-slop.

### Out of scope for this capability
- Goal list data rendering, delete confirmation workflow, and pagination UI behavior (CAP-3).
- Add/edit form fields, validation, save/update flows (CAP-4).
- Auth, user profiles, or settings.

---

## CAP-3 — Goals List Screen

**Depends on:** CAP-2
**Owning service:** frontend
**Satisfies:** FR-002, FR-004, FR-005, BR-002, BR-004, NFR-UX-001
**Governed by:** ADR-006 (Flask JSON API Backend for User Goals), ADR-008 (React Web Frontend for User Goals), ADR-009 (User Goals Runtime Topology and External Boundary)
**Domain:** `frontend-goals-list`

### Summary
Implements SCR-1 Shared goals list (`/`) showing shared goals with done/not-done state, empty/loading/error states, pagination controls, and delete confirmation before removal. Uses CAP-1 list/delete APIs and CAP-2 shell/primitives.

### Requirements (ADDED)

- **Requirement: Shared goals list view**
  - The frontend SHALL display the shared goal list with key goal fields.
  - Scenario: Populated list
    - **WHEN** a user opens `/` and the API returns goals
    - **THEN** the UI shows goal cards/items with title, description when present, due date or "No due date", and a visible done/not-done indicator and badge

- **Requirement: Empty goals state**
  - The frontend SHALL show an understandable empty state when there are no goals.
  - Scenario: No goals exist
    - **WHEN** a user opens `/` and the API returns an empty list
    - **THEN** the UI shows a "No goals yet" message and a clear "Add a goal" action

- **Requirement: Loading and error list states**
  - The frontend SHALL show loading and error states for goal list retrieval.
  - Scenario: List load fails
    - **WHEN** the goals list request fails
    - **THEN** the UI shows an inline error message with a "Try again" action while keeping the page header and Add goal action available

- **Requirement: Paginated goal list controls**
  - The frontend SHALL provide paginated list navigation consistent with the API.
  - Scenario: Next page
    - **WHEN** the total goals exceed the page size and the user selects the next page
    - **THEN** the UI requests the corresponding `limit`/`offset`, updates the list, shows range and total (e.g., "Showing 1-50 of 120 goals"), and stores page state in the URL query (`?page=`)

- **Requirement: Delete goal with confirmation**
  - The frontend SHALL require explicit confirmation before deleting a goal.
  - Scenario: Confirm delete
    - **WHEN** a user chooses Delete for a goal and confirms the action in the confirmation dialog
    - **THEN** the UI calls `DELETE /api/goals/{id}`, removes the goal from the list on success, and closes the dialog

- **Requirement: Cancel delete**
  - The frontend SHALL allow canceling goal deletion without side effects.
  - Scenario: Cancel delete dialog
    - **WHEN** a user opens delete confirmation and chooses Cancel
    - **THEN** no delete API call is made, the dialog closes, and focus returns to the triggering Delete control

- **Requirement: Done state visibility**
  - The frontend SHALL make done/not-done state visible in the list.
  - Scenario: Done goal shown
    - **WHEN** a goal has `done=true`
    - **THEN** the list item shows a done indicator/badge and de-emphasized title treatment consistent with the mockup while remaining readable and not relying on color alone

### Requirement Coverage
- `docs/requirement/user-goals-management.md` FR-002 (display shared list of goals), FR-004 (delete goal), FR-005 (done/not-done visible/persisted; display aspect here), BR-002 (shared goals), BR-004 (delete confirmation), NFR-UX-001 (delete flow usable).
- `docs/design/ui-inventory.md` SCR-1 (route `/`, states, collection controls, data), CMP-1 (App header), CMP-2 (Goal list item card), CMP-3 (buttons), CMP-4 (Delete confirmation dialog), CMP-5 (Empty/loading/error list state); Standard-Rules Additions for load error, pagination model, sort default, "No due date", focus order.
- `docs/design/ui-contract.md` craft bindings: anti-ai-slop, accessibility-baseline, state-coverage, animation-discipline.

### Evidence
- UI/component tests cover populated, empty, loading, and error states; delete opens confirmation, cancel makes no API call, confirm calls DELETE and removes item; pagination controls request correct offset and render range/total.
- Manual check: open `/` with existing goals shows fields; empty DB shows empty state + Add goal; failed API shows retry; deleting a goal requires confirmation and removes it after confirm.

### Demonstrates Reference Scenarios
Not applicable — the requirement contains no concrete RS reference scenarios; `docs/requirement/user-goals-management.md` "Reference Scenarios" is "None found in source". UI surface is covered by SCR-1/CMP references below.

Implements UI inventory: **SCR-1** (Shared goals list, `docs/design/mockup/goals-list.html`) using **CMP-1** (App header), **CMP-2** (Goal list item card), **CMP-3** (Primary/secondary/ghost/danger buttons), **CMP-4** (Delete confirmation dialog), **CMP-5** (Empty/loading/error list state).

### NFR Assignments
| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-UX-001 | built_and_tested | owner | A small-group user can view goals and complete delete successfully from the list without assistance; UI tests cover list rendering, delete confirmation, and remove-on-success flow. |
| NFR-MAINT-001 | built_and_tested | conform | Frontend automated tests cover list happy path and key states (empty/loading/error/delete confirmation). |
| NFR-ACCESS-001 | built_and_tested | owner | SCR-1 controls are keyboard operable with visible focus and labels; delete dialog traps focus and returns focus to trigger on close; status not color-only. Accessibility smoke test covers tab order and dialog focus behavior. |

### Constraints
- No sign-in and no per-user isolation.
- Delete must not occur without explicit confirmation (BR-004).
- Use token variables from `design-system/user-goals/tokens.css`; follow ui-contract craft bindings.
- Pagination must align with CAP-1 API (`limit`/`offset`/`total`); default page size 50, max 100.
- Do not add search/filter (out of scope).

### Assumptions
- Default sort is newest first by created time (TDD Open Question 6 / inventory assumption); sort applies across the whole collection.
- Direct "mark done" toggle on list row is not required; done is visible on list and editable via SCR-2 (inventory gap notes either approach acceptable if PATCH semantics and feedback preserved). This capability implements visibility; CAP-4 implements editing.

### Contracts / Interfaces
- Consumes CAP-1: `GET /api/goals?limit=&offset=`, `DELETE /api/goals/{id}` (and optionally `PATCH /api/goals/{id}` only if a direct toggle is added later; not required).
- Consumes CAP-2: app shell/routing, shared buttons/layout, API client.
- Provides navigation entry points to CAP-4 (`/goals/new`, `/goals/:id/edit`).

### API Surface (indicative)
None (frontend screen).

### Data owned
None (UI state only).

### Events published
None.

### Events consumed
None.

### Implementation Notes
- "No due date" must be shown for null due_date.
- Loading uses skeleton rows preserving layout (per inventory/mockup) and a screen-reader status message.
- Error and empty states are distinct from loading.
- Dialog must name the goal being deleted and keep destructive action explicit.

### Out of scope for this capability
- Add/edit form implementation (CAP-4).
- Search, filters, categories, bulk actions.
- Undo/trash restore.
- Direct inline done-toggle unless explicitly added later with tests and PATCH semantics.

---

## CAP-4 — Add/Edit Goal Screen

**Depends on:** CAP-2
**Owning service:** frontend
**Satisfies:** FR-001, FR-003, FR-005, BR-001, BR-003, NFR-UX-001
**Governed by:** ADR-006 (Flask JSON API Backend for User Goals), ADR-008 (React Web Frontend for User Goals), ADR-009 (User Goals Runtime Topology and External Boundary)
**Domain:** `frontend-goal-form`

### Summary
Implements SCR-2 Add/edit goal (`/goals/new`, `/goals/:id/edit`) for creating and editing goals, including field validation, submitting/busy state, save error handling, edit not-found recovery, and done/not-done editing. Uses CAP-1 create/get/update APIs and CAP-2 shell/primitives.

### Requirements (ADDED)

- **Requirement: Add goal form**
  - The frontend SHALL allow a user to create a goal from the add form.
  - Scenario: Successful create
    - **WHEN** a user enters a valid title and optional description, due date, and done state on `/goals/new` and saves
    - **THEN** the UI calls `POST /api/goals`, shows a submitting/busy state during save, and returns to `/` where the created goal is visible

- **Requirement: Edit goal form**
  - The frontend SHALL allow a user to edit an existing goal's fields.
  - Scenario: Successful edit
    - **WHEN** a user changes one or more goal fields on `/goals/:id/edit` and saves
    - **THEN** the UI calls `PATCH /api/goals/{id}` with the changed values, shows a submitting/busy state during save, and returns to `/` with updated values visible

- **Requirement: Required title validation**
  - The frontend SHALL prevent submitting a goal without a title and show a clear inline error.
  - Scenario: Missing title
    - **WHEN** a user attempts to save with an empty or whitespace-only title
    - **THEN** the UI shows an inline error near the title field ("Enter a title for the goal." or equivalent clear message), marks the field invalid, preserves other entered values, and does not send an invalid create/update request

- **Requirement: Save error handling**
  - The frontend SHALL handle API save failures without losing user input.
  - Scenario: Save fails
    - **WHEN** the create or update API request fails
    - **THEN** the UI shows an inline error near form actions ("Could not save the goal. Try again." or equivalent), preserves entered values, and allows retry

- **Requirement: Edit not-found recovery**
  - The frontend SHALL handle missing goals on the edit route.
  - Scenario: Goal no longer exists
    - **WHEN** a user opens `/goals/:id/edit` for a goal that cannot be loaded because it does not exist
    - **THEN** the UI shows a clear not-found message and a link/control to return to the goals list

- **Requirement: Done state editable**
  - The frontend SHALL allow setting done/not-done when creating or editing a goal.
  - Scenario: Mark done on edit
    - **WHEN** a user sets the done checkbox/toggle on the add or edit form and saves
    - **THEN** the saved goal reflects the selected done state (default not done on new goal when not selected)

- **Requirement: Form accessibility and controls**
  - The frontend SHALL provide labeled, keyboard-operable form controls with logical focus order.
  - Scenario: Keyboard completion
    - **WHEN** a keyboard-only user fills the form
    - **THEN** they can move through title, description, due date, done, and actions in logical order, see visible focus, and submit or cancel without pointer input

### Requirement Coverage
- `docs/requirement/user-goals-management.md` FR-001 (create goal), FR-003 (edit goal), FR-005 (done/not-done settable/persisted, default not done), BR-001 (fields), BR-003 (title required), NFR-UX-001 (add/edit usable).
- `docs/design/ui-inventory.md` SCR-2 (routes `/goals/new`, `/goals/:id/edit`, states: add, edit, validation error, submitting, save error, not found), CMP-6 (Goal form), CMP-7 (Form field), CMP-3 (buttons); Standard-Rules Additions for save error, busy state, not-found, labels/required indication, focus order.
- `docs/design/ui-contract.md` craft bindings: anti-ai-slop, accessibility-baseline, state-coverage, animation-discipline, form-validation.

### Evidence
- UI/component tests cover add happy path, edit prefill/save, missing-title inline error with preserved values, save error with preserved values, not-found state, done default false and toggle persisted via API call payload.
- Manual check: add goal from `/goals/new`; edit goal from `/goals/:id/edit`; submit empty title shows inline error; simulate API failure preserves input; missing id shows not-found with link back.

### Demonstrates Reference Scenarios
Not applicable — the requirement contains no concrete RS reference scenarios; `docs/requirement/user-goals-management.md` "Reference Scenarios" is "None found in source". UI surface is covered by SCR-2/CMP references below.

Implements UI inventory: **SCR-2** (Add/edit goal, `docs/design/mockup/goal-form.html`) using **CMP-6** (Goal form), **CMP-7** (Form field: text, textarea, date, checkbox), **CMP-3** (Primary/secondary/ghost/danger buttons).

### NFR Assignments
| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-UX-001 | built_and_tested | conform | A small-group user can add and edit goals without assistance via SCR-2; UI tests cover create/edit flows and validation feedback. |
| NFR-MAINT-001 | built_and_tested | conform | Frontend automated tests cover form happy paths and key validation (missing title) and save error handling. |
| NFR-ACCESS-001 | built_and_tested | conform | SCR-2 form fields have visible labels, required indication for title, visible focus, keyboard operability, and inline validation errors associated to the field. |

### Constraints
- No sign-in and no per-user isolation.
- Title is required client-side for UX but server remains authoritative (CAP-1).
- Use token variables and ui-contract craft bindings; follow form-validation binding.
- Do not add fields beyond BR-001 (no categories, priority, attachments).

### Assumptions
- Date input uses browser-native `YYYY-MM-DD` date control where available; stored/submitted value is ISO date or null.
- Description is submitted as null when empty (consistent with CAP-1 normalization).

### Contracts / Interfaces
- Consumes CAP-1: `POST /api/goals`, `GET /api/goals/{id}`, `PATCH /api/goals/{id}`.
- Consumes CAP-2: app shell/routing, shared buttons/form primitives, API client.
- Navigates to `/` on cancel/success.

### API Surface (indicative)
None (frontend screen).

### Data owned
None (UI state only).

### Events published
None.

### Events consumed
None.

### Implementation Notes
- Preserve entered values on validation/save errors.
- Disable Save while submitting to prevent duplicate requests; re-enable on failure.
- Edit route loads existing goal before rendering prefilled form; handle 404 as not-found state.
- Keep done default unchecked/false for add form.

### Out of scope for this capability
- Goal list rendering and delete confirmation (CAP-3).
- Auth, audit history, undo.
- Additional goal fields or workflows.

---

## Cross-Cutting Concerns
- **No-auth/shared access:** All capabilities must preserve SEC-001/SEC-002/BR-002. No login, no user ownership, no per-user data isolation.
- **Validation contract:** Title required (1..200 chars trimmed), description max 2000 or null, due_date `YYYY-MM-DD` or null, done boolean default false. Backend is authoritative; frontend mirrors for UX.
- **Error/logging safety:** Structured JSON logs; do not log secrets or full goal descriptions. API errors return safe JSON without stack traces.
- **UI contract/craft:** Use `design-system/user-goals/tokens.css` and `docs/design/ui-contract.md` bindings (anti-ai-slop, accessibility-baseline, state-coverage, animation-discipline, form-validation). SCR/CMP IDs from `docs/design/ui-inventory.md` are the UI authority.
- **Pagination:** `GET /api/goals` is always paginated (default 50, max 100); UI shows range/total and uses URL page state.
- **Delete safety:** Hard delete only after explicit UI confirmation naming the goal (BR-004).
- **Config/secrets:** Env vars only (`GOALS_DB_PATH`, `PORT`, `FLASK_ENV`/`APP_ENV`, `LOG_LEVEL`, `CORS_ORIGINS`); no hardcoded secrets.

## Dependency Order (Suggested Implementation Sequence)

Wave 1 (no prerequisites): CAP-1
Wave 2 (depends on Wave 1): CAP-2
Wave 3 (depends on Wave 2): CAP-3, CAP-4

## NFR Coverage

| NFR | Outcome | Capabilities | Provided by | Approver | Reason |
|---|---|---|---|---|---|
| NFR-PERF-001 | assigned | CAP-1 | — | — | — |
| NFR-AVAIL-001 | assigned | CAP-1 | — | — | — |
| NFR-RELI-001 | assigned | CAP-1 | — | — | — |
| NFR-SEC-001 | deferred | — | — | The person who requested this work (Decomposition gate approver) | HTTPS/TLS is a deployment-environment concern for manual team deployment (TDD "Deployment (manual)", ADR-009); the app serves HTTP behind a reverse proxy/TLS terminator. Verified by deployment TLS configuration check in the deployed environment. |
| NFR-UX-001 | assigned | CAP-3, CAP-4 | — | — | — |
| NFR-MAINT-001 | assigned | CAP-1, CAP-3, CAP-4 | — | — | — |
| NFR-PORT-001 | deferred | — | — | The person who requested this work (Decomposition gate approver) | Cross-browser smoke on current stable Chrome/Edge/Firefox/Safari requires a QA/browser test environment and the specific supported matrix (TDD Open Question 1). Implementation uses standard React/HTML/CSS controls; verified by QA cross-browser smoke. |
| NFR-ACCESS-001 | assigned | CAP-2, CAP-3, CAP-4 | — | — | — |

## Summary Table

| ID | Capability | Depends on | Service | FRs |
|---|---|---|---|---|
| CAP-1 | Backend Foundation and Goal CRUD API | — | backend | FR-001, FR-002, FR-003, FR-004, FR-005 |
| CAP-2 | Frontend Foundation, App Shell, and Token Wiring | CAP-1 | frontend | BR-002, SEC-001 |
| CAP-3 | Goals List Screen | CAP-2 | frontend | FR-002, FR-004, FR-005 |
| CAP-4 | Add/Edit Goal Screen | CAP-2 | frontend | FR-001, FR-003, FR-005 |
