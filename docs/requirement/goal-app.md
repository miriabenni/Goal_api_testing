# Goal App CRUD — End-to-End Discovery and Requirements Baseline

## Document Control

| Field | Value |
| --- | --- |
| Title | Goal App CRUD — End-to-End Discovery and Requirements Baseline |
| Version | 0.2 (Updated — human answers incorporated) |
| Status | Final |
| Date | 2026-12-08 |
| Prepared from | Pasted inline requirement: "build an Goal app where user can add edit delete goals" |
| Owners | The person who requested this work |
| Approvers | The person who requested this work (confirmed) |

## Run Configuration Answers

| Answer | Value | Status | Source |
| --- | --- | --- | --- |
| UI Design | web | confirmed | User answer #3 (Batch 1, Q3) |
| Platform | web app | confirmed | User answer #3 (Batch 1, Q3) |

No run-configuration answers found in source text. The above values were confirmed through user input during the elicitation phase (Batch 1, Q3). Deep Review, Target scope, and deployment intake were not addressed and the Orchestrator will prompt for these at its step.

## Executive Summary

**Problem:** A system is needed to let users create, modify, and remove goals.

**Proposed outcome:** A web application supporting full CRUD (Create, Read, Update, Delete) operations on goal records, providing users with a way to manage their personal goals.

**Scope:** Goal creation, goal editing, goal deletion, goal listing/viewing. Everything beyond these four operations is currently undefined.

**Major constraints:** Greenfield project — no existing codebase, no prior architecture, no data to migrate. The workspace contains only `.git/`, `.iris/`, and `.gitignore`.

**Readiness summary:** Ready for Architecture — authentication is confirmed unnecessary, data model is title-only, platform is web app, and data sensitivity is personal/internal. All five blocking questions from Batch 1 are resolved. Remaining gaps are non-blocking and assigned to downstream roles.

## Business Context and Success Measures

