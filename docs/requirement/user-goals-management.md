# User Goals Management — End-to-End Discovery and Requirements Baseline

## Document Control

| Field | Value |
| --- | --- |
| Title | User Goals Management — End-to-End Discovery and Requirements Baseline |
| Version | 1.0 |
| Status | Final |
| Date | 2026-12-18 |
| Prepared from | Requirement source: `/home/miria/Documents/Goal_api_testing/.iris/runs/user-goals-app-20261218/inputs/requirement.txt` ("build an app where users can add edit or delete their goals"); user answers (Batch 1, 5 answers; Batch 2, 4 answers) provided during elicitation on 2026-12-18 |
| Owners | The person who requested this work |
| Approvers | The person who answers the Analysis gate |

## Run Configuration Answers

| Answer | Value | Status | Source |
| --- | --- | --- | --- |

No run-configuration answers found in source. The requirement source states no `UI Design`, `Deep Review`, `Target`, or deployment-intake values. The Orchestrator will prompt for these at its own step.

## Executive Summary

**Problem:** The requester needs a simple way for a small group to keep track of goals. No existing system or process is described in the source.

**Proposed outcome:** A web application where a small group can create, view, edit, and delete shared goals, with each goal carrying a title, optional description/note, optional due date, and an optional done/not-done status.

**Scope:** In scope is goal CRUD (create, read/list, update, delete) for shared goals in a browser, with no sign-in. Out of scope is anything not needed for that (accounts, integrations, notifications, mobile app, multi-group isolation).

**Major constraints:** Greenfield (no existing codebase, data, or architecture). No authentication; shared access. No sensitive/regulated data. No external integrations. No fixed deadline or budget; scope must stay small and simple. No technology stack mandated.

**Readiness summary:** Ready for Architecture — all mandatory elicitation items are answered (acceptance, approver, stack mandate, integrations, data classification, deadline/budget; brownfield N/A). Remaining gaps are non-blocking and assigned to downstream owners.

## Business Context and Success Measures

- **Business problem / opportunity** — A small group needs a simple shared place to manage goals. The source does not describe a prior process or pain point beyond the need to add, edit, and delete goals. Status: Confirmed (need stated); underlying pain point detail: Open – Non-blocking.
- **Expected outcomes** — The small group can successfully add, edit, and delete goals using the app. Status: Confirmed.
- **Business value / success measures** — Success is judged by practical use: "ready when the small group can use it to add, edit, and delete goals successfully (keep simple)" (Batch 1 Q1). No numeric KPI was requested; acceptance is functional. Status: Confirmed.
- **Budget and timeline** — No fixed deadline or budget. Keep scope small and simple; timing flexible (Batch 2 Q3). Status: Confirmed.
- **Regulatory, legal, geographic, organisational constraints** — No sensitive or regulated data; normal personal notes/goals only; standard protection (Batch 1 Q5). No geographic/contractual constraints stated. Status: Confirmed (no regulated-data constraint); other constraints: Not Applicable.

## Stakeholders, Users, Roles and Personas

- **Product Owner / Requester / Approver (named by user)** — The person who requested this work; they will review and confirm it is ready to use (Batch 2 Q2). Status: Confirmed.
- **Target users** — "Just me or a small group" (Batch 1 Q1). No further persona detail (roles, proficiency, accessibility needs) provided. Status: Confirmed (audience size/type); persona detail: Open – Non-blocking.
- **Administrators** — None identified. No sign-in and no admin role requested. Status: Not Applicable.
- **Decision-makers / stakeholders beyond requester** — None named. The small group uses the app; requester gives final go-ahead. Status: Confirmed.

## Scope

### In Scope

- Create a new goal (title required; optional description/note, due date, done/not-done) (FR-001).
- View / list goals (FR-002).
- Edit an existing goal's fields (FR-003).
- Delete an existing goal (FR-004).
- Mark a goal as done/not done as part of goal data (captured by FR-001/FR-003 field; no separate workflow). (FR-005).
- Web browser access for a small shared group with no sign-in.

### Out of Scope

- User accounts, sign-in, authentication, or per-user privacy/isolation.
- Sharing/permissions beyond "anyone who opens the app can see and manage the same goals".
- Connections to other systems (calendar, email, spreadsheet, other apps).
- Notifications, reminders, or scheduled alerts.
- Goal categories, tags, priorities, sub-goals, dependencies, or attachments.
- Reporting, analytics, dashboards, or export.
- Mobile native application (website/browser only).
- Admin/configuration console.
- Audit history / compliance-grade logging (beyond basic operational logs recommended).
- Regulated-data handling, data residency controls, or compliance certification.

