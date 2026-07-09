# DEAP - Functional Specification

**Document ID:** DFS-001  
**Version:** 1.0  
**Status:** Draft for Implementation  
**Project:** Palau Data Entry Assessment Platform (DEAP)  
**Repository:** DEAP Repository v1.0  
**Created:** 2026-07-09  
**Owner:** Palau DEAP Product Team  
**Primary Audience:** AI coding platforms, software engineers, product engineers, QA engineers, UX designers, database designers, API designers

---

## 1. Purpose

This document defines the functional behavior of DEAP from registration through assessment, qualification, training, certification, administration, analytics, notifications, and audit logging.

This specification uses `03_Data_Dictionary.md` as the canonical source for fields. It does not redefine field meanings. When a workflow refers to data, it references the Data Dictionary field IDs.

---

## 2. Dependencies

| Dependency | Document / Source | Usage |
|---|---|---|
| DEP-001 | `00_Project_Charter_v1.0.md` | Approved product vision, roles, assessment order, qualification rules, training rules, certification rules, and AI boundaries. |
| DEP-002 | `01_Requirements_Consolidation.md` | Canonical workflow, mission list, template requirements, assessment framework, and qualification rules. |
| DEP-003 | `02_Domain_Model.md` | Approved entities, relationships, ownership rules, and immutable assessment history principle. |
| DEP-004 | `03_Data_Dictionary.md` | Canonical field catalogue for all workflows in this specification. |
| DEP-005 | `DEAP_Project_Handover_Pack.md` | Product constitution, repository roadmap, engineering direction, and non-negotiable business rules. |
| DEP-006 | `Full Salesforce Study phase 1-7_Google_ai_studio_code.md` | CRM simulation workflow, Salesforce screen behavior, Salesforce mappings, validations, and user task sequence. |
| DEP-007 | `church participation form-ghana-final - fed to Ai.docx` | Real-world church card source data for CRM simulation datasets. |
| DEP-008 | `Google forms link.txt` | External Volunteer Readiness form source, with canonical extracted fields represented in `03_Data_Dictionary.md`. |
| DEP-009 | `PLANS FOR THE PALAU WEB APP.txt` | Original assessment concept covering timed tests, dummy cards, spreadsheet simulation, analytics, login, and responsive access. |

---

## 3. Scope

### 3.1 In Scope

- Public landing and authentication entry points.
- Volunteer registration and profile initialization.
- Mission 1: Volunteer Readiness.
- Mission 2: Typing Assessment.
- Mission 3: CRM Data Entry Simulation.
- Mission 4: Spreadsheet Simulation.
- Mission 5: Data Quality Challenge.
- Assessment session lifecycle, autosave, timer, resume, submission, and retry behavior.
- Automatic scoring and mission pass/fail behavior.
- Admin review and final qualification.
- Training unlock, training progress, and live training attendance.
- Certificate eligibility, issue, download, and revocation behavior.
- Admin Portal capabilities.
- Admin Assistant permissions and restrictions.
- Template and dataset management behavior.
- Gamification behavior.
- Analytics dashboard behavior.
- Notifications.
- Audit logging.
- Error handling, edge cases, and acceptance criteria.

### 3.2 Out of Scope

- Final screen layout and visual design. See future `05_UX_UI_Specification.md`.
- Design tokens and component styling. See future `06_Design_System.md`.
- Physical database schema. See future `07_Database_Design.md`.
- API endpoint contracts. See future `08_API_Specification.md`.
- Detailed scoring algorithms. See future `09_Assessment_Engine.md`.
- Detailed template engine internals. See future `10_Template_Engine.md`.
- Production Salesforce API synchronization. Initial release must simulate Salesforce workflows and preserve mappings only.

---

## 4. Product Roles

| Role | Functional Summary | Mandatory Restrictions |
|---|---|---|
| Volunteer | Registers, logs in, completes assessments, views scores and feedback, retries failed assessments up to the attempt limit, completes training after qualification, and downloads certificate after issue. | Cannot access training before qualification. Cannot self-approve. Cannot issue certificates. |
| Admin | Manages volunteers, assessments, templates, datasets, training content, approvals, certifications, analytics, and system-level operational content. | Must preserve immutable assessment history and template versioning. |
| Admin Assistant | Monitors volunteer progress, uploads training materials, assists with templates and datasets, and generates reports. | Cannot issue final approvals, cannot issue certificates, and cannot change system settings. |

Relevant fields: `USR-001` through `USR-006`, `VOL-001` through `VOL-011`, `REV-001` through `REV-007`.

---

## 5. Mandatory Requirements vs AI Creative Freedom

### 5.1 Mandatory Requirements

AI coding tools must preserve:

- Approved assessment sequence.
- Maximum assessment attempts of `5`.
- Assessment attempt immutability.
- Separation between live Assessment Session and submitted Assessment Attempt.
- Qualification rule: automatic pass plus Admin approval.
- Training unlock rule: training unlocks only after qualification.
- Certification rule: certification requires assessment pass, Admin approval, and training completion.
- Admin Assistant restrictions.
- Template versioning.
- CRM simulation workflow: Organization Registration, Contact Registration, Campaign Assignment.
- Data Dictionary field IDs and canonical field meanings.
- Audit logging for critical actions.

### 5.2 AI Creative Freedom

AI coding tools may choose:

- UI layout details before the UX specification exists, provided workflows remain intact.
- Frontend framework, state management, and route structure.
- Database technology and ORM, pending final database design.
- Accessibility enhancements.
- Form input ergonomics.
- Animation and celebration style.
- Dashboard visualization style.
- Performance optimization approach.
- Internal module boundaries.

Creative choices must not change business workflow, role permissions, qualification logic, assessment order, attempt limits, template versioning, or certification requirements.

---

## 6. Canonical End-to-End Workflow

The approved DEAP workflow is:

1. Landing Page.
2. Sign Up / Login.
3. Volunteer Profile setup.
4. Mission 1: Volunteer Readiness.
5. Mission 2: Typing Assessment.
6. Mission 3: CRM Data Entry Simulation.
7. Mission 4: Spreadsheet Simulation.
8. Mission 5: Data Quality Challenge.
9. Automatic Scoring.
10. Admin Review.
11. Qualification Decision.
12. Training Module unlock.
13. Live Training Session.
14. Certification.
15. Ready for Live Salesforce.

This workflow is mandatory and must not be reordered by AI tools.

---

## 7. System States

### 7.1 Volunteer Status States

| State Field | Allowed States | Functional Meaning |
|---|---|---|
| `VOL-007` Registration Status | `draft`, `registered`, `inactive`, `blocked` | Controls account availability. |
| `VOL-008` Qualification Status | `not_started`, `in_progress`, `auto_passed`, `qualified`, `not_qualified`, `admin_rejected` | Controls assessment and training eligibility. |
| `VOL-009` Training Status | `locked`, `unlocked`, `in_progress`, `completed` | Controls training module access. |
| `VOL-010` Certification Status | `not_eligible`, `eligible`, `issued`, `revoked` | Controls certificate availability. |
| `VOL-011` Ready for Live Salesforce | `true`, `false` | True only after certification is issued. |

### 7.2 Assessment Session States

| State | Field Reference | Functional Behavior |
|---|---|---|
| `active` | `SES-008` | Volunteer is currently working; autosave is allowed. |
| `paused` | `SES-008` | Session is resumable if policy permits. |
| `expired` | `SES-008` | Timer has expired; submission behavior follows assessment policy. |
| `submitted` | `SES-008` | Session has produced an immutable Attempt. |
| `abandoned` | `SES-008` | Session ended without valid submission. |

### 7.3 Template Lifecycle States

| State | Field Reference | Functional Behavior |
|---|---|---|
| `draft` | `TPL-006` | Editable by authorized Admin or Admin Assistant. |
| `published` | `TPL-006` | Usable in live assessments; must not be mutated in place. |
| `archived` | `TPL-006` | Hidden from new assessments but preserved for historical audit. |

---

## 8. Public Landing and Authentication

### 8.1 Functional Behavior

The platform must provide an entry point where users can:

- Understand they are entering the DEAP volunteer qualification platform.
- Sign up as a Volunteer.
- Log in as an existing Volunteer, Admin, or Admin Assistant.
- Be routed to the correct dashboard after authentication.

### 8.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| AUTH-FR-001 | The system must support user registration for Volunteers. |
| AUTH-FR-002 | The system must support login for Volunteers, Admins, and Admin Assistants. |
| AUTH-FR-003 | The system must assign role-based access using `USR-003`. |
| AUTH-FR-004 | The system must block inactive users using `USR-004`. |
| AUTH-FR-005 | The system must create or link a Volunteer profile for users with the Volunteer role. |

### 8.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AUTH-AC-001 | A new Volunteer can register with required identity fields from `VOL-002`, `VOL-003`, and `VOL-004`. |
| AUTH-AC-002 | A logged-in Volunteer is routed to the Volunteer dashboard. |
| AUTH-AC-003 | A logged-in Admin is routed to the Admin dashboard. |
| AUTH-AC-004 | A logged-in Admin Assistant is routed to the Admin Assistant dashboard with restricted actions. |
| AUTH-AC-005 | Inactive users cannot access protected workflows. |

---

## 9. Volunteer Dashboard

### 9.1 Functional Behavior

The Volunteer dashboard must show:

- Current mission progress.
- Next required action.
- Attempt count and retry availability.
- Latest score and feedback where available.
- Qualification status.
- Training lock/unlock status.
- Certificate status.
- Gamification progress.

### 9.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| VDB-FR-001 | The dashboard must display mission sequence in approved order. |
| VDB-FR-002 | The dashboard must show locked, available, completed, failed, and passed mission states. |
| VDB-FR-003 | The dashboard must show remaining attempts based on `ATT-004` and `ASM-007`. |
| VDB-FR-004 | The dashboard must prevent starting missions out of approved sequence unless Admin configuration explicitly allows review-only access. |
| VDB-FR-005 | The dashboard must display training only when `VOL-009` is not `locked`. |
| VDB-FR-006 | The dashboard must display certificate download only when `CRT-005` is `issued`. |

### 9.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| VDB-AC-001 | A new Volunteer sees Mission 1 as the next required mission. |
| VDB-AC-002 | A Volunteer cannot start Mission 3 before completing Mission 1 and Mission 2. |
| VDB-AC-003 | A Volunteer who has used all five attempts cannot start another attempt for that assessment. |
| VDB-AC-004 | Training remains locked until qualification. |
| VDB-AC-005 | Certificate remains unavailable until issued by an Admin. |

---

## 10. Assessment Session Lifecycle

### 10.1 Functional Behavior

Every mission must run through an Assessment Session before producing an Assessment Attempt.

Lifecycle:

1. Volunteer selects available mission.
2. System checks eligibility and attempt count.
3. System creates Assessment Session with `SES-001` through `SES-010`.
4. System loads assessment configuration from `ASM-001` through `ASM-014`.
5. System loads template and dataset when applicable.
6. Volunteer completes work.
7. System autosaves draft data where supported.
8. Volunteer submits.
9. System validates submitted payload.
10. System scores submission.
11. System creates immutable Assessment Attempt using `ATT-001` through `ATT-015`.
12. System updates mission progress, gamification, and notifications.

### 10.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| SES-FR-001 | The system must create a new Assessment Session before accepting assessment input. |
| SES-FR-002 | The system must enforce `ASM-007` attempt limits before session creation. |
| SES-FR-003 | The system must store `SES-004` at session start. |
| SES-FR-004 | The system must set `SES-005` when the assessment is timed. |
| SES-FR-005 | The system must autosave draft work to `SES-010` where practical. |
| SES-FR-006 | The system must create one immutable Assessment Attempt per valid submitted session. |
| SES-FR-007 | The system must never overwrite a submitted Assessment Attempt. |

### 10.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| SES-AC-001 | A session cannot start when the Volunteer has reached five attempts for that assessment. |
| SES-AC-002 | A timed assessment displays and enforces a timer. |
| SES-AC-003 | Refreshing during a session restores the latest autosaved draft when supported. |
| SES-AC-004 | Submitting creates a new Attempt record and changes session status to `submitted`. |
| SES-AC-005 | Submitted Attempt fields cannot be edited through normal application flows. |

---

## 11. Mission 1 - Volunteer Readiness

### 11.1 Functional Behavior

Mission 1 collects readiness information from the Volunteer and calculates an initial readiness score. This mission is based on the Volunteer Readiness Google Form fields consolidated into the Data Dictionary.

Relevant field IDs:

- Volunteer identity: `VOL-002` through `VOL-006`.
- Readiness response: `RDY-001` through `RDY-010`.
- Assessment/session/attempt: `ASM-001` through `ASM-014`, `SES-001` through `SES-010`, `ATT-001` through `ATT-015`.

### 11.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| M1-FR-001 | The system must collect all required readiness fields. |
| M1-FR-002 | `RDY-003` must be required when `RDY-002` is true. |
| M1-FR-003 | `RDY-004` must accept only values from `1` to `5`. |
| M1-FR-004 | The system must calculate `RDY-009` after submission. |
| M1-FR-005 | The system may calculate `RDY-010` to guide feedback and admin review. |
| M1-FR-006 | The system must create an immutable Assessment Attempt after submission. |

### 11.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| M1-AC-001 | A Volunteer cannot submit Mission 1 without required readiness fields. |
| M1-AC-002 | A Volunteer who indicates data entry experience must provide a description. |
| M1-AC-003 | Excel proficiency outside `1` to `5` is rejected. |
| M1-AC-004 | A submitted readiness mission appears in attempt history. |

---

## 12. Mission 2 - Typing Assessment

### 12.1 Functional Behavior

Mission 2 measures typing speed and accuracy using a prompt and typed response.

Relevant field IDs:

- Typing fields: `TYP-001` through `TYP-006`.
- Attempt metrics: `ATT-006`, `ATT-010`, `ATT-011`.

### 12.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| M2-FR-001 | The system must present typing prompt text from `TYP-001`. |
| M2-FR-002 | The system must capture typed response in `TYP-002`. |
| M2-FR-003 | The system must calculate word count, words per minute, and character accuracy. |
| M2-FR-004 | The system must store typing errors or mismatch details when available. |
| M2-FR-005 | The system must score the attempt automatically. |

### 12.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| M2-AC-001 | The Volunteer can start a timed typing assessment. |
| M2-AC-002 | The typed response is captured exactly enough to score accuracy. |
| M2-AC-003 | The system calculates `TYP-004` and `TYP-005`. |
| M2-AC-004 | The attempt stores duration, score, accuracy, and pass/fail status. |

---

## 13. Mission 3 - CRM Data Entry Simulation

### 13.1 Functional Behavior

Mission 3 simulates the production Salesforce data entry workflow without being Salesforce. It must test whether a Volunteer can perform the real work required by Palau's Salesforce process.

Mandatory workflow:

1. Organization Registration.
2. Contact Registration.
3. Campaign Assignment.

Relevant field IDs:

- Organization: `ORG-001` through `ORG-027`.
- Contact: `CON-001` through `CON-037`.
- Campaign and Campaign Member: `CAM-001` through `CAM-007`.
- Church card source: `CPC-001` through `CPC-023`.
- Dataset: `DAT-001` through `DIT-006`.

### 13.2 Organization Registration

The system must present source data from a simulated Church Participation Card or dataset item and require the Volunteer to enter Organization fields.

Mandatory behaviors:

- `ORG-001` Account Name is required.
- `ORG-011` must reject negative values.
- `ORG-022` through `ORG-026` must reject negative values.
- Email and URL fields must validate when supplied.
- Address fields must preserve the card-derived source meaning.

### 13.3 Contact Registration

The system must require the Volunteer to create or enter a representative Contact linked to the Organization.

Mandatory behaviors:

- `CON-004` Last Name is required.
- `CON-005` must link the Contact to the Organization when the simulation requires affiliation.
- Email fields must validate when supplied.
- Phone fields must allow Ghana-style numbers with `+` and spaces.

### 13.4 Campaign Assignment

The system must require the Volunteer to assign the Contact to an active Campaign.

Mandatory behaviors:

- `CAM-004` Campaign is required.
- `CAM-005` Contact is required.
- `CAM-007` Status is required and defaults to `Sent` unless template rules specify otherwise.

### 13.5 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| M3-FR-001 | The CRM simulation must follow Organization, Contact, Campaign Assignment order. |
| M3-FR-002 | The simulation must use source datasets based on Church Participation Card fields. |
| M3-FR-003 | The simulation must validate required Salesforce-like fields. |
| M3-FR-004 | The simulation must score field accuracy against expected payloads from Dataset Items. |
| M3-FR-005 | The simulation must capture duration and accuracy metrics. |
| M3-FR-006 | The simulation must preserve Salesforce mappings for future integration. |
| M3-FR-007 | The simulation must not require live Salesforce access. |

### 13.6 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| M3-AC-001 | A Volunteer cannot complete the CRM simulation without creating required Organization data. |
| M3-AC-002 | A Volunteer cannot complete Contact Registration without required Last Name. |
| M3-AC-003 | A Volunteer cannot complete Campaign Assignment without Campaign, Contact, and Status. |
| M3-AC-004 | The system scores field-by-field accuracy against the expected dataset. |
| M3-AC-005 | The attempt stores submitted CRM payload, errors, score, accuracy, and duration. |

---

## 14. Mission 4 - Spreadsheet Simulation

### 14.1 Functional Behavior

Mission 4 tests whether the Volunteer can accurately enter or correct structured tabular data in a spreadsheet-like interface.

Relevant field IDs:

- Spreadsheet fields: `XLS-001` through `XLS-007`.
- Dataset fields: `DAT-001` through `DIT-006`.
- Attempt fields: `ATT-001` through `ATT-015`.

### 14.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| M4-FR-001 | The system must load a spreadsheet template or dataset. |
| M4-FR-002 | The system must present rows and columns for structured data entry. |
| M4-FR-003 | The system must capture submitted cell values. |
| M4-FR-004 | The system must compare submitted values to expected values. |
| M4-FR-005 | The system must calculate row and overall accuracy. |
| M4-FR-006 | The system must support timed completion when configured. |

### 14.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| M4-AC-001 | A Volunteer can enter data into spreadsheet-like rows and columns. |
| M4-AC-002 | The system identifies correct and incorrect cells. |
| M4-AC-003 | The attempt stores cell-level or row-level scoring details. |
| M4-AC-004 | The system calculates and stores spreadsheet accuracy. |

---

## 15. Mission 5 - Data Quality Challenge

### 15.1 Functional Behavior

Mission 5 tests whether the Volunteer can identify and correct data quality issues.

Relevant field IDs:

- Data Quality fields: `DQC-001` through `DQC-006`.
- Attempt fields: `ATT-001` through `ATT-015`.

### 15.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| M5-FR-001 | The system must present data quality challenge items. |
| M5-FR-002 | The system must ask the Volunteer to identify or correct erroneous values. |
| M5-FR-003 | The system must classify or store error types using `DQC-005`. |
| M5-FR-004 | The system must compare submitted corrections to expected corrections. |
| M5-FR-005 | The system must calculate challenge accuracy and score. |

### 15.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| M5-AC-001 | A Volunteer can submit corrections for presented data issues. |
| M5-AC-002 | The system distinguishes correct from incorrect corrections. |
| M5-AC-003 | The attempt stores submitted corrections, expected corrections, score, and error details. |

---

## 16. Automatic Scoring

### 16.1 Functional Behavior

After each assessment submission, the system must automatically score the attempt according to the assessment's scoring rules.

Relevant fields:

- Assessment rules: `ASM-011`, `ASM-012`, `ASM-013`.
- Attempt scoring: `ATT-008` through `ATT-014`.

### 16.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| SCO-FR-001 | The scoring engine must run immediately after valid submission. |
| SCO-FR-002 | The scoring engine must calculate raw score and normalized score. |
| SCO-FR-003 | The scoring engine must calculate accuracy for missions where accuracy applies. |
| SCO-FR-004 | The scoring engine must set `ATT-012` based on the configured passing score. |
| SCO-FR-005 | The scoring engine must store field-level or item-level errors where available. |
| SCO-FR-006 | Scoring must be reproducible from stored attempt data and scoring rules. |

### 16.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| SCO-AC-001 | Every submitted assessment attempt receives a score. |
| SCO-AC-002 | A passing automatic score does not by itself qualify the Volunteer. |
| SCO-AC-003 | Error details are available for review where the assessment type supports them. |

---

## 17. Qualification and Admin Review

### 17.1 Functional Behavior

Qualification is not automatic. A Volunteer becomes qualified only when:

1. Required assessments are completed.
2. Automatic scoring produces pass status according to assessment rules.
3. An Admin approves the Volunteer.

Relevant fields:

- Volunteer status: `VOL-008`.
- Admin review: `REV-001` through `REV-007`.
- Attempt scoring: `ATT-008` through `ATT-014`.

### 17.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| QLF-FR-001 | The system must identify Volunteers eligible for Admin review after automatic pass conditions are met. |
| QLF-FR-002 | The system must display assessment history and scores to Admin reviewers. |
| QLF-FR-003 | Only Admin users may issue final qualification approval. |
| QLF-FR-004 | Admin Assistants may monitor progress but cannot approve final qualification. |
| QLF-FR-005 | Rejection must support or require a reason using `REV-007`. |
| QLF-FR-006 | Approval must unlock training by updating `VOL-009`. |

### 17.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| QLF-AC-001 | A Volunteer with automatic pass appears in the Admin review queue. |
| QLF-AC-002 | An Admin can approve or reject a Volunteer. |
| QLF-AC-003 | An Admin Assistant cannot approve a Volunteer. |
| QLF-AC-004 | Qualified Volunteers receive training access. |
| QLF-AC-005 | Rejected Volunteers do not receive training access. |

---

## 18. Training Workflow

### 18.1 Functional Behavior

Training unlocks only after qualification. Training prepares qualified Volunteers for production Salesforce work.

Relevant fields:

- Volunteer training status: `VOL-009`.
- Training fields: `TRN-001` through `TRN-013`.

### 18.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| TRN-FR-001 | The system must keep training locked until the Volunteer is qualified. |
| TRN-FR-002 | The system must display available training modules after qualification. |
| TRN-FR-003 | The system must track module start and completion. |
| TRN-FR-004 | The system must support live training session attendance where required. |
| TRN-FR-005 | Training completion must be required before certificate issue. |
| TRN-FR-006 | Admins and authorized Admin Assistants may upload or manage training materials. |

### 18.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| TRN-AC-001 | An unqualified Volunteer cannot access training content. |
| TRN-AC-002 | A qualified Volunteer can access assigned training modules. |
| TRN-AC-003 | Training progress is saved by module. |
| TRN-AC-004 | Training completion updates the Volunteer certification eligibility state. |

---

## 19. Certification Workflow

### 19.1 Functional Behavior

Certificates are issued only after qualification and training completion. Certification is the final step before the Volunteer is marked ready for live Salesforce.

Relevant fields:

- Volunteer status: `VOL-010`, `VOL-011`.
- Certificate fields: `CRT-001` through `CRT-008`.

### 19.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| CRT-FR-001 | The system must block certificate issue before training completion. |
| CRT-FR-002 | Only Admin users may issue certificates. |
| CRT-FR-003 | The system must generate a unique certificate number. |
| CRT-FR-004 | The system must provide certificate download when issued. |
| CRT-FR-005 | The system must support certificate revocation by Admin. |
| CRT-FR-006 | The system must set `VOL-011` to true only after certificate issue. |

### 19.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| CRT-AC-001 | Certificate issue is blocked for unqualified Volunteers. |
| CRT-AC-002 | Certificate issue is blocked before training completion. |
| CRT-AC-003 | Admin Assistants cannot issue certificates. |
| CRT-AC-004 | Issued certificates are downloadable. |
| CRT-AC-005 | A certified Volunteer is marked ready for live Salesforce. |

---

## 20. Admin Portal

### 20.1 Functional Behavior

The Admin Portal must allow operational management of Volunteers, assessments, templates, datasets, training, certifications, and analytics without developer dependency.

### 20.2 Admin Functional Requirements

| Requirement ID | Requirement |
|---|---|
| ADM-FR-001 | Admins must be able to view and search Volunteers. |
| ADM-FR-002 | Admins must be able to view assessment history and attempt details. |
| ADM-FR-003 | Admins must be able to approve or reject qualification. |
| ADM-FR-004 | Admins must be able to manage assessments. |
| ADM-FR-005 | Admins must be able to manage templates and template versions. |
| ADM-FR-006 | Admins must be able to manage datasets and dataset items. |
| ADM-FR-007 | Admins must be able to manage training modules and live sessions. |
| ADM-FR-008 | Admins must be able to issue and revoke certificates. |
| ADM-FR-009 | Admins must be able to view analytics. |
| ADM-FR-010 | Admins must be able to view audit logs for critical actions. |

### 20.3 Admin Assistant Functional Requirements

| Requirement ID | Requirement |
|---|---|
| ADA-FR-001 | Admin Assistants may monitor Volunteer progress. |
| ADA-FR-002 | Admin Assistants may upload training materials if permitted. |
| ADA-FR-003 | Admin Assistants may assist with datasets and templates. |
| ADA-FR-004 | Admin Assistants may generate reports. |
| ADA-FR-005 | Admin Assistants must not approve final qualification. |
| ADA-FR-006 | Admin Assistants must not issue or revoke certificates. |
| ADA-FR-007 | Admin Assistants must not change system settings. |

### 20.4 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| ADM-AC-001 | Admins can see Volunteers by status and progress. |
| ADM-AC-002 | Admins can review immutable attempt details. |
| ADM-AC-003 | Admin-only actions are hidden or disabled for Admin Assistants. |
| ADM-AC-004 | Unauthorized Admin Assistant approval attempts are blocked and audited. |

---

## 21. Template Management

### 21.1 Functional Behavior

Templates define assessment structure, sections, fields, validation, mapping, versioning, and publishing.

Relevant fields:

- Template: `TPL-001` through `TPL-011`.
- Section and fields: `TSC-001` through `TFL-012`.

### 21.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| TPL-FR-001 | Authorized users must be able to create templates. |
| TPL-FR-002 | Authorized users must be able to edit draft templates. |
| TPL-FR-003 | Authorized users must be able to duplicate templates. |
| TPL-FR-004 | Authorized users must be able to archive templates. |
| TPL-FR-005 | Authorized users must be able to preview templates. |
| TPL-FR-006 | Authorized users must be able to publish templates. |
| TPL-FR-007 | Publishing must increment or preserve version behavior according to `TPL-005`. |
| TPL-FR-008 | Published templates must not be mutated in place. |
| TPL-FR-009 | Templates must store mappings to Salesforce, Excel, and internal database fields where applicable. |

### 21.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| TPL-AC-001 | A draft template can be edited. |
| TPL-AC-002 | A published template cannot be edited in place. |
| TPL-AC-003 | Editing a published template creates a new draft version. |
| TPL-AC-004 | Archived templates cannot be selected for new live assessments. |
| TPL-AC-005 | Template mappings can reference Data Dictionary field IDs. |

---

## 22. Dataset Management

### 22.1 Functional Behavior

Datasets provide simulated records, card data, expected answers, spreadsheet rows, typing prompts, and data quality challenges.

Relevant fields:

- Dataset: `DAT-001` through `DAT-006`.
- Dataset Item: `DIT-001` through `DIT-006`.

### 22.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| DAT-FR-001 | Authorized users must be able to create datasets. |
| DAT-FR-002 | Authorized users must be able to add dataset items. |
| DAT-FR-003 | Dataset items must include source payload and expected payload. |
| DAT-FR-004 | Published datasets used by completed attempts must remain available for audit. |
| DAT-FR-005 | Archived datasets must not be assigned to new assessments unless explicitly reactivated. |

### 22.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| DAT-AC-001 | A CRM dataset can store Church Card source fields and expected CRM payloads. |
| DAT-AC-002 | A spreadsheet dataset can store expected row and cell values. |
| DAT-AC-003 | Completed attempts retain access to the dataset item used for scoring review. |

---

## 23. Gamification

### 23.1 Functional Behavior

Gamification must improve engagement without compromising assessment integrity.

Relevant fields:

- Gamification: `GAM-001` through `GAM-004`.
- Badge: `BAD-001` through `BAD-007`.

### 23.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| GAM-FR-001 | The system must award XP for configured mission and milestone events. |
| GAM-FR-002 | The system may award badges for achievements. |
| GAM-FR-003 | Gamification rewards must not override scoring, qualification, training, or certification rules. |
| GAM-FR-004 | Volunteer dashboards may show XP, badges, rank, progress bars, and milestone celebrations. |

### 23.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| GAM-AC-001 | Completing a mission can award configured XP. |
| GAM-AC-002 | Badge awards are recorded with timestamp and reason. |
| GAM-AC-003 | A gamification reward cannot qualify a Volunteer by itself. |

---

## 24. Analytics

### 24.1 Functional Behavior

Analytics must help Admins evaluate onboarding performance, Volunteer readiness, assessment quality, and training/certification progress.

Relevant fields:

- Analytics: `ANA-001` through `ANA-007`.

### 24.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| ANA-FR-001 | The system must calculate Volunteer registration count. |
| ANA-FR-002 | The system must calculate assessment completion rate. |
| ANA-FR-003 | The system must calculate mission pass rates. |
| ANA-FR-004 | The system must calculate average accuracy. |
| ANA-FR-005 | The system must calculate average duration. |
| ANA-FR-006 | The system must calculate qualification rate. |
| ANA-FR-007 | The system must calculate training completion rate. |
| ANA-FR-008 | The system must calculate issued certificate count. |

### 24.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| ANA-AC-001 | Admin users can view core metrics. |
| ANA-AC-002 | Metrics are computed from stored system records rather than manual entry. |
| ANA-AC-003 | Admin Assistants can view analytics if granted permission but cannot change qualification or certification outcomes. |

---

## 25. Notifications

### 25.1 Functional Behavior

The system must notify users of important workflow events.

Relevant fields:

- Notifications: `NOT-001` through `NOT-006`.

### 25.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NOT-FR-001 | The system must notify Volunteers when assessment results are available. |
| NOT-FR-002 | The system must notify Admins when a Volunteer is ready for review. |
| NOT-FR-003 | The system must notify Volunteers when training is unlocked. |
| NOT-FR-004 | The system must notify Volunteers when a certificate is issued. |
| NOT-FR-005 | Notifications must support read/unread state. |

### 25.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| NOT-AC-001 | A Volunteer receives a notification after assessment submission and scoring. |
| NOT-AC-002 | Admins receive or can see review-ready Volunteers. |
| NOT-AC-003 | Training unlock creates a Volunteer-facing notification. |
| NOT-AC-004 | Certificate issue creates a Volunteer-facing notification. |

---

## 26. Audit Logging

### 26.1 Functional Behavior

Critical actions must create immutable audit records.

Relevant fields:

- Audit Log: `AUD-001` through `AUD-008`.

### 26.2 Functional Requirements

| Requirement ID | Requirement |
|---|---|
| AUD-FR-001 | The system must audit Admin approval and rejection. |
| AUD-FR-002 | The system must audit certificate issue, revocation, and reissue. |
| AUD-FR-003 | The system must audit template publish, archive, duplicate, and version creation. |
| AUD-FR-004 | The system must audit dataset publish and archive. |
| AUD-FR-005 | The system must audit assessment attempt submission. |
| AUD-FR-006 | The system must audit role changes and critical user status changes. |
| AUD-FR-007 | Audit records must not be editable through normal application flows. |

### 26.3 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AUD-AC-001 | Admin approval creates an audit record. |
| AUD-AC-002 | Certificate issue creates an audit record. |
| AUD-AC-003 | Template publish creates an audit record. |
| AUD-AC-004 | Attempt submission creates an audit record. |
| AUD-AC-005 | Audit records are append-only. |

---

## 27. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | DEAP is an assessment, training, and certification platform, not Salesforce. |
| BR-002 | Business workflows must not be changed without approval. |
| BR-003 | Assessment order is mandatory: Readiness, Typing, CRM Simulation, Spreadsheet Simulation, Data Quality Challenge. |
| BR-004 | Maximum assessment attempts per assessment is `5`. |
| BR-005 | Assessment attempts are immutable after submission. |
| BR-006 | Assessment data must never be overwritten. |
| BR-007 | Qualification requires automatic pass plus Admin approval. |
| BR-008 | Training unlocks only after qualification. |
| BR-009 | Certificates are issued only after training completion. |
| BR-010 | Admin Assistants cannot issue final approvals or certifications. |
| BR-011 | Templates must support versioning. |
| BR-012 | Published templates must not be edited in place. |
| BR-013 | Dataset items used by submitted attempts must remain available for audit. |
| BR-014 | CRM Simulation must preserve Organization, Contact, Campaign Assignment workflow. |
| BR-015 | All critical actions must be audited. |

---

## 28. Functional Requirements Summary

| Requirement ID | Requirement |
|---|---|
| FRS-001 | The system must support role-based login and dashboards. |
| FRS-002 | The system must guide Volunteers through the approved five-mission sequence. |
| FRS-003 | The system must create Assessment Sessions for in-progress work. |
| FRS-004 | The system must create immutable Assessment Attempts on submission. |
| FRS-005 | The system must autoscore assessments. |
| FRS-006 | The system must enforce attempt limits. |
| FRS-007 | The system must support Admin review and final qualification. |
| FRS-008 | The system must unlock training only after qualification. |
| FRS-009 | The system must issue certificates only after training completion. |
| FRS-010 | The system must support Admin Portal operations. |
| FRS-011 | The system must support template creation, editing, duplication, archive, preview, versioning, and publishing. |
| FRS-012 | The system must support dataset creation and audit-preserving historical dataset access. |
| FRS-013 | The system must support gamification without altering assessment integrity. |
| FRS-014 | The system must support analytics. |
| FRS-015 | The system must support notifications. |
| FRS-016 | The system must support audit logging. |

---

## 29. Non-Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NFR-001 | The application must be responsive across desktop, tablet, and mobile devices. |
| NFR-002 | Assessment submissions must be durable and protected against accidental loss. |
| NFR-003 | Forms must be keyboard accessible. |
| NFR-004 | Interactive controls must have accessible labels. |
| NFR-005 | Validation errors must be field-specific and understandable. |
| NFR-006 | Scoring must be deterministic and reproducible. |
| NFR-007 | Role permissions must be enforced on the server side or trusted backend layer, not only in the UI. |
| NFR-008 | Sensitive Volunteer and contact data must be protected. |
| NFR-009 | Audit logs must be append-only. |
| NFR-010 | The architecture must support future Salesforce API integration without redesigning the qualification workflow. |
| NFR-011 | AI-generated code must include tests for business rules, permissions, validation, scoring, and workflow gates. |

---

## 30. Edge Cases

| Edge Case ID | Scenario | Required Handling |
|---|---|---|
| EC-001 | Volunteer refreshes during assessment. | Restore autosaved session where supported. |
| EC-002 | Volunteer closes browser during timed assessment. | Preserve session state and enforce timer policy on return. |
| EC-003 | Volunteer submits after expiration. | Apply timeout rule; do not silently accept as normal submission. |
| EC-004 | Volunteer reaches five attempts. | Block additional attempts and show clear guidance. |
| EC-005 | Volunteer attempts mission out of order. | Block and route to next valid mission. |
| EC-006 | Admin Assistant attempts final approval. | Block action and create audit record. |
| EC-007 | Admin Assistant attempts certificate issue. | Block action and create audit record. |
| EC-008 | Admin tries to edit submitted attempt answers. | Block mutation; allow append-only review notes if supported. |
| EC-009 | Published template needs change. | Create a new draft version. |
| EC-010 | Dataset used by an attempt is archived. | Preserve historical dataset access for scoring review. |
| EC-011 | CRM source card has missing optional fields. | Allow blank optional values and score according to template rules. |
| EC-012 | CRM source card has unreadable required field. | Allow uncertainty marker if template supports it; otherwise require best effort and score accordingly. |
| EC-013 | Duplicate Organization is entered. | Warn or block according to duplicate rules; never silently merge. |
| EC-014 | Required lookup is missing. | Block submission with field-level error. |
| EC-015 | Email format is invalid. | Block affected form submission with field-level error. |
| EC-016 | Negative quantity is entered. | Reject value. |
| EC-017 | Training URL is missing for a module. | Admin view must flag incomplete content before publishing if content is required. |
| EC-018 | Certificate is revoked after issue. | Update certificate status and ready-for-Salesforce status according to approved policy. |
| EC-019 | User role changes while logged in. | Enforce new permissions on next protected action at minimum. |
| EC-020 | Network interruption occurs during autosave. | Show save status and retry when practical. |

---

## 31. Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AC-001 | `04_Functional_Specification.md` exists in the repository root. |
| AC-002 | The document includes metadata, document ID, version, dependencies, business rules, functional requirements, non-functional requirements, edge cases, acceptance criteria, and AI implementation guidance. |
| AC-003 | The document references `03_Data_Dictionary.md` as the canonical field source. |
| AC-004 | The document preserves approved assessment sequence and qualification workflow. |
| AC-005 | The document defines Volunteer, Admin, and Admin Assistant functional behavior. |
| AC-006 | The document defines all five mission workflows. |
| AC-007 | The document defines assessment session and immutable attempt behavior. |
| AC-008 | The document defines automatic scoring, Admin review, training, and certification behavior. |
| AC-009 | The document defines Admin Portal, template, dataset, gamification, analytics, notification, and audit behavior. |
| AC-010 | The document clearly separates mandatory requirements from AI creative freedom. |
| AC-011 | The document is copyable Markdown and implementation-ready for AI coding platforms. |

---

## 32. AI Implementation Guidance

### 32.1 General Guidance

AI coding platforms must implement behavior from this document while using field definitions from `03_Data_Dictionary.md`.

Mandatory implementation posture:

- Treat the repository as source of truth.
- Do not invent new workflow order.
- Do not skip Admin approval.
- Do not unlock training early.
- Do not issue certificates automatically.
- Do not mutate submitted attempts.
- Do not mutate published templates in place.
- Do not give Admin Assistants Admin-only powers.

### 32.2 Suggested Module Boundaries

AI tools may organize code around these functional modules:

| Module | Responsibility |
|---|---|
| `auth` | Registration, login, role-based routing. |
| `volunteers` | Volunteer profile, dashboard, status transitions. |
| `assessments` | Assessment definitions, sessions, attempts, workflow gating. |
| `assessment-engine` | Validation, scoring orchestration, attempt creation. |
| `crm-simulation` | Organization, Contact, Campaign Assignment simulation. |
| `spreadsheet-simulation` | Spreadsheet-like data entry and scoring. |
| `quality-challenge` | Data correction challenge behavior. |
| `templates` | Template lifecycle and field mapping. |
| `datasets` | Dataset lifecycle and expected payloads. |
| `admin` | Admin Portal and review workflows. |
| `training` | Training module access and progress. |
| `certification` | Certificate issue, download, revoke. |
| `gamification` | XP, badges, ranks, milestones. |
| `analytics` | Metrics and dashboards. |
| `notifications` | User and admin notifications. |
| `audit` | Append-only audit logging. |

### 32.3 Testing Guidance

Generated implementations should include automated tests for:

- Volunteer registration and role routing.
- Assessment mission order.
- Attempt limit of `5`.
- Timer expiration behavior.
- Autosave and resume behavior.
- Assessment Attempt immutability.
- Mission 1 conditional readiness validation.
- Mission 2 typing score calculation.
- Mission 3 CRM required fields and workflow order.
- Mission 4 spreadsheet cell scoring.
- Mission 5 data quality correction scoring.
- Automatic pass does not equal qualification.
- Admin approval unlocks training.
- Admin Assistant approval is blocked.
- Training completion gates certification.
- Admin Assistant certificate issue is blocked.
- Published template edits create new version.
- Dataset items remain available after attempt submission.
- Audit records are created for critical actions.

### 32.4 Creative Freedom Guidance

AI tools may improve:

- Empty states.
- Loading states.
- Error copy.
- Responsive interactions.
- Keyboard shortcuts.
- Dashboard charts.
- Gamification celebration moments.
- Admin table filters.
- Accessibility behavior.
- Code architecture.

AI tools must not improve by changing:

- Mission order.
- Qualification conditions.
- Attempt limits.
- Admin/Admin Assistant permissions.
- Training unlock rule.
- Certification rule.
- Field meanings from the Data Dictionary.

---

## 33. Change Control

Any functional change that alters workflow order, role permissions, attempt limits, qualification logic, training unlock, certification, template versioning, or assessment immutability must be approved and reflected in this document before implementation.

| Version | Date | Change Summary | Author |
|---|---|---|---|
| 1.0 | 2026-07-09 | Initial implementation-ready Functional Specification created from approved DEAP source documents and `03_Data_Dictionary.md`. | Codex |

