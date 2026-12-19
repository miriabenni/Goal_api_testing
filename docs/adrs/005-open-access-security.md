# ADR-005. Open Access Security Posture

## Status
Superseded by 012-local-pin-authentication.md

## Context

The Goal App CRUD has no authentication — "anyone who opens the app can manage all goals" (user answer #1, confirmed at the Analysis gate). The application is classified as personal/internal data.

The InCode baseline policy's `threat-model-required-for-new-external-boundaries` rule mandates a documented threat model (STRIDE or equivalent) as part of the ADR for any externally-reachable boundary. The Goal App's web interface is an externally-reachable boundary — anyone with network access to the host can reach it.

Additionally, `destructive-action-confirmation-independent-of-model` requires that goal deletion (a destructive, irreversible action) has confirmation established independently of any model output. The UI confirmation dialog plus the HTTP DELETE method satisfy this.

## Decision

The Goal App operates with **open access (no authentication)** on the understanding that:

1. The application is personal/internal — it runs on a machine accessible only to trusted users.
2. No user isolation exists — all goals are shared among everyone who can reach the app.
3. No authorization checks are needed — there is a single, shared data space with no boundaries between users.

Security is addressed through other controls:
- **Transport-layer encryption (TLS):** HTTPS on all public endpoints (governance-mandated, `encryption-in-transit-and-at-rest`). The exact implementation (nginx-level TLS termination vs. host-level) is an open question.
- **Input validation:** All API inputs are validated server-side. Titles are validated for non-empty content and maximum length (256 chars).
- **Parameterized queries:** All database operations use Flask-SQLAlchemy's parameterized queries, never string concatenation.
- **Destructive action confirmation:** Goal deletion requires explicit user confirmation in the browser (a dialog the user must dismiss). The backend uses the DELETE HTTP method, which is treated as a destructive action by HTTP clients and browsers.

No authentication layer, session management, or authorization framework is implemented.

## Threat Model (STRIDE)

| Threat Category | Scenario | Impact | Mitigation |
| --- | --- | --- | --- |
| **Spoofing** | An attacker impersonates another user | Not applicable — no user identity to spoof. All users have equal, full access. | N/A (by design) |
| **Tampering** | An attacker modifies or deletes goals belonging to another user | All goals are shared — any user can modify any goal. This is by design. | The application is personal/internal, trusted users only. |
| **Repudiation** | A user deletes a goal and later denies doing so | No audit trail exists. Hard delete removes the record permanently. | Acceptable for personal/internal use. Audit logging is in Future Scope. |
| **Information Disclosure** | An attacker reads goal titles from the database or API | The API returns all goals. The database file is on the host machine. | TLS encrypts in transit. The host machine is trusted (personal/internal). |
| **Denial of Service** | An attacker floods the API with requests, making the app unresponsive | SQLite has limited write concurrency. A flood could lock the database file. | Acceptable risk for personal/internal use. Rate limiting not implemented. |
| **Elevation of Privilege** | A user gains additional permissions | Not applicable — all users already have full access. There is no privilege hierarchy. | N/A (by design) |

**Overall assessment:** The threat model reveals that the primary risk is the app being exposed to untrusted users (e.g., on a public network). This is mitigated by the personal/internal classification — the app runs on a trusted machine. If public exposure becomes a requirement, authentication must be added (tracked in Future Scope).

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Local username/password authentication | The user explicitly chose no authentication. Adding it changes the core interaction model. |
| OAuth/SAML/SSO integration | Overkill for a personal/internal app with no existing identity provider. Adds significant complexity. |
| API key authentication | Would require distributing keys to users. Adds operational overhead for a trusted environment. |

## Consequences

- **Easier:** No authentication infrastructure, no session management, no password reset flows, no user registration. The application is simpler and faster to build.
- **Harder:** Cannot add multi-user isolation later without a major redesign. The API contract assumes a single shared namespace.
- **Tradeoff accepted:** The user explicitly confirmed no authentication. The personal/internal classification limits the blast radius. If the app needs to be exposed publicly later, authentication becomes a significant feature addition.

## Related

- Requirement(s): SEC-001, SEC-002, SEC-003, SEC-004, BR-002
- Supersedes / Superseded by: None