### Future Scope

- User accounts and private goals per person.
- Reminders/notifications (e.g., due-date alerts).
- Sharing with selected people or groups.
- Categories, priorities, sub-goals, or richer goal tracking.
- Integrations (calendar, email, import/export).
- Mobile app.

## Current State

Not Applicable — greenfield project. No existing application, data, process, or codebase to reference. The workspace contains only repository/run scaffolding (`.git/`, `.iris/`, `.gitignore`) and the requirement input for this run.

## User Journeys and Business Workflows

- **Journey 1: Add a goal** — A person in the small group opens the web app in a browser, chooses to add a goal, enters a title (required) and optionally a description/note, due date, and done/not-done status, then saves. The new goal appears in the goal list. Status: Confirmed.
- **Journey 2: View goals** — A person opens the web app and sees the shared list of goals, including each goal's title and its available details (description/note, due date, done/not-done). Status: Confirmed.
- **Journey 3: Edit a goal** — A person views the goal list, selects a goal to change, updates one or more fields (title, description/note, due date, done/not-done), and saves. The updated goal is reflected in the list. Status: Confirmed.
- **Journey 4: Delete a goal** — A person views the goal list, chooses to delete a goal, confirms the deletion, and the goal is removed from the list. Status: Confirmed.
- **Journey 5: Mark a goal done/not done** — A person edits a goal (or uses an equivalent control, if designed) to set its done/not-done state and saves; the updated state is visible in the list. Status: Confirmed (field confirmed; interaction pattern is a UX/design choice).

## Functional Requirements

| ID | Requirement | Source | Stakeholder | Journey | Acceptance Criterion | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 | The system shall allow a user to create a goal with a title (required) and optional description/note, due date, and done/not-done status (default not done). | "add" (source); Batch 1 Q3 + Batch 2 Q4 (fields confirmed) | The person who requested this work | Journey 1 | A user can enter a title, optionally enter description/note, due date, and done/not-done, save, and see the new goal in the list with the entered values. | Confirmed |
| FR-002 | The system shall display the shared list of goals to anyone who opens the web app. | inferred (CRUD "Read"; "see and manage the same goals" Batch 1 Q2) | The person who requested this work | Journey 2 | A user opening the app sees all existing goals and their stored fields. | Confirmed |
| FR-003 | The system shall allow a user to edit an existing goal's title, description/note, due date, and done/not-done status. | "edit" (source); Batch 2 Q4 (fields confirmed) | The person who requested this work | Journey 3, Journey 5 | A user can change any of the goal's fields, save, and see the updated values in the list. | Confirmed |
| FR-004 | The system shall allow a user to delete an existing goal. | "delete" (source) | The person who requested this work | Journey 4 | A user can remove a goal and it no longer appears in the list. | Confirmed |
| FR-005 | The system shall support a done/not-done state for a goal, defaulting to not done when not specified. | Batch 1 Q3 + Batch 2 Q4 (field confirmed) | The person who requested this work | Journey 1, Journey 3, Journey 5 | A newly created goal with no done state specified is not done; a user can set it to done or not done and the state is persisted and displayed. | Confirmed |

## Reference Scenarios

None found in source. The requirement is a single sentence ("build an app where users can add edit or delete their goals") and the elicitation answers provided no concrete worked example with named personas, specific input values, or an exact expected result beyond the acceptance statement.

## Business Rules

| ID | Rule | Source | Status |
| --- | --- | --- | --- |
| BR-001 | A goal has exactly these fields: title (required, text), description/note (optional, text), due date (optional, date), done/not-done (optional, boolean; default not done). | Batch 1 Q3 + Batch 2 Q4 (confirmed) | Confirmed |
| BR-002 | Goals are shared: anyone who opens the app can see and manage all goals; there is no per-user ownership or isolation. | Batch 1 Q2 (confirmed) | Confirmed |
| BR-003 | A goal cannot be created without a title. | Inferred from "title (required)" (Batch 2 Q4) | Confirmed |
| BR-004 | Deleting a goal requires an explicit user confirmation before removal. | Inferred (safety against accidental loss); not stated by user | Assumed |
| BR-005 | Editing a goal updates the stored goal; the system does not need to keep edit history. | Inferred (no audit/history requested; keep simple) | Assumed |

## Data Requirements

