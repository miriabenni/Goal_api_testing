# Goals App — End-to-End Discovery and Requirements Baseline

## Document Control

| Field | Value |
| --- | --- |
| Title | Goals App — End-to-End Discovery and Requirements Baseline |
| Version | 2.0 |
| Status | Draft — pending Analysis gate approval |
| Date | 2026-12-19 |
| Prepared from | Pasted inline requirement: "Build an app where user can create edit and delete their goals." — supplemented by five confirmed user answers across four analysis passes |
| Owner | User (initiator and sole stakeholder) |
| Approver | The person who answers the Analysis gate |

## Run Configuration Answers

| Answer | Value | Status | Source |
| --- | --- | --- | --- |
| UI Design | generate | assumed | Not stated in source. The app has screens (auth, goal list, create/edit form), so design is needed. Generating design for a simple personal app is the practical default; user may override at the UI Design gate. |
| Deep Review | no | confirmed | Implicit — single-user sign-off, personal app, no regulated data, no server, no integration. |
| Target | full | confirmed | RUN-STATE.md Source section |
| Deployment | None — pure client-side app served from static files | confirmed | Derived from confirmed answers: no server, no cloud, browser-only storage |

## Executive Summary

**Problem.** The user wants a simple, private way to track personal goals without signing up for a service, creating accounts, or trusting a cloud provider with personal data.

**Proposed outcome.** A lightweight browser-based web app where a user sets a local PIN or username to isolate their goals on the device, then manages a list of titled goals stored entirely in the browser's local storage. No server, no cloud, no account system — just a clean, local-first experience.

**Scope.** Create, read, update, and delete goals (title only). Local device-level authentication via PIN or username. All data stored in browser localStorage. Single-device use.

**Major constraints.** Browser-only storage (no server or database). Local-only authentication (no identity provider). Title-only goals (no descriptions, dates, categories). Single device (no cross-device sync).

**Readiness summary.** Ready for Architecture — all functional, security, data, platform, and operational questions are confirmed.

## Business Context and Success Measures

- **Business problem** — The user needs a simple, private way to track personal goals without signing up for a service, creating accounts, or trusting a cloud provider with personal data.
- **Business value** — Complete data privacy (nothing leaves the device), zero cost of ownership (no hosting, no subscription), and immediate availability (no registration or setup beyond setting a local PIN).
- **Success measures** — The user can create a goal, see it in a list, edit its title, and delete it — all within the browser on their own device, behind a local PIN or username.
- **Budget** — Not applicable. Pure frontend app with no server cost; hosting is local/static at the user's discretion.
- **Timeline** — Not specified. No deadline constraints stated.
- **Regulatory / legal** — Not applicable. No regulated data, no third-party data processing, no user PII collected by any external party.

## Stakeholders, Users, Roles and Personas

| Role | Who | Involvement |
| --- | --- | --- |
| Product owner / User | The user (self) | Defines goals, uses the app day-to-day, signs off |
| Approver | The user (self) | Analysis gate and final acceptance |
| Architect | IRIS Architect agent | Designs the frontend architecture and stack |
| Developer | IRIS Developer agent | Implements the application |
| QA | IRIS QA agent | Validates correctness, local storage behavior, auth isolation |
| Security | IRIS Security agent | Reviews client-side auth, data isolation, XSS/CSRF risks |
| DevOps | IRIS DevOps agent | Configures static hosting / build pipeline |

**Note.** There is one stakeholder who is also the sole user. No other users, administrators, or external parties exist.

## Scope

### In Scope

- Local device-level authentication via username or PIN (stored in browser)
- Goal creation (title only)
- Goal listing (all goals for the current local user)
- Goal editing (change the title)
- Goal deletion
- Per-user data isolation on the same device (different usernames/PINs see separate goals)
- Browser localStorage as the sole data store

### Out of Scope

