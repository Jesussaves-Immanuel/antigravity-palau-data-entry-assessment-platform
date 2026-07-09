# DEAP - Data Dictionary

**Document ID:** DDD-001  
**Version:** 1.0  
**Status:** Draft for Implementation  
**Project:** Palau Data Entry Assessment Platform (DEAP)  
**Repository:** DEAP Repository v1.0  
**Created:** 2026-07-09  
**Owner:** Palau DEAP Product Team  
**Primary Audience:** AI coding platforms, software engineers, database designers, API designers, QA engineers, administrators

---

## 1. Purpose

This document is the canonical catalogue of every field used by DEAP across volunteer onboarding, assessments, Salesforce workflow simulations, spreadsheet simulations, data quality challenges, templates, datasets, scoring, gamification, training, certification, analytics, notifications, and audit records.

Future documents must reference this Data Dictionary instead of redefining field names, meanings, data types, validation rules, or mappings.

---

## 2. Dependencies

| Dependency | Document / Source | Usage |
|---|---|---|
| DEP-001 | `00_Project_Charter_v1.0.md` | Defines approved workflow, roles, qualification rules, gamification, and AI boundaries. |
| DEP-002 | `01_Requirements_Consolidation.md` | Defines consolidated requirements, assessment sequence, template requirements, and readiness fields. |
| DEP-003 | `02_Domain_Model.md` | Defines approved entities and relationships. |
| DEP-004 | `DEAP_Project_Handover_Pack.md` | Defines repository direction, product constitution, and the purpose of this document. |
| DEP-005 | `Full Salesforce Study phase 1-7_Google_ai_studio_code.md` | Defines Salesforce workflow fields, NPSP mappings, validations, screens, and data relationships. |
| DEP-006 | `church participation form-ghana-final - fed to Ai.docx` | Defines real-world church participation card fields used for simulation source data. |
| DEP-007 | `Google forms link.txt` | External Google Form dependency for Volunteer Readiness. Consolidated field extract is recorded in `01_Requirements_Consolidation.md`. |
| DEP-008 | `PLANS FOR THE PALAU WEB APP.txt` | Captures original concept for timed assessments, dummy cards, spreadsheet simulation, analytics, registration, and responsive access. |

---

## 3. Scope

### 3.1 In Scope

- Volunteer identity and profile fields.
- Volunteer readiness questionnaire fields.
- Authentication-adjacent user metadata needed by DEAP.
- Assessment definitions, sessions, attempts, scoring, timing, autosave, and feedback fields.
- Template engine fields for sections, fields, mappings, validation, versioning, publishing, and archival.
- Dataset and dataset item fields.
- Salesforce CRM simulation fields for Organization, Contact, Campaign, and Campaign Member workflows.
- Church Participation Card source fields.
- Spreadsheet simulation fields.
- Data Quality Challenge fields.
- Gamification, badge, XP, rank, and milestone fields.
- Training module, lesson, progress, live session, and completion fields.
- Certification fields.
- Admin review and approval fields.
- Analytics fields and derived metric definitions.
- Notification and audit log fields.
- Cross-cutting timestamps, ownership, soft deletion, status, and provenance fields.

### 3.2 Out of Scope

- Final database schema implementation details. Those belong in `07_Database_Design.md`.
- Final API request/response payloads. Those belong in `08_API_Specification.md`.
- UX layout and visual styling. Those belong in `05_UX_UI_Specification.md` and `06_Design_System.md`.
- Production Salesforce synchronization. Initial release simulates Salesforce workflow and stores mappings only.

---

## 4. Mandatory Requirements vs AI Creative Freedom

### 4.1 Mandatory Requirements

AI coding tools must preserve:

- Field IDs in this document.
- Canonical entity names from `02_Domain_Model.md`.
- Canonical internal field names unless a later approved migration document changes them.
- Assessment order:
  1. Volunteer Readiness
  2. Typing Assessment
  3. CRM Data Entry Simulation
  4. Spreadsheet Simulation
  5. Data Quality Challenge
- Maximum assessment attempts of `5`.
- Qualification rule: automatic pass plus admin approval.
- Training unlock rule: training unlocks only after qualification.
- Certificate rule: certificates are issued only after training completion.
- Assessment history immutability.
- Template versioning.
- Admin Assistant restrictions.
- Salesforce mappings recorded in this document.
- Audit logging for critical actions.

### 4.2 AI Creative Freedom

AI coding tools may choose:

- Database engine and ORM implementation.
- Physical table names if logically traceable to the canonical entity names.
- Indexing strategy.
- Cache strategy.
- UI component implementation.
- Responsive layout.
- Accessibility enhancements.
- Animations and gamification presentation.
- Dashboard visualization style.
- Internal code organization.
- Performance optimizations.

Any creative choice must not change the business meaning, validation, workflow order, or qualification logic defined here.

---

## 5. Field Definition Standard

Each field in DEAP must be implemented with the following interpretation:

| Attribute | Meaning |
|---|---|
| Field ID | Stable identifier used by documentation, tests, and AI prompts. |
| Entity | Canonical domain entity that owns the field. |
| Canonical Field | Recommended internal database/API field name in `snake_case`. |
| Label | Human-readable field label. |
| Data Type | Logical type independent of storage engine. |
| Required | Whether DEAP must require the field in the relevant workflow. |
| Validation / Rule | Format, range, enum, relationship, or business rule. |
| Source | Source document or observed workflow. |
| External Mapping | Salesforce, Excel, Google Form, or card mapping where applicable. |
| Requirement Level | `Mandatory` or `AI Freedom`. |

---

## 6. Shared Data Types

| Data Type | Definition | Implementation Notes |
|---|---|---|
| `uuid` | Internal unique identifier. | Prefer generated UUID, ULID, Firestore ID, or database-native ID. Must be stable and unique. |
| `string` | Short text. | Trim leading/trailing whitespace unless whitespace is meaningful. |
| `text` | Long-form text. | Preserve line breaks where entered by users. |
| `email` | Email address string. | Validate using standard email format. |
| `phone` | Telephone or WhatsApp number. | Allow `+`, spaces, digits, and common separators. Do not require country-specific formatting. |
| `url` | Web URL. | Validate `http://` or `https://` when provided. |
| `integer` | Whole number. | Reject decimals unless explicitly allowed. |
| `decimal` | Decimal number. | Use only for calculated metrics that require fractions. |
| `boolean` | True/false value. | Default false unless specified. |
| `enum` | Restricted option list. | Store canonical option value, not display-only text. |
| `date` | Calendar date. | Store ISO `YYYY-MM-DD`. |
| `datetime` | Timestamp. | Store timezone-aware ISO timestamp. |
| `json` | Structured object. | Validate against template, scoring, or metadata schema. |
| `array` | Ordered or unordered list. | Define item type in validation. |
| `reference` | Foreign key or document reference. | Must resolve to an existing entity unless optional. |

---

## 7. Global System Fields

All persistent entities should include these fields unless the database technology supplies an equivalent.

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| SYS-001 | All Persistent Entities | `id` | ID | `uuid` | Yes | Unique and immutable after creation. | Domain Model | N/A | Mandatory |
| SYS-002 | All Persistent Entities | `created_at` | Created At | `datetime` | Yes | Set once on creation. | Enterprise standard | N/A | Mandatory |
| SYS-003 | All Persistent Entities | `updated_at` | Updated At | `datetime` | Yes | Updated on each mutation except immutable attempts. | Enterprise standard | N/A | Mandatory |
| SYS-004 | All Persistent Entities | `created_by_user_id` | Created By | `reference` | Conditional | Required for user-created records. | Audit requirement | N/A | Mandatory |
| SYS-005 | All Persistent Entities | `updated_by_user_id` | Updated By | `reference` | Conditional | Required for user-modified records. | Audit requirement | N/A | Mandatory |
| SYS-006 | Soft-Deletable Entities | `archived_at` | Archived At | `datetime` | No | Prefer archival over deletion for templates, datasets, assessments, and training content. | Requirements | N/A | Mandatory |
| SYS-007 | Soft-Deletable Entities | `archived_by_user_id` | Archived By | `reference` | No | Required when `archived_at` exists. | Requirements | N/A | Mandatory |
| SYS-008 | Versioned Entities | `version` | Version | `integer` | Yes | Starts at `1`; increments on new published version. | Template rule | N/A | Mandatory |
| SYS-009 | User-Visible Entities | `status` | Status | `enum` | Yes | Must use entity-specific status options. | Requirements | N/A | Mandatory |
| SYS-010 | Imported / Simulated Data | `source_provenance` | Source Provenance | `json` | No | Stores source file, template, dataset, or simulated card origin. | AI-native documentation standard | N/A | Mandatory |

