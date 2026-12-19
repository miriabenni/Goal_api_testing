# 009. User Goals Runtime Topology and External Boundary

## Status
Superseded by 012-local-pin-authentication.md, 013-static-file-hosting.md

## Context

Run `user-goals-app-20261218` introduces a new greenfield web application with a browser-facing UI and a JSON API (externally reachable boundary when deployed). The confirmed product decisions are: shared access with no sign-in (SEC-001/SEC-002), no external integrations, no sensitive/regulated data (SEC-004), small group usage, and manual deployment by the team (IRIS will not deploy). The selected stack is Python Flask backend + React frontend + SQLite file (ADRs 006-008).

Baseline governance requires an ADR for a new service boundary / deployment-topology change (`boundary-decision-requires-adr`) and requires a documented threat model (STRIDE or equivalent) as part of the ADR for a new externally-reachable boundary (`threat-model-required-for-new-external-boundaries`). The identity-provider public-registration rule (`identity-provider-public-registration-requires-review`) is not applicable because no identity provider or signup flow is introduced.

Because deployment mode is **manual**, this ADR documents the application's runtime boundary/topology as a design decision and provides deployment hand-off constraints; it is **not** an IRIS pipeline deployment-topology plan/approval record.

## Decision

We will use a simple two-process runtime topology with one external web/API boundary:

- **Browser (external client)** -> **Frontend static assets** (React build served by a web server/reverse proxy) -> **Backend Flask API** (`/api/*`) -> **SQLite file** on persistent storage.
- The backend and SQLite file are single-owner components (no shared database across service boundaries).
- In deployment, frontend and `/api/*` should be served same-origin behind a reverse proxy/TLS terminator. The backend listens on an internal port (default 5000) and is not exposed directly.
- TLS is required for any non-local deployed access (terminated at proxy/platform; backend may receive HTTP on an internal network).
- No public identity-provider/self-service signup flow exists. No authentication is enforced by product decision; the app is intended for trusted small-group/network exposure.
- Observability minimum: structured JSON logs and `GET /api/health` readiness/health endpoint.
- Collection endpoint `GET /api/goals` is paginated (default 50, max 100).

### STRIDE Threat Model (external boundary)

| Threat | Applies | Risk | Mitigation / design response | Residual risk / owner |
| --- | --- | --- | --- | --- |
| Spoofing | Yes | Anyone who can reach the app can act as a user because there is no authentication (SEC-001). | Explicit product decision: no auth, shared access. Manual hand-off requires trusted small-group/network exposure; do not expose publicly without adding auth. | Residual: anonymous access by network reachability. Owner: Requester/DevOps. |
| Tampering | Yes | Unauthorised/accidental modification or deletion of shared goals; malformed input. | Server-side validation; parameterized ORM queries; delete requires explicit UI confirmation; durable DB on persistent storage; recommend backups. | Residual: any reachable user can intentionally edit/delete shared goals (by design). Owner: Requester. |
| Repudiation | Limited | No user identity means actions cannot be attributed to a person. | Structured logs record operation type/timestamp/request metadata (no sensitive note content by default). No audit trail required by scope. | Residual: no per-user attribution. Owner: Requester (accepted). |
| Information Disclosure | Yes | Goals/notes visible to anyone with network access; data in transit if HTTP used. | TLS required for non-local deployed access; no regulated data (SEC-004); do not log sensitive note content/secrets; warn against public exposure. | Residual: exposure if deployed publicly or on untrusted network. Owner: DevOps/Requester. |
| Denial of Service | Yes | Small unauthenticated app can be spammed or over-requested. | Pagination max limit (100); input size limits; simple rate/size controls may be added by deployer; health endpoint for monitoring. No HA/SLA required. | Residual: no auth/rate-limit by default; acceptable for small trusted group. Owner: DevOps. |
| Elevation of Privilege | Limited | No roles/privileged operations in app; risk is mainly unauthorised network access becoming full access. | No admin endpoints; no IdP; no secrets; least-privilege file permissions for DB path; no debug mode in deployed env. | Residual: full CRUD available to anyone who can reach app (same as spoofing). Owner: Requester/DevOps. |

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Add authentication/IdP | Would reduce spoofing/disclosure risk, but explicitly out of scope and contrary to SEC-001/BR-002. If exposure changes, a new ADR and `identity-provider-public-registration-requires-review`/auth checks apply. |
| IRIS-managed deployment plan (`plan` mode) | Not selected; human chose manual team deployment. No `docs/design/deployment-plan.md` produced. |
| Single process serving API and static files from Flask only | Possible for small deployments; reverse proxy/static-server split is clearer for production static serving and TLS termination, but team may choose either per hand-off. |
| Expose backend directly without proxy/TLS | Rejected for deployed non-local access; fails SEC-003/NFR-SEC-001. |
| Shared DB across services | Not applicable; single backend owns SQLite DB. |

## Consequences

**Easier**
- Simple runtime shape matching small-group scope and manual deployment.
- Clear external boundary and threat model make the no-auth risk explicit.
- Static frontend + JSON API is easy to host behind common reverse proxies.

**Harder / tradeoffs accepted**
- No authentication means network reachability equals full CRUD access (explicitly accepted product decision).
- Manual deployment leaves TLS/backup/exposure controls to the team; hand-off must be followed.
- SQLite file requires persistent storage and careful backup.

## Related
- Requirement(s): FR-001, FR-002, FR-003, FR-004, FR-005, BR-002, BR-004, SEC-001, SEC-002, SEC-003, SEC-004, SEC-005, SEC-006, NFR-AVAIL-001, NFR-RELI-001, NFR-SEC-001, RSK-002, RSK-003
- Supersedes / Superseded by: None. Related prior context: `docs/adrs/004-docker-compose-deployment.md`, `docs/adrs/005-open-access-security.md` (different run, not superseded).