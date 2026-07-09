# DEAP - Database Design

**Document ID:** DDB-001  
**Version:** 1.0  
**Status:** Draft for Implementation  
**Project:** Palau Data Entry Assessment Platform (DEAP)  
**Repository:** DEAP Repository v1.0  
**Created:** 2026-07-09  
**Owner:** Palau DEAP Product Team  
**Primary Audience:** AI coding platforms, database designers, backend engineers, full-stack engineers, QA engineers, API designers

---

## 1. Purpose

This document defines the implementation-ready database design for DEAP. It maps approved domain entities, Data Dictionary field IDs, functional workflows, UX states, and design-system state requirements into a durable persistence model.

The database must support assessment integrity, immutable attempt history, template versioning, dataset preservation, role-based access, Admin review, training unlock, certification, gamification, analytics, notifications, and audit logging.

---

## 2. Dependencies

| Dependency | Document / Source | Usage |
|---|---|---|
| DEP-001 | `00_Project_Charter_v1.0.md` | Defines mandatory business rules, role boundaries, attempt limits, training unlock, certification, and audit expectations. |
| DEP-002 | `01_Requirements_Consolidation.md` | Defines assessment framework, template requirements, qualification rules, and approved architecture engines. |
| DEP-003 | `02_Domain_Model.md` | Defines canonical entities and relationships. |
| DEP-004 | `03_Data_Dictionary.md` | Defines canonical fields, field IDs, validation, data types, and mappings. |
| DEP-005 | `04_Functional_Specification.md` | Defines functional workflows, system states, edge cases, and acceptance criteria. |
| DEP-006 | `05_UX_UI_Specification.md` | Defines UI states that require persistence such as locked, submitted, archived, read-only, issued, and revoked. |
| DEP-007 | `06_Design_System.md` | Defines state labels, status badges, and component states that must map to database status values. |
| DEP-008 | `DEAP_Project_Handover_Pack.md` | Defines product constitution, repository roadmap, and non-negotiable engineering decisions. |
| DEP-009 | `Full Salesforce Study phase 1-7_Google_ai_studio_code.md` | Defines CRM simulation entities, Salesforce mappings, relational workflow, and future Salesforce integration needs. |

---

## 3. Scope

### 3.1 In Scope

- Recommended canonical relational schema.
- Table inventory.
- Core columns and field ID mappings.
- Primary keys, foreign keys, uniqueness rules, and indexes.
- Enum values and status constraints.
- Immutable Assessment Attempt rules.
- Template versioning model.
- Dataset preservation model.
- CRM simulation persistence model.
- Admin review, training, certification, gamification, notification, analytics, and audit persistence.
- Migration and seed guidance.
- Firebase/Firestore adaptation guidance.
- AI implementation guidance.

### 3.2 Out of Scope

- Final API endpoint payloads. See future `08_API_Specification.md`.
- Detailed assessment scoring algorithms. See future `09_Assessment_Engine.md`.
- Template engine internals beyond persistence. See future `10_Template_Engine.md`.
- Production Salesforce synchronization. Initial release stores mappings and simulated records only.
- Exact ORM choice.

---

## 4. Recommended Database Strategy

### 4.1 Canonical Recommendation

Use a relational database as the canonical implementation model. PostgreSQL or a PostgreSQL-backed platform such as Supabase is recommended because DEAP requires:

- Strong relational integrity.
- Immutable submitted attempts.
- Transactional assessment submission.
- Template versioning.
- Dataset preservation.
- Admin approval and certification auditability.
- Efficient analytics queries.
- Future Salesforce mapping and integration readiness.

### 4.2 Firebase / Firestore Adaptation

AI builders using Firebase Studio or Firestore may implement this schema as collections and documents, but must preserve:

- Same entity boundaries.
- Same field names where practical.
- Same status values.
- Same immutability rules.
- Same attempt limit enforcement.
- Same template versioning behavior.
- Same audit-log append-only behavior.
- Same historical dataset and template references for submitted attempts.

Firestore implementations must enforce constraints in trusted backend code or security rules because Firestore does not provide all relational constraints natively.

---

## 5. Mandatory Requirements vs AI Creative Freedom

### 5.1 Mandatory Requirements

AI coding tools must preserve:

- Entity names and relationships from `02_Domain_Model.md`.
- Field meanings from `03_Data_Dictionary.md`.
- Attempt limit of `5`.
- Assessment Attempt immutability.
- Assessment Session as live/draft work and Assessment Attempt as final submitted history.
- Qualification equals automatic pass plus Admin approval.
- Training unlock only after qualification.
- Certificate issue only after training completion.
- Admin Assistant restrictions.
- Template versioning.
- Dataset preservation for historical attempts.
- Append-only audit logs.
- CRM simulation entities: Organization, Contact, Campaign, Campaign Member.
- Salesforce mapping fields for future integration.

### 5.2 AI Creative Freedom

AI coding tools may choose:

- ORM.
- Migration framework.
- UUID, ULID, or platform-native ID implementation.
- Physical naming conventions if mappings remain clear.
- Index tuning.
- Materialized analytics strategy.
- Cache strategy.
- JSON validation library.
- Deployment platform.

AI tools must not weaken constraints simply because a selected platform makes them inconvenient.

---

## 6. Global Database Standards

### 6.1 Naming

| Object | Standard |
|---|---|
| Tables | Lowercase plural `snake_case`, for example `assessment_attempts`. |
| Columns | Lowercase `snake_case`, matching `03_Data_Dictionary.md` canonical fields where practical. |
| Primary Keys | `id`. |
| Foreign Keys | Singular entity plus `_id`, for example `volunteer_id`. |
| Timestamps | `created_at`, `updated_at`, `archived_at`, `submitted_at`, `issued_at`, etc. |
| JSON Columns | Use `jsonb` in PostgreSQL. |
| Enums | Use database enum, checked text value, or application-level enum with DB check constraints. |

### 6.2 Global Columns

Most persistent tables should include:

| Column | Type | Required | Field ID | Notes |
|---|---|---|---|---|
| `id` | `uuid` | Yes | `SYS-001` | Primary key. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Set on insert. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Updated on mutation except immutable records. |
| `created_by_user_id` | `uuid` | Conditional | `SYS-004` | References `users.id` where applicable. |
| `updated_by_user_id` | `uuid` | Conditional | `SYS-005` | References `users.id` where applicable. |

Soft-deletable or archival tables should also include:

| Column | Type | Required | Field ID | Notes |
|---|---|---|---|---|
| `archived_at` | `timestamptz` | No | `SYS-006` | Prefer archival over deletion. |
| `archived_by_user_id` | `uuid` | No | `SYS-007` | Required when archived. |

