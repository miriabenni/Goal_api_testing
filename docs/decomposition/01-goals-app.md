# Feature Decomposition: Goals App

**Format version:** 3
**Requirement:** docs/requirement/goals-app.md

## Summary

The Goals App is a lightweight browser-based web application for tracking personal goals with complete data privacy — no server, no cloud, no external dependencies. The user sets a local PIN or username on first use to isolate their goals on the device, then creates, edits, and deletes title-only goals stored entirely in the browser's localStorage. The app is a single-page application built with vanilla HTML, CSS, and JavaScript, producing exactly three deployable static files (`index.html`, `styles.css`, `app.js`) that can be served from any location or opened directly from disk.

This decomposition covers the complete application: authentication, goal CRUD operations, client-side navigation, data persistence, input validation, XSS prevention, and the clean monochrome UI specified by the approved design.

## Source Documents

- **Requirements:** `docs/requirement/goals-app.md` (v2.0) — 9 functional requirements, 6 security requirements, 5 NFRs
- **Technical Design:** `docs/design/goals-app.md` — system architecture, data model, localStorage schema, authentication flow, XSS prevention
- **UI Inventory:** `docs/design/ui-inventory.md` — 5 screens (SCR-1 through SCR-5), 7 components (CMP-1 through CMP-7), navigation model
- **UI Contract:** `docs/design/ui-contract.md` — design tokens, craft bindings (anti-ai-slop, accessibility-baseline, state-coverage, animation-discipline, form-validation)
- **Design Tokens:** `design-system/goals-app/tokens.css` — CSS custom properties for the clean monochrome theme
- **Mockups:** `docs/design/mockup/sign-in.html`, `goal-list.html`, `create-goal.html`, `delete-confirmation.html`

## ADRs

| ADR | Decision |
| --- | --- |
| `docs/adrs/010-vanilla-frontend-framework.md` | Vanilla HTML5/CSS3/JS — no framework, no build toolchain |
| `docs/adrs/011-local-storage-data-layer.md` | localStorage with thin wrapper layer (key namespacing, serialization, CRUD helpers) |
| `docs/adrs/012-local-pin-authentication.md` | PIN or username modes, SHA-256 hashing for PIN, sessionStorage for session |
| `docs/adrs/013-static-file-hosting.md` | Manual deployment — user copies static files to chosen hosting |
| `docs/adrs/014-delete-confirmation.md` | Browser `confirm()` dialog for goal deletion |

## Brainstorm Notes

**Core goal:** A personal goal-tracking app where nothing leaves the user's device.

**Key decisions resolved from approved documents:**

- **Frontend:** Vanilla HTML/CSS/JS (ADR-010). No framework, no build step, no dependencies. The three source files (`index.html`, `styles.css`, `app.js`) are directly deployable.
- **Data layer:** Thin localStorage wrapper (ADR-011) centralizing key namespacing (`goals:<userKey>`), JSON serialization, and CRUD helpers. All data access flows through this module.
- **Auth:** Both PIN and username modes (ADR-012). PIN hashed via Web Crypto SHA-256; username stored plain. Session in sessionStorage (cleared on tab close).
- **Delete:** Browser `confirm()` (ADR-014) — satisfies `destructive-action-confirmation-independent-of-model` governance policy.
- **Goal model:** Title only (BR-001), UUID v4 via `crypto.randomUUID()`, `createdAt` timestamp for ordering.
- **XSS:** All rendering via `textContent`, never `innerHTML` (SEC-004).
- **UI:** 5 screens mapped in UI inventory (SCR-1 through SCR-5), 7 components (CMP-1 through CMP-7). Clean monochrome: `#111111` on white, Inter font, 8px radius.
- **Navigation:** Hash-based client-side routing. Entry point `#/auth`; authenticated routes `#/goals`, `#/create`, `#/edit/:id`. Delete confirmation is a modal overlay on `#/goals`, not a route.

**Capability grouping rationale:**

- CAP-1 (App Shell) and CAP-2 (Data Layer) are foundation capabilities with no dependencies — they establish the infrastructure every other capability uses.
- CAP-3 (Authentication) depends on both foundation capabilities — it needs the DOM structure to render the auth screen, and the data layer to persist credentials and manage sessions.
- CAP-4 (Goal List), CAP-5 (Create/Edit), and CAP-6 (Delete) are feature capabilities. They depend on CAP-2 (data layer for CRUD) and CAP-3 (auth gate). CAP-4 depends on CAP-3 first because the goal list is the primary authenticated view. CAP-5 and CAP-6 can be built in parallel after CAP-4.
- Create and edit are combined into one capability (CAP-5) because they share the same form component (CMP-6), the same validation rules (1-256 chars), and the same data contract — the skill recommends grouping list detail and create/edit forms.

```
DEPENDENCY MAP
══════════════════════════════════════════════════════
  CAP-1 App Shell & Navigation     ◀─── no deps (foundation)
  CAP-2 localStorage Data Layer    ◀─── no deps (foundation)
         │              │
         │              ▼
         │      CAP-3 Authentication         ◀─── depends on CAP-1, CAP-2
         │              │
         │     ┌────────┴────────┐
         ▼     ▼                  ▼
  CAP-4 Goal  CAP-5              CAP-6
  List        Create & Edit      Delete
  ◀─── CAP-1, CAP-2, CAP-3  ◀─── CAP-2, CAP-3  ◀─── CAP-2, CAP-3, CAP-4
```

**All 9 functional requirements mapped:** Every FR from the requirement baseline is satisfied by at least one capability.

**All 5 screens covered:** SCR-1 through SCR-5 from the UI inventory are each implemented by a specific capability. No decomposition gaps.

---

## CAP-1 — App Shell and Navigation

**Depends on:** none (foundation capability)
**Satisfies:** none directly (enables all subsequent capabilities)
**Governed by:** `docs/adrs/010-vanilla-frontend-framework.md`, `docs/adrs/013-static-file-hosting.md`
**Domain:** `app-shell`

