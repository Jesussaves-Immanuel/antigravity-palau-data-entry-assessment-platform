# 13. Admin Portal

## Metadata

| Field | Value |
| --- | --- |
| Document ID | DAP-001 |
| Document Name | Admin Portal |
| Project | Palau Data Entry Assessment Platform (DEAP) |
| Repository Version | v1.0 |
| Document Version | 1.0 |
| Status | Draft for Implementation |
| Created Date | 2026-07-09 |
| Owner | DEAP Product and Engineering Team |
| Primary Audience | AI coding platforms, software engineers, QA engineers, UX designers, administrators, product owners |
| Source of Truth | Repository documents and approved DEAP requirements |

## Document Purpose

This document defines the implementation-ready specification for the DEAP Admin Portal. The Admin Portal is the operational control center for managing Volunteers, review queues, assessment history, templates, datasets, training content, live training attendance, certificate operations, analytics visibility, notifications, and audit review.

The Admin Portal must help authorized staff operate DEAP without developer dependency while preserving all approved workflow rules, role restrictions, assessment integrity, template versioning, dataset preservation, training gates, certification gates, and audit requirements.

This document gives AI coding platforms a clear contract for Admin and Admin Assistant capabilities, screen behavior, permission boundaries, API integration, business rules, edge cases, acceptance criteria, and implementation guidance.

## Dependencies

This document depends on and must remain consistent with:

| Dependency | Relationship |
| --- | --- |
| `00_Project_Charter_v1.0.md` | Defines Admin and Admin Assistant roles, workflow boundaries, training, certification, and gamification principles. |
| `01_Requirements_Consolidation.md` | Defines Admin Portal as an approved architecture component and establishes template, review, and training requirements. |
| `02_Domain_Model.md` | Defines Admin, Admin Assistant, Volunteer, Assessment Attempt, Admin Review, Template, Dataset, Training, Certificate, Notification, and Audit Log entities. |
| `03_Data_Dictionary.md` | Defines canonical fields used by Admin Portal screens and workflows. |
| `04_Functional_Specification.md` | Defines Admin Portal functional requirements `ADM-FR-001` through `ADM-FR-010` and Admin Assistant requirements `ADA-FR-001` through `ADA-FR-007`. |
| `05_UX_UI_Specification.md` | Defines Admin dashboard, Volunteer management, review controls, template, dataset, analytics, notification, and audit UI behavior. |
| `06_Design_System.md` | Defines status badges, tables, dialogs, locked states, warnings, and responsive Admin UI standards. |
| `07_Database_Design.md` | Defines persistence for Volunteers, attempts, reviews, templates, datasets, training, certificates, notifications, analytics, and audit logs. |
| `08_API_Specification.md` | Defines Admin-facing APIs, role rules, endpoint groups, errors, and audit behavior. |
| `09_Assessment_Engine.md` | Defines assessment attempt immutability, scoring outputs, Admin review handoff, and expected-answer protection. |
| `10_Template_Engine.md` | Defines template management, versioning, publish, archive, preview, and immutability behavior. |
| `11_Gamification_Engine.md` | Defines gamification boundaries and Admin visibility without qualification or certification authority. |
| `12_Training_Module.md` | Defines training management, live attendance, training completion, and certificate eligibility gates. |

## Scope

The Admin Portal includes:

- Admin dashboard.
- Admin Assistant dashboard with restricted actions.
- Volunteer search, filtering, sorting, and detail views.
- Assessment attempt history review.
- Admin review queue.
- Qualification approval and rejection.
- Training queue and training progress visibility.
- Training module and live session management.
- Live training attendance recording.
- Certification queue.
- Certificate issue, revoke, and download metadata access.
- Template management access.
- Dataset management access.
- Gamification profile and badge visibility where permitted.
- Analytics dashboard access.
- Notification review where relevant.
- Audit log viewing.
- File and asset upload support where permitted.
- Permission-aware UI behavior.

The Admin Portal does not include:

- Assessment scoring algorithms.
- Direct mutation of submitted assessment attempts.
- Direct mutation of published templates.
- Direct mutation of historical dataset items used by attempts.
- Training unlock without Admin qualification approval.
- Certificate issue without training completion.
- Salesforce production synchronization.
- Public Volunteer-facing assessment screens except read-only support views.

## Mandatory Requirements vs AI Creative Freedom

### Mandatory Requirements

AI coding tools must implement the following exactly:

- Admin Portal permissions must be enforced by backend APIs, not only by UI hiding.
- Admin Assistants must not approve or reject final qualification.
- Admin Assistants must not issue, revoke, or reissue certificates.
- Admin Assistants must not change system settings.
- Admin review approval must verify automatic pass conditions before qualification.
- Admin review approval must unlock training in the same trusted workflow.
- Rejection must require `qualification_reason`.
- Certificate issue must verify qualification and training completion.
- Certificate revocation must require a reason and audit entry.
- Assessment attempts must remain immutable and read-only in the portal.
- Expected answers must not be exposed during active assessments.
- Published templates must not be edited in place.
- Published datasets or dataset items used by historical attempts must remain reviewable.
- Archived templates and datasets must not disappear from historical attempt review.
- All critical Admin actions must create immutable audit records.
- The portal must clearly distinguish automatic pass from final qualification.
- The portal must clearly distinguish training completion from certificate issue.
- The portal must use canonical field meanings from `03_Data_Dictionary.md`.

### AI Creative Freedom

AI coding tools may choose implementation details for:

- Admin dashboard layout.
- Table density controls.
- Search result presentation.
- Filter UI patterns.
- Chart and analytics visualization style.
- Bulk selection UI for read-only reporting actions.
- Empty state copy.
- Internal route names, as long as approved routes remain supported.
- Component composition.
- State management and caching strategy.
- Admin-only convenience views.

Creative freedom must never override role permissions, workflow order, attempt immutability, qualification rules, training unlock rules, certification rules, template versioning, dataset preservation, audit requirements, or Data Dictionary field meanings.

## Portal Roles

### Admin

An Admin is a trusted operational user with authority to:

- View and search Volunteers.
- View assessment history and attempt details.
- Approve or reject final qualification.
- Manage assessments where supported.
- Manage templates and template versions.
- Manage datasets and dataset items.
- Manage training modules and live sessions.
- Record or oversee live training attendance.
- Issue and revoke certificates.
- View analytics.
- View audit logs.
- Manage permitted operational content.

### Admin Assistant

An Admin Assistant is an operational support user with restricted authority.

Allowed capabilities:

- Monitor Volunteer progress.
- View Volunteer details where permitted.
- View assessment history where permitted.
- Assist with templates and datasets where permitted.
- Upload training materials where permitted.
- Assist with training modules and live attendance where permitted.
- Generate or view reports where permitted.
- View analytics where permitted.

Prohibited capabilities:

- Final qualification approval.
- Qualification rejection.
- Certificate issue.
- Certificate revocation.
- Certificate reissue.
- System setting changes.
- Permission escalation.
- Any workflow action equivalent to final approval or certification through another screen.

## Admin Portal Navigation

Recommended Admin Portal routes:

| Route | Screen | Admin | Admin Assistant |
| --- | --- | --- | --- |
| `/admin` | Admin Dashboard | Full access | Restricted dashboard |
| `/admin/volunteers` | Volunteer Management | Full access | View/support access |
| `/admin/volunteers/:volunteerId` | Volunteer Detail | Full access | Restricted controls |
| `/admin/reviews` | Review Queue | Approve/reject | View only if permitted, no final actions |
| `/admin/templates` | Template Management | Full lifecycle | Assist where permitted, no publish/archive unless explicitly allowed by API |
| `/admin/datasets` | Dataset Management | Full lifecycle | Assist where permitted, no publish/archive unless explicitly allowed by API |
| `/admin/training` | Training Management | Full training management | Assist where permitted |
| `/admin/certificates` | Certification Management | Issue/revoke | No access to issue/revoke controls |
| `/admin/analytics` | Analytics | Full access | View if permitted |
| `/admin/audit-logs` | Audit Logs | Full access | No access unless explicitly approved |
| `/admin/settings` | System Settings | Admin only | No access |

If route names differ in implementation, they must preserve the same capabilities and restrictions.

## Dashboard Requirements

### Required Dashboard Sections

The Admin dashboard must include:

| Section | Purpose |
| --- | --- |
| Review Queue | Volunteers ready for Admin review after automatic pass. |
| Volunteer Progress | Counts by mission, attempt state, qualification state, training state, and certification state. |
| Recent Attempts | Latest submitted attempts and scoring outcomes. |
| Training Queue | Qualified Volunteers currently in training. |
| Certification Queue | Training-complete Volunteers awaiting certificate issue. |
| Content Status | Draft, published, and archived templates, datasets, and training modules. |
| Analytics Snapshot | High-level operational metrics. |
| Alerts | Critical warnings such as failed jobs, expiring sessions, missing content, or permission issues. |

### Dashboard Behavior

- Dashboard data must be loaded from trusted APIs.
- Dashboard counts must not be used as the sole source of truth for mutations.
- Review and certification actions must open focused confirmation flows.
- Empty states must explain what is missing or pending.
- Admin Assistant dashboard must hide or disable prohibited actions.

## Volunteer Management

### Volunteer List

The Volunteer list must support:

- Search by name.
- Search by email.
- Search by phone where stored.
- Filter by registration status.
- Filter by qualification status.
- Filter by training status.
- Filter by certification status.
- Filter by ready-for-live-Salesforce status.
- Sort by registration date.
- Sort by progress.
- Sort by latest attempt date.
- Sort by qualification status.
- Export/report where permitted.

Canonical fields:

- `USR-001` through `USR-006`
- `VOL-001` through `VOL-011`

### Volunteer Detail

Volunteer Detail must show:

| Section | Required Content |
| --- | --- |
| Profile | Name, contact, user status, registration status, and role-derived access state. |
| Mission Progress | Approved mission order, mission status, attempts used, attempts remaining, latest score, latest feedback. |
| Attempt History | Immutable submitted attempts, scores, timing, feedback, dataset references, template version references. |
| Review Panel | Auto-pass summary, Admin review status, notes, approval/rejection controls for Admins only. |
| Training | Training status, module progress, live attendance, completion state. |
| Certificate | Eligibility, issue status, certificate number, download metadata, revocation status. |
| Gamification | XP, rank, badge count, earned badges where permitted. |
| Notifications | Relevant notification history where useful. |
| Audit Events | Critical actions related to the Volunteer. |

### Attempt Review

Attempt review must:

- Show immutable attempt metadata.
- Show submitted answers where permitted.
- Show score, normalized score, accuracy, speed, feedback, and error details where available.
- Show historical template version and dataset item references.
- Preserve source payload review for Admins where permitted.
- Avoid exposing expected answers during active assessments.
- Avoid edit controls for submitted attempts.

## Admin Review Queue

### Review Queue Entry Criteria

A Volunteer should appear in the review queue when:

- Required assessment missions are complete.
- Automatic scoring indicates pass according to assessment configuration.
- Volunteer is not already qualified.
- Volunteer is not already rejected for final qualification unless filter includes rejected records.

### Review Queue Fields

The queue should show:

- Volunteer identity.
- Latest automatic pass status.
- Mission completion summary.
- Attempt count.
- Latest score summary.
- Review status.
- Qualification decision.
- Submitted date or review-ready date.
- Assigned reviewer if implemented.

Canonical fields:

- `REV-001` through `REV-007`
- `ATT-008` through `ATT-014`
- `VOL-008`

### Approval Flow

Only Admin users may approve qualification.

Approval must:

1. Verify caller is Admin.
2. Verify automatic pass conditions.
3. Create or update Admin Review.
4. Set review status to `approved`.
5. Set qualification decision to `qualified`.
6. Set Volunteer `qualification_status` to `qualified`.
7. Unlock training by setting `training_status` to `unlocked`.
8. Initialize training progress according to `12_Training_Module.md`.
9. Create notification.
10. Create audit log.

Approval must be transactional or transaction-equivalent.

### Rejection Flow

Only Admin users may reject qualification.

Rejection must:

1. Verify caller is Admin.
2. Require `qualification_reason`.
3. Create or update Admin Review.
4. Set review status to `rejected`.
5. Set qualification decision to `rejected`.
6. Set Volunteer qualification status to `admin_rejected` or approved equivalent from `VOL-008`.
7. Keep training locked.
8. Create notification if configured.
9. Create audit log.

### Admin Assistant Review Behavior

Admin Assistants may view review information only where permitted.

They must not see active approve or reject controls. If they call an approval or rejection API directly, the backend must return `FORBIDDEN` and audit where required.

## Training Management

The Admin Portal must expose training management capabilities from `12_Training_Module.md`.

Required Admin capabilities:

- View training modules.
- Create training modules.
- Update training modules.
- Publish or archive modules if supported by implementation.
- Upload or link training materials.
- View module progress by Volunteer.
- View qualified Volunteers in training.
- View training-complete Volunteers awaiting certificate issue.
- Create or update live training sessions.
- Record live training attendance.

Admin Assistant capabilities:

- May upload or assist with training materials where permitted.
- May assist with live attendance where permitted.
- Must not issue certificates through training screens.
- Must not approve qualification through training screens.

Training management must preserve:

- Training locked before Admin qualification.
- Training progress uniqueness per `(volunteer_id, module_id)`.
- Training completion before certificate eligibility.
- Historical progress when modules are archived.

## Certification Management

The Admin Portal must support certificate operations after training completion.

### Certification Queue

The Certification Queue should show Volunteers who:

- Are qualified.
- Have completed required training.
- Have satisfied mandatory live attendance where configured.
- Do not already have an active issued certificate.

### Certificate Issue

Only Admin users may issue certificates.

Issue flow must:

1. Verify caller is Admin.
2. Verify Volunteer is qualified.
3. Verify training status is `completed`.
4. Verify mandatory live attendance where configured.
5. Generate unique certificate number.
6. Create certificate record.
7. Set Volunteer `certification_status` to `issued`.
8. Set `ready_for_salesforce` to true.
9. Notify Volunteer.
10. Create audit log.

### Certificate Revocation

Only Admin users may revoke certificates.

Revocation must:

- Require revocation reason.
- Preserve historical certificate record.
- Set certificate status to `revoked`.
- Set Volunteer certification status according to approved policy.
- Set ready-for-live-Salesforce status according to approved policy.
- Notify Volunteer if configured.
- Create audit log.

Admin Assistants must not see active issue or revoke controls and must receive `FORBIDDEN` from direct API attempts.

## Template Management

The Admin Portal must expose Template Engine workflows from `10_Template_Engine.md`.

Required capabilities:

- List templates.
- Search templates.
- Filter by template type.
- Filter by lifecycle status.
- View template detail.
- Create draft template.
- Edit draft template.
- Duplicate template.
- Preview template.
- Create new draft version from published template.
- Publish template as Admin.
- Archive template as Admin.

Mandatory portal behavior:

- Draft templates are editable.
- Published templates are read-only.
- Editing a published template creates a new draft version.
- Archived templates are not selectable for new official assessments.
- Template publish and archive actions are Admin-only unless API policy explicitly permits otherwise.
- Missing mappings or invalid validation schema must be surfaced before publish.

## Dataset Management

The Admin Portal must expose dataset management workflows.

Required capabilities:

- List datasets.
- Search datasets.
- Filter by dataset type.
- Filter by lifecycle status.
- Create dataset.
- Add dataset items.
- Edit draft dataset metadata.
- Upload or reference source assets where permitted.
- Preview source payload and expected payload.
- Publish dataset as Admin.
- Archive dataset as Admin.
- View archived datasets used by historical attempts.

Mandatory portal behavior:

- Dataset items used by attempts must remain reviewable.
- Published datasets used by completed attempts must not be deleted.
- Archived datasets must not be assigned to new assessments unless explicitly reactivated by approved policy.
- Expected payload editors must remain Admin-only and must never leak to Volunteers during active assessments.

## Assessment Management

The Admin Portal may expose assessment definition management where supported by implementation.

Required constraints:

- Approved assessment order must not be changed without specification approval.
- Attempt limit must remain `5` unless approved policy changes.
- Published or historical assessment behavior must not invalidate existing attempts.
- Assessment configuration must reference published templates and datasets.
- Gamification rewards may be configured only as motivational outcomes and must not affect qualification.

Recommended assessment management fields:

- Assessment name.
- Assessment type.
- Display order.
- Time limit.
- Attempt limit.
- Passing score.
- Template reference.
- Dataset reference.
- Lifecycle status.

## Analytics Access

The Admin Portal must expose analytics views consistent with `14_Analytics_and_Reporting.md` when that document is completed. Until then, it must follow approved metrics in existing documents.

Required metrics:

- Volunteer registration count.
- Assessment completion rate.
- Mission pass rate.
- Average accuracy percent.
- Average duration.
- Qualification rate.
- Training completion rate.
- Certification count.

Admin Assistants may view analytics only where permitted and must not be able to mutate qualification or certification outcomes from analytics screens.

## Audit Log Access

The Admin Portal must provide Admin access to audit logs.

Audit log viewer must support:

- Filter by actor.
- Filter by action.
- Filter by entity type.
- Filter by entity ID.
- Filter by date range.
- View request or correlation ID where available.
- View action details without exposing secrets.

Mandatory restrictions:

- Audit logs are append-only.
- No public create endpoint.
- No update endpoint.
- No delete endpoint.
- Admin Assistants must not access audit logs unless explicitly approved by security policy.

## Notification Visibility

The Admin Portal may display Admin-facing notifications and queues.

Required Admin notification categories:

- Volunteer ready for review.
- Training completed.
- Certificate issue required.
- Template publish or validation issue.
- Dataset publish or validation issue.
- Critical system or audit alert.

Notifications must deep link to the relevant queue or detail screen where possible.

## File and Asset Management

The Admin Portal may support upload or asset reference flows for:

- Source card images.
- Dataset supporting files.
- Training materials.
- Certificate assets.

Mandatory behavior:

- Upload actions require role permission.
- Assets must not expose private Volunteer data to unauthorized users.
- Historical attempts must remain reviewable even if original asset URLs become unavailable.
- Structured source payloads must remain persisted for historical review.
- Admin Assistants may upload only where permitted.

## Permission Matrix