Versioned tables should include:

| Column | Type | Required | Field ID | Notes |
|---|---|---|---|---|
| `version` | `integer` | Yes | `SYS-008` | Starts at `1`; increments by version lineage. |

---

## 7. Enum and Status Values

### 7.1 User Role

`users.role` must use:

- `volunteer`
- `admin`
- `admin_assistant`

Field reference: `USR-003`.

### 7.2 Volunteer Status Enums

| Column | Allowed Values | Field ID |
|---|---|---|
| `registration_status` | `draft`, `registered`, `inactive`, `blocked` | `VOL-007` |
| `qualification_status` | `not_started`, `in_progress`, `auto_passed`, `qualified`, `not_qualified`, `admin_rejected` | `VOL-008` |
| `training_status` | `locked`, `unlocked`, `in_progress`, `completed` | `VOL-009` |
| `certification_status` | `not_eligible`, `eligible`, `issued`, `revoked` | `VOL-010` |

### 7.3 Assessment and Template Enums

| Column | Allowed Values | Field ID |
|---|---|---|
| `assessment_type` | `volunteer_readiness`, `typing`, `crm_simulation`, `spreadsheet_simulation`, `data_quality_challenge`, `future_plugin` | `ASM-003` |
| `session_status` | `active`, `paused`, `expired`, `submitted`, `abandoned` | `SES-008` |
| `template_type` | `readiness`, `typing`, `crm`, `spreadsheet`, `quality`, `training`, `future_plugin` | `TPL-004` |
| `lifecycle_status` | `draft`, `published`, `archived` | `TPL-006`, `DAT-006` |

### 7.4 Review and Certification Enums

| Column | Allowed Values | Field ID |
|---|---|---|
| `review_status` | `pending`, `approved`, `rejected`, `needs_more_information` | `REV-002` |
| `qualification_decision` | `not_ready`, `qualified`, `rejected` | `REV-006` |
| `certificate_status` | `issued`, `revoked`, `expired` | `CRT-005` |

---

## 8. Table Inventory

| Table | Purpose | Core Entity |
|---|---|---|
| `users` | Authentication-adjacent user identity and role. | User |
| `volunteers` | Volunteer profile and lifecycle statuses. | Volunteer |
| `assessments` | Assessment definitions for missions. | Assessment |
| `assessment_sessions` | Live in-progress assessment work. | Assessment Session |
| `assessment_attempts` | Immutable submitted assessment history. | Assessment Attempt |
| `readiness_responses` | Mission 1 structured readiness data. | Readiness Response |
| `admin_reviews` | Admin qualification review decisions. | Admin Review |
| `assessment_templates` | Versioned template definitions. | Assessment Template |
| `assessment_sections` | Template sections. | Assessment Section |
| `assessment_fields` | Template field definitions and mappings. | Assessment Field |
| `datasets` | Dataset metadata. | Dataset |
| `dataset_items` | Source and expected payloads. | Dataset Item |
| `organizations` | CRM simulation organization/account records. | Organization |
| `contacts` | CRM simulation contact records. | Contact |
| `campaigns` | CRM simulation campaigns. | Campaign |
| `campaign_members` | CRM simulation campaign membership records. | Campaign Member |
| `typing_results` | Mission 2 detail metrics. | Typing Assessment |
| `spreadsheet_results` | Mission 4 grid/cell scoring details. | Spreadsheet Simulation |
| `data_quality_results` | Mission 5 correction details. | Data Quality Challenge |
| `gamification_profiles` | Volunteer XP/rank summary. | Gamification Profile |
| `badges` | Badge definitions. | Badge |
| `badge_awards` | Volunteer badge awards. | Badge Award |
| `training_modules` | Training content metadata. | Training Module |
| `training_progress` | Volunteer training progress. | Training Progress |
| `live_training_sessions` | Scheduled live training sessions. | Live Training Session |
| `live_training_attendance` | Volunteer attendance at live sessions. | Live Training Attendance |
| `certificates` | Certificate issue/revoke records. | Certificate |
| `notifications` | User notifications. | Notification |
| `analytics_snapshots` | Optional materialized analytics metrics. | Analytics Metric |
| `audit_logs` | Append-only critical action history. | Audit Log |

---

## 9. Entity Relationship Summary

| Relationship | Cardinality | Implementation |
|---|---|---|
| User to Volunteer | One to zero-or-one | `volunteers.user_id` unique FK to `users.id`. |
| Volunteer to Assessment Sessions | One to many | `assessment_sessions.volunteer_id`. |
| Volunteer to Assessment Attempts | One to many | `assessment_attempts.volunteer_id`. |
| Assessment to Sessions | One to many | `assessment_sessions.assessment_id`. |
| Assessment to Attempts | One to many | `assessment_attempts.assessment_id`. |
| Assessment to Template | Many to one optional | `assessments.template_id`. |
| Assessment to Dataset | Many to one optional | `assessments.dataset_id`. |
| Template to Sections | One to many | `assessment_sections.template_id`. |
| Section to Fields | One to many | `assessment_fields.section_id`. |
| Dataset to Dataset Items | One to many | `dataset_items.dataset_id`. |
| Volunteer to Admin Reviews | One to many | `admin_reviews.volunteer_id`. |
| Volunteer to Certificate | One to zero-or-many historical, one active | `certificates.volunteer_id`, partial unique active issued certificate recommended. |
| Volunteer to Training Progress | One to many | `training_progress.volunteer_id`. |
| Campaign to Campaign Members | One to many | `campaign_members.campaign_id`. |
| Contact to Campaign Members | One to many | `campaign_members.contact_id`. |
| Organization to Contacts | One to many | `contacts.primary_affiliation_id`. |

---

## 10. Core Identity Tables

### 10.1 `users`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `email` | `citext` or `varchar(320)` | Yes | `USR-001` | Unique, case-insensitive recommended. |
| `display_name` | `varchar(255)` | Yes | `USR-002` | Not blank. |
| `role` | `text` / enum | Yes | `USR-003` | Check role values. |
| `is_active` | `boolean` | Yes | `USR-004` | Default true. |
| `last_login_at` | `timestamptz` | No | `USR-005` | Updated on login. |
| `auth_provider` | `text` | No | `USR-006` | Implementation-specific. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Default now. |

Indexes:

- Unique index on `email`.
- Index on `role`.
- Index on `is_active`.