### Summary

Creates the application's HTML structure, CSS with design token import, and client-side hash-based navigation system. This foundation capability establishes the DOM layout that authenticated screens render into, wires the design token system, and provides the routing logic that toggles views without page reloads.

### Requirements (ADDED)

- **Requirement: Static file output**
  - The build SHALL produce exactly three deployable static files: `index.html`, `styles.css`, `app.js`.
  - Scenario: Build output
    - **WHEN** the project is built
    - **THEN** the output consists of `index.html`, `styles.css`, and `app.js` with no other deployable artifacts

- **Requirement: Design token integration**
  - `styles.css` SHALL import `design-system/goals-app/tokens.css` as its first rule.
  - Scenario: Token import
    - **WHEN** `styles.css` is loaded in the browser
    - **THEN** all CSS custom properties from `design-system/goals-app/tokens.css` are available (e.g., `var(--fg)` resolves to `#111111`)

- **Requirement: Hash-based navigation**
  - The app SHALL navigate between views by changing the URL hash fragment without triggering a page reload.
  - Scenario: Route change
    - **WHEN** the user or app navigates from `#/auth` to `#/goals`
    - **THEN** the DOM updates to show the goals view without a page reload
  - Scenario: Entry point
    - **WHEN** the app loads and the URL has no recognized hash fragment
    - **THEN** navigation defaults to `#/auth`

- **Requirement: View container**
  - The app SHALL provide a DOM container element (e.g., `<main>`) where view-specific content is rendered.
  - Scenario: View mounting
    - **WHEN** navigation resolves to a recognized route
    - **THEN** the corresponding view's DOM elements are rendered inside the container element

- **Requirement: Browser compatibility**
  - The app SHALL function correctly in Chrome, Firefox, and Edge current versions.
  - Scenario: Chrome
    - **WHEN** the app is opened in Chrome current version
    - **THEN** all navigation and rendering functions without errors
  - Scenario: Firefox
    - **WHEN** the app is opened in Firefox current version
    - **THEN** all navigation and rendering functions without errors
  - Scenario: Edge
    - **WHEN** the app is opened in Edge current version
    - **THEN** all navigation and rendering functions without errors

### Requirement Coverage

- TDD: "The app is a single-page application built with vanilla HTML, CSS, and JavaScript" (Overview)
- TDD: "The build produces static HTML, CSS, and JavaScript files" (System Architecture)
- UI Contract: "Theme Entry Point: src/style.css" and "Tokens: design-system/goals-app/tokens.css"
- UI Inventory: Navigation model — hash-based routes `#/auth`, `#/goals`, `#/create`, `#/edit/:id`

### Evidence

- `index.html` exists with `<main>` container element and `<link rel="stylesheet" href="styles.css">`
- `styles.css` first line is `@import url('design-system/goals-app/tokens.css');`
- Navigating between routes updates the DOM without page reload (verified in browser DevTools Network tab — no additional requests)
- CSS custom properties resolve to expected values (verified in DevTools Computed tab)
- App functions in Chrome, Firefox, and Edge

### Demonstrates Reference Scenarios

Not applicable — this capability provides infrastructure (shell and navigation) that enables other capabilities but does not produce observable user-facing behavior on its own.

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-001 | built_and_tested | owner | Page load after auth < 1s measured via browser DevTools Navigation tab, cold load with < 200 goals in localStorage |
| NFR-USE-001 | built_and_tested | owner | Visual inspection and functional test in Chrome, Firefox, Edge current versions |
| NFR-USE-002 | design_only | owner | Met by architecture: no HTTP requests, all data local (verified by DevTools Network tab) |

### Constraints

- No framework, no build toolchain, no package manager (ADR-010)
- Source files are production artifacts — no transpilation or bundling
- No external HTTP/HTTPS requests during normal operation (SEC-005)

### Assumptions

- Target browsers support CSS custom properties (all current versions do)
- Target browsers support ES2020+ features used by later capabilities (`crypto.randomUUID`, `crypto.subtle.digest`)

### Contracts / Interfaces

- **Route table:** `#/auth` (public), `#/goals`, `#/create`, `#/edit/:id` (authenticated), delete confirmation (modal overlay, no route)
- **View container:** `<main id="app">` element where views are rendered
- **Router API:** `navigate(route)`, `getCurrentRoute()`, `onRouteChange(handler)` — consumed by CAP-3 through CAP-6

### Implementation Notes

- Listen to `window.addEventListener('hashchange', ...)` for route changes
- Handle initial load by reading `window.location.hash` and dispatching to the entry route
- Provide an `authGate()` wrapper that redirects to `#/auth` when session is inactive — used by all authenticated routes

### Out of scope for this capability

- View-specific content (auth screen, goal list, forms) — owned by their respective capabilities
- Authentication logic — owned by CAP-3
- Goal data management — owned by CAP-2
- Design styling of individual screens — owned by their respective capabilities
- Build tooling or CI/CD — not required (ADR-010, ADR-013)

---

## CAP-2 — localStorage Data Layer

**Depends on:** none (foundation capability)
**Satisfies:** FR-003, FR-008, FR-009
**Governed by:** `docs/adrs/011-local-storage-data-layer.md`
**Domain:** `data-layer`

### Summary

Implements the thin localStorage wrapper module that centralizes key namespacing, JSON serialization, error handling, and CRUD operations for goal data. All other code accesses localStorage exclusively through this module, ensuring consistent key construction, type safety, and data isolation across users.

### Requirements (ADDED)

- **Requirement: localStorage wrapper**
  - All localStorage access SHALL go through the wrapper module; direct access to the raw `localStorage` API SHALL NOT be used elsewhere in the application.
  - Scenario: Wrapper usage
    - **WHEN** any component needs to read or write goal data
    - **THEN** it calls a wrapper function (e.g., `getGoals(userKey)`) rather than accessing `localStorage` directly