- **Entity: Goal** — One business entity representing a goal. Status: Confirmed.
- **Goal fields** — `title` (required, text), `description/note` (optional, text), `due_date` (optional, date), `done` (optional, boolean, default not done). Status: Confirmed.
- **System of record** — This application is the system of record for goals it stores (standalone, no integrations). Status: Confirmed.
- **Data ownership / stewardship** — Shared; no per-user owner. The requester is the product owner; no data steward named. Status: Confirmed (shared access); steward: Open – Non-blocking.
- **Data volume / growth** — Small group, small/simple scope; volume expected to be low (tens to low hundreds of goals). No growth target stated. Status: Assumed.
- **Data store type** — Not mandated. A simple durable store suitable for small CRUD workloads is needed; relational or lightweight embedded/document store are viable. Status: Open – Non-blocking (Architect selects).
- **Data retention / deletion** — When a goal is deleted (FR-004), deletion is permanent (hard delete) unless Architect chooses otherwise for safety; no retention/legal-hold requirement stated. Status: Assumed.
- **Backup and restore** — No explicit backup/restore requirement stated. Basic backup appropriate for a small app is recommended. Status: Recommended.
- **Encryption** — No sensitive/regulated data; standard protection (e.g., HTTPS in transit; provider/default at-rest protection where available). Status: Confirmed (classification) / Recommended (specific controls).
- **Data residency / sovereignty** — No regulated data and no residency requirement stated. Status: Not Applicable.
- **Migration / backfill / reconciliation** — None (greenfield, standalone). Status: Not Applicable.
- **Schema evolution / backward compatibility** — No formal requirement stated; keep schema simple. Status: Open – Non-blocking.

## Integration Requirements

- **External system integrations** — None. The app works on its own; no calendar, email, spreadsheet, or other app connections (Batch 2 Q1). Status: Confirmed (none).
- **Integration owners** — Not Applicable (no integrations). Status: Not Applicable.
- **APIs / events / files / webhooks / batch interfaces** — None required. The app may expose internal HTTP APIs for its own web frontend; that is an implementation choice, not an external integration. Status: Not Applicable (external).
- **Third-party services** — None identified. Status: Not Applicable.

## UI/UX and Accessibility Requirements

- **Interface type / channel** — Web application used in a browser (Batch 1 Q4). Status: Confirmed.
- **Supported platforms / devices** — Modern desktop and mobile browsers assumed for a small group; specific browser/device matrix not stated. Status: Assumed.
- **User proficiency / accessibility needs** — Small group, no specific accessibility needs stated. Basic usable/clear UI required; no WCAG level mandated. Status: Open – Non-blocking.
- **Branding / design system** — None stated. Status: Not Applicable.
- **Navigation / information architecture** — Must support viewing the goal list and adding/editing/deleting a goal (Journeys 1-5). Detailed navigation is a UX/design decision. Status: Open – Non-blocking.
- **Form behaviour / validation** — Title is required (BR-003); invalid/missing title must be rejected with a clear message. Other fields optional. Status: Confirmed (title required); detailed validation UX: Open – Non-blocking.
- **Empty / error / loading / confirmation states** — Empty goal list must be understandable; delete requires confirmation (BR-004, assumed); error/loading states needed. Specific designs are UX decisions. Status: Assumed (presence required) / Open – Non-blocking (design).
- **Localisation** — Not stated; single language assumed (content language of users). Date format should be unambiguous. Status: Assumed.
- **Responsive / offline** — Responsive web use is reasonable for browser access; no offline requirement stated. Status: Recommended (responsive) / Not Applicable (offline).

## Security, Privacy and Compliance Requirements

| ID | Requirement | Driver (regulation / policy / risk) | Evidence Needed | Status |
| --- | --- | --- | --- | --- |
| SEC-001 | No user authentication or accounts; the app is open to anyone who can access it and all goals are shared. | Batch 1 Q2 (confirmed product decision) | Design/implementation shows no login; shared data access | Confirmed |
| SEC-002 | No per-user data isolation or role-based access control. | No sign-in, shared goals (Batch 1 Q2) | Data model/API has no user ownership boundaries | Confirmed |
| SEC-003 | Transport-layer encryption (HTTPS/TLS) for all browser-to-app communication in any deployed environment. | Standard protection (Batch 1 Q5); basic security practice | TLS configuration/certificate evidence | Recommended |
| SEC-004 | Data classification is non-sensitive personal notes/goals; no regulated data (no health/financial/regulated categories) is in scope. | Batch 1 Q5 (confirmed) | Requirement baseline record; no regulated-data handling | Confirmed |
| SEC-005 | No privacy/legal compliance regime (e.g., HIPAA, PCI, GDPR-specific program) is mandated by the source. Standard reasonable protection applies. | Batch 1 Q5 (confirmed) | N/A unless scope changes | Confirmed |
| SEC-006 | Input validation for goal fields (title required; reasonable length/format limits) to prevent broken data and basic injection risks. | Basic application security / data integrity | Validation tests; code/review evidence | Recommended |
| SEC-007 | Basic dependency and platform security hygiene (keep dependencies updated, no known-vulnerable defaults). | Standard practice | Dependency scan/build checks | Recommended |