### 10.2 `volunteers`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `user_id` | `uuid` | Yes | `VOL-001` | Unique FK to `users.id`. |
| `full_name` | `varchar(255)` | Yes | `VOL-002` | Not blank. |
| `phone_number` | `varchar(40)` | Yes | `VOL-003` | Phone validation in app/backend. |
| `email_address` | `varchar(320)` | Yes | `VOL-004` | Should match user email unless exception. |
| `age` | `integer` | No | `VOL-005` | Positive if present. |
| `home_address` | `text` | No | `VOL-006` | Free-form. |
| `registration_status` | `text` | Yes | `VOL-007` | Default `registered`. |
| `qualification_status` | `text` | Yes | `VOL-008` | Default `not_started`. |
| `training_status` | `text` | Yes | `VOL-009` | Default `locked`. |
| `certification_status` | `text` | Yes | `VOL-010` | Default `not_eligible`. |
| `ready_for_salesforce` | `boolean` | Yes | `VOL-011` | Default false. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Default now. |

Indexes:

- Unique index on `user_id`.
- Index on `qualification_status`.
- Index on `training_status`.
- Index on `certification_status`.
- Search index on `full_name`, `email_address`, `phone_number` where supported.

---

## 11. Assessment Tables

### 11.1 `assessments`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `assessment_code` | `varchar(100)` | Yes | `ASM-001` | Unique stable code. |
| `name` | `varchar(255)` | Yes | `ASM-002` | Not blank. |
| `assessment_type` | `text` | Yes | `ASM-003` | Check allowed values. |
| `sequence_order` | `integer` | Yes | `ASM-004` | Unique for required missions. |
| `instructions` | `text` | Yes | `ASM-005` | Presented before start. |
| `time_limit_seconds` | `integer` | No | `ASM-006` | Positive when present. |
| `attempt_limit` | `integer` | Yes | `ASM-007` | Must default to `5`. |
| `passing_score` | `numeric(5,2)` | Yes | `ASM-008` | `0` to `100` recommended. |
| `template_id` | `uuid` | No | `ASM-009` | FK to `assessment_templates.id`. |
| `dataset_id` | `uuid` | No | `ASM-010` | FK to `datasets.id`. |
| `validation_rules` | `jsonb` | Yes | `ASM-011` | Machine-readable schema. |
| `scoring_rules` | `jsonb` | Yes | `ASM-012` | Machine-readable scoring config. |
| `feedback_rules` | `jsonb` | No | `ASM-013` | Optional feedback config. |
| `gamification_rewards` | `jsonb` | No | `ASM-014` | Optional rewards config. |
| `lifecycle_status` | `text` | Yes | `SYS-009` | `draft`, `published`, `archived` recommended. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Default now. |

Indexes:

- Unique index on `assessment_code`.
- Unique index on `sequence_order` for active required missions.
- Index on `assessment_type`.
- Index on `lifecycle_status`.

### 11.2 `assessment_sessions`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `volunteer_id` | `uuid` | Yes | `SES-001` | FK to `volunteers.id`. |
| `assessment_id` | `uuid` | Yes | `SES-002` | FK to `assessments.id`. |
| `attempt_number` | `integer` | Yes | `SES-003` | `1` through `5`. |
| `started_at` | `timestamptz` | Yes | `SES-004` | Set on session start. |
| `expires_at` | `timestamptz` | No | `SES-005` | Required for timed assessments. |
| `last_autosaved_at` | `timestamptz` | No | `SES-006` | Updated on autosave. |
| `resume_token_hash` | `varchar(255)` | No | `SES-007` | Store hash, not raw token. |
| `session_status` | `text` | Yes | `SES-008` | Default `active`. |
| `current_step_key` | `varchar(100)` | No | `SES-009` | Multi-step workflow progress. |
| `draft_payload` | `jsonb` | No | `SES-010` | Autosaved draft answers. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Default now. |

Constraints:

- `attempt_number between 1 and 5`.
- At most one active session per volunteer and assessment is recommended.

Indexes:

- Index on `(volunteer_id, assessment_id)`.
- Index on `session_status`.
- Index on `expires_at`.

### 11.3 `assessment_attempts`

Assessment Attempts are immutable submitted records.

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `session_id` | `uuid` | Yes | `ATT-001` | FK to `assessment_sessions.id`; unique recommended. |
| `volunteer_id` | `uuid` | Yes | `ATT-002` | FK to `volunteers.id`. |
| `assessment_id` | `uuid` | Yes | `ATT-003` | FK to `assessments.id`. |
| `attempt_number` | `integer` | Yes | `ATT-004` | Immutable; `1` through `5`. |
| `submitted_at` | `timestamptz` | Yes | `ATT-005` | Set once. |
| `duration_seconds` | `integer` | Yes | `ATT-006` | Non-negative. |
| `answer_payload` | `jsonb` | Yes | `ATT-007` | Immutable submitted answers. |
| `raw_score` | `numeric(10,2)` | Yes | `ATT-008` | Calculated by engine. |
| `normalized_score` | `numeric(5,2)` | Yes | `ATT-009` | `0` to `100`. |
| `accuracy_percent` | `numeric(5,2)` | No | `ATT-010` | Required by relevant assessment types. |
| `speed_metric` | `numeric(10,2)` | No | `ATT-011` | Typing/data-entry speed. |
| `auto_passed` | `boolean` | Yes | `ATT-012` | Automatic score result. |
| `feedback_summary` | `text` | No | `ATT-013` | Human-readable feedback. |
| `error_details` | `jsonb` | No | `ATT-014` | Field/item-level errors. |
| `is_immutable` | `boolean` | Yes | `ATT-015` | Must always be true. |
| `template_version_id` | `uuid` | No | Derived | FK to template version used, if applicable. |
| `dataset_item_ids` | `jsonb` | No | Derived | Historical dataset items used for attempt. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Same as insert time. |

Constraints:

- Unique `(volunteer_id, assessment_id, attempt_number)`.
- `attempt_number between 1 and 5`.
- `normalized_score between 0 and 100`.
- `duration_seconds >= 0`.
- `is_immutable = true`.
- No updates after insert except tightly controlled append-only correction metadata if a later approved policy adds it.

Indexes:

- Index on `(volunteer_id, assessment_id)`.
- Index on `submitted_at`.
- Index on `auto_passed`.
- Index on `normalized_score`.

Implementation note:

- In PostgreSQL, use a trigger or row-level security policy to prevent updates/deletes on `assessment_attempts`.
- In Firestore, enforce immutability in security rules and backend write paths.