- Server, backend, or cloud hosting
- Remote authentication, identity providers, or account management
- Cross-device synchronization
- Goal descriptions, notes, categories, tags, dates, or progress tracking
- Reminders, notifications, or scheduling
- Sharing goals with other people
- Collaboration or multi-user features
- File export or import (unless user requests it in a future iteration)
- Data backup or recovery infrastructure

### Future Scope

Not defined. Potential extensions (descriptions, deadlines, categories, export, multi-device sync) would be separate runs.

## Current State

Not applicable — greenfield project. No existing system to replace or extend.

## User Journeys and Business Workflows

### Journey 1: First-time setup and goal creation

1. User opens the app in their browser.
2. App detects no local account exists. Prompts for a username or PIN.
3. User sets their username/PIN. App confirms and shows an empty goal list.
4. User clicks "Add Goal" (or equivalent).
5. User types a goal title and confirms.
6. Goal appears in the list.

### Journey 2: Editing an existing goal

1. User opens the app, enters their username/PIN to log in.
2. App shows the user's goal list.
3. User clicks "Edit" on a goal.
4. User changes the title and confirms.
5. Updated goal appears in the list.

### Journey 3: Deleting a goal

1. User opens the app, enters their username/PIN to log in.
2. App shows the user's goal list.
3. User clicks "Delete" on a goal.
4. (Optional) App asks for confirmation.
5. Goal is removed from the list.

### Journey 4: Second user on the same device

1. A second person opens the app on the same device/browser.
2. App prompts for username/PIN.
3. Second person enters a different username/PIN.
4. App shows an empty list (or their own goals if they had previously set up on this device).
5. They cannot see the first person's goals.

## Functional Requirements

| ID | Requirement | Source | Stakeholder | Journey | Acceptance Criterion | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 | The app shall allow a user to set a local username or PIN on first use | User answer #2 | User | Journey 1 | User can enter a username or PIN and proceed to the goal list | Confirmed |
| FR-002 | The app shall require authentication (username/PIN) on every app open | User answer #2 | User | Journeys 2-4 | User must enter username/PIN before seeing any goal data | Confirmed |
| FR-003 | The app shall store all goal data in the browser's local storage | User answer #3 | User | All | No HTTP requests to any server are made for CRUD operations | Confirmed |
| FR-004 | The app shall allow a user to create a new goal with a title | Requirement source | User | Journey 1 | User can enter a title and the goal appears in the list | Confirmed |
| FR-005 | The app shall display a list of all goals for the current authenticated user | Requirement source | User | Journeys 2-4 | Goal list shows all goals stored under the current username/PIN | Confirmed |
| FR-006 | The app shall allow a user to edit the title of an existing goal | Requirement source | User | Journey 2 | User can modify a goal's title and the change persists | Confirmed |
| FR-007 | The app shall allow a user to delete a goal | Requirement source | User | Journey 3 | User can remove a goal and it no longer appears in the list | Confirmed |
| FR-008 | Goals shall be isolated per local user on the same device | User answer #2 | User | Journey 4 | Two different usernames/PINs see separate, non-overlapping goal lists | Confirmed |
| FR-009 | Goal data shall persist across browser sessions (close and re-open) | User answer #3 | User | Journeys 2-4 | Goals created in one session are visible after browser restart | Confirmed |

## Reference Scenarios

| ID | Actors | Trigger / Input | Expected Observable Outcome | Source |
| --- | --- | --- | --- | --- |
| RS-001 | User (first-time) | Opens app, sets PIN "1234", creates goal "Learn guitar" | App shows list with one goal: "Learn guitar" | Journeys 1 + FR-004 |
| RS-002 | User (returning) | Opens app, enters PIN "1234" | App shows list containing "Learn guitar" | Journey 2 + FR-005, FR-009 |
| RS-003 | User (editing) | Clicks edit on "Learn guitar", changes to "Learn bass" | List shows "Learn bass" instead of "Learn guitar" | Journey 2 + FR-006 |
| RS-004 | User (deleting) | Clicks delete on "Learn bass" | List is empty (or shows remaining goals) | Journey 3 + FR-007 |
| RS-005 | Second user (same device) | Enters PIN "5678" | Sees empty list; cannot see any goals created under "1234" | Journey 4 + FR-008 |

