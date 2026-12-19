# Goals App — Technical Design

## Overview

A lightweight browser-based web app for tracking personal goals. The user sets a local PIN or username on first use to isolate their goals on the device, then creates, edits, and deletes title-only goals. All data lives in the browser's localStorage — no server, no cloud, no external dependencies. The app is a single-page application built with vanilla HTML, CSS, and JavaScript, producing static files that can be served from any location.

## Background / Context

This is a greenfield project — no existing codebase, no prior architecture, no data to migrate.

The workspace currently contains ADRs (001–009) and design documents from a previous architectural direction that proposed a Python/Flask backend, React frontend, SQLite database, and Docker Compose deployment. That direction is **completely superseded** by the current requirements baseline, which mandates:

- **No backend** — pure client-side, browser-only
- **No database** — browser localStorage is the sole data store
- **No external auth** — local PIN or username only
- **Static files** — no server, no container, no runtime

All previously drafted ADRs and design documents are superseded by this run.

The clarified requirement document (`docs/requirement/goals-app.md`, v2.0) confirms all functional, security, data, and platform constraints. The user is the sole stakeholder and approver.

Governance constraints from the InCode baseline policy (v4):

- `boundary-decision-requires-adr` — ADR mandatory for new service boundary and persistence choice
- `no-hardcoded-secrets` — PIN/username is user-provided at runtime, never in source code
- `auth-check-required` — client-side auth gate before any goal data access
- `destructive-action-confirmation-independent-of-model` — goal deletion requires user confirmation
- `tests-required-for-behavior-change` — all changes ship with tests

The following governance rules are **not applicable** to this client-only design (no server, no database, no external boundary):
- `parameterized-queries-only` — no SQL or database queries
- `encryption-in-transit-and-at-rest` — no network transmission; localStorage is local
- `collection-endpoints-must-paginate` — no API endpoints; client-side list rendering
- `observability-minimum-for-new-services` — no service to observe
- `threat-model-required-for-new-external-boundaries` — no externally-reachable boundary
- `identity-provider-public-registration-requires-review` — no identity provider

## Goals

- Allow the user to create, view, edit, and delete title-only goals
- Provide local device-level authentication via username or PIN
- Isolate goals per local user on a shared device
- Persist data across browser sessions using localStorage
- Operate fully offline with zero network calls
- Produce static files deployable to any hosting location

## Non-Goals

- Server, backend, or cloud infrastructure of any kind
- Remote authentication or identity providers
- Cross-device synchronization
- Goal metadata (descriptions, dates, categories, tags, progress)
- Reminders, notifications, or scheduling
- Sharing or collaboration features
- File export or import (future scope)
- Data backup or recovery infrastructure
- Mobile application (web app is responsive but desktop-first)

## Proposed Design

### System Architecture

```
┌───────────────────────────────────────────────────┐
│              Browser (Client Only)                 │
│  ┌─────────────┐  ┌──────────────┐               │
│  │  Auth View   │  │ Goals View   │               │
│  │ (login/set)  │  │ (CRUD list)  │               │
│  └──────┬──────┘  └──────┬───────┘               │
│         │                │                        │
│         └───────┬────────┘                        │
│                 ▼                                 │
│         ┌──────────────┐                         │
│         │ App State     │                        │
│         │ (JavaScript)  │                        │
│         └──────┬───────┘                         │
│                ▼                                 │
│         ┌──────────────┐                         │
│         │  localStorage │                        │
│         └──────────────┘                         │
└───────────────────────────────────────────────────┘
```

The entire application runs in the browser. No server, no backend process, no external service. The build produces static HTML, CSS, and JavaScript files that can be served from any static file server, opened directly from disk, or hosted on any static hosting provider.

### Technology Stack

| Layer | Choice | Rationale |
| --- | --- | --- |
| Language | Vanilla JavaScript (ES2020+) | Zero dependencies, no build toolchain, direct static output |
| Markup | Semantic HTML5 | Accessibility, structure, browser-native styling hooks |
| Styling | CSS (no framework) | Minimal, no CSS-in-JS overhead, responsive by media queries |
| Storage | Browser localStorage | Mandated by requirements; sufficient for < 200 title-only goals |
| Build | None (direct source) | Source files are deployable artifacts; optionally a simple lint/format step |

### Application Views

The app has three views, toggled by client-side navigation (no page reload):

1. **Auth View** — Username/PIN entry screen. Shown on first load or when no active session exists.
2. **Goals View** — The main goal list with create, edit, and delete actions. Shown after successful authentication.
3. **Create Goal Form** — Inline form in the goals view for adding a new goal title.

