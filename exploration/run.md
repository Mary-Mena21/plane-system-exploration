# Phase: run

## Service Table

| Service | Framework | Port | Started by |
|---|---|---|---|
| web | React Router v7 (React) | 3000 | `pnpm dev` (turbo → `react-router dev --port 3000`) locally, or `apps/web/Dockerfile.web` in Docker |
| admin | React Router v7 (React) | 3001 | `pnpm dev` (turbo → `react-router dev --port 3001`) locally, or `apps/admin/Dockerfile.admin` in Docker |
| space | React Router v7 (React) | 3002 | `pnpm dev` (turbo → `react-router dev --port 3002`) locally, or `apps/space/Dockerfile.space` in Docker |
| api | Django 4.2 + Django REST Framework | 8000 | `./bin/docker-entrypoint-api.sh` (prod: gunicorn+uvicorn workers) or `docker-entrypoint-api-local.sh` (`manage.py runserver`) |
| worker | Celery 5.4 (shares Django codebase) | — (no HTTP port) | `./bin/docker-entrypoint-worker.sh` → `celery -A plane worker -l info` |
| beat-worker | Celery beat (scheduler) | — (no HTTP port) | `./bin/docker-entrypoint-beat.sh` → `celery -A plane beat -l info` |
| migrator | Django management command | — (run-once, no port) | `./bin/docker-entrypoint-migrator.sh` → `manage.py migrate`, exits after running |
| live | Node.js + Hocuspocus (Yjs realtime collab server) | 3100 | `node --env-file=.env .` (prod) or `tsdown --watch` (dev), via `apps/live/Dockerfile.live` |
| proxy | Caddy 2 (reverse proxy/TLS) | 80 / 443 (mapped from `LISTEN_HTTP_PORT`/`LISTEN_HTTPS_PORT`) | `apps/proxy/Dockerfile.ce`, routes to web/api/space/admin |
| plane-db | PostgreSQL 15.7 (alpine) | 5432 (exposed in local compose only) | `docker-compose` image `postgres:15.7-alpine` |
| plane-redis | Valkey 7.2.11 (Redis-compatible) | 6379 (exposed in local compose only) | `docker-compose` image `valkey/valkey:7.2.11-alpine` |
| plane-mq | RabbitMQ 3.13.6 (management build) | 5672 (internal only, no host mapping in either compose file) | `docker-compose` image `rabbitmq:3.13.6-management-alpine` |
| plane-minio | MinIO (S3-compatible object storage) | 9000 (API), 9090 (console) | `docker-compose` image `minio/minio` |

## Required environment variables (highlights from `.env.example` and `apps/api/.env.example`)

- Database: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
- Redis: `REDIS_HOST`, `REDIS_PORT`
- RabbitMQ: `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `RABBITMQ_VHOST`
- Object storage (MinIO/S3): `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_ENDPOINT_URL`, `AWS_S3_BUCKET_NAME`, `USE_MINIO`, `FILE_SIZE_LIMIT`
- Proxy/TLS: `LISTEN_HTTP_PORT`, `LISTEN_HTTPS_PORT`, `TRUSTED_PROXIES`, `SITE_ADDRESS`, `CERT_EMAIL`, `CERT_ACME_CA`/`CERT_ACME_DNS`
- Live collab service: `PORT` (3100), `API_BASE_URL`, `WEB_BASE_URL`, `LIVE_BASE_URL`, `LIVE_BASE_PATH`, `LIVE_SERVER_SECRET_KEY`, `REDIS_URL`
- Misc: `API_KEY_RATE_LIMIT`, deprecated `OPENAI_API_*`/`GPT_ENGINE`, `DOCKERIZED`

## What this system does

Plane is an open-source project management platform (a self-hostable alternative to tools like Jira/Linear) built as a pnpm/turborepo monorepo. A Django + DRF API backend handles all business logic and persists data in PostgreSQL, offloads background jobs (notifications, exports, integrations) to Celery workers coordinated via RabbitMQ and scheduled by Celery beat, and caches/session-stores through Redis (Valkey). Three separate React Router frontends serve different audiences — `web` (the main app for end users), `admin` (instance administration), and `space` (a public-facing/guest view for shared project pages) — while a dedicated Node.js `live` service powers real-time collaborative rich-text editing using Hocuspocus/Yjs. File uploads are stored in S3-compatible object storage (MinIO locally). In front of all of this, a Caddy-based `proxy` service handles TLS termination and routes incoming traffic to the appropriate internal service.
