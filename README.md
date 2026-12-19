# Goals App

A lightweight, private browser-based web app for tracking personal goals. Set a local PIN or username to isolate your goals on the device, then create, edit, and delete goals stored entirely in the browser's local storage.

**No server. No cloud. No account. No data leaves your device.**

## Features

- Create, read, update, and delete goals (title only)
- Local PIN or username authentication (PIN hashed via SHA-256)
- Browser localStorage for data persistence across sessions
- Multiple users on the same device have isolated goal stores
- Clean minimal monochrome UI (Inter font, black on white)
- Session stored in sessionStorage — cleared when you close the tab

## Technology

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES2020+)
- **Storage:** Browser localStorage (no server, no database)
- **Auth:** Client-side PIN or username with SHA-256 hashing
- **Build:** None required — source files are deployable static artifacts

## Project Structure

```
├── index.html          # Application entry point
├── styles.css          # All styles (imports design tokens)
├── app.js              # Application logic
├── design-system/
│   └── goals-app/
│       └── tokens.css  # Design token contract
├── docs/
│   ├── adrs/           # Architecture Decision Records
│   ├── decomposition/  # Feature decomposition increments
│   ├── design/         # Technical design, UI inventory, mockups
│   └── requirement/    # Requirements baseline
└── openspec/           # OpenSpec configuration and specs
```

## Running Locally

Open `index.html` directly in your browser (no server required):

```bash
# Or use a local server for hash-based routing:
npx serve .
```

## Deployment

Copy the static files (`index.html`, `styles.css`, `app.js`, `design-system/`) to any hosting location:

- Local file system — open `index.html` from disk
- Personal web server — copy to document root
- GitHub Pages, Netlify, Vercel — push and connect

See `docs/design/deployment-plan.md` for detailed hosting options.

## Known Limitations

- **Data loss on browser clear:** Clearing browser data permanently deletes all goals. This is inherent to the local-only storage model.
- **No PIN recovery:** If you forget your PIN, your goals cannot be recovered. A warning is shown at PIN setup time.
- **Single device:** Goals are stored locally and cannot be synced across devices.
- **No encryption:** Data is stored in plain text in localStorage (acceptable trade-off for a personal app).