## Business Rules

| ID | Rule | Source | Status |
| --- | --- | --- | --- |
| BR-001 | A goal consists of exactly one field: its title | User answer #4 | Confirmed |
| BR-002 | The username/PIN is the sole authentication mechanism; no password recovery is available | User answer #2 | Confirmed |
| BR-003 | Data is scoped to the browser profile — clearing browser data erases all goals | User answer #3 | Confirmed |
| BR-004 | No more than one active local account session at a time; switching accounts shows the new account's goals only | Inferred from FR-008 | Assumed |

## Data Requirements

- **Data model** — A single entity: `Goal`, with one field: `title` (string). Each goal needs an internal identifier for editing/deleting (Recommended: auto-generated UUID or incremental ID, open for architecture).
- **Storage** — Browser localStorage (Confirmed). No server, no database, no file system.
- **Volume** — Personal use, expected to be small (tens to low hundreds of goals). No capacity constraints anticipated.
- **Data isolation** — Goals keyed by username/PIN in localStorage. Different users on the same device have separate key namespaces (e.g., `goals_<username>`).
- **Retention** — Data persists until the user clears their browser data. No archival, no deletion policy, no legal hold (Not Applicable — no regulated data).
- **Backup / restore** — Not Applicable — no infrastructure to back up. Data loss from browser clearing is an accepted trade-off for local-only storage.
- **RPO / RTO** — Not Applicable — no server or managed service to recover.
- **Encryption** — Not required. Data is personal, non-regulated, stored locally. Browser localStorage provides no encryption (known limitation, acceptable for this scope).

## Integration Requirements

- **No integrations required.** The app is fully self-contained with no external API, event, queue, webhook, or system dependency.
- No sandbox or test environment needed for integrations.
- No reconciliation or operational support for integrations.

## UI/UX and Accessibility Requirements

- **Channel** — Website in the browser (Confirmed).
- **Interfaces needed** — Authentication screen (username/PIN entry), goal list view, create/edit form, delete confirmation (optional).
- **Devices** — Desktop and laptop browsers (Recommended). Mobile browser support is desirable but not stated as a requirement; leave Open for architecture to decide responsive behavior.
- **Accessibility** — No specific WCAG target stated. Recommended: basic keyboard navigability and form labels as good practice (Not blocking).
- **Branding** — No brand requirements stated. Open for architecture decision.
- **Languages** — English only (Assumed — no localisation requirement stated).
- **Offline** — Fully offline by design (all data is local, no network calls needed).
- **Empty states** — The app should show a helpful message when no goals exist (Recommended, not blocking).

## Security, Privacy and Compliance Requirements

| ID | Requirement | Driver (regulation / policy / risk) | Evidence Needed | Status |
| --- | --- | --- | --- | --- |
| SEC-001 | Local authentication must prevent unauthorized access to goals on a shared device | User answer #2 (stated requirement) | QA test: second user cannot see first user's goals | Confirmed |
| SEC-002 | Stored credentials (username/PIN) should not be recoverable in plain text | Risk — shoulder surfing / localStorage inspection | Code review: PIN is hashed or obfuscated before storage | Recommended |
| SEC-003 | Goal data in localStorage must be scoped to the current user's key namespace | Risk — cross-user data leakage | QA test: FR-008 / FR-008 verification | Confirmed |
| SEC-004 | Input sanitization to prevent XSS when rendering goal titles | Risk — stored XSS via malicious title | Code review: output encoding in rendering | Recommended |
| SEC-005 | No personally identifiable information is sent to any external service | Privacy — all data stays local | Network monitoring: no outbound HTTP/HTTPS requests from the app | Confirmed |
| SEC-006 | No password recovery mechanism exists; user should understand data is unrecoverable if PIN is forgotten | Risk — user data loss | UI: clear warning message at PIN set time | Recommended |

**Note.** The app handles no regulated data (GDPR, HIPAA, PCI, etc.). All compliance requirements are Not Applicable. The security model is device-level access control, not cryptographic security.