### 11.4 `readiness_responses`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `attempt_id` | `uuid` | Yes | Derived | FK to `assessment_attempts.id`; unique. |
| `volunteer_id` | `uuid` | Yes | `RDY-001` | FK to `volunteers.id`. |
| `has_data_entry_experience` | `boolean` | Yes | `RDY-002` | Required. |
| `data_entry_experience_description` | `text` | No | `RDY-003` | Required when experience is true. |
| `excel_proficiency_rating` | `integer` | Yes | `RDY-004` | `1` to `5`. |
| `has_salesforce_experience` | `boolean` | Yes | `RDY-005` | Required. |
| `owns_laptop` | `boolean` | Yes | `RDY-006` | Required. |
| `available_days` | `jsonb` | Yes | `RDY-007` | Array of selected days/options. |
| `typing_confidence` | `text` | Yes | `RDY-008` | Template-defined option. |
| `readiness_score` | `numeric(5,2)` | Yes | `RDY-009` | Calculated score. |
| `readiness_recommendation` | `text` | No | `RDY-010` | Optional recommendation. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |

---

## 12. Template Tables

### 12.1 `assessment_templates`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `template_code` | `varchar(100)` | Yes | `TPL-001` | Stable lineage code. |
| `name` | `varchar(255)` | Yes | `TPL-002` | User-visible. |
| `description` | `text` | No | `TPL-003` | Optional. |
| `template_type` | `text` | Yes | `TPL-004` | Check allowed values. |
| `version` | `integer` | Yes | `TPL-005` | Starts at 1. |
| `lifecycle_status` | `text` | Yes | `TPL-006` | `draft`, `published`, `archived`. |
| `published_at` | `timestamptz` | No | `TPL-007` | Required when published. |
| `published_by_user_id` | `uuid` | No | `TPL-008` | FK to `users.id`. |
| `field_mappings` | `jsonb` | Yes | `TPL-009` | Internal, Salesforce, Excel, database mappings. |
| `validation_schema` | `jsonb` | Yes | `TPL-010` | Machine-readable validation. |
| `preview_payload` | `jsonb` | No | `TPL-011` | Admin preview. |
| `parent_template_id` | `uuid` | No | Derived | Previous version reference. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Draft updates only. |
| `archived_at` | `timestamptz` | No | `SYS-006` | Archival. |
| `archived_by_user_id` | `uuid` | No | `SYS-007` | FK to `users.id`. |

Constraints:

- Unique `(template_code, version)`.
- Published templates must be read-only.
- Editing a published template creates a new draft version.

### 12.2 `assessment_sections`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `template_id` | `uuid` | Yes | `TSC-001` | FK to `assessment_templates.id`. |
| `section_key` | `varchar(100)` | Yes | `TSC-002` | Unique within template. |
| `label` | `varchar(255)` | Yes | `TSC-003` | User-visible. |
| `display_order` | `integer` | Yes | `TSC-004` | Sort ascending. |
| `is_repeatable` | `boolean` | Yes | `TSC-005` | Default false. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Draft updates only. |

Constraints:

- Unique `(template_id, section_key)`.
- Unique `(template_id, display_order)` recommended.

### 12.3 `assessment_fields`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `section_id` | `uuid` | Yes | `TFL-001` | FK to `assessment_sections.id`. |
| `field_key` | `varchar(100)` | Yes | `TFL-002` | Stable within section. |
| `label` | `varchar(255)` | Yes | `TFL-003` | User-visible. |
| `input_type` | `text` | Yes | `TFL-004` | Check allowed input types. |
| `data_type` | `text` | Yes | `TFL-005` | Shared data types. |
| `required` | `boolean` | Yes | `TFL-006` | Default false. |
| `options` | `jsonb` | No | `TFL-007` | Required for select-like fields. |
| `validation_rules` | `jsonb` | No | `TFL-008` | Regex/min/max/dependencies. |
| `salesforce_mapping` | `varchar(255)` | No | `TFL-009` | Object and API field. |
| `excel_mapping` | `varchar(255)` | No | `TFL-010` | Column or coordinate. |
| `database_mapping` | `varchar(255)` | Yes | `TFL-011` | Internal target. |
| `display_order` | `integer` | Yes | `TFL-012` | Sort ascending. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Draft updates only. |

Constraints:

- Unique `(section_id, field_key)`.
- Unique `(section_id, display_order)` recommended.

---

## 13. Dataset Tables

### 13.1 `datasets`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `dataset_code` | `varchar(100)` | Yes | `DAT-001` | Unique stable code. |
| `name` | `varchar(255)` | Yes | `DAT-002` | User-visible. |
| `dataset_type` | `text` | Yes | `DAT-003` | Check allowed values. |
| `difficulty_level` | `text` | No | `DAT-004` | `easy`, `standard`, `advanced`. |
| `source_description` | `text` | No | `DAT-005` | Source notes. |
| `lifecycle_status` | `text` | Yes | `DAT-006` | `draft`, `published`, `archived`. |
| `source_provenance` | `jsonb` | No | `SYS-010` | Origin metadata. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Draft updates. |
| `archived_at` | `timestamptz` | No | `SYS-006` | Archival. |
| `archived_by_user_id` | `uuid` | No | `SYS-007` | FK to `users.id`. |

### 13.2 `dataset_items`

| Column | Type | Required | Field ID | Constraints / Notes |
|---|---|---:|---|---|
| `id` | `uuid` | Yes | `SYS-001` | PK. |
| `dataset_id` | `uuid` | Yes | `DIT-001` | FK to `datasets.id`. |
| `item_key` | `varchar(100)` | Yes | `DIT-002` | Unique within dataset. |
| `source_payload` | `jsonb` | Yes | `DIT-003` | Source card/image/row/record data. |
| `expected_payload` | `jsonb` | Yes | `DIT-004` | Correct normalized answers. |
| `asset_url` | `text` | No | `DIT-005` | Source card image or media. |
| `sort_order` | `integer` | No | `DIT-006` | Presentation order. |
| `created_at` | `timestamptz` | Yes | `SYS-002` | Default now. |
| `updated_at` | `timestamptz` | Yes | `SYS-003` | Draft updates. |

Constraints:

- Unique `(dataset_id, item_key)`.
- Dataset items used by attempts must remain readable.

---

## 14. CRM Simulation Tables

### 14.1 `organizations`

Stores CRM Simulation Organization / Salesforce Account-style records.