### Data Layer

All data is stored in browser localStorage using a structured key scheme:

| Key Pattern | Content | Purpose |
| --- | --- | --- |
| `goals:<userKey>` | JSON array of goal objects | User-scoped goal list |
| `auth:<userKey>` | SHA-256 hash of PIN (or plain username) | Credential verification |
| `session:active` | Current userKey (or null) | Active session tracking |

`userKey` is the username itself (for username mode) or the SHA-256 hash of the PIN (for PIN mode). This ensures PIN-based accounts are not directly identifiable in the localStorage key listing, while username-based accounts are human-readable.

The `session:active` key stores the currently authenticated userKey. On app load, if this key is set and the user navigates away and returns within the same tab, the session is restored without re-authentication. The session is stored in sessionStorage (not localStorage) so it clears when the tab closes — the user must re-authenticate on each new tab.

### Goal Data Model

```
Goal {
  id: string (UUID v4),
  title: string (1–256 chars),
  createdAt: string (ISO 8601 timestamp)
}
```

Each goal carries a UUID v4 for stable identification across edit operations. The `createdAt` timestamp supports ordering the goal list and is not a user-facing attribute.

### Authentication Flow

**First-time user:**
1. App loads, detects no `session:active` and no prior auth keys
2. Shows Auth View with a toggle: "Use username" or "Use PIN"
3. User enters their chosen identifier and confirms
4. If PIN: hash with Web Crypto SHA-256, store hash as `auth:<hash>`
5. If username: store plain username as `auth:<username>`
6. Create empty `goals:<userKey>` key with `[]`
7. Set session, navigate to Goals View

**Returning user:**
1. App loads, detects no `session:active`
2. Shows Auth View
3. User enters identifier and clicks "Login"
4. If PIN: hash input, compare hash against stored `auth:*` keys
5. If username: compare input against stored `auth:*` keys (case-sensitive)
6. On match: set session, navigate to Goals View
7. On mismatch: show error message

**Session persistence:**
- Active session stored in `sessionStorage` (cleared on tab close)
- User must re-authenticate on each new tab or after tab closure
- Session cleared on explicit logout or when navigating back to Auth View

### Data Isolation

Each user's goals are stored under a unique localStorage key: `goals:<userKey>`. The `userKey` is derived from their authentication choice:
- **Username mode:** `goals:alice` — human-readable key
- **PIN mode:** `goals:5d41402abc4b2a76b9719d911017c592` — SHA-256 hash, not reverse-identifiable

When the app renders the goal list, it reads only `goals:<currentSessionKey>`. A second user authenticating with a different key sees only their own goals. The localStorage API provides same-origin isolation; the app cannot read keys set by other origins, but multiple users share the same origin, so key namespacing is the isolation mechanism.

### Delete Behavior

Goal deletion requires explicit user confirmation. Clicking delete opens a confirmation dialog: "Delete goal '<title>'? This cannot be undone." The goal is removed from the array and re-serialized to localStorage only after the user confirms. This satisfies the `destructive-action-confirmation-independent-of-model` governance policy.

Deletion is **hard delete** — the goal is permanently removed from the stored array. No soft-delete flag or history is maintained.

### XSS Prevention

All goal titles are rendered using DOM text nodes (`textContent` or `document.createTextNode`), never `innerHTML`. Input validation rejects empty titles and truncates to 256 characters. This prevents stored XSS through malicious goal titles (SEC-004).

### Input Validation

| Field | Rule | Error |
| --- | --- | --- |
| Goal title | Non-empty, 1–256 characters | "Title is required" / "Title too long" |
| PIN | 4–12 digits | "PIN must be 4–12 digits" |
| Username | 2–32 alphanumeric characters | "Username must be 2–32 letters or numbers" |

### Responsive Design

The layout uses CSS flexbox and media queries for basic responsiveness:
- **Desktop (≥ 768px):** Two-column layout with goal form on the right
- **Mobile (< 768px):** Single-column stacked layout
- Touch-friendly button sizes (minimum 44px tap target)

## Alternatives Considered

| Alternative | Why not chosen |
| --- | --- |
| React/Vue/Svelte framework | Adds build toolchain, node_modules, and bundle size for a trivially simple app. Vanilla JS produces deployable files directly. |
| IndexedDB | More capable than localStorage but significantly more verbose API. localStorage quota (5–10 MB) is sufficient for < 200 title-only goals (~100 KB). |
| Direct localStorage access everywhere | A wrapper layer centralizes the key scheme, error handling, and serialization — cleaner code and easier to test. |
| Password instead of PIN | PIN is faster to enter on mobile and matches the "lightweight personal app" intent. Username mode is also available. |
| Auto-logout after inactivity | Adds complexity for a personal single-user app. The user controls their own device. |
| Server-hosted version | Explicitly ruled out by requirements. User wants complete data privacy with nothing leaving the device. |

