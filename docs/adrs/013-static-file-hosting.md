# 013. Static File Hosting — Deployment Strategy

## Status
Accepted

## Context

The app produces static HTML, CSS, and JavaScript files with zero runtime dependencies. The requirements state: "Any static file hosting: local file system, personal web server, GitHub Pages, Netlify, Vercel, or similar. No specific provider mandated."

The deployment decision affects:
- Where the app is served from (URL the user opens)
- Who deploys it (IRIS or the user)
- Whether TLS/HTTPS is available
- Operational overhead (DNS, certificates, CI/CD)

The InCode governance policy requires ADRs for deployment-topology decisions (`boundary-decision-requires-adr`).

Because the app is purely static with no server component, deployment is reduced to: copy files to a serving location. There is no container orchestration, no database provisioning, no runtime configuration, and no health check endpoint to expose.

## Decision

Use **manual deployment** — the user copies the static files to their chosen hosting location. IRIS does not automate deployment because:
1. The deployment target is unspecified (user's choice)
2. The deployment step is trivial (copy files)
3. No IRIS deployment infrastructure (Docker, cloud, CI/CD) is needed or justified

The user may choose any of:
- **Local file system** — open `index.html` directly from disk (`file://` protocol)
- **Personal web server** — copy to an existing web server's document root
- **GitHub Pages** — push to a `gh-pages` branch; GitHub serves it on `https://<user>.github.io/<repo>`
- **Netlify** — connect the repository; Netlify builds and deploys on push
- **Vercel** — connect the repository; Vercel builds and deploys on push

The deployment plan at `docs/design/deployment-plan.md` documents the manual deployment process and hosting options in detail.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| IRIS automated deployment (plan mode) | Requires specifying deployment targets, cloud providers, and infrastructure that the user has not chosen. Overkill for static files. |
| Docker Compose deployment | Adds container overhead for static file serving. The previous run's direction used this; it is superseded by the new pure-frontend architecture. |
| Cloud platform (AWS S3 + CloudFront) | Requires AWS account, billing setup, DNS configuration — significant overhead for a personal app |
| Self-hosted nginx container | Same as Docker Compose — adds unnecessary infrastructure for static files |

## Consequences

**Easier:**
- Zero deployment infrastructure to manage
- The user chooses their own hosting, on their own timeline
- No CI/CD pipeline to configure or maintain
- No environment promotion ladder (dev → staging → production) needed
- The app works from a local file system — no hosting required at all

**Harder:**
- IRIS cannot auto-deploy — the build stage ends with static files on disk
- The user must handle deployment themselves
- No automated health checks after deployment
- No rollback automation (rebuild and re-deploy if needed)
- TLS depends on the chosen hosting (local `file://` has no HTTPS; GitHub Pages provides it)

The trade-off is accepted because the deployment complexity of automated pipelines does not justify the triviality of copying static files. The user who started this run is a single developer — they can deploy a few HTML/CSS/JS files without a pipeline.

## Related
- Requirement(s): Deployment section, DEC-001 (infrastructure choice)
- Supersedes: ADR-004 (Docker Compose deployment), ADR-001 (Python Flask backend), ADR-006 (Flask backend for user goals)