- **Requirement: Key namespacing**
  - Goal data SHALL be stored under the key `goals:<userKey>` where `userKey` is derived from the authenticated user's identifier.
  - Scenario: PIN mode key
    - **WHEN** a user authenticates with PIN "1234"
    - **THEN** their goals are stored under key `goals:<sha256("1234")>`
  - Scenario: Username mode key
    - **WHEN** a user authenticates with username "alice"
    - **THEN** their goals are stored under key `goals:alice`

- **Requirement: Goal CRUD — read**
  - The wrapper SHALL provide a `getGoals(userKey)` function that returns the array of Goal objects for the given user.
  - Scenario: Read existing goals
    - **WHEN** `getGoals(userKey)` is called and `goals:<userKey>` exists in localStorage
    - **THEN** the parsed array of Goal objects is returned
  - Scenario: Read non-existent user
    - **WHEN** `getGoals(userKey)` is called and `goals:<userKey>` does not exist in localStorage
    - **THEN** an empty array `[]` is returned

- **Requirement: Goal CRUD — create**
  - The wrapper SHALL provide a `saveGoal(userKey, goal)` function that appends a Goal object to the user's array and persists it.
  - Scenario: Save new goal
    - **WHEN** `saveGoal(userKey, {id: "...", title: "Learn guitar", createdAt: "2026-12-19T00:00:00Z"})` is called
    - **THEN** the goal object is appended to the array stored at `goals:<userKey>` and the updated array is serialized back to localStorage

- **Requirement: Goal CRUD — update**
  - The wrapper SHALL provide an `updateGoal(userKey, goalId, newTitle)` function that finds and updates a Goal by its ID.
  - Scenario: Update existing goal
    - **WHEN** `updateGoal(userKey, goalId, "Learn bass")` is called and a goal with matching `id` exists
    - **THEN** the goal's `title` is updated and the array is persisted to localStorage
  - Scenario: Update non-existent goal
    - **WHEN** `updateGoal(userKey, goalId, "New title")` is called and no goal with matching `id` exists
    - **THEN** the operation is a no-op (the array is unchanged)

- **Requirement: Goal CRUD — delete**
  - The wrapper SHALL provide a `deleteGoal(userKey, goalId)` function that removes a Goal from the array by its ID.
  - Scenario: Delete existing goal
    - **WHEN** `deleteGoal(userKey, goalId)` is called and a goal with matching `id` exists
    - **THEN** the goal is removed from the array and the updated array is persisted to localStorage
  - Scenario: Delete non-existent goal
    - **WHEN** `deleteGoal(userKey, goalId)` is called and no goal with matching `id` exists
    - **THEN** the operation is a no-op (the array is unchanged)

- **Requirement: Data persistence**
  - Goal data SHALL persist in localStorage across browser sessions (close and re-open).
  - Scenario: Persistence across browser restart
    - **WHEN** a user creates goals, closes the browser, and reopens the app
    - **THEN** the goals created in the previous session are visible in the goal list

- **Requirement: Per-user data isolation**
  - Goals SHALL be isolated per local user; a user with one `userKey` SHALL NOT see goals stored under a different `userKey`.
  - Scenario: Two users on same device
    - **WHEN** user "alice" has goals stored under `goals:alice` and user "bob" has goals stored under `goals:bob`
    - **THEN** `getGoals("alice")` returns only alice's goals and `getGoals("bob")` returns only bob's goals

- **Requirement: Error handling**
  - The wrapper SHALL handle localStorage errors gracefully (quota exceeded, localStorage unavailable).
  - Scenario: Quota exceeded
    - **WHEN** `saveGoal` is called and the write would exceed localStorage quota
    - **THEN** the error is caught and a descriptive error is returned (e.g., `{error: "localStorage quota exceeded"}`) rather than throwing

### Requirement Coverage

- FR-003: "The app shall store all goal data in the browser's local storage" — all CRUD operations use localStorage through the wrapper
- FR-008: "Goals shall be isolated per local user on the same device" — key namespacing ensures isolation
- FR-009: "Goal data shall persist across browser sessions" — localStorage persists by design

### Evidence

- Wrapper module functions are called (verified by stepping through code in DevTools)
- `localStorage` keys follow the documented schema: `goals:<userKey>` (verified in DevTools Application tab)
- Goals created in one session are visible after browser restart
- Two users with different userKeys see separate goal lists
- No raw `localStorage` access exists outside the wrapper module (code search)

### Demonstrates Reference Scenarios

- **RS-002** — Returning user opens app, enters PIN "1234": app shows list containing "Learn guitar" (persistence, FR-009)
- **RS-005** — Second user enters PIN "5678": sees empty list, cannot see goals created under "1234" (isolation, FR-008)

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-002 | built_and_tested | owner | CRUD operation latency < 200ms measured via browser DevTools Performance tab, list with < 200 goals |
| NFR-REL-001 | built_and_tested | owner | 100% of goals survive browser close/reopen, verified by manual test: create goals, close browser, reopen, verify list |

### Constraints

- No IndexedDB (ADR-011 explicitly rejects it; localStorage quota sufficient for < 200 title-only goals)
- No third-party storage libraries (ADR-010: vanilla only)
- Wrapper is synchronous (localStorage is synchronous; no async benefit)
- Wrapper module size target: ~150 lines (ADR-011)

### Assumptions

- localStorage quota (5-10 MB) is sufficient for expected goal volume (~100 KB for 200 title-only goals)
- Target browsers support localStorage (all current versions do)

### Contracts / Interfaces

- **API:** `getGoals(userKey)`, `saveGoal(userKey, goal)`, `updateGoal(userKey, goalId, newTitle)`, `deleteGoal(userKey, goalId)`
- **Data model:** `{id: string, title: string, createdAt: string}` — Goal object shape
- **Key patterns:** `goals:<userKey>` (goals), `auth:<userKey>` (credentials) — consumed by CAP-3
- **Error format:** `{error: string}` object returned on failure rather than throwing

### Implementation Notes