---

## 8. User and Role Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| USR-001 | User | `email` | Email Address | `email` | Yes | Unique among users; used for login. | Charter | Google Form: Email Address | Mandatory |
| USR-002 | User | `display_name` | Display Name | `string` | Yes | Derived from profile or entered by admin. | Charter | N/A | Mandatory |
| USR-003 | User | `role` | Role | `enum` | Yes | One of `volunteer`, `admin`, `admin_assistant`. | Charter | N/A | Mandatory |
| USR-004 | User | `is_active` | Active | `boolean` | Yes | Disabled users cannot access protected workflows. | Enterprise standard | N/A | Mandatory |
| USR-005 | User | `last_login_at` | Last Login At | `datetime` | No | Updated on successful login. | Analytics need | N/A | AI Freedom |
| USR-006 | User | `auth_provider` | Auth Provider | `enum` | No | Example values: `email_password`, `google`, `magic_link`. | Implementation standard | N/A | AI Freedom |

---

## 9. Volunteer Profile Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| VOL-001 | Volunteer | `user_id` | User ID | `reference` | Yes | References User. | Domain Model | N/A | Mandatory |
| VOL-002 | Volunteer | `full_name` | Full Name | `string` | Yes | Required for registration and readiness. | Requirements | Google Form: Full Name | Mandatory |
| VOL-003 | Volunteer | `phone_number` | Phone Number | `phone` | Yes | Must contain a reachable phone or WhatsApp number. | Requirements | Google Form: Phone Number | Mandatory |
| VOL-004 | Volunteer | `email_address` | Email Address | `email` | Yes | Must match User email unless admin-approved exception exists. | Requirements | Google Form: Email Address | Mandatory |
| VOL-005 | Volunteer | `age` | Age | `integer` | Conditional | Required if readiness form asks it; must be positive. | Requirements | Google Form: Age | Mandatory |
| VOL-006 | Volunteer | `home_address` | Home Address | `text` | No | Free-form address. | Requirements | Google Form: Home Address | Mandatory |
| VOL-007 | Volunteer | `registration_status` | Registration Status | `enum` | Yes | `draft`, `registered`, `inactive`, `blocked`. | Charter | N/A | Mandatory |
| VOL-008 | Volunteer | `qualification_status` | Qualification Status | `enum` | Yes | `not_started`, `in_progress`, `auto_passed`, `qualified`, `not_qualified`, `admin_rejected`. | Charter | N/A | Mandatory |
| VOL-009 | Volunteer | `training_status` | Training Status | `enum` | Yes | `locked`, `unlocked`, `in_progress`, `completed`. | Charter | N/A | Mandatory |
| VOL-010 | Volunteer | `certification_status` | Certification Status | `enum` | Yes | `not_eligible`, `eligible`, `issued`, `revoked`. | Charter | N/A | Mandatory |
| VOL-011 | Volunteer | `ready_for_salesforce` | Ready for Live Salesforce | `boolean` | Yes | True only after certification. | Charter | N/A | Mandatory |

---

## 10. Volunteer Readiness Fields

These fields define Mission 1.

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| RDY-001 | Readiness Response | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Requirements | N/A | Mandatory |
| RDY-002 | Readiness Response | `has_data_entry_experience` | Data Entry Experience | `boolean` | Yes | Yes/no response. | Requirements | Google Form: Data Entry Experience | Mandatory |
| RDY-003 | Readiness Response | `data_entry_experience_description` | Experience Description | `text` | Conditional | Required when `has_data_entry_experience` is true. | Requirements | Google Form: Experience Description | Mandatory |
| RDY-004 | Readiness Response | `excel_proficiency_rating` | Excel Proficiency | `integer` | Yes | Integer from `1` to `5`. | Requirements | Google Form: Excel Proficiency | Mandatory |
| RDY-005 | Readiness Response | `has_salesforce_experience` | Salesforce Experience | `boolean` | Yes | Yes/no response. | Requirements | Google Form: Salesforce Experience | Mandatory |
| RDY-006 | Readiness Response | `owns_laptop` | Own Laptop | `boolean` | Yes | Yes/no response. | Requirements | Google Form: Own Laptop | Mandatory |
| RDY-007 | Readiness Response | `available_days` | Available Days | `array` | Yes | Array of selected days or availability labels. | Requirements | Google Form: Available Days | Mandatory |
| RDY-008 | Readiness Response | `typing_confidence` | Typing Confidence | `enum` | Yes | Preserve Google Form choices when imported; otherwise use configured template options. | Requirements | Google Form: Typing Confidence | Mandatory |
| RDY-009 | Readiness Response | `readiness_score` | Readiness Score | `decimal` | Yes | Calculated by scoring rules for Mission 1. | Assessment framework | N/A | Mandatory |
| RDY-010 | Readiness Response | `readiness_recommendation` | Readiness Recommendation | `enum` | Yes | `continue`, `needs_review`, `not_recommended`. | Assessment framework | N/A | AI Freedom |

---

## 11. Assessment Definition Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| ASM-001 | Assessment | `assessment_code` | Assessment Code | `string` | Yes | Stable unique code such as `mission_1_readiness`. | Requirements | N/A | Mandatory |
| ASM-002 | Assessment | `name` | Name | `string` | Yes | User-visible name. | Domain Model | N/A | Mandatory |
| ASM-003 | Assessment | `assessment_type` | Assessment Type | `enum` | Yes | `volunteer_readiness`, `typing`, `crm_simulation`, `spreadsheet_simulation`, `data_quality_challenge`, `future_plugin`. | Domain Model | N/A | Mandatory |
| ASM-004 | Assessment | `sequence_order` | Sequence Order | `integer` | Yes | Must preserve approved mission order. | Charter | N/A | Mandatory |
| ASM-005 | Assessment | `instructions` | Instructions | `text` | Yes | Presented before assessment start. | Requirements | N/A | Mandatory |
| ASM-006 | Assessment | `time_limit_seconds` | Time Limit Seconds | `integer` | Conditional | Required for timed assessments. | Requirements | N/A | Mandatory |
| ASM-007 | Assessment | `attempt_limit` | Attempt Limit | `integer` | Yes | Must be `5` unless a later approved policy changes it. | Charter | N/A | Mandatory |
| ASM-008 | Assessment | `passing_score` | Passing Score | `decimal` | Yes | Defined by assessment configuration. | Requirements | N/A | Mandatory |
| ASM-009 | Assessment | `template_id` | Template ID | `reference` | No | References Assessment Template when applicable. | Domain Model | N/A | Mandatory |
| ASM-010 | Assessment | `dataset_id` | Dataset ID | `reference` | No | References Dataset when applicable. | Domain Model | N/A | Mandatory |
| ASM-011 | Assessment | `validation_rules` | Validation Rules | `json` | Yes | Machine-readable validation schema. | Requirements | N/A | Mandatory |
| ASM-012 | Assessment | `scoring_rules` | Scoring Rules | `json` | Yes | Machine-readable scoring schema. | Requirements | N/A | Mandatory |
| ASM-013 | Assessment | `feedback_rules` | Feedback Rules | `json` | No | Defines generated feedback. | Requirements | N/A | AI Freedom |
| ASM-014 | Assessment | `gamification_rewards` | Gamification Rewards | `json` | No | XP, badges, milestone mappings. | Requirements | N/A | AI Freedom |

---

## 12. Assessment Session Fields

An Assessment Session tracks live activity while a volunteer is working.

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| SES-001 | Assessment Session | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Domain Model | N/A | Mandatory |
| SES-002 | Assessment Session | `assessment_id` | Assessment ID | `reference` | Yes | References Assessment. | Domain Model | N/A | Mandatory |
| SES-003 | Assessment Session | `attempt_number` | Attempt Number | `integer` | Yes | `1` through `5`; cannot exceed attempt limit. | Charter | N/A | Mandatory |
| SES-004 | Assessment Session | `started_at` | Started At | `datetime` | Yes | Set when session begins. | Handover Pack | N/A | Mandatory |
| SES-005 | Assessment Session | `expires_at` | Expires At | `datetime` | Conditional | Required when time limit exists. | Requirements | N/A | Mandatory |
| SES-006 | Assessment Session | `last_autosaved_at` | Last Autosaved At | `datetime` | No | Updated on autosave. | Domain Model | N/A | Mandatory |
| SES-007 | Assessment Session | `resume_token` | Resume Token | `string` | No | Opaque token for secure resume. | Domain Model | N/A | AI Freedom |
| SES-008 | Assessment Session | `session_status` | Session Status | `enum` | Yes | `active`, `paused`, `expired`, `submitted`, `abandoned`. | Domain Model | N/A | Mandatory |
| SES-009 | Assessment Session | `current_step_key` | Current Step | `string` | No | Used for multi-step simulations. | Assessment framework | N/A | AI Freedom |
| SES-010 | Assessment Session | `draft_payload` | Draft Payload | `json` | No | Autosaved unfinalized answers. | Domain Model | N/A | Mandatory |

