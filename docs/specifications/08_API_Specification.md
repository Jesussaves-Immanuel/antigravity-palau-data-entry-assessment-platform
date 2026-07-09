# DEAP - API Specification

**Document ID:** DAS-001  
**Version:** 1.0  
**Status:** Draft for Implementation  
**Project:** Palau Data Entry Assessment Platform (DEAP)  
**Repository:** DEAP Repository v1.0  
**Created:** 2026-07-09  
**Owner:** Palau DEAP Product Team  
**Primary Audience:** AI coding platforms, backend engineers, full-stack engineers, frontend engineers, QA engineers, API designers

---

## 1. Purpose

This document defines the implementation-ready API contract for DEAP. It describes API principles, authentication, authorization, endpoint groups, request and response conventions, workflow-specific operations, error handling, audit behavior, acceptance criteria, and AI implementation guidance.

The API must enforce DEAP business rules from the backend or trusted server layer. The UI must never be the only enforcement point for assessment order, attempt limits, Admin approval, training unlock, certification, template versioning, or audit integrity.

---

## 2. Dependencies

| Dependency | Document / Source | Usage |
|---|---|---|
| DEP-001 | `00_Project_Charter_v1.0.md` | Defines mandatory workflow, role boundaries, attempt limit, qualification, training, certification, and AI boundaries. |
| DEP-002 | `01_Requirements_Consolidation.md` | Defines mission sequence, assessment framework, template requirements, and approved architecture engines. |
| DEP-003 | `02_Domain_Model.md` | Defines entities and relationships exposed through APIs. |
| DEP-004 | `03_Data_Dictionary.md` | Defines canonical field IDs, names, validation rules, and mappings used in payloads. |
| DEP-005 | `04_Functional_Specification.md` | Defines functional workflows and business behavior. |
| DEP-006 | `05_UX_UI_Specification.md` | Defines screens and UI states that consume API responses. |
| DEP-007 | `06_Design_System.md` | Defines UI states and feedback patterns supported by API status/error contracts. |
| DEP-008 | `07_Database_Design.md` | Defines persistence model, table names, constraints, and transaction requirements. |
| DEP-009 | `Full Salesforce Study phase 1-7_Google_ai_studio_code.md` | Defines CRM simulation workflow and Salesforce mapping behavior. |

---

## 3. Scope

### 3.1 In Scope

- API design principles.
- Authentication and authorization requirements.
- Standard response envelope.
- Standard error envelope.
- Pagination, filtering, sorting, and idempotency.
- Volunteer APIs.
- Assessment, session, attempt, and result APIs.
- Mission-specific APIs.
- Admin review and qualification APIs.
- Template and dataset APIs.
- Training and certification APIs.
- Gamification APIs.
- Analytics APIs.
- Notification APIs.
- Audit APIs.
- CRM simulation APIs.
- File/asset reference APIs.
- Webhook/event guidance.
- Acceptance criteria and AI implementation guidance.

### 3.2 Out of Scope

- Detailed scoring algorithms. See future `09_Assessment_Engine.md`.
- Template rendering internals. See future `10_Template_Engine.md`.
- Full production Salesforce API synchronization.
- Final OpenAPI YAML file generation, though this document is structured so one can be generated later.

---

## 4. API Style

### 4.1 Recommended Style

Use REST-style HTTPS JSON APIs as the canonical contract.

Recommended base path:

```text
/api/v1
```

Recommended content type:

```text
application/json
```

### 4.2 Firebase / Serverless Adaptation

If implemented using Firebase, callable functions, server actions, or edge functions may replace literal REST routes, but they must preserve:

- Same operation names and business meaning.
- Same request/response payload intent.
- Same role enforcement.
- Same transaction-equivalent behavior.
- Same error codes.
- Same audit side effects.

---

## 5. Mandatory Requirements vs AI Creative Freedom

### 5.1 Mandatory Requirements

AI coding tools must preserve:

- Backend enforcement of role permissions.
- Attempt limit of `5`.
- Mission order gating.
- Assessment Attempt immutability.
- Training unlock only after Admin qualification approval.
- Certificate issue only after training completion.
- Admin Assistant restrictions.
- Template versioning.
- Dataset preservation for historical attempts.
- Append-only audit log behavior.
- Data Dictionary field meanings.
- Database constraints from `07_Database_Design.md`.