- Use `JSON.parse` and `JSON.stringify` for serialization
- Initialize `goals:<userKey>` with `[]` on account creation (called by CAP-3)
- Handle `SecurityError` and `QuotaExceededError` from localStorage operations

### Out of scope for this capability

- Auth credential storage and retrieval — owned by CAP-3 (the `auth:` key pattern is defined here but written/read by CAP-3)
- Goal title input validation — owned by CAP-5 (the wrapper does not validate input; it stores whatever it receives)
- Goal rendering in the UI — owned by CAP-4, CAP-5, CAP-6
- Session management — owned by CAP-3

---

## CAP-3 — Authentication

**Depends on:** CAP-1, CAP-2
**Satisfies:** FR-001, FR-002, FR-008
**Governed by:** `docs/adrs/012-local-pin-authentication.md`
**Domain:** `authentication`

### Summary

Implements local device-level authentication supporting both PIN and username modes. On first use, the user chooses a mode and sets their identifier. PINs are hashed via SHA-256 before storage. Sessions are managed via sessionStorage (cleared on tab close). The Sign-in/Setup screen (SCR-1) provides the user interface for authentication.

### Requirements (ADDED)

- **Requirement: First-time account setup**
  - The app SHALL detect when no local account exists and prompt the user to set a username or PIN.
  - Scenario: First-time detection
    - **WHEN** the app loads and no `auth:` keys exist in localStorage
    - **THEN** the auth screen displays in setup mode with a toggle to choose between username and PIN
  - Scenario: Setup with PIN
    - **WHEN** a first-time user selects PIN mode, enters a valid 4-12 digit PIN, and confirms
    - **THEN** the PIN is hashed via SHA-256, the hash is stored as `auth:<hash>`, an empty goals array is created at `goals:<hash>`, and the user is navigated to `#/goals`
  - Scenario: Setup with username
    - **WHEN** a first-time user selects username mode, enters a valid 2-32 alphanumeric username, and confirms
    - **THEN** the username is stored as `auth:<username>`, an empty goals array is created at `goals:<username>`, and the user is navigated to `#/goals`

- **Requirement: PIN hashing**
  - PIN values SHALL be hashed using SHA-256 (Web Crypto API) before being stored in localStorage.
  - Scenario: PIN hash stored
    - **WHEN** user sets PIN "1234"
    - **THEN** localStorage stores `auth:<sha256("1234")>` — the hash, not the plain PIN value

- **Requirement: Login for returning users**
  - The app SHALL require authentication before showing any goal data.
  - Scenario: Login with matching PIN
    - **WHEN** a returning user enters PIN "1234" and the app finds `auth:<sha256("1234")>` in localStorage
    - **THEN** the session is set and the user is navigated to `#/goals`
  - Scenario: Login with matching username
    - **WHEN** a returning user enters username "alice" and the app finds `auth:alice` in localStorage
    - **THEN** the session is set and the user is navigated to `#/goals`
  - Scenario: Login with wrong credentials
    - **WHEN** a user enters credentials that do not match any stored `auth:` key
    - **THEN** an inline error message is displayed below the input field and the user remains on the auth screen

- **Requirement: PIN input validation**
  - A PIN SHALL consist of 4-12 digits.
  - Scenario: PIN too short
    - **WHEN** a user enters a PIN with fewer than 4 digits and submits
    - **THEN** an inline error message is displayed: "PIN must be 4-12 digits"
  - Scenario: PIN with non-digit characters
    - **WHEN** a user enters a PIN containing non-digit characters and submits
    - **THEN** an inline error message is displayed: "PIN must be 4-12 digits"

- **Requirement: Username input validation**
  - A username SHALL consist of 2-32 alphanumeric characters.
  - Scenario: Username too short
    - **WHEN** a user enters a username with fewer than 2 characters and submits
    - **THEN** an inline error message is displayed: "Username must be 2-32 letters or numbers"
  - Scenario: Username with special characters
    - **WHEN** a user enters a username containing non-alphanumeric characters and submits
    - **THEN** an inline error message is displayed: "Username must be 2-32 letters or numbers"

- **Requirement: Session management**
  - The active session SHALL be stored in sessionStorage and cleared when the tab closes.
  - Scenario: Session persists within tab
    - **WHEN** a user authenticates and navigates between views within the same tab
    - **THEN** the session remains active and the user is not asked to re-authenticate
  - Scenario: Session cleared on tab close
    - **WHEN** a user closes the tab and opens a new tab to the app
    - **THEN** the auth screen is shown and the user must re-authenticate

- **Requirement: Auth boundary**
  - All authenticated routes SHALL redirect to `#/auth` when no active session exists.
  - Scenario: Unauthenticated access to goals
    - **WHEN** a user navigates to `#/goals` with no active session
    - **THEN** the app redirects to `#/auth`

- **Requirement: Logout**
  - The app SHALL provide a logout affordance that clears the session.
  - Scenario: User clicks logout
    - **WHEN** the user clicks the logout button in the app header
    - **THEN** the session is cleared and the user is navigated to `#/auth`

- **Requirement: No PIN recovery warning**
  - The app SHALL display a warning that no PIN recovery is available when the user sets a PIN.
  - Scenario: PIN recovery warning
    - **WHEN** a user is in PIN setup mode
    - **THEN** a warning message is displayed: "No recovery is available if you forget your PIN. Your goals will be permanently locked."

### Requirement Coverage

- FR-001: "The app shall allow a user to set a local username or PIN on first use"
- FR-002: "The app shall require authentication on every app open"
- FR-008: "Goals shall be isolated per local user on the same device" (auth provides userKey that enables isolation)

### Evidence

- `localStorage` contains `auth:<userKey>` entries for each registered account (verified in DevTools Application tab)
- PIN-mode accounts store a hash, not the plain PIN value (verified by inspecting localStorage key)
- After closing and reopening the tab, the user is prompted to authenticate again
- Two users with different credentials see separate goal lists
- Invalid credentials produce inline error messages below the input field

### Demonstrates Reference Scenarios

