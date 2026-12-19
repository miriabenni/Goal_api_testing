# 010. Vanilla HTML/CSS/JS — Frontend Framework

## Status
Proposed

## Context

The requirements baseline (DEC-001) leaves the frontend technology "Open for architecture decision". The app is a pure client-side web application with four screens (auth, goal list, create/edit form, delete confirmation) and simple CRUD logic. The decision affects bundle size, build complexity, developer velocity, and long-term maintainability.

The app's complexity is intentionally minimal:
- No component library needed (3–4 simple views)
- No state management framework needed (single list, one active session)
- No routing framework needed (client-side view toggle)
- No API layer to call (localStorage only)

## Decision

Use **vanilla HTML5, CSS3, and JavaScript (ES2020+)** — no framework, no build toolchain, no package manager.

The source files (index.html, styles.css, app.js) are directly deployable static artifacts. No transpilation, bundling, or build step is required.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| React | Adds node_modules, build toolchain (webpack/vite), JSX compilation, and ~42 KB gzipped runtime — all overhead for a 4-view CRUD app with no component reuse |
| Vue | Similar to React in build complexity; ~33 KB gzipped runtime. No framework benefit for this scope |
| Svelte | Compiles to vanilla JS at build time (no runtime overhead), but still requires node_modules, a build step, and the Svelte compiler. The build step is the primary cost |
| Angular | Significantly heavier (~140 KB gzipped), requires TypeScript by default, dependency injection, and module system — all overkill |
| Preact | Smaller React alternative (~3 KB gzipped), but still requires build toolchain and JSX. The savings vs. full React do not justify the build complexity |

## Consequences

**Easier:**
- Zero dependency management — no `npm install`, no `package.json` lockfile drift
- Source files are production artifacts — no build step to fail or misconfigure
- Smaller deployed size — no framework runtime, just the app's own CSS and JS
- Faster developer start — open index.html in browser, no dev server needed (optional for convenience)
- Easier debugging — no virtual DOM, no framework abstractions; standard browser DevTools inspect real DOM

**Harder:**
- No component model — views are managed via manual DOM manipulation
- No reactive state — UI updates require explicit DOM re-rendering
- Smaller ecosystem — no framework-specific libraries or plugins (not needed for this scope)
- Slightly more verbose DOM code — `document.createElement`, `addEventListener`, etc.

The trade-off is accepted because the app's complexity is low enough that framework benefits do not materialize, and the simplicity of vanilla JS is a genuine advantage for this scale.

## Related
- Requirement(s): DEC-001
- Supersedes: ADR-003 (React frontend), ADR-008 (React frontend for user goals)