---

## 13. Assessment Attempt Fields

An Assessment Attempt is permanent and must not be overwritten.

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| ATT-001 | Assessment Attempt | `session_id` | Session ID | `reference` | Yes | References source Assessment Session. | Domain Model | N/A | Mandatory |
| ATT-002 | Assessment Attempt | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Domain Model | N/A | Mandatory |
| ATT-003 | Assessment Attempt | `assessment_id` | Assessment ID | `reference` | Yes | References Assessment. | Domain Model | N/A | Mandatory |
| ATT-004 | Assessment Attempt | `attempt_number` | Attempt Number | `integer` | Yes | Immutable; maximum `5`. | Charter | N/A | Mandatory |
| ATT-005 | Assessment Attempt | `submitted_at` | Submitted At | `datetime` | Yes | Set once. | Domain Model | N/A | Mandatory |
| ATT-006 | Assessment Attempt | `duration_seconds` | Duration Seconds | `integer` | Yes | Non-negative; calculated from start to submit. | Requirements | N/A | Mandatory |
| ATT-007 | Assessment Attempt | `answer_payload` | Answer Payload | `json` | Yes | Immutable submitted answer data. | Requirements | N/A | Mandatory |
| ATT-008 | Assessment Attempt | `raw_score` | Raw Score | `decimal` | Yes | Calculated by engine. | Requirements | N/A | Mandatory |
| ATT-009 | Assessment Attempt | `normalized_score` | Normalized Score | `decimal` | Yes | `0` to `100`. | Requirements | N/A | Mandatory |
| ATT-010 | Assessment Attempt | `accuracy_percent` | Accuracy Percent | `decimal` | Conditional | Required for typing, CRM, spreadsheet, and quality challenge. | Plans | N/A | Mandatory |
| ATT-011 | Assessment Attempt | `speed_metric` | Speed Metric | `decimal` | Conditional | Words per minute, records per minute, or field completion speed. | Plans | N/A | Mandatory |
| ATT-012 | Assessment Attempt | `auto_passed` | Auto Passed | `boolean` | Yes | True if automatic scoring meets threshold. | Charter | N/A | Mandatory |
| ATT-013 | Assessment Attempt | `feedback_summary` | Feedback Summary | `text` | No | Human-readable feedback. | Requirements | N/A | AI Freedom |
| ATT-014 | Assessment Attempt | `error_details` | Error Details | `json` | No | Field-level scoring and validation misses. | Requirements | N/A | Mandatory |
| ATT-015 | Assessment Attempt | `is_immutable` | Immutable | `boolean` | Yes | Must always be true after creation. | Charter | N/A | Mandatory |

---

## 14. Admin Review and Qualification Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| REV-001 | Admin Review | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Charter | N/A | Mandatory |
| REV-002 | Admin Review | `review_status` | Review Status | `enum` | Yes | `pending`, `approved`, `rejected`, `needs_more_information`. | Charter | N/A | Mandatory |
| REV-003 | Admin Review | `reviewed_by_user_id` | Reviewed By | `reference` | Conditional | Required when reviewed; must be Admin for final approval. | Charter | N/A | Mandatory |
| REV-004 | Admin Review | `reviewed_at` | Reviewed At | `datetime` | Conditional | Required when reviewed. | Charter | N/A | Mandatory |
| REV-005 | Admin Review | `admin_notes` | Admin Notes | `text` | No | Internal notes. | Admin Portal | N/A | AI Freedom |
| REV-006 | Admin Review | `qualification_decision` | Qualification Decision | `enum` | Yes | `not_ready`, `qualified`, `rejected`. | Charter | N/A | Mandatory |
| REV-007 | Admin Review | `qualification_reason` | Qualification Reason | `text` | Conditional | Required when rejected. | Enterprise standard | N/A | Mandatory |

---

## 15. Assessment Template Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| TPL-001 | Assessment Template | `template_code` | Template Code | `string` | Yes | Stable unique code. | Requirements | N/A | Mandatory |
| TPL-002 | Assessment Template | `name` | Name | `string` | Yes | User-visible template name. | Domain Model | N/A | Mandatory |
| TPL-003 | Assessment Template | `description` | Description | `text` | No | Explains template use. | Requirements | N/A | AI Freedom |
| TPL-004 | Assessment Template | `template_type` | Template Type | `enum` | Yes | `readiness`, `typing`, `crm`, `spreadsheet`, `quality`, `training`, `future_plugin`. | Requirements | N/A | Mandatory |
| TPL-005 | Assessment Template | `version` | Version | `integer` | Yes | Increment on publish. | Charter | N/A | Mandatory |
| TPL-006 | Assessment Template | `lifecycle_status` | Lifecycle Status | `enum` | Yes | `draft`, `published`, `archived`. | Requirements | N/A | Mandatory |
| TPL-007 | Assessment Template | `published_at` | Published At | `datetime` | Conditional | Required for published templates. | Requirements | N/A | Mandatory |
| TPL-008 | Assessment Template | `published_by_user_id` | Published By | `reference` | Conditional | Admin or authorized Admin Assistant. | Requirements | N/A | Mandatory |
| TPL-009 | Assessment Template | `field_mappings` | Field Mappings | `json` | Yes | Maps internal, Salesforce, Excel, and database fields. | Handover Pack | Salesforce / Excel | Mandatory |
| TPL-010 | Assessment Template | `validation_schema` | Validation Schema | `json` | Yes | Machine-readable field validation. | Requirements | N/A | Mandatory |
| TPL-011 | Assessment Template | `preview_payload` | Preview Payload | `json` | No | Used by admin preview. | Requirements | N/A | AI Freedom |

---

## 16. Template Section and Field Definition Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| TSC-001 | Assessment Section | `template_id` | Template ID | `reference` | Yes | References Assessment Template. | Domain Model | N/A | Mandatory |
| TSC-002 | Assessment Section | `section_key` | Section Key | `string` | Yes | Unique within template version. | Domain Model | N/A | Mandatory |
| TSC-003 | Assessment Section | `label` | Label | `string` | Yes | User-visible section label. | Domain Model | N/A | Mandatory |
| TSC-004 | Assessment Section | `display_order` | Display Order | `integer` | Yes | Sort ascending. | Requirements | N/A | Mandatory |
| TSC-005 | Assessment Section | `is_repeatable` | Repeatable | `boolean` | Yes | True for repeated dataset rows. | Template Engine | N/A | AI Freedom |
| TFL-001 | Assessment Field | `section_id` | Section ID | `reference` | Yes | References Assessment Section. | Domain Model | N/A | Mandatory |
| TFL-002 | Assessment Field | `field_key` | Field Key | `string` | Yes | Stable unique key within section. | Domain Model | N/A | Mandatory |
| TFL-003 | Assessment Field | `label` | Label | `string` | Yes | User-visible label. | Domain Model | N/A | Mandatory |
| TFL-004 | Assessment Field | `input_type` | Input Type | `enum` | Yes | `text`, `textarea`, `email`, `phone`, `number`, `date`, `checkbox`, `select`, `multi_select`, `lookup`, `file`, `readonly`. | Requirements | N/A | Mandatory |
| TFL-005 | Assessment Field | `data_type` | Data Type | `enum` | Yes | Must use shared data types. | This document | N/A | Mandatory |
| TFL-006 | Assessment Field | `required` | Required | `boolean` | Yes | Drives UI and validation. | Requirements | N/A | Mandatory |
| TFL-007 | Assessment Field | `options` | Options | `json` | Conditional | Required for select-like fields. | Requirements | N/A | Mandatory |
| TFL-008 | Assessment Field | `validation_rules` | Validation Rules | `json` | No | Regex, min, max, dependency rules. | Requirements | N/A | Mandatory |
| TFL-009 | Assessment Field | `salesforce_mapping` | Salesforce Mapping | `string` | No | Salesforce object and API field name. | Handover Pack | Salesforce | Mandatory |
| TFL-010 | Assessment Field | `excel_mapping` | Excel Mapping | `string` | No | Spreadsheet column name or coordinate. | Requirements | Excel | Mandatory |
| TFL-011 | Assessment Field | `database_mapping` | Database Mapping | `string` | Yes | Internal storage target. | Handover Pack | N/A | Mandatory |
| TFL-012 | Assessment Field | `display_order` | Display Order | `integer` | Yes | Sort ascending within section. | Requirements | N/A | Mandatory |

