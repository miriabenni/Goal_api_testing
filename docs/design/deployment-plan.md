# Deployment Plan — Goals App (Manual)

## Mode

**manual** — the user deploys the static files to their chosen hosting. IRIS does not automate deployment.

## How This Is Deployed Today

This is a greenfield project. No prior deployment exists.

## What This Change Asks of the Deployer

The build produces three static files:

| File | Purpose |
| --- | --- |
| `index.html` | Application entry point — the page the user opens |
| `styles.css` | Visual styling — linked from `index.html` |
| `app.js` | Application logic — linked from `index.html` |

The deployer must:

1. **Copy all three files** to a single directory on the chosen hosting location. They must be served from the same path so the relative links (`styles.css`, `app.js`) resolve correctly.

2. **Choose a hosting location.** Any of these options work:
   - **Local file system** — open `index.html` directly from disk (`file://` protocol). No server needed.
   - **Personal web server** — copy files to the document root of an existing web server (e.g., Apache, nginx).
   - **GitHub Pages** — push the files to a `gh-pages` branch; GitHub serves them on `https://<user>.github.io/<repo>`.
   - **Netlify** — connect the repository or drag-and-drop the files; Netlify serves them with HTTPS.
   - **Vercel** — connect the repository or drag-and-drop the files; Vercel serves them with HTTPS.

3. **Open the app in a browser** — navigate to the URL where the files are served (or open `index.html` locally).

4. **Complete the first-time setup** — the app prompts for a username or PIN on first load. This creates the user's localStorage data.

No configuration, secrets, environment variables, migrations, or runtime setup is required. The application has no server component, no database, and no external dependencies.

## Data Persistence

All user data is stored in the browser's localStorage. It is tied to the browser profile and hosting origin:

- **Same browser, same origin** — data persists across sessions
- **New browser profile** — no data (each profile has its own localStorage)
- **Different origin** — no data (localStorage is scoped by origin; `file://` and `http://localhost` are different origins)

The deployer should inform end users that:
- Clearing browser data deletes all goals (no recovery)
- Forgetting a PIN permanently locks access to goals stored under that PIN's hash
- Data does not sync across devices or browsers

## Precautions

- The app works from `file://` but localStorage requires a valid origin. Some browsers restrict localStorage on `file://` — if the app does not work from disk, serve it from a local web server instead.
- For shared-device use, ensure each user knows their own credentials. Data isolation relies on localStorage key namespacing within the same browser profile.