### 5.2 AI Creative Freedom

AI coding tools may choose:

- Framework.
- REST controllers, route handlers, server actions, or cloud functions.
- Validation library.
- Auth provider.
- ORM.
- OpenAPI generation tool.
- Pagination implementation.
- File storage provider.
- Cache strategy.

Creative choices must not move mandatory enforcement solely into client code.

---

## 6. Authentication and Authorization

### 6.1 Roles

| Role | API Capabilities |
|---|---|
| `volunteer` | Own profile, own dashboard, own sessions, own attempts, own training, own certificate, own notifications. |
| `admin` | Full operational access, approval, rejection, certification, template/dataset/training management, analytics, audit. |
| `admin_assistant` | Monitoring, reporting, upload/support functions, template/dataset/training assistance where permitted. No final approval or certificate issue/revoke. |

Role field reference: `USR-003`.

### 6.2 Auth Requirements

| Requirement ID | Requirement |
|---|---|
| AUTH-FR-001 | Protected endpoints must require authenticated user context. |
| AUTH-FR-002 | Role checks must occur on the backend/trusted layer. |
| AUTH-FR-003 | Inactive users must be denied protected access. |
| AUTH-FR-004 | Volunteer endpoints must prevent access to other Volunteers' private data unless caller is Admin/Admin Assistant with permission. |
| AUTH-FR-005 | Admin Assistant must be blocked from approval and certification mutation endpoints. |

---

## 7. Standard Response Envelope

Successful responses should use:

```json
{
  "success": true,
  "data": {},
  "meta": {
    "requestId": "req_123",
    "timestamp": "2026-07-09T20:30:00Z"
  }
}
```

List responses should use:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "total": 100,
    "hasNextPage": true
  },
  "meta": {
    "requestId": "req_123",
    "timestamp": "2026-07-09T20:30:00Z"
  }
}
```

---

## 8. Standard Error Envelope

Errors should use:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields are invalid.",
    "details": [
      {
        "field": "email_address",
        "fieldId": "VOL-004",
        "message": "Enter a valid email address."
      }
    ]
  },
  "meta": {
    "requestId": "req_123",
    "timestamp": "2026-07-09T20:30:00Z"
  }
}
```

### 8.1 Error Codes

| Code | HTTP Status | Meaning |
|---|---:|---|
| `UNAUTHENTICATED` | 401 | Caller is not authenticated. |
| `FORBIDDEN` | 403 | Caller lacks role or ownership permission. |
| `NOT_FOUND` | 404 | Resource does not exist or caller cannot see it. |
| `VALIDATION_ERROR` | 422 | Payload failed field validation. |
| `ATTEMPT_LIMIT_REACHED` | 409 | Volunteer has used all allowed attempts. |
| `MISSION_LOCKED` | 409 | Mission is not available because prerequisites are incomplete. |
| `SESSION_EXPIRED` | 409 | Assessment session expired. |
| `IMMUTABLE_RECORD` | 409 | Caller attempted to mutate immutable record. |
| `TEMPLATE_VERSION_LOCKED` | 409 | Caller attempted to mutate published template version. |
| `TRAINING_LOCKED` | 409 | Training access attempted before qualification. |
| `CERTIFICATE_NOT_ELIGIBLE` | 409 | Certificate issue attempted before eligibility. |
| `DUPLICATE_RECORD` | 409 | Unique or duplicate-detection rule failed. |
| `INTERNAL_ERROR` | 500 | Unexpected system failure. |

---

## 9. Pagination, Filtering, Sorting

### 9.1 Query Parameters

| Parameter | Purpose |
|---|---|
| `page` | 1-based page number. |
| `pageSize` | Number of records per page. |
| `sort` | Sort field, optionally prefixed with `-` for descending. |
| `q` | Search text. |
| `status` | Filter by lifecycle/status fields. |
| `from` | Start datetime/date filter. |
| `to` | End datetime/date filter. |

### 9.2 List Endpoint Requirements

- Default `pageSize` should be reasonable, such as `25`.
- Maximum `pageSize` should be capped.
- Admin list endpoints should support filtering by key statuses.
- Volunteer-owned list endpoints must be scoped to authenticated Volunteer unless Admin/Admin Assistant.

---

## 10. Idempotency and Transactions

### 10.1 Idempotency

