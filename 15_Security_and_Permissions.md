# 15. Security and Permissions

## Metadata

| Field | Value |
| --- | --- |
| Document ID | DSP-001 |
| Document Name | Security and Permissions |
| Project | Palau Data Entry Assessment Platform (DEAP) |
| Repository Version | v1.0 |
| Document Version | 1.0 |
| Status | Draft for Implementation |
| Created Date | 2026-07-09 |
| Owner | DEAP Product and Engineering Team |
| Primary Audience | AI coding platforms, backend engineers, full-stack engineers, security reviewers, QA engineers, administrators |
| Source of Truth | Repository documents and approved DEAP requirements |

## Document Purpose

This document defines the implementation-ready security and permissions specification for DEAP. It establishes the required authentication, authorization, ownership, role boundaries, protected data rules, audit boundaries, immutable record rules, API security behavior, and platform security expectations.

Security and permissions must be enforced by trusted backend code, database rules, or equivalent server-side enforcement. UI hiding is required for usability but must never be the only security control.

This document gives AI coding platforms a clear contract for safely implementing DEAP across Firebase Studio, Lovable, Bolt, Replit AI, Cursor, Windsurf, Claude Code, GitHub Copilot, and future AI coding tools.

## Dependencies

This document depends on and must remain consistent with:

| Dependency | Relationship |
| --- | --- |
| `00_Project_Charter_v1.0.md` | Defines roles, attempt limit, qualification, training unlock, certification, and audit expectations. |
| `01_Requirements_Consolidation.md` | Defines approved workflow, Admin Portal, template requirements, and role boundaries. |
| `02_Domain_Model.md` | Defines core entities, ownership, immutable assessment history, Admin, and Admin Assistant restrictions. |
| `03_Data_Dictionary.md` | Defines canonical identity, role, Volunteer, certificate, notification, analytics, and audit fields. |
| `04_Functional_Specification.md` | Defines role behavior, Admin approval, training unlock, certification, Admin Portal, audit logging, and edge cases. |
| `05_UX_UI_Specification.md` | Defines role-aware routing, locked states, permission messages, and Admin Assistant restricted UI. |
| `06_Design_System.md` | Defines visual states for locked, read-only, warning, error, and permission boundaries. |
| `07_Database_Design.md` | Defines persistence, Firestore adaptation, immutable attempts, append-only audit logs, and role-based access expectations. |
| `08_API_Specification.md` | Defines authentication, authorization, roles, error codes, endpoint access rules, and backend enforcement. |
| `09_Assessment_Engine.md` | Defines attempt immutability, expected-answer protection, scoring reproducibility, and assessment event boundaries. |
| `10_Template_Engine.md` | Defines template immutability, versioning, publishing, archiving, and Admin permissions. |
| `11_Gamification_Engine.md` | Defines gamification permission boundaries and anti-abuse rules. |
| `12_Training_Module.md` | Defines training lock, training unlock, attendance, and certificate eligibility permission boundaries. |
| `13_Admin_Portal.md` | Defines Admin and Admin Assistant operational permissions. |
| `14_Analytics_and_Reporting.md` | Defines read-only analytics, role-based analytics access, and restricted reporting behavior. |

## Scope

Security and Permissions includes:

- Authentication requirements.
- Role definitions.
- Authorization requirements.
- Ownership and tenant-style data access boundaries.
- Admin and Admin Assistant permission boundaries.
- Volunteer self-service permissions.
- Protected workflow operations.
- Immutable records.
- Append-only audit logs.
- Sensitive data handling.
- Expected-answer protection.
- File and asset access.
- API error behavior.
- Session and role revalidation.
- Firebase and Firestore security guidance.
- Testing and implementation guardrails.

Security and Permissions does not include:

- Vendor-specific production infrastructure hardening beyond implementation guidance.
- Final legal privacy policy language.
- Penetration testing execution.
- External identity provider procurement.
- Secrets management tooling selection.
- Production incident response playbook.

## Mandatory Requirements vs AI Creative Freedom

### Mandatory Requirements

AI coding tools must implement the following exactly:

- Protected workflows must require authenticated user context.
- User roles must use `USR-003` values: `volunteer`, `admin`, `admin_assistant`.
- Inactive users where `USR-004` is false must be denied protected access.
- Role checks must occur in trusted backend code, database rules, or equivalent server-side enforcement.
- Volunteer access must be scoped to the Volunteer's own profile, sessions, attempts, training, certificates, gamification, and notifications unless an Admin role is authorized.
- Admin users may perform final qualification approval, qualification rejection, certificate issue, certificate revocation, audit viewing, and system-level operations.
- Admin Assistants must not approve or reject final qualification.
- Admin Assistants must not issue, revoke, or reissue certificates.
- Admin Assistants must not change system settings.
- Submitted Assessment Attempts must be immutable.
- Audit Logs must be append-only.
- Published templates must not be edited in place.
- Dataset items used by submitted attempts must remain readable for historical review.
- Training unlock must occur only after Admin qualification approval.
- Certificate issue must occur only after qualification and training completion.
- Expected answers and scoring keys must not be exposed during active assessments.
- Analytics must remain read-only and must not mutate workflow state.
- Critical actions must create audit logs through trusted backend operations.
- Direct client calls must not be able to bypass workflow rules.

### AI Creative Freedom

AI coding tools may choose implementation details for:

- Authentication provider.
- Session token format.
- Passwordless or email/password login flow.
- Authorization middleware structure.
- Policy engine implementation.
- Database security-rule syntax.
- Rate limiting provider.
- Secrets management provider.
- Logging library.
- Permission component naming.
- UI permission messaging style.

Creative freedom must never override role boundaries, workflow rules, immutable history, audit requirements, data privacy, expected-answer protection, or Data Dictionary field meanings.

## Canonical Roles

### Volunteer

Volunteer users may:

- Register and manage their own allowed profile fields.
- Start unlocked assessment sessions.
- Submit their own assessment sessions.
- View their own assessment attempts and feedback.
- View their own training after qualification.
- Complete assigned training modules after unlock.
- View their own certificate status.
- Download their own issued certificate.
- View their own notifications.
- View their own gamification profile.

Volunteer users must not:

- Access another Volunteer's private records.
- Self-approve qualification.
- Self-unlock training.
- Issue certificates.
- Modify submitted attempts.
- Modify templates or datasets.
- View expected answers during active assessments.
- Access Admin analytics or audit logs.

### Admin

Admin users may:

- Manage Volunteers.
- View submitted attempts.
- Approve or reject qualification.
- Manage templates, datasets, training modules, and live training sessions.
- Issue and revoke certificates.
- View analytics.
- View audit logs.
- Perform system-level operational actions where implemented.

Admin users must still obey:

- Attempt immutability.
- Template versioning.
- Dataset preservation.
- Certificate eligibility checks.
- Audit logging requirements.
- Expected-answer exposure protections.

### Admin Assistant

Admin Assistant users may:

- Monitor Volunteer progress where permitted.
- View Volunteer details where permitted.
- Assist with templates where permitted.
- Assist with datasets where permitted.
- Upload or manage training materials where permitted.
- Record live attendance where permitted.
- View analytics where permitted.
- Generate reports where permitted.

Admin Assistant users must not:

- Approve final qualification.
- Reject final qualification.
- Issue certificates.
- Revoke certificates.
- Reissue certificates.
- Change system settings.
- Escalate their own role.
- Bypass Admin-only operations through alternate endpoints.

## Authentication Requirements

Authentication must establish:

- User identity.
- User role.
- User active status.
- Auth provider.
- Session validity.

Canonical fields:

- `USR-001` `email`
- `USR-002` `display_name`
- `USR-003` `role`
- `USR-004` `is_active`
- `USR-005` `last_login_at`
- `USR-006` `auth_provider`

Authentication rules:

- Public endpoints must be explicitly identified.
- All protected endpoints require authentication.
- Disabled or inactive users must be denied access.
- Role changes must take effect on the next protected backend operation.
- `last_login_at` may be updated on successful login.
- Email uniqueness must be enforced.

## Authorization Model

Authorization must evaluate:

1. Is the user authenticated?
2. Is the user active?
3. What role does the user have?
4. Does the user own the requested record?
5. Is the requested action permitted for the role?
6. Does the workflow state allow the action?
7. Does the action require audit logging?

Authorization must be enforced server-side for every protected operation.

Client-side permission checks may:

- Hide unavailable navigation.
- Disable unavailable controls.
- Explain locked or forbidden states.
- Reduce accidental invalid actions.

Client-side permission checks must not:

- Be treated as security enforcement.
- Replace backend validation.
- Grant privileges based on local state alone.

## Ownership Rules

| Entity | Volunteer Access | Admin Access | Admin Assistant Access |
| --- | --- | --- | --- |
| User | Own profile summary | Manage where permitted | View/support where permitted |
| Volunteer Profile | Own allowed fields | Full operational access | View/support where permitted |
| Assessment Session | Own sessions | Support visibility where permitted | Support visibility where permitted |
| Assessment Attempt | Own attempts, read-only | Read-only review | Read-only review where permitted |
| Admin Review | Own outcome if exposed | Full Admin review action | View only if permitted |
| Training Progress | Own progress after unlock | Operational access | View/support where permitted |
| Certificate | Own issued/downloadable certificate | Issue/revoke/read | No issue/revoke |
| Template | No access | Full lifecycle | Assist where permitted |
| Dataset | No access | Full lifecycle | Assist where permitted |
| Analytics | Own dashboard only | Full analytics | If permitted |
| Audit Log | No access | Read audit logs | No access unless explicitly approved |

## Protected Workflow Rules

### Assessment Access

- Volunteer may start only unlocked missions in approved order.
- Official attempt limit is `5`.
- Practice sessions must remain separate from official attempts.
- Submitted attempts are immutable.
- Attempt submission must be transactional or transaction-equivalent.
- Active assessment responses must not reveal expected answers.

### Qualification Approval

- Only Admin users may approve qualification.
- Approval must verify automatic pass conditions.
- Approval must create/update Admin Review.
- Approval must set Volunteer qualification status to `qualified`.
- Approval must unlock training.
- Approval must create notification and audit log.
- Admin Assistants must receive `FORBIDDEN` for direct approval attempts.

### Qualification Rejection

- Only Admin users may reject qualification.
- Rejection requires `qualification_reason`.
- Rejection must create/update Admin Review.
- Rejection must keep training locked.
- Rejection must create audit log.
- Admin Assistants must receive `FORBIDDEN` for direct rejection attempts.

### Training Access

- Training remains locked until Volunteer is qualified.
- Unqualified Volunteer access must return `TRAINING_LOCKED`.
- Training progress cannot activate from locked unless Volunteer is qualified.
- Admin Assistants may manage training materials only where permitted.
- Admin Assistants cannot issue certificates through training workflows.

### Certificate Operations

- Only Admin users may issue certificates.
- Certificate issue requires qualification and training completion.
- Certificate issue must create audit log.
- Certificate revocation requires Admin role and revocation reason.
- Certificate revocation must preserve historical record.
- Admin Assistants must receive `FORBIDDEN` for issue or revocation attempts.

### Template Operations

- Draft templates may be edited by authorized users.
- Published templates are immutable.
- Editing published templates must create a new draft version.
- Template publish is Admin-only unless explicitly approved by API policy.
- Template archive is Admin-only unless explicitly approved by API policy.
- Template lifecycle changes must be audited.

### Dataset Operations

- Draft datasets may be edited by authorized users.
- Published datasets used by attempts must remain available for review.
- Dataset items used by submitted attempts must not be deleted.
- Dataset publish and archive are Admin-only unless explicitly approved by API policy.
- Expected payloads must not leak to Volunteers during active assessments.

### Analytics Operations

- Analytics is read-only.
- Admin users may view analytics.
- Admin Assistants may view analytics only where permitted.
- Volunteers may not access Admin analytics.
- Analytics must not mutate workflow state.

### Audit Operations

- Audit logs are created only by trusted backend workflows.
- Audit logs must be append-only.
- Normal users must not create, update, or delete audit logs directly.
- Admin users may view audit logs.
- Admin Assistant audit access must be explicitly approved.

## Sensitive Data Classification