| Capability | Admin | Admin Assistant | Volunteer |
| --- | --- | --- | --- |
| View Admin dashboard | Yes | Restricted | No |
| Search Volunteers | Yes | If permitted | No |
| View Volunteer detail | Yes | If permitted | Own Volunteer dashboard only |
| View attempt history | Yes | If permitted | Own attempts only |
| Edit submitted attempts | No | No | No |
| Approve qualification | Yes | No | No |
| Reject qualification | Yes | No | No |
| Unlock training directly | Through approval workflow only | No | No |
| Manage templates | Yes | If permitted | No |
| Publish templates | Yes | No unless explicitly permitted by API policy | No |
| Archive templates | Yes | No unless explicitly permitted by API policy | No |
| Manage datasets | Yes | If permitted | No |
| Publish datasets | Yes | No unless explicitly permitted by API policy | No |
| Archive datasets | Yes | No unless explicitly permitted by API policy | No |
| Manage training modules | Yes | If permitted | No |
| Record attendance | Yes | If permitted | No |
| Issue certificates | Yes | No | No |
| Revoke certificates | Yes | No | No |
| View analytics | Yes | If permitted | No |
| View audit logs | Yes | No unless explicitly approved | No |
| Change system settings | Yes | No | No |

## API Contract Alignment

Admin Portal implementation must consume and respect APIs from `08_API_Specification.md`.

Required endpoint groups:

| Endpoint Group | Portal Use |
| --- | --- |
| `/api/v1/volunteers` | Volunteer list, detail, support status. |
| `/api/v1/assessments` | Assessment definition and mission metadata. |
| `/api/v1/sessions` | Support visibility for active or historical session state where permitted. |
| `/api/v1/attempts` | Immutable attempt history and review. |
| `/api/v1/admin/reviews` | Review queue, approval, rejection. |
| `/api/v1/templates` | Template management. |
| `/api/v1/datasets` | Dataset management. |
| `/api/v1/training` | Training module, progress, live sessions, attendance. |
| `/api/v1/certificates` | Certificate list, issue, revoke, download metadata. |
| `/api/v1/gamification` | Badge definitions and Volunteer gamification summaries where permitted. |
| `/api/v1/analytics` | Dashboard and reports. |
| `/api/v1/notifications` | Admin notifications. |
| `/api/v1/audit-logs` | Audit viewer. |
| `/api/v1/assets` | Upload and asset metadata where implemented. |

Required API error handling:

| Error Code | Portal Behavior |
| --- | --- |
| `UNAUTHENTICATED` | Redirect to login or show session expired state. |
| `FORBIDDEN` | Hide or disable restricted action; show permission message when action is attempted. |
| `NOT_FOUND` | Show not found or unavailable state. |
| `VALIDATION_ERROR` | Show field-level or form-level validation messages. |
| `ATTEMPT_LIMIT_REACHED` | Show exhausted attempt state. |
| `MISSION_LOCKED` | Show prerequisite state. |
| `IMMUTABLE_RECORD` | Show read-only state and block mutation. |
| `TEMPLATE_VERSION_LOCKED` | Offer create-version path. |
| `TRAINING_LOCKED` | Show qualification prerequisite. |
| `CERTIFICATE_NOT_ELIGIBLE` | Show missing qualification or training prerequisite. |
| `DUPLICATE_RECORD` | Show duplicate conflict and correction path. |
| `INTERNAL_ERROR` | Show safe error message and support correlation ID. |

## UI and Design Requirements

The Admin Portal must follow `05_UX_UI_Specification.md` and `06_Design_System.md`.

Required UI patterns:

- Data tables for lists and queues.
- Search and filters for operational lists.
- Status badges plus text for critical states.
- Confirmation dialogs for approval, rejection, publish, archive, certificate issue, and certificate revoke.
- Inline validation for forms.
- Read-only states for immutable records.
- Locked states with prerequisite explanations.
- Empty states with next valid action.
- Responsive layouts for tablet and desktop operations.
- Accessible keyboard navigation.
- Clear separation between Admin-only and Admin Assistant-permitted actions.

Admin Portal UI must not:

- Hide required workflow state behind decoration.
- Present automatic pass as qualification.
- Present training completion as certificate issue.
- Present badges as certificates.
- Allow destructive or final actions without confirmation.
- Expose answer keys during active assessments.
- Show Admin Assistant controls for prohibited final actions.

## Audit Requirements

The portal must cause audit logs for critical actions through trusted backend workflows.

Required audited actions:

- Admin qualification approval.
- Admin qualification rejection.
- Unauthorized Admin Assistant approval attempt where required.
- Certificate issue.
- Certificate revocation.
- Template publish.
- Template archive.
- Template version creation.
- Dataset publish.
- Dataset archive.
- Training module publish or archive where implemented.
- Live training attendance recording.
- Role changes.
- Critical user status changes.
- Asset uploads where required by policy.
- System setting changes.

