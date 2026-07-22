# Phase: model

## Database engine

**PostgreSQL 15.7** (alpine image). Declared in `docker-compose.yml:110` and `docker-compose-local.yml:52` as `image: postgres:15.7-alpine`.

## ORM & connection configuration

The application uses **Django's built-in ORM** (`django.db.backends.postgresql`, via the `psycopg` 3 driver declared in `apps/api/requirements/base.txt`). The connection is configured in `apps/api/plane/settings/common.py:207-218`:

```python
if os.environ.get("DATABASE_URL"):
    DATABASES = {"default": dj_database_url.config()}
else:
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.postgresql",
            "NAME": os.environ.get("POSTGRES_DB"),
            "USER": os.environ.get("POSTGRES_USER"),
            "PASSWORD": os.environ.get("POSTGRES_PASSWORD"),
            "HOST": os.environ.get("POSTGRES_HOST"),
            "PORT": os.environ.get("POSTGRES_PORT", "5432"),
        }
    }
```

An optional read-replica connection (`DATABASES["replica"]`) can also be configured via `DATABASE_READ_REPLICA_URL`/`POSTGRES_READ_REPLICA_*` env vars, routed through `plane.utils.core.dbrouters.ReadReplicaRouter` when `ENABLE_READ_REPLICA=1`.

## What the abstract base classes contribute to every table

Every model below inherits from one of these mixins (defined in `apps/api/plane/db/mixins.py` and `apps/api/plane/db/models/base.py`), so these fields are **not** repeated per-entity in the diagram:

- **`TimeAuditModel`**: `created_at`, `updated_at`
- **`UserAuditModel`**: `created_by` (FK → User), `updated_by` (FK → User)
- **`SoftDeleteModel`**: `deleted_at` (soft-delete marker)
- **`AuditModel`** = the three above combined
- **`BaseModel`** (`db/models/base.py:17`, extends `AuditModel`): adds `id` (UUID primary key)
- **`ProjectBaseModel`** (`db/models/project.py:180`, extends `BaseModel`): adds `project` (FK → Project) and `workspace` (FK → Workspace)
- **`WorkspaceBaseModel`** (`db/models/workspace.py:185`, extends `BaseModel`): adds `workspace` (FK → Workspace) and a nullable `project` (FK → Project)

## Entity-Relationship Diagram