Mutation endpoints that create irreversible records must support idempotency keys:

```http
Idempotency-Key: client-generated-key
```

Required for:

- Assessment submission.
- Admin approval/rejection.
- Certificate issue/revoke.
- Template publish.
- Dataset publish/archive.

### 10.2 Transaction Requirements

The following operations must be transactional or transaction-equivalent:

- Start assessment session after checking attempt count.
- Submit assessment attempt and scoring result.
- Admin approval and training unlock.
- Certificate issue and Volunteer status update.
- Template publish/version creation.
- Dataset archive when preserving historical references.
- Critical action plus audit log creation.

---

## 11. Endpoint Summary

| Group | Base Path | Purpose |
|---|---|---|
| Auth / Me | `/api/v1/me` | Current user, role, profile, dashboard bootstrap. |
| Volunteers | `/api/v1/volunteers` | Volunteer profile and Admin management. |
| Assessments | `/api/v1/assessments` | Assessment definitions and mission availability. |
| Sessions | `/api/v1/assessment-sessions` | Start, autosave, resume, submit live sessions. |
| Attempts | `/api/v1/assessment-attempts` | Read immutable attempt history and results. |
| Templates | `/api/v1/templates` | Template management and versioning. |
| Datasets | `/api/v1/datasets` | Dataset management and dataset items. |
| CRM Simulation | `/api/v1/crm-simulation` | Organization, Contact, Campaign, Campaign Member helpers. |
| Admin Reviews | `/api/v1/admin/reviews` | Qualification approval/rejection. |
| Training | `/api/v1/training` | Training modules, progress, live sessions. |
| Certificates | `/api/v1/certificates` | Certificate issue, revoke, download metadata. |
| Gamification | `/api/v1/gamification` | XP, badges, awards, rank. |
| Analytics | `/api/v1/analytics` | Metrics and dashboard data. |
| Notifications | `/api/v1/notifications` | User notifications. |
| Audit Logs | `/api/v1/audit-logs` | Admin audit viewing. |

---

## 12. Current User APIs

### 12.1 `GET /api/v1/me`

Returns authenticated user, role, and profile summary.

Roles: all authenticated users.

Response data:

```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "displayName": "Jane Doe",
    "role": "volunteer",
    "isActive": true
  },
  "volunteer": {
    "id": "uuid",
    "qualificationStatus": "in_progress",
    "trainingStatus": "locked",
    "certificationStatus": "not_eligible",
    "readyForSalesforce": false
  }
}
```

Field references: `USR-001` through `USR-004`, `VOL-001`, `VOL-008` through `VOL-011`.

---

## 13. Volunteer APIs

### 13.1 `POST /api/v1/volunteers`

Creates a Volunteer profile during sign-up.

Roles: public sign-up flow or authenticated Admin, depending implementation.

Request:

```json
{
  "fullName": "Jane Doe",
  "phoneNumber": "+233...",
  "emailAddress": "jane@example.com",
  "age": 24,
  "homeAddress": "Optional address"
}
```

Field references: `VOL-002` through `VOL-006`.

### 13.2 `GET /api/v1/volunteers/me`

Returns authenticated Volunteer profile, statuses, mission progress, training status, certificate summary, and gamification summary.

Roles: Volunteer.

### 13.3 `GET /api/v1/volunteers`

Admin list/search Volunteers.

Roles: Admin, Admin Assistant.

Filters:

- `q`
- `qualificationStatus`
- `trainingStatus`
- `certificationStatus`
- `readyForSalesforce`

### 13.4 `GET /api/v1/volunteers/{volunteerId}`

Returns Volunteer detail for Admin review and support.

Roles: Admin, Admin Assistant.

### 13.5 `PATCH /api/v1/volunteers/{volunteerId}`

Updates allowed profile fields.

Roles: Volunteer for own allowed profile fields, Admin for managed updates.

Mandatory restrictions:

- Volunteer cannot self-update qualification, training, certification, or ready-for-Salesforce states.
- Admin Assistant cannot perform status changes equivalent to approval or certification.

---

## 14. Assessment Definition APIs

### 14.1 `GET /api/v1/assessments`

Returns assessment definitions in approved mission order.

Roles: authenticated users.

Response must include:

- `assessmentCode` (`ASM-001`)
- `name` (`ASM-002`)
- `assessmentType` (`ASM-003`)
- `sequenceOrder` (`ASM-004`)
- `timeLimitSeconds` (`ASM-006`)
- `attemptLimit` (`ASM-007`)
- availability state for current Volunteer when caller is Volunteer

### 14.2 `GET /api/v1/assessments/{assessmentCode}`

Returns assessment definition, instructions, rules summary, and start eligibility.

Roles: authenticated users.

### 14.3 `POST /api/v1/assessments`

Creates assessment definition.

Roles: Admin.

### 14.4 `PATCH /api/v1/assessments/{assessmentId}`

Updates draft/configurable assessment fields.

Roles: Admin.

Mandatory restrictions:

- Must not reorder approved core missions without approved document change.
- Attempt limit must remain `5` unless approved policy changes.

---

## 15. Assessment Session APIs

### 15.1 `POST /api/v1/assessment-sessions`

Starts an assessment session.

Roles: Volunteer.

Request:

```json
{
  "assessmentCode": "mission_1_readiness"
}
```

Backend must:

- Verify authenticated Volunteer.
- Verify mission is unlocked and in sequence.
- Verify attempt count is below `5`.
- Create `assessment_sessions` record.
- Return session ID, attempt number, timer metadata, template metadata, dataset metadata as needed.

Error cases:

- `MISSION_LOCKED`
- `ATTEMPT_LIMIT_REACHED`
- `FORBIDDEN`

### 15.2 `GET /api/v1/assessment-sessions/{sessionId}`

Returns live session state.

Roles: owning Volunteer, Admin for support/read-only.

### 15.3 `PATCH /api/v1/assessment-sessions/{sessionId}/autosave`

Autosaves draft payload.

Roles: owning Volunteer.

Request:

```json
{
  "currentStepKey": "organization",
  "draftPayload": {}
}
```

Field references: `SES-006`, `SES-009`, `SES-010`.

### 15.4 `POST /api/v1/assessment-sessions/{sessionId}/submit`

Submits a session and creates an immutable attempt.

Roles: owning Volunteer.

Request:

```json
{
  "answerPayload": {},
  "clientSubmittedAt": "2026-07-09T20:30:00Z"
}
```

Backend must:

- Verify session ownership.
- Verify session is active or submit-eligible.
- Validate payload against assessment/template rules.
- Run scoring or call scoring engine.
- Insert immutable `assessment_attempts`.
- Insert mission-specific result details where applicable.
- Update session status to `submitted`.
- Trigger gamification and notifications.
- Audit attempt submission.

Response:

```json
{
  "attemptId": "uuid",
  "normalizedScore": 86.5,
  "accuracyPercent": 92.0,
  "autoPassed": true,
  "resultUrl": "/volunteer/attempt/uuid/result"
}
```

Field references: `ATT-001` through `ATT-015`.

---

## 16. Assessment Attempt APIs

### 16.1 `GET /api/v1/assessment-attempts`

Returns attempt history.

Roles:

- Volunteer: own attempts only.
- Admin/Admin Assistant: filterable operational view.

Filters:

- `volunteerId`
- `assessmentId`
- `autoPassed`
- `from`
- `to`

### 16.2 `GET /api/v1/assessment-attempts/{attemptId}`

Returns immutable attempt detail, score, feedback, error details, and historical template/dataset references.

Roles: owning Volunteer, Admin, Admin Assistant.

Mandatory restrictions:

- No general update endpoint for attempts.
- No delete endpoint for attempts.

---

## 17. Mission-Specific APIs

### 17.1 Readiness

`GET /api/v1/assessment-attempts/{attemptId}/readiness`

Returns structured readiness response.

Field references: `RDY-001` through `RDY-010`.

### 17.2 Typing

`GET /api/v1/assessment-attempts/{attemptId}/typing-result`

Returns typing details.

Field references: `TYP-001` through `TYP-006`.

### 17.3 Spreadsheet

`GET /api/v1/assessment-attempts/{attemptId}/spreadsheet-results`

Returns cell or row-level spreadsheet scoring details.

Field references: `XLS-001` through `XLS-007`.

### 17.4 Data Quality

`GET /api/v1/assessment-attempts/{attemptId}/data-quality-results`

Returns data quality challenge result details.

Field references: `DQC-001` through `DQC-006`.

---

## 18. CRM Simulation APIs

