# ADR-001. Python Flask Backend Framework

## Status
Superseded by 013-static-file-hosting.md

## Context

The Goal App CRUD requires a backend to serve a REST API for goal management (create, read, update, delete). The approver chose Python + Flask during the Design Direction gate over the recommended Node.js + Express.

The InCode baseline policy's `boundary-decision-requires-adr` rule mandates an ADR for any new service boundary or integration style. This backend is a new service boundary.

The requirement document lists the backend framework as "Open for architecture decision." Three candidates were considered: Node.js + Express, Python + Flask, and Go + standard library.

## Decision

Use **Python 3.x with the Flask web framework** for the backend API server.

- Python 3.12 or later (current LTS-compatible release)
- Flask 3.x for the web framework
- Flask-SQLAlchemy for ORM (parameterized queries, satisfying `parameterized-queries-only`)
- UUID4 for goal identifiers

The Flask server runs on port 5000 inside the Docker container, serving the `/api/goals` REST endpoint. It is not directly exposed to the host — the frontend nginx container proxies requests to it.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Node.js + Express | Would give language consistency with the React frontend (both JavaScript/TypeScript). Recommended by the Architect but not chosen by the approver. |
| Go + standard library | Extremely fast, minimal dependencies. Steeper learning curve and less flexible for rapid iteration on a small CRUD app. |

## Consequences

- **Easier:** Python is accessible to a wider range of developers. Flask-SQLAlchemy provides built-in parameterized queries. The Python ecosystem has mature testing tools (pytest).
- **Harder:** Language split between frontend (JavaScript/React) and backend (Python/Flask). No shared types or validation schemas across the boundary.
- **Tradeoff accepted:** The approver explicitly chose Python over the recommended Node.js, indicating a preference for Python that outweighs the language-split tradeoff.

## Related

- Requirement(s): FR-001, FR-002, FR-003, FR-004
- Supersedes / Superseded by: None
