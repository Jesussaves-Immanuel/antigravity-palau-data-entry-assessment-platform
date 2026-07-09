# 12. Training Module

## Metadata

| Field | Value |
| --- | --- |
| Document ID | DTM-001 |
| Document Name | Training Module |
| Project | Palau Data Entry Assessment Platform (DEAP) |
| Repository Version | v1.0 |
| Document Version | 1.0 |
| Status | Draft for Implementation |
| Created Date | 2026-07-09 |
| Owner | DEAP Product and Engineering Team |
| Primary Audience | AI coding platforms, software engineers, QA engineers, product owners, administrators |
| Source of Truth | Repository documents and approved DEAP requirements |

## Document Purpose

This document defines the implementation-ready specification for the DEAP Training Module. The Training Module delivers post-qualification learning content, tracks Volunteer progress through structured modules, supports live training session attendance, and prepares qualified Volunteers for certificate eligibility.

Training is a gated workflow stage. It unlocks only after Admin qualification approval and must complete before certificate issuance. Training must never substitute for assessment scoring, Admin review, or qualification decisions.

This document gives AI coding platforms a clear contract for training data models, unlock rules, progress tracking, live session management, certification eligibility integration, permissions, APIs, UI behavior, acceptance criteria, and implementation boundaries.

## Dependencies

This document depends on and must remain consistent with:

| Dependency | Relationship |
| --- | --- |
| `00_Project_Charter_v1.0.md` | Defines training-after-qualification policy and certification prerequisites. |
| `01_Requirements_Consolidation.md` | Defines consolidated training workflow and Admin content management expectations. |
| `02_Domain_Model.md` | Defines Training Module, Training Progress, Live Training Session, and Volunteer relationships. |
| `03_Data_Dictionary.md` | Defines canonical fields `VOL-009`, `TRN-001` through `TRN-013`, and `CRT-001` through `CRT-008`. |
| `04_Functional_Specification.md` | Defines functional training requirements `TRN-FR-001` through `TRN-FR-006` and certification gates. |
| `05_UX_UI_Specification.md` | Defines locked/unlocked training UI, module list, completion states, and Admin training management screens. |
| `06_Design_System.md` | Defines locked states, progress indicators, and training component standards. |
| `07_Database_Design.md` | Defines `training_modules`, `training_progress`, `live_training_sessions`, and `live_training_attendance`. |
| `08_API_Specification.md` | Defines `/api/v1/training` endpoint group and `TRAINING_LOCKED` error behavior. |
| `09_Assessment_Engine.md` | Defines assessment boundaries; training does not alter attempt scoring or qualification logic. |
| `10_Template_Engine.md` | Defines optional `training` template type for post-qualification exercises. |
| `11_Gamification_Engine.md` | Defines optional training completion reward events after qualification. |

## Scope

The Training Module includes:

- Training unlock after Admin qualification approval.
- Training lock enforcement for unqualified Volunteers.
- Training module catalog management.
- Volunteer module progress tracking.
- Module start and completion workflows.
- Live training session scheduling visibility.
- Live training attendance recording.
- Volunteer training status aggregation (`VOL-009`).
- Certification eligibility evaluation after training completion.
- Training-related notifications and audit events.
- Admin and Admin Assistant content management boundaries.
- Gamification event emission for training milestones.

The Training Module does not include:

- Assessment scoring or mission gating.
- Admin qualification approval decisions.
- Certificate issuance or revocation.
- Certificate PDF generation internals.
- Full video hosting platform design beyond content URL references.
- Production Salesforce integration or live system access.
- Gamification rank or badge definition management.

## Mandatory Requirements vs AI Creative Freedom

### Mandatory Requirements

AI coding tools must implement the following exactly:

- Training must remain locked until Volunteer `qualification_status` is `qualified`.
- Unqualified Volunteers must receive `TRAINING_LOCKED` when accessing training content APIs.
- Training unlock must occur only after Admin qualification approval, not after automatic assessment pass alone.
- Training completion must be required before certificate issue.
- Only Admin users may issue certificates; training completion alone must not auto-issue certificates.
- Training progress records must be unique per `(volunteer_id, module_id)`.
- Progress status must use approved enum values: `locked`, `not_started`, `in_progress`, `completed`.
- Progress cannot move from `locked` to active states unless Volunteer is qualified.
- `started_at` must be set when a module enters `in_progress` after qualification.
- `completed_at` must be set when a module enters `completed`.
- All required modules must be completed before Volunteer certification eligibility is satisfied.
- Live training attendance must be recorded when live training is configured as mandatory for completion.
- Admin Assistants may manage training materials only where explicitly permitted; they must not issue certificates.
- Training content management actions must be auditable.
- Training UI must show locked state with clear reason before qualification.
- Training must not expose assessment expected answers or scoring keys.
- Historical training progress must not be deleted when modules are archived.

### AI Creative Freedom

AI coding tools may choose implementation details for:

- Module content presentation layout.
- Video or document viewer component selection.
- Progress bar visualization style.
- Live session reminder timing.
- Internal eligibility calculation caching.
- Background jobs for training status aggregation.
- Module ordering UI refinements within `display_order` constraints.
- Optional module categories or tags if they do not alter completion rules.
- Content upload storage provider for `content_url` assets.

Creative freedom must never override qualification gates, certification gates, role permissions, audit requirements, or Data Dictionary field meanings.

## Core Concepts

### Training Module

A Training Module is a unit of post-qualification learning content.

Canonical table:

- `training_modules`

Key fields:

| Field ID | Name | Purpose |
| --- | --- | --- |
| `TRN-001` | `module_code` | Stable unique identifier for APIs and configuration. |
| `TRN-002` | `title` | User-visible module name. |
| `TRN-003` | `description` | Optional module overview. |
| `TRN-004` | `content_url` | Link to uploaded or hosted training material. |
| `TRN-005` | `display_order` | Ascending sort order in Volunteer module list. |

Lifecycle status uses system field `SYS-009` with values `draft`, `published`, `archived`.

Only `published` modules appear in Volunteer training catalogs.

### Training Progress

Training Progress tracks a Volunteer's state for each module.

Canonical table:

- `training_progress`

Key fields:

| Field ID | Name | Purpose |
| --- | --- | --- |
| `TRN-006` | `volunteer_id` | Owning Volunteer. |
| `TRN-007` | `module_id` | Referenced Training Module. |
| `TRN-008` | `progress_status` | Current progress state. |
| `TRN-009` | `started_at` | Timestamp when module work began. |
| `TRN-010` | `completed_at` | Timestamp when module was completed. |

### Volunteer Training Status

Volunteer aggregate training status is stored on the Volunteer record.

Field:

| Field ID | Name | Approved Values |
| --- | --- | --- |
| `VOL-009` | `training_status` | `locked`, `unlocked`, `in_progress`, `completed` |

State transitions:

| From | To | Trigger |
| --- | --- | --- |
| `locked` | `unlocked` | Admin approves qualification. |
| `unlocked` | `in_progress` | Volunteer starts first module. |
| `in_progress` | `completed` | All required modules and mandatory live attendance satisfied. |

### Live Training Session

A Live Training Session represents a scheduled instructor-led session.

Canonical table:

- `live_training_sessions`

Key fields:

| Field ID | Name | Purpose |
| --- | --- | --- |
| `TRN-011` | `session_name` | User-visible session title. |
| `TRN-012` | `scheduled_at` | Timezone-aware scheduled datetime. |

### Live Training Attendance

Live Training Attendance records whether a qualified Volunteer attended a session.

Canonical table:

- `live_training_attendance`

Key field:

| Field ID | Name | Purpose |
| --- | --- | --- |
| `TRN-013` | `attended` | Boolean attendance flag required when live training is mandatory. |

## Training Unlock Workflow

Training unlock is a controlled transition triggered by Admin qualification approval.

### Unlock Preconditions

All must be true:

1. Volunteer `qualification_status` is `qualified`.
2. Admin review record exists with approved qualification decision.
3. Approval was performed by a user with role `admin`.

### Unlock Actions

When training unlocks, the backend must:

1. Set Volunteer `training_status` to `unlocked`.
2. Initialize or update `training_progress` rows for all published modules with `progress_status` `not_started` (or `locked` converted to `not_started`).
3. Emit `training.unlocked` notification event.
4. Write audit log entry for training unlock.
5. Optionally emit gamification event if configured post-qualification rewards exist.

### Locked Access Behavior

When a Volunteer is not qualified:

- Training navigation remains visible but locked in UI.
- Training APIs return `TRAINING_LOCKED` (HTTP 409).
- No module content URLs are returned.
- No progress start or complete actions are permitted.

## Module Lifecycle

### 1. Create Draft Module

Admin or permitted Admin Assistant creates module with metadata and optional content URL.

Validation:

- `module_code` must be unique.
- `title` is required.
- `display_order` is required.

### 2. Publish Module

Admin publishes module for Volunteer visibility.

Rules:

- Published modules appear in qualified Volunteer catalogs.
- Publishing does not retroactively alter completed progress for archived module versions unless explicitly migrated with audit.

### 3. Archive Module

Admin archives module to remove it from new Volunteer assignments.

Rules:

- Archived modules must not appear in new progress initialization.
- Existing progress and completion records remain for audit and certification history.

## Progress Workflow

### Start Module

Endpoint: `POST /api/v1/training/progress/{moduleId}/start`

Rules:

- Caller must be authenticated Volunteer.
- Volunteer must be qualified.
- Module must be `published`.
- Progress transitions from `not_started` to `in_progress`.
- Set `started_at` if not already set.
- Update Volunteer `training_status` to `in_progress` if previously `unlocked`.

### Complete Module

Endpoint: `POST /api/v1/training/progress/{moduleId}/complete`

Rules:

- Caller must be authenticated Volunteer unless Admin-managed completion is explicitly approved for exceptional cases.
- Module progress must be `in_progress`.
- Set `completed_at`.
- Set progress status to `completed`.
- Evaluate certification eligibility.
- Emit audit event.
- Optionally emit gamification `training.module_completed` reward event.

### Completion Evaluation

After each module completion, evaluate:

1. All published required modules have `progress_status` `completed`.
2. Mandatory live training attendance requirements are satisfied.

If all conditions pass:

- Set Volunteer `training_status` to `completed`.
- Set Volunteer `certification_status` to eligible pending Admin certificate issue per `04_Functional_Specification.md`.
- Notify Admins that Volunteer is ready for certificate review if configured.

## Live Training Model

### Session Visibility

Qualified Volunteers may view scheduled live sessions through training UI and APIs.

Admins manage session creation and updates.

### Attendance Recording

Endpoint: `POST /api/v1/training/live-sessions/{sessionId}/attendance`

Roles: Admin, Admin Assistant if permitted.

Rules:

- Attendance records are unique per `(live_training_session_id, volunteer_id)`.
- Attendance updates must be audited.
- If live attendance is mandatory, certification eligibility must not pass until required sessions are marked attended.

## Certification Eligibility Integration

Training completion is a mandatory prerequisite for certificate issue.

The Training Module must expose eligibility state derived from:

- Volunteer `training_status` equals `completed`.
- All required module progress rows are `completed`.
- Mandatory live attendance satisfied.

The Training Module must not:

- Issue certificates.
- Set `VOL-011` (`ready_for_salesforce`) directly.
- Bypass Admin certificate issue workflow.

Certificate issue remains owned by Admin-only certification APIs in `08_API_Specification.md`.

## Gamification Integration

Training may emit trusted reward events after qualification:

| Event Key | Source | Typical Reward |
| --- | --- | --- |
| `training.module_completed` | Module completion | XP and optional `TRAINING_COMPLETE` badge |

Rules:

- No training gamification rewards before qualification.
- Rewards must be idempotent per module completion.
- Gamification must not imply certificate issuance or Salesforce readiness.

See `11_Gamification_Engine.md` for reward processing rules.

## Notification Integration

Training-related notification types:

| Notification Type | Trigger |
| --- | --- |
| `training_unlocked` | Training becomes available after qualification. |
| `reminder` | Optional live session reminder before `scheduled_at`. |
| System notification to Admin | Volunteer completes all required training. |

Notifications must deep link to `/volunteer/training` or relevant Admin queue where applicable.

## User Interface Requirements

Volunteer training UI must follow `05_UX_UI_Specification.md` Section 18.

### Locked State

Before qualification, display:

- Locked status badge.
- Explanation that training unlocks after qualification.
- Current qualification status.
- Return to dashboard action.

### Unlocked State

After qualification, display:

- Module list sorted by `display_order`.
- Module status per progress row.
- Start or continue actions.
- Completion markers.
- Live session schedule when available.

### Completion State

When all required training is complete:

- Show completion confirmation.
- Explain certificate eligibility and pending Admin issue step.
- Hide start actions for completed modules.

Admin training management UI route: `/admin/training`.

Required Admin capabilities:

- Create, update, publish, and archive modules.
- Manage live session schedule.
- Record attendance.
- View Volunteer training progress in Volunteer Detail.

## Admin Requirements

| Actor | Capability |
| --- | --- |
| Admin | Full training module CRUD, live session management, attendance recording, progress inspection. |
| Admin Assistant | Module and material assistance where permitted; no certificate issue; no qualification approval. |
| Volunteer | View and complete assigned modules after qualification only. |

Admin Assistants must be blocked from endpoints that mutate certification or qualification state through training workflows.

## API Contract Alignment

Training APIs are defined in `08_API_Specification.md` Section 22.

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/training/modules` | List modules for Volunteer or Admin view. |
| `POST /api/v1/training/modules` | Create module. |
| `PATCH /api/v1/training/modules/{moduleId}` | Update module. |
| `POST /api/v1/training/progress/{moduleId}/start` | Start module progress. |
| `POST /api/v1/training/progress/{moduleId}/complete` | Complete module progress. |
| `GET /api/v1/training/live-sessions` | List live sessions. |
| `POST /api/v1/training/live-sessions/{sessionId}/attendance` | Record attendance. |

Standard errors:

| Code | HTTP | Meaning |
| --- | --- | --- |
| `TRAINING_LOCKED` | 409 | Training access before qualification. |
| `FORBIDDEN` | 403 | Caller lacks role permission. |
| `NOT_FOUND` | 404 | Module or session not found. |
| `VALIDATION_ERROR` | 422 | Invalid progress transition or missing required fields. |

## Database Alignment

Training persistence is defined in `07_Database_Design.md` Section 16.

| Table | Purpose |
| --- | --- |
| `training_modules` | Module catalog metadata. |
| `training_progress` | Volunteer progress by module. |
| `live_training_sessions` | Scheduled sessions. |
| `live_training_attendance` | Attendance records. |

Constraints:

- Unique `(volunteer_id, module_id)` on `training_progress`.
- Progress cannot activate from locked without qualification.
- Attendance linked to qualified Volunteers only.

## Permission Model

| Action | Volunteer | Admin Assistant | Admin |
| --- | --- | --- | --- |
| View locked training screen | Yes | N/A | N/A |
| Access module content | After qualification | N/A | Yes for preview |
| Start/complete module | After qualification | No | Managed completion if approved |
| Create/update modules | No | If permitted | Yes |
| Record attendance | No | If permitted | Yes |
| Issue certificate | No | No | Yes |

All permissions must be enforced server-side.

## Audit Requirements

The following actions must produce audit log entries:

| Action | Entity Type |
| --- | --- |
| Training unlocked | `volunteer` |
| Module created/updated/published/archived | `training_module` |
| Module started | `training_progress` |
| Module completed | `training_progress` |
| Live session created/updated | `live_training_session` |
| Attendance recorded/updated | `live_training_attendance` |
| Volunteer training status changed | `volunteer` |

Audit fields follow `AUD-001` through `AUD-008`.

## Functional Requirements

### DTM-FR-001: Enforce Training Lock

The system must keep training locked until Volunteer qualification is approved by Admin.

Acceptance:

- Unqualified Volunteers cannot start modules.
- APIs return `TRAINING_LOCKED`.

### DTM-FR-002: Unlock Training After Qualification

The system must unlock training when Admin approves qualification.

Acceptance:

- `VOL-009` transitions from `locked` to `unlocked`.
- Notification is sent.

### DTM-FR-003: Display Published Module Catalog

The system must show published modules to qualified Volunteers ordered by `display_order`.

Acceptance:

- Draft and archived modules are excluded from Volunteer catalog.

### DTM-FR-004: Track Module Progress

The system must track start and completion timestamps per module.

Acceptance:

- Progress is persisted per Volunteer and module.
- Status enum values are enforced.

### DTM-FR-005: Support Live Training Attendance

The system must record live session attendance when configured.

Acceptance:

- Attendance is auditable.
- Mandatory attendance gates certification eligibility.

### DTM-FR-006: Evaluate Training Completion

The system must determine when all required training is complete.

Acceptance:

- `VOL-009` becomes `completed` when requirements satisfied.
- Certificate issue remains blocked until Admin action.

### DTM-FR-007: Manage Training Content

Admins and permitted Admin Assistants must manage modules and sessions.

Acceptance:

- CRUD operations respect role boundaries.
- Content changes are audited.

### DTM-FR-008: Integrate Notifications and Gamification

The system must emit training notifications and optional gamification events.

Acceptance:

- Events are idempotent where required.
- No gamification before qualification.

### DTM-FR-009: Preserve Historical Progress

The system must retain training progress when modules are archived.

Acceptance:

- Completed history remains visible in Admin Volunteer Detail.

### DTM-FR-010: Enforce Certification Gate

The system must block certificate eligibility until training completion.

Acceptance:

- Certificate APIs reject issue before training complete.

## Business Rules

| Rule ID | Rule |
| --- | --- |
| DTM-BR-001 | Assessment pass alone does not unlock training. |
| DTM-BR-002 | Training unlock requires Admin qualification approval. |
| DTM-BR-003 | Training completion is required before certificate issue. |
| DTM-BR-004 | Certificate issue requires Admin action; training completion is not sufficient alone. |
| DTM-BR-005 | Progress cannot skip from `locked` to `completed`. |
| DTM-BR-006 | Module codes must remain stable across published versions. |
| DTM-BR-007 | Archived modules must not be assigned to new Volunteers. |
| DTM-BR-008 | Live attendance must be recorded by authorized Admin roles. |
| DTM-BR-009 | Training must not alter assessment scores or attempt history. |
| DTM-BR-010 | Admin Assistants cannot issue certificates through training workflows. |

## Non-Functional Requirements

| Requirement ID | Requirement |
| --- | --- |
| DTM-NFR-001 | Training unlock and progress updates must be transactional. |
| DTM-NFR-002 | Module list APIs must respond within acceptable dashboard load targets. |
| DTM-NFR-003 | Content URLs must use secure HTTPS where externally hosted. |
| DTM-NFR-004 | Training screens must be mobile-responsive per `06_Design_System.md`. |
| DTM-NFR-005 | Progress actions must be idempotent where retry-safe. |
| DTM-NFR-006 | Audit writes must not block primary user flow on transient failure; failures must be retried or surfaced to operations. |

## Edge Cases

| ID | Scenario | Expected Behavior |
| --- | --- | --- |
| DTM-EC-001 | Volunteer qualified while viewing locked training screen. | Revalidate on navigation or action; unlock without requiring re-login if session valid. |
| DTM-EC-002 | Module archived while Volunteer is in progress. | Allow completion of in-progress module if already started; do not assign to new Volunteers. |
| DTM-EC-003 | Duplicate start request. | Return current progress without error or idempotent success. |
| DTM-EC-004 | Complete without start. | Reject with `VALIDATION_ERROR` or auto-start per approved single-action policy with audit. |
| DTM-EC-005 | Admin revokes qualification after training started. | Training access must be re-locked; document policy for in-progress progress retention with audit. |
| DTM-EC-006 | No published modules exist. | Show empty state explaining Admin configuration pending. |
| DTM-EC-007 | Content URL unavailable. | Show actionable error; do not mark module complete automatically. |
| DTM-EC-008 | Admin Assistant attempts attendance without permission. | Return `FORBIDDEN` and audit if required. |
| DTM-EC-009 | All modules complete but live attendance missing. | Keep `training_status` `in_progress`; block certification eligibility. |
| DTM-EC-010 | Concurrent module completions. | Serialize eligibility evaluation; emit single completion transition. |

## Acceptance Criteria

| ID | Criteria |
| --- | --- |
| DTM-AC-001 | Unqualified Volunteer sees locked training UI and cannot access content. |
| DTM-AC-002 | Qualified Volunteer sees module list and can start modules. |
| DTM-AC-003 | Module progress persists across sessions. |
| DTM-AC-004 | Completing all required modules sets Volunteer training status to completed. |
| DTM-AC-005 | Certificate issue remains blocked until training completion and Admin issue action. |
| DTM-AC-006 | Live attendance can be recorded by authorized Admin roles. |
| DTM-AC-007 | Training unlock sends notification to Volunteer. |
| DTM-AC-008 | Admin can manage modules and sessions from Admin Portal. |
| DTM-AC-009 | Training actions produce audit log entries. |
| DTM-AC-010 | APIs enforce role permissions and return standard error codes. |

## AI Implementation Guidance

### Recommended Implementation Modules

| Module | Responsibility |
| --- | --- |
| `trainingModuleService` | Module catalog CRUD and lifecycle. |
| `trainingProgressService` | Start, complete, and eligibility evaluation. |
| `trainingUnlockService` | React to qualification approval events. |
| `liveTrainingService` | Session and attendance management. |
| `trainingNotificationAdapter` | Emit training notifications. |
| `trainingAuditAdapter` | Write audit entries. |

### Server-Side Rules

- Enforce qualification gate on every training mutation.
- Compute eligibility server-side after each completion.
- Never trust client-reported completion without authoritative action.
- Initialize progress rows atomically on unlock.

### Client-Side Rules

- Show locked state before qualification.
- Disable start/complete actions when API reports locked state.
- Refresh progress after start and complete actions.
- Surface certification eligibility messaging without implying certificate issued.

### Event Integration Guidance

Subscribe to:

- `admin.qualification_approved` → unlock training.
- `training.module_completed` → gamification optional reward.
- `training.all_completed` → Admin notification optional.

### Testing Guidance

- Test locked access for each qualification status except `qualified`.
- Test unlock after Admin approval.
- Test progress transitions and timestamp fields.
- Test eligibility with and without live attendance.
- Test Admin Assistant permission boundaries.
- Test idempotent start and complete retries.

### AI Coding Guardrails

AI coding tools must not:

- Unlock training on automatic assessment pass alone.
- Auto-issue certificates on training completion.
- Delete training progress history.
- Expose module content to unqualified Volunteers.
- Store assessment scoring keys in training content responses.

AI coding tools may:

- Add module preview for Admins.
- Add optional training quizzes if they do not alter certification gates.
- Add download fallback for offline content.
- Add calendar export for live sessions.

## Traceability Matrix

| Training Area | Source Dependency | Implementation Target |
| --- | --- | --- |
| Unlock policy | `00_Project_Charter_v1.0.md`, `04_Functional_Specification.md` | Qualification approval handler |
| Module fields | `03_Data_Dictionary.md` | `training_modules` |
| Progress fields | `03_Data_Dictionary.md` | `training_progress` |
| Live sessions | `03_Data_Dictionary.md` | `live_training_sessions`, `live_training_attendance` |
| Volunteer status | `03_Data_Dictionary.md` | `volunteers.training_status` |
| UI behavior | `05_UX_UI_Specification.md` | `/volunteer/training`, `/admin/training` |
| API contract | `08_API_Specification.md` | `/api/v1/training` |
| Certification gate | `04_Functional_Specification.md`, `08_API_Specification.md` | Certificate issue precondition |
| Gamification | `11_Gamification_Engine.md` | Post-qualification reward events |
| Audit | `03_Data_Dictionary.md` | `audit_logs` |

## Completion Standard

The Training Module is complete when DEAP can safely lock training before qualification, unlock training only after Admin approval, deliver and track module progress for qualified Volunteers, record live attendance where required, determine training completion accurately, integrate with notifications and optional gamification, and preserve certification gates without contradicting assessment, qualification, or certificate workflows.