These endpoints support lookup and review behavior for Mission 3. Active assessment submission still flows through the session submit endpoint.

### 18.1 `GET /api/v1/crm-simulation/campaigns`

Returns active campaigns for lookup.

Roles: Volunteer, Admin, Admin Assistant.

### 18.2 `GET /api/v1/crm-simulation/organizations/search`

Searches organizations for lookup or duplicate detection.

Roles: Volunteer during CRM session, Admin, Admin Assistant.

### 18.3 `GET /api/v1/crm-simulation/contacts/search`

Searches contacts for lookup.

Roles: Volunteer during CRM session, Admin, Admin Assistant.

### 18.4 `GET /api/v1/assessment-attempts/{attemptId}/crm-result`

Returns submitted CRM payload, Organization, Contact, Campaign Member, score, and errors for historical review.

Roles: owning Volunteer, Admin, Admin Assistant.

Field references: `ORG-001` through `ORG-027`, `CON-001` through `CON-037`, `CAM-001` through `CAM-007`.

Mandatory restriction:

- Do not expose expected answer payload to Volunteers during active assessment.

---

## 19. Admin Review APIs

### 19.1 `GET /api/v1/admin/reviews`

Returns review queue.

Roles: Admin.

Filters:

- `reviewStatus`
- `qualificationDecision`
- `q`
- `from`
- `to`

### 19.2 `POST /api/v1/admin/reviews/{volunteerId}/approve`

Approves Volunteer qualification.

Roles: Admin only.

Request:

```json
{
  "adminNotes": "Approved for training."
}
```

Backend must:

- Verify caller is Admin.
- Verify automatic pass conditions.
- Create/update `admin_reviews`.
- Set Volunteer qualification status to `qualified`.
- Unlock training.
- Create notification.
- Create audit log.

### 19.3 `POST /api/v1/admin/reviews/{volunteerId}/reject`

Rejects qualification.

Roles: Admin only.

Request:

```json
{
  "qualificationReason": "Accuracy below standard after final attempt.",
  "adminNotes": "Optional internal note."
}
```

Backend must require reason and audit action.

Admin Assistant attempting these endpoints must receive `FORBIDDEN`.

---

## 20. Template APIs

### 20.1 `GET /api/v1/templates`

Lists templates.

Roles: Admin, Admin Assistant.

Filters:

- `templateType`
- `lifecycleStatus`
- `templateCode`

### 20.2 `POST /api/v1/templates`

Creates draft template.

Roles: Admin, Admin Assistant if permitted.

### 20.3 `GET /api/v1/templates/{templateId}`

Returns template with sections, fields, mappings, and preview payload.

Roles: Admin, Admin Assistant.

### 20.4 `PATCH /api/v1/templates/{templateId}`

Updates draft template.

Roles: Admin, Admin Assistant if permitted.

Mandatory restriction:

- If template is published, return `TEMPLATE_VERSION_LOCKED`; use create-version endpoint.

### 20.5 `POST /api/v1/templates/{templateId}/duplicate`

Duplicates template into draft.

Roles: Admin, Admin Assistant if permitted.

### 20.6 `POST /api/v1/templates/{templateId}/publish`

Publishes draft template.

Roles: Admin.

Must audit publish.

### 20.7 `POST /api/v1/templates/{templateId}/create-version`

Creates new draft version from published template.

Roles: Admin, Admin Assistant if permitted.

### 20.8 `POST /api/v1/templates/{templateId}/archive`

Archives template.

Roles: Admin.

---

## 21. Dataset APIs

### 21.1 `GET /api/v1/datasets`

Lists datasets.

Roles: Admin, Admin Assistant.

### 21.2 `POST /api/v1/datasets`

Creates dataset.

Roles: Admin, Admin Assistant if permitted.

### 21.3 `GET /api/v1/datasets/{datasetId}`

Returns dataset metadata and items.

Roles: Admin, Admin Assistant.

### 21.4 `PATCH /api/v1/datasets/{datasetId}`

Updates draft dataset metadata.

Roles: Admin, Admin Assistant if permitted.

### 21.5 `POST /api/v1/datasets/{datasetId}/items`

Creates dataset item.

Roles: Admin, Admin Assistant if permitted.

Request includes `sourcePayload`, `expectedPayload`, optional `assetUrl`.