| Column | Type | Required | Field IDs / Mapping |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `assessment_attempt_id` | `uuid` | No | FK to `assessment_attempts.id` for submitted simulation data. |
| `organization_name` | `varchar(255)` | Yes | `ORG-001`, Salesforce `Account.Name` |
| `organization_type` | `text` | No | `ORG-002`, Salesforce `Account.Type` |
| `denomination` | `text` | No | `ORG-003`, Salesforce `Denomination__c` |
| `festival_campaign_id` | `uuid` | No | `ORG-004`, FK to `campaigns.id` |
| `participation_level` | `text` | No | `ORG-005` |
| `primary_contact_id` | `uuid` | No | `ORG-006`, FK to `contacts.id` |
| `account_contactor_id` | `uuid` | No | `ORG-007`, FK to `contacts.id` or `users.id` by implementation |
| `phone` | `varchar(40)` | No | `ORG-008` |
| `org_email` | `varchar(320)` | No | `ORG-009` |
| `website` | `text` | No | `ORG-010` |
| `church_size_inverts` | `integer` | No | `ORG-011` |
| `address_line_1` | `varchar(150)` | No | `ORG-012` |
| `address_line_2` | `varchar(150)` | No | `ORG-013` |
| `address_line_3` | `varchar(150)` | No | `ORG-014` |
| `address_line_4` | `varchar(150)` | No | `ORG-015` |
| `city` | `varchar(100)` | No | `ORG-016` |
| `country` | `varchar(100)` | No | `ORG-017` |
| `ghana_district` | `text` | No | `ORG-018` |
| `ghana_town` | `text` | No | `ORG-019` |
| `launch_prayer_card` | `text` | No | `ORG-020` |
| `fe_training` | `text` | No | `ORG-021` |
| `prayer_cards_taken` | `integer` | No | `ORG-022` |
| `fe_manuals_taken` | `integer` | No | `ORG-023` |
| `fest_flyers_taken` | `integer` | No | `ORG-024` |
| `fest_posters_taken` | `integer` | No | `ORG-025` |
| `fest_promos_taken` | `integer` | No | `ORG-026` |
| `account_notes` | `text` | No | `ORG-027` |
| `salesforce_mapping` | `jsonb` | No | Future integration metadata. |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

Constraints:

- Quantity fields must be non-negative.
- `organization_name` cannot be blank.
- Duplicate detection should compare name plus city/address when creating reusable simulated records.

### 14.2 `contacts`

| Column | Type | Required | Field IDs / Mapping |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `assessment_attempt_id` | `uuid` | No | FK to `assessment_attempts.id`. |
| `salutation` | `text` | No | `CON-001` |
| `first_name` | `varchar(40)` | No | `CON-002` |
| `middle_name` | `varchar(40)` | No | `CON-003` |
| `last_name` | `varchar(80)` | Yes | `CON-004` |
| `primary_affiliation_id` | `uuid` | No | `CON-005`, FK to `organizations.id` |
| `title` | `varchar(128)` | No | `CON-006` |
| `staff_position` | `text` | No | `CON-007` |
| `gender` | `text` | No | `CON-008` |
| `do_not_contact` | `boolean` | Yes | `CON-009`, default false |
| `whatsapp_1` | `varchar(40)` | No | `CON-010` |
| `whatsapp_2` | `varchar(40)` | No | `CON-011` |
| `mobile_phone` | `varchar(40)` | No | `CON-012` |
| `work_phone` | `varchar(40)` | No | `CON-013` |
| `other_phone` | `varchar(40)` | No | `CON-014` |
| `preferred_email` | `text` | No | `CON-015` |
| `personal_email` | `varchar(320)` | No | `CON-016` |
| `work_email` | `varchar(320)` | No | `CON-017` |
| `alternate_email` | `varchar(320)` | No | `CON-018` |
| `email_opt_out` | `boolean` | Yes | `CON-019`, default false |
| `do_not_call` | `boolean` | Yes | `CON-020`, default false |
| `zonal_meeting_1` | `boolean` | Yes | `CON-021`, default false |
| `zonal_meeting_2` | `boolean` | Yes | `CON-022`, default false |
| `zonal_meeting_3` | `boolean` | Yes | `CON-023`, default false |
| `launch_event` | `boolean` | Yes | `CON-024`, default false |
| `pastors_conference` | `boolean` | Yes | `CON-025`, default false |
| `friendship_evangelism` | `boolean` | Yes | `CON-026`, default false |
| `universities_colleges` | `boolean` | Yes | `CON-027`, default false |
| `counsellor_training` | `boolean` | Yes | `CON-028`, default false |
| `womens_orientation` | `boolean` | Yes | `CON-029`, default false |
| `contact_address_line_1` | `varchar(150)` | No | `CON-030` |
| `contact_address_line_2` | `varchar(150)` | No | `CON-031` |
| `contact_address_line_3` | `varchar(150)` | No | `CON-032` |
| `contact_address_line_4` | `varchar(150)` | No | `CON-033` |
| `mailing_city` | `varchar(100)` | No | `CON-034` |
| `mailing_country` | `varchar(100)` | No | `CON-035` |
| `zone_zam` | `text` | No | `CON-036` |
| `contact_notes` | `text` | No | `CON-037` |
| `salesforce_mapping` | `jsonb` | No | Future integration metadata. |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

Constraints:

- `last_name` cannot be blank.
- Email fields validated by backend.

### 14.3 `campaigns`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `campaign_name` | `varchar(255)` | Yes | `CAM-001` |
| `is_active` | `boolean` | Yes | `CAM-002` |
| `campaign_year` | `integer` | No | `CAM-003` |
| `salesforce_campaign_id` | `varchar(18)` | No | Future integration |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

Constraints:

- Unique `campaign_name` recommended.

### 14.4 `campaign_members`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `assessment_attempt_id` | `uuid` | No | FK to `assessment_attempts.id`. |
| `campaign_id` | `uuid` | Yes | `CAM-004` |
| `contact_id` | `uuid` | Yes | `CAM-005` |
| `lead_id` | `uuid` | No | `CAM-006` |
| `status` | `text` | Yes | `CAM-007`, default `Sent` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

Constraints:

- Unique `(campaign_id, contact_id)` for reusable CRM records, or unique within attempt for simulated attempt submissions.

---

## 15. Mission Detail Tables

### 15.1 `typing_results`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `attempt_id` | `uuid` | Yes | FK to `assessment_attempts.id`, unique |
| `prompt_text` | `text` | Yes | `TYP-001` |
| `typed_text` | `text` | Yes | `TYP-002` |
| `word_count` | `integer` | Yes | `TYP-003` |
| `words_per_minute` | `numeric(8,2)` | Yes | `TYP-004` |
| `character_accuracy_percent` | `numeric(5,2)` | Yes | `TYP-005` |
| `typing_errors` | `jsonb` | No | `TYP-006` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |

### 15.2 `spreadsheet_results`