---

## 17. Dataset Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| DAT-001 | Dataset | `dataset_code` | Dataset Code | `string` | Yes | Stable unique code. | Domain Model | N/A | Mandatory |
| DAT-002 | Dataset | `name` | Name | `string` | Yes | User-visible dataset name. | Domain Model | N/A | Mandatory |
| DAT-003 | Dataset | `dataset_type` | Dataset Type | `enum` | Yes | `readiness`, `typing`, `crm`, `spreadsheet`, `quality`, `training`. | Requirements | N/A | Mandatory |
| DAT-004 | Dataset | `difficulty_level` | Difficulty Level | `enum` | No | `easy`, `standard`, `advanced`. | Assessment framework | N/A | AI Freedom |
| DAT-005 | Dataset | `source_description` | Source Description | `text` | No | Explains source material. | Dataset requirement | N/A | Mandatory |
| DAT-006 | Dataset | `lifecycle_status` | Lifecycle Status | `enum` | Yes | `draft`, `published`, `archived`. | Requirements | N/A | Mandatory |
| DIT-001 | Dataset Item | `dataset_id` | Dataset ID | `reference` | Yes | References Dataset. | Domain Model | N/A | Mandatory |
| DIT-002 | Dataset Item | `item_key` | Item Key | `string` | Yes | Unique within dataset. | Domain Model | N/A | Mandatory |
| DIT-003 | Dataset Item | `source_payload` | Source Payload | `json` | Yes | Source card, image, row, or record data. | Plans | Card / spreadsheet / CRM | Mandatory |
| DIT-004 | Dataset Item | `expected_payload` | Expected Payload | `json` | Yes | Correct normalized answer data. | Assessment framework | N/A | Mandatory |
| DIT-005 | Dataset Item | `asset_url` | Asset URL | `url` | No | Link to dummy card image or source media. | Plans | Church card | AI Freedom |
| DIT-006 | Dataset Item | `sort_order` | Sort Order | `integer` | No | Controls presentation sequence. | Dataset requirement | N/A | AI Freedom |

---

## 18. CRM Simulation - Organization Fields

These fields define the simulated Salesforce Account / Organization entry task.

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| ORG-001 | Organization | `organization_name` | Account Name | `string` | Yes | Max 255; cannot be blank. | Salesforce Analysis | Salesforce `Account.Name` | Mandatory |
| ORG-002 | Organization | `organization_type` | Type | `enum` | No | `Church`, `Nonprofit`, `Parachurch`, `School`, `Government`, `Business`. | Salesforce Analysis | Salesforce `Account.Type` | Mandatory |
| ORG-003 | Organization | `denomination` | Denomination | `enum` | No | Dynamic picklist; examples include Apostolic, Methodist, Presbyterian. | Salesforce Analysis | Salesforce `Denomination__c` | Mandatory |
| ORG-004 | Organization | `festival_campaign_id` | Festival | `reference` | No | References Campaign; lookup. | Salesforce Analysis | Salesforce `Festival__c` / `Campaign__c` | Mandatory |
| ORG-005 | Organization | `participation_level` | Participation Level | `enum` | No | `Participating`, `Target`. | Salesforce Analysis | Salesforce `Participation_Level__c` | Mandatory |
| ORG-006 | Organization | `primary_contact_id` | Primary Contact | `reference` | No | References Contact. | Salesforce Analysis | Salesforce `npe01__One2OneContact__c` | Mandatory |
| ORG-007 | Organization | `account_contactor_id` | Account Contactor | `reference` | No | References Contact or User depending implementation. | Salesforce Analysis | Salesforce `Account_Contactor__c` | Mandatory |
| ORG-008 | Organization | `phone` | Phone | `phone` | No | Max 40. | Salesforce Analysis | Salesforce `Account.Phone` | Mandatory |
| ORG-009 | Organization | `org_email` | Org Email | `email` | No | Max 80; validate email. | Salesforce Analysis | Salesforce `Org_Email__c` | Mandatory |
| ORG-010 | Organization | `website` | Website | `url` | No | Max 255; valid URL when provided. | Salesforce Analysis | Salesforce `Account.Website` | Mandatory |
| ORG-011 | Organization | `church_size_inverts` | Church Size (Inverts) | `integer` | No | Non-negative integer. Do not rename business label without approval. | Salesforce Analysis | Salesforce `Church_Size_Inverts__c` | Mandatory |
| ORG-012 | Organization | `address_line_1` | Account Address 1 | `string` | No | Max 150. | Salesforce Analysis / Church Card | Salesforce `BillingStreet` component | Mandatory |
| ORG-013 | Organization | `address_line_2` | Account Address 2 | `string` | No | Max 150. | Salesforce Analysis / Church Card | Salesforce `BillingStreet` component | Mandatory |
| ORG-014 | Organization | `address_line_3` | Account Address 3 | `string` | No | Max 150. | Salesforce Analysis / Church Card | Salesforce `BillingStreet` component | Mandatory |
| ORG-015 | Organization | `address_line_4` | Account Address 4 | `string` | No | Max 150; may contain Ghana GPS address. | Salesforce Analysis / Church Card | Salesforce `BillingStreet` component | Mandatory |
| ORG-016 | Organization | `city` | City | `string` | No | Max 100. | Salesforce Analysis / Church Card | Salesforce `BillingCity` | Mandatory |
| ORG-017 | Organization | `country` | Country | `string` | No | Max 100; example `Ghana`. | Salesforce Analysis / Church Card | Salesforce `BillingCountry` | Mandatory |
| ORG-018 | Organization | `ghana_district` | Ghana - District | `enum` | No | Controls dependent town picklists. | Salesforce Analysis / Church Card | Salesforce `Ghana_District__c` | Mandatory |
| ORG-019 | Organization | `ghana_town` | Ghana Town | `enum` | No | Dependent on district. | Salesforce Analysis | Salesforce `Ghana_Town_*__c` | Mandatory |
| ORG-020 | Organization | `launch_prayer_card` | Launch Prayer Card | `enum` | No | Restricted configured values. | Salesforce Analysis | Salesforce `Launch_Prayer_Card__c` | Mandatory |
| ORG-021 | Organization | `fe_training` | FE Training | `enum` | No | Restricted configured values. | Salesforce Analysis | Salesforce `FE_Training__c` | Mandatory |
| ORG-022 | Organization | `prayer_cards_taken` | Prayer Cards Taken | `integer` | No | Non-negative. | Salesforce Analysis / Church Card | Salesforce `Prayer_Cards_Taken__c` | Mandatory |
| ORG-023 | Organization | `fe_manuals_taken` | FE Manuals Taken | `integer` | No | Non-negative. | Salesforce Analysis / Church Card | Salesforce `FE_Manuals_Taken__c` | Mandatory |
| ORG-024 | Organization | `fest_flyers_taken` | Fest Flyers Taken | `integer` | No | Non-negative. | Salesforce Analysis / Church Card | Salesforce custom field | Mandatory |
| ORG-025 | Organization | `fest_posters_taken` | Fest Posters Taken | `integer` | No | Non-negative. | Salesforce Analysis / Church Card | Salesforce custom field | Mandatory |
| ORG-026 | Organization | `fest_promos_taken` | Fest Promos Taken | `integer` | No | Non-negative. | Salesforce Analysis | Salesforce custom field | Mandatory |
| ORG-027 | Organization | `account_notes` | Account Notes | `text` | No | Max 32,000 if Salesforce-compatible. | Salesforce Analysis | Salesforce `Account.Description` | Mandatory |

---