Field references: `DIT-003` through `DIT-005`.

### 21.6 `POST /api/v1/datasets/{datasetId}/publish`

Publishes dataset.

Roles: Admin.

### 21.7 `POST /api/v1/datasets/{datasetId}/archive`

Archives dataset without deleting historical items.

Roles: Admin.

---

## 22. Training APIs

### 22.1 `GET /api/v1/training/modules`

Returns training modules.

Roles:

- Volunteer: only when training unlocked.
- Admin/Admin Assistant: management view.

Locked Volunteer access returns `TRAINING_LOCKED`.

### 22.2 `POST /api/v1/training/modules`

Creates training module.

Roles: Admin, Admin Assistant if permitted.

### 22.3 `PATCH /api/v1/training/modules/{moduleId}`

Updates training module.

Roles: Admin, Admin Assistant if permitted.

### 22.4 `POST /api/v1/training/progress/{moduleId}/start`

Starts module progress for authenticated Volunteer.

Roles: Volunteer.

### 22.5 `POST /api/v1/training/progress/{moduleId}/complete`

Completes module progress for authenticated Volunteer.

Roles: Volunteer or Admin for managed completion if approved.

Backend must update certification eligibility when all requirements are met.

### 22.6 `GET /api/v1/training/live-sessions`

Returns live training sessions.

Roles: authenticated users with relevant visibility.

### 22.7 `POST /api/v1/training/live-sessions/{sessionId}/attendance`

Records attendance.

Roles: Admin, Admin Assistant if permitted.

---

## 23. Certificate APIs

### 23.1 `GET /api/v1/certificates/me`

Returns authenticated Volunteer certificate status.

Roles: Volunteer.

### 23.2 `GET /api/v1/certificates`

Lists certificates.

Roles: Admin.

### 23.3 `POST /api/v1/certificates/{volunteerId}/issue`

Issues certificate.

Roles: Admin only.

Backend must:

- Verify Volunteer is qualified.
- Verify training is completed.
- Generate unique certificate number.
- Create certificate record.
- Set Volunteer certification status to `issued`.
- Set `ready_for_salesforce` true.
- Notify Volunteer.
- Audit action.

### 23.4 `POST /api/v1/certificates/{certificateId}/revoke`

Revokes certificate.

Roles: Admin only.

Request:

```json
{
  "revocationReason": "Reason for revocation."
}
```

Backend must require reason and audit action.

### 23.5 `GET /api/v1/certificates/{certificateId}/download`

Returns download metadata or signed URL.

Roles: owning Volunteer, Admin.

---

## 24. Gamification APIs

### 24.1 `GET /api/v1/gamification/me`

Returns Volunteer XP, rank, and badges.

Roles: Volunteer.

### 24.2 `GET /api/v1/gamification/badges`

Returns badge definitions.

Roles: authenticated users.

### 24.3 `POST /api/v1/gamification/badges`

Creates badge definition.

Roles: Admin.

Mandatory restriction:

- Gamification endpoints must never directly qualify Volunteers or unlock training.

---

## 25. Analytics APIs

### 25.1 `GET /api/v1/analytics/overview`

Returns core metrics:

- Volunteer registration count.
- Assessment completion rate.
- Mission pass rate.
- Average accuracy percent.
- Average duration.
- Qualification rate.
- Training completion rate.
- Certification count.

Roles: Admin, Admin Assistant if permitted.

### 25.2 `GET /api/v1/analytics/assessments`

Returns assessment-level metrics.

Roles: Admin, Admin Assistant if permitted.

### 25.3 `GET /api/v1/analytics/volunteers`

Returns volunteer funnel/status metrics.

Roles: Admin, Admin Assistant if permitted.

---

## 26. Notification APIs

### 26.1 `GET /api/v1/notifications`

Returns notifications for authenticated user.

Roles: authenticated users.

### 26.2 `POST /api/v1/notifications/{notificationId}/read`

Marks notification as read.

Roles: notification recipient.

### 26.3 `POST /api/v1/notifications/read-all`

Marks all current user's notifications as read.

Roles: authenticated users.

---

## 27. Audit APIs

### 27.1 `GET /api/v1/audit-logs`

Returns audit logs.

Roles: Admin.

Filters:

- `actorUserId`
- `action`
- `entityType`
- `entityId`
- `from`
- `to`