Store one row per assessed cell or row-level result, depending implementation.

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `attempt_id` | `uuid` | Yes | FK to `assessment_attempts.id` |
| `spreadsheet_template_id` | `uuid` | Yes | `XLS-001` |
| `row_key` | `varchar(100)` | Yes | `XLS-002` |
| `column_key` | `varchar(100)` | Yes | `XLS-003` |
| `expected_cell_value` | `text` | Yes | `XLS-004` |
| `submitted_cell_value` | `text` | Yes | `XLS-005` |
| `cell_is_correct` | `boolean` | Yes | `XLS-006` |
| `row_accuracy_percent` | `numeric(5,2)` | Yes | `XLS-007` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |

### 15.3 `data_quality_results`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `attempt_id` | `uuid` | Yes | FK to `assessment_attempts.id` |
| `challenge_item_id` | `uuid` | Yes | `DQC-001`, FK to `dataset_items.id` |
| `presented_value` | `text` | Yes | `DQC-002` |
| `expected_correction` | `text` | Yes | `DQC-003` |
| `submitted_correction` | `text` | Yes | `DQC-004` |
| `error_type` | `text` | Yes | `DQC-005` |
| `correction_is_correct` | `boolean` | Yes | `DQC-006` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |

---

## 16. Review, Training, and Certification Tables

### 16.1 `admin_reviews`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `volunteer_id` | `uuid` | Yes | `REV-001` |
| `review_status` | `text` | Yes | `REV-002` |
| `reviewed_by_user_id` | `uuid` | No | `REV-003` |
| `reviewed_at` | `timestamptz` | No | `REV-004` |
| `admin_notes` | `text` | No | `REV-005` |
| `qualification_decision` | `text` | Yes | `REV-006` |
| `qualification_reason` | `text` | No | `REV-007` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

Constraints:

- Final approval requires `reviewed_by_user_id` referencing a user with role `admin`.
- Rejection requires `qualification_reason`.

### 16.2 `training_modules`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `module_code` | `varchar(100)` | Yes | `TRN-001` |
| `title` | `varchar(255)` | Yes | `TRN-002` |
| `description` | `text` | No | `TRN-003` |
| `content_url` | `text` | No | `TRN-004` |
| `display_order` | `integer` | Yes | `TRN-005` |
| `lifecycle_status` | `text` | Yes | `SYS-009` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

### 16.3 `training_progress`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `volunteer_id` | `uuid` | Yes | `TRN-006` |
| `module_id` | `uuid` | Yes | `TRN-007` |
| `progress_status` | `text` | Yes | `TRN-008` |
| `started_at` | `timestamptz` | No | `TRN-009` |
| `completed_at` | `timestamptz` | No | `TRN-010` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

Constraints:

- Unique `(volunteer_id, module_id)`.
- Training progress cannot move from locked to active unless Volunteer is qualified.

### 16.4 `live_training_sessions`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `session_name` | `varchar(255)` | Yes | `TRN-011` |
| `scheduled_at` | `timestamptz` | Yes | `TRN-012` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

### 16.5 `live_training_attendance`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `live_training_session_id` | `uuid` | Yes | FK to `live_training_sessions.id` |
| `volunteer_id` | `uuid` | Yes | FK to `volunteers.id` |
| `attended` | `boolean` | Yes | `TRN-013` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

### 16.6 `certificates`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `volunteer_id` | `uuid` | Yes | `CRT-001` |
| `certificate_number` | `varchar(100)` | Yes | `CRT-002` |
| `issued_at` | `timestamptz` | Yes | `CRT-003` |
| `issued_by_user_id` | `uuid` | Yes | `CRT-004` |
| `certificate_status` | `text` | Yes | `CRT-005` |
| `download_url` | `text` | No | `CRT-006` |
| `revoked_at` | `timestamptz` | No | `CRT-007` |
| `revocation_reason` | `text` | No | `CRT-008` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

Constraints:

- Unique `certificate_number`.
- Only Admin users may issue.
- Issue only after qualification and training completion.
- Revocation requires `revoked_at` and `revocation_reason`.

---

## 17. Gamification, Notifications, Analytics, and Audit

### 17.1 Gamification Tables

`gamification_profiles`:

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `volunteer_id` | `uuid` | Yes | `GAM-001`, unique |
| `xp_total` | `integer` | Yes | `GAM-002`, non-negative |
| `rank` | `text` | No | `GAM-003` |
| `badges_earned_count` | `integer` | Yes | `GAM-004` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |
| `updated_at` | `timestamptz` | Yes | `SYS-003` |

`badges` and `badge_awards` store `BAD-001` through `BAD-007`.

Constraints:

- Unique `badges.badge_code`.
- Unique `(volunteer_id, badge_id)` unless repeatable badges are explicitly approved.

### 17.2 `notifications`

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `recipient_user_id` | `uuid` | Yes | `NOT-001` |
| `notification_type` | `text` | Yes | `NOT-002` |
| `title` | `varchar(255)` | Yes | `NOT-003` |
| `message` | `text` | Yes | `NOT-004` |
| `read_at` | `timestamptz` | No | `NOT-005` |
| `action_url` | `text` | No | `NOT-006` |
| `created_at` | `timestamptz` | Yes | `SYS-002` |

Indexes:

- Index on `(recipient_user_id, read_at)`.
- Index on `created_at`.

### 17.3 `analytics_snapshots`

This table is optional. Metrics may also be computed live.

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `metric_key` | `varchar(100)` | Yes | `ANA-001` |
| `metric_label` | `varchar(255)` | Yes | `ANA-002` |
| `metric_value` | `numeric(12,2)` | Yes | `ANA-003` |
| `metric_period_start` | `timestamptz` | No | `ANA-004` |
| `metric_period_end` | `timestamptz` | No | `ANA-005` |
| `dimensions` | `jsonb` | No | `ANA-006` |
| `computed_at` | `timestamptz` | Yes | `ANA-007` |

### 17.4 `audit_logs`

Audit logs are append-only.

| Column | Type | Required | Field ID |
|---|---|---:|---|
| `id` | `uuid` | Yes | `SYS-001` |
| `actor_user_id` | `uuid` | No | `AUD-001` |
| `action` | `varchar(150)` | Yes | `AUD-002` |
| `entity_type` | `varchar(100)` | Yes | `AUD-003` |
| `entity_id` | `uuid` | No | `AUD-004` |
| `before_state` | `jsonb` | No | `AUD-005` |
| `after_state` | `jsonb` | No | `AUD-006` |
| `metadata` | `jsonb` | No | `AUD-007` |
| `occurred_at` | `timestamptz` | Yes | `AUD-008` |