## Non-Functional Requirements

| ID | Metric | Target | Measurement Point | Workload / Condition | Validation Method | Environment | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-PERF-001 | Page/API response time for goal create/edit/delete/list | < 2 s p95 for list/load and < 1 s p95 for save/delete | Browser-observed UI action completion | Small group (1-10 concurrent users), typical goal payload (< 10 KB) | Manual timed check or automated browser/API test | Test/staging or local production-like run | Architect/Dev (propose), Requester (accept) | Recommended |
| NFR-AVAIL-001 | Availability for a small-group app | Best-effort; no uptime SLA required (no deadline/criticality stated) | Application health endpoint / manual check | Normal use | Smoke/health check | Deployed environment | Requester/DevOps | Recommended |
| NFR-RELI-001 | Data durability for saved goals | A successfully saved goal remains stored until explicitly deleted or environment is destroyed | Database/store read-back after save and restart | Normal operation, app restart | Functional test: create, restart/reload, confirm present | Test/staging | Dev | Recommended |
| NFR-SEC-001 | Transport security | HTTPS/TLS enabled for deployed access | Browser/network configuration | All deployed non-local access | Configuration check | Deployed environment | DevOps | Recommended |
| NFR-UX-001 | Core task success (add/edit/delete goal) | Small group can complete add, edit, and delete without assistance | End-to-end user flow | First-time use by small group member | Acceptance walkthrough / usability check | Test or deployed app | Requester | Confirmed (acceptance intent) |
| NFR-MAINT-001 | Code/test maintainability | Automated tests cover goal CRUD happy paths and key validation (missing title) | CI/test run | Each change | Test run passes | CI/local | Dev | Recommended |
| NFR-PORT-001 | Browser compatibility | Works on current versions of major browsers used by the small group (Chrome/Edge/Firefox/Safari latest) | Manual/automated browser check | Default responsive layout | Cross-browser smoke test | Test/staging | Dev/QA | Recommended |
| NFR-ACCESS-001 | Basic accessibility | Keyboard-operable core forms/actions; visible labels; readable contrast (no WCAG level mandated) | UI review | Core CRUD screens | Manual accessibility smoke check | Test/staging | UX/Dev | Recommended |

All NFR targets above except NFR-UX-001 (which reflects the confirmed acceptance intent) are **Recommended** defaults for a small, simple, non-regulated CRUD app. They have not been numerically confirmed by the requester and should be adjusted if expectations differ.

## Architecture-Driving Requirements and Constraints

- **CRUD web application** — The system must support create, read/list, update, and delete of goals through a web browser (FR-001..FR-004, Batch 1 Q4). Status: Confirmed.
- **Shared, no-auth access** — No sign-in; anyone who opens the app can see and manage the same goals (Batch 1 Q2). Architecture must not assume per-user identity or isolation. Status: Confirmed.
- **Simple goal data model** — One Goal entity with title required, description/note optional, due date optional, done/not-done optional defaulting to not done (BR-001). Status: Confirmed.
- **Standalone system** — No external integrations (Batch 2 Q1). Status: Confirmed.
- **Greenfield, small/simple scope** — No existing codebase/stack mandate; no fixed deadline/budget; keep scope small (Batch 1 Q4, Batch 2 Q3). Status: Confirmed.
- **No sensitive/regulated data** — Standard protection only; no compliance-driven architecture constraints stated (Batch 1 Q5). Status: Confirmed.
- **Durable persistence required** — Goals must remain available after page reload and normal restart until deleted (implied by CRUD/manage goals). Status: Confirmed.
- **No real-time, multi-tenancy, or offline requirement** — Not stated and not implied by scope. Status: Not Applicable.

## Technology Constraints, Preferences and Open Selections

