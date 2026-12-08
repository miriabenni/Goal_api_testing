# Deployment Plan — Goal App CRUD

## Environment Ladder

| Environment | Priority | Target | Production? |
| --- | --- | --- | --- |
| dev | lowest | Docker Compose (local) | No |
| staging | medium | Docker Compose (local) | No |
| production | highest | Docker Compose (local) | Yes |

Each environment runs its own independent Docker Compose stack on its own machine. The stacks are identical in structure; they differ only in base URL and scale.

## Approval Policy

**final-only** — only the production deployment is gated.

- **dev:** deploys automatically after the build succeeds
- **staging:** deploys automatically after dev passes its health check
- **production:** requires human approval before deployment starts

This is the `final-only` policy from the InCode baseline. The approver is the person who requested this work, as recorded at the Analysis gate.

## Rollout Strategy

**recreate** — stop old containers, start new ones.

Docker Compose does not provide traffic-split or rolling-update capabilities. The deployment sequence is:

1. Pull the new Docker images for both frontend and backend
2. Stop the running containers: `docker compose stop`
3. Remove the old containers: `docker compose rm -f`
4. Start the new containers: `docker compose up -d`
5. Wait for the health endpoint (`/health`) to respond `200`
6. Mark the environment as deployed

The downtime window is typically 5–15 seconds (time to pull images and start containers). No existing users are affected at this stage (greenfield, no prior deployment).

**What this requires of the application:**
- The Flask backend exposes a `/health` endpoint that responds `200 OK` when the server is running and the database is accessible.
- The React frontend is static; nginx serves it immediately on container start.
- The SQLite database is on a Docker volume — it persists across container recreate.

## Per-Environment Configuration

### dev

- **Entry point:** `http://localhost:8080` (or host-assigned hostname)
- **Scale:** 1 instance (1 frontend + 1 backend container)
- **Configuration:** development-mode Flask (debug enabled, auto-reload)
- **Secrets:** none (no authentication)

### staging

- **Entry point:** `http://localhost:8080` (or host-assigned hostname)
- **Scale:** 1 instance
- **Configuration:** production-mode Flask (debug disabled)
- **Secrets:** none

### production

- **Entry point:** TBD — host-assigned hostname or custom domain (see Open Questions in TDD)
- **Scale:** 1 instance
- **Configuration:** production-mode Flask, TLS enabled (nginx-level certificate)
- **Secrets:** none (no authentication). TLS certificate, if custom domain is used.

## Access Handoff

When the build is deployed, the following are handed to the user:

- **Entry point:** the base URL of the deployed environment (e.g., `http://<host>:8080` for dev/staging, custom domain for production)
- **Demo account:** none — the app has no authentication. The user opens the URL in a browser and starts using it immediately.
- **Admin/dashboard surfaces:** none — the app is a simple CRUD interface with no admin panel.
- **Health endpoint:** `GET /health` on the backend (accessible at `http://<host>:5000/health` from the host; the frontend container proxies it).
- **User-facing guide:** the TDD at `docs/design/goal-app.md` serves as the deployment and usage reference. A separate runbook is not produced for this scope.

## Member Deploy Order

Not applicable — this is a single-repository project. The Docker Compose file deploys both frontend and backend together, with `depends_on` ensuring the backend starts before the frontend.

## Preconditions

Before the first deployment can run, the following must be in place:

1. **Docker Engine** — installed and running on each target machine (dev, staging, production). Docker Compose v2 (`docker compose` CLI) is required.
2. **Docker login** — if images are stored in a private registry, the host must be authenticated. For the initial deployment, images may be built locally.
3. **Network access** — the host's firewall must allow incoming connections on port 80 (or the chosen port). If TLS is used, port 443 must also be open.
4. **DNS (production only, if custom domain)** — a DNS record pointing the custom domain to the production machine's IP address.
5. **TLS certificate (production only, if TLS)** — a valid certificate for the production hostname. Can be obtained via Let's Encrypt or a commercial CA.

**This pipeline never handles credentials, certificates, or DNS itself.** These are the human's responsibility to provision before starting the run. IRIS deploys Docker containers; it does not create cloud accounts, register domains, or install certificates.

## Deployment Records

IRIS writes a deployment record for each environment at `docs/deploy/<run-id>-<env>.md` after the deployment completes. Each record captures: the environment name, the image tags deployed, the deployment time, the health check result, and the approver (for production).