Indexes:

- Index on `actor_user_id`.
- Index on `(entity_type, entity_id)`.
- Index on `action`.
- Index on `occurred_at`.

---

## 18. Constraints and Transaction Rules

| Rule ID | Rule |
|---|---|
| DBR-001 | Assessment Attempt insert must occur in a transaction with scoring result creation. |
| DBR-002 | Assessment Attempt rows must not be updated or deleted through normal application paths. |
| DBR-003 | Attempt count must be checked transactionally before creating a new session. |
| DBR-004 | Admin approval must update Volunteer qualification and create audit log in one trusted operation. |
| DBR-005 | Training unlock must occur only after Admin qualification approval. |
| DBR-006 | Certificate issue must verify qualification and training completion before insert/update. |
| DBR-007 | Template publish must lock the published version from mutation. |
| DBR-008 | Editing a published template must create a new draft version. |
| DBR-009 | Dataset items referenced by attempts must remain readable. |
| DBR-010 | Audit logs must be append-only. |
| DBR-011 | Admin Assistant role must be blocked from final approval and certificate operations. |

---

## 19. Index Strategy

Minimum recommended indexes:

| Table | Index |
|---|---|
| `users` | `email`, `role`, `is_active` |
| `volunteers` | `user_id`, `qualification_status`, `training_status`, `certification_status` |
| `assessments` | `assessment_code`, `sequence_order`, `assessment_type`, `lifecycle_status` |
| `assessment_sessions` | `(volunteer_id, assessment_id)`, `session_status`, `expires_at` |
| `assessment_attempts` | `(volunteer_id, assessment_id)`, `(volunteer_id, assessment_id, attempt_number)`, `submitted_at`, `auto_passed` |
| `admin_reviews` | `volunteer_id`, `review_status`, `reviewed_at` |
| `assessment_templates` | `(template_code, version)`, `template_type`, `lifecycle_status` |
| `datasets` | `dataset_code`, `dataset_type`, `lifecycle_status` |
| `dataset_items` | `(dataset_id, item_key)` |
| `organizations` | `organization_name`, `city`, `assessment_attempt_id` |
| `contacts` | `last_name`, `primary_affiliation_id`, `assessment_attempt_id` |
| `campaign_members` | `(campaign_id, contact_id)`, `assessment_attempt_id` |
| `training_progress` | `(volunteer_id, module_id)`, `progress_status` |
| `certificates` | `volunteer_id`, `certificate_number`, `certificate_status` |
| `notifications` | `(recipient_user_id, read_at)`, `created_at` |
| `audit_logs` | `(entity_type, entity_id)`, `actor_user_id`, `action`, `occurred_at` |

---

## 20. Seed Data Requirements

Initial seed data must include:

| Seed Area | Required Records |
|---|---|
| Roles | `volunteer`, `admin`, `admin_assistant` if roles are stored as records. |
| Assessments | Five mission records in approved order. |
| Campaign | `2026 GHANA` as an active campaign if CRM simulation uses the source example. |
| Templates | Initial published templates for readiness, typing, CRM, spreadsheet, and data quality challenge. |
| Datasets | At least one draft or published dataset per assessment type for development/testing. |
| Badges | Initial badge definitions if gamification is enabled. |
| Training Modules | Initial placeholder training modules or draft records. |

Assessment seed order:

1. `mission_1_readiness`
2. `mission_2_typing`
3. `mission_3_crm_simulation`
4. `mission_4_spreadsheet_simulation`
5. `mission_5_data_quality_challenge`

---

## 21. Firestore Collection Mapping

If using Firestore, map relational tables to collections as follows:

| Relational Table | Firestore Collection |
|---|---|
| `users` | `users` |
| `volunteers` | `volunteers` |
| `assessments` | `assessments` |
| `assessment_sessions` | `assessmentSessions` |
| `assessment_attempts` | `assessmentAttempts` |
| `assessment_templates` | `assessmentTemplates` |
| `assessment_sections` | Subcollection `assessmentTemplates/{templateId}/sections` or top-level `assessmentSections` |
| `assessment_fields` | Subcollection under sections or top-level `assessmentFields` |
| `datasets` | `datasets` |
| `dataset_items` | Subcollection `datasets/{datasetId}/items` or top-level `datasetItems` |
| `organizations` | `organizations` |
| `contacts` | `contacts` |
| `campaigns` | `campaigns` |
| `campaign_members` | `campaignMembers` |
| `admin_reviews` | `adminReviews` |
| `training_modules` | `trainingModules` |
| `training_progress` | `trainingProgress` |
| `certificates` | `certificates` |
| `notifications` | `notifications` |
| `audit_logs` | `auditLogs` |

Firestore-specific mandatory guidance:

- Use Cloud Functions or trusted backend code for attempt submission transactions.
- Use security rules to block updates to submitted attempts and audit logs.
- Store historical template version IDs and dataset item IDs on attempts.
- Use composite indexes for Volunteer dashboard, Admin queues, and audit queries.
- Do not rely on client-only validation for role-sensitive operations.

---

## 22. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | Maximum attempts per assessment is `5`. |
| BR-002 | Assessment Attempts are immutable after submission. |
| BR-003 | Assessment Sessions are mutable draft/live records until submitted, expired, paused, or abandoned. |
| BR-004 | Qualification requires automatic pass plus Admin approval. |
| BR-005 | Training unlocks only after qualification. |
| BR-006 | Certificates are issued only after training completion. |
| BR-007 | Admin Assistants cannot approve final qualification or issue/revoke certificates. |
| BR-008 | Published templates cannot be edited in place. |
| BR-009 | Dataset items used by attempts must remain available for audit and scoring review. |
| BR-010 | Audit logs are append-only. |
| BR-011 | CRM simulation must preserve Organization, Contact, Campaign, and Campaign Member relationships. |
| BR-012 | Salesforce mappings must be stored for future integration but live Salesforce sync is not required for initial release. |

---

## 23. Functional Requirements

| Requirement ID | Requirement |
|---|---|
| FR-001 | The database must persist all entities defined in the Domain Model. |
| FR-002 | The database must map fields from the Data Dictionary to physical columns or JSON payloads. |
| FR-003 | The database must support the five required assessments in sequence. |
| FR-004 | The database must support active Assessment Sessions and immutable Assessment Attempts. |
| FR-005 | The database must enforce or support enforcement of the five-attempt limit. |
| FR-006 | The database must support template versioning and published-template immutability. |
| FR-007 | The database must support dataset preservation for historical attempts. |
| FR-008 | The database must support CRM simulation records and Salesforce mappings. |
| FR-009 | The database must support Admin review and qualification decisions. |
| FR-010 | The database must support training progress and certificate issue/revocation. |
| FR-011 | The database must support gamification, notifications, analytics, and audit logs. |
| FR-012 | The database must support role-based authorization checks through stored roles and trusted backend logic. |

