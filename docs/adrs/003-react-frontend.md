# ADR-003. React Frontend Framework

## Status
Superseded by 010-vanilla-frontend-framework.md

## Context

The Goal App CRUD requires a web-based user interface for goal management. The approver chose React during the Design Direction gate over Vue and Svelte.

The InCode baseline policy's `boundary-decision-requires-adr` rule mandates an ADR for any new service boundary. The frontend is a distinct service boundary — it runs in the browser, is built independently, and is served by a separate nginx container.

The requirement document lists the frontend framework as "Open for architecture decision." Three candidates were considered: React, Vue, and Svelte. All are capable of building the required CRUD interface.

## Decision

Use **React** as the frontend framework for the goal management interface.

- React 18.x or later, using functional components and hooks.
- The application is a single-page application (SPA) with client-side routing (though only one view is needed for the current scope).
- The frontend is built to static files (HTML, CSS, JavaScript) and served by nginx.
- API communication uses `fetch()` to the relative path `/api/goals`, which nginx proxies to the Flask backend.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Vue | Easier to learn than React, cleaner template syntax. Smaller ecosystem than React, fewer reusable components available. |
| Svelte | Compile-time framework, minimal boilerplate, small runtime. Smallest ecosystem, fewest third-party libraries and tutorials. |

## Consequences

- **Easier:** Largest ecosystem — most tutorials, libraries, and community support. Easiest to find help or hire for. Good for a small CRUD app that might evolve.
- **Harder:** More boilerplate and indirection than Svelte or Vue. Larger runtime bundle (~42KB gzipped for React + ReactDOM).
- **Tradeoff accepted:** The approver chose the most mature option. The extra boilerplate is acceptable for a small app, and the ecosystem advantage matters more if the project grows.

## Related

- Requirement(s): FR-001, FR-002, FR-003, FR-004
- Supersedes / Superseded by: None