- **SCR-1** (Sign-in / Setup) — implements the auth screen with CMP-2 (Username/PIN Toggle) and CMP-3 (Auth Input Form)
- **RS-001** — First-time user opens app, sets PIN "1234", creates goal "Learn guitar" (setup portion: sets PIN, proceeds to goal list)
- **RS-005** — Second user enters PIN "5678": sees empty list; cannot see goals created under "1234" (auth and isolation)

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-002 | built_and_tested | conform | Auth login response time contributes to overall < 200ms CRUD latency target |
| NFR-SEC-001 | built_and_tested | owner | Local authentication prevents unauthorized access: QA test that second user cannot see first user's goals |
| NFR-SEC-002 | built_and_tested | owner | Stored PINs are not recoverable in plain text: code review confirms PIN is hashed via SHA-256 before storage |
| NFR-SEC-004 | built_and_tested | conform | Input sanitization on auth input fields: all rendering uses textContent, never innerHTML |
| NFR-SEC-005 | built_and_tested | owner | No PII sent to external service: network monitor confirms zero outbound HTTP/HTTPS requests from the auth module |
| NFR-SEC-006 | built_and_tested | owner | No password recovery: UI displays clear warning message at PIN set time |

### Constraints

- PIN: 4-12 digits, validated at entry (TDD input validation table)
- Username: 2-32 alphanumeric characters, validated at entry (TDD input validation table)
- PIN must be hashed with Web Crypto API SHA-256 (ADR-012)
- Session stored in sessionStorage (not localStorage) — clears on tab close
- No password recovery mechanism (BR-002)

### Assumptions

- `crypto.subtle` is available (available in HTTPS contexts and on localhost; `file://` may restrict it — fallback or warning needed)

### Contracts / Interfaces

- **Session API:** `getSession()`, `setSession(userKey)`, `clearSession()` — consumed by all authenticated routes
- **Auth check:** `isAuthenticated()` — returns boolean, consumed by auth gate
- **UserKey resolution:** `resolveUserKey(input, mode)` — returns the userKey for a given credential input
- **Account detection:** `hasAccounts()` — returns boolean indicating whether any `auth:` keys exist in localStorage

### Implementation Notes

- SHA-256 via `crypto.subtle.digest('SHA-256', encoder.encode(pin))` — convert ArrayBuffer to hex string
- On `file://` protocol, `crypto.subtle` may be unavailable; detect and show a warning recommending local server usage
- The `session:active` key in sessionStorage stores the current userKey as a plain string
- Account detection for first-time setup: iterate localStorage keys matching `auth:*` pattern

### Out of scope for this capability

- Goal CRUD operations — owned by CAP-2
- Goal list rendering — owned by CAP-4
- Goal form rendering — owned by CAP-5
- App shell and navigation — owned by CAP-1
- Session persistence across tabs (one tab per session only)

---

## CAP-4 — Goal List View

**Depends on:** CAP-1, CAP-2, CAP-3
**Satisfies:** FR-005
**Governed by:** `docs/adrs/010-vanilla-frontend-framework.md`
**Domain:** `goal-list`

### Summary

Implements the goal list view (SCR-2) that displays all goals for the authenticated user in creation order. Includes the app header (CMP-1), goal cards with edit and delete buttons (CMP-4), and the "Add Goal" button (CMP-5). Handles empty state, loading state, and error state per the state-coverage craft binding.

### Requirements (ADDED)

- **Requirement: Goal list rendering**
  - The app SHALL display a list of all goals for the current authenticated user, ordered by creation date.
  - Scenario: List with goals
    - **WHEN** the authenticated user has goals in localStorage and navigates to `#/goals`
    - **THEN** each goal is rendered as a card showing its title, with edit and delete buttons
  - Scenario: Goals ordered by creation date
    - **WHEN** goals were created at different times
    - **THEN** goals are displayed in ascending order of `createdAt` timestamp

- **Requirement: Goal card component**
  - Each goal card SHALL display the goal title rendered as a text node (not innerHTML) and include edit and delete action buttons.
  - Scenario: Title rendered safely
    - **WHEN** a goal with title `<script>alert('xss')</script>` is rendered
    - **THEN** the text content is displayed literally (the script tags are not executed)
  - Scenario: Touch target size
    - **WHEN** inspecting edit and delete buttons in DevTools
    - **THEN** each button has a minimum 44px tap target

- **Requirement: Add Goal button**
  - The goal list SHALL display an "Add Goal" button that navigates to `#/create`.
  - Scenario: Add Goal button
    - **WHEN** the user is on `#/goals` with an active session
    - **THEN** a prominently styled "Add Goal" button is visible and clicking it navigates to `#/create`

- **Requirement: Empty state**
  - When the authenticated user has no goals, the app SHALL display a helpful message with a link to create the first goal.
  - Scenario: Empty list
    - **WHEN** the authenticated user has zero goals and navigates to `#/goals`
    - **THEN** a "No goals yet" message is displayed with a clickable link that navigates to `#/create`

- **Requirement: Error state**
  - When the goal list cannot be loaded (e.g., localStorage error), the app SHALL display an error message with a retry option.
  - Scenario: Load error
    - **WHEN** `getGoals(userKey)` returns an error (e.g., quota exceeded, corrupted data)
    - **THEN** a "Could not load goals" message is displayed with a "Retry" button that re-attempts the load

- **Requirement: App header**
  - Authenticated views SHALL display an app header (CMP-1) with the app title and a logout button.
  - Scenario: Header visible
    - **WHEN** the user is authenticated and viewing `#/goals`
    - **THEN** the header displays "Goals" and a logout button is visible

### Requirement Coverage

- FR-005: "The app shall display a list of all goals for the current authenticated user"
- UI Inventory SCR-2: Goal list with CMP-1, CMP-4, CMP-5; states: default, empty, loading, error
- UI Inventory Standard-Rules: Empty state treatment, loading skeleton state, error state with retry, logout affordance

### Evidence