Audit records must include actor, timestamp, action, entity type, entity ID, outcome, and correlation ID where available.

## Functional Requirements

### DAP-FR-001: Provide Admin Dashboard

The system must provide an Admin dashboard with operational queues and status summaries.

Acceptance criteria:

- Review queue, training queue, certification queue, content status, and analytics snapshot are visible.
- Admin Assistant dashboard hides or disables prohibited actions.
- Dashboard counts link to filtered detail views where practical.

### DAP-FR-002: Search and Manage Volunteers

The system must allow authorized Admin users to search, filter, sort, and open Volunteer records.

Acceptance criteria:

- Search supports identity and status fields.
- Filters support registration, qualification, training, and certification status.
- Volunteer Detail displays profile, progress, attempts, review, training, certificate, and audit context.

### DAP-FR-003: Review Immutable Assessment Attempts

The system must allow Admin users to review submitted attempts without mutating them.

Acceptance criteria:

- Attempt payload, score, feedback, timing, dataset reference, and template version are visible where permitted.
- Edit controls are not available for submitted attempts.
- Expected answers are not exposed during active assessments.

### DAP-FR-004: Manage Qualification Review

The system must allow Admin users to approve or reject Volunteers eligible for review.

Acceptance criteria:

- Review-ready Volunteers appear in the queue.
- Admin can approve after automatic pass verification.
- Admin can reject with required reason.
- Admin Assistant cannot approve or reject.
- Approval unlocks training.
- Approval and rejection are audited.

### DAP-FR-005: Manage Training Operations

The system must support Admin training management.

Acceptance criteria:

- Admin can manage modules and live sessions.
- Authorized Admin Assistant can assist where permitted.
- Training progress and live attendance are visible in Volunteer Detail.
- Training completion feeds certification queue.

### DAP-FR-006: Manage Certification

The system must allow Admin users to issue and revoke certificates.

Acceptance criteria:

- Certificate issue is blocked until qualification and training completion.
- Certificate issue sets ready-for-live-Salesforce status.
- Revocation requires reason.
- Admin Assistant cannot issue or revoke certificates.
- Certificate actions are audited.

### DAP-FR-007: Manage Templates

The system must expose template lifecycle management.

Acceptance criteria:

- Draft templates can be created and edited.
- Published templates are read-only.
- Editing published templates creates a draft version.
- Publish and archive permissions follow the API contract.
- Template lifecycle actions are audited.

### DAP-FR-008: Manage Datasets

The system must expose dataset lifecycle management.

Acceptance criteria:

- Datasets and dataset items can be created and previewed by authorized users.
- Dataset publish and archive permissions follow the API contract.
- Historical dataset items used by attempts remain reviewable.
- Dataset lifecycle actions are audited.

### DAP-FR-009: View Analytics

The system must expose analytics views for authorized Admin users.

Acceptance criteria:

- Core metrics are visible.
- Filters work where implemented.
- Admin Assistants cannot mutate qualification or certification from analytics screens.

### DAP-FR-010: View Audit Logs

The system must expose audit logs to Admin users.

Acceptance criteria:

- Audit logs are filterable by actor, action, entity, and date.
- Audit logs are read-only.
- Admin Assistant access is blocked unless explicitly approved by policy.

### DAP-FR-011: Enforce Permission-Aware UI

The system must adapt portal controls to the authenticated user's role and permissions.

Acceptance criteria:

- Prohibited actions are hidden or disabled.
- Direct API attempts remain blocked server-side.
- Permission errors are clear and auditable where required.

### DAP-FR-012: Support Operational Notifications

The system must surface operational notifications and queues.

Acceptance criteria:

- Review-ready Volunteers are visible to Admins.
- Training-complete Volunteers can be surfaced for certification.
- Critical content or system alerts can be shown where implemented.

## Business Rules

| Rule ID | Rule |
| --- | --- |
| DAP-BR-001 | Admin Portal must not be the sole enforcement point for permissions. |
| DAP-BR-002 | Admin Assistants cannot approve final qualification. |
| DAP-BR-003 | Admin Assistants cannot reject final qualification. |
| DAP-BR-004 | Admin Assistants cannot issue certificates. |
| DAP-BR-005 | Admin Assistants cannot revoke certificates. |
| DAP-BR-006 | Admin Assistants cannot change system settings. |
| DAP-BR-007 | Qualification requires automatic pass plus Admin approval. |
| DAP-BR-008 | Training unlock occurs only after Admin qualification approval. |
| DAP-BR-009 | Certificate issue requires qualification and training completion. |
| DAP-BR-010 | Submitted attempts are immutable. |
| DAP-BR-011 | Published templates are immutable and must be versioned for changes. |
| DAP-BR-012 | Dataset items used by historical attempts must remain reviewable. |
| DAP-BR-013 | Expected answers must not be exposed during active assessments. |
| DAP-BR-014 | Critical Admin actions must be audited. |
| DAP-BR-015 | Rejection requires a reason. |
| DAP-BR-016 | Certificate revocation requires a reason. |
| DAP-BR-017 | Gamification must not be treated as qualification or certification proof. |
| DAP-BR-018 | Admin Portal must preserve approved assessment order and attempt limit. |

