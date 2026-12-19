# ADR-004. Docker Compose Local Deployment Topology

## Status
Superseded by 013-static-file-hosting.md

## Context

The Goal App CRUD needs to be deployed on infrastructure. The approver chose Docker Compose (local) during the Design Direction gate over cloud providers (AWS, Azure, GCP).

The InCode baseline policy's `boundary-decision-requires-adr` rule mandates an ADR for any new deployment-topology decision. Docker Compose on a single machine is a deployment-topology choice.

The deployment mode is `plan` — IRIS will handle the automated deployment. This ADR defines the topology that IRIS deploys against.

Three environments are planned: dev, staging, and production. Each runs its own independent Docker Compose stack on its own machine. The stacks are identical in structure; they differ only in configuration (base URL, scale).

## Decision

Use **Docker Compose on local machines** as the deployment topology.

- **Container orchestration:** Docker Compose (v2, using `docker compose` CLI). One `docker-compose.yml` file defines the two services (frontend nginx, backend Flask) and one volume (app-data for SQLite persistence).
- **Rollout strategy:** Recreate — stop the old containers, start the new ones. There is no traffic-split capability in Docker Compose, so blue-green and canary are not applicable. A brief downtime occurs during the recreate window (a few seconds).
- **Environments:** Three — dev (lowest priority), staging, production (highest priority). Each is a separate Docker Compose stack on a separate machine.
- **Approval policy:** Final-only — production deployment is the only gated step. Dev and staging deploy automatically.
- **Scale:** Single instance per environment (one container pair). No horizontal scaling.

The `docker-compose.yml` structure:

```yaml
services:
  frontend:
    image: goal-app-frontend:${TAG}
    ports:
      - "80:80"
    depends_on:
      - backend
  backend:
    image: goal-app-backend:${TAG}
    volumes:
      - app-data:/data
    environment:
      - DATABASE_URL=sqlite:////data/goals.db
volumes:
  app-data:
```

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Kubernetes (EKS/AKS) | Overkill for a single CRUD app on one machine. Requires a cluster, ingress controller, certificate manager, and ongoing cluster management. |
| AWS ECS | Managed container orchestration. Requires an AWS account, networking setup, and billing. More operational overhead than Docker Compose. |
| Blue-green deployment | Requires two running instances and a router to switch traffic. Docker Compose doesn't provide a router. Not needed for a personal/internal app with no existing users. |
| Canary deployment | Gradual traffic shift. Not applicable to Docker Compose. Overkill for the expected scale. |

## Consequences

- **Easier:** Simple deployment — `docker compose pull && docker compose up -d`. The compose file is the entire deployment specification. No external infrastructure to manage.
- **Harder:** No built-in auto-restart policies, no horizontal scaling, no load balancing. If the machine goes down, the app goes down.
- **Tradeoff accepted:** The approver chose simplicity over operational robustness. For a personal/internal CRUD app, this is proportional.
- **Migration path documented:** If scale or reliability demands it, the application can be migrated to a cloud platform. The Docker images are portable — the same images run on EKS, AKS, or ECS. The main change would be the deployment orchestration (Kubernetes manifests instead of Docker Compose).

## Related

- Requirement(s): None (infrastructure decision)
- Supersedes / Superseded by: None