## 19. CRM Simulation - Contact Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| CON-001 | Contact | `salutation` | Salutation | `enum` | No | `Mr.`, `Mrs.`, `Ms.`, `Dr.`, `Prof.`, `Pastor`, `Apostle`, `Bishop`, `Deacon`, `Elder`, `Evangelist`, `Reverend`, `Prophet`; card also includes Archbishop, Father, Miss, Other. | Salesforce Analysis / Church Card | Salesforce `Contact.Salutation` | Mandatory |
| CON-002 | Contact | `first_name` | First Name | `string` | No | Max 40. | Salesforce Analysis / Church Card | Salesforce `Contact.FirstName` | Mandatory |
| CON-003 | Contact | `middle_name` | Middle Name | `string` | No | Max 40. | Salesforce Analysis / Church Card | Salesforce `Contact.MiddleName` | Mandatory |
| CON-004 | Contact | `last_name` | Last Name / Surname | `string` | Yes | Max 80; cannot be blank. | Salesforce Analysis / Church Card | Salesforce `Contact.LastName` | Mandatory |
| CON-005 | Contact | `primary_affiliation_id` | Primary Affiliation | `reference` | No | References Organization. | Salesforce Analysis | Salesforce `npsp__Primary_Affiliation__c` / `AccountId` | Mandatory |
| CON-006 | Contact | `title` | Title | `string` | No | Max 128. | Salesforce Analysis | Salesforce `Contact.Title` | Mandatory |
| CON-007 | Contact | `staff_position` | Staff Position | `enum` | No | Configured picklist. | Salesforce Analysis / Church Card | Salesforce custom field | Mandatory |
| CON-008 | Contact | `gender` | Gender | `enum` | No | `Male`, `Female`. | Salesforce Analysis | Salesforce `Gender__c` | Mandatory |
| CON-009 | Contact | `do_not_contact` | Do Not Contact | `boolean` | No | Default false. | Salesforce Analysis | Salesforce `npsp__Do_Not_Contact__c` | Mandatory |
| CON-010 | Contact | `whatsapp_1` | WhatsApp #1 | `phone` | No | Max 40. | Salesforce Analysis / Church Card | Salesforce `Whatsapp_1__c` | Mandatory |
| CON-011 | Contact | `whatsapp_2` | WhatsApp #2 | `phone` | No | Max 40. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-012 | Contact | `mobile_phone` | Mobile | `phone` | No | Max 40. | Salesforce Analysis | Salesforce `Contact.MobilePhone` | Mandatory |
| CON-013 | Contact | `work_phone` | Work Phone | `phone` | No | Max 40. | Salesforce Analysis | Salesforce `Contact.Phone` | Mandatory |
| CON-014 | Contact | `other_phone` | Other Phone | `phone` | No | Max 40. | Salesforce Analysis | Salesforce `Contact.OtherPhone` | Mandatory |
| CON-015 | Contact | `preferred_email` | Preferred Email | `enum` | No | `Personal`, `Work`, `Alternate`. | Salesforce Analysis | Salesforce `npe01__Preferred_Email__c` | Mandatory |
| CON-016 | Contact | `personal_email` | Personal Email | `email` | No | Max 80. | Salesforce Analysis / Church Card | Salesforce `npe01__HomeEmail__c` | Mandatory |
| CON-017 | Contact | `work_email` | Work Email | `email` | No | Max 80. | Salesforce Analysis | Salesforce `npe01__WorkEmail__c` | Mandatory |
| CON-018 | Contact | `alternate_email` | Alternate Email | `email` | No | Max 80. | Salesforce Analysis | Salesforce custom / alternate email | Mandatory |
| CON-019 | Contact | `email_opt_out` | Email Opt Out | `boolean` | No | Default false. | Salesforce Analysis | Salesforce `HasOptedOutOfEmail` | Mandatory |
| CON-020 | Contact | `do_not_call` | Do Not Call | `boolean` | No | Default false. | Salesforce Analysis | Salesforce `DoNotCall` | Mandatory |
| CON-021 | Contact | `zonal_meeting_1` | Zonal Meeting #1 | `boolean` | No | Default false. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-022 | Contact | `zonal_meeting_2` | Zonal Meeting #2 | `boolean` | No | Default false. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-023 | Contact | `zonal_meeting_3` | Zonal Meeting #3 | `boolean` | No | Default false. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-024 | Contact | `launch_event` | Launch Event | `boolean` | No | Default false. | Salesforce Analysis | Salesforce `Launch_Event__c` | Mandatory |
| CON-025 | Contact | `pastors_conference` | Pastor's Conference | `boolean` | No | Default false. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-026 | Contact | `friendship_evangelism` | Friendship Evangelism | `boolean` | No | Default false. | Salesforce Analysis / Church Card | Salesforce custom field | Mandatory |
| CON-027 | Contact | `universities_colleges` | Universities Colleges | `boolean` | No | Default false. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-028 | Contact | `counsellor_training` | Counsellor Training | `boolean` | No | Default false. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-029 | Contact | `womens_orientation` | Women's Orientation | `boolean` | No | Default false. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-030 | Contact | `contact_address_line_1` | Contact Address 1 | `string` | No | Max 150. | Salesforce Analysis | Salesforce mailing street component | Mandatory |
| CON-031 | Contact | `contact_address_line_2` | Contact Address 2 | `string` | No | Max 150. | Salesforce Analysis | Salesforce mailing street component | Mandatory |
| CON-032 | Contact | `contact_address_line_3` | Contact Address 3 | `string` | No | Max 150. | Salesforce Analysis | Salesforce mailing street component | Mandatory |
| CON-033 | Contact | `contact_address_line_4` | Contact Address 4 | `string` | No | Max 150. | Salesforce Analysis | Salesforce mailing street component | Mandatory |
| CON-034 | Contact | `mailing_city` | City | `string` | No | Max 100. | Salesforce Analysis | Salesforce `MailingCity` | Mandatory |
| CON-035 | Contact | `mailing_country` | Country | `string` | No | Max 100. | Salesforce Analysis | Salesforce `MailingCountry` | Mandatory |
| CON-036 | Contact | `zone_zam` | Zone - ZAM | `enum` | No | Configured picklist. | Salesforce Analysis | Salesforce custom field | Mandatory |
| CON-037 | Contact | `contact_notes` | Contact Notes | `text` | No | Max 32,000 if Salesforce-compatible. | Salesforce Analysis | Salesforce `Contact.Description` | Mandatory |

---

## 20. CRM Simulation - Campaign Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| CAM-001 | Campaign | `campaign_name` | Campaign Name | `string` | Yes | Cannot be blank; example `2026 GHANA`. | Salesforce Analysis | Salesforce `Campaign.Name` | Mandatory |
| CAM-002 | Campaign | `is_active` | Active | `boolean` | Yes | Only active campaigns appear in lookup. | Salesforce Analysis | Salesforce `Campaign.IsActive` | Mandatory |
| CAM-003 | Campaign | `campaign_year` | Campaign Year | `integer` | No | Four-digit year when derivable. | Analytics | N/A | AI Freedom |
| CAM-004 | Campaign Member | `campaign_id` | Campaign | `reference` | Yes | References Campaign. | Salesforce Analysis | Salesforce `CampaignMember.CampaignId` | Mandatory |
| CAM-005 | Campaign Member | `contact_id` | Contact | `reference` | Yes | References Contact. | Salesforce Analysis | Salesforce `CampaignMember.ContactId` | Mandatory |
| CAM-006 | Campaign Member | `lead_id` | Lead | `reference` | No | Optional; DEAP initial workflow uses Contact. | Salesforce Analysis | Salesforce `CampaignMember.LeadId` | Mandatory |
| CAM-007 | Campaign Member | `status` | Status | `enum` | Yes | Default `Sent`; options include `Sent`, `Responded`, and configured active statuses. | Salesforce Analysis | Salesforce `CampaignMember.Status` | Mandatory |

---

## 21. Church Participation Card Source Fields