## Non-Functional Requirements

| Requirement ID | Requirement |
| --- | --- |
| DAP-NFR-001 | Portal list screens must support pagination or equivalent scalable loading. |
| DAP-NFR-002 | Search and filters must perform acceptably for operational use. |
| DAP-NFR-003 | Critical mutation flows must use confirmation and server-side validation. |
| DAP-NFR-004 | Portal controls must be accessible by keyboard and assistive technologies. |
| DAP-NFR-005 | Status values must use text plus visual indicators. |
| DAP-NFR-006 | The portal must not expose sensitive fields to unauthorized users. |
| DAP-NFR-007 | Audit log reads must not allow mutation. |
| DAP-NFR-008 | Portal errors must include safe messages and support correlation IDs where available. |
| DAP-NFR-009 | Portal screens must degrade gracefully for empty states and delayed background jobs. |
| DAP-NFR-010 | Portal implementation must remain modular so future analytics and security documents can refine behavior without rewrites. |

## Edge Cases

| Edge Case ID | Scenario | Required Behavior |
| --- | --- | --- |
| DAP-EC-001 | Admin Assistant opens review queue. | Show read-only queue or restricted access; no approve/reject controls. |
| DAP-EC-002 | Admin Assistant calls approval API directly. | Return `FORBIDDEN`; audit where required. |
| DAP-EC-003 | Admin attempts to approve Volunteer without automatic pass. | Reject with validation or conflict error; do not unlock training. |
| DAP-EC-004 | Admin rejects without reason. | Reject with validation error. |
| DAP-EC-005 | Admin issues certificate before training completion. | Return `CERTIFICATE_NOT_ELIGIBLE`; do not create certificate. |
| DAP-EC-006 | Admin Assistant attempts certificate issue. | Return `FORBIDDEN`; hide control in UI. |
| DAP-EC-007 | Attempt detail is opened for submitted attempt. | Render read-only attempt review. |
| DAP-EC-008 | Admin tries to edit submitted answers. | Block with immutable record behavior. |
| DAP-EC-009 | Published template edit is requested. | Show read-only state and offer create-version action. |
| DAP-EC-010 | Dataset used by historical attempt is archived. | Preserve historical review access. |
| DAP-EC-011 | Audit log endpoint is unavailable. | Show operational error and correlation ID; do not fabricate audit data. |
| DAP-EC-012 | Dashboard count differs from detail list due to refresh timing. | Re-fetch detail list and show latest trusted data. |
| DAP-EC-013 | Certificate is revoked after ready-for-live-Salesforce was true. | Apply approved status policy and audit revocation. |
| DAP-EC-014 | Volunteer is qualified while Admin Assistant is viewing detail. | Refresh status and keep prohibited controls hidden. |
| DAP-EC-015 | Expected payload editor is opened by unauthorized user. | Return `FORBIDDEN` or hide editor; never leak expected answers. |
| DAP-EC-016 | Empty review queue. | Show empty state explaining no Volunteers are ready for review. |
| DAP-EC-017 | Training module has unavailable asset. | Show actionable asset error without marking training complete. |
| DAP-EC-018 | Bulk action is attempted on final decisions. | Block unless explicitly approved; final approvals and certificate issue should remain deliberate. |

## Acceptance Criteria

The Admin Portal is accepted when:

- Admin users can access the Admin dashboard.
- Admin Assistants see restricted dashboard behavior.
- Admin users can search, filter, sort, and open Volunteer records.
- Volunteer Detail shows profile, mission progress, attempts, review, training, certificate, gamification, notification, and audit context.
- Submitted attempts are visible as read-only records.
- Review-ready Volunteers appear in the review queue.
- Admin users can approve qualification only after automatic pass verification.
- Admin approval unlocks training.
- Admin users can reject qualification with a required reason.
- Admin Assistants cannot approve or reject qualification.
- Admin users can manage training modules and live sessions.
- Training-complete Volunteers appear for certification review.
- Admin users can issue certificates only after qualification and training completion.
- Admin users can revoke certificates with a required reason.
- Admin Assistants cannot issue or revoke certificates.
- Admin users can manage templates, datasets, and related lifecycle states according to dedicated engine documents.
- Admin users can view analytics and audit logs.
- Permission-aware UI behavior matches backend authorization.
- Critical Admin actions create audit logs.
- Portal screens follow approved UX and design-system requirements.