- Goal cards render titles using `textContent` (verified in DOM inspector)
- List shows goals in creation order
- Empty state message is visible when no goals exist
- Error state with retry button is visible when data load fails
- Edit and delete buttons have >= 44px tap targets
- App header with logout button is visible

### Demonstrates Reference Scenarios

- **SCR-2** (Goal list) — implements the goal list screen with CMP-1 (App Header), CMP-4 (Goal Card), CMP-5 (Add Goal Button)
- **RS-001** — First-time user creates goal "Learn guitar": list shows one goal "Learn guitar"
- **RS-002** — Returning user sees "Learn guitar" in the list
- **RS-005** — Second user sees empty list (empty state treatment)

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-001 | built_and_tested | conform | Goal list rendering contributes to page load < 1s target after authentication |
| NFR-PERF-002 | built_and_tested | conform | Goal list rendering (read) latency < 200ms for < 200 goals |
| NFR-SEC-003 | built_and_tested | owner | Goal data in localStorage is scoped to current user's key namespace: verified that the list only reads `goals:<currentSessionKey>` |
| NFR-SEC-004 | built_and_tested | conform | Input sanitization on goal titles: all rendering uses textContent, never innerHTML |

### Constraints

- No framework — vanilla DOM manipulation (ADR-010)
- All rendering via textContent (never innerHTML) — XSS prevention (SEC-004)
- Touch targets >= 44px (TDD responsive design)

### Assumptions

- Expected goal volume < 200 (no pagination or virtual scrolling needed)
- `createdAt` timestamps are present on all goals (set by CAP-5)

### Contracts / Interfaces

- **Consumes:** `getGoals(userKey)` from CAP-2
- **Consumes:** `navigate(route)` from CAP-1
- **Consumes:** `isAuthenticated()`, `getSession()` from CAP-3
- **Provides:** DOM rendering of goal cards; edit button navigates to `#/edit/:id`; delete button triggers CAP-6

### Implementation Notes

- Render goal cards by iterating the array returned from `getGoals()` and creating DOM elements
- Sort by `createdAt` before rendering
- Use `document.createElement` and `textContent` for safe rendering
- Handle the error return format from CAP-2 (`{error: string}`)

### Out of scope for this capability

- Creating new goals — owned by CAP-5
- Editing existing goals — owned by CAP-5
- Deleting goals — owned by CAP-6
- Authentication logic — owned by CAP-3
- localStorage data operations — owned by CAP-2

---

## CAP-5 — Create and Edit Goals

**Depends on:** CAP-2, CAP-3
**Satisfies:** FR-004, FR-006
**Governed by:** `docs/adrs/010-vanilla-frontend-framework.md`
**Domain:** `goal-form`

### Summary

Implements the goal title form (CMP-6) used for both creating new goals (SCR-3, route `#/create`) and editing existing goals (SCR-4, route `#/edit/:id`). Includes title validation (1-256 characters), input sanitization, and persistence via the localStorage data layer. The same form component serves both modes, differentiated by whether a goal ID is present in the route.

### Requirements (ADDED)

- **Requirement: Create new goal**
  - The app SHALL allow a user to create a new goal by entering a title on the create form.
  - Scenario: Create with valid title
    - **WHEN** the user navigates to `#/create`, enters "Learn guitar" in the title input, and clicks Submit
    - **THEN** a new Goal object with UUID v4 ID, title "Learn guitar", and current timestamp is created and persisted to `goals:<userKey>` in localStorage, and the user is navigated to `#/goals`
  - Scenario: UUID generation
    - **WHEN** a new goal is created
    - **THEN** its `id` is a valid UUID v4 generated by `crypto.randomUUID()`

- **Requirement: Edit existing goal**
  - The app SHALL allow a user to edit the title of an existing goal by navigating to `#/edit/:id`.
  - Scenario: Edit with valid title
    - **WHEN** the user clicks edit on a goal, changes the title from "Learn guitar" to "Learn bass", and clicks Save
    - **THEN** the goal's title is updated and persisted to `goals:<userKey>` in localStorage, and the user is navigated to `#/goals`
  - Scenario: Pre-filled title
    - **WHEN** the user navigates to `#/edit/:id` for an existing goal
    - **THEN** the title input is pre-filled with the goal's current title

- **Requirement: Title validation — non-empty**
  - The title input SHALL reject empty submissions.
  - Scenario: Empty title
    - **WHEN** the user submits the form with an empty title input
    - **THEN** an inline error message "Title is required" is displayed below the input field and the form is not submitted

- **Requirement: Title validation — max length**
  - The title input SHALL reject titles exceeding 256 characters.
  - Scenario: Title too long
    - **WHEN** the user submits the form with a title exceeding 256 characters
    - **THEN** an inline error message "Title too long" is displayed below the input field and the form is not submitted

- **Requirement: Title input sanitization**
  - Goal titles SHALL be rendered using textContent (DOM text nodes) to prevent stored XSS.
  - Scenario: XSS attempt
    - **WHEN** the user enters `<script>alert('xss')</script>` as a goal title and creates the goal
    - **THEN** the literal text `<script>alert('xss')</script>` is stored and rendered (the script is not executed)

- **Requirement: Edit form — goal not found**
  - The app SHALL handle the case where a user navigates to `#/edit/:id` for a goal that does not exist.
  - Scenario: Edit non-existent goal
    - **WHEN** the user navigates to `#/edit/:id` and no goal with that ID exists
    - **THEN** the user is redirected to `#/goals`

- **Requirement: App header on form views**
  - The create and edit views SHALL display the app header (CMP-1) with the app title and navigation.
  - Scenario: Header on create view
    - **WHEN** the user is on `#/create`
    - **THEN** the header is visible with a "Back" link that navigates to `#/goals`

### Requirement Coverage

- FR-004: "The app shall allow a user to create a new goal with a title"
- FR-006: "The app shall allow a user to edit the title of an existing goal"
- BR-001: "A goal consists of exactly one field: its title"
- UI Inventory SCR-3 (Create goal form) and SCR-4 (Edit goal form) — both use CMP-1, CMP-6
- UI Inventory Standard-Rules: Goal title validation (non-empty, max 256 chars), inline error placement

