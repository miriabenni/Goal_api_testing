# 008. React Web Frontend for User Goals

## Status
Superseded by 010-vanilla-frontend-framework.md

## Context

Run `user-goals-app-20261218` requires a browser-based web application for a small group to manage shared goals (FR-001..FR-005, DEC-003). The UI must support: viewing a goal list, adding a goal, editing goal fields, marking done/not done, deleting with confirmation, and clear empty/loading/error/validation states. The confirmed goal fields are title (required), description/note (optional), due date (optional), done/not-done (optional, default not done).

The human selected the app stack direction: **Python (Flask) + React web screen** (design direction, 2026-12-18). No branding/design system was provided. Accessibility needs are basic (NFR-ACCESS-001, no WCAG level mandated).

## Decision

We will implement the frontend as a React 18 single-page application (`frontend/`) built with Vite.

- The SPA provides goal list, add/edit form, done toggle, and delete-confirmation flows.
- The SPA communicates with the Flask backend via JSON `fetch` calls to `/api/*` (same-origin proxy in deployment; configurable base URL for local dev).
- UI validation mirrors server rules for fast feedback (title required) while server remains authoritative.
- Delete action requires explicit user confirmation before issuing `DELETE /api/goals/{id}`.
- The UI provides visible loading, empty, error, and validation states.
- Basic accessibility: keyboard-operable controls, visible labels, visible focus, readable contrast, and done/error state not conveyed by color alone.
- Production build output is static assets (`dist/`) that can be served by any static web server/reverse proxy.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Server-rendered Flask templates (no SPA) | Simpler single stack, but React SPA was selected for this run and provides clear client-side state for CRUD interactions. |
| Next.js / full-stack React framework | More capability than needed for a small CRUD screen; adds framework/runtime complexity. |
| Vue/Svelte | Viable; not selected because React was chosen for this run. |
| Reuse prior ADR-003 as-is | Prior ADR targets a different run/model. This run needs UI for description/due date/done fields and run-scoped traceability. |

## Consequences

**Easier**
- Clear interactive CRUD experience with component-local state for list/form/loading/error flows.
- Static build output is easy for the team to host in manual deployment.
- Aligns with selected stack and common tooling.

**Harder / tradeoffs accepted**
- Separate Node.js toolchain for frontend build/test.
- Requires CORS/proxy consideration in local dev (same-origin proxy recommended in deployment).
- Accessibility and responsive behavior need deliberate implementation/testing (no design system provided).

## Related
- Requirement(s): FR-001, FR-002, FR-003, FR-004, FR-005, BR-003, BR-004, NFR-UX-001, NFR-PORT-001, NFR-ACCESS-001
- Supersedes / Superseded by: None. Related prior context: `docs/adrs/003-react-frontend.md` (different run, not superseded).