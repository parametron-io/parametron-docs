# Parametron PDM — Architecture and Roadmap Manifest

> **Status:** Draft (Living Document)
> **Reference System Architecture:** [system-overview.md](../architecture/system-overview.md)
> **Purpose:** Record the features, boundaries, and critical technical solutions derived from Gitea and industry practice for the `parametron-pdm` (and `runner`) service to be built from scratch.

---

## 1. Core Positioning and System Boundaries

- **Headless PDM Server (Go):** There is no web interface in the first stage. All business logic, authorization, and data management are served through a single OpenAPI/Swagger-compatible HTTP API gate.
- **Client Focus:** The UI/UX layer is owned by the desktop application (`Parametron Studio`); a mobile client may be added in later phases.
- **Single Logical Architecture:** There is no mode difference between a single-user local installation and a multi-user company-internal installation. The single flow applies to both scenarios:
  `Studio -> PDM -> Runner -> Engine -> CAD Adapter`
- **Project as the Top-Level Concept and Separate Repositories:** Instead of the "Organization" concept in Gitea/GitHub, the **Project** concept is used (e.g. `Standard Library` is one Project, `Customer Job A` is a separate Project). Each Project has its own `.parametron` repository, its own project management area (Kanban, etc.), and an optional dedicated CI Runner pool.
- **Default Visibility (`Private` / `Internal` / `Public`):** Because Parametron is not an open-source code-tracking tool, all Projects and Repositories are created **as `Private` by default**. An admin may make them `Internal` (all signed-in users, e.g. for the Standard Library) or `Public`.
  - *Visibility Ceiling Rule:* A Repository's visibility cannot be broader than the visibility of the Project it belongs to (no `Internal`/`Public` repository can be opened inside a `Private` Project).
  - *Lifecycle Interaction:* Even when a Repository is `Internal`, workflow rules (e.g. hiding from specific teams in `in-revision` state) continue to narrow visibility.

---

## 2. VCS and Storage Architecture (Git-less Client + Bare Git + Object Storage)

### 2.1 Client Working Model (Option B — API-Based Workspace)
- There is no `.git` directory on the user's local device; raw Git commands are never run.
- Studio downloads files into the local working folder (check-out) and uploads them back (check-in) through the PDM API.
- **Why:** To prevent users from bypassing PDM policies (e.g. hiding an `in-revision` repository or lock rules) directly with Git commands.
- **Studio Local Content Cache (`~/.parametron/cache/<sha256>`):** To avoid re-downloading all files from S3 on every open for large CAD assemblies, Studio keeps a SHA-256-based local cache. During check-out, Studio reports the SHA list it already has; PDM generates download links only for missing/changed objects.

### 2.2 Server-Side Git and Storage Separation
> **Critical Lesson (Gitea):** Git itself relies on a POSIX filesystem, `mmap`, and atomic `.lock` files, so bare `.git` repositories are not stored in S3. Large immutable binary data sits behind the `ObjectStorage` interface.

- **Local Fast Disk (NVMe/SSD):**
  - Bare `.git` repositories (DSL files, tables, `ci.yml`, CAD binary pointers/manifests).
  - Temporary working areas based on `git clone --shared` for API check-in / commit / branch / merge operations (atomic commit production without copying the object database).
- **Object Storage (`local` or `S3/MinIO`):**
  - **CAD Binary Objects (LFS semantics):** SHA-256 content-addressed large CAD files (with deduplication).
  - **Artifacts:** STEP, technical drawings, and verification packages produced by Runner/Engine.
  - **Attachments:** Issue/PR attachments, preview images (thumbnails), avatars.
  - **Presigned URL (`ServeDirectURL`):** When downloading/uploading large CAD files and artifacts, PDM only verifies authorization and repository state; data transfer happens directly between S3/MinIO and the client/runner (the Go server does not become a bottleneck).

---

## 3. Check-in / Check-out (Comprehensive Global Lock and Atomic Flow)

> **Critical Lesson (Gitea):** File locks must not be committed into Git as files (pollutes history and is exposed to races). The lock table must not have a `branch` column; locks are global across the repository.

- **Metadata DB-Based Atomic Lock:** Lock records are kept in the PDM database and apply across all branches.
- **Online Requirement:** The locking mechanism is inherently online; **offline locks are not possible**.
- **Configurable Lock Policy (`.parametron/policies/lock.yaml`):**
  - Company/Project preference defines lock lifetime (`lease_hours: null` [indefinite] or `24` / `168` hours), heartbeat interval (`POST /locks/heartbeat`; every `checkin` also extends the lease), `exclude_paths` (e.g. keeping `library/**` standard parts from being batch-locked), and `force_unlock` authority.
  - Timed locks use `file_locks.expires_at`; admin `force_unlock` and lock transfer (`POST /locks/{id}/transfer`) operations are recorded in the `audit_events` table.
- **Stale Working Copy Protection (Data Loss Prevention):**
  - `checkout` returns `base_commit_sha` for each file to the client; `checkin` sends this value. If the lock dropped in the meantime and the file was changed by someone else, PDM returns **`409 Conflict (STALE_BASE)`** and never silently overwrites.
- **3 Different Lock Scopes:**
  1. **Single File (`file`):** Only the selected file path is locked.
  2. **Dependent Parts (`dependencies`):**
     - *Direction and Source:* Always toward **children (sub-parts)**. `checkout` uses PDM's cached latest reference graph (reported locally by CAD/Studio on `checkin` or produced by CI Runner/Engine) to stay synchronous/fast; circular references are broken with a `visited` set and `exclude_paths` are excluded.
     - *Error Model:* Default is **`all_or_nothing` (atomic)** — if even one child part is held by someone else, the transaction is rolled back and `409 Conflict` returns who holds the lock (if desired, remaining parts can be opened `read-only` with `partial: true`). If a new part is added locally, Studio sends an additional lock request (`checkout --append`).
  3. **Whole Repository (`repo`):** The whole project is locked to a single user.
- **Check-in Atomicity (Write-Ahead Intent Pattern), Deletion & Quota:**
  > Git and the database are two separate systems; there is no distributed transaction between them. To prevent data corruption, the **Prepare → Git Commit → Finalize → Recovery** order is mandatory:
  1. `storage_quota_bytes` is checked **before** any presigned upload URL is generated.
  2. Studio uploads changed CAD binaries to Object Storage via presigned URLs (SHA-256 content-addressed).
  3. **Prepare (DB Tx 1):** When `POST /checkin` (`base_commit_sha`, `idempotency_key`, `request_hash`, `changes: [{path, action: add|modify|delete, sha256}]`) arrives, a `checkin_intents` row is written with `status: 'prepared'` (mismatched `request_hash` returns `409 Conflict`).
  4. **Git Commit (Point of No Return):** The commit is created in the bare repository (with the intent key trailer/reference); the resulting `commit_sha` is captured.
  5. **Finalize (DB Tx 2):** `lfs_objects`, `file_locks`, `repo_dependency_graph`, and `audit_events` are updated and the `checkin_intents` row is marked `status: 'committed'` with `commit_sha`.
  6. **Recovery Job & Orphan GC:** A periodic recovery job looks up stale rows left `status = 'prepared'` in Git; if the commit exists it repeats Finalize idempotently, otherwise it marks the intent `failed`. Ownerless S3 objects are cleaned up by Orphan GC.
- **Authorization / Enforcement:** Lock allow/deny decisions per user are made in the PDM Policy layer.

---

## 4. Branch, Issue, Pull Request (PR), and Hard Fork Lifecycle

- **Hybrid Merge Strategy and CAD Terminology:**
  - **Text / DSL / YAML files:** Real **3-way Git merge** is applied.
  - **Binary CAD files:** Because the global lock prevents parallel changes, a **fast-forward / pointer copy** from the source branch is used. (If a rare conflict occurs after admin `force_unlock`, no automatic decision is made; `409 Conflict` is returned and an authorized user is asked to choose `resolution: source | target`.)
  - **Terminology:** For `kind = pr`, the final state is named **`released`** ("Approve & Release" in UI) instead of `merged`.
- **Automatic Cleanup:** After a PR is merged, the related branch is deleted by default; finished branches do not accumulate in the repository.
- **Issue and PR Management:** Engineering discussions, design reviews, attachments, and revision history are kept in PDM.
- **Hard Fork and Provenance Trace:**
  - When a repository under one Project (e.g. Standard Library) is forked into another Project, an independent **Hard Fork** is always created (so spare parts and old customer revisions are not broken).
  - At fork time, `ForkedFromRepoID` (nullable) + `ForkedFromLabel` (text provenance trace) + `ForkedFromCommitSHA` are persisted in the database and an initial tag is created automatically. The fork continues to work even if the source repository is deleted, and the provenance trace is preserved.
  - When a new version is released in the source repository, Studio only shows passive information; **one-click automatic synchronization is not offered**. Pulling updates requires an **intentional two-stage confirmation** that preserves current state as a snapshot and opens a new branch/PR.
  - An `Internal` or `Public` fork cannot be created from a `Private` repository.

---

## 5. User, Team, and Strong Role/Permission Mechanism (Declarative RBAC + Lifecycle Policy)

> **Goal:** Go beyond Gitea's basic Read/Write/Admin split to a CAD/PDM organization-friendly RBAC + Lifecycle Policy engine defined as **plaintext (YAML/code)**.

### 5.1 Core Principle: RBAC = Permission Ceiling, Workflow = Narrowing
- **RBAC (Permission Ceiling / Upper Bound):** Defines the **maximum permission boundary** a user or team can have in an organization or repository.
- **Workflow (State-Based Narrowing):** Based on lifecycle state (`draft`, `in-review`, `released`, `in-revision`), can only **narrow** the permissions allowed by the RBAC ceiling, never widen them.
- **Final Permission Calculation:** Intersection (**AND**) is applied on every request:
  `EffectivePermission = RBAC_Ceiling(User, Team, Repo) ∩ Workflow_State_Rule(LifecycleState, Action)`

### 5.2 Two-Stage Query and In-IDE Validation
- Because both RBAC and Workflow rules are kept as **plaintext** in the `.parametron` repository, the same validation engine (Validator) runs in two places:
  1. **IDE / Studio Time (Shift-Left):** Before the user commits, a rule in a workflow that grants `write`/`checkout`/`approve` to a `read-only` team is shown immediately in the editor.
  2. **Server Time (PDM Gate & Cache):** Commits/PRs to `.parametron` are re-validated on the server; approved policies are compiled into a DB/memory cache and evaluated in milliseconds on API requests.
- **Abstract Rules vs. Concrete Membership Separation:**
  - `.parametron` (Plaintext / Git): Defines abstract roles, permission atoms, and team templates.
  - PDM DB / Studio UI: Holds which real users are assigned to which team in which Project (the Project Owner UI performs single/bulk assignment).
- **Orphaned Binding Protection:** When a team/role with active users in `.parametron` is about to be deleted, the Validator checks the database and blocks the change or requests reassignment.
- **Self-Lockout Protection:** The Validator rejects changes that accidentally remove permissions from all admins managing the `.parametron` repository.
- **Lifecycle-Based Visibility:** For example, when a repository is `in-revision`, teams such as `product-team` cannot see that repository through the API at all.

---

## 6. Workflow as Code, Metadata, and Project Configuration (`.parametron` Special Repository)

> **Goal:** Instead of SolidWorks PDM's complex UI-based state-machine screens or GitHub Projects' simple boards, manage RBAC, metadata, workflow, and presets as categorized folders under a Project-level special system repository (`.parametron`), following the `.github` repository idea.

### 6.1 Proposed Folder Structure (Categorized Layout)
```text
.parametron/
├── rbac/
│   ├── teams.yaml          # Abstract team templates (mechanical, product_team, manager...)
│   └── roles.yaml          # Permission atoms and team-permission ceilings
├── metadata/
│   ├── repo.yaml           # Repo-level project management fields (status, priority, Kanban columns)
│   └── issues-pr.yaml      # Issue & PR custom fields/labels (see Section 8)
├── workflows/
│   ├── repo-lifecycle.yaml # Repo metadata events (first_checkin, manual.transition) and state constraints
│   └── issues-pr.yaml      # Issue & PR event/automation rules (see Section 8)
├── notifications/
│   └── rules.yaml          # Parametron-native notification rules, debounce, and target group/channels (see Section 9)
├── policies/
│   └── lock.yaml           # Lock lease duration, heartbeat, and force_unlock rules
└── templates/
    ├── ci.yaml             # Default Engine/Runner job template for new repositories
    ├── issue/              # Issue templates
    └── pr.md               # PR template
```

### 6.2 Repository-Level Metadata (`metadata/repo.yaml`) vs. CAD Part Data
- **Responsibility Split:** Part/engineering properties (`material`, `dimensions`, `BOM`) are the domain of **Engine/DSL**. `.parametron/metadata/repo.yaml` defines only **repository-level project management and lifecycle** fields (e.g. `status: [planned, in-progress, in-review, in-revision, done]`).
- **Storing Values:** The schema is versioned in the `.parametron` repository; current metadata values of each repository are kept in the **PDM Database** (for fast querying, filtering, and Project Kanban boards without unnecessary Git commits/CI triggers).

### 6.3 Event-Based Automation and State Policies (`workflows/repo-lifecycle.yaml`)
- **Independent of Fixed States:** The PDM engine does not depend on fixed `draft/released` names; instead it manages the fields defined by the user in `metadata/repo.yaml` through events (`repo.first_checkin`, `manual.transition`, `pr.approved`) and guards (`locks_empty`, `ci_passed`, `metadata_required`).
- **State-Based Constraints and Visibility:** For example, when `status = done`, the repository becomes `read-only` for all users and `product_team` visibility opens; when `in-revision`, it is hidden (without exceeding the RBAC ceiling).
- **Project Template, Bootstrap, and Dogfooding:** When a new Project is created, the default `.parametron` template embedded in the PDM binary (or in a system template repository) is cloned automatically. Project members can read the `.parametron` repository (like `.github`); changes require PR + review (permission: `policy:admin`, on first bootstrap `projects.owner_id`). After merge, `compiled_policies` is recompiled synchronously; if compilation fails, the last working policy stays active, the project receives a `degraded_policy` warning, and `policy_compile_failed` is written to `audit_events`.

---

## 7. Runner, `ci.yml`, and Derived Outputs (Artifacts)

> **Critical Lesson (Gitea):** Runners must connect to PDM via outbound polling (HTTP/gRPC) (for Windows CAD machines behind NAT/firewalls). Concurrent task picking traffic must be protected by a semaphore/rate limit so it does not lock the database.

- **Parametron-Native (Pre-Installed) Runner Model:**
  - Instead of setting up an environment from scratch on each job (Nix/container), use a dedicated Runner service running on the machine where Engine and CAD Adapters are installed, connected to the PDM server with a token via `runner.ini`/`runner.toml` (compatible with commercial CAD licenses and single-person local installations).
  - `ci.yml` does not deal with environment setup; it only defines the engineering work and requirements.
- **Capability, Version, and License Slot Reporting:** During registration and heartbeat, the Runner reports the OS (`windows`/`linux`), installed `engine_version`, `adapters` list, **`license_slots`** (concurrent CAD license limit), and scope (`global` or `project:<id>`) to PDM. The PDM scheduler counts active (`running`) jobs in the `jobs` table to check `active_jobs < license_slots` and cannot assign jobs to a mismatched version or full license pool.
- **Job-Scoped Token, Workspace, and Reference Graph:** Runners never access bare `.git` repositories directly. With `tasks/pick` they receive a short-lived token scoped only to that job; they fetch workspace files through the PDM API + `ServeDirectURL` (S3 presigned URLs), run the Engine CLI, and upload outputs. If no reference graph was produced locally, the CI Runner produces it on first run and saves it to PDM.
- **Extensible `Executor` Abstraction:**
  - **Phase 1:** Only the built-in `engine` executor (prepares the workspace, runs the `parametron-engine` CLI job-scoped, collects outputs).
  - **Phase 2 (Future):** A generic `shell`/`container` executor can be added for general script/command jobs without changing the PDM <-> Runner protocol.
- **Artifact Policy:** Derived outputs are not committed to the repository by default; they are stored in PDM Artifact Storage keyed by `(RepoID, CommitSHA, JobID)` (customizable through the `ci.yml` flow if desired).
- **Deterministic Records:** Normalized records and provenance produced by Engine are associated with revisions and stored by PDM. The bounded retention, raw-evidence separation, managed-context association, and query/ownership boundary for Engine record packages is defined in the [Engine Record-Package Ingestion Boundary](record-package-ingestion.md).

---

## 8. Issue & PR Automation and Project Manager (Board / Table / Roadmap)

> **Goal:** Run Issue and PR automations as first-class citizens in the PDM core without external CI runner/bot patches; for project management, offer Board, Table, and Roadmap views covering both the Repo and Issue/PR layers.

### 8.1 Issue & PR Data and Relation Structure (`metadata/issues-pr.yaml`)
- **Card Types (`Issue Types`):** Type definitions and templates (`templates/issue/`) such as `ECO (Engineering Change Order)`, `Tolerance/Defect`, `New Part Request`, `PR`, etc.
- **Typed Custom Fields vs. Labels:** Alongside free-form `labels`, typed fields such as `single-select` (`card_status`, `priority`), `user/team`, `date`, `number`, `boolean`; writing/reading per field is again bound by the **RBAC ceiling**.
- **First-Class Relation Graph:**
  - `sub_issues` (Parent / Child hierarchy).
  - `blocks` / `blocked_by` (blocking work relationships).
  - `linked_paths` (direct links to specific CAD file paths in the repository or to failed Engine verification records).

### 8.2 In-Core Event and Automation Engine (`workflows/issues-pr.yaml`)
- **Automation Without a Runner:** `issue.opened`, `issue.field_changed`, `issue.sub_issues_completed`, `pr.opened`, `pr.review_submitted`, `pr.ci_completed`, `pr.merged` events are processed directly inside PDM (no CI runner required).
- **Guards and Actions:**
  - E.g. *"A PR cannot be merged until blocking issues are closed or sub-issues are complete"*, *"When a PR opens, automatically assign a reviewer from the relevant team and update `card_status`"*.

### 8.3 Two-Level Project Manager (Board / Table / Roadmap)
Unlike GitHub Projects, Parametron Project Manager offers two complementary views:
1. **Repo / Product Portfolio View (through `metadata/repo.yaml`):** `status` columns of all repositories in the Project (Board), custom fields + live lock/CI/PR status (Table), and target dates (Roadmap). Drag-and-drop actions are subject to `workflows/repo-lifecycle.yaml` rules.
2. **Engineering Work View (through `metadata/issues-pr.yaml`):** Board, Table, and Roadmap tracking of all Issues and PRs from all repositories under the Project; integrated with `workflows/issues-pr.yaml`.

---

## 9. Notification Engine (`.parametron/notifications/`)

> **Goal:** Instead of Gitea/GitHub's coarse, spam-producing single-switch webhooks, run a notification engine as a first-class citizen inside PDM itself that separates events, produces notifications directly for teams/users, and can optionally forward to external webhook/email channels.