Mandatory restrictions:

- No public create endpoint.
- No update endpoint.
- No delete endpoint.
- Audit records are created by trusted backend operations only.

---

## 28. File and Asset APIs

### 28.1 `POST /api/v1/assets/upload-request`

Creates upload target or signed upload URL for source cards, training materials, or certificate assets.

Roles: Admin, Admin Assistant if permitted.

### 28.2 `GET /api/v1/assets/{assetId}`

Returns asset metadata or signed read URL when caller is authorized.

Roles: caller with resource permission.

Mandatory restrictions:

- Do not expose private source data to unauthorized users.
- Historical attempts must remain reviewable even if original asset URL is unavailable; structured source payload must remain stored.

---

## 29. Webhook and Event Guidance

Initial release does not require public webhooks. Internal domain events are recommended:

| Event | Trigger |
|---|---|
| `assessment.attempt_submitted` | Assessment submit succeeds. |
| `assessment.auto_passed` | Attempt meets automatic pass threshold. |
| `admin.volunteer_approved` | Admin approves qualification. |
| `admin.volunteer_rejected` | Admin rejects qualification. |
| `training.unlocked` | Training becomes available. |
| `training.completed` | Volunteer completes required training. |
| `certificate.issued` | Certificate is issued. |
| `certificate.revoked` | Certificate is revoked. |
| `template.published` | Template version is published. |
| `dataset.archived` | Dataset is archived. |

Events should drive notifications, analytics updates, gamification, and audit logging where appropriate.

---

## 30. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | API must enforce maximum assessment attempts of `5`. |
| BR-002 | API must enforce mission order gating. |
| BR-003 | API must create immutable Assessment Attempts on valid submission. |
| BR-004 | API must not expose update/delete operations for submitted attempts. |
| BR-005 | API must require Admin approval before qualification. |
| BR-006 | API must unlock training only after qualification. |
| BR-007 | API must issue certificates only after training completion. |
| BR-008 | API must block Admin Assistants from final approval and certificate issue/revoke. |
| BR-009 | API must prevent mutation of published templates. |
| BR-010 | API must preserve datasets used by historical attempts. |
| BR-011 | API must create audit logs for critical actions. |
| BR-012 | API must preserve Salesforce mappings for future integration. |

---

## 31. Functional Requirements

| Requirement ID | Requirement |
|---|---|
| FR-001 | API must support current user and role bootstrap. |
| FR-002 | API must support Volunteer registration, profile, dashboard, and history. |
| FR-003 | API must support assessment definitions, session start, autosave, submit, and result retrieval. |
| FR-004 | API must support all five mission result types. |
| FR-005 | API must support CRM lookup and historical CRM result review. |
| FR-006 | API must support Admin review approval and rejection. |
| FR-007 | API must support template lifecycle and versioning. |
| FR-008 | API must support dataset lifecycle and dataset items. |
| FR-009 | API must support training module and progress workflows. |
| FR-010 | API must support certificate issue, revoke, status, and download metadata. |
| FR-011 | API must support gamification, analytics, notifications, and audit log reads. |
| FR-012 | API must provide consistent error responses with field-level details. |

---

## 32. Non-Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NFR-001 | API operations that alter workflow state must be transactional or transaction-equivalent. |
| NFR-002 | API authorization must be enforced in trusted backend code. |
| NFR-003 | API validation must be deterministic and based on Data Dictionary and template rules. |
| NFR-004 | API must prevent duplicate submissions with idempotency or uniqueness rules. |
| NFR-005 | API responses must not leak expected assessment answers during active sessions. |
| NFR-006 | API must be compatible with future OpenAPI generation. |
| NFR-007 | API must support auditability and reproducible scoring. |
| NFR-008 | API must support mobile clients with predictable payloads and clear errors. |
| NFR-009 | API must protect sensitive Volunteer and contact data. |
| NFR-010 | API must support future Salesforce integration without workflow redesign. |

---

## 33. Edge Cases