---

## 24. Non-Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NFR-001 | Database writes for assessment submission must be transactional or transaction-equivalent. |
| NFR-002 | Immutable records must be protected from update and delete operations. |
| NFR-003 | Data model must support auditability and reproducible scoring. |
| NFR-004 | Indexes must support Volunteer dashboards, Admin queues, attempt history, and audit log queries. |
| NFR-005 | Sensitive data must be protected by role-based access controls. |
| NFR-006 | Schema must support future Salesforce integration without redesigning core workflow. |
| NFR-007 | JSON payloads must be validated by backend schemas before persistence. |
| NFR-008 | Migrations must be version-controlled. |
| NFR-009 | Seed data must be repeatable across development and test environments. |
| NFR-010 | Database design must be understandable to AI coding tools and traceable to Field IDs. |

---

## 25. Edge Cases

| Edge Case ID | Scenario | Required Database Handling |
|---|---|---|
| EC-001 | Volunteer starts an assessment with five prior attempts. | Block session creation transactionally. |
| EC-002 | Volunteer double-clicks submit. | Unique `session_id` on attempts prevents duplicate attempt creation. |
| EC-003 | Scoring fails after submission begins. | Roll back attempt transaction or store failed scoring state only if approved. |
| EC-004 | Admin tries to edit attempt answers. | Block update on `assessment_attempts.answer_payload`. |
| EC-005 | Published template is edited. | Create new draft version; preserve original. |
| EC-006 | Dataset is archived after being used. | Keep dataset and items readable by historical attempts. |
| EC-007 | Admin Assistant attempts approval. | Backend rejects and writes audit log. |
| EC-008 | Certificate issue attempted before training completion. | Backend rejects and writes audit log. |
| EC-009 | Volunteer email changes in auth provider. | Keep `users.email` and `volunteers.email_address` synchronized through approved profile update flow. |
| EC-010 | Source card asset is removed from storage. | Preserve `source_payload`; flag missing asset without breaking historical review. |
| EC-011 | Analytics snapshot is stale. | Show `computed_at` and allow recomputation. |
| EC-012 | Firestore client tries to update audit log. | Security rules reject update/delete. |
| EC-013 | Role changes while session is active. | Recheck role on protected backend operation. |
| EC-014 | Campaign is archived/inactive after attempt. | Historical Campaign Member record remains readable. |
| EC-015 | Certificate is revoked. | Preserve original issue record and store revocation metadata. |

---

## 26. Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AC-001 | `07_Database_Design.md` exists in the repository root. |
| AC-002 | The document includes metadata, document ID, version, dependencies, business rules, functional requirements, non-functional requirements, edge cases, acceptance criteria, and AI implementation guidance. |
| AC-003 | The document defines a canonical table inventory for DEAP. |
| AC-004 | The document maps Data Dictionary field IDs to physical table columns or JSON payloads. |
| AC-005 | The document defines Assessment Session and immutable Assessment Attempt persistence. |
| AC-006 | The document defines template versioning persistence. |
| AC-007 | The document defines dataset preservation persistence. |
| AC-008 | The document defines CRM simulation tables for Organization, Contact, Campaign, and Campaign Member. |
| AC-009 | The document defines Admin review, training, certification, gamification, notification, analytics, and audit persistence. |
| AC-010 | The document includes relational and Firebase/Firestore implementation guidance. |
| AC-011 | The document clearly distinguishes mandatory requirements from AI creative freedom. |
| AC-012 | The document is copyable Markdown and implementation-ready for AI coding platforms. |

---

## 27. AI Implementation Guidance

### 27.1 General Guidance

AI coding tools must treat this document as the persistence contract for DEAP. When implementing:

- Generate migrations from this schema.
- Keep Field ID traceability in comments, migration names, or schema docs where practical.
- Use database constraints for rules that can be enforced at the database layer.
- Use trusted backend code for cross-table role and workflow rules.
- Never rely on UI-only enforcement for permissions, attempts, qualification, training, or certification.

### 27.2 Recommended Build Order

1. Create global enum/check constraints.
2. Create `users` and `volunteers`.
3. Create `assessments`, `assessment_sessions`, and `assessment_attempts`.
4. Create template tables.
5. Create dataset tables.
6. Create CRM simulation tables.
7. Create mission detail result tables.
8. Create review, training, and certification tables.
9. Create gamification, notification, analytics, and audit tables.
10. Add indexes.
11. Add immutability protections.
12. Add seed data.
13. Add tests.

### 27.3 Testing Guidance

Generated implementations should include tests for:

- User email uniqueness.
- Volunteer status defaults.
- Assessment sequence uniqueness.
- Attempt limit enforcement.
- Duplicate submission prevention.
- Assessment Attempt immutability.
- Template publish and new-version behavior.
- Dataset historical readability after archive.
- Admin-only approval.
- Admin-only certificate issue/revoke.
- Training unlock only after qualification.
- Certificate issue only after training completion.
- Audit log append-only behavior.
- CRM Organization required field validation.
- Contact Last Name required validation.
- Campaign Member required references.
- Firestore security rules if using Firebase.

### 27.4 AI Must Not

AI tools must not:

- Store submitted attempts only as mutable session drafts.
- Delete or overwrite submitted attempts.
- Store template edits by mutating published versions.
- Delete dataset items used by attempts.
- Allow client-only enforcement of Admin permissions.
- Issue certificates without checking training completion.
- Remove Salesforce mapping fields because initial release does not sync Salesforce.
- Collapse all assessment data into one unstructured blob without indexed workflow tables.

### 27.5 AI May

AI tools may:

- Add extra indexes based on query plans.
- Add materialized views for analytics.
- Add storage tables for file assets.
- Add row-level security policies.
- Add migration helper scripts.
- Add ORM models.
- Add generated TypeScript types from schema.
- Add database comments for Field ID traceability.

---

## 28. Change Control

Any database change that alters workflow order, role permissions, attempt limits, assessment immutability, template versioning, dataset preservation, training unlock, certification behavior, or Data Dictionary field meaning must be approved and reflected in this document before implementation.

| Version | Date | Change Summary | Author |
|---|---|---|---|
| 1.0 | 2026-07-09 | Initial implementation-ready Database Design created from approved DEAP source documents, Data Dictionary, Functional Specification, UX/UI Specification, and Design System. | Codex |