### Evidence

- New goal appears in the list after creation (verified by navigating back to `#/goals`)
- Goal has a valid UUID v4 ID (verified in localStorage via DevTools Application tab)
- Edit form pre-fills the existing title
- Updated title persists after page reload
- Empty and too-long titles produce inline error messages without submission
- XSS payload is stored and rendered as literal text

### Demonstrates Reference Scenarios

- **SCR-3** (Create goal form) — implements the create screen with CMP-1 (App Header), CMP-6 (Goal Title Form, create mode)
- **SCR-4** (Edit goal form) — implements the edit screen with CMP-1 (App Header), CMP-6 (Goal Title Form, edit mode)
- **RS-001** — Creates goal "Learn guitar" (creation portion)
- **RS-003** — Clicks edit on "Learn guitar", changes to "Learn bass": list shows "Learn bass"

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-002 | built_and_tested | conform | Create and update goal operations complete in < 200ms for < 200 goals |
| NFR-SEC-004 | built_and_tested | owner | Input sanitization to prevent XSS: all goal title rendering uses textContent, never innerHTML |

### Constraints

- Title: 1-256 characters (TDD input validation table)
- UUID v4 via `crypto.randomUUID()` (TDD data model)
- No framework — vanilla DOM manipulation (ADR-010)
- No descriptions, dates, categories, or other goal fields (BR-001, scope)

### Assumptions

- `crypto.randomUUID()` is available in target browsers (all current versions support it)
- Goal ID from route parameter (`#/edit/:id`) is a valid UUID v4 format

### Contracts / Interfaces

- **Consumes:** `saveGoal(userKey, goal)`, `updateGoal(userKey, goalId, newTitle)`, `getGoals(userKey)` from CAP-2
- **Consumes:** `navigate(route)` from CAP-1
- **Consumes:** `getSession()` from CAP-3
- **Provides:** Goal creation with UUID v4 ID and `createdAt` timestamp

### Implementation Notes

- The form component (CMP-6) is shared between create and edit modes, differentiated by presence of a goal ID
- In create mode: input is empty, button says "Create Goal", submission calls `saveGoal()`
- In edit mode: input is pre-filled from existing goal, button says "Save", submission calls `updateGoal()`
- Both modes use the same validation logic and error display
- Parse the goal ID from the hash fragment: `#/edit/:id` → extract `:id` after the last slash

### Out of scope for this capability

- Goal list rendering — owned by CAP-4
- Delete goal — owned by CAP-6
- Authentication — owned by CAP-3
- App shell and navigation — owned by CAP-1

---

## CAP-6 — Delete Goals

**Depends on:** CAP-2, CAP-3, CAP-4
**Satisfies:** FR-007
**Governed by:** `docs/adrs/010-vanilla-frontend-framework.md`, `docs/adrs/014-delete-confirmation.md`
**Domain:** `goal-delete`

### Summary

Implements goal deletion with browser `confirm()` dialog as the confirmation mechanism (SCR-5). The delete action is triggered from the goal card in the goal list (CAP-4). The confirmation dialog uses the native browser `confirm()` function, displaying "Delete goal '<title>'? This cannot be undone." with OK and Cancel buttons. The goal is permanently removed from localStorage only upon confirmation.

### Requirements (ADDED)

- **Requirement: Delete with confirmation**
  - Goal deletion SHALL require explicit user confirmation via a browser `confirm()` dialog.
  - Scenario: User confirms delete
    - **WHEN** the user clicks delete on a goal titled "Learn bass" and clicks OK in the confirmation dialog
    - **THEN** the goal is removed from the `goals:<userKey>` array in localStorage and the goal list updates to reflect the removal
  - Scenario: User cancels delete
    - **WHEN** the user clicks delete on a goal titled "Learn bass" and clicks Cancel in the confirmation dialog
    - **THEN** the goal remains in the list unchanged

- **Requirement: Confirmation message**
  - The confirmation dialog SHALL display the goal title and an irreversible action warning.
  - Scenario: Dialog message
    - **WHEN** the user clicks delete on a goal titled "Learn guitar"
    - **THEN** the `confirm()` dialog displays "Delete goal 'Learn guitar'? This cannot be undone."

- **Requirement: Delete via confirm() API**
  - The confirmation SHALL be implemented using the browser's native `confirm()` function.
  - Scenario: Native confirm
    - **WHEN** the delete confirmation is triggered
    - **THEN** the browser's native confirmation dialog is displayed (not a custom modal)

- **Requirement: List update after delete**
  - After a goal is deleted, the goal list SHALL update immediately to reflect the removal.
  - Scenario: Immediate list update
    - **WHEN** the user confirms deletion of a goal
    - **THEN** the goal card is removed from the DOM and the list is re-rendered without the deleted goal

- **Requirement: Delete non-existent goal**
  - The app SHALL handle the case where a user attempts to delete a goal that no longer exists.
  - Scenario: Delete already-deleted goal
    - **WHEN** the user somehow triggers delete for a goal ID that does not exist
    - **THEN** the operation is a no-op (no error, the list remains unchanged)

### Requirement Coverage

- FR-007: "The app shall allow a user to delete a goal"
- ADR-014: "Use a browser confirmation dialog (`confirm()`) before deleting a goal"
- UI Inventory SCR-5 (Delete confirmation) — modal overlay with CMP-1 (App Header), CMP-7 (Confirmation Dialog)
- `destructive-action-confirmation-independent-of-model` governance policy

### Evidence

- Browser's native `confirm()` dialog appears when delete button is clicked (verified visually)
- Goal is removed from localStorage after confirmation (verified in DevTools Application tab)
- Goal card is removed from the DOM after confirmation (verified in DOM inspector)
- Canceling the dialog leaves the goal in the list and in localStorage
- The confirmation message contains the goal title and "This cannot be undone"