| Data Type | Examples | Required Protection |
| --- | --- | --- |
| Identity data | Email, full name, phone number, address | Authenticated access, role/ownership checks. |
| Assessment data | Submitted answers, scores, feedback, timing | Owner/Admin access, immutable after submission. |
| Expected answers | Expected payloads, scoring keys, corrections | Admin-only; never exposed during active assessments. |
| Source card data | Church card payloads, uploaded card assets | Admin/dataset access; preserve historical references. |
| Admin review data | Notes, decisions, rejection reasons | Admin access; limited visibility to Volunteers as approved. |
| Certificate data | Certificate number, issue status, revocation reason | Owner/Admin access; revocation details restricted. |
| Audit data | Actor, before/after state, metadata, IP/user agent | Admin access; append-only; no public exposure. |
| Analytics data | Aggregated metrics, funnel counts | Admin or permitted Admin Assistant access. |

## Expected-Answer Protection

Expected answers and scoring keys are highly sensitive.

The system must not expose expected answers:

- During active assessments.
- In Volunteer API responses during active sessions.
- In client-side bundles.
- In source maps or logs.
- In analytics responses.
- In gamification events.
- In notifications.

Expected answers may be visible only:

- To authorized Admin users in dataset/template management views.
- To authorized scoring services.
- In post-attempt feedback only when explicitly approved and safe.
- In historical review contexts where the user has permission.

## API Security Requirements

Required API error behavior:

| Error Code | Use |
| --- | --- |
| `UNAUTHENTICATED` | Caller has no valid authenticated user context. |
| `FORBIDDEN` | Caller is authenticated but lacks role, ownership, or workflow permission. |
| `NOT_FOUND` | Resource does not exist or caller cannot see it. |
| `VALIDATION_ERROR` | Input does not satisfy validation rules. |
| `ATTEMPT_LIMIT_REACHED` | Volunteer attempts to exceed official attempt limit. |
| `MISSION_LOCKED` | Volunteer attempts locked mission. |
| `IMMUTABLE_RECORD` | Caller attempts to mutate immutable record. |
| `TEMPLATE_VERSION_LOCKED` | Caller attempts to edit published template. |
| `TRAINING_LOCKED` | Caller attempts training before qualification. |
| `CERTIFICATE_NOT_ELIGIBLE` | Certificate issue attempted before eligibility. |
| `DUPLICATE_RECORD` | Unique constraint or idempotency rule is violated. |

API implementation must:

- Validate auth context server-side.
- Validate role server-side.
- Validate ownership server-side.
- Validate workflow state server-side.
- Use idempotency for retry-sensitive mutations.
- Avoid leaking record existence when caller lacks permission where practical.
- Return safe error messages.
- Include request/correlation ID where available.

## Database and Firestore Security Guidance

Relational database implementations should use:

- Foreign keys where available.
- Unique constraints.
- Check constraints.
- Transactions for workflow mutations.
- Row-level security where practical.
- Triggers or policies to block immutable record mutation.
- Append-only audit log protections.

Firebase and Firestore implementations must preserve:

- Same role boundaries.
- Same ownership checks.
- Same immutable attempt behavior.
- Same append-only audit behavior.
- Same template versioning behavior.
- Same dataset preservation behavior.
- Same training and certificate gates.

Firestore security rules or trusted Cloud Functions must block:

- Client writes to submitted attempts.
- Client writes to audit logs.
- Client approval/rejection by Admin Assistant.
- Client certificate issue/revoke by Admin Assistant.
- Client expected-answer reads during active assessment.
- Client mutation of published templates.
- Client deletion of historical dataset items.

## File and Asset Security

Asset access must be permission-controlled.

Protected assets may include:

- Source card images.
- Dataset imports.
- Training materials.
- Certificate files.
- Generated reports.

Rules:

- Uploads require authenticated role permission.
- Download URLs should be scoped, expiring, or otherwise access-controlled where supported.
- Volunteers may access only their own issued certificate and allowed training materials.
- Expected-answer files must not be exposed to Volunteers.
- Historical attempt review must not depend solely on external asset URL availability.
- Structured source payloads must remain persisted for audit and scoring review.

## Audit Requirements

Audit logs must use canonical fields:

- `AUD-001` `actor_user_id`
- `AUD-002` `action`
- `AUD-003` `entity_type`
- `AUD-004` `entity_id`
- `AUD-005` `before_state`
- `AUD-006` `after_state`
- `AUD-007` `metadata`
- `AUD-008` `occurred_at`

Mandatory audited actions:

- Admin approval.
- Admin rejection.
- Admin Assistant prohibited action attempts where required.
- Certificate issue.
- Certificate revocation.
- Template publish.
- Template archive.
- Template duplicate.
- Template version creation.
- Dataset publish.
- Dataset archive.
- Assessment attempt submission.
- Training unlock.
- Training completion.
- Live attendance recording.
- Role changes.
- Critical user status changes.
- Security-sensitive asset uploads.

Audit logs must not store secrets, passwords, raw tokens, or unnecessary sensitive payloads.

## Functional Requirements

### DSP-FR-001: Enforce Authentication

The system must require authentication for all protected workflows.

Acceptance criteria:

- Protected endpoints reject unauthenticated requests with `UNAUTHENTICATED`.
- Public endpoints are explicitly identified.
- Inactive users are denied protected access.

### DSP-FR-002: Enforce Role-Based Authorization

The system must enforce role permissions server-side.

Acceptance criteria:

- Role checks use `USR-003`.
- Admin-only operations reject Volunteer and Admin Assistant callers.
- Permission failures return `FORBIDDEN`.

### DSP-FR-003: Enforce Ownership

The system must restrict Volunteer access to owned records.

Acceptance criteria:

- Volunteer cannot access another Volunteer's profile, attempts, training, certificate, gamification, or notifications.
- Admin access follows operational permissions.
- Admin Assistant access is restricted by permission.

### DSP-FR-004: Protect Immutable Attempts

The system must prevent mutation of submitted Assessment Attempts.

Acceptance criteria:

- Submitted attempts cannot be updated or deleted by normal APIs.
- Attempt review is read-only.
- Mutation attempts return `IMMUTABLE_RECORD` or `FORBIDDEN`.

### DSP-FR-005: Protect Audit Logs

The system must make audit logs append-only.

Acceptance criteria:

- No public create endpoint exists.
- No update endpoint exists.
- No delete endpoint exists.
- Audit records are created by trusted backend workflows only.

### DSP-FR-006: Enforce Admin Assistant Restrictions

The system must block Admin Assistants from prohibited final actions.

Acceptance criteria:

- Approval attempts return `FORBIDDEN`.
- Rejection attempts return `FORBIDDEN`.
- Certificate issue attempts return `FORBIDDEN`.
- Certificate revocation attempts return `FORBIDDEN`.
- System setting mutation attempts return `FORBIDDEN`.

### DSP-FR-007: Protect Expected Answers

The system must prevent expected-answer exposure.

Acceptance criteria:

- Active assessment responses exclude expected answers.
- Analytics responses exclude expected answers.
- Notifications exclude expected answers.
- Client bundles do not contain scoring keys.

### DSP-FR-008: Enforce Training and Certificate Gates

The system must enforce training and certificate workflow gates.

Acceptance criteria:

- Training access before qualification returns `TRAINING_LOCKED`.
- Certificate issue before training completion returns `CERTIFICATE_NOT_ELIGIBLE`.
- Training unlock occurs only through trusted Admin approval workflow.

### DSP-FR-009: Enforce Template and Dataset Protections

The system must enforce template and dataset lifecycle protections.

Acceptance criteria:

- Published template edits return `TEMPLATE_VERSION_LOCKED`.
- Historical dataset items remain readable.
- Expected payloads are restricted to authorized roles.

### DSP-FR-010: Protect Analytics and Reports

The system must enforce analytics and reporting permissions.

Acceptance criteria:

- Admin analytics access succeeds.
- Admin Assistant analytics access is permission-controlled.
- Volunteer access to Admin analytics is denied.
- Reports do not leak restricted data.

## Business Rules

| Rule ID | Rule |
| --- | --- |
| DSP-BR-001 | Backend authorization is mandatory for all protected operations. |
| DSP-BR-002 | UI hiding is not sufficient security enforcement. |
| DSP-BR-003 | Disabled users cannot access protected workflows. |
| DSP-BR-004 | Volunteers can access only their own private records unless explicitly authorized otherwise. |
| DSP-BR-005 | Admin Assistants cannot approve or reject final qualification. |
| DSP-BR-006 | Admin Assistants cannot issue, revoke, or reissue certificates. |
| DSP-BR-007 | Admin Assistants cannot change system settings. |
| DSP-BR-008 | Submitted attempts are immutable. |
| DSP-BR-009 | Audit logs are append-only. |
| DSP-BR-010 | Expected answers must not be exposed during active assessments. |
| DSP-BR-011 | Training unlock requires Admin qualification approval. |
| DSP-BR-012 | Certificate issue requires qualification and training completion. |
| DSP-BR-013 | Published templates must be versioned for changes. |
| DSP-BR-014 | Historical dataset and template references must remain available. |
| DSP-BR-015 | Analytics is read-only and cannot mutate workflow state. |
| DSP-BR-016 | Critical actions must be audited. |

