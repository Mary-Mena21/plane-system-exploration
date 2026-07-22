# Trace Notes (AI): Public REST API — Create Work Item (api)

Traced flow: `POST /api/v1/workspaces/{slug}/projects/{project_id}/work-items/` — creating a new issue ("work item") through Plane's public, API-key-authenticated REST API (the same endpoint also serves the deprecated `/issues/` path alias).

Note: this is the external/public API surface, consumed by third-party integrations and personal API tokens rather than Plane's own `web` frontend, so there is no first-party "UI dialog"/"UI refresh" inside this repo for this layer — the caller is an external API client (e.g. curl, an integration script, Postman).

### Request path table from Claude

| Layer | File | Class / Function | What it does |
|-------|------|-----------------|--------------|
| UI dialog | — | — | N/A — request originates from an external API client (integration/script), not a first-party Plane UI. |
| API helper | — | — | N/A — no bundled SDK/helper in this repo; the external client issues a raw authenticated HTTP request directly. |
| URL router | `apps/api/plane/urls.py:21`, `apps/api/plane/api/urls/work_item.py` | `path("api/v1/", include("plane.api.urls"))` → `IssueListCreateAPIEndpoint.as_view({"post": ...})` at path `workspaces/<slug>/projects/<project_id>/work-items/` | Maps the incoming `POST` request to the `IssueListCreateAPIEndpoint` view. |
| Permission check | `apps/api/plane/app/permissions/project.py:88` | `ProjectEntityPermission.has_permission` | Queries `ProjectMember` to confirm the authenticated user is an active `ADMIN`/`MEMBER` of the target project before allowing a non-safe (`POST`) request. |
| View | `apps/api/plane/api/views/issue.py:449` | `IssueListCreateAPIEndpoint.post` | Loads the `Project`, builds `IssueSerializer` with `request.data` plus context (`project_id`, `workspace_id`, `default_assignee_id`), checks for duplicate `external_id`/`external_source`, and saves. |
| Serializer (validate) | `apps/api/plane/api/serializers/issue.py:75` | `IssueSerializer.validate` | Validates dates, sanitizes/validates `description_html` and `description_binary`, and re-checks that `assignees`, `labels`, `state`, `parent`, and `estimate_point` all belong to the same project/workspace (queries `ProjectMember`, `Label`, `State`, `Issue`, `EstimatePoint`). |
| Serializer (create) | `apps/api/plane/api/serializers/issue.py:151` | `IssueSerializer.create` | Performs the DB writes (see below) and returns the new `Issue` instance. |
| DB | `apps/api/plane/db/models/issue.py` (`Issue`, `IssueAssignee`, `IssueLabel` models) | `Issue.objects.create(...)`, `IssueAssignee.objects.bulk_create(...)`, label linking | Inserts the new `issue` row, then bulk-inserts `IssueAssignee` rows for each assignee (or the project's default assignee) and links any `labels`. |
| Background task queue | `apps/api/plane/api/views/issue.py:499` | `issue_activity.delay(...)`, `model_activity.delay(...)` | After save, publishes two Celery tasks (via RabbitMQ) so the `worker` service asynchronously records an activity-feed entry and a model-change audit record — this does not block the HTTP response. |
| Response / "UI refresh" | `apps/api/plane/api/views/issue.py:521` | `Response(serializer.data, status=201)` | Returns the serialized created issue as JSON with `201 Created`. N/A for UI refresh — the calling integration/script is responsible for whatever it does next with the response. |

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as External API Client
    participant Router as URL Router (api/urls/work_item.py)
    participant Perm as ProjectEntityPermission
    participant View as IssueListCreateAPIEndpoint
    participant Ser as IssueSerializer
    participant DB as PostgreSQL (plane-db)
    participant MQ as RabbitMQ (plane-mq)
    participant Worker as Celery worker

    Client->>Router: POST /api/v1/workspaces/{slug}/projects/{project_id}/work-items/
    Router->>Perm: has_permission(request, view)
    Perm->>DB: SELECT ProjectMember (role, is_active)
    DB-->>Perm: membership row / none
    Perm-->>Router: allow / deny
    Router->>View: post(request, slug, project_id)
    View->>DB: SELECT Project (workspace_id, default_assignee_id)
    DB-->>View: project row
    View->>Ser: IssueSerializer(data=request.data, context=...)
    Ser->>DB: SELECT ProjectMember/Label/State/Issue/EstimatePoint (validation)
    DB-->>Ser: validation query results
    Ser->>View: is_valid() == True
    View->>Ser: serializer.save()
    Ser->>DB: INSERT Issue
    DB-->>Ser: issue row (id)
    Ser->>DB: INSERT IssueAssignee (bulk_create)
    Ser->>DB: INSERT/link Label rows
    Ser-->>View: created issue data
    View->>DB: UPDATE Issue (created_at, created_by)
    View->>MQ: issue_activity.delay(...)
    View->>MQ: model_activity.delay(...)
    MQ-->>Worker: consume task
    Worker->>DB: INSERT IssueActivity / audit record
    View-->>Client: 201 Created (serialized issue JSON)
```