## Non-Functional Requirements

| ID | Metric | Target | Measurement Point | Workload / Condition | Validation Method | Environment | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-PERF-001 | Page load time (after auth) | < 1 second | Browser dev tools, Navigation tab | Cold load, local storage with < 200 goals | Automated QA test / manual verification | Browser (local) | QA | Recommended |
| NFR-PERF-002 | Goal CRUD operation latency | < 200 ms | Browser dev tools, Performance tab | Single operation on list with < 200 goals | Automated QA test / manual verification | Browser (local) | QA | Recommended |
| NFR-REL-001 | Data persistence across sessions | 100% of goals survive browser close/reopen | Visual inspection of goal list | Normal browser close (not crash) | Manual QA test | Browser (local) | QA | Confirmed |
| NFR-USE-001 | Usable on desktop/laptop browsers | Works in Chrome, Firefox, Edge (current versions) | Visual inspection and functional test | Standard desktop display, mouse input | Compatibility test | Browser (local) | QA | Recommended |
| NFR-USE-002 | Offline operation | Full functionality without network | Network throttled to "offline" in dev tools | All CRUD operations | Automated QA test | Browser (local) | QA | Confirmed |

## Architecture-Driving Requirements and Constraints

- **Client-only architecture.** No server, no backend, no API layer. The entire application runs in the browser.
- **localStorage as the sole data store.** All goal data and credentials stored in browser localStorage. No IndexedDB required (small data volume) unless architecture determines localStorage quota is insufficient.
- **Single-page application.** All navigation and interaction happens within one HTML page; no page reloads.
- **Static file delivery.** The app is built as static HTML/CSS/JS that can be served from any static file server, opened directly from disk, or hosted on any static hosting provider.
- **No build-time server dependency.** The build process must produce static files only; no server-side rendering, no build-time API calls.
- **Authentication is client-side only.** The username/PIN check happens entirely in the browser; there is no server to verify against.
- **Data isolation via key namespacing.** Different users on the same device are distinguished by localStorage key prefixes derived from their username/PIN.
- **No third-party dependencies required.** The app can be built with vanilla HTML/CSS/JS, though a lightweight frontend framework is acceptable if it produces a static build.
- **No external API calls.** The app must make zero outbound HTTP/HTTPS requests during normal operation (no analytics, no telemetry, no CDN fetching beyond initial load).

## Technology Constraints, Preferences and Open Selections

| Area | Item | Tech Status | Driver / Rationale | Decision Owner |
| --- | --- | --- | --- | --- |
| Frontend | Vanilla HTML/CSS/JS or lightweight framework (e.g., React, Vue, Svelte) | Open for architecture decision | No mandate stated. Any choice that produces static files is valid. | Architect |
| Frontend | No server-side rendering or SSR | Mandated | No server exists to render on | — |
| Backend | No backend | Mandated | Confirmed by user: no server, no cloud | — |
| Data stores | Browser localStorage | Mandated | Confirmed by user: browser-only storage | — |
| Integration | No external APIs or services | Mandated | No integrations required | — |
| Infrastructure | Static file hosting (any) | Open for architecture decision | User serves from any static host or local disk | Architect |
| Third-party products | None required | Mandated | No third-party products needed | — |

## Environment and Infrastructure Requirements

- **Development** — Local developer machine. Any standard web development environment (VS Code, browser dev tools). No server to provision.
- **Testing** — Same as development. Tests run in the browser (local). No test server needed.
- **Production** — Any static file hosting: local file system, personal web server, GitHub Pages, Netlify, Vercel, or similar. No specific provider mandated.
- **No CI/CD server required.** A simple build command producing static files is sufficient. CI/CD is optional for convenience.
- **No DNS, no TLS certificate, no load balancer, no CDN** (unless user chooses a hosted provider that includes these as a feature).

## Engineering and Quality Requirements