| Edge Case ID | Scenario | Required API Handling |
|---|---|---|
| EC-001 | Volunteer starts assessment after five attempts. | Return `ATTEMPT_LIMIT_REACHED`. |
| EC-002 | Volunteer starts locked mission. | Return `MISSION_LOCKED`. |
| EC-003 | Volunteer submits expired session. | Return `SESSION_EXPIRED` or apply approved timeout policy. |
| EC-004 | Duplicate submit request arrives. | Return existing attempt for idempotency key or block duplicate by unique session. |
| EC-005 | Admin Assistant calls approve endpoint. | Return `FORBIDDEN` and audit attempt where appropriate. |
| EC-006 | Certificate issue before training completion. | Return `CERTIFICATE_NOT_ELIGIBLE`. |
| EC-007 | Published template patch attempted. | Return `TEMPLATE_VERSION_LOCKED`. |
| EC-008 | Dataset archive requested while used by attempts. | Archive for new use but preserve historical readability. |
| EC-009 | Validation error on nested field. | Return field path and Data Dictionary field ID when possible. |
| EC-010 | Asset URL missing for historical attempt. | Return structured payload and missing asset warning. |
| EC-011 | User role changes mid-session. | Revalidate role on mutation and return `FORBIDDEN` if needed. |
| EC-012 | Analytics unavailable or stale. | Return latest `computedAt` and clear stale metadata. |

---

## 34. Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AC-001 | `08_API_Specification.md` exists in the repository root. |
| AC-002 | The document includes metadata, document ID, version, dependencies, business rules, functional requirements, non-functional requirements, edge cases, acceptance criteria, and AI implementation guidance. |
| AC-003 | The document defines authentication, authorization, response envelopes, error envelopes, pagination, idempotency, and transactions. |
| AC-004 | The document defines endpoint groups for Volunteers, assessments, sessions, attempts, templates, datasets, CRM simulation, Admin reviews, training, certificates, gamification, analytics, notifications, audit, and assets. |
| AC-005 | The document preserves approved workflow rules and backend enforcement boundaries. |
| AC-006 | The document clearly distinguishes mandatory requirements from AI creative freedom. |
| AC-007 | The document is copyable Markdown and implementation-ready for AI coding platforms. |

---

## 35. AI Implementation Guidance

### 35.1 General Guidance

AI coding tools should implement APIs from workflow-critical endpoints outward:

1. Auth/current user bootstrap.
2. Volunteer dashboard.
3. Assessment definitions.
4. Session start/autosave/submit.
5. Attempt result retrieval.
6. Admin review approval/rejection.
7. Training and certification.
8. Templates and datasets.
9. CRM lookup helpers.
10. Notifications, analytics, audit.

### 35.2 Validation Guidance

Use:

- Data Dictionary field definitions.
- Template validation schemas.
- Database constraints.
- Backend service-level workflow checks.

Validation errors should include field names and Field IDs wherever practical.

### 35.3 Testing Guidance

Generated implementations should include tests for:

- Authentication required on protected endpoints.
- Role-based access for Admin, Admin Assistant, and Volunteer.
- Volunteer cannot access another Volunteer private records.
- Attempt limit enforcement.
- Mission order enforcement.
- Autosave ownership.
- Submit creates one immutable attempt.
- Duplicate submit handling.
- Admin Assistant approval blocked.
- Admin approval unlocks training.
- Certificate issue blocked before training completion.
- Published template patch blocked.
- Dataset archive preserves historical access.
- Audit log read-only behavior.
- Expected answers hidden during active assessment.

### 35.4 AI Must Not

AI tools must not:

- Implement approval, certification, or attempt submission as client-only logic.
- Expose expected answers during active assessments.
- Add update/delete attempt endpoints.
- Let Admin Assistants call Admin-only mutations.
- Skip audit logging for critical actions.
- Remove idempotency from irreversible operations.
- Replace structured errors with generic failures.

### 35.5 AI May

AI tools may:

- Generate OpenAPI YAML from this document.
- Add endpoint versioning helpers.
- Add request IDs and trace IDs.
- Add rate limiting.
- Add caching for read-only lists.
- Add typed SDK clients.
- Add server-side schema inference from Data Dictionary.

---

## 36. Change Control

Any API change that alters workflow order, role permissions, attempt limits, assessment immutability, template versioning, dataset preservation, training unlock, certification behavior, or Data Dictionary field meaning must be approved and reflected in this document before implementation.

| Version | Date | Change Summary | Author |
|---|---|---|---|
| 1.0 | 2026-07-09 | Initial implementation-ready API Specification created from approved DEAP source documents, Database Design, Functional Specification, and Data Dictionary. | Codex |

