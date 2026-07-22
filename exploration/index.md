# Exploration Index — Plane

## Phases

1. **[Run](run.md)** — Inventories every service (web, admin, space, api, worker, beat-worker, migrator, live, proxy, plane-db, plane-redis, plane-mq, plane-minio), its framework, port, and how it's started, plus a plain-English description of the whole system.
   *Most surprising finding:* `plane-mq` (RabbitMQ) has no host port mapping in either compose file — it's reachable only from inside the Docker network, unlike Postgres/Redis/MinIO which are exposed on the host in local dev.

2. **[Map](map.md)** — ASCII + Mermaid architecture diagram showing how the Caddy proxy fans out to web/admin/space/live/api/minio by URL path, and how api/worker/beat-worker share Postgres, Redis, and RabbitMQ.
   *Most surprising finding:* inside Docker, `web`, `admin`, `space`, and `live` all listen on the *same* internal port (3000) — the distinct dev ports (3000/3001/3002/3100) only exist to avoid collisions when running everything on one host outside Docker.

3. **[Map2: api](map2_api.md)** — Internal structure of the `api` service: directory-by-directory responsibilities, top dependencies (Django, DRF, Celery), and a walkthrough of the `Issue` model, `IssueSerializer`, and the `UserEndpoint` vs. `CycleViewSet` handler styles.
   *Most surprising finding:* there are **two parallel API surfaces** in one codebase — `plane/api/` (public, versioned, API-key-authenticated, OpenAPI-documented) and `plane/app/` (internal, used by Plane's own frontends) — with separate serializers and views for largely the same resources.

4. **[Trace: Public REST API — Create Work Item](trace_public_rest_api_issues.md)** — Full request path for `POST .../work-items/`, from URL routing through permission checks, serializer validation, DB writes, and async Celery task publishing.
   *Most surprising finding:* creating a single issue triggers **two separate Celery tasks** (`issue_activity` and `model_activity`) fired off after the HTTP response's data is already prepared — activity-feed and audit-log recording are fully decoupled from the request/response cycle.

5. **[Model](model.md)** — PostgreSQL 15.7 via Django's ORM; a ~70-entity Mermaid ERD covering issues, projects, workspaces, cycles, modules, pages, notifications, integrations, and more, plus one example each of a 1:1, 1:many, and M:M relationship.
   *Most surprising finding:* nearly every model shares the same inherited scaffolding (`id`, `created_at`/`updated_at`, `created_by`/`updated_by`, `deleted_at`, and `workspace`/`project` FKs) via a small stack of abstract base classes — the schema is far more uniform than its size (~70 tables) suggests.

6. **[Conventions: api](conventions_api.md)** — Linting setup for the `api` service: Ruff 0.9.7, configured entirely in `pyproject.toml`, running only in CI (not in the local pre-commit hook).
   *Most surprising finding:* `pyproject.toml` fully configures Ruff plugins for naming conventions, import sorting, docstring style, and complexity limits — but none of those rule codes are actually in the enabled `select` list, so all of that configuration is currently dormant.