- **Code must be readable and maintainable.** Standard formatting and linting recommended.
- **No hardcoded credentials.** The PIN/username is user-provided at runtime, never embedded in source code.
- **Input validation** on goal title (e.g., non-empty, reasonable length). Status: Recommended.
- **Input sanitization** on goal title before rendering (XSS prevention). Status: Confirmed (SEC-004).
- **No console.log statements in production build.** Status: Recommended.

## Testing and Acceptance Strategy

- **Acceptance authority** — The user (self).
- **Acceptance criteria** — The user can complete all four journeys (setup, create, edit, delete) and the cross-user isolation test on their own device.
- **Test levels** —
  - **Unit tests** — localStorage read/write helpers, authentication logic, data isolation. Status: Recommended.
  - **Component tests** — UI components (list, form, auth screen). Status: Recommended.
  - **End-to-end tests** — Full user journeys in browser. Status: Recommended.
- **Test environment** — Local browser (same as production for a static app).
- **Test data** — Synthetic goal titles and PINs. No production data needed.
- **No security scanning required** (no server, no network exposure), but code review for XSS is recommended (SEC-004).

## Delivery, Release and Deployment Requirements

- **Build output** — Static HTML/CSS/JS files.
- **Deployment** — Copy static files to any serving location (local disk, personal web server, static hosting provider).
- **No version management, no release notes, no change management process** — Not Applicable for a personal app.
- **No rollback strategy needed** — The app can simply be rebuilt and re-deployed. localStorage data is user-owned and unaffected by code changes (assuming the data key format is stable).
- **No environment promotion** — Development and production use the same code (the app has no environment-specific configuration).

## Migration and Rollout Requirements

- **Not Applicable.** Greenfield project. No existing system to migrate from. No data migration. No user migration.

## Operations and Support Requirements

- **Service owner** — The user (self).
- **Support** — Self-support. No support team, no SLA, no help desk.
- **Monitoring** — Not Applicable. No server to monitor, no metrics to collect.
- **Incident management** — Not Applicable. If the app doesn't work, the user rebuilds or debugs locally.
- **Backup** — Not Applicable. Browser data is not backed up. Data loss from clearing browser is an accepted trade-off.
- **Runbooks** — Not Applicable. No operational procedures needed.
- **Known limitation** — If the user clears their browser data, all goals are permanently lost. This is inherent to the local-only storage model and is an accepted trade-off, not a defect.

## Traceability Matrix

| Requirement ID | Source | Stakeholder / Owner | Acceptance Criterion | Validation Method | Status |
| --- | --- | --- | --- | --- | --- |
| FR-001 | User answer #2 | User | User enters username/PIN and proceeds | Manual QA: first-time flow | Confirmed |
| FR-002 | User answer #2 | User | Must enter credentials before seeing data | Manual QA: reload test | Confirmed |
| FR-003 | User answer #3 | User | No HTTP requests for CRUD | Network monitoring in dev tools | Confirmed |
| FR-004 | Requirement source | User | Title entered, goal appears in list | Manual QA: create flow | Confirmed |
| FR-005 | Requirement source | User | List shows all user's goals | Manual QA: list view | Confirmed |
| FR-006 | Requirement source | User | Modified title persists | Manual QA: edit flow | Confirmed |
| FR-007 | Requirement source | User | Goal removed from list | Manual QA: delete flow | Confirmed |
| FR-008 | User answer #2 | User | Two PINs see separate lists | Manual QA: two-user test | Confirmed |
| FR-009 | User answer #3 | User | Goals survive browser restart | Manual QA: close/reopen test | Confirmed |

## Decision Register