## Data Model / API Changes

No API — the app is purely client-side. The data model is:

```
Goal {
  id: string (UUID v4, generated by crypto.randomUUID()),
  title: string (1–256 chars, user-provided),
  createdAt: string (ISO 8601, set on creation)
}
```

localStorage schema:

```
goals:<userKey> → JSON array of Goal objects
auth:<userKey>  → string (SHA-256 hash of PIN, or plain username)
session:active  → string (current userKey, in sessionStorage)
```

## Non-Functional Requirements

Carried forward from the requirement document's NFR table. All are expressed as measurable targets.

| Category | Target | Measured how | Source |
| --- | --- | --- | --- |
| Page load | `< 1s` after authentication | Browser DevTools Navigation tab, cold load with < 200 goals in localStorage | stated (NFR-PERF-001) |
| CRUD latency | `< 200ms` per operation | Browser DevTools Performance tab, list with < 200 goals | stated (NFR-PERF-002) |
| Data persistence | 100% of goals survive browser close/reopen | Manual test: create goals, close browser, reopen, verify list | stated (NFR-REL-001) |
| Browser compatibility | Works in Chrome, Firefox, Edge (current versions) | Visual inspection and functional test in each browser | stated (NFR-USE-001) |
| Offline operation | Full CRUD functionality with no network | DevTools Network throttled to "offline"; all operations succeed | stated (NFR-USE-002) |
| Input sanitization | No XSS via goal title | Code review: all rendering uses textContent, never innerHTML | stated (SEC-004) |
| No outbound traffic | Zero HTTP/HTTPS requests during normal operation | Network monitor in DevTools shows no requests | stated (SEC-005) |

## Testing Strategy

| Test Type | What it covers | How |
| --- | --- | --- |
| Unit tests | localStorage read/write helpers, key scheme, serialization | Jest with jsdom; mock localStorage |
| Unit tests | Authentication logic: hash comparison, key lookup, session management | Jest with jsdom |
| Unit tests | Data isolation: different userKey reads return different data | Jest with mock localStorage |
| Unit tests | Input validation: title length, PIN format, username format | Jest |
| Unit tests | UUID generation via `crypto.randomUUID()` | Jest (mock crypto for Node environment) |
| E2E tests | All four user journeys: setup, create, edit, delete | Playwright against local dev server |
| E2E tests | Cross-user isolation: two users on same "device" (browser context) | Playwright with shared localStorage via `context.storageState` |
| E2E tests | Data persistence: create goal, close tab, reopen | Playwright with `browserContext` recreation |

All tests clean up their own test data (clear localStorage between tests) per `e2e-suite-self-contained-cleanup`.

## Rollout Plan

1. **Build** — Source files (HTML, CSS, JS) are directly deployable. No build step required; optional lint/format check.
2. **Deploy** — Copy static files to the chosen hosting location (see deployment plan).
3. **Verify** — Open the app URL, complete all four user journeys, confirm data isolation.
4. **No migration** — Greenfield deployment, no existing data to migrate.
5. **No rollback** — Rebuild and re-deploy if needed. localStorage data is unaffected by code changes (key format is stable).

## Risks & Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| User clears browser data, losing all goals | High (data loss) | Document the limitation at setup time; no automated backup possible in local-only model (RISK-001) |
| User forgets PIN, cannot access goals | High (data locked) | Clear warning message at PIN-set time; no recovery mechanism (RISK-002, SEC-006) |
| XSS via malicious goal title | Medium (script execution) | All rendering uses textContent; input validation (RISK-003, SEC-004) |
| localStorage quota exceeded | Low (app stops working) | Graceful error message if quota exceeded; expected volume is well within limits (RISK-004) |
| Browser drops localStorage support | High (app breaks) | Detect support at startup; show fallback message explaining data loss (RISK-005) |

## Open Questions

| # | Question | Impact |
| --- | --- | --- |
| 1 | Brand / visual style — any color scheme, font, or style preferences? | Affects CSS styling; defaults to clean minimal design |
| 2 | Mobile browser support — should the app be fully responsive or desktop-only? | Affects CSS layout complexity; baseline is desktop-first with basic mobile support |
| 3 | PIN recovery — should a warning about no PIN recovery be shown, or is the current understanding sufficient? | Affects UX at PIN setup; recommended to show warning per SEC-006 |