- **Business problem or opportunity** — Not stated. The requirement does not explain *why* goals need to be managed, who benefits, or what problem the current absence of this system causes. Status: Open – Non-blocking.
- **Expected outcomes** — Not stated. We cannot distinguish between "users can manage goals" (output) and what business value that produces (outcome). Status: Open – Non-blocking.
- **Success measures** — Not stated. No KPIs, metrics, or acceptance thresholds defined. Status: Open – Non-blocking.
- **Budget and timeline** — Not stated. Status: Open – Non-blocking.
- **Regulatory or contractual constraints** — Not stated. Data sensitivity confirmed as personal/internal (answer #4), so no regulated data is in scope. No contractual constraints identified. Status: Not Applicable.

## Stakeholders, Users, Roles and Personas

- **Product Owner / Sponsor** — The person who requested this work (confirmed). Status: Confirmed.
- **Target users** — Not described. The term "user" appears in the requirement but with no characterization. Status: Open – Non-blocking.
- **Administrators** — Not mentioned. It is unknown whether any admin role is needed. Status: Open – Non-blocking.

## Scope

### In Scope

- Create a new goal (FR-001)
- View / list goals (FR-002)
- Edit an existing goal (FR-003)
- Delete an existing goal (FR-004)

### Out of Scope

- Goal completion / marking done (not stated, excluded unless confirmed)
- Goal categories, tags, or grouping
- Sharing goals with other users
- Reminders or notifications
- Reporting or analytics on goals
- Goal history or audit trail
- Mobile application (excluded unless confirmed)

### Future Scope

- Goal completion, archiving, or status transitions
- Goal dependencies or sub-goals
- Collaboration / sharing features
- Integrations with calendar, task, or project-management systems

## Current State

Not Applicable — this is a greenfield project. No existing application, data, or processes to reference.

## User Journeys and Business Workflows

- **Journey 1: Add a goal** — A user navigates to the web application, initiates goal creation, enters the goal's title, and saves. The new goal appears in the goal list. Status: Confirmed.
- **Journey 2: Edit a goal** — A user views the goal list, selects one to modify, changes its title, and saves. The updated goal is reflected immediately. Status: Confirmed.
- **Journey 3: Delete a goal** — A user views the goal list, selects one to remove, confirms deletion, and the goal is removed. Status: Confirmed.

## Functional Requirements

| ID | Requirement | Source | Stakeholder | Journey | Acceptance Criterion | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 | The system shall allow a user to create a new goal with a title | "add" (source) | The person who requested this work | Journey 1 | User can enter a goal title and persist it; the new goal appears in the goal list | Confirmed |
| FR-002 | The system shall display a list of goals to the user | inferred (CRUD "Read") | The person who requested this work | N/A | User sees all goals in a browsable list | Confirmed |
| FR-003 | The system shall allow a user to edit the title of an existing goal | "edit" (source) | The person who requested this work | Journey 2 | User can modify a goal's title and persist the change; the updated goal is reflected in the list | Confirmed |
| FR-004 | The system shall allow a user to delete an existing goal | "delete" (source) | The person who requested this work | Journey 3 | User can remove a goal; it no longer appears in the list | Confirmed |

## Reference Scenarios

None found in source. The requirement is purely abstract ("build an Goal app where user can add edit delete goals") and contains no concrete worked example with a named persona, specific input, or expected result.

## Business Rules

No business rules are stated in the source. The following are inferred from the CRUD operations and confirmed by user input:

| ID | Rule | Source | Status |
| --- | --- | --- | --- |
| BR-001 | A goal consists of a single field: title (required) | user answer #2 (minimal model) | Confirmed |
| BR-002 | A goal cannot be deleted without user confirmation | inferred (safety) | Assumed |

## Data Requirements

- **Entity: Goal** — A single business entity with one field: title (string, required). Confirmed by user answer #2. Status: Confirmed.
- **Goal fields** — Title only. No description, due date, priority, status, creation date, or modification date. Confirmed by user answer #2. Status: Confirmed.
- **Data store type** — Not specified. Relational database is recommended for structured CRUD with integrity constraints, but the choice is open for the Architect. Status: Open – Non-blocking.
- **Data volume** — Not stated. Status: Open – Non-blocking.
- **Data retention** — Not stated. When a goal is deleted, it is unknown whether soft-delete (retain with flag) or hard-delete (permanent removal) is intended. Status: Open – Non-blocking.
- **Data ownership** — No user isolation — "anyone who opens the app can manage all goals" (answer #1). All goals are shared, accessible to everyone. Status: Confirmed.
- **Backup and restore** — Not stated. Status: Open – Non-blocking.
- **Encryption requirements** — Personal/internal data classification (answer #4). Standard encryption is sufficient. Status: Confirmed.

## Integration Requirements

- **External system integrations** — None stated. No integration with identity providers or other systems is needed (no authentication, answer #1). Status: Not Applicable.
- **Third-party APIs** — None stated. Status: Not Applicable.
- **Webhook or event-driven integrations** — Not stated. Status: Not Applicable.

## UI/UX and Accessibility Requirements

- **Interface type** — Web application (confirmed by user answer #3). Users interact through a browser. Status: Confirmed.
- **Platform** — Web app (confirmed by user answer #3). Status: Confirmed.
- **Accessibility target** — Not stated. No WCAG level or accessibility requirement specified. Status: Open – Non-blocking.
- **Branding or design system** — Not stated. Status: Open – Non-blocking.
- **Supported browsers / devices** — Not stated. Status: Open – Non-blocking.
- **Localization / internationalization** — Not stated. Status: Open – Non-blocking.
- **Form validation UX** — Not stated. Status: Open – Non-blocking.
- **Empty state, error state, loading state** — Not stated. Status: Open – Non-blocking.

## Security, Privacy and Compliance Requirements

| ID | Requirement | Driver (regulation / policy / risk) | Evidence Needed | Status |
| --- | --- | --- | --- | --- |
| SEC-001 | No user authentication required — open access | user answer #1 — "anyone who opens the app can manage all goals" | Architecture design (no auth layer) | Confirmed |
| SEC-002 | N/A — no data isolation needed | no authentication, shared goals (answer #1) | N/A | Not Applicable |
| SEC-003 | Transport-layer encryption (HTTPS/TLS) for all client-server communication | standard practice | Certificate/TLS configuration | Recommended |
| SEC-004 | Data sensitivity: personal/internal — standard encryption sufficient | user answer #4 | Encryption configuration | Confirmed |
| SEC-005 | Audit logging for goal creation, modification, deletion | accountability / non-repudiation | Log output on each mutation | Open – Non-blocking |

## Non-Functional Requirements

| ID | Metric | Target | Measurement Point | Workload / Condition | Validation Method | Environment | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-PERF-001 | API response time (goal CRUD) | < 500ms p95 | Server endpoint | Single user, typical payload | Automated performance test | Staging | TBC | Recommended |
| NFR-AVAIL-001 | Application uptime | 99.9% monthly | Load balancer health check | Normal operating hours | Monitoring dashboard | Production | TBC | Recommended |
| NFR-SCAL-001 | Concurrent users | 10 simultaneous | Connection pool | Peak usage | Load test | Staging | TBC | Recommended |
| NFR-SEC-001 | Data encryption at rest | AES-256 or equivalent | Database layer | All persisted data | Configuration audit | Production | TBC | Recommended |
| NFR-UX-001 | Page load time | < 2s initial load | Browser network tab | Cold cache, 4G connection | Browser DevTools / Lighthouse | Staging | TBC | Recommended |

All NFR targets above are Recommended — they have not been confirmed by the user. They serve as sensible defaults for a small CRUD application and should be corrected if the actual scale or quality expectations differ.

## Architecture-Driving Requirements and Constraints

- **CRUD operations require a data persistence layer** — goals must be stored durably. The type (relational, document, etc.) is open. Status: Confirmed (derived from CRUD semantics).
- **The system must present a web interface for user interaction** — "user can add edit delete" is fulfilled by a web app (confirmed by user answer #3). Status: Confirmed.
- **API-first design is suggested by workspace name** — "Goal_api_testing" may imply the system exposes APIs that are independently testable. This is an inference, not a confirmed requirement. Status: Assumed.
- **No multi-tenancy requirement** — no authentication, no user isolation (answer #1). All goals are shared. Status: Confirmed.
- **No real-time or streaming requirement** — CRUD is inherently request-response; no event-driven or real-time constraints are stated. Status: Not Applicable.

## Technology Constraints, Preferences and Open Selections

| Area | Item | Tech Status | Driver / Rationale | Decision Owner |
| --- | --- | --- | --- | --- |
| Frontend | Framework (React, Vue, Svelte, etc.) | Open for architecture decision | No constraint stated | Architect |
| Backend | Framework / language (Node.js, Python, Go, etc.) | Open for architecture decision | No constraint stated | Architect |
| Data stores | Database (PostgreSQL, SQLite, MongoDB, etc.) | Open for architecture decision | No constraint stated | Architect |
| Infrastructure | Hosting platform (cloud, local, containerized) | Open for architecture decision | No constraint stated | DevOps |
| Authentication | Not required — open access | Not Applicable | User answer #1 — no login needed | N/A |
| Third-party products | None identified | Not Applicable | No integrations stated | N/A |

## Environment and Infrastructure Requirements

- **Development environment** — Not stated. A local development environment is assumed. Status: Assumed.
- **Test / staging environment** — Not stated. Needed for QA. Status: Open – Non-blocking.
- **Production environment** — Not stated. Target cloud or hosting is unknown. Status: Open – Non-blocking.
- **Environment parity** — Not stated. Status: Open – Non-blocking.
- **CI/CD pipeline** — Not stated. Status: Open – Non-blocking.
- **Containerization** — Not stated. Docker or similar is recommended for consistent environments. Status: Recommended.

## Engineering and Quality Requirements

- **Source control** — Git is already initialized in the workspace. Status: Confirmed.
- **Coding standards** — Not stated. Status: Open – Non-blocking.
- **Code review process** — Not stated. Status: Open – Non-blocking.
- **Unit testing expectations** — Not stated. Recommended for all CRUD operations. Status: Recommended.
- **Integration / API testing** — Suggested by workspace name "Goal_api_testing". Status: Assumed.
- **API specification** — Not stated. An OpenAPI/Swagger spec is recommended for API-first design. Status: Recommended.
- **Documentation requirements** — Not stated. Status: Open – Non-blocking.

## Testing and Acceptance Strategy

- **Acceptance criteria** — Defined for the four CRUD operations (see FR table). Each FR has a confirmed acceptance criterion based on user answers. Status: Confirmed.
- **Test levels** — Not stated. Unit, integration, and end-to-end testing are recommended. Status: Recommended.
- **Test environments** — Not stated. Status: Open – Non-blocking.
- **Test data strategy** — Not stated. Status: Open – Non-blocking.
- **Security testing** — Not stated. Reduced scope (no authentication, answer #1). Status: Open – Non-blocking.
- **Performance testing** — Not stated. NFR targets above provide a basis if confirmed. Status: Open – Non-blocking.

## Delivery, Release and Deployment Requirements

- **Deployment strategy** — Not stated. Simple recreate or rolling deployment is sufficient for a small CRUD app with no existing users. Status: Open – Non-blocking.
- **Release approval process** — The person who requested this work (confirmed). Status: Confirmed.
- **CI/CD automation** — Not stated. Recommended. Status: Recommended.
- **Rollback expectations** — Not stated. For a greenfield app with no data migration yet, rollback is straightforward. Status: Open – Non-blocking.
- **Database migration strategy** — Not applicable yet (first schema creation is not a migration). Status: Not Applicable.

## Migration and Rollout Requirements

Not Applicable — this is a greenfield project. There is no existing system to migrate from, no legacy data, and no user migration to plan.

## Operations and Support Requirements

- **Service owner** — Not identified. Status: Open – Non-blocking.
- **Support model** — Not stated. Status: Open – Non-blocking.
- **Monitoring and alerting** — Not stated. Recommended basic health-check monitoring. Status: Recommended.
- **Logging** — Not stated. Application logs are recommended for debugging. Status: Recommended.
- **Backup policy** — Not stated. Status: Open – Non-blocking.
- **Runbooks** — Not stated. Status: Open – Non-blocking.

## Traceability Matrix

| Requirement ID | Source | Stakeholder / Owner | Acceptance Criterion | Validation Method | Status |
| --- | --- | --- | --- | --- | --- |
| FR-001 | "add" (source) | The person who requested this work | Goal title persisted, visible in list | Functional test | Confirmed |
| FR-002 | inferred (CRUD Read) | The person who requested this work | Goals displayed in browsable list | Functional test | Confirmed |
| FR-003 | "edit" (source) | The person who requested this work | Title change persisted, reflected in list | Functional test | Confirmed |
| FR-004 | "delete" (source) | The person who requested this work | Goal removed, no longer in list | Functional test | Confirmed |

## Decision Register

| ID | Decision Required | Context and Constraints | Options | Recommendation | Owner | Decision Deadline | Status | Downstream Impact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Authentication model | "user" implies at least one actor; unknown whether auth is needed | No auth (open access); Local username/password; OAuth/SAML/SSO | No auth (open access) | The person who requested this work | Before Design | Confirmed (No auth) | Security architecture simplified; no session management needed |
| DEC-002 | Goal data model (fields) | Source only says "goals"; field set is undefined | Minimal (title only); Standard (title + description + due date); Extended (+ priority, status, tags) | Minimal (title only) | The person who requested this work | Before Design | Confirmed (title only) | UI design, database schema, and API contract simplified |
| DEC-003 | User interface type | "user can add edit delete" implies interaction | Web app; Mobile app; API only; Desktop app | Web app | The person who requested this work | Before Design | Confirmed (web app) | Frontend technology, UX work, and testing strategy set |
| DEC-004 | Single-user vs. multi-user | "user" (singular) in source; unclear if shared | Single user, no isolation; Multi-user with data isolation | N/A — no user isolation (answer #1) | The person who requested this work | Before Design | Open – Non-blocking | N/A — no authentication means no user isolation |
| DEC-005 | Goal deletion behavior | "delete" stated; permanent vs. soft delete unknown | Hard delete (permanent); Soft delete (flag + retain); Trash / recycle bin | Soft delete for safety | The person who requested this work | Before Design | Open – Non-blocking | Gates data model, data retention, recovery capability |

## Assumption Register

| ID | Assumption | Reason | Validation Owner | Validation Deadline | Impact if Incorrect |
| --- | --- | --- | --- | --- | --- |
| ASM-001 | The app runs in a web browser | user answer #3 — web app confirmed | N/A | N/A | Resolved — confirmed by user |
| ASM-002 | Goals are shared (no user isolation) | user answer #1 — no auth, open access | N/A | N/A | Resolved — confirmed by user |
| ASM-003 | A goal has a title field | user answer #2 — minimal model confirmed | N/A | N/A | Resolved — confirmed by user |
| ASM-004 | Delete requires user confirmation | Prevents accidental data loss | Architect | During Design | UX must add safety net later |
| ASM-005 | A local development environment is sufficient initially | Greenfield with no stated infrastructure | DevOps | Before Build | Deployment planning must change |
| ASM-006 | No regulated data — personal/internal classification | user answer #4 — personal/internal confirmed | N/A | N/A | Resolved — confirmed by user |

## Dependency Register

| ID | Dependency | Type | Owner | Needed By | Status | Impact if Unavailable |
| --- | --- | --- | --- | --- | --- | --- |
| DEP-001 | User answers to question batch | Human input | The person who requested this work | Design stage | Resolved | N/A — answers received |
| DEP-002 | Technology stack availability | Platform | DevOps / Architect | Build stage | Open – Non-blocking | Build cannot start without chosen stack |
| DEP-003 | Development environment setup | Infrastructure | DevOps | Build stage | Open – Non-blocking | Developer cannot write testable code |

## Risk Register

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RSK-001 | Requirement is incomplete — major scope items are missing | Medium | Medium | Non-blocking items deferred to downstream roles | The person who requested this work | Active |
| RSK-002 | Building the wrong thing — assumption about goals is wrong | Low | Medium | Data model confirmed by user (answer #2) | The person who requested this work | Mitigated |
| RSK-003 | No acceptance criteria — cannot verify delivery | Low | Medium | Acceptance criteria confirmed for four CRUD operations | The person who requested this work | Mitigated |
| RSK-004 | Scope creep — features beyond CRUD added during build | Medium | Medium | Lock scope to four CRUD operations; future items go to backlog | The person who requested this work | Active |
| RSK-005 | Data sensitivity discovered late — compliance retrofit needed | Low | Medium | Data classification confirmed as personal/internal (answer #4) | The person who requested this work | Mitigated |

## Open Questions

### Blocking

No blocking questions remaining. All five blocking items from Batch 1 have been resolved through user answers.

### Non-blocking

| # | Question | Owner | Target Stage |
| --- | --- | --- | --- |
| 1 | Hard delete or soft delete? (DEC-005) | The person who requested this work | Architecture |
| 2 | What is the business problem or opportunity? | The person who requested this work | Architecture |
| 3 | What are the success measures / KPIs? | The person who requested this work | Design |
| 4 | What are the budget and timeline constraints? | The person who requested this work | Design |
| 5 | Are there external systems to integrate with? | The person who requested this work | Architecture |
| 6 | What is the target hosting / cloud platform? | DevOps | Infrastructure |
| 7 | Any accessibility requirements (WCAG level)? | The person who requested this work | UX |
| 8 | Any branding or design system requirements? | The person who requested this work | UX |

## Readiness Assessment

**Overall rating: Ready for Architecture**

The core CRUD operations (add, edit, delete, list goals) are clearly identifiable from the source and confirmed by user answers. Five blocking questions from Batch 1 have been resolved: no authentication (open access), minimal data model (title only), web app platform, personal/internal data sensitivity, and user as approver. All functional requirements are Confirmed. Eight non-blocking questions remain (e.g., delete behavior, business context, hosting platform) but do not block architecture work. The Architect can proceed against the confirmed decisions and the remaining non-blocking items.

| Workstream | Ready / Conditional / Blocked | Evidence | Remaining gap | Owner |
| --- | --- | --- | --- | --- |
| Product and Business | Conditional | CRUD scope confirmed, approver confirmed | Business problem, success measures | The person who requested this work |
| UX | Ready | Web app confirmed, platform set | Accessibility target, branding | The person who requested this work |
| Architecture | Ready | Auth model, data model, platform confirmed | Hosting platform | DevOps / Architect |
| Data | Ready | Title-only model confirmed, shared access confirmed | Data store type, retention policy | Architect |
| Security | Ready | No auth confirmed, data sensitivity confirmed | Audit logging preference | The person who requested this work |
| Development | Conditional | CRUD operations confirmed, title-only model | Tech stack, engineering standards | Architect |
| QA | Conditional | Acceptance criteria confirmed | Test environments, test data strategy | The person who requested this work |
| Infrastructure and DevOps | Conditional | Greenfield, no constraints | Hosting platform, CI/CD, environments | DevOps |
| Migration | Ready | Not Applicable (greenfield) | None | N/A |
| Operations | Conditional | Basic ops needs identified | Service owner, monitoring, backup policy | Operations |

## Delivery Workstreams and Todo List

- **Business analysis** — Elicit business context, user personas, success measures (non-blocking).
- **UX** — Design goal management interface for web app (platform confirmed).
- **Architecture** — Design system architecture, select technology stack (data model confirmed, no auth).
- **Security** — Implement data encryption (sensitivity confirmed), no authentication needed.
- **Data** — Design database schema for title-only goals (model confirmed).
- **Development** — Implement CRUD API and web frontend (after design).
- **Testing** — Execute test plan against confirmed acceptance criteria.
- **DevOps** — Set up development environment, CI/CD pipeline, deployment target.
- **Migration** — Not applicable (greenfield).
- **Operations** — Define monitoring, alerting, backup, and support model.

## Handoff Contract

- **Product / BA** — Functional baseline (FR-001 through FR-004), workflows (3 user journeys), business rules (BR-001, BR-002), scope (in/out/future), confirmed acceptance criteria.
- **UX** — User journey descriptions, web platform confirmed, accessibility target (open), experience constraints (open).
- **Architecture** — Architecture drivers (persistence, web interface, API-first inference), quality attributes (NFR table), constraints (greenfield, CRUD, no auth, title-only, shared access), open decisions (DEC-004, DEC-005), data and integration needs.
- **Security** — Security requirements (SEC-001 through SEC-005), data sensitivity confirmed (personal/internal), no authentication needed.
- **Developer** — Confirmed CRUD behavior, engineering constraints (Git), title-only data model, no authentication, Definition of Done (open).
- **QA** — Traceable acceptance criteria (confirmed, per FR table), test levels (recommended), environments (open), test data (open), measurable NFRs (recommended).
- **DevOps** — Environments (open), deployment constraints (open), CI/CD (open), rollback (open), observability (recommended), recovery (open), operational expectations (open).
- **Operations** — Service objectives (open), ownership (open), monitoring (recommended), runbooks (open), support (open), backup (open), recovery (open), handover needs (open).