| ID | Decision Required | Context and Constraints | Options | Recommendation | Owner | Decision Deadline | Status | Downstream Impact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Frontend technology (vanilla JS vs. framework) | No mandate. Must produce static files. | (a) Vanilla HTML/CSS/JS — zero dependencies, simplest; (b) Svelte — lightweight compile-to-vanilla; (c) React/Vue — richer ecosystem but heavier | (a) Vanilla or (b) Svelte for simplicity | Architect | Before build | Open – Non-blocking | Affects bundle size, dev velocity, component model |
| DEC-002 | Goal identifier strategy | Goals need unique IDs for edit/delete operations | (a) Auto-increment integer; (b) UUID v4; (c) Timestamp-based | (b) UUID v4 for no ordering dependency | Architect | Before build | Open – Non-blocking | Affects data model and localStorage key format |
| DEC-003 | PIN vs. username (or both) | User said "PIN or username" — needs one mechanism | (a) Username only — human-readable; (b) PIN only — fast entry; (c) Either — user chooses at setup | (c) Either, user chooses once | Architect | Before build | Open – Non-blocking | Affects auth screen UI and key namespacing |
| DEC-004 | Delete confirmation | Whether to ask before deleting a goal | (a) Delete immediately; (b) Confirm dialog; (c) Undo button for N seconds | (b) Confirm dialog for safety | Architect | Before build | Open – Non-blocking | Affects user experience and one minor UX flow |

## Assumption Register

| ID | Assumption | Reason | Validation Owner | Validation Deadline | Impact if Incorrect |
| --- | --- | --- | --- | --- | --- |
| ASM-001 | English-only UI | No localisation requirement stated for a personal app | User | Before build | Requires i18n infrastructure if wrong |
| ASM-002 | Desktop/laptop browser as primary target | "Website in the browser" — no mobile specified | User | Before build | May need responsive design if wrong |
| ASM-003 | localStorage quota (5-10 MB) is sufficient for expected goal volume | Personal goals, title-only, expected < 200 items | Architect | Before build | Would need IndexedDB if wrong |
| ASM-004 | No brand or style requirements | Not stated by user | User | Before build | May need branding pass if wrong |
| ASM-005 | Single active session at a time (no tab-based multi-account) | Implied by "local PIN" model | User | Before build | Would need session management if wrong |
| ASM-006 | User self-hosts or self-serves the static files | No hosting provider specified | User | Before deploy | Affects deployment guidance only |

## Dependency Register