These fields are source-document fields from the Zonal Mobilization Representative Form and should map into CRM simulation fields where possible.

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| CPC-001 | Church Participation Card | `representative_first_name` | First Name | `string` | Conditional | Maps to Contact first name. | Church Card | `CON-002` | Mandatory |
| CPC-002 | Church Participation Card | `representative_middle_name` | Middle Name | `string` | No | Maps to Contact middle name. | Church Card | `CON-003` | Mandatory |
| CPC-003 | Church Participation Card | `representative_surname` | Surname | `string` | Conditional | Maps to Contact last name. | Church Card | `CON-004` | Mandatory |
| CPC-004 | Church Participation Card | `representative_whatsapp_phone` | WhatsApp Phone No. | `phone` | No | Maps to WhatsApp #1. | Church Card | `CON-010` | Mandatory |
| CPC-005 | Church Participation Card | `representative_additional_phone` | Additional Phone No. | `phone` | No | Maps to WhatsApp #2 or Other Phone by template. | Church Card | `CON-011` / `CON-014` | Mandatory |
| CPC-006 | Church Participation Card | `representative_email` | Email | `email` | No | Maps to Personal Email by default. | Church Card | `CON-016` | Mandatory |
| CPC-007 | Church Participation Card | `representative_title` | Title Checkbox | `enum` | No | Values include Archbishop, Bishop, Apostle, Rev., Pastor, Evangelist, Father, Dr., Mr., Mrs., Miss, Other. | Church Card | `CON-001` | Mandatory |
| CPC-008 | Church Participation Card | `denomination` | Denomination | `enum` | No | Maps to Organization denomination. | Church Card | `ORG-003` | Mandatory |
| CPC-009 | Church Participation Card | `local_church_ministry_name` | Local Church/Ministry Name | `string` | Conditional | Maps to Organization name. | Church Card | `ORG-001` | Mandatory |
| CPC-010 | Church Participation Card | `church_ministry_position` | Church/Ministry Position | `string` | No | Maps to Contact title or staff position by template. | Church Card | `CON-006` / `CON-007` | Mandatory |
| CPC-011 | Church Participation Card | `church_phone_number` | Church Phone No. | `phone` | No | Maps to Organization phone. | Church Card | `ORG-008` | Mandatory |
| CPC-012 | Church Participation Card | `church_physical_address` | Church Physical Address | `text` | No | May split into address lines. | Church Card | `ORG-012` through `ORG-015` | Mandatory |
| CPC-013 | Church Participation Card | `church_email` | Church Email | `email` | No | Maps to Organization email. | Church Card | `ORG-009` | Mandatory |
| CPC-014 | Church Participation Card | `regular_attendance_per_sunday` | Regular Attendance Per Sunday | `integer` | No | Non-negative; can map to church size when template indicates. | Church Card | `ORG-011` | Mandatory |
| CPC-015 | Church Participation Card | `house_number` | House Number | `string` | No | Address component. | Church Card | `ORG-012` | Mandatory |
| CPC-016 | Church Participation Card | `street_name_or_landmark` | Street Name or Popular Landmark | `string` | No | Address component. | Church Card | `ORG-013` | Mandatory |
| CPC-017 | Church Participation Card | `suburb` | Suburb | `string` | No | Address component. | Church Card | `ORG-014` | Mandatory |
| CPC-018 | Church Participation Card | `town` | Town | `string` | No | Maps to City or Ghana Town depending template. | Church Card | `ORG-016` / `ORG-019` | Mandatory |
| CPC-019 | Church Participation Card | `district_gps_address` | District GPS Address | `string` | No | Maps to Ghana district and/or address line 4 depending template. | Church Card | `ORG-018` / `ORG-015` | Mandatory |
| CPC-020 | Church Participation Card | `quantity_prayer_cards` | Prayer Cards | `integer` | No | Non-negative. | Church Card | `ORG-022` | Mandatory |
| CPC-021 | Church Participation Card | `quantity_friendship_evangelism_booklets` | Friendship Evangelism Booklets | `integer` | No | Non-negative. | Church Card | `ORG-023` | Mandatory |
| CPC-022 | Church Participation Card | `quantity_posters` | Posters | `integer` | No | Non-negative. | Church Card | `ORG-025` | Mandatory |
| CPC-023 | Church Participation Card | `quantity_flyers` | Flyers | `integer` | No | Non-negative. | Church Card | `ORG-024` | Mandatory |

---

## 22. Typing Assessment Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| TYP-001 | Typing Assessment | `prompt_text` | Prompt Text | `text` | Yes | Text volunteer must type. | Plans | N/A | Mandatory |
| TYP-002 | Typing Assessment | `typed_text` | Typed Text | `text` | Yes | Submitted typed response. | Plans | N/A | Mandatory |
| TYP-003 | Typing Assessment | `word_count` | Word Count | `integer` | Yes | Count from prompt or typed response. | Assessment Engine | N/A | Mandatory |
| TYP-004 | Typing Assessment | `words_per_minute` | Words Per Minute | `decimal` | Yes | Calculated from duration and word count. | Plans | N/A | Mandatory |
| TYP-005 | Typing Assessment | `character_accuracy_percent` | Character Accuracy Percent | `decimal` | Yes | `0` to `100`. | Plans | N/A | Mandatory |
| TYP-006 | Typing Assessment | `typing_errors` | Typing Errors | `json` | No | Position-level mismatch data. | Assessment Engine | N/A | AI Freedom |

---

## 23. Spreadsheet Simulation Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| XLS-001 | Spreadsheet Simulation | `spreadsheet_template_id` | Spreadsheet Template ID | `reference` | Yes | References Assessment Template. | Requirements | Excel template | Mandatory |
| XLS-002 | Spreadsheet Simulation | `row_key` | Row Key | `string` | Yes | Stable row identifier. | Plans | Excel row | Mandatory |
| XLS-003 | Spreadsheet Simulation | `column_key` | Column Key | `string` | Yes | Stable column identifier. | Plans | Excel column | Mandatory |
| XLS-004 | Spreadsheet Simulation | `expected_cell_value` | Expected Cell Value | `string` | Yes | Normalized expected value. | Assessment Engine | Excel cell | Mandatory |
| XLS-005 | Spreadsheet Simulation | `submitted_cell_value` | Submitted Cell Value | `string` | Yes | Normalized submitted value. | Assessment Engine | Excel cell | Mandatory |
| XLS-006 | Spreadsheet Simulation | `cell_is_correct` | Cell Is Correct | `boolean` | Yes | Calculated by scoring engine. | Assessment Engine | N/A | Mandatory |
| XLS-007 | Spreadsheet Simulation | `row_accuracy_percent` | Row Accuracy Percent | `decimal` | Yes | `0` to `100`. | Assessment Engine | N/A | Mandatory |

---

## 24. Data Quality Challenge Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| DQC-001 | Data Quality Challenge | `challenge_item_id` | Challenge Item ID | `reference` | Yes | References Dataset Item. | Requirements | N/A | Mandatory |
| DQC-002 | Data Quality Challenge | `presented_value` | Presented Value | `string` | Yes | Value shown to volunteer. | Requirements | N/A | Mandatory |
| DQC-003 | Data Quality Challenge | `expected_correction` | Expected Correction | `string` | Yes | Correct normalized value. | Assessment Engine | N/A | Mandatory |
| DQC-004 | Data Quality Challenge | `submitted_correction` | Submitted Correction | `string` | Yes | Volunteer-submitted correction. | Assessment Engine | N/A | Mandatory |
| DQC-005 | Data Quality Challenge | `error_type` | Error Type | `enum` | Yes | `typo`, `format`, `missing_value`, `duplicate`, `wrong_field`, `invalid_option`, `other`. | Assessment Engine | N/A | Mandatory |
| DQC-006 | Data Quality Challenge | `correction_is_correct` | Correction Is Correct | `boolean` | Yes | Calculated by scoring engine. | Assessment Engine | N/A | Mandatory |

---

## 25. Gamification Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| GAM-001 | Gamification Profile | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Charter | N/A | Mandatory |
| GAM-002 | Gamification Profile | `xp_total` | XP Total | `integer` | Yes | Non-negative; updated from reward events. | Charter | N/A | Mandatory |
| GAM-003 | Gamification Profile | `rank` | Rank | `enum` | No | Configurable rank ladder. | Charter | N/A | AI Freedom |
| GAM-004 | Gamification Profile | `badges_earned_count` | Badges Earned Count | `integer` | Yes | Derived count. | Charter | N/A | AI Freedom |
| BAD-001 | Badge | `badge_code` | Badge Code | `string` | Yes | Stable unique code. | Domain Model | N/A | Mandatory |
| BAD-002 | Badge | `badge_name` | Badge Name | `string` | Yes | User-visible name. | Charter | N/A | AI Freedom |
| BAD-003 | Badge | `badge_description` | Badge Description | `text` | No | User-visible description. | Charter | N/A | AI Freedom |
| BAD-004 | Badge Award | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Charter | N/A | Mandatory |
| BAD-005 | Badge Award | `badge_id` | Badge ID | `reference` | Yes | References Badge. | Charter | N/A | Mandatory |
| BAD-006 | Badge Award | `awarded_at` | Awarded At | `datetime` | Yes | Set once. | Charter | N/A | Mandatory |
| BAD-007 | Badge Award | `award_reason` | Award Reason | `string` | No | Derived from reward rule. | Gamification Engine | N/A | AI Freedom |

---

## 26. Training Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| TRN-001 | Training Module | `module_code` | Module Code | `string` | Yes | Stable unique code. | Domain Model | N/A | Mandatory |
| TRN-002 | Training Module | `title` | Title | `string` | Yes | User-visible title. | Charter | N/A | Mandatory |
| TRN-003 | Training Module | `description` | Description | `text` | No | Module overview. | Charter | N/A | AI Freedom |
| TRN-004 | Training Module | `content_url` | Content URL | `url` | No | Link to uploaded training material. | Charter | N/A | AI Freedom |
| TRN-005 | Training Module | `display_order` | Display Order | `integer` | Yes | Sort ascending. | Training Module | N/A | Mandatory |
| TRN-006 | Training Progress | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Domain Model | N/A | Mandatory |
| TRN-007 | Training Progress | `module_id` | Module ID | `reference` | Yes | References Training Module. | Domain Model | N/A | Mandatory |
| TRN-008 | Training Progress | `progress_status` | Progress Status | `enum` | Yes | `locked`, `not_started`, `in_progress`, `completed`. | Charter | N/A | Mandatory |
| TRN-009 | Training Progress | `started_at` | Started At | `datetime` | No | Set when opened after qualification. | Charter | N/A | Mandatory |
| TRN-010 | Training Progress | `completed_at` | Completed At | `datetime` | Conditional | Required when completed. | Charter | N/A | Mandatory |
| TRN-011 | Live Training Session | `session_name` | Session Name | `string` | Yes | User-visible live session name. | Charter | N/A | Mandatory |
| TRN-012 | Live Training Session | `scheduled_at` | Scheduled At | `datetime` | Yes | Timezone-aware timestamp. | Charter | N/A | Mandatory |
| TRN-013 | Live Training Attendance | `attended` | Attended | `boolean` | Yes | Required for completion where live training is mandatory. | Charter | N/A | Mandatory |

---

## 27. Certification Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| CRT-001 | Certificate | `volunteer_id` | Volunteer ID | `reference` | Yes | References Volunteer. | Domain Model | N/A | Mandatory |
| CRT-002 | Certificate | `certificate_number` | Certificate Number | `string` | Yes | Unique, human-readable. | Charter | N/A | Mandatory |
| CRT-003 | Certificate | `issued_at` | Issued At | `datetime` | Yes | Set only after training completion. | Charter | N/A | Mandatory |
| CRT-004 | Certificate | `issued_by_user_id` | Issued By | `reference` | Yes | Must be Admin. Admin Assistant cannot issue. | Charter | N/A | Mandatory |
| CRT-005 | Certificate | `certificate_status` | Certificate Status | `enum` | Yes | `issued`, `revoked`, `expired`. | Charter | N/A | Mandatory |
| CRT-006 | Certificate | `download_url` | Download URL | `url` | No | Generated certificate file location. | Charter | N/A | AI Freedom |
| CRT-007 | Certificate | `revoked_at` | Revoked At | `datetime` | No | Required when revoked. | Enterprise standard | N/A | Mandatory |
| CRT-008 | Certificate | `revocation_reason` | Revocation Reason | `text` | Conditional | Required when revoked. | Enterprise standard | N/A | Mandatory |

---

## 28. Analytics Fields

Analytics records may be materialized or computed at query time.

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| ANA-001 | Analytics Metric | `metric_key` | Metric Key | `string` | Yes | Stable unique metric key. | Charter | N/A | Mandatory |
| ANA-002 | Analytics Metric | `metric_label` | Metric Label | `string` | Yes | User-visible label. | Charter | N/A | AI Freedom |
| ANA-003 | Analytics Metric | `metric_value` | Metric Value | `decimal` | Yes | Numeric metric value. | Charter | N/A | Mandatory |
| ANA-004 | Analytics Metric | `metric_period_start` | Period Start | `datetime` | No | Required for time-bound metrics. | Analytics | N/A | Mandatory |
| ANA-005 | Analytics Metric | `metric_period_end` | Period End | `datetime` | No | Required for time-bound metrics. | Analytics | N/A | Mandatory |
| ANA-006 | Analytics Metric | `dimensions` | Dimensions | `json` | No | Filters such as assessment, status, cohort, date. | Analytics | N/A | AI Freedom |
| ANA-007 | Analytics Metric | `computed_at` | Computed At | `datetime` | Yes | Timestamp of calculation. | Analytics | N/A | Mandatory |

Canonical metrics must include:

| Metric Key | Definition |
|---|---|
| `volunteer_registration_count` | Count of registered volunteers. |
| `assessment_completion_rate` | Completed attempts divided by started sessions. |
| `mission_pass_rate` | Passed attempts divided by submitted attempts per mission. |
| `average_accuracy_percent` | Average field or character accuracy across relevant assessments. |
| `average_duration_seconds` | Average completion time by assessment. |
| `qualification_rate` | Qualified volunteers divided by volunteers who completed all assessments. |
| `training_completion_rate` | Volunteers who completed training divided by qualified volunteers. |
| `certification_count` | Count of issued certificates. |

---

## 29. Notification Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| NOT-001 | Notification | `recipient_user_id` | Recipient User ID | `reference` | Yes | References User. | Domain Model | N/A | Mandatory |
| NOT-002 | Notification | `notification_type` | Notification Type | `enum` | Yes | `assessment_result`, `admin_review`, `training_unlocked`, `certificate_issued`, `system`, `reminder`. | Domain Model | N/A | Mandatory |
| NOT-003 | Notification | `title` | Title | `string` | Yes | User-visible title. | Notification requirement | N/A | AI Freedom |
| NOT-004 | Notification | `message` | Message | `text` | Yes | User-visible message. | Notification requirement | N/A | AI Freedom |
| NOT-005 | Notification | `read_at` | Read At | `datetime` | No | Null means unread. | Notification requirement | N/A | Mandatory |
| NOT-006 | Notification | `action_url` | Action URL | `url` | No | Optional deep link. | Notification requirement | N/A | AI Freedom |

---

## 30. Audit Log Fields

| Field ID | Entity | Canonical Field | Label | Data Type | Required | Validation / Rule | Source | External Mapping | Requirement Level |
|---|---|---|---|---|---|---|---|---|---|
| AUD-001 | Audit Log | `actor_user_id` | Actor User ID | `reference` | Conditional | Required when action is user-initiated. | Domain Model | N/A | Mandatory |
| AUD-002 | Audit Log | `action` | Action | `string` | Yes | Stable action key. | Domain Model | N/A | Mandatory |
| AUD-003 | Audit Log | `entity_type` | Entity Type | `string` | Yes | Canonical entity name. | Domain Model | N/A | Mandatory |
| AUD-004 | Audit Log | `entity_id` | Entity ID | `uuid` | Conditional | Required when action targets a record. | Domain Model | N/A | Mandatory |
| AUD-005 | Audit Log | `before_state` | Before State | `json` | No | Required for critical updates when lawful and practical. | Audit requirement | N/A | Mandatory |
| AUD-006 | Audit Log | `after_state` | After State | `json` | No | Required for critical updates when lawful and practical. | Audit requirement | N/A | Mandatory |
| AUD-007 | Audit Log | `metadata` | Metadata | `json` | No | IP, user agent, reason, automation source. | Audit requirement | N/A | AI Freedom |
| AUD-008 | Audit Log | `occurred_at` | Occurred At | `datetime` | Yes | Set once; immutable. | Domain Model | N/A | Mandatory |

Audit logging is mandatory for:

- Admin approval or rejection.
- Certification issue, revocation, or reissue.
- Template publish, archive, duplicate, or version creation.
- Dataset publish or archive.
- Assessment attempt submission.
- Role changes.
- Critical user status changes.

---

## 31. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | Maximum assessment attempts per assessment is `5`. |
| BR-002 | Assessment attempts are immutable after submission. |
| BR-003 | Assessment Sessions may be autosaved and resumed while active. |
| BR-004 | Qualification requires automatic pass plus Admin approval. |
| BR-005 | Admin Assistants cannot issue final approvals or certifications. |
| BR-006 | Training unlocks only after qualification. |
| BR-007 | Certificates are issued only after training completion. |
| BR-008 | Templates must support versioning, publishing, duplication, archival, preview, and field mappings. |
| BR-009 | Published template versions must not be mutated in place. Create a new version instead. |
| BR-010 | Dataset items used by submitted attempts must remain available for audit and scoring review. |
| BR-011 | CRM Simulation must follow the approved workflow: Organization Registration, Contact Registration, Campaign Assignment. |
| BR-012 | DEAP is not Salesforce and must not depend on live Salesforce synchronization for initial release. |
| BR-013 | Salesforce mappings must be stored for future integration and scoring realism. |
| BR-014 | Numeric quantity fields must reject negative values. |
| BR-015 | Lookup fields must reference existing records when required. |
| BR-016 | Email fields must validate basic email format when provided. |
| BR-017 | Required fields must block submission when blank. |
| BR-018 | All critical actions must create audit log records. |