### 9.1 Parametron-Native Design (In-App Notifications First)
- **Self-Sufficient Core:** Notification rules do not depend on a third-party chat tool. When a rule triggers, the target is always defined as **PDM users or teams (`project_team_members`)**; notifications are delivered to the Studio client (In-App / WebSocket-SSE).
- **Optional External Adapters (Pluggable Transports):** The same notification rule can optionally be routed to a `webhook` or `email` adapter (through secret endpoints defined at the Project/system level).

### 9.2 Fine-Grained Events and Noise Reduction (Anti-Spam)
- **Separated Events:** Instead of one coarse switch like `issues`, every event is independent:
  - *Issue / PR:* `issue.opened`, `issue.closed`, `issue.title_changed`, `issue.body_edited`, **`issue.checklist_toggled`** (separate event!), `issue.field_changed`, `pr.opened`, `pr.approved`, `pr.merged`.
  - *PDM / CAD:* `repo.created`, `repo.deleted`, `repo.checkin`, `repo.lock_acquired`, `repo.lock_expired`, `repo.lock_transferred`, `repo.lock_force_unlocked`, `repo.metadata_changed`, `ci.failed`, `ci.passed`.
- **Debounce / Coalescing:** If the same user performs several consecutive edits or checklist toggles on the same record within a short window (e.g. 30–60 s), the engine merges them into **one summary notification**.
- **Diff-Only Templates:** Templates carry only the changed field/summary instead of re-printing the full text body.
- **Policy & Visibility Compliant:** A user/team without permission to see the relevant repository (e.g. `in-revision` hiding) does not receive a notification; external webhook forwarding is also subject to scope checks.
- **Asynchronous Delivery via Outbox:** Notification production does not block the main API operation; it is processed asynchronously from a DB outbox queue with retry on external deliveries.

---

## 10. Core Data Model (DB Schema) and API Surface

### 10.1 Core Database Tables

#### A. Project, Membership, and Compiled Policies
- `users`: `{id, username, email, password_hash, is_instance_admin, created_at}`
- `projects`: `{id, slug, name, owner_id, visibility (private|internal|public), config_repo_id, storage_quota_bytes, created_at}`
- `project_team_members`: `{id, project_id, team_slug, user_id, assigned_by, created_at}` *(concrete user-team assignments managed from Studio UI)*
- `compiled_policies`: `{project_id, config_commit_sha, policy_blob_json, updated_at}` *(cache of validated and compiled RBAC + Metadata schemas + Workflow rules when `.parametron` is merged)*

#### B. Repository, Object Storage, Metadata, and Global Lock
- `repositories`: `{id, project_id, slug, default_branch, visibility, forked_from_repo_id (nullable), forked_from_label, forked_from_sha, is_config_repo, created_at}`
- `repo_metadata_values`: `{repo_id, field_key, value_json, updated_by, updated_at}` *(for Kanban and repo-lifecycle automation)*
- `lfs_objects`: `{id, repo_id, sha256, size_bytes, storage_key, created_at}` *(CAD binaries in ObjectStorage)*
- `repo_dependency_graph`: `{repo_id, commit_sha, edges_json, source (local_checkin|runner_engine), updated_at}` *(cached latest known CAD reference graph)*
- `file_locks`: `{id, repo_id, owner_id, lock_group_id, scope (file|dependencies|repo), path, expires_at (nullable), created_at}` *(no `branch` column — global lock across all branches)*
- `checkin_intents`: `{idempotency_key, repo_id, request_hash, base_commit_sha, commit_sha (nullable), changes_json, status (prepared|committed|failed), created_at, updated_at}` *(Write-Ahead Intent + duplicate-commit prevention on network drops; mismatched `request_hash` returns `409 Conflict`)*