| ID | Dependency | Type | Owner | Needed By | Status | Impact if Unavailable |
| --- | --- | --- | --- | --- | --- | --- |
| DEP-001 | Browser with localStorage support (Chrome, Firefox, Edge, Safari) | Platform | User | Build, Deploy | Confirmed | App cannot function — fundamental platform dependency |
| DEP-002 | Static file server (optional) | Infrastructure | User | Deploy | Open – Non-blocking | App can still run from local file system (file://) |

## Risk Register

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RISK-001 | User clears browser data, losing all goals | Medium | High (data loss) | Document the limitation; no automated backup possible in local-only model | User | Open – Non-blocking |
| RISK-002 | User forgets PIN, cannot access goals | Low | High (data locked) | Warn user at PIN-set time; no recovery is possible | User | Open – Non-blocking |
| RISK-003 | XSS via malicious goal title | Low | Medium (script execution in user's browser) | Output-encode all rendered titles; sanitize on input | Developer | Open – Non-blocking |
| RISK-004 | localStorage quota exceeded (many goals) | Very low | Low (app stops working) | Monitor quota; graceful error if exceeded | Developer | Open – Non-blocking |
| RISK-005 | Browser drops localStorage support (privacy changes) | Low | High (app breaks) | Detect support at startup; show fallback message | Developer | Open – Non-blocking |

## Open Questions

### Blocking

None. All "must be elicited" items are confirmed.

### Non-blocking

- **Mobile browser support** — Should the app be responsive for mobile/tablet use, or desktop-only? (Owner: User; impacts: UX/Architecture)
- **Brand / visual style** — Any branding, color scheme, or style preferences? (Owner: User; impacts: UX/Design)
- **Frontend technology** — Vanilla HTML/CSS/JS, Svelte, React, or Vue? (Owner: Architect; impacts: Development)
- **Goal identifier** — UUID, auto-increment, or timestamp? (Owner: Architect; impacts: Data model)
- **PIN or username (or both)** — Which mechanism should the auth screen use? (Owner: Architect; impacts: UX)
- **Delete confirmation** — Confirm dialog, immediate delete, or undo? (Owner: Architect; impacts: UX)

## Readiness Assessment

**Overall rating: Ready for Architecture**

All fundamental questions are confirmed: platform (browser web app), authentication (local PIN/username), data storage (localStorage), goal model (title only), scope (CRUD), and sign-off authority (user). Remaining items are implementation decisions with clear owners and no blocking impact on architecture.

| Workstream | Ready / Conditional / Blocked | Evidence | Remaining gap | Owner |
| --- | --- | --- | --- | --- |
| Product / Business | Ready | All business context, scope, and success measures confirmed | None | — |
| UX | Conditional | Channels and journeys confirmed; no brand/style stated | Brand preferences, mobile support decision | User / Architect |
| Architecture | Ready | Platform, storage, and architectural constraints all confirmed | Technology choice (DEC-001) is open but non-blocking | Architect |
| Data | Ready | Data model, storage, isolation, and retention confirmed | Identifier strategy (DEC-002) is open but non-blocking | Architect |
| Security | Ready | Auth model, data isolation, and XSS risk confirmed | Implementation details for input sanitization | Developer |
| Development | Ready | Functional requirements fully specified and confirmed | Frontend technology choice (DEC-001) | Architect |
| QA | Ready | Acceptance criteria, journeys, and testable NFRs defined | Test tool/framework choice | QA |
| Infrastructure / DevOps | Conditional | No server needed; static hosting only | Hosting provider choice (user's discretion) | User / DevOps |
| Migration | Ready | Not Applicable (greenfield) | — | — |
| Operations | Ready | Self-operation model confirmed; limitations documented | — | — |

## Delivery Workstreams and Todo List

| Workstream | High-Level Activities |
| --- | --- |
| Business Analysis | Complete — baseline documented |
| UX | Design auth screen, goal list, create/edit form, delete flow. Decide mobile support. |
| Architecture | Choose frontend technology. Define goal data model and localStorage key scheme. Design auth flow. |
| Security | Code review for XSS (SEC-004). Review PIN storage (SEC-002). Review data isolation (SEC-003). |
| Data | Define localStorage schema (goal ID, title, user key). Implement CRUD helpers. |
| Development | Implement auth screen, goal list, create/edit/delete, localStorage persistence, user isolation. |
| Testing | Unit tests for CRUD helpers. E2E tests for all four journeys. Cross-user isolation test. Compatibility test. |
| DevOps | Build static files. Deploy to chosen hosting (optional). |
| Migration | Not Applicable |
| Operations | Document known limitations (data loss on browser clear, no PIN recovery). |

## Handoff Contract

| Role | Receives |
| --- | --- |
| **Product / BA** | Functional baseline (9 FRs), 4 user journeys, 4 business rules, in/out scope, 5 reference scenarios, acceptance criteria for each FR |
| **UX** | 4 user journeys, 4 interface screens needed (auth, list, create/edit, delete), desktop browser as primary channel, no accessibility target stated, no brand requirements |
| **Architect** | Architecture-driving requirements (6 items), 4 decisions (DEC-001 through DEC-004), 4 assumptions (ASM-001 through ASM-006), NFR targets (5 items), technology constraints table, data model constraints |
| **Security** | 6 security requirements (SEC-001 through SEC-006), data classification (personal, non-regulated), 3 identified risks (RISK-001, RISK-003, RISK-005) |
| **Developer** | 9 confirmed functional requirements, localStorage as mandated data store, client-only architecture, no server dependencies, engineering quality requirements, reference scenarios for implementation guidance |
| **QA** | 9 traceable acceptance criteria, 5 reference scenarios (RS-001 through RS-005), 5 measurable NFRs, test levels and scope, browser-as-environment |
| **DevOps** | Static file build output, no server to provision, any static hosting acceptable, no CI/CD mandate, no environment promotion |
| **Operations** | Self-operation model, known limitations (data loss, no PIN recovery), no monitoring/SLO/runbook needed, no backup infrastructure |