## Non-Functional Requirements

| Requirement ID | Requirement |
| --- | --- |
| DSP-NFR-001 | Authorization checks must be centralized or consistently reusable. |
| DSP-NFR-002 | Security-sensitive mutations must be transactional or transaction-equivalent. |
| DSP-NFR-003 | API errors must avoid unnecessary sensitive detail. |
| DSP-NFR-004 | Sensitive data must not be logged unnecessarily. |
| DSP-NFR-005 | Audit logs must be durable and append-only. |
| DSP-NFR-006 | Security rules must be testable. |
| DSP-NFR-007 | Role changes must take effect without requiring code deployment. |
| DSP-NFR-008 | Permission checks must perform acceptably for dashboard and workflow use. |
| DSP-NFR-009 | File access controls must protect generated certificates, training materials, and source assets. |
| DSP-NFR-010 | Security implementation must support future role expansion without weakening current guarantees. |

## Edge Cases

| Edge Case ID | Scenario | Required Behavior |
| --- | --- | --- |
| DSP-EC-001 | Unauthenticated user calls protected endpoint. | Return `UNAUTHENTICATED`. |
| DSP-EC-002 | Inactive user has a valid session. | Deny protected access and require reactivation by authorized Admin. |
| DSP-EC-003 | Volunteer requests another Volunteer's attempt. | Return `FORBIDDEN` or `NOT_FOUND`. |
| DSP-EC-004 | Admin Assistant calls approval endpoint directly. | Return `FORBIDDEN` and audit where required. |
| DSP-EC-005 | Admin Assistant calls certificate issue endpoint directly. | Return `FORBIDDEN` and audit where required. |
| DSP-EC-006 | Role changes during active browser session. | Revalidate role on protected backend operation. |
| DSP-EC-007 | Client attempts to update submitted attempt. | Reject with `IMMUTABLE_RECORD` or `FORBIDDEN`. |
| DSP-EC-008 | Client attempts to update audit log. | Reject; audit logs are append-only. |
| DSP-EC-009 | Expected answers requested during active assessment. | Deny or redact expected answers. |
| DSP-EC-010 | Certificate issue attempted before training completion. | Return `CERTIFICATE_NOT_ELIGIBLE`. |
| DSP-EC-011 | Published template edit attempted. | Return `TEMPLATE_VERSION_LOCKED`. |
| DSP-EC-012 | Dataset item used by attempt is delete-requested. | Block deletion and preserve historical review. |
| DSP-EC-013 | Analytics export requested by Volunteer. | Return `FORBIDDEN`. |
| DSP-EC-014 | Asset URL is shared outside authorized context. | Require signed or permission-checked access where supported. |
| DSP-EC-015 | Audit log includes sensitive secret by mistake. | Treat as security incident and remediate according to operational policy. |

## Acceptance Criteria

Security and Permissions is accepted when:

- Protected endpoints require authentication.
- Inactive users are denied protected access.
- Role checks are enforced server-side.
- Volunteer access is scoped to owned records.
- Admin-only final actions are blocked for Admin Assistants.
- Submitted attempts are immutable.
- Audit logs are append-only.
- Expected answers are protected during active assessments.
- Training unlock cannot occur from automatic pass alone.
- Certificate issue cannot occur before training completion.
- Published templates cannot be edited in place.
- Historical datasets remain readable.
- Analytics remains read-only.
- Critical actions create audit logs.
- API errors match `08_API_Specification.md`.
- Firebase or Firestore implementations preserve the same rules through trusted backend code or security rules.

## AI Implementation Guidance

AI coding tools must implement security as a first-class architecture layer, not as scattered UI conditionals.