| Area | Item | Tech Status | Driver / Rationale | Decision Owner |
| --- | --- | --- | --- | --- |
| Frontend | Web UI framework/approach | Open for architecture decision | No technology mandated; website (browser) confirmed (Batch 1 Q4) | Architect |
| Backend | Application/runtime framework | Open for architecture decision | No technology mandated (Batch 1 Q4); small CRUD app | Architect |
| Data stores | Goal persistence store (relational / embedded / document) | Open for architecture decision | No mandate; small shared dataset; durable CRUD needed | Architect |
| Integration | External integrations | Not Applicable | Standalone confirmed (Batch 2 Q1) | N/A |
| Infrastructure | Hosting/runtime platform | Open for architecture decision | No mandate; small group web app | DevOps / Architect |
| Third-party products | None | Not Applicable | No integrations or third-party products requested | N/A |
| Authentication | Identity/auth provider | Not Applicable | No sign-in required (Batch 1 Q2) | N/A |

## Environment and Infrastructure Requirements

- **Target environment** — A web-accessible deployment suitable for a small group (or local run) is needed; specific cloud/provider not mandated. Status: Open – Non-blocking.
- **Environments** — At minimum a local development environment and one deployable/test environment are recommended; formal dev/test/staging/prod separation not required by source. Status: Recommended.
- **Environment parity** — Not required beyond basic consistency for a small app. Status: Not Applicable.
- **Network / DNS / certificates / ingress** — HTTPS for deployed access recommended (SEC-003). Specific DNS/ingress not stated. Status: Recommended.
- **Infrastructure as code** — Not required by source; optional. Status: Open – Non-blocking.
- **Secrets management** — No external integrations or auth secrets identified; any app secrets (if introduced) must not be committed. Status: Recommended.
- **Access control / privileged access** — No operational access model stated. Status: Open – Non-blocking.
- **Cost limits** — No fixed budget stated; keep simple/low-cost. Status: Confirmed (no fixed budget) / Recommended (low-cost).

## Engineering and Quality Requirements

- **Source control** — Git repository is already initialized in the workspace. Status: Confirmed.
- **Branching / PR strategy** — Not stated. Status: Open – Non-blocking.
- **Coding standards / linting** — Not stated; use standard conventions for chosen stack. Status: Recommended.
- **Testing expectations** — Automated tests for CRUD happy paths and key validation (missing title) recommended (NFR-MAINT-001). Status: Recommended.
- **Test data strategy** — Simple fixture/seed goals sufficient for a small app. Status: Recommended.
- **CI/CD** — Not stated; basic CI running tests is recommended. Status: Recommended.
- **Code review / quality gates** — Not stated. Status: Open – Non-blocking.
- **Documentation** — Minimal README/run instructions recommended. Status: Recommended.
- **Definition of Ready / Definition of Done** — DoD: the four CRUD operations work for the small group per acceptance criteria (FR-001..FR-005, NFR-UX-001); tests pass. Formal DoR/DoD process not stated. Status: Recommended.

## Testing and Acceptance Strategy

- **Acceptance owner** — The person who requested this work reviews and confirms readiness (Batch 2 Q2). Status: Confirmed.
- **Acceptance criteria** — Ready when the small group can use it to add, edit, and delete goals successfully (keep simple) (Batch 1 Q1). FR-001..FR-005 provide traceable criteria. Status: Confirmed.
- **Required test levels** — Unit/component tests for goal logic/validation and end-to-end or integration test for CRUD flows recommended. Status: Recommended.
- **Test environment** — Local or deployed test environment with browser access. Status: Recommended.
- **Test data** — Sample goals covering: title only; all fields populated; done=true; missing title (validation). Status: Recommended.
- **Non-functional validation** — Basic performance/responsiveness smoke check; HTTPS check if deployed (per NFRs). Status: Recommended.
- **Security/compliance validation** — No regulated-data compliance testing required; basic input validation and dependency hygiene checks recommended. Status: Recommended.
- **Defect severity / entry-exit criteria** — Not formally stated; exit when acceptance criteria pass and no blocking defects remain. Status: Recommended.

## Delivery, Release and Deployment Requirements

- **Deployment strategy** — Not stated. Simple deploy/recreate is sufficient for a small greenfield app with no existing users/data migration. Status: Recommended.
- **Release approval / change management** — The person who requested this work gives final go-ahead (Batch 2 Q2). Status: Confirmed.
- **CI/CD automation** — Recommended but not mandated. Status: Recommended.
- **Rollback / roll-forward** — No complex rollback required; redeploy previous version or fix forward. No data migration rollback constraints identified. Status: Recommended.
- **Database migration strategy** — Not Applicable for initial delivery (greenfield). Future schema changes should be handled by chosen stack's migration approach. Status: Not Applicable.
- **Go-live / hypercare** — Informal: requester/small group confirms it works. No formal hypercare. Status: Recommended.

