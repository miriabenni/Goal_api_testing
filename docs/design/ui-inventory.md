# UI Inventory — Goals App

## Source
Generated mockups: docs/design/mockup/sign-in.html, docs/design/mockup/goal-list.html, docs/design/mockup/create-goal.html, docs/design/mockup/delete-confirmation.html

## Navigation Model

The app is a single-page application with client-side hash-based navigation. No page reloads occur between views.

| View | Route | Auth required |
| --- | --- | --- |
| Sign-in / Setup | #/auth | No (entry point) |
| Goal list | #/goals | Yes |
| Create goal | #/create | Yes |
| Edit goal | #/edit/:id | Yes |
| Delete confirmation | N/A (modal overlay on #/goals) | Yes |

**Entry point:** #/auth — shown on first load or when no active session exists.
**Back behaviour:** Browser back returns to #/auth from any authenticated view.
**Auth boundary:** #/auth is the only public route; all other routes redirect to #/auth when unauthenticated.
**Session:** Active session stored in sessionStorage; cleared on tab close. User re-authenticates on each new tab.

## Screens

### SCR-1 — Sign-in / Setup
- **Route:** #/auth
- **Purpose:** Authenticate existing users or set up a new local account (username or PIN)
- **Source reference:** docs/design/mockup/sign-in.html
- **Components:** CMP-2, CMP-3
- **States:**
  - **Default:** Shows toggle (username/PIN) and input field
  - **First-time:** Shows setup form with confirmation step
  - **Return:** Shows login form
  - **Error:** Invalid credentials — inline message below input
- **Collection controls:** Not applicable
- **Data:** Reads auth:* keys for existing account detection; writes auth:<userKey> and session:active on success

### SCR-2 — Goal list
- **Route:** #/goals
- **Purpose:** Display all goals for the current authenticated user with edit and delete actions
- **Source reference:** docs/design/mockup/goal-list.html
- **Components:** CMP-1, CMP-4, CMP-5
- **States:**
  - **Default:** Renders goal cards in creation order
  - **Empty:** "No goals yet" message with link to create first goal
  - **Loading:** Brief skeleton during initial render (< 200ms per NFR-PERF-002)
  - **Error:** "Could not load goals" with retry option
- **Collection controls:** Not applicable (client-side list, expected volume < 200 goals, no paging needed)
- **Data:** Reads goals:<userKey> from localStorage; writes on edit/delete

### SCR-3 — Create goal form
- **Route:** #/create
- **Purpose:** Add a new goal with a title (the only goal field per BR-001)
- **Source reference:** docs/design/mockup/create-goal.html
- **Components:** CMP-1, CMP-6
- **States:**
  - **Default:** Empty title input with submit button
  - **Validation error:** Inline message below input field
  - **Success:** Goal created, navigate to #/goals
- **Collection controls:** Not applicable
- **Data:** Writes new Goal object to goals:<userKey> in localStorage

### SCR-4 — Edit goal form
- **Route:** #/edit/:id
- **Purpose:** Change the title of an existing goal
- **Source reference:** Inline in docs/design/mockup/goal-list.html (triggered from goal card)
- **Components:** CMP-1, CMP-6
- **States:**
  - **Default:** Title input pre-filled with current goal title
  - **Validation error:** Inline message below input field
  - **Success:** Title updated, navigate back to #/goals
- **Collection controls:** Not applicable
- **Data:** Reads and updates one Goal in goals:<userKey> in localStorage

### SCR-5 — Delete confirmation
- **Route:** N/A (modal overlay)
- **Purpose:** Confirm permanent deletion of a goal before removal
- **Source reference:** docs/design/mockup/delete-confirmation.html
- **Components:** CMP-1, CMP-7
- **States:**
  - **Default:** Shows goal title in confirmation message, Cancel and Delete buttons
  - **Confirmed:** Goal removed, overlay closes, list updates
  - **Cancelled:** Overlay closes, goal unchanged
- **Collection controls:** Not applicable
- **Data:** Removes one Goal from goals:<userKey> in localStorage

## Components

### CMP-1 — App Header
- **Used on:** SCR-2, SCR-3, SCR-4, SCR-5
- **Variants:** None
- **States:** default, with active user indicator
- **Source reference:** Inline in mockup files

### CMP-2 — Username/PIN Toggle
- **Used on:** SCR-1
- **Variants:** username mode, PIN mode
- **States:** default, selected
- **Source reference:** docs/design/mockup/sign-in.html

### CMP-3 — Auth Input Form
- **Used on:** SCR-1
- **Variants:** username input (text), PIN input (password with digit mask)
- **States:** default, focus, error, disabled
- **Source reference:** docs/design/mockup/sign-in.html

### CMP-4 — Goal Card
- **Used on:** SCR-2
- **Variants:** default
- **States:** default, hover, focus (keyboard), with edit button, with delete button
- **Source reference:** docs/design/mockup/goal-list.html

### CMP-5 — Add Goal Button
- **Used on:** SCR-2
- **Variants:** primary (accent fill)
- **States:** default, hover, focus, active
- **Source reference:** docs/design/mockup/goal-list.html

### CMP-6 — Goal Title Form
- **Used on:** SCR-3, SCR-4
- **Variants:** create mode (empty input), edit mode (pre-filled input)
- **States:** default, focus, error, disabled (during submission)
- **Source reference:** docs/design/mockup/create-goal.html

### CMP-7 — Confirmation Dialog
- **Used on:** SCR-5
- **Variants:** delete confirmation
- **States:** visible, hidden
- **Source reference:** docs/design/mockup/delete-confirmation.html

## Assets
None supplied.

## Standard-Rules Additions

| Item | Screen | Why it was added |
| --- | --- | --- |
| Empty state treatment | SCR-2 | Requirement recommends empty state (line 186); mockup had none |
| Loading skeleton state | SCR-2 | state-coverage binding requires loading state for data-bearing views |
| Error state with retry | SCR-2 | state-coverage binding requires error state; needed for localStorage read failures |
| Goal title validation (non-empty) | SCR-3, SCR-4 | form-validation binding; input validation recommended per engineering requirements |
| Goal title validation (max 256 chars) | SCR-3, SCR-4 | form-validation binding; TDD specifies 1–256 character limit |
| PIN format validation (4–12 digits) | SCR-1 | form-validation binding; TDD input validation table |
| Username format validation (2–32 alphanumeric) | SCR-1 | form-validation binding; TDD input validation table |
| Inline error placement below input | SCR-1, SCR-3, SCR-4 | form-validation binding; errors must be placed at the field, not as alerts |
| Keyboard focus order and tab sequence | SCR-1 through SCR-5 | accessibility-baseline binding; every screen must state focus order |
| Touch target sizing (≥ 44px) | SCR-2, SCR-5 | accessibility-baseline binding; TDD specifies 44px minimum tap target |
| Focus ring styling | CMP-3, CMP-4, CMP-5, CMP-6 | accessibility-baseline binding; focus state must be visible, not suppressed |
| Logout affordance | CMP-1 | accessibility-baseline + auth boundary; authenticated screens must allow session termination |

## Gaps

| Gap | Description |
| --- | --- |
| Edit goal as separate screen | SCR-4 is triggered inline from SCR-2 via a card action; it is a distinct route (#/edit/:id) but shares the same form component (CMP-6) as SCR-3. No separate mockup was authored for it — the create-goal mockup serves both. |
| No brand logo | Requirement states no brand requirements. App header has no logo — "Goals" text label only. |