#### C. Issue & PR (First-Class Citizens)
> Issue and PRs are kept in a common `work_items` core, centralizing numbering, custom fields, comments, and the relation graph.
- `work_items`: `{id, repo_id, number, kind (issue|pr), issue_type_slug, title, body, state (open|closed|released), author_id, source_branch, target_branch, head_sha, created_at, closed_at}`
- `work_item_metadata_values`: `{work_item_id, field_key, value_json, updated_at}`
- `work_item_relations`: `{id, src_item_id, dst_item_id, relation_type (sub_issue|blocks)}`
- `work_item_linked_paths`: `{work_item_id, file_path}` *(CAD part/assembly path link)*
- `work_item_reviews`: `{id, work_item_id, reviewer_id, status (approved|changes_requested|commented), commit_sha, created_at}`
- `work_item_comments` & `attachments`: Comments and `ObjectStorage` attachments.

#### D. Runner, Job, and Artifact
- `runners`: `{id, project_id (nullable=global), name, token_hash, os, engine_version, adapters_json, license_slots_json, status, last_heartbeat_at}`
- `jobs`: `{id, repo_id, commit_sha, work_item_id (nullable), trigger_event, workflow_name, status (queued|running|passed|failed|canceled), runner_id, normalized_record_json, started_at, finished_at}`
- `artifacts`: `{id, job_id, repo_id, commit_sha, name, content_type, size_bytes, storage_key, created_at}`

#### E. Notification Engine (First-Class Citizens)
- `notifications`: `{id, project_id, repo_id, recipient_user_id, event_type, actor_id, target_type, target_id, summary_payload_json, is_read, read_at, created_at}` *(Studio In-App notification box and live stream)*
- `notification_outbox`: `{id, project_id, event_type, dedup_key, payload_json, debounce_until, status (pending|dispatched|failed), retry_count, created_at}` *(Debounce/coalescing and asynchronous delivery queue)*
- `webhook_endpoints`: `{id, project_id, slug, target_type (webhook|email), url_or_config_encrypted, secret_encrypted, is_enabled, created_at}` *(optional external channel routing)*

#### F. Audit Log (Append-Only Compliance Record — Gitea `models/audit` Lesson)
- `audit_events`: `{id, action, actor_id, actor_credential, impersonator_id (nullable), scope_type (system|project|repo), scope_id, origin (studio|runner|api), ip_address, metadata_json, created_at}` *(the PDM database role has no `UPDATE`/`DELETE` privilege; only `INSERT`/`SELECT` and JSONL export are supported.)*

### 10.2 Core API Surface (OpenAPI / REST)
- **Project & Views:**
  - `GET /api/v1/projects`, `POST /api/v1/projects`
  - `PUT /api/v1/projects/{p}/teams/{team}/members` *(UI membership assignment)*
  - `GET /api/v1/projects/{p}/views/{repo|work-items}` *(Board / Table / Roadmap data + active lock/CI summary)*
  - `POST /api/v1/projects/{p}/policy/validate` *(pre-commit validation for `.parametron` changes)*
- **Workspace (Check-out / Check-in / Lock):**
  - `POST /api/v1/repos/{r}/checkout` *(atomic lock by scope + `base_commit_sha` + file tree + S3 `ServeDirectURL` download links)*
  - `POST /api/v1/repos/{r}/checkin` *(quota check + S3 presigned uploads + `base_commit_sha`/`idempotency_key`/`request_hash` + `changes` list + server-side atomic Git commit + optional reference graph + `first_checkin`/CI trigger)*
  - `POST /api/v1/repos/{r}/locks/heartbeat` & `POST /api/v1/repos/{r}/locks/{id}/transfer`
  - `DELETE /api/v1/repos/{r}/locks/{lock_or_group_id}`
- **Repo Lifecycle & Hard Fork:**
  - `PATCH /api/v1/repos/{r}/metadata` *(RBAC + `repo-lifecycle.yaml` guard & action evaluation)*
  - `POST /api/v1/repos/{r}/fork` *(independent hard fork + provenance tag)*