## Migration and Rollout Requirements

- **Migration scope** — Not Applicable. Greenfield standalone app; no existing system, no data to migrate, no users to migrate. Status: Not Applicable.
- **Cutover / coexistence / parallel run** — Not Applicable. Status: Not Applicable.
- **Decommissioning** — Not Applicable. Status: Not Applicable.

## Operations and Support Requirements

- **Service / operational owner** — Not named. Requester is product owner; operational ownership not assigned. Status: Open – Non-blocking.
- **Support model / hours** — Not stated; best-effort for a small personal/small-group app. Status: Assumed.
- **Monitoring / alerting** — Not required by source; basic health check/logging recommended if deployed. Status: Recommended.
- **Logging** — Basic application/error logs recommended for debugging. Status: Recommended.
- **Backup / restore** — Basic backup recommended if deployed with persistent data (see Data Requirements). Status: Recommended.
- **Runbooks / operational documentation** — Minimal run/start/deploy instructions recommended. Status: Recommended.
- **SLOs / SLAs** — None required. Status: Not Applicable.

## Traceability Matrix

| Requirement ID | Source | Stakeholder / Owner | Acceptance Criterion | Validation Method | Status |
| --- | --- | --- | --- | --- | --- |
| FR-001 | "add" (source); Batch 1 Q3; Batch 2 Q4 | The person who requested this work | User can create goal with required title and optional fields; goal appears in list with entered values | Functional/UI test: create goal and verify list | Confirmed |
| FR-002 | Inferred CRUD Read; Batch 1 Q2 | The person who requested this work | User opening app sees all existing shared goals and stored fields | Functional/UI test: load app with existing goals | Confirmed |
| FR-003 | "edit" (source); Batch 2 Q4 | The person who requested this work | User can edit any goal field, save, and see updated values | Functional/UI test: edit each field and verify | Confirmed |
| FR-004 | "delete" (source) | The person who requested this work | User can delete a goal; it no longer appears in list | Functional/UI test: delete and verify removal | Confirmed |
| FR-005 | Batch 1 Q3; Batch 2 Q4 | The person who requested this work | New goal defaults to not done; done/not-done can be changed and persists | Functional test: create default, toggle done, reload | Confirmed |
| SEC-001 | Batch 1 Q2 | The person who requested this work | No login required; shared access works | Manual check: open app without sign-in | Confirmed |
| SEC-004 | Batch 1 Q5 | The person who requested this work | No regulated-data handling present | Baseline review; design review | Confirmed |
| NFR-UX-001 | Batch 1 Q1 | The person who requested this work | Small group can add, edit, delete goals successfully | Acceptance walkthrough by requester/small group | Confirmed |

## Decision Register

| ID | Decision Required | Context and Constraints | Options | Recommendation | Owner | Decision Deadline | Status | Downstream Impact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Authentication / access model | "users" can add/edit/delete goals; requester clarified access | No sign-in, shared; Sign-in, private; Sign-in with sharing | No sign-in, shared (selected) | The person who requested this work | Before Design | Confirmed | No auth/identity components; shared data model; simpler security |
| DEC-002 | Goal data model (fields) | Source says "goals" only; user gave direction and confirmed proposed set | Title only; Title + description/due date/done (selected); Richer model | Title + description/note (optional) + due date (optional) + done/not-done (optional, default not done) | The person who requested this work | Before Design | Confirmed | UI form/list, API/schema, validation, tests |
| DEC-003 | Interface / platform | "app" unspecified | Web app (browser); Mobile app; Desktop; API only | Web app (selected) | The person who requested this work | Before Design | Confirmed | Web frontend, browser testing, deployment |
| DEC-004 | Technology stack | No stack mandated; no preference stated | Any appropriate web stack chosen by Architect | Architect selects simple stack fit for small CRUD web app | Architect | During Design | Open – Non-blocking | Implementation, build, deployment toolchain |
| DEC-005 | Delete behavior | "delete" stated; safety behavior not specified | Hard delete with confirmation; Soft delete/trash; Hard delete no confirmation | Hard delete with confirmation (safest simple default) | Architect / Requester | During Design | Recommended | UI confirmation, data handling, recovery expectations |
| DEC-006 | Hosting / deployment target | No hosting mandated; small group web app | Local/self-hosted; Simple cloud hosting; Managed PaaS | Simple low-cost hosting or local run appropriate for small group | DevOps / Architect | During Design/Build | Open – Non-blocking | Deployment, HTTPS, ops |
| DEC-007 | Data store | Durable persistence needed; no mandate | Embedded/simple DB (e.g., SQLite); Managed relational DB; Document store | Architect selects based on simplicity and deployment choice | Architect | During Design | Open – Non-blocking | Schema, migrations, backup, deployment |

