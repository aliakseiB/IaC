# Phase 2 – Containerize

## Goal
Run api, worker and Temporal together with Docker Compose.

## Topics
- Multi-stage Dockerfile vs. Jib (no Dockerfile)
- Small, secure images: JRE base or distroless, non-root user, layering for cache
- JVM in containers: memory flags (`-XX:MaxRAMPercentage`), container awareness
- Config via env vars and Spring profiles (Temporal target, namespace, task queue)
- Docker Compose networking, healthchecks, `depends_on`

## Tasks
- [ ] Images for order-api and order-worker
- [ ] `docker-compose.yml` with Temporal (dev server or auto-setup + Postgres), api, worker
- [ ] Externalize config; no hard-coded hosts
- [ ] Actuator health endpoints (needed for k8s probes later)

## Done when
`docker compose up` runs the full flow end to end.

## Open questions
-

## Notes / session summaries
-