- **WorkItems (Issue & PR):**
  - `POST/PATCH /api/v1/repos/{r}/work-items` *(custom fields, relations, review, `issues-pr.yaml` automation, and PR merge)*
- **Notifications (In-App + Stream + Webhook Management):**
  - `GET /api/v1/notifications` & `GET /api/v1/notifications/stream` *(Studio In-App notification box and WebSocket/SSE live stream)*
  - `POST /api/v1/notifications/read` *(mark as read)*
  - `POST/PATCH /api/v1/projects/{p}/webhooks` *(optional external webhook/email routing)*
- **Runner Protocol (Outbound Polling):**
  - `POST /api/v1/runner/register` & `POST /api/v1/runner/heartbeat`
  - `POST /api/v1/runner/tasks/pick` *(semaphore-protected job pick + job-scoped token issuance)*
  - `POST /api/v1/runner/jobs/{id}/complete` *(normalized record + artifact presigned upload)*
- **Audit Log & Operations:**
  - `GET /api/v1/projects/{p}/audit-events` *(filtering + JSONL export)*

---

## 11. Phased Implementation Roadmap

> **Scope Note:** `Parametron Studio` (desktop UI/UX) is out of scope for Phases 1–3. The PDM-owned production readiness slice of Phase 4 is implementation-complete in `parametron-pdm`; the desktop client implementation is tracked in the `parametron-studio` repository (current Phase: [Studio desktop client foundation](https://github.com/parametron-io/parametron-studio/issues/1)). During Phases 1–3, all flows are verified through the PDM HTTP API / a simple CLI and CI-first; the reference graph also comes only from Engine during Phases 1–3.

### Phase 1 — "Hello, CAD" MVP (Core PDM & CI-First)
- 1 Project, 1 Repo, 1 User (fixed/basic identity), Bare Git + `ObjectStorage` (`local` / `MinIO` + `ServeDirectURL`).
- Global `FileLock` (`file` scope only) + `checkout`/`checkin` with Write-Ahead Intent (`checkin_intents` Prepare/Finalize/Recovery) + Orphan S3 GC.
- 1 Parametron-Native Runner (job-scoped token), 1 Engine job (fixed `ci.yml`), 1 artifact (STEP), and basic `audit_events` (`checkin`, `lock_acquired`).

### Phase 2 — Collaboration, Workflow, `dependencies` & Notification Engine
- `dependencies` scope locking (through the Engine reference graph), `lock_policy` (`expires_at`, `heartbeat`, `transfer`), basic `.parametron` RBAC & `compiled_policies`.
- `WorkItem` (Issue & PR) core, typed custom fields, `sub_issue` / `blocks` / `linked_paths` relations, hybrid merge (`released`), and `workflows/issues-pr.yaml`.
- Parametron-native Notification Engine (`notifications`, `notification_outbox`, debounce/diff-only).

### Phase 3 — Scale, Project Manager & Advanced Features
- Hard Fork + `forked_from_label` + two-stage intentional sync flow.
- Two-level Project Manager views (`Board`, `Table`, `Roadmap`).
- Optional external notification adapters (`webhook`, `email`), `storage_quota_bytes` limits, generic `shell`/`container` Runner executor, and Hybrid Backup/Restore automation (`DB + S3 + bare Git`).

### Phase 4 — Parametron Studio (Desktop Client)
- **PDM-owned production readiness slice:** production auth/config/S3/runner/delivery security/observability/Studio-facing browsing/attachments/lifecycle/release validation and operations runbook are implemented in `parametron-pdm`.
- **Desktop client (`parametron-studio`):** desktop UI/UX, `~/.parametron/cache/<sha256>` local content cache, In-App notification stream, opening files in the local CAD application, and CAD-aware additional lock (`checkout --append`) flows. Implementation-local stack decisions and Phase tasks live in `parametron-studio`.
