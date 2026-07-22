# Phase: map2 — Service Internals: `api`

`apps/api` is a Django + Django REST Framework project. The Django project package itself lives at `apps/api/plane/`.

## Top-level directories inside `apps/api/plane/`

| Directory | Responsibility |
|---|---|
| `analytics` | Django app for the analytics feature area (chart/report generation registration). |
| `api` | The **public, versioned REST API** — endpoints meant for external API-key consumers and integrations. Documented via `drf-spectacular` (OpenAPI). Contains its own `serializers/`, `views/`, `urls/`. |
| `app` | The **internal application API** — everything the first-party `web`/`admin`/`space` frontends call. This is the larger, more feature-rich surface (workspaces, cycles, modules, issues, notifications, etc.), also split into `serializers/`, `views/`, `urls/`, plus `permissions/` and `middleware/`. |
| `authentication` | Login/signup/SSO flows: OAuth adapters, credential providers, session handling, rate limiting for auth endpoints. |
| `bgtasks` | Celery task definitions — email notifications, data exports, deletions, S3 object copies, cleanup jobs, dummy-data seeding. Consumed by the `worker`/`beat-worker` services. |
| `db` | The data layer: all Django ORM models (`models/`), migrations (`migrations/`), model mixins, and management commands (`manage.py` subcommands). This is the single source of truth for the database schema. |
| `license` | Self-hosted "instance" licensing/edition feature — its own API, models, migrations, and background tasks (registering the instance, checking license state). |
| `middleware` | Cross-cutting HTTP middleware: DB read/write routing, request logging, request-body size limiting. |
| `seeds` | Static seed data (e.g. fixtures) used to populate a fresh instance. |
| `settings` | Django settings split by environment: `common.py`, `local.py`, `production.py`, `test.py`, plus dedicated `redis.py`, `storage.py`, `openapi.py` modules. |
| `space` | Backend support for the `space` frontend (public/guest-facing shared views: deploy boards, public issue boards) — own `serializer/`, `views/`, `urls/`. |
| `static` | Static assets served directly (CSS/JS/logos), plus `humans.txt`. |
| `throttles` | Custom DRF throttle classes (e.g. `asset.py` for upload rate limiting). |
| `utils` | Shared helper code: caching helpers, analytics event/plot builders, color utilities, content validation, constants. |
| `web` | A minimal Django app (`urls.py`/`views.py`) — likely serves the root HTML shell / catch-all for the frontend or health/version endpoints. |

## Dependency manifest (`requirements/base.txt`)

Three most important dependencies:

1. **Django (4.2.30)** — the web framework itself: ORM, migrations, settings, request/response cycle, admin. Everything in `db/`, `settings/`, and the app structure is built on it.
2. **djangorestframework (3.15.2)** — layered on top of Django to build the REST API: serializers, viewsets, generic views, pagination, permissions. Both `api/` and `app/` packages are DRF-based.
3. **celery (5.4.0)** (with `django_celery_beat` and `django-celery-results`) — powers all asynchronous/background work (`bgtasks/`), consumed by the `worker` and `beat-worker` services seen in the `map` phase, using RabbitMQ as the broker and the DB/Redis for results and schedule storage.

Other notable deps: `psycopg` (Postgres driver), `django-redis`/`redis` (caching), `django-storages`+`boto3` (S3/MinIO file storage), `channels`+`uvicorn` (ASGI/websocket support), `drf-spectacular` (OpenAPI schema generation for the public API), `PyJWT`+`cryptography` (auth tokens), `zxcvbn` (password strength), `nh3`/`lxml`/`beautifulsoup4` (HTML sanitizing for rich-text descriptions).

## Data models, serializers, and request handlers

**Model example** — `db/models/issue.py`, class `Issue` (line 104). Represents a single work item/ticket in a project: title (`name`), rich-text description (stored as JSON, HTML, plain-text, and binary/Yjs formats), `priority`, `state` (FK), `assignees` (M2M through `IssueAssignee`), `labels` (M2M through `IssueLabel`), dates, sort order, draft/archived flags. This is the core real-world entity the whole product is organized around — a task/issue on a board.

**Serializer example** — `api/serializers/issue.py`, class `IssueSerializer` (line 46). Converts `Issue` model instances to/from JSON for the public API — defines which fields are exposed to API consumers and how nested/related data (labels, assignees) is represented on read vs. write.

**Request handler example** — `api/views/user.py`, class `UserEndpoint` (line 18). A single-purpose endpoint: `GET` returns the authenticated user's own profile (`UserLiteSerializer(request.user)`). Represents the real-world action "who am I" / "show my profile."

## Simple handler vs. grouped/resource-based handler

- **Simple handler**: `UserEndpoint` in `plane/api/views/user.py` — extends `BaseAPIView` (a thin wrapper around DRF's `GenericAPIView`) and defines just one HTTP method (`get`). It handles exactly one action against one concept (fetch current user) and is wired to a single URL.

- **Grouped/resource-based handler**: `CycleViewSet` in `plane/app/views/cycle/` (routed from `plane/app/urls/cycle.py`) — extends `BaseViewSet` (`plane/api/views/base.py:154`, a `ModelViewSet` subclass). A single class implements `list`, `create`, `retrieve`, `update`, `partial_update`, `destroy` for the `Cycle` resource, and the URLconf maps different HTTP verbs on the same path to different methods via `.as_view({"get": "list", "post": "create"})`. Another concrete example: `WorkSpaceMemberViewSet` in `app/views/workspace/member.py:30`.

  **When to choose which**: use a plain `APIView`/`BaseAPIView` subclass for one-off or non-CRUD actions (auth checks, "get current user," a single computed report). Use a `ViewSet`/`ModelViewSet` when an endpoint needs the standard create/read/update/delete lifecycle for a model — it avoids repeating the same boilerplate across five separate view classes and keeps routing declarative (`.as_view({verb: action})` per URL pattern rather than one class per verb).

## Routes / named features found in this service

1. Analytics (`analytics/`, `app/urls/analytic.py`)
2. Public REST API — issues, labels, comments, attachments, relations (`api/` package)
3. Workspaces (`app/urls/workspace.py`) — includes members, invites, quick links, stickies, recent visits
4. Projects (`app/urls/project.py`)
5. Cycles (`app/urls/cycle.py`)
6. Modules (`app/urls/module.py`)
7. Issues (`app/urls/issue.py`) — internal app API for issues
8. States (`app/urls/state.py`)
9. Estimates (`app/urls/estimate.py`)
10. Intake (`app/urls/intake.py`) — inbound issue intake/triage
11. Pages (`app/urls/page.py`) — collaborative rich-text pages
12. Notifications (`app/urls/notification.py`)
13. Search (`app/urls/search.py`)
14. Webhooks (`app/urls/webhook.py`)
15. Exporter (`app/urls/exporter.py`) — data export jobs
16. External integrations (`app/urls/external.py`)
17. Assets (`app/urls/asset.py`, `throttles/asset.py`) — file/attachment uploads
18. User account & profile (`app/urls/user.py`)
19. Timezone utilities (`app/urls/timezone.py`)
20. Authentication / SSO (`authentication/` — separate from `app/urls`, mounted via its own `urls.py`)
21. License / instance administration (`license/`)
22. Space (public/guest-facing shared views) (`space/`)

Which feature should I trace in the next phase? Enter a number:
