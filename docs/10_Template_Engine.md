# 10. Template Engine

## Metadata

| Field | Value |
| --- | --- |
| Document ID | DTE-001 |
| Document Name | Template Engine |
| Project | Palau Data Entry Assessment Platform (DEAP) |
| Repository Version | v1.0 |
| Document Version | 1.0 |
| Status | Draft for Implementation |
| Created Date | 2026-07-09 |
| Owner | DEAP Product and Engineering Team |
| Primary Audience | AI coding platforms, software engineers, QA engineers, product owners, administrators |
| Source of Truth | Repository documents and approved DEAP requirements |

## Document Purpose

This document defines the implementation-ready specification for the DEAP Template Engine. The Template Engine allows authorized administrators to create, manage, version, preview, publish, archive, and reuse structured assessment templates without changing application code.

The Template Engine is mandatory infrastructure for configurable assessments, Salesforce-inspired CRM simulations, spreadsheet simulations, data quality challenges, readiness screens, and future DEAP assessment formats.

This document must be used by AI coding tools as the authoritative build guide for template-related data models, workflows, validation behavior, lifecycle rules, permissions, APIs, edge cases, and implementation boundaries.

## Dependencies

This document depends on and must remain consistent with:

| Dependency | Relationship |
| --- | --- |
| `00_Project_Charter.md` | Defines project goals, scope, constraints, and non-negotiable governance decisions. |
| `01_Requirements_Consolidation.md` | Defines consolidated business, user, assessment, admin, and training requirements. |
| `02_Domain_Model.md` | Defines core entities, relationships, lifecycle boundaries, and domain language. |
| `03_Data_Dictionary.md` | Defines canonical field names, data types, validations, and ownership for template entities. |
| `04_Functional_Specification.md` | Defines functional behavior for assessments, admin management, scoring, and templates. |
| `05_UX_UI_Specification.md` | Defines required user interface behavior for Template Management and Template Builder screens. |
| `06_Design_System.md` | Defines visual, interaction, accessibility, and component standards. |
| `07_Database_Design.md` | Defines database tables, constraints, indexes, and relationships for templates. |
| `08_API_Specification.md` | Defines REST endpoints, error codes, payload expectations, and access rules. |
| `09_Assessment_Engine.md` | Defines how published template versions are consumed during assessment sessions and attempts. |
| Church Participation Card source document | Provides source-card data-entry patterns that DEAP templates may model. |
| Google Form source questions | Provides volunteer intake and readiness data patterns. |
| Salesforce study source analysis | Provides Salesforce-inspired workflow concepts for CRM simulation templates. |

## Scope

The Template Engine includes:

- Template creation and editing.
- Template metadata management.
- Template sections.
- Template fields.
- Field validation rules.
- Field mappings to CRM, spreadsheet, and internal database targets.
- Template preview payloads.
- Template duplication.
- Template versioning.
- Template publishing.
- Template archiving.
- Template lifecycle governance.
- Template API behavior.
- Template audit behavior.
- Template compatibility with the Assessment Engine.

The Template Engine does not include:

- Final scoring calculations. Those are owned by `09_Assessment_Engine.md`.
- Certificate issuance. That is owned by later certification and training specifications.
- Full Salesforce integration. DEAP simulates Salesforce workflows but does not clone Salesforce or depend on Salesforce.
- Spreadsheet file storage design beyond field mapping definitions.
- Admin approval decisions for volunteer qualification.

## Mandatory Requirements vs AI Creative Freedom

### Mandatory Requirements

AI coding tools must implement the following exactly:

- Published templates must be immutable.
- Editing a published template must create a new draft version.
- Official attempts must store and use the exact published template version assigned at session start.
- Historical attempts must remain reproducible even after templates are archived or superseded.
- Archived templates must not be selectable for new official sessions.
- Template codes and versions must be unique together.
- Template sections must be ordered and uniquely keyed within a template.
- Template fields must be ordered and uniquely keyed within a section.
- Template field definitions must align with the canonical field definitions in `03_Data_Dictionary.md`.
- Template publication must validate metadata, sections, fields, validation rules, mappings, and preview payload structure.
- All template create, update, duplicate, version, publish, and archive actions must be audited.
- Template behavior must remain compatible with the Assessment Engine assessment order and scoring requirements.
- DEAP must not use Salesforce branding, Salesforce UI clones, or external Salesforce dependencies.

### AI Creative Freedom

AI coding tools may choose implementation details for:

- Builder layout refinements that remain consistent with `05_UX_UI_Specification.md` and `06_Design_System.md`.
- Internal state-management patterns.
- Client-side validation UX timing and animation.
- Code organization, service naming, hooks, and component composition.
- JSON editor affordances, as long as validation is enforced server-side.
- Preview styling, as long as it reflects the assessment experience accurately.
- Import and export tooling, if it follows the canonical schema and permission model.

Creative freedom must never override lifecycle, audit, security, validation, scoring, or data-retention requirements.

## Core Concepts

### Template

A template is a reusable definition of an assessment or data-entry experience. It contains metadata, sections, fields, validation rules, mapping definitions, preview payloads, and lifecycle status.

Canonical table:

- `assessment_templates`

Canonical field group:

- `TPL-001` through `TPL-011` in `03_Data_Dictionary.md`

### Template Section

A section groups related fields and controls display order within the template. Examples include `organization`, `contact`, `campaign`, `spreadsheet_rows`, `quality_flags`, and `readiness_questions`.

Canonical table:

- `assessment_sections`

Canonical field group:

- `TSC-001` through `TSC-005` in `03_Data_Dictionary.md`

### Template Field

A field defines a single data-entry, selection, validation, mapping, or display unit inside a section.

Canonical table:

- `assessment_fields`

Canonical field group:

- `TFL-001` through `TFL-012` in `03_Data_Dictionary.md`

### Field Mapping

A field mapping connects a DEAP template field to one or more simulated targets:

- Salesforce-inspired CRM target.
- Spreadsheet target.
- Internal DEAP database target.

Mappings support scoring, validation, analytics, and future data-export workflows.

### Validation Schema

The validation schema defines machine-readable rules that apply to a template, section, or field. These rules must be enforced on the server and may also be mirrored in the frontend for faster feedback.

### Preview Payload

The preview payload is safe example data used to preview how the template will appear to administrators before publishing. It must not expose official answer keys to applicants during active assessments.

### Version Lineage

Version lineage connects a draft or published template to its prior version. Version lineage allows administrators and auditors to understand how templates evolved over time.

### Lifecycle Status

Templates must use the lifecycle statuses defined in the data dictionary:

- `draft`
- `published`
- `archived`

## Template Types

Template type must be selected from the approved platform template categories.

| Template Type | Purpose | Assessment Engine Use |
| --- | --- | --- |
| `readiness` | Volunteer readiness questions and eligibility screening support. | Supports initial readiness stage. |
| `typing` | Typing prompt, timing, and measurement configuration. | Supports typing accuracy and speed scoring. |
| `crm` | Salesforce-inspired data-entry simulation templates. | Supports organization, contact, and campaign workflow simulation. |
| `spreadsheet` | Spreadsheet-like data-entry, sorting, formatting, or formula-entry templates. | Supports spreadsheet simulation scoring. |
| `quality` | Data quality review, correction, deduplication, and mismatch-identification templates. | Supports data quality challenge scoring. |
| `training` | Training module exercises or practice-only templates. | Supports post-qualification training. |
| `future_plugin` | Reserved for future template extensions. | Must not be enabled without explicit product approval. |

## Template Lifecycle

### 1. Create Draft

An authorized administrator creates a draft template with required metadata.

Minimum required metadata:

- `template_code`
- `name`
- `template_type`
- `version`
- `lifecycle_status`

Default lifecycle status:

- `draft`

### 2. Edit Draft

Draft templates may be edited until published or archived.

Editable areas:

- Template metadata.
- Description.
- Sections.
- Fields.
- Field order.
- Validation rules.
- Field mappings.
- Preview payload.

### 3. Preview Draft

Administrators must be able to preview a draft template before publishing. Preview must render the template using the same design system and interaction rules as the assessment experience where practical.

Preview must identify:

- Template name.
- Template type.
- Version.
- Lifecycle status.
- Sections.
- Fields.
- Required fields.
- Validation behavior.
- Mapping status.

### 4. Validate for Publication

Before publication, the system must validate:

- Required metadata exists.
- Template code is unique for the selected version.
- Template has at least one section.
- Each section has at least one field unless explicitly configured as display-only.
- Section keys are unique within the template.
- Field keys are unique within each section.
- Required fields have valid labels and input types.
- Option-based fields have defined option sets.
- Validation schema is valid JSON or equivalent typed structure.
- Field mappings use supported target formats.
- Preview payload matches the template structure.
- Template type is supported.

### 5. Publish

Publishing makes the template available for use by the Assessment Engine.

Publication effects:

- `lifecycle_status` becomes `published`.
- `published_at` is set.
- `published_by_user_id` is set.
- Template and child definitions become read-only.
- Template may be selected for new assessment sessions if not archived.

Publishing must be restricted to authorized administrators.

### 6. Create New Version

To modify a published template, the system must create a new draft version.

New version rules:

- The new template must retain lineage to the prior version.
- The new template must copy sections, fields, mappings, validation rules, and preview payload.
- The new version starts in `draft` status.
- The prior published version remains unchanged and available for historical attempts.
- Existing attempts remain tied to their original template version.

### 7. Duplicate

Duplication creates a new draft template from an existing template.

Duplicate rules:

- The duplicate must receive a new `template_code`.
- The duplicate may copy structure, validation, mappings, and preview payload.
- The duplicate must not inherit published status.
- The duplicate must not overwrite lineage unless explicitly modeled as a derived template.

### 8. Archive

Archiving removes a template from new selection without deleting it.

Archive rules:

- Archived templates must remain readable for audit and historical scoring reproduction.
- Archived templates must not be selectable for new official sessions.
- Archived templates may remain visible to administrators with an archived filter.
- Attempts already associated with archived templates must remain accessible.

## Template Data Model

### `assessment_templates`

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Unique template identifier. |
| `template_code` | Yes | Stable human-readable template code. |
| `name` | Yes | Administrator-facing template name. |
| `description` | No | Administrator-facing description. |
| `template_type` | Yes | Approved template type. |
| `version` | Yes | Semantic or numeric version string. |
| `lifecycle_status` | Yes | `draft`, `published`, or `archived`. |
| `published_at` | Conditional | Required when status is `published`. |
| `published_by_user_id` | Conditional | Required when status is `published`. |
| `field_mappings` | No | Template-level mapping metadata. |
| `validation_schema` | No | Template-level validation rules. |
| `preview_payload` | No | Safe preview data. |
| `created_at` | Yes | Creation timestamp. |
| `updated_at` | Yes | Last update timestamp. |

### `assessment_sections`

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Unique section identifier. |
| `template_id` | Yes | Parent template identifier. |
| `section_key` | Yes | Unique machine key within the template. |
| `label` | Yes | User-facing section label. |
| `display_order` | Yes | Integer order for rendering. |
| `is_repeatable` | Yes | Indicates whether the section supports multiple entries. |

### `assessment_fields`

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Unique field identifier. |
| `section_id` | Yes | Parent section identifier. |
| `field_key` | Yes | Unique machine key within the section. |
| `label` | Yes | User-facing field label. |
| `input_type` | Yes | UI control type. |
| `data_type` | Yes | Stored data type. |
| `required` | Yes | Whether user input is required. |
| `options` | Conditional | Required for option-based fields. |
| `validation_rules` | No | Field-level validation rules. |
| `salesforce_mapping` | No | Salesforce-inspired target mapping. |
| `excel_mapping` | No | Spreadsheet target mapping. |
| `database_mapping` | No | Internal database target mapping. |
| `display_order` | Yes | Integer order for rendering. |

## Field Types

The Template Engine must support the following input types unless later specifications intentionally restrict them:

| Input Type | Use Case |
| --- | --- |
| `text` | Short text values such as names, cities, or titles. |
| `textarea` | Longer notes or descriptions. |
| `email` | Email address entry. |
| `phone` | Phone number entry. |
| `number` | Numeric values such as counts or scores. |
| `date` | Date input. |
| `datetime` | Timestamp input where required. |
| `select` | Single selection from a fixed option set. |
| `multiselect` | Multiple selections from a fixed option set. |
| `checkbox` | Boolean confirmation or flag. |
| `radio` | Single selection with visible choices. |
| `table` | Spreadsheet-like row and column entry. |
| `file_reference` | Reference to an uploaded source document or image where supported. |
| `computed_display` | Read-only value derived by the system. |

Supported data types:

- `string`
- `integer`
- `decimal`
- `boolean`
- `date`
- `datetime`
- `array`
- `object`
- `json`

## Validation Rule Model

Validation rules must be machine-readable and deterministic.

Supported validation concepts:

- Required value.
- Minimum length.
- Maximum length.
- Pattern match.
- Email format.
- Phone format.
- Date range.
- Numeric range.
- Allowed option.
- Required when another field has a value.
- Mutually exclusive fields.
- Cross-field consistency.
- Duplicate detection.
- Source-card match.
- Spreadsheet formula expectation.
- CRM workflow dependency.

Example field validation:

```json
{
  "required": true,
  "maxLength": 120,
  "pattern": "^[A-Za-z0-9 .,'-]+$",
  "message": "Enter a valid organization name."
}
```

Example conditional validation:

```json
{
  "requiredWhen": {
    "field": "campaign_participation_status",
    "equals": "attended"
  },
  "message": "Attendance date is required when the contact attended the campaign."
}
```

Example cross-field validation:

```json
{
  "rule": "dateNotBefore",
  "field": "follow_up_date",
  "referenceField": "registration_date",
  "message": "Follow-up date cannot be earlier than registration date."
}
```

## Mapping Model

### Salesforce-Inspired Mapping

Salesforce-inspired mappings identify the simulated CRM object and field that a DEAP field represents.

Example:

```json
{
  "object": "Organization",
  "field": "Name",
  "workflowStage": "organization_registration"
}
```

Supported simulated CRM workflow stages:

- `organization_registration`
- `contact_registration`
- `campaign_assignment`

Supported simulated CRM objects:

- `Organization`
- `Contact`
- `Campaign`
- `CampaignMember`
- `Household`
- `Volunteer`

The object list may be extended only if the extension does not require Salesforce dependency or Salesforce UI cloning.

### Spreadsheet Mapping

Spreadsheet mappings identify workbook-like placement or column semantics.

Example:

```json
{
  "sheet": "Campaign Registrations",
  "column": "Email",
  "columnIndex": 5,
  "expectedFormat": "email"
}
```

### Internal Database Mapping

Internal database mappings identify where normalized DEAP data may be stored or analyzed.

Example:

```json
{
  "table": "assessment_attempt_responses",
  "path": "responses.organization.email"
}
```

### Mapping Requirements

- Mappings must be optional during draft creation.
- Mappings must be validated before publication when required by template type.
- CRM templates must include Salesforce-inspired mappings for scored CRM fields.
- Spreadsheet templates must include spreadsheet mappings for scored spreadsheet fields.
- Quality templates must identify source fields and target corrections where scoring requires comparison.
- Internal database mappings must never bypass approved schema ownership.

## Template Builder Requirements

The Template Builder must provide:

- Metadata editor.
- Section manager.
- Field manager.
- Field detail editor.
- Validation editor.
- Mapping editor.
- Preview mode.
- Save draft action.
- Publish action.
- Duplicate action.
- Create version action for published templates.
- Archive action.
- Read-only view for published templates.
- Archived template indicator.

Builder interactions must follow `05_UX_UI_Specification.md` and `06_Design_System.md`.

## Functional Requirements

### DTE-FR-001: List Templates

The system must allow authorized users to view templates with search, filtering, sorting, and lifecycle status indicators.

Acceptance criteria:

- Draft, published, and archived templates are visually distinguishable.
- Archived templates are hidden from normal selection unless an archived filter is enabled.
- Template type, version, and last updated timestamp are visible.

### DTE-FR-002: Create Template

The system must allow authorized users to create a draft template.

Acceptance criteria:

- Required metadata is validated.
- Duplicate `template_code` and `version` combinations are rejected.
- New templates are created in `draft` status.

### DTE-FR-003: Edit Draft Template

The system must allow authorized users to edit draft templates.

Acceptance criteria:

- Draft metadata, sections, fields, validations, mappings, and preview payload can be updated.
- Invalid schema changes are rejected with actionable errors.
- Edits are audited.

### DTE-FR-004: Prevent Published Template Mutation

The system must prevent direct mutation of published templates.

Acceptance criteria:

- `PATCH /api/v1/templates/{templateId}` returns `TEMPLATE_VERSION_LOCKED` for published templates.
- UI shows published templates in read-only mode.
- The only supported edit path is creating a new draft version.

### DTE-FR-005: Duplicate Template

The system must allow authorized users to duplicate an existing template into a new draft.

Acceptance criteria:

- The duplicate requires a new template code.
- The duplicate is not published.
- Sections, fields, validations, mappings, and preview payload are copied.
- Duplication is audited.

### DTE-FR-006: Create Template Version

The system must allow authorized users to create a new draft version from a published template.

Acceptance criteria:

- Original template remains unchanged.
- New version is draft.
- Version uniqueness is enforced.
- Lineage is preserved.
- Existing attempts remain tied to the original version.

### DTE-FR-007: Publish Template

The system must allow authorized administrators to publish a valid draft template.

Acceptance criteria:

- Publication validation succeeds before status changes.
- Published templates become immutable.
- `published_at` and `published_by_user_id` are stored.
- Publish action is audited.

### DTE-FR-008: Archive Template

The system must allow authorized administrators to archive templates.

Acceptance criteria:

- Archived templates are not selectable for new official sessions.
- Historical attempts remain readable.
- Archive action is audited.

### DTE-FR-009: Preview Template

The system must allow authorized users to preview a draft or published template.

Acceptance criteria:

- Preview renders sections and fields in display order.
- Required fields and validation hints are visible.
- Preview uses safe example data only.
- Preview cannot modify official attempt data.

### DTE-FR-010: Validate Template Schema

The system must validate template structure before saving and before publication.

Acceptance criteria:

- Required metadata errors are returned clearly.
- Invalid field types are rejected.
- Invalid option sets are rejected.
- Invalid validation JSON is rejected.
- Invalid mapping targets are rejected.

### DTE-FR-011: Support Assessment Engine Consumption

The system must provide published template versions to the Assessment Engine.

Acceptance criteria:

- Assessment sessions can reference published template versions.
- Official attempts store template version references.
- Archived historical templates remain readable for scoring reproduction.

### DTE-FR-012: Maintain Audit Trail

The system must audit all critical template changes.

Acceptance criteria:

- Audit records include actor, timestamp, action, template identifier, and changed lifecycle state when applicable.
- Audit records are immutable to normal application users.
- Failed publish attempts may be logged for operational review.

## Business Rules

| Rule ID | Rule |
| --- | --- |
| DTE-BR-001 | Only draft templates may be directly edited. |
| DTE-BR-002 | Published templates are immutable. |
| DTE-BR-003 | Editing a published template requires a new draft version. |
| DTE-BR-004 | Archived templates cannot be selected for new official sessions. |
| DTE-BR-005 | Historical attempts must remain tied to the exact template version used at submission. |
| DTE-BR-006 | Template code and version must be unique together. |
| DTE-BR-007 | Section keys must be unique within a template. |
| DTE-BR-008 | Field keys must be unique within a section. |
| DTE-BR-009 | Published templates must pass publication validation. |
| DTE-BR-010 | CRM templates must represent Salesforce-inspired workflow behavior without cloning Salesforce branding or UI. |
| DTE-BR-011 | Practice templates and official templates must not be confused in scoring or qualification workflows. |
| DTE-BR-012 | Template changes must not alter existing official attempt scores. |
| DTE-BR-013 | Admin Assistants must not receive hidden authority to approve final qualification or issue certificates through template actions. |
| DTE-BR-014 | Preview payloads must not expose answer keys to applicants during active assessments. |
| DTE-BR-015 | Template deletion is not allowed for templates used by any session or attempt. Archiving must be used instead. |

## Non-Functional Requirements

| Requirement ID | Requirement |
| --- | --- |
| DTE-NFR-001 | Template reads for published assessments must be fast enough to avoid visible assessment-start delays. |
| DTE-NFR-002 | Template publication must be atomic; partial publication is not allowed. |
| DTE-NFR-003 | Template validation errors must be deterministic and reproducible. |
| DTE-NFR-004 | Template APIs must enforce authorization server-side. |
| DTE-NFR-005 | Template schema structures must be AI-readable and suitable for code generation. |
| DTE-NFR-006 | Template version history must support audit and scoring reproduction. |
| DTE-NFR-007 | Template Builder UI must meet accessibility expectations from the design system. |
| DTE-NFR-008 | Template operations must be logged without storing sensitive secrets in logs. |
| DTE-NFR-009 | Template payloads must remain portable across supported AI coding platforms. |
| DTE-NFR-010 | The engine must support future template types without requiring redesign of existing published versions. |

## API Contract Alignment

Template Engine implementation must align with `08_API_Specification.md`.

Required endpoints:

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/templates` | List templates. |
| `POST /api/v1/templates` | Create template. |
| `GET /api/v1/templates/{templateId}` | Retrieve template. |
| `PATCH /api/v1/templates/{templateId}` | Update draft template. |
| `POST /api/v1/templates/{templateId}/duplicate` | Duplicate template. |
| `POST /api/v1/templates/{templateId}/publish` | Publish template. |
| `POST /api/v1/templates/{templateId}/create-version` | Create new draft version. |
| `POST /api/v1/templates/{templateId}/archive` | Archive template. |

Required error codes:

| Error Code | Required Use |
| --- | --- |
| `VALIDATION_ERROR` | Invalid metadata, structure, validation schema, mappings, or payload. |
| `TEMPLATE_VERSION_LOCKED` | Direct update attempted against published template. |
| `NOT_FOUND` | Template does not exist or is not visible to the actor. |
| `FORBIDDEN` | Actor lacks permission for the action. |
| `CONFLICT` | Template code/version uniqueness or lifecycle conflict. |

## Permission Model

| Role | Template Permissions |
| --- | --- |
| System Administrator | Full template management, including create, edit draft, duplicate, create version, publish, archive, and audit review. |
| Administrator | Full operational template management unless restricted by deployment policy. |
| Admin Assistant | May view and support draft preparation where granted; must not receive final approval, certificate issuance, or hidden authority through template workflows. |
| Applicant | No access to Template Builder or administrative template metadata. |
| Trained Volunteer | No access to Template Builder unless also assigned an administrative role. |

Publication and archiving should default to Administrator or System Administrator access.

## Audit Events

The system must record audit events for:

- `template.created`
- `template.updated`
- `template.section.created`
- `template.section.updated`
- `template.section.deleted_from_draft`
- `template.field.created`
- `template.field.updated`
- `template.field.deleted_from_draft`
- `template.duplicated`
- `template.version_created`
- `template.publish_validation_failed`
- `template.published`
- `template.archived`
- `template.previewed` when required by deployment audit policy

Each audit event must include:

- Actor user ID.
- Timestamp.
- Template ID.
- Template code.
- Template version.
- Lifecycle status before action when applicable.
- Lifecycle status after action when applicable.
- Action name.
- Request correlation ID where available.

## Edge Cases

| Edge Case ID | Scenario | Required Behavior |
| --- | --- | --- |
| DTE-EC-001 | Administrator attempts to publish a template with no sections. | Reject with `VALIDATION_ERROR`. |
| DTE-EC-002 | Administrator attempts to add duplicate section keys. | Reject with `VALIDATION_ERROR` or uniqueness conflict. |
| DTE-EC-003 | Administrator attempts to add duplicate field keys in one section. | Reject with `VALIDATION_ERROR` or uniqueness conflict. |
| DTE-EC-004 | Administrator attempts to edit a published template. | Reject with `TEMPLATE_VERSION_LOCKED`; offer create-version path in UI. |
| DTE-EC-005 | Assessment is started while a newer draft exists. | Use only the assigned published template version. |
| DTE-EC-006 | Template is archived after an applicant starts an official session. | Existing session may continue using the assigned template version unless policy explicitly cancels it. New sessions cannot select the archived template. |
| DTE-EC-007 | Preview payload does not match template fields. | Show validation errors and block publication until resolved. |
| DTE-EC-008 | Mapping refers to unsupported CRM object or spreadsheet column. | Reject publication with mapping validation error. |
| DTE-EC-009 | Draft version is created from an archived template. | Allow only if an authorized administrator explicitly creates a new draft version and the archived source remains unchanged. |
| DTE-EC-010 | Option-based field has no options. | Reject publication. |
| DTE-EC-011 | Required field is hidden by conditional display logic. | Require explicit conditional validation rules or reject publication. |
| DTE-EC-012 | Historical attempt references a deleted field from a later template version. | Historical attempt must still render from its original stored template version. |
| DTE-EC-013 | Template validation schema contains malformed JSON. | Reject save or publication depending on validation timing. |
| DTE-EC-014 | Admin Assistant attempts to publish when not authorized. | Reject with `FORBIDDEN`. |
| DTE-EC-015 | Two administrators publish or version the same template concurrently. | Enforce optimistic locking or transactional conflict handling. |

## Acceptance Criteria

The Template Engine is accepted when:

- Authorized administrators can create draft templates.
- Draft templates can contain ordered sections and ordered fields.
- Draft templates can define validation rules, mappings, and preview payloads.
- Draft templates can be previewed before publication.
- Invalid templates cannot be published.
- Published templates are immutable.
- Published templates can be consumed by the Assessment Engine.
- Published templates can be versioned into new drafts without changing historical versions.
- Templates can be duplicated into independent drafts.
- Templates can be archived without deleting historical records.
- Archived templates are not selectable for new official sessions.
- Historical attempts remain reproducible using the original template version.
- Permission checks are enforced for all template actions.
- Audit records are created for all critical template actions.
- Template APIs match the API contract in `08_API_Specification.md`.
- Template storage matches the database design in `07_Database_Design.md`.
- Template fields align with the data dictionary in `03_Data_Dictionary.md`.
- The UI follows the approved UX and design-system specifications.

## AI Implementation Guidance

AI coding tools must implement the Template Engine as a stable platform capability rather than a one-off form builder.

### Recommended Implementation Structure

Recommended modules:

- `TemplateService`
- `TemplateRepository`
- `TemplateValidationService`
- `TemplatePublicationService`
- `TemplateVersioningService`
- `TemplatePreviewService`
- `TemplateAuditService`
- `TemplateBuilder` UI module
- `TemplateFieldEditor` UI component
- `TemplateMappingEditor` UI component
- `TemplateValidationEditor` UI component

### Server-Side Rules

Server-side implementation must:

- Validate all template mutations.
- Enforce lifecycle restrictions.
- Enforce role permissions.
- Enforce uniqueness constraints.
- Execute publication in a transaction.
- Preserve historical template versions.
- Record audit events.
- Return structured API errors.

### Client-Side Rules

Client-side implementation should:

- Disable editing controls for published templates.
- Provide a create-version action for published templates.
- Display validation errors near the relevant field or section.
- Provide schema-aware editors for validation and mapping JSON.
- Provide a preview mode that mirrors assessment rendering.
- Warn administrators before archiving a template.
- Clearly show lifecycle status, template type, and version.

### Data Storage Guidance

AI tools must not store template definitions as a single opaque blob when the approved database design defines normalized template, section, and field tables. JSON fields may be used for validation rules, mappings, options, and preview payloads, but core template identity and lifecycle fields must remain queryable.

### Testing Guidance

Automated tests should cover:

- Draft creation.
- Draft editing.
- Section ordering.
- Field ordering.
- Validation schema acceptance and rejection.
- Mapping acceptance and rejection.
- Publication success.
- Publication failure.
- Published template immutability.
- Version creation from published template.
- Duplication.
- Archiving.
- Assessment Engine access to published template version.
- Historical attempt reproducibility.
- Permission denial for unauthorized actors.
- Concurrent publication or versioning conflict.

### AI Coding Guardrails

AI coding tools must not:

- Delete template versions used by attempts.
- Mutate published templates in place.
- Infer final qualification from template completion.
- Give Admin Assistants hidden approval authority.
- Expose answer keys through preview payloads to applicants.
- Add Salesforce dependencies.
- Clone Salesforce UI or branding.
- Replace the approved assessment order.
- Change the maximum official attempt rule.
- Merge practice and official scoring flows.

AI coding tools may:

- Add helper utilities for schema validation.
- Add type-safe template DTOs.
- Add reusable builder components.
- Add import and export features for administrators.
- Add admin-only comparison views between template versions.
- Add draft autosave if server-side lifecycle rules remain authoritative.

## Traceability Matrix

| Template Engine Area | Source Dependency | Implementation Target |
| --- | --- | --- |
| Template identity and lifecycle | `03_Data_Dictionary.md`, `07_Database_Design.md` | `assessment_templates` |
| Sections | `03_Data_Dictionary.md`, `07_Database_Design.md` | `assessment_sections` |
| Fields | `03_Data_Dictionary.md`, `07_Database_Design.md` | `assessment_fields` |
| Template endpoints | `08_API_Specification.md` | REST API |
| Builder UI | `05_UX_UI_Specification.md`, `06_Design_System.md` | Admin portal UI |
| Published template use | `09_Assessment_Engine.md` | Assessment session and attempt workflows |
| CRM simulation | Salesforce source analysis, `01_Requirements_Consolidation.md` | CRM template type |
| Source card simulation | Church participation card source | Data-entry and quality templates |
| Audit | `02_Domain_Model.md`, `07_Database_Design.md` | Audit log |

## Completion Standard

The Template Engine is complete when it allows DEAP administrators to safely configure, validate, publish, version, archive, preview, and reuse assessment templates while preserving historical scoring reproducibility and enforcing all approved lifecycle, permission, audit, and data-governance rules.