### Demonstrates Reference Scenarios

- **SCR-5** (Delete confirmation) — implements the delete confirmation overlay with CMP-1 (App Header), CMP-7 (Confirmation Dialog)
- **RS-004** — Clicks delete on "Learn bass": list is empty (or shows remaining goals)

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-002 | built_and_tested | conform | Delete goal operation completes in < 200ms for < 200 goals |
| NFR-SEC-004 | built_and_tested | conform | Goal title in confirmation dialog rendered via textContent-equivalent (confirm() dialog is browser-native, inherently safe) |

### Constraints

- Must use browser `confirm()` — no custom modal (ADR-014)
- Hard delete — no undo, no trash, no soft-delete flag (TDD)
- Native dialog cannot be styled (ADR-014 consequence)

### Assumations

- The goal title displayed in the confirmation dialog is retrieved from the existing goal in localStorage (it may have changed between the list render and the delete click)

### Contracts / Interfaces

- **Consumes:** `deleteGoal(userKey, goalId)` from CAP-2
- **Consumes:** `getGoals(userKey)` from CAP-2 (to resolve title for confirmation message)
- **Consumes:** `getSession()` from CAP-3
- **Consumes:** Goal list DOM from CAP-4 (triggers delete action, re-renders list after deletion)
- **Triggers:** Goal list re-render via CAP-4 after successful deletion

### Implementation Notes

- The delete button on the goal card (CAP-4) calls the delete handler (CAP-6)
- Resolve the current goal title from localStorage before showing `confirm()` (the list may have been rendered before the title was last updated)
- After successful delete, re-render the goal list by calling CAP-4's render function
- `confirm()` is synchronous and blocks the UI thread — acceptable for this scope (ADR-014)
- Touch target on delete button >= 44px (accessibility)

### Out of scope for this capability

- Goal list rendering — owned by CAP-4
- Goal creation and editing — owned by CAP-5
- Authentication — owned by CAP-3
- App shell and navigation — owned by CAP-1

---

## Cross-Cutting Concerns

### XSS Prevention (SEC-004)
Every capability that renders user-supplied content MUST use `textContent` or `document.createTextNode`, never `innerHTML` or `insertAdjacentHTML('text', ...)`. This applies to goal titles in CAP-4 (list), CAP-5 (form), and CAP-6 (confirmation dialog).

### Design Tokens
All CSS styling MUST reference design tokens via `var(--token-name)` — no hardcoded color or spacing values. The tokens are imported by `styles.css` from `design-system/goals-app/tokens.css`.

### Input Validation
All input fields have validation rules defined in the TDD input validation table. Each capability that accepts user input is responsible for its own validation and inline error display.

### Hash-based Routing
All navigation uses hash fragments. The router (CAP-1) handles route changes; each capability registers its view renderer with the router.

### Session Check
All authenticated routes (`#/goals`, `#/create`, `#/edit/:id`) check for an active session before rendering. If no session exists, the router redirects to `#/auth`.

### Responsive Design
The layout uses CSS flexbox and media queries. Desktop (>= 768px) uses a two-column layout; mobile (< 768px) uses a single-column stacked layout. Touch targets are >= 44px.

## Dependency Order (Suggested Implementation Sequence)

Wave 1 (no prerequisites): CAP-1, CAP-2
Wave 2 (depends on Wave 1): CAP-3
Wave 3 (depends on Wave 2): CAP-4
Wave 4 (depends on Wave 2): CAP-5, CAP-6

CAP-5 and CAP-6 can be implemented in parallel after CAP-3 is complete. CAP-4 must precede CAP-6 because CAP-6 triggers delete from the goal card rendered by CAP-4.

## NFR Coverage

| NFR | Outcome | Capabilities | Provided by | Approver | Reason |
|---|---|---|---|---|---|
| NFR-PERF-001 | assigned | CAP-1 | — | — | Page load time < 1s after auth, measured via DevTools Navigation tab |
| NFR-PERF-002 | assigned | CAP-2, CAP-3, CAP-4, CAP-5, CAP-6 | — | — | CRUD latency < 200ms per operation, owner is CAP-2 (data layer), all others conform |
| NFR-REL-001 | assigned | CAP-2 | — | — | 100% data persistence across browser sessions, verified by manual test |
| NFR-USE-001 | assigned | CAP-1 | — | — | Browser compatibility: works in Chrome, Firefox, Edge current versions |
| NFR-USE-002 | design_only | — | — | User | Full offline functionality by design — no network calls, all data local |
| NFR-SEC-001 | assigned | CAP-3 | — | — | Local auth prevents unauthorized access, verified by QA cross-user test |
| NFR-SEC-002 | assigned | CAP-3 | — | — | PIN hashed via SHA-256 before storage, verified by code review |
| NFR-SEC-003 | assigned | CAP-4 | — | — | Goal data scoped to current user's key namespace, verified by QA test |
| NFR-SEC-004 | assigned | CAP-5, CAP-6 | — | — | XSS prevention: all rendering uses textContent, verified by code review |
| NFR-SEC-005 | assigned | CAP-3 | — | — | No PII sent externally, verified by network monitoring |
| NFR-SEC-006 | assigned | CAP-3 | — | — | No PIN recovery warning displayed at setup time, verified by visual inspection |

## Summary Table

| ID | Capability | Depends on | Service | FRs |
|---|---|---|---|---|
| CAP-1 | App Shell and Navigation | — | — | — |
| CAP-2 | localStorage Data Layer | — | — | FR-003, FR-008, FR-009 |
| CAP-3 | Authentication | CAP-1, CAP-2 | — | FR-001, FR-002, FR-008 |
| CAP-4 | Goal List View | CAP-1, CAP-2, CAP-3 | — | FR-005 |
| CAP-5 | Create and Edit Goals | CAP-2, CAP-3 | — | FR-004, FR-006 |
| CAP-6 | Delete Goals | CAP-2, CAP-3, CAP-4 | — | FR-007 |
