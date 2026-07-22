# Phase: map — System Architecture

## ASCII Diagram

```
                                   ┌────────────────────────┐
                                   │        Browser          │
                                   └───────────┬─────────────┘
                                               │ HTTP/HTTPS :80/:443
                                               ▼
                                   ┌────────────────────────┐
                                   │   proxy (Caddy 2)       │
                                   └──┬───┬───┬───┬───┬──────┘
              /*  (default)  ─────────┘   │   │   │   │
              /spaces/*  ──────────────────┘   │   │   │
              /god-mode/*  ────────────────────────┘   │
              /live/* (ws) ─────────────────────────────┘  \
              /api/*, /auth/*, /static/*  ───────────────────\ 
              /{BUCKET}/*  ────────────────────────────────────\
                    │            │            │            │      │
                    ▼            ▼            ▼            ▼      ▼
            ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌─────────┐ ┌────────────┐
            │  web      │ │  space    │ │  admin    │ │  live   │ │ plane-minio│
            │(React     │ │(React     │ │(React     │ │(Node.js │ │  (MinIO,   │
            │ Router)   │ │ Router)   │ │ Router)   │ │Hocuspoc.│ │  S3 :9000) │
            │  :3000    │ │  :3000    │ │  :3000    │ │  :3000) │ │            │
            └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └────┬────┘ └─────┬──────┘
                  │  HTTP (REST calls)         │   WebSocket │            │
                  │  from browser bundle, all  │   (Yjs sync)│            │
                  │  three apps call the API   │             │            │
                  └─────────────┬──────────────┘             │            │
                                ▼                             │            │
                       ┌─────────────────┐  HTTP (auth check) │            │
                       │      api        │◄────────────────────┘            │
                       │ (Django+DRF,    │                                  │
                       │   :8000)        │  S3 API (uploads)                │
                       └───┬───┬───┬─────┴──────────────────────────────────┘
                           │   │   │
             SQL (psycopg) │   │   │ AMQP (task publish)
                           │   │   └───────────────────┐
                           │   │ Redis (cache/session)  │
                           │   ▼                        ▼
                           │ ┌─────────────┐    ┌──────────────┐
                           │ │ plane-redis │    │  plane-mq    │
                           │ │ (Valkey     │    │ (RabbitMQ    │
                           │ │  :6379)     │◄───┤  :5672)      │
                           │ └─────────────┘    └──────┬───────┘
                           │        ▲                  │ AMQP (consume tasks)
                           │        │ Redis (pub/sub,   │
                           │        │ Hocuspocus state)  ├──────────────┐
                           │        │                    ▼              ▼
                           │        │            ┌──────────────┐┌──────────────┐
                           │        └────────────┤   worker     ││ beat-worker  │
                           │                      │  (Celery)    ││ (Celery beat)│
                           │                      └──────┬───────┘└──────┬───────┘
                           │                             │ SQL           │ SQL
                           ▼                             ▼               ▼
                    ┌─────────────────────────────────────────────────────────┐
                    │                   plane-db (PostgreSQL :5432)           │
                    └─────────────────────────────────────────────────────────┘
                                             ▲
                                             │ SQL (migrate, run-once)
                                    ┌────────┴────────┐
                                    │    migrator      │
                                    │ (Django, one-shot)│
                                    └──────────────────┘
```

## Mermaid Diagram

```mermaid
graph LR
    Browser["Browser"] -->|HTTP/HTTPS 80/443| Proxy["proxy (Caddy)"]

    Proxy -->|"HTTP / (default)"| Web["web (React Router) :3000"]
    Proxy -->|"HTTP /spaces/*"| Space["space (React Router) :3000"]
    Proxy -->|"HTTP /god-mode/*"| Admin["admin (React Router) :3000"]
    Proxy -->|"WS /live/*"| Live["live (Node.js/Hocuspocus) :3000"]
    Proxy -->|"HTTP /api/*, /auth/*, /static/*"| Api["api (Django+DRF) :8000"]
    Proxy -->|"HTTP /{bucket}/*"| Minio["plane-minio (MinIO S3) :9000"]

    Web -->|"HTTP REST calls"| Api
    Space -->|"HTTP REST calls"| Api
    Admin -->|"HTTP REST calls"| Api
    Live -->|"HTTP auth check"| Api
    Live -->|"Redis pub/sub, doc persistence"| Redis["plane-redis (Valkey)"]

    Api -->|"SQL"| Db["plane-db (PostgreSQL)"]
    Api -->|"Redis cache/session"| Redis
    Api -->|"AMQP task publish"| Mq["plane-mq (RabbitMQ)"]
    Api -->|"S3 API (uploads)"| Minio

    Mq -->|"AMQP task consume"| Worker["worker (Celery)"]
    Mq -->|"AMQP scheduled tasks"| BeatWorker["beat-worker (Celery beat)"]
    Worker -->|"SQL"| Db
    Worker -->|"Redis cache/results"| Redis
    BeatWorker -->|"SQL (schedule)"| Db

    Migrator["migrator (Django, one-shot)"] -->|"SQL migrate"| Db
```

## Services identified

1. proxy (Caddy reverse proxy)
2. web (React Router frontend)
3. admin (React Router frontend)
4. space (React Router frontend)
5. api (Django + DRF backend)
6. worker (Celery worker)
7. beat-worker (Celery beat scheduler)
8. migrator (Django migration runner, one-shot)
9. live (Node.js/Hocuspocus realtime collaboration server)
10. plane-db (PostgreSQL)
11. plane-redis (Valkey/Redis)
12. plane-mq (RabbitMQ)
13. plane-minio (MinIO S3-compatible storage)

Which service should I explore deeper in Map2 (Service Internals)? Enter a number:
