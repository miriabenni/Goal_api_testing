# Goals App — Agent Conventions

## Project

**Goals App** — A lightweight browser-based web app for tracking personal goals with local-only storage and authentication. No server, no cloud, no external dependencies.

## Tech Stack

- **Language:** Vanilla JavaScript (ES2020+)
- **Markup:** Semantic HTML5
- **Styling:** CSS with custom properties (design tokens in `design-system/goals-app/tokens.css`)
- **Storage:** Browser localStorage (goals, auth credentials) and sessionStorage (active session)
- **Build:** None — source files are deployable static artifacts
- **Output:** Exactly 3 deployable files: `index.html`, `styles.css`, `app.js`

## Directory Structure

```
index.html              # Application entry point (single page)
styles.css              # All styles (imports design tokens)
app.js                  # Application logic (single file)
design-system/
  goals-app/
    tokens.css          # Design token contract (imported by styles.css)
docs/
  adrs/                 # Architecture Decision Records (010-014 current)
  decomposition/        # Feature decomposition increments
  design/               # Technical design, UI inventory, mockups
  design/mockup/        # UI mockup HTML files
  requirement/          # Requirements baseline
openspec/               # OpenSpec configuration and specs
```

## Design System

- **Tokens file:** `design-system/goals-app/tokens.css` — CSS custom properties on `:root`
- **Theme entry:** `styles.css` must import tokens as first rule: `@import url('design-system/goals-app/tokens.css');`
- **Style:** Clean minimal monochrome — `#111111` on white, Inter font, 8px radius
- **Color tokens:** `--fg`, `--bg`, `--accent`, `--border`, `--surface`
- **Font tokens:** `--font-display`, `--font-body`, `--text-base`, etc.
- **Spacing tokens:** `--space-1` through `--space-12`
- **Motion tokens:** `--motion-fast`, `--motion-base`, `--ease-standard`
- **Accessibility:** Focus ring via `--focus-ring`, touch targets >= 44px

## Coding Conventions

### JavaScript
- **ES2020+ syntax:** Use `const`/`let`, arrow functions, template literals, optional chaining
- **Modules:** Not required (single `app.js` file) — use top-level functions and IIFE patterns for encapsulation
- **DOM manipulation:** Use `textContent` for rendering user content (never `innerHTML`) to prevent XSS
- **UUID generation:** Use `crypto.randomUUID()` for goal IDs
- **SHA-256 hashing:** Use Web Crypto API (`crypto.subtle.digest`) for PIN hashing
- **No console.log in production:** Use `console.warn` or `console.error` for genuine issues only
- **Input validation:** Validate before storage — title 1-256 chars, PIN 4-12 digits, username 2-32 alphanumeric

### CSS
- **Custom properties:** Reference tokens via `var(--token-name)`, never hardcode values
- **BEM-lite:** Use `component--modifier` and `component__child` naming for components
- **Responsive:** Mobile-first media queries at 768px breakpoint; touch targets >= 44px
- **No CSS framework:** Plain CSS only, no preprocessor

### HTML
- **Semantic elements:** Use `<header>`, `<main>`, `<nav>`, `<form>`, `<button>`, `<input>` appropriately
- **Accessibility:** Include `label` elements for all inputs, `aria-label` where needed
- **Focus order:** Natural DOM order; ensure keyboard navigation works for all interactive elements
- **No inline styles:** All styling via CSS classes

## Data Model

### Goal Object
```javascript
{
  id: string,       // UUID v4 (crypto.randomUUID())
  title: string,    // 1-256 characters
  createdAt: string // ISO 8601 timestamp
}
```

### localStorage Keys
- `goals:<userKey>` — JSON array of Goal objects (per-user isolation)
- `auth:<userKey>` — SHA-256 hash of PIN (or plain username)
- `session:active` — Current userKey (in sessionStorage, clears on tab close)

### userKey
- PIN mode: SHA-256 hash of the PIN
- Username mode: The username itself (case-sensitive)

## Testing

- **Unit tests:** Jest with jsdom, mocking localStorage
- **E2E tests:** Playwright against local dev server
- **Coverage:** All localStorage helpers, auth logic, data isolation, input validation

## Build Commands

- **Run locally:** Open `index.html` in browser (no server needed)
- **Run with server:** `npx serve .` (for hash-based routing)
- **Lint:** `npx eslint app.js` (optional)
- **No build step required** — source files are production artifacts

## Architecture Decisions (Current)

| ADR | Decision |
| --- | --- |
| 010 | Vanilla HTML/CSS/JS — no framework |
| 011 | localStorage with wrapper layer |
| 012 | PIN or username authentication with SHA-256 |
| 013 | Static file hosting, manual deployment |
| 014 | Browser confirm() for delete confirmation |

## Constraints

- **No server, no backend, no API calls** — fully client-side
- **No third-party dependencies** — zero `node_modules` in production
- **No build toolchain** — no webpack, vite, or transpilation
- **No external HTTP requests** — no analytics, no CDN, no telemetry
- **No framework** — vanilla DOM manipulation only
- **Goal is title-only** — no descriptions, dates, categories, or tags