---

## 32. Functional Requirements

| Requirement ID | Requirement |
|---|---|
| FR-001 | The system must expose these field definitions to engineers and AI coding tools as the canonical source for later implementation. |
| FR-002 | The assessment engine must use this dictionary to validate submitted assessment payloads. |
| FR-003 | The template engine must use this dictionary to map fields to Salesforce, Excel, and internal database targets. |
| FR-004 | The admin portal must allow authorized users to create, edit, duplicate, archive, preview, version, and publish templates. |
| FR-005 | The CRM Simulation must collect Organization, Contact, and Campaign Member fields defined in this document. |
| FR-006 | The Church Participation Card source fields must map to CRM Simulation fields through configurable templates. |
| FR-007 | The scoring engine must store attempt answers, scores, timing, accuracy, feedback, and error details. |
| FR-008 | The volunteer workflow must persist readiness, attempt history, qualification status, training progress, and certification status. |
| FR-009 | Analytics must compute registration, completion, accuracy, pass, qualification, training, and certification metrics. |
| FR-010 | Notifications must be generated for assessment results, training unlock, admin review outcomes, and certificate issue. |

---

## 33. Non-Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NFR-001 | Field validation must be deterministic and testable. |
| NFR-002 | Persistent records must be auditable. |
| NFR-003 | Assessment submission must be durable and must not lose data on refresh, network interruption, or device change where autosave is supported. |
| NFR-004 | The platform must be mobile-first responsive for phones, tablets, and desktop. |
| NFR-005 | Forms must support keyboard navigation and accessible labels. |
| NFR-006 | Validation errors must be clear and field-specific. |
| NFR-007 | The data model must support future Salesforce API integration without requiring workflow redesign. |
| NFR-008 | Sensitive volunteer and contact data must be protected with role-based permissions. |
| NFR-009 | Scoring and qualification decisions must be reproducible from stored attempt data and scoring rules. |
| NFR-010 | AI-generated implementations must include automated tests for mandatory validation and business rules. |

---

## 34. Edge Cases

| Edge Case ID | Scenario | Required Handling |
|---|---|---|
| EC-001 | Volunteer refreshes browser during assessment. | Restore from active Assessment Session draft when possible. |
| EC-002 | Volunteer submits after timer expires. | Mark according to assessment timeout policy and prevent silent success. |
| EC-003 | Volunteer reaches five attempts. | Block additional attempts and surface admin guidance. |
| EC-004 | Admin tries to edit submitted attempt data. | Block mutation; allow only append-only review metadata. |
| EC-005 | Admin Assistant attempts final approval. | Deny action and audit event. |
| EC-006 | Training is accessed before qualification. | Block access and preserve locked state. |
| EC-007 | Certificate issue attempted before training completion. | Block action and audit event. |
| EC-008 | Published template is edited. | Create new draft version rather than mutating published version. |
| EC-009 | Dataset item used by completed attempt is archived. | Preserve item for audit and historical scoring. |
| EC-010 | Duplicate Organization name and city are entered. | Warn or block according to duplicate rules; do not silently merge. |
| EC-011 | Church card has unreadable handwriting or missing field. | Allow marked missing/uncertain value and score according to template rules. |
| EC-012 | Phone number lacks country code. | Accept if otherwise valid; do not force Ghana-only format. |
| EC-013 | Optional Salesforce field is blank. | Store null/empty value without penalty unless assessment scoring marks it required. |
| EC-014 | Dependent Ghana town field is set without district. | Prompt for district or mark dependency validation error. |
| EC-015 | Campaign lookup finds no active campaign. | Block Campaign Member submission until active campaign is selected. |
| EC-016 | Email is malformed. | Show field-level validation error. |
| EC-017 | Quantity field receives a negative number. | Reject value. |
| EC-018 | Volunteer uses mobile device for high-density CRM task. | Preserve all required fields in accessible single-column layout. |
| EC-019 | Google Form options change later. | Update this dictionary through a versioned document change before implementation changes. |
| EC-020 | Salesforce field API name is unknown or inferred. | Store mapping confidence and keep internal canonical field stable. |

---

## 35. Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AC-001 | `03_Data_Dictionary.md` exists in the repository root. |
| AC-002 | The document includes metadata, document ID, version, dependencies, business rules, functional requirements, non-functional requirements, edge cases, acceptance criteria, and AI implementation guidance. |
| AC-003 | The document defines canonical fields for Volunteer, Readiness Response, Assessment, Session, Attempt, Template, Dataset, CRM Simulation, Church Card, Typing, Spreadsheet, Data Quality, Gamification, Training, Certification, Analytics, Notification, and Audit Log. |
| AC-004 | Each field table includes field ID, entity, canonical field name, label, data type, required status, validation or rule, source, external mapping, and requirement level. |
| AC-005 | The CRM Organization, Contact, Campaign, and Campaign Member fields preserve Salesforce mappings from the reverse engineering study. |
| AC-006 | The Church Participation Card fields map to canonical CRM simulation fields. |
| AC-007 | Mandatory requirements and AI creative freedom are clearly separated. |
| AC-008 | The document preserves approved workflow, role rules, attempt limit, training unlock, certification, immutability, and template versioning decisions. |
| AC-009 | The document is copyable Markdown and suitable for AI coding platforms. |

---

## 36. AI Implementation Guidance

### 36.1 General Guidance

AI coding platforms must treat this document as the field-level source of truth. When generating code:

- Use `Field ID` values in tests, fixtures, comments, seed data, and validation references where helpful.
- Use `canonical_field` names for internal API and database naming unless an implementation framework strongly requires another style.
- Do not rename business concepts to make them sound cleaner. For example, preserve `Church Size (Inverts)` as a label because it comes from the observed Salesforce workflow, even if the internal field is `church_size_inverts`.
- Store external Salesforce mappings separately from internal field names.
- Prefer machine-readable validation schemas generated from this dictionary.
- Build migrations and seed data so future documents can trace fields back to this dictionary.

### 36.2 Validation Guidance

Mandatory validation:

- Required fields block submission when blank.
- Email fields validate format.
- URL fields validate protocol and format when provided.
- Integer quantity fields reject negative numbers.
- Attempt number cannot exceed `5`.
- Lookup/reference fields must resolve when required.
- Published records that are versioned must not be changed in place.

Creative validation freedom:

- AI may add helpful formatting masks.
- AI may normalize phone spacing.
- AI may trim text fields.
- AI may add duplicate warnings.
- AI may add confidence scoring for OCR or handwritten card extraction.

### 36.3 Testing Guidance

Generated implementations should include tests for:

- Required fields.
- Enum restrictions.
- Email, URL, phone, and integer validation.
- Attempt limit enforcement.
- Assessment attempt immutability.
- Training unlock gating.
- Certificate issue gating.
- Admin Assistant permission restrictions.
- Template versioning behavior.
- CRM Organization, Contact, and Campaign Member required workflow.
- Church Card to CRM field mapping.
- Analytics metric calculation from attempts and volunteer status.

### 36.4 Future Document Usage

Future documents should reference this Data Dictionary as follows:

- `04_Functional_Specification.md`: reference Field IDs when defining workflows and forms.
- `05_UX_UI_Specification.md`: reference Field IDs when defining screens and form sections.
- `07_Database_Design.md`: map each Field ID to physical tables, columns, indexes, constraints, and migrations.
- `08_API_Specification.md`: map request and response payloads to Field IDs.
- `09_Assessment_Engine.md`: map scoring and validation rules to Field IDs.
- `10_Template_Engine.md`: use this dictionary as the canonical template field source.
- `16_AI_Context_Pack.md`: include this dictionary as high-priority context.
- `17_Final_AI_Build_Prompt.md`: instruct AI builders not to redefine fields outside this document.

---

## 37. Change Control

Any change to a mandatory field definition must be made through a versioned update to this document before downstream implementation changes occur.

| Version | Date | Change Summary | Author |
|---|---|---|---|
| 1.0 | 2026-07-09 | Initial implementation-ready Data Dictionary created from approved DEAP source documents. | Codex |