## Assumption Register

| ID | Assumption | Reason | Validation Owner | Validation Deadline | Impact if Incorrect |
| --- | --- | --- | --- | --- | --- |
| ASM-001 | The small group will access the app via modern web browsers. | Web app confirmed; browser matrix not specified. | Architect / UX | During Design | May need specific browser support or fallback |
| ASM-002 | Goal volume is low (tens to low hundreds) and concurrency is small (1-10 users). | "Small group", "keep simple" (Batch 1 Q1, Batch 2 Q3). | Requester | Before release | May require performance/scaling changes |
| ASM-003 | Delete is permanent but requires user confirmation. | Safety default; delete behavior not specified. | Requester | During Design | Could require undo/trash feature |
| ASM-004 | No edit history/audit trail is required. | No audit requirement stated; keep simple. | Requester | Before release | Would require history model and UI |
| ASM-005 | A single shared goal list (no grouping/projects) is sufficient. | No grouping requested; keep simple. | Requester | Before release | Would require data model and UI changes |
| ASM-006 | "Done/not done" is a simple boolean status (not a multi-stage workflow). | User gave "done/not-done" example; no workflow stated. | Requester | During Design | Would require status model/workflow |

## Dependency Register

| ID | Dependency | Type | Owner | Needed By | Status | Impact if Unavailable |
| --- | --- | --- | --- | --- | --- | --- |
| DEP-001 | User answers to Batch 1 and Batch 2 | Human input | The person who requested this work | Analysis baseline | Resolved | N/A — answers received |
| DEP-002 | Technology stack selection | Decision | Architect | Build | Open – Non-blocking | Build cannot start until stack chosen |
| DEP-003 | Hosting/deployment target selection (if deployed) | Decision / infrastructure | DevOps / Architect | Deployment | Open – Non-blocking | App remains local-only until target chosen |
| DEP-004 | Browser access for small group | Environment | Requester / small group | Acceptance | Assumed available | Users cannot access web app |

## Risk Register

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RSK-001 | Scope creep beyond simple CRUD | Medium | Medium | Scope locked to FR-001..FR-005; future items listed explicitly; no fixed budget/deadline reinforces simplicity | Requester / Architect | Active |
| RSK-002 | Shared no-auth access exposes goals to unintended viewers if deployed publicly | Medium | Medium | Confirm deployment is limited to trusted small group/network; document that there is no authentication; add auth later if needed | Requester / DevOps | Active |
| RSK-003 | Accidental deletion causes data loss | Low | Medium | Require delete confirmation (BR-004, assumed); consider simple backup if deployed | Dev / Architect | Active |
| RSK-004 | "A few details" interpreted differently later | Low | Low | Goal fields explicitly confirmed (DEC-002/BR-001) | Requester | Mitigated |
| RSK-005 | No deadline/budget leads to open-ended polishing | Low | Low | Acceptance criterion is clear and minimal (add/edit/delete successfully) | Requester | Mitigated |
| RSK-006 | Vague non-functional expectations cause rework | Low | Low | NFRs recorded as Recommended defaults with measurable targets; requester can adjust | Architect | Mitigated |

## Open Questions

### Blocking

None. All mandatory elicitation items are answered (acceptance, stack mandate, integrations/owners, regulated-data exposure, approver, deadline/budget; brownfield N/A).

### Non-blocking

| # | Question | Owner | Target Stage |
| --- | --- | --- | --- |
| 1 | Which technology stack should be used for this small web CRUD app? | Architect | Design |
| 2 | Where will the app be hosted/run for the small group (local, simple cloud, PaaS)? | DevOps / Architect | Design / Deployment |
| 3 | Should delete be hard-delete with confirmation (recommended) or soft-delete/trash? | Requester / Architect | Design |
| 4 | Which browsers/devices must be supported for the small group? | Requester / UX | Design |
| 5 | Is basic accessibility (keyboard/labels/contrast) sufficient, or is a specific WCAG level required? | Requester / UX | Design |
| 6 | Is any basic backup needed for the deployed environment? | DevOps | Deployment / Operations |
| 7 | Should the goal list have any default sort (e.g., due date, newest first)? | UX / Architect | Design |

