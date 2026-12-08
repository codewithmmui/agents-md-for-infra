# AGENTS.md: Docker

## Project
<!-- Edit this section for your repo -->
- Images are built in CI and pushed to the registry; never push from a laptop.

## Hard stops
- Never run `docker push`, `docker system prune`, `docker volume rm` or `docker compose down -v`.
- Never put secrets in `ENV`, `ARG`, build context or image layers. Use build secrets (`RUN --mount=type=secret`).

## Definition of done
```bash
hadolint Dockerfile
docker build -t local/test .
trivy image local/test --severity HIGH,CRITICAL
```

## Conventions
- Multi-stage builds; the final stage uses a slim or distroless base pinned to a version (ideally a digest).
- Run as a non-root `USER`.
- Order layers from least to most frequently changed so caching works; copy dependency manifests before source code.
- Keep `.dockerignore` up to date (`.git`, `node_modules`, `.env`, build output).
- Add a `HEALTHCHECK` for long-running services.
- One process per container.

## When you finish
Report the image size before and after, and any HIGH or CRITICAL vulnerabilities left with the reason.