### Recommended Implementation Modules

Recommended modules:

- `AuthService`
- `SessionService`
- `RoleService`
- `PermissionService`
- `OwnershipPolicy`
- `WorkflowPolicy`
- `AuditService`
- `SecurityEventLogger`
- `AssetAccessService`
- `ExpectedAnswerGuard`
- `AdminPermissionGate`
- `ApiAuthorizationMiddleware`

### Server-Side Rules

Server-side implementation must:

- Validate authentication.
- Validate active user status.
- Validate role.
- Validate ownership.
- Validate workflow state.
- Enforce immutable records.
- Enforce append-only audit.
- Protect expected answers.
- Write audit logs for critical actions.
- Return standard API errors.

### Client-Side Rules

Client-side implementation should:

- Hide restricted navigation.
- Disable restricted controls.
- Show locked-state explanations.
- Show permission messages for `FORBIDDEN`.
- Refresh role and profile state after login and critical actions.
- Never store scoring keys or expected answers in client-accessible state.

### Firebase / Firestore Guidance

If using Firebase:

- Use Authentication for identity.
- Store canonical role in trusted user profile or custom claims.
- Use Cloud Functions or trusted server actions for critical mutations.
- Use Firestore security rules for owner checks and basic role gates.
- Do not allow direct client writes to attempts after submission.
- Do not allow direct client writes to audit logs.
- Do not allow direct client reads of expected answers during active sessions.
- Revalidate custom claims or role document on protected operations.

### Testing Guidance

Automated tests should cover:

- Unauthenticated access rejection.
- Inactive user rejection.
- Volunteer owner access success.
- Volunteer cross-user access failure.
- Admin access success.
- Admin Assistant restricted action failure.
- Attempt immutability.
- Audit append-only behavior.
- Expected-answer redaction.
- Training locked before qualification.
- Certificate issue blocked before training completion.
- Published template edit blocked.
- Dataset deletion blocked when used by attempt.
- Role change mid-session.
- Analytics/report access restrictions.
- Asset access restrictions.

### AI Coding Guardrails

AI coding tools must not:

- Implement role checks only in UI.
- Trust client-sent role values.
- Let Volunteers access other Volunteers' private records.
- Let Admin Assistants approve qualification.
- Let Admin Assistants issue or revoke certificates.
- Let submitted attempts be updated.
- Let audit logs be updated or deleted.
- Store expected answers in client bundles.
- Return expected answers during active assessments.
- Use analytics to mutate workflow state.
- Skip audit logs for critical actions.

AI coding tools may:

- Add reusable policy helpers.
- Add permission-aware route guards.
- Add custom claims synchronization.
- Add signed URL access for files.
- Add rate limiting.
- Add security event monitoring.
- Add MFA for Admin roles if supported by selected auth provider.

## Traceability Matrix

| Security Area | Source Dependency | Implementation Target |
| --- | --- | --- |
| Roles | `03_Data_Dictionary.md`, `08_API_Specification.md` | `USR-003`, auth context |
| Active status | `03_Data_Dictionary.md` | `USR-004` |
| Volunteer ownership | `04_Functional_Specification.md`, `08_API_Specification.md` | API authorization policies |
| Admin Assistant restrictions | `04_Functional_Specification.md`, `13_Admin_Portal.md` | Permission service |
| Attempt immutability | `07_Database_Design.md`, `09_Assessment_Engine.md` | Attempt write policies |
| Expected-answer protection | `09_Assessment_Engine.md`, `14_Analytics_and_Reporting.md` | Expected answer guard |
| Template immutability | `10_Template_Engine.md` | Template lifecycle policies |
| Training gate | `12_Training_Module.md` | Training access policies |
| Certificate gate | `04_Functional_Specification.md`, `13_Admin_Portal.md` | Certificate service |
| Audit logs | `03_Data_Dictionary.md`, `07_Database_Design.md` | `audit_logs` |
| Firebase security | `07_Database_Design.md`, `08_API_Specification.md` | Rules and trusted functions |

## Completion Standard

Security and Permissions is complete when DEAP enforces authentication, role-based access, ownership, workflow gates, immutable history, append-only audit logging, expected-answer protection, and Admin Assistant restrictions through trusted backend or database security controls across every protected workflow.