## Readiness Assessment

**Overall rating: Ready for Architecture**

The core scope is small and clear: a browser-based shared goal app for a small group with confirmed CRUD behavior and confirmed goal fields (title required; description/note, due date, done/not-done optional). All mandatory elicitation items are answered: no stack mandate, no integrations, no regulated/sensitive data, approver identified (requester), no fixed deadline/budget, and acceptance defined ("ready when the small group can use it to add, edit, and delete goals successfully"). Remaining gaps are non-blocking design/operations choices with named owners.

| Workstream | Ready / Conditional / Blocked | Evidence | Remaining gap | Owner |
| --- | --- | --- | --- | --- |
| Product and business | Ready | Audience, scope, acceptance, approver, no deadline/budget confirmed (Batch 1 Q1, Batch 2 Q2/Q3) | No numeric KPI (not needed for this scope) | Requester |
| UX | Conditional | Web browser confirmed; journeys/fields known | Browser matrix, accessibility level, sort/empty/loading design details | UX / Requester |
| Architecture | Ready | CRUD scope, shared no-auth, standalone, no stack mandate, durable persistence, confirmed data model | Stack and data-store selection | Architect |
| Data | Ready | Goal entity/fields confirmed; shared ownership; low volume assumed | Store type, backup detail | Architect |
| Security | Ready | No auth, no regulated data, standard protection confirmed | HTTPS/deployment hardening details | DevOps / Architect |
| Development | Conditional | Confirmed FRs/BRs/acceptance criteria | Stack selection, coding standards | Architect / Dev |
| QA | Conditional | Traceable acceptance criteria and recommended NFRs defined | Test environment/data setup | QA / Dev |
| Infrastructure and DevOps | Conditional | No mandate; simple deployment expected | Hosting target, HTTPS, backup | DevOps |
| Migration | Ready | Not Applicable (greenfield, standalone) | None | N/A |
| Operations | Conditional | Small-group best-effort context known | Operational owner, monitoring/backup if deployed | DevOps / Requester |

## Delivery Workstreams and Todo List

- **Business analysis** — Baseline confirmed; manage scope to FR-001..FR-005 and keep simple.
- **UX** — Design simple web screens for goal list, add/edit form, delete confirmation, and done/not-done state.
- **Architecture** — Select simple stack and persistence; define small API/data model for shared goals.
- **Security** — Apply standard protections (HTTPS, input validation, dependency hygiene); no auth.
- **Data** — Implement Goal schema (title, description/note, due date, done) with durable storage.
- **Development** — Build CRUD web app and tests.
- **Testing** — Verify CRUD acceptance walkthrough and key validation/NFR smoke checks.
- **DevOps** — Set up local/dev run, optional simple deployment, basic CI.
- **Migration** — Not applicable.
- **Operations** — Provide minimal run/deploy notes; basic backup/logging if deployed.

## Handoff Contract

- **Product / BA** — Functional baseline (FR-001..FR-005), workflows (Journeys 1-5), business rules (BR-001..BR-005), scope (in/out/future), acceptance criteria ("small group can add, edit, and delete goals successfully").
- **UX** — Small-group shared web-browser context, confirmed goal fields, journeys, required/optional fields, delete-confirmation assumption, accessibility/empty/error/loading as design tasks.
- **Architect** — Architecture drivers (shared no-auth web CRUD, standalone, durable persistence, simple data model), NFRs (recommended), constraints (no stack mandate, no integrations, no regulated data), open decisions (DEC-004..DEC-007).
- **Security** — Security/privacy requirements (SEC-001..SEC-007), confirmed non-regulated data classification, no auth/no isolation by decision, standard-protection expectation.
- **Developer** — Confirmed CRUD behaviour and data model, validation rule (title required), default done=false, acceptance/DoD expectations, engineering constraints (git; tests recommended).
- **QA** — Traceable acceptance criteria (FR table + NFR-UX-001), recommended test levels/data, measurable NFR targets (recommended), test environment expectations.
- **DevOps** — Environment/deployment recommendations, HTTPS expectation, no mandated platform, simple rollback, basic logging/backup recommendations.
- **Operations** — Best-effort support context, no SLA/SLO required, minimal runbook/backup/logging recommendations, operational owner open.