```mermaid
erDiagram
    User ||--|| Profile : "user"
    User ||--o{ Account : "user"
    User ||--o{ Device : "user"
    Device ||--o{ DeviceSession : "device"
    Session ||--o{ DeviceSession : "session"
    User ||--o{ SocialLoginConnection : "user"

    User ||--o{ Workspace : "owner"
    FileAsset ||--o{ Workspace : "logo_asset"
    Workspace ||--o{ WorkspaceMember : "workspace"
    User ||--o{ WorkspaceMember : "member"
    Workspace ||--o{ WorkspaceMemberInvite : "workspace"
    Workspace ||--o{ Team : "workspace"
    Workspace ||--o{ WorkspaceTheme : "workspace"
    User ||--o{ WorkspaceTheme : "actor"
    Workspace ||--o{ WorkspaceUserProperties : "workspace"
    User ||--o{ WorkspaceUserProperties : "user"
    Workspace ||--o{ WorkspaceUserLink : "workspace(base)"
    User ||--o{ WorkspaceUserLink : "owner"
    Workspace ||--o{ WorkspaceHomePreference : "workspace"
    User ||--o{ WorkspaceHomePreference : "user"
    Workspace ||--o{ WorkspaceUserPreference : "workspace"
    User ||--o{ WorkspaceUserPreference : "user"

    Workspace ||--o{ Project : "workspace"
    User ||--o{ Project : "default_assignee"
    User ||--o{ Project : "project_lead"
    FileAsset ||--o{ Project : "cover_image_asset"
    Estimate ||--o{ Project : "estimate"
    State ||--o{ Project : "default_state"
    Workspace ||--o{ ProjectIdentifier : "workspace"
    Project ||--|| ProjectIdentifier : "project"
    Project ||--o{ ProjectMemberInvite : "project(base)"
    Project ||--o{ ProjectMember : "project(base)"
    User ||--o{ ProjectMember : "member"
    Project ||--o{ ProjectDeployBoard : "project(base)"
    Intake ||--o{ ProjectDeployBoard : "intake"
    Project ||--o{ ProjectPublicMember : "project(base)"
    User ||--o{ ProjectPublicMember : "member"
    Project ||--o{ ProjectUserProperty : "project(base)"
    User ||--o{ ProjectUserProperty : "user"

    Project ||--o{ Issue : "project(base)"
    Issue ||--o{ Issue : "parent"
    State ||--o{ Issue : "state"
    EstimatePoint ||--o{ Issue : "estimate_point"
    IssueType ||--o{ Issue : "type"
    Issue ||--o{ IssueBlocker : "block"
    Issue ||--o{ IssueBlocker : "blocked_by"
    Issue ||--o{ IssueRelation : "issue"
    Issue ||--o{ IssueRelation : "related_issue"
    Issue ||--o{ IssueMention : "issue"
    User ||--o{ IssueMention : "mention"
    Issue ||--o{ IssueAssignee : "issue"
    User ||--o{ IssueAssignee : "assignee"
    Issue ||--o{ IssueLink : "issue"
    Issue ||--o{ IssueAttachment : "issue"
    Issue ||--o{ IssueActivity : "issue"
    IssueComment ||--o{ IssueActivity : "issue_comment"
    User ||--o{ IssueActivity : "actor"
    Description ||--|| IssueComment : "description"
    Issue ||--o{ IssueComment : "issue"
    User ||--o{ IssueComment : "actor"
    IssueComment ||--o{ IssueComment : "parent"
    Issue ||--o{ IssueLabel : "issue"
    Label ||--o{ IssueLabel : "label"
    Issue ||--o{ IssueSequence : "issue"
    Issue ||--o{ IssueSubscriber : "issue"
    User ||--o{ IssueSubscriber : "subscriber"
    User ||--o{ IssueReaction : "actor"
    Issue ||--o{ IssueReaction : "issue"
    User ||--o{ CommentReaction : "actor"
    IssueComment ||--o{ CommentReaction : "comment"
    Issue ||--o{ IssueVote : "issue"
    User ||--o{ IssueVote : "actor"
    Issue ||--o{ IssueVersion : "issue"
    IssueActivity ||--o{ IssueVersion : "activity"
    User ||--o{ IssueVersion : "owned_by"
    Issue ||--o{ IssueDescriptionVersion : "issue"
    User ||--o{ IssueDescriptionVersion : "owned_by"

    Project ||--o{ State : "project(base)"
    Workspace ||--o{ Label : "workspace(base)"
    Label ||--o{ Label : "parent"
    Project ||--o{ Estimate : "project(base)"
    Estimate ||--o{ EstimatePoint : "estimate"
    Workspace ||--o{ IssueType : "workspace"
    IssueType ||--o{ ProjectIssueType : "issue_type"
    Project ||--o{ ProjectIssueType : "project(base)"

    Project ||--o{ Cycle : "project(base)"
    User ||--o{ Cycle : "owned_by"
    Issue ||--o{ CycleIssue : "issue"
    Cycle ||--o{ CycleIssue : "cycle"
    Cycle ||--o{ CycleUserProperties : "cycle"
    User ||--o{ CycleUserProperties : "user"

    Project ||--o{ Module : "project(base)"
    User ||--o{ Module : "lead"
    Module ||--o{ ModuleMember : "module"
    User ||--o{ ModuleMember : "member"
    Module ||--o{ ModuleIssue : "module"
    Issue ||--o{ ModuleIssue : "issue"
    Module ||--o{ ModuleLink : "module"
    Module ||--o{ ModuleUserProperties : "module"
    User ||--o{ ModuleUserProperties : "user"

    Workspace ||--o{ Page : "workspace"
    User ||--o{ Page : "owned_by"
    Page ||--o{ Page : "parent"
    Page ||--o{ PageLog : "page"
    Workspace ||--o{ PageLog : "workspace"
    Label ||--o{ PageLabel : "label"
    Page ||--o{ PageLabel : "page"
    Workspace ||--o{ PageLabel : "workspace"
    Project ||--o{ ProjectPage : "project"
    Page ||--o{ ProjectPage : "page"
    Workspace ||--o{ ProjectPage : "workspace"
    Workspace ||--o{ PageVersion : "workspace"
    Page ||--o{ PageVersion : "page"
    User ||--o{ PageVersion : "owned_by"

    Workspace ||--o{ Description : "workspace(base)"
    Description ||--o{ DescriptionVersion : "description"

    Workspace ||--o{ IssueView : "workspace(base)"
    User ||--o{ IssueView : "owned_by"

    Workspace ||--o{ Notification : "workspace"
    Project ||--o{ Notification : "project"
    User ||--o{ Notification : "triggered_by"
    User ||--o{ Notification : "receiver"
    User ||--o{ UserNotificationPreference : "user"
    Workspace ||--o{ UserNotificationPreference : "workspace"
    Project ||--o{ UserNotificationPreference : "project"
    User ||--o{ EmailNotificationLog : "receiver"
    User ||--o{ EmailNotificationLog : "triggered_by"

    Workspace ||--o{ UserFavorite : "workspace(base)"
    User ||--o{ UserFavorite : "user"
    UserFavorite ||--o{ UserFavorite : "parent"
    Workspace ||--o{ Sticky : "workspace"
    User ||--o{ Sticky : "owner"
    Workspace ||--o{ UserRecentVisit : "workspace(base)"
    User ||--o{ UserRecentVisit : "user"

    User ||--o{ FileAsset : "user"
    Workspace ||--o{ FileAsset : "workspace"
    DraftIssue ||--o{ FileAsset : "draft_issue"
    Project ||--o{ FileAsset : "project"
    Issue ||--o{ FileAsset : "issue"
    IssueComment ||--o{ FileAsset : "comment"
    Page ||--o{ FileAsset : "page"

    Workspace ||--o{ DraftIssue : "workspace(base)"
    Issue ||--o{ DraftIssue : "parent"
    State ||--o{ DraftIssue : "state"
    EstimatePoint ||--o{ DraftIssue : "estimate_point"
    IssueType ||--o{ DraftIssue : "type"
    DraftIssue ||--o{ DraftIssueAssignee : "draft_issue"
    User ||--o{ DraftIssueAssignee : "assignee"
    DraftIssue ||--o{ DraftIssueLabel : "draft_issue"
    Label ||--o{ DraftIssueLabel : "label"
    Module ||--o{ DraftIssueModule : "module"
    DraftIssue ||--o{ DraftIssueModule : "draft_issue"
    DraftIssue ||--o{ DraftIssueCycle : "draft_issue"
    Cycle ||--o{ DraftIssueCycle : "cycle"

    Project ||--o{ Intake : "project(base)"
    Intake ||--o{ IntakeIssue : "intake"
    Issue ||--o{ IntakeIssue : "issue"
    Issue ||--o{ IntakeIssue : "duplicate_to"

    Workspace ||--o{ DeployBoard : "workspace(base)"
    Intake ||--o{ DeployBoard : "intake"

    User ||--o{ APIToken : "user"
    Workspace ||--o{ APIToken : "workspace"
    Workspace ||--o{ Webhook : "workspace"
    Workspace ||--o{ WebhookLog : "workspace"
    Webhook ||--o{ ProjectWebhook : "webhook"
    Project ||--o{ ProjectWebhook : "project(base)"

    Workspace ||--o{ ExporterHistory : "workspace"
    User ||--o{ ExporterHistory : "initiated_by"
    Project ||--o{ Importer : "project(base)"
    User ||--o{ Importer : "initiated_by"
    APIToken ||--o{ Importer : "token"

    Workspace ||--o{ AnalyticView : "workspace"

    Workspace ||--o{ WorkspaceIntegration : "workspace"
    User ||--o{ WorkspaceIntegration : "actor"
    Integration ||--o{ WorkspaceIntegration : "integration"
    APIToken ||--o{ WorkspaceIntegration : "api_token"
    Project ||--o{ GithubRepository : "project(base)"
    GithubRepository ||--|| GithubRepositorySync : "repository"
    User ||--o{ GithubRepositorySync : "actor"
    WorkspaceIntegration ||--o{ GithubRepositorySync : "workspace_integration"
    Label ||--o{ GithubRepositorySync : "label"
    Issue ||--o{ GithubIssueSync : "issue"
    GithubRepositorySync ||--o{ GithubIssueSync : "repository_sync"
    IssueComment ||--o{ GithubCommentSync : "comment"
    GithubIssueSync ||--o{ GithubCommentSync : "issue_sync"
    Project ||--o{ SlackProjectSync : "project(base)"
    WorkspaceIntegration ||--o{ SlackProjectSync : "workspace_integration"

    User {
        uuid id PK
        string username
        string email
        string display_name
        string first_name
        string last_name
        text avatar
        boolean is_superuser
        boolean is_bot
        string bot_type
        string user_timezone
        boolean is_email_verified
    }
    Profile {
        uuid id PK
        json theme
        boolean is_onboarded
        uuid last_workspace_id
        string language
    }
    Account {
        uuid id PK
        string provider
        string provider_account_id
        text access_token
        text refresh_token
    }
    Session {
        string session_key PK
        json device_info
        string user_id
    }
    Device {
        uuid id PK
        string device_type
        string push_token
        boolean is_active
    }
    DeviceSession {
        uuid id PK
        boolean is_active
        datetime start_time
        datetime end_time
    }
    SocialLoginConnection {
        uuid id PK
        string medium
        json token_data
    }
    Workspace {
        uuid id PK
        string name
        string slug
        string organization_size
        string timezone
    }
    WorkspaceMember {
        uuid id PK
        int role
        boolean is_active
        json view_props
    }
    WorkspaceMemberInvite {
        uuid id PK
        string email
        boolean accepted
        string token
        int role
    }
    Team {
        uuid id PK
        string name
        text description
    }
    WorkspaceTheme {
        uuid id PK
        string name
        json colors
    }
    WorkspaceUserProperties {
        uuid id PK
        json filters
        int navigation_project_limit
    }
    WorkspaceUserLink {
        uuid id PK
        string title
        text url
        json metadata
    }
    WorkspaceHomePreference {
        uuid id PK
        string key
        boolean is_enabled
    }
    WorkspaceUserPreference {
        uuid id PK
        string key
        boolean is_pinned
    }
    Project {
        uuid id PK
        string name
        text description
        int network
        string identifier
        boolean is_time_tracking_enabled
        string timezone
    }
    ProjectIdentifier {
        uuid id PK
        string name
    }
    ProjectMemberInvite {
        uuid id PK
        string email
        boolean accepted
        int role
    }
    ProjectMember {
        uuid id PK
        int role
        boolean is_active
        float sort_order
    }
    ProjectDeployBoard {
        uuid id PK
        string anchor
        boolean comments
        boolean votes
    }
    ProjectPublicMember {
        uuid id PK
    }
    ProjectUserProperty {
        uuid id PK
        json filters
        float sort_order
    }
    Issue {
        uuid id PK
        string name
        json description_json
        text description_html
        binary description_binary
        string priority
        date start_date
        date target_date
        int sequence_id
        float sort_order
        boolean is_draft
        datetime completed_at
    }
    IssueBlocker {
        uuid id PK
    }
    IssueRelation {
        uuid id PK
        string relation_type
    }
    IssueMention {
        uuid id PK
    }
    IssueAssignee {
        uuid id PK
    }
    IssueLink {
        uuid id PK
        string title
        text url
        json metadata
    }
    IssueAttachment {
        uuid id PK
        json attributes
        file asset
    }
    IssueActivity {
        uuid id PK
        string verb
        string field
        text old_value
        text new_value
        text comment
    }
    IssueComment {
        uuid id PK
        text comment_stripped
        json comment_json
        text comment_html
        string access
        datetime edited_at
    }
    IssueLabel {
        uuid id PK
    }
    IssueSequence {
        uuid id PK
        int sequence
        boolean deleted
    }
    IssueSubscriber {
        uuid id PK
    }
    IssueReaction {
        uuid id PK
        text reaction
    }
    CommentReaction {
        uuid id PK
        text reaction
    }
    IssueVote {
        uuid id PK
        int vote
    }
    IssueVersion {
        uuid id PK
        string name
        string priority
        json properties
        datetime last_saved_at
    }
    IssueDescriptionVersion {
        uuid id PK
        binary description_binary
        text description_html
        datetime last_saved_at
    }
    State {
        uuid id PK
        string name
        string color
        string slug
        float sequence
        string group
        boolean is_triage
        boolean default
    }
    Label {
        uuid id PK
        string name
        text description
        string color
        float sort_order
    }
    Estimate {
        uuid id PK
        string name
        string type
        boolean last_used
    }
    EstimatePoint {
        uuid id PK
        int key
        string value
    }
    IssueType {
        uuid id PK
        string name
        boolean is_epic
        boolean is_default
        float level
    }
    ProjectIssueType {
        uuid id PK
        int level
        boolean is_default
    }
    Cycle {
        uuid id PK
        string name
        text description
        datetime start_date
        datetime end_date
        json progress_snapshot
        int version
    }
    CycleIssue {
        uuid id PK
    }
    CycleUserProperties {
        uuid id PK
        json filters
    }
    Module {
        uuid id PK
        string name
        text description
        date start_date
        date target_date
        string status
    }
    ModuleMember {
        uuid id PK
    }
    ModuleIssue {
        uuid id PK
    }
    ModuleLink {
        uuid id PK
        string title
        string url
    }
    ModuleUserProperties {
        uuid id PK
        json filters
    }
    Page {
        uuid id PK
        text name
        json description_json
        binary description_binary
        int access
        boolean is_locked
        boolean is_global
        float sort_order
    }
    PageLog {
        uuid id PK
        uuid transaction
        string entity_name
        string entity_type
    }
    PageLabel {
        uuid id PK
    }
    ProjectPage {
        uuid id PK
    }
    PageVersion {
        uuid id PK
        datetime last_saved_at
        binary description_binary
        json sub_pages_data
    }
    Description {
        uuid id PK
        json description_json
        text description_html
        binary description_binary
    }
    DescriptionVersion {
        uuid id PK
        json description_json
        binary description_binary
    }
    IssueView {
        uuid id PK
        string name
        json query
        json filters
        int access
    }
    Notification {
        uuid id PK
        json data
        string entity_name
        text title
        json message
        datetime read_at
        datetime snoozed_till
    }
    UserNotificationPreference {
        uuid id PK
        boolean property_change
        boolean comment
        boolean mention
    }
    EmailNotificationLog {
        uuid id PK
        string entity_name
        json data
        datetime sent_at
    }
    UserFavorite {
        uuid id PK
        string entity_type
        uuid entity_identifier
        boolean is_folder
        float sequence
    }
    Sticky {
        uuid id PK
        text name
        json description
        float sort_order
    }
    UserRecentVisit {
        uuid id PK
        uuid entity_identifier
        string entity_name
        datetime visited_at
    }
    FileAsset {
        uuid id PK
        json attributes
        file asset
        string entity_type
        float size
        boolean is_uploaded
    }
    DraftIssue {
        uuid id PK
        string name
        json description_json
        string priority
        float sort_order
    }
    DraftIssueAssignee {
        uuid id PK
    }
    DraftIssueLabel {
        uuid id PK
    }
    DraftIssueModule {
        uuid id PK
    }
    DraftIssueCycle {
        uuid id PK
    }
    Intake {
        uuid id PK
        string name
        boolean is_default
    }
    IntakeIssue {
        uuid id PK
        int status
        datetime snoozed_till
        string source
    }
    DeployBoard {
        uuid id PK
        uuid entity_identifier
        string entity_name
        string anchor
        boolean is_disabled
    }
    APIToken {
        uuid id PK
        string label
        string token
        int user_type
        boolean is_service
    }
    APIActivityLog {
        uuid id PK
        string token_identifier
        string path
        string method
        int response_code
    }
    Webhook {
        uuid id PK
        string url
        boolean is_active
        string secret_key
    }
    WebhookLog {
        uuid id PK
        uuid webhook
        string event_type
        int retry_count
    }
    ProjectWebhook {
        uuid id PK
    }
    ExporterHistory {
        uuid id PK
        string name
        string type
        string provider
        string status
        string token
    }
    Importer {
        uuid id PK
        string service
        string status
        json config
    }
    AnalyticView {
        uuid id PK
        string name
        json query
    }
    Integration {
        uuid id PK
        string title
        string provider
        boolean verified
    }
    WorkspaceIntegration {
        uuid id PK
        json metadata
        json config
    }
    GithubRepository {
        uuid id PK
        string name
        bigint repository_id
        string owner
    }
    GithubRepositorySync {
        uuid id PK
        json credentials
    }
    GithubIssueSync {
        uuid id PK
        bigint repo_issue_id
        bigint github_issue_id
        string issue_url
    }
    GithubCommentSync {
        uuid id PK
        bigint repo_comment_id
    }
    SlackProjectSync {
        uuid id PK
        string access_token
        string team_id
        string team_name
    }
```

*Scope note: this diagram covers every model under `apps/api/plane/db/models/` (including the `integration/` subpackage). The sibling `apps/api/plane/license/models/` app — a separate Django app for instance licensing/edition state — was out of scope for this pass.*

## Relationship examples

- **One-to-one**: `apps/api/plane/db/models/user.py:225` — `Profile.user = models.OneToOneField("db.User", on_delete=models.CASCADE, related_name="profile")`
- **One-to-many**: `apps/api/plane/db/models/issue.py:121` — `Issue.state = models.ForeignKey("db.State", on_delete=models.CASCADE, related_name="state_issue")`
- **Many-to-many**: `apps/api/plane/db/models/issue.py:149` — `Issue.assignees = models.ManyToManyField(settings.AUTH_USER_MODEL, related_name="assignee", through="IssueAssignee", through_fields=("issue", "assignee"))`