## AI Implementation Guidance

AI coding tools should implement the Admin Portal as an operational shell over trusted backend workflows. The portal should coordinate views and actions, but it must not become the authority for business-rule enforcement.

### Recommended Implementation Modules

Recommended modules:

- `AdminShell`
- `AdminDashboard`
- `VolunteerList`
- `VolunteerDetail`
- `AttemptReviewPanel`
- `AdminReviewQueue`
- `QualificationReviewPanel`
- `TrainingManagement`
- `CertificationManagement`
- `TemplateManagement`
- `DatasetManagement`
- `AnalyticsDashboard`
- `AuditLogViewer`
- `AdminNotificationCenter`
- `PermissionGate`
- `AdminApiClient`

### Server-Side Rules

Server-side implementation must:

- Enforce all role permissions.
- Verify automatic pass before approval.
- Unlock training only inside trusted approval workflow.
- Require rejection reasons.
- Verify training completion before certificate issue.
- Require certificate revocation reasons.
- Block Admin Assistant final actions.
- Block submitted attempt mutation.
- Block published template mutation.
- Preserve dataset and template history.
- Write audit logs for critical actions.

### Client-Side Rules

Client-side implementation should:

- Render controls based on role and permission claims.
- Reconfirm final actions.
- Use clear status badges and text.
- Provide read-only views for immutable records.
- Show prerequisites for blocked actions.
- Refresh after critical mutations.
- Never rely on hidden controls as the only permission enforcement.
- Avoid showing answer keys during active assessment contexts.

### Testing Guidance

Automated tests should cover:

- Admin dashboard access.
- Admin Assistant restricted dashboard access.
- Volunteer list search and filters.
- Volunteer Detail status rendering.
- Attempt detail read-only behavior.
- Review queue population.
- Admin approval success.
- Admin approval blocked without automatic pass.
- Admin rejection reason required.
- Admin Assistant approval blocked.
- Training unlock after Admin approval.
- Certificate issue after training completion.
- Certificate issue blocked before training completion.
- Admin Assistant certificate issue blocked.
- Template published edit blocked.
- Dataset historical review after archive.
- Audit log creation for critical actions.
- Permission-based UI hiding and backend enforcement.

### AI Coding Guardrails

AI coding tools must not:

- Create an Admin-only UI action without backend authorization.
- Give Admin Assistants final approval controls.
- Give Admin Assistants certificate issue or revoke controls.
- Allow submitted attempt edits.
- Allow published template edits in place.
- Delete historical dataset or template references.
- Unlock training from automatic pass alone.
- Issue certificates from training completion alone.
- Treat gamification badges as certificates.
- Expose expected answers during active assessments.
- Change approved assessment order or attempt limit.

AI coding tools may:

- Add saved filters for Admins.
- Add column customization.
- Add export views for permitted reports.
- Add Admin notes where supported.
- Add operational alerts.
- Add role-aware quick links.
- Add dashboard widgets that summarize existing trusted data.

## Traceability Matrix

| Admin Portal Area | Source Dependency | Implementation Target |
| --- | --- | --- |
| Admin roles | `00_Project_Charter_v1.0.md`, `04_Functional_Specification.md` | Role-aware Admin shell |
| Admin Assistant restrictions | `04_Functional_Specification.md`, `08_API_Specification.md` | Permission gates and backend checks |
| Volunteer management | `03_Data_Dictionary.md`, `05_UX_UI_Specification.md` | Volunteer list and detail |
| Attempt review | `09_Assessment_Engine.md` | Read-only attempt review |
| Qualification review | `04_Functional_Specification.md`, `08_API_Specification.md` | `/api/v1/admin/reviews` |
| Training management | `12_Training_Module.md` | `/admin/training` |
| Certification management | `04_Functional_Specification.md`, `08_API_Specification.md` | `/admin/certificates` |
| Template management | `10_Template_Engine.md` | `/admin/templates` |
| Dataset management | `04_Functional_Specification.md`, `08_API_Specification.md` | `/admin/datasets` |
| Analytics access | `03_Data_Dictionary.md`, `08_API_Specification.md` | `/admin/analytics` |
| Audit viewer | `04_Functional_Specification.md`, `08_API_Specification.md` | `/admin/audit-logs` |
| UI behavior | `05_UX_UI_Specification.md`, `06_Design_System.md` | Portal components |

## Completion Standard

The Admin Portal is complete when authorized Admins can safely operate DEAP across Volunteer review, training, certification, templates, datasets, analytics, notifications, and audit visibility while Admin Assistants remain restricted from final approval, certificate authority, system settings, and any indirect workflow that would violate approved DEAP governance.
