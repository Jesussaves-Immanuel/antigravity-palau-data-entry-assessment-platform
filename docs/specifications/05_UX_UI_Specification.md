# DEAP - UX/UI Specification

**Document ID:** DUI-001  
**Version:** 1.0  
**Status:** Draft for Implementation  
**Project:** Palau Data Entry Assessment Platform (DEAP)  
**Repository:** DEAP Repository v1.0  
**Created:** 2026-07-09  
**Owner:** Palau DEAP Product Team  
**Primary Audience:** AI coding platforms, UX designers, UI engineers, frontend developers, QA engineers, product engineers

---

## 1. Purpose

This document defines the user experience and user interface requirements for DEAP. It translates the approved domain model, data dictionary, and functional specification into implementation-ready screens, navigation, interaction states, responsive behavior, accessibility requirements, and AI build guidance.

This document must not redesign approved product decisions. It must preserve the required DEAP workflows while giving AI coding tools enough freedom to create a polished, modern, responsive interface.

---

## 2. Dependencies

| Dependency | Document / Source | Usage |
|---|---|---|
| DEP-001 | `00_Project_Charter_v1.0.md` | Defines approved roles, workflow, assessment order, qualification rules, training rules, certification rules, gamification, and AI boundaries. |
| DEP-002 | `01_Requirements_Consolidation.md` | Defines mission sequence, readiness fields, CRM workflow, template engine requirements, assessment framework, and qualification rules. |
| DEP-003 | `02_Domain_Model.md` | Defines approved entities and relationships that UI screens must represent. |
| DEP-004 | `03_Data_Dictionary.md` | Canonical source for field IDs, field names, validation rules, and mappings. |
| DEP-005 | `04_Functional_Specification.md` | Canonical source for application behavior and workflow logic. |
| DEP-006 | `DEAP_Project_Handover_Pack.md` | Defines product constitution, engineering direction, and UX/AI collaboration boundaries. |
| DEP-007 | `Full Salesforce Study phase 1-7_Google_ai_studio_code.md` | Defines Salesforce-inspired workflow, screen sequence, form grouping, keyboard behavior, validation behavior, and responsive form guidance for CRM simulation. |
| DEP-008 | `church participation form-ghana-final - fed to Ai.docx` | Defines source-card fields and real-world data-entry material used by the CRM Simulation experience. |
| DEP-009 | `Google forms link.txt` | External Volunteer Readiness form reference. Field definitions are consolidated in `03_Data_Dictionary.md`. |

---

## 3. Scope

### 3.1 In Scope

- Global app shell.
- Public entry screens.
- Authentication screens.
- Volunteer dashboard.
- Mission journey screen.
- Assessment start, active session, autosave, timer, submission, and result screens.
- Mission 1 Volunteer Readiness UI.
- Mission 2 Typing Assessment UI.
- Mission 3 CRM Data Entry Simulation UI.
- Mission 4 Spreadsheet Simulation UI.
- Mission 5 Data Quality Challenge UI.
- Training UI.
- Certification UI.
- Admin Portal UI.
- Admin Assistant UI restrictions.
- Template management UI.
- Dataset management UI.
- Analytics UI.
- Notification UI.
- Audit Log UI.
- Empty, loading, success, warning, error, locked, expired, and read-only states.
- Responsive behavior.
- Accessibility behavior.
- AI implementation guidance.

### 3.2 Out of Scope

- Final visual identity, exact color palette, typography scale, icon set, and design tokens. These belong in `06_Design_System.md`.
- Physical database tables. These belong in `07_Database_Design.md`.
- API endpoint contracts. These belong in `08_API_Specification.md`.
- Detailed scoring logic. This belongs in `09_Assessment_Engine.md`.
- Detailed template engine internals. These belong in `10_Template_Engine.md`.
- Production Salesforce UI cloning. DEAP simulates Salesforce workflow but is not Salesforce and must not be a Salesforce clone.

---

## 4. Mandatory Requirements vs AI Creative Freedom

### 4.1 Mandatory Requirements

AI coding tools must preserve:

- Approved assessment order.
- Role-specific access boundaries.
- Qualification workflow.
- Training unlock rule.
- Certification rule.
- Attempt limit and attempt history visibility.
- Assessment Session vs Assessment Attempt distinction.
- CRM Simulation workflow:
  1. Organization Registration
  2. Contact Registration
  3. Campaign Assignment
- Template versioning behavior.
- Dataset audit preservation behavior.
- Field IDs and field meanings from `03_Data_Dictionary.md`.
- Functional behavior from `04_Functional_Specification.md`.
- Accessibility and responsive requirements in this document.

### 4.2 AI Creative Freedom

AI coding tools may choose:

- Visual styling, subject to future design system alignment.
- Layout refinements that preserve required content and order.
- Animation and microinteraction details.
- Gamification presentation style.
- Empty-state illustration style.
- Chart types for analytics where metric meaning is preserved.
- Icon library.
- Component implementation details.
- Copy tone for non-regulatory helper text.
- Form grouping refinements when field IDs and required workflows remain intact.

AI must not improve the UI by removing required steps, hiding mandatory information, changing business logic, or weakening role restrictions.

---

## 5. UX Principles

| Principle ID | Principle | Implementation Meaning |
|---|---|---|
| UX-001 | Accuracy before speed. | UI must make correct data entry easier than fast-but-careless entry. |
| UX-002 | Realistic simulation without cloning Salesforce. | CRM workflows should feel like real data-entry work while using DEAP's own clean interface. |
| UX-003 | Guided progression. | Volunteers should always know the next required step. |
| UX-004 | Transparent status. | Attempt count, autosave status, timers, locked states, scores, and review status must be visible when relevant. |
| UX-005 | Admins manage content without developers. | Admin UI must make templates, datasets, training, and reviews manageable. |
| UX-006 | Mobile-first responsiveness. | All volunteer workflows must work on phone, tablet, and desktop. |
| UX-007 | Keyboard-friendly data entry. | High-density forms must support efficient tab order, lookup navigation, and keyboard submission. |
| UX-008 | Accessibility by default. | Interactive elements must be perceivable, operable, understandable, and robust. |
| UX-009 | Assessment integrity. | UI must not reveal answers, allow editing immutable attempts, or confuse practice/training with scoring. |

---

## 6. Information Architecture

### 6.1 Top-Level Application Areas

| Area | Primary Users | Purpose |
|---|---|---|
| Public Entry | All users | Landing, sign up, login. |
| Volunteer Workspace | Volunteers | Mission progress, assessments, feedback, training, certification. |
| Admin Portal | Admins | Review, approve, certify, manage content, view analytics and audit logs. |
| Admin Assistant Workspace | Admin Assistants | Monitor progress, support templates/datasets/training, generate reports without final approval powers. |

### 6.2 Route Inventory

Route names are recommended and may be adapted by implementation frameworks.

| Route ID | Recommended Route | Screen | Roles | Required Behavior |
|---|---|---|---|---|
| RTE-001 | `/` | Public Landing | Public | Entry point to sign up and login. |
| RTE-002 | `/signup` | Volunteer Sign Up | Public | Creates Volunteer user and profile. |
| RTE-003 | `/login` | Login | Public | Authenticates all roles. |
| RTE-004 | `/volunteer` | Volunteer Dashboard | Volunteer | Shows mission status, next action, attempts, training, certification, gamification. |
| RTE-005 | `/volunteer/mission/:assessmentCode/start` | Mission Start | Volunteer | Shows instructions, requirements, attempt count, timer notice, start action. |
| RTE-006 | `/volunteer/mission/:assessmentCode/session/:sessionId` | Active Assessment Session | Volunteer | Runs mission UI with timer, autosave, validation, submit action. |
| RTE-007 | `/volunteer/attempt/:attemptId/result` | Attempt Result | Volunteer | Shows score, feedback, retry availability, next step. |
| RTE-008 | `/volunteer/training` | Training Home | Volunteer | Locked until qualification; shows modules after unlock. |
| RTE-009 | `/volunteer/certificate` | Certificate | Volunteer | Shows certificate status and download when issued. |
| RTE-010 | `/admin` | Admin Dashboard | Admin | Shows queues, metrics, operational status. |
| RTE-011 | `/admin/volunteers` | Volunteer Management | Admin / Admin Assistant | Search, filter, inspect progress. |
| RTE-012 | `/admin/volunteers/:volunteerId` | Volunteer Detail | Admin / Admin Assistant | Assessment history, review status, training, certification. |
| RTE-013 | `/admin/reviews` | Review Queue | Admin | Final qualification decisions. |
| RTE-014 | `/admin/templates` | Template Management | Admin / Admin Assistant | Create, edit, duplicate, archive, preview, publish, version. |
| RTE-015 | `/admin/datasets` | Dataset Management | Admin / Admin Assistant | Create, edit, publish, archive dataset content. |
| RTE-016 | `/admin/training` | Training Management | Admin / Admin Assistant | Manage training modules and live sessions. |
| RTE-017 | `/admin/certificates` | Certification Management | Admin | Issue and revoke certificates. |
| RTE-018 | `/admin/analytics` | Analytics | Admin / Admin Assistant | View metrics and charts. |
| RTE-019 | `/admin/audit` | Audit Log | Admin | View append-only critical action records. |
| RTE-020 | `/assistant` | Admin Assistant Dashboard | Admin Assistant | Restricted operational dashboard. |

---

## 7. Global App Shell

### 7.1 Desktop Shell

The desktop shell must include:

- Persistent top header with product name, current user, role, notifications, and account menu.
- Left or top navigation depending implementation style.
- Main content area.
- Clear page title and contextual actions.
- Notification access.
- Role-sensitive navigation items.

### 7.2 Mobile Shell

The mobile shell must include:

- Compact header.
- Accessible navigation menu.
- Sticky mission/action footer where workflows require a primary action.
- Single-column content layout.
- Touch targets at least `44px` high.

### 7.3 Global Shell Requirements

| Requirement ID | Requirement |
|---|---|
| SHELL-FR-001 | Navigation must only expose destinations available to the user's role. |
| SHELL-FR-002 | Protected screens must enforce permission server-side or in trusted backend logic, not only by hiding UI. |
| SHELL-FR-003 | The app shell must show unread notification state. |
| SHELL-FR-004 | The app shell must support mobile and desktop layouts. |
| SHELL-FR-005 | The app shell must preserve assessment focus by minimizing distracting navigation during active timed sessions. |

---

## 8. Public Entry and Authentication Screens

### 8.1 Public Landing Screen

Purpose: Introduce DEAP as the volunteer data-entry assessment platform and route users to sign up or login.

Mandatory UI elements:

- Product name: Palau Data Entry Assessment Platform or DEAP.
- Short purpose statement.
- Primary action: Sign Up.
- Secondary action: Login.
- No complex marketing flow that delays assessment entry.

AI creative freedom:

- Hero composition.
- Imagery or visual treatment.
- Microcopy.
- Motion.

### 8.2 Sign Up Screen

Mandatory fields:

- `VOL-002` Full Name.
- `VOL-003` Phone Number.
- `VOL-004` Email Address.
- Authentication credential fields according to implementation approach.

Mandatory behavior:

- Field-level validation.
- Clear submit disabled/loading state.
- Successful registration routes to Volunteer Dashboard.

### 8.3 Login Screen

Mandatory UI elements:

- Email input.
- Authentication credential input or provider flow.
- Login action.
- Error state for invalid credentials.
- Link to sign up for Volunteers.

Acceptance:

- Volunteer routes to Volunteer Dashboard.
- Admin routes to Admin Dashboard.
- Admin Assistant routes to Admin Assistant Dashboard.

---

## 9. Volunteer Dashboard UI

### 9.1 Purpose

The Volunteer Dashboard is the central mission control screen for applicants. It must make progress, next action, attempts, qualification, training, and certification status immediately understandable.

### 9.2 Required Sections

| Section | Content | Field / Spec References |
|---|---|---|
| Status Summary | Registration, qualification, training, certification, ready-for-Salesforce status. | `VOL-007` through `VOL-011` |
| Mission Progress | Ordered mission list with current state. | `ASM-004`, `ATT-004`, DFS workflow |
| Next Action | One clear primary action based on workflow state. | DFS canonical workflow |
| Attempts | Attempt count and remaining attempts by mission. | `ASM-007`, `ATT-004` |
| Latest Feedback | Most recent score and feedback when available. | `ATT-009`, `ATT-013`, `ATT-014` |
| Gamification | XP, badges, rank, progress indicators. | `GAM-001` through `BAD-007` |
| Training | Locked/unlocked training entry. | `VOL-009`, `TRN-001` through `TRN-013` |
| Certificate | Eligibility, issued status, download action. | `VOL-010`, `CRT-001` through `CRT-008` |

### 9.3 Mission Status Visual States

| State | UI Meaning | Required Behavior |
|---|---|---|
| Locked | Mission cannot be started yet. | Show lock state and prerequisite. |
| Available | Mission can be started. | Show primary start action. |
| In Progress | Active session exists. | Show resume action if allowed. |
| Submitted | Attempt submitted and scoring pending or complete. | Show result/review state. |
| Passed | Automatic pass achieved. | Show completion state. |
| Failed | Attempt failed but retries remain. | Show retry action and attempts left. |
| Exhausted | Five attempts used. | Disable retry and show admin guidance. |

### 9.4 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| VUX-AC-001 | A new Volunteer sees Mission 1 as the first available mission. |
| VUX-AC-002 | Locked missions show why they are locked. |
| VUX-AC-003 | Attempt count is visible before starting or retrying a mission. |
| VUX-AC-004 | Training entry remains visually locked until qualification. |
| VUX-AC-005 | Certificate action appears only when certificate is issued. |

---

## 10. Mission Start Screen

### 10.1 Purpose

The Mission Start screen prepares the Volunteer before a timed or scored assessment begins.

### 10.2 Required UI Elements

- Mission title and sequence number.
- Assessment purpose.
- Instructions from `ASM-005`.
- Time limit from `ASM-006` when applicable.
- Attempts used and remaining from `ASM-007` and `ATT-004`.
- Passing requirement summary.
- Device/readiness warning when relevant.
- Primary action: Start Mission.
- Secondary action: Return to Dashboard.

### 10.3 Mandatory Behavior

- Do not start timer until Volunteer activates Start Mission.
- Check eligibility and attempt limit before creating session.
- If attempt limit is exhausted, replace Start Mission with disabled state and guidance.

---

## 11. Active Assessment Session UI

### 11.1 Global Assessment Header

Every active assessment screen must include:

- Mission name.
- Timer when applicable.
- Autosave status.
- Attempt number.
- Progress indicator for multi-step missions.
- Submit action.
- Exit/pause action only if supported by assessment policy.

### 11.2 Autosave States

| State | UI Copy Meaning | Required Behavior |
|---|---|---|
| Saving | Draft is being saved. | Show non-blocking status. |
| Saved | Draft saved successfully. | Show timestamp or simple confirmation. |
| Offline / Retry | Save failed or network is unavailable. | Warn user and retry when practical. |
| Not Saved | Current work differs from saved draft. | Prevent accidental navigation if data loss risk exists. |

### 11.3 Submission States

| State | Required UI Behavior |
|---|---|
| Ready | Submit action enabled when required validations pass. |
| Blocked | Submit disabled or opens field-level validation summary. |
| Submitting | Disable duplicate submission and show progress. |
| Submitted | Route to result or pending state. |
| Expired | Apply timeout policy and communicate next action. |

### 11.4 Required Interaction Behavior

- Required field errors must appear at field location and in a summary when many errors exist.
- Timed assessment screens must keep timer visible.
- Active timed assessment UI should reduce non-assessment distractions.
- Browser refresh should restore draft when session resume is available.
- Navigation away from unsaved work must warn the user.

---

## 12. Mission 1 - Volunteer Readiness UI

### 12.1 Screen Purpose

Collect Volunteer readiness data based on the Google Form-derived fields and prepare the Volunteer for the remaining assessment journey.

### 12.2 Required Form Sections

| Section | Fields |
|---|---|
| Identity | `VOL-002`, `VOL-003`, `VOL-004`, `VOL-005`, `VOL-006` |
| Experience | `RDY-002`, `RDY-003`, `RDY-005` |
| Tools and Skills | `RDY-004`, `RDY-006`, `RDY-008` |
| Availability | `RDY-007` |

### 12.3 Required UI Behavior

- `RDY-003` appears or becomes required when `RDY-002` is true.
- `RDY-004` must use a clear 1-to-5 control.
- Boolean fields should use radio buttons, segmented controls, or accessible toggles.
- Available days should support multi-select selection.
- Submit must create an Assessment Attempt.

### 12.4 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| M1-UX-AC-001 | Required readiness fields show validation errors before submission. |
| M1-UX-AC-002 | Conditional experience description behavior is visible and understandable. |
| M1-UX-AC-003 | The screen works as a single-column form on mobile. |

---

## 13. Mission 2 - Typing Assessment UI

### 13.1 Screen Purpose

Test typing speed and accuracy in a focused timed interface.

### 13.2 Required UI Elements

- Prompt text area showing `TYP-001`.
- Input area for `TYP-002`.
- Timer.
- Live or post-submit word count if implemented.
- Submit action.
- Result screen showing words per minute, accuracy, and feedback.

### 13.3 Mandatory Behavior

- Prompt text must not be editable.
- Typed response must preserve user input for scoring.
- Timer starts only after Start Mission.
- UI must discourage copy/paste if assessment policy requires true typing measurement.
- Result must show `TYP-004` and `TYP-005`.

### 13.4 AI Creative Freedom

- Side-by-side prompt/typing layout on desktop.
- Stacked prompt/typing layout on mobile.
- Live typing metrics if they do not reveal scoring loopholes.

---

## 14. Mission 3 - CRM Data Entry Simulation UI

### 14.1 Screen Purpose

Simulate the real Salesforce data-entry workflow identified in the source analysis while using a DEAP-native interface.

### 14.2 Mandatory Step Order

| Step | Purpose | Field References |
|---|---|---|
| Step 1 | Source Card Review | `CPC-001` through `CPC-023`, `DIT-003` |
| Step 2 | Organization Registration | `ORG-001` through `ORG-027` |
| Step 3 | Contact Registration | `CON-001` through `CON-037` |
| Step 4 | Campaign Assignment | `CAM-001` through `CAM-007` |
| Step 5 | Review and Submit | `ATT-007`, `ATT-014` |

### 14.3 Source Card Review

UI must show the simulated Church Participation Card source data. The implementation may use:

- Scanned card image.
- Generated dummy card image.
- Structured source panel.
- Split image-and-entry view.

Mandatory behavior:

- Source data must remain available while entering CRM fields.
- Volunteers must not see expected normalized answer values.
- If source image is zoomable, controls must be accessible.

### 14.4 Organization Registration Layout

Required sections:

| Section | Field IDs |
|---|---|
| Core Details | `ORG-001` through `ORG-011` |
| Address | `ORG-012` through `ORG-019` |
| Involvement and Materials | `ORG-020` through `ORG-026` |
| Notes | `ORG-027` |

Required interaction behavior:

- `ORG-001` required validation.
- Lookup fields use searchable combobox behavior.
- Picklists support keyboard navigation and type-to-select.
- Negative values rejected for quantity fields.
- Long optional field groups may be collapsible, but required fields must remain discoverable.

### 14.5 Contact Registration Layout

Required sections:

| Section | Field IDs |
|---|---|
| Profile | `CON-001` through `CON-009` |
| Phone and Email | `CON-010` through `CON-020` |
| Involvement | `CON-021` through `CON-029` |
| Address | `CON-030` through `CON-036` |
| Notes | `CON-037` |

Required interaction behavior:

- `CON-004` required validation.
- `CON-005` must make organization affiliation clear.
- Involvement checkboxes must be easy to scan and keyboard-toggle.
- Phone and email fields must validate as defined in Data Dictionary.

### 14.6 Campaign Assignment Layout

Required elements:

- Campaign lookup using `CAM-004`.
- Read-only selected Contact using `CAM-005`.
- Status picklist using `CAM-007`.
- Default status shown as `Sent` unless template changes it.
- Save/continue action.

### 14.7 Desktop CRM Simulation Layout

Desktop should prioritize fast data entry:

- Source card panel on one side.
- Data-entry form on the other side.
- Stepper across top or side.
- Sticky timer and submit/review controls.
- Section anchors for long forms.

### 14.8 Mobile CRM Simulation Layout

Mobile must remain complete:

- Source card accessible through a top panel, collapsible drawer, or tab.
- Forms single-column.
- Stepper remains visible enough to orient user.
- Sticky footer contains next/submit action.
- No required fields hidden behind desktop-only layouts.

### 14.9 Keyboard Behavior

The CRM simulation must support efficient keyboard use:

- Tab order follows the practical data-entry path.
- Required fields appear before optional advanced fields where possible.
- Lookup fields support typing, arrow navigation, and Enter selection.
- Select fields support keyboard selection.
- Checkboxes support Space.
- Save/Next buttons are reachable by keyboard.

### 14.10 Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| M3-UX-AC-001 | The Volunteer can complete Organization, Contact, and Campaign Assignment in order. |
| M3-UX-AC-002 | Source card information remains accessible throughout data entry. |
| M3-UX-AC-003 | Required Salesforce-like validations are visible and field-specific. |
| M3-UX-AC-004 | The CRM UI is usable by keyboard. |
| M3-UX-AC-005 | The CRM UI does not copy Salesforce branding or present itself as Salesforce. |

---

## 15. Mission 4 - Spreadsheet Simulation UI

### 15.1 Screen Purpose

Test structured spreadsheet-style data entry and accuracy.

### 15.2 Required UI Elements

- Spreadsheet-like grid.
- Row and column headers.
- Current cell focus indicator.
- Source data or prompt panel when needed.
- Timer when configured.
- Submit action.
- Result screen showing accuracy and errors.

### 15.3 Required Behavior

- Keyboard navigation should support arrow keys, Tab, Enter, and Shift+Tab where practical.
- Current active cell must be visually clear.
- Errors after scoring may be shown in review mode but must not reveal answers during active assessment.
- Mobile layout may use responsive row cards when a full grid is impractical.

---

## 16. Mission 5 - Data Quality Challenge UI

### 16.1 Screen Purpose

Test whether Volunteers can identify and correct data quality problems.

### 16.2 Required UI Elements

- Presented value or record snippet.
- Error-type selection or correction field depending challenge design.
- Submitted correction field.
- Progress indicator.
- Submit action.
- Result showing correction accuracy after submission.

### 16.3 Required Behavior

- Challenge items must be presented one at a time or in a scannable list.
- Correction fields must clearly distinguish original value from submitted correction.
- UI must avoid showing expected correction before submission.
- After scoring, field-level feedback may identify what was wrong.

---

## 17. Attempt Result and Feedback UI

### 17.1 Purpose

Give Volunteers clear, fair feedback after each attempt without compromising assessment integrity.

### 17.2 Required Elements

- Mission name.
- Attempt number.
- Submitted timestamp.
- Score.
- Accuracy when applicable.
- Duration when applicable.
- Pass/fail status.
- Feedback summary.
- Retry availability.
- Next action.

Relevant fields: `ATT-004` through `ATT-014`.

### 17.3 Retry UI Rules

| Condition | UI Behavior |
|---|---|
| Failed and attempts remain | Show Retry action and attempts left. |
| Failed and no attempts remain | Disable retry and explain that attempt limit is reached. |
| Passed automatically | Explain that Admin review is still required for qualification. |
| Review pending | Show pending Admin review state. |
| Qualified | Route toward training. |

---

## 18. Training UI

### 18.1 Locked Training State

Before qualification, the Training screen must show:

- Locked status.
- Reason: training unlocks after qualification.
- Current qualification status.
- Return to dashboard action.

### 18.2 Unlocked Training State

After qualification, the Training screen must show:

- Module list.
- Module status.
- Start/continue action.
- Completion markers.
- Live training session details when scheduled.

Relevant fields: `TRN-001` through `TRN-013`.

### 18.3 Training Completion UI

When all required training is complete:

- Show completion state.
- Explain certificate eligibility.
- Notify Admin if certificate issue requires Admin action.

---

## 19. Certificate UI

### 19.1 Certificate Status States

| State | UI Behavior |
|---|---|
| Not eligible | Explain required steps. |
| Eligible | Show pending issue status. |
| Issued | Show certificate details and download action. |
| Revoked | Show revoked status and contact/admin guidance. |

Relevant fields: `CRT-001` through `CRT-008`, `VOL-010`, `VOL-011`.

### 19.2 Mandatory Behavior

- Download action appears only when certificate status is `issued`.
- Revoked certificates must not show as active.
- Ready-for-Salesforce status appears only after certificate issue.

---

## 20. Admin Dashboard UI

### 20.1 Purpose

Give Admins an operational view of Volunteer progress, review queues, training readiness, certifications, templates, datasets, and analytics.

### 20.2 Required Sections

| Section | Purpose |
|---|---|
| Review Queue | Volunteers ready for Admin review. |
| Volunteer Progress | Counts by mission and qualification state. |
| Recent Attempts | Latest submitted attempts requiring attention. |
| Training Queue | Qualified Volunteers in training. |
| Certification Queue | Training-complete Volunteers awaiting certificate issue. |
| Content Status | Draft/published/archived templates and datasets. |
| Analytics Snapshot | Key success metrics. |

### 20.3 Admin Assistant Dashboard Differences

Admin Assistant UI must:

- Hide or disable final approval controls.
- Hide or disable certificate issue/revoke controls.
- Hide system setting controls.
- Preserve monitoring, reporting, upload, dataset, and template assistance functions where permitted.

---

## 21. Volunteer Management UI

### 21.1 Required Capabilities

- Search Volunteers by name, email, phone, status.
- Filter by registration, qualification, training, and certification status.
- Sort by date, progress, score, and review status.
- Open Volunteer Detail.
- Export/report if permitted.

### 21.2 Volunteer Detail Required Sections

| Section | Content |
|---|---|
| Profile | Volunteer identity and contact information. |
| Mission Progress | Mission states, attempts, scores, and remaining attempts. |
| Attempt History | Immutable attempt records. |
| Review Panel | Admin decision controls and notes. |
| Training | Module progress and live session attendance. |
| Certificate | Eligibility, issue status, download/revoke status. |
| Notifications | Recent system messages if useful. |
| Audit Events | Critical actions related to the Volunteer. |

### 21.3 Review Controls

Admin review UI must:

- Show automatic score summary.
- Show attempt history.
- Show approve/reject actions only to Admins.
- Require rejection reason when rejecting.
- Create visible confirmation before final decision.

---

## 22. Template Management UI

### 22.1 List Screen

Required elements:

- Template table or list.
- Search.
- Filters for type, status, version, updated date.
- Create Template action.
- Row actions: view, edit draft, duplicate, preview, archive, publish where allowed.

Relevant fields: `TPL-001` through `TPL-011`.

### 22.2 Template Builder

Required areas:

- Template metadata panel.
- Section list.
- Field list inside sections.
- Field editor.
- Validation editor.
- Mapping editor for database, Salesforce, and Excel references.
- Preview mode.
- Save draft action.
- Publish action.

### 22.3 Versioning UI Rules

| Condition | UI Behavior |
|---|---|
| Template is draft | Editable. |
| Template is published | Read-only by default; edit creates new draft version. |
| Template is archived | Cannot be selected for new assessments. |
| Template has mappings | Show mapping summary and warnings for missing mandatory mappings. |

---

## 23. Dataset Management UI

### 23.1 List Screen

Required elements:

- Dataset table/list.
- Dataset type filter.
- Difficulty/status filters.
- Create Dataset action.
- Publish/archive actions.

Relevant fields: `DAT-001` through `DIT-006`.

### 23.2 Dataset Item Editor

Required areas:

- Source payload editor.
- Expected payload editor.
- Optional asset preview for card images.
- Sort order.
- Validation preview.

Mandatory behavior:

- Dataset items used in attempts must remain viewable for audit.
- Archived datasets must not disappear from historical attempts.

---

## 24. Analytics UI

### 24.1 Required Metrics

The Analytics UI must represent metrics from `03_Data_Dictionary.md`:

- Volunteer registration count.
- Assessment completion rate.
- Mission pass rate.
- Average accuracy percent.
- Average duration.
- Qualification rate.
- Training completion rate.
- Certification count.

### 24.2 Required Dashboard Behavior

- Metrics must have readable labels.
- Filters may include date range, mission, status, and cohort.
- Charts must not obscure numeric values.
- Empty states must explain when no data exists yet.
- Admin Assistants may view analytics if permitted but cannot change qualification/certification outcomes from analytics.

---

## 25. Notifications UI

### 25.1 Required Behavior

- Show unread indicator in global shell.
- Provide notification list or panel.
- Support read/unread state.
- Deep link to relevant screen when `NOT-006` exists.
- Use clear notification categories.

Relevant fields: `NOT-001` through `NOT-006`.

### 25.2 Notification Types

| Type | User-Facing Context |
|---|---|
| `assessment_result` | Assessment score or feedback is available. |
| `admin_review` | Review status changed. |
| `training_unlocked` | Training is now available. |
| `certificate_issued` | Certificate is available. |
| `system` | Operational system message. |
| `reminder` | Deadline, session, or task reminder. |

---

## 26. Audit Log UI

### 26.1 Required Behavior

- Admin-only access.
- Append-only display.
- Search/filter by actor, action, entity type, entity ID, and date.
- Detail view for before/after state when available.
- No edit/delete actions.

Relevant fields: `AUD-001` through `AUD-008`.

---

## 27. Shared Components

### 27.1 Required Component Inventory

| Component | Required Usage |
|---|---|
| App Shell | Global authenticated layout. |
| Role Navigation | Role-sensitive navigation. |
| Mission Stepper | Volunteer mission progress. |
| Status Badge | Qualification, training, certification, template, dataset states. |
| Timer | Timed assessments. |
| Autosave Indicator | Active assessment sessions. |
| Form Field | All standard text, email, phone, number, URL, and textarea inputs. |
| Select / Picklist | Enum fields. |
| Multi-Select | Availability and configurable multiple-choice values. |
| Checkbox | Boolean and involvement fields. |
| Searchable Combobox | Lookup/reference fields. |
| Data Table | Admin lists and analytics supporting tables. |
| Modal / Dialog | Confirmations and compact workflows. |
| Toast / Alert | Save, submission, and error messages. |
| Locked State | Training, certificate, and unavailable missions. |
| Empty State | Dashboards, lists, analytics, datasets. |
| File / Asset Preview | Church card images and training materials. |
| Spreadsheet Grid | Mission 4. |

### 27.2 Component Requirements

- Components must support accessible labels.
- Icon-only buttons must have accessible names.
- Form components must display validation errors.
- Tables must support responsive alternatives on mobile.
- Dialogs must trap focus while open.
- Toasts must not be the only place critical errors are communicated.

---

## 28. Interaction States

| State | Required UI Behavior |
|---|---|
| Empty | Explain what is missing and offer next valid action. |
| Loading | Show skeleton, spinner, or progress indicator without layout jump. |
| Saving | Disable destructive or duplicate actions where necessary. |
| Saved | Show clear confirmation. |
| Error | Show actionable message and field-level detail when relevant. |
| Warning | Use for irreversible actions, attempt limits, timer expiration, and permission boundaries. |
| Success | Confirm completed actions and route to next workflow step when appropriate. |
| Locked | Explain why access is unavailable. |
| Read-only | Make non-editable state obvious without hiding data. |
| Expired | Explain timeout and next allowed action. |
| Offline / Connection Issue | Preserve draft if possible and communicate retry status. |

---

## 29. Responsive Requirements

### 29.1 Breakpoint Behavior

Exact pixel values may be refined in `06_Design_System.md`, but implementation must support:

| Viewport | Required Behavior |
|---|---|
| Mobile | Single-column content, sticky primary action where helpful, touch targets at least `44px`, no horizontal overflow. |
| Tablet | One or two-column layouts depending content density; mission and admin tables may become stacked lists. |
| Desktop | Efficient multi-column layouts for dashboards and high-density forms. |

### 29.2 Mobile-Specific Requirements

- All Volunteer workflows must be completable on mobile.
- CRM Simulation must not hide required fields on mobile.
- Spreadsheet Simulation may use row-card alternatives if grid interaction is too dense.
- Admin tables must become responsive lists or scroll containers without losing actions.
- Sticky footers must not cover form content.

---

## 30. Accessibility Requirements

### 30.1 Minimum Standard

DEAP UI must target WCAG 2.1 AA.

### 30.2 Required Accessibility Behaviors

| Requirement ID | Requirement |
|---|---|
| A11Y-FR-001 | All form inputs must have programmatic labels. |
| A11Y-FR-002 | Required fields must be announced or indicated accessibly. |
| A11Y-FR-003 | Error messages must be associated with fields. |
| A11Y-FR-004 | Keyboard users must be able to complete all workflows. |
| A11Y-FR-005 | Focus order must follow visual and workflow order. |
| A11Y-FR-006 | Modal dialogs must trap focus and restore focus on close. |
| A11Y-FR-007 | Icon-only buttons must have accessible names. |
| A11Y-FR-008 | Color must not be the only indicator of state. |
| A11Y-FR-009 | Timers must be perceivable and should provide warning states. |
| A11Y-FR-010 | Dynamic status changes such as autosave and submission errors must be announced when appropriate. |

---

## 31. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | UI must preserve the approved five-mission assessment order. |
| BR-002 | UI must never imply that automatic pass alone equals qualification. |
| BR-003 | Training UI must remain locked until qualification. |
| BR-004 | Certificate UI must remain unavailable until training completion and Admin issue. |
| BR-005 | Admin Assistant UI must not expose final approval or certificate issue controls. |
| BR-006 | Submitted attempts must display as historical read-only records. |
| BR-007 | Published templates must display as read-only unless creating a new version. |
| BR-008 | CRM Simulation UI must follow Organization, Contact, Campaign Assignment order. |
| BR-009 | DEAP UI must not present itself as Salesforce or copy Salesforce branding. |
| BR-010 | Required field validation must be visible before submission is accepted. |
| BR-011 | Timed assessments must visibly communicate timer state. |
| BR-012 | Critical destructive or final actions must require confirmation. |

---

## 32. Functional Requirements

| Requirement ID | Requirement |
|---|---|
| FR-001 | The UI must provide public sign up and login screens. |
| FR-002 | The UI must route users to role-appropriate dashboards. |
| FR-003 | The Volunteer UI must show current mission progress and next action. |
| FR-004 | The Volunteer UI must support all five mission workflows. |
| FR-005 | Assessment UI must show attempt count, timer when applicable, autosave state, and submission state. |
| FR-006 | Result UI must show score, feedback, retry availability, and next action. |
| FR-007 | Training UI must support locked, unlocked, in-progress, and completed states. |
| FR-008 | Certificate UI must support not eligible, eligible, issued, and revoked states. |
| FR-009 | Admin UI must support Volunteer search, filtering, detail review, approval, and rejection. |
| FR-010 | Admin UI must support template and dataset management. |
| FR-011 | Admin UI must support training and certification management. |
| FR-012 | Admin UI must support analytics and audit log viewing. |
| FR-013 | Admin Assistant UI must support operational monitoring while restricting final approval and certification actions. |
| FR-014 | UI must display notifications and notification read state. |
| FR-015 | UI must provide responsive behavior for mobile, tablet, and desktop. |

---

## 33. Non-Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NFR-001 | UI must be responsive and usable on phone, tablet, and desktop. |
| NFR-002 | UI must support keyboard completion of assessment workflows. |
| NFR-003 | UI must target WCAG 2.1 AA accessibility. |
| NFR-004 | UI must avoid layout shifts that disrupt data entry. |
| NFR-005 | UI must show field-specific validation errors. |
| NFR-006 | UI must clearly communicate loading, saving, success, error, warning, locked, and read-only states. |
| NFR-007 | UI must support high-density data-entry ergonomics for CRM and spreadsheet simulations. |
| NFR-008 | UI must prevent accidental duplicate submissions. |
| NFR-009 | UI must support future localization-friendly text patterns. |
| NFR-010 | UI implementation must be componentized enough for AI coding tools to extend safely. |

---

## 34. Edge Cases

| Edge Case ID | Scenario | Required UX Handling |
|---|---|---|
| EC-001 | Volunteer reaches maximum attempts. | Disable retry, show exhausted state, explain next step. |
| EC-002 | Volunteer tries to open locked mission. | Show locked state and prerequisite. |
| EC-003 | Timer is about to expire. | Show visible warning state. |
| EC-004 | Timer expires. | Show expired state and enforce submission/timeout policy. |
| EC-005 | Autosave fails. | Warn user and retry when possible. |
| EC-006 | Volunteer refreshes during session. | Restore session or show recovery state. |
| EC-007 | Required CRM field is missing. | Show field-level error and summary. |
| EC-008 | Source card is hard to read. | Allow zoom or structured source view when implemented. |
| EC-009 | Spreadsheet grid is too wide on mobile. | Use responsive row-card or controlled horizontal scroll. |
| EC-010 | Admin Assistant opens Admin-only screen. | Hide or block restricted actions with permission message. |
| EC-011 | Published template is opened for editing. | Show read-only mode and offer Create New Version action. |
| EC-012 | Dataset is archived but linked to historical attempt. | Show read-only historical dataset view. |
| EC-013 | Certificate is revoked. | Show revoked state and remove active download/ready indication as required by policy. |
| EC-014 | Analytics has no data. | Show empty state with explanation. |
| EC-015 | Notification deep link target is unavailable. | Show safe fallback message and route to dashboard. |
| EC-016 | User loses permission while screen is open. | Revalidate on action and show permission change message. |
| EC-017 | Form submission fails server validation. | Preserve user input and display returned validation messages. |
| EC-018 | User attempts to leave unsaved assessment. | Warn about unsaved or unsubmitted work. |

---

## 35. Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AC-001 | `05_UX_UI_Specification.md` exists in the repository root. |
| AC-002 | The document includes metadata, document ID, version, dependencies, business rules, functional requirements, non-functional requirements, edge cases, acceptance criteria, and AI implementation guidance. |
| AC-003 | The document references `03_Data_Dictionary.md` and `04_Functional_Specification.md` as required dependencies. |
| AC-004 | The document defines public, Volunteer, Admin, and Admin Assistant UI areas. |
| AC-005 | The document defines UI requirements for all five missions. |
| AC-006 | The document defines CRM Simulation source-card, Organization, Contact, and Campaign Assignment UI requirements. |
| AC-007 | The document defines responsive and accessibility requirements. |
| AC-008 | The document clearly distinguishes mandatory UX requirements from AI creative freedom. |
| AC-009 | The document preserves approved business workflows and does not redesign prior decisions. |
| AC-010 | The document is copyable Markdown and implementation-ready for AI coding platforms. |

---

## 36. AI Implementation Guidance

### 36.1 General Guidance

AI coding tools must build DEAP screens from the approved workflow and field IDs. The UI can be modern, polished, and expressive, but it must not change the product architecture.

Use this build order for frontend implementation:

1. App shell and role routing.
2. Volunteer dashboard.
3. Mission start and active session shell.
4. Mission 1 readiness form.
5. Mission 2 typing assessment.
6. Mission 3 CRM simulation.
7. Mission 4 spreadsheet simulation.
8. Mission 5 data quality challenge.
9. Attempt result screen.
10. Training and certificate screens.
11. Admin dashboard and Volunteer detail.
12. Template and dataset management.
13. Analytics, notifications, and audit log.

### 36.2 Component Guidance

AI tools should create reusable components for:

- `AppShell`
- `RoleNavigation`
- `MissionStepper`
- `AssessmentTimer`
- `AutosaveStatus`
- `FieldError`
- `StatusBadge`
- `LockedState`
- `EmptyState`
- `SearchableCombobox`
- `PicklistSelect`
- `FormSection`
- `AssessmentResultSummary`
- `SourceCardViewer`
- `SpreadsheetGrid`
- `AdminDataTable`
- `ConfirmDialog`
- `NotificationPanel`

### 36.3 Testing Guidance

Generated UI implementations should include tests for:

- Role-based navigation visibility.
- Volunteer mission order display.
- Locked mission states.
- Attempt exhausted state.
- Timer visibility.
- Autosave status display.
- Required field validation display.
- CRM simulation step order.
- Keyboard navigation through CRM fields.
- Training locked/unlocked state.
- Certificate issued/revoked display.
- Admin Assistant restricted controls.
- Published template read-only behavior.
- Mobile layout no horizontal overflow on core screens.
- Dialog focus trap.
- Accessible labels on form controls and icon buttons.

### 36.4 AI Must Not

AI tools must not:

- Create a marketing landing page that blocks access to the app experience.
- Hide the assessment workflow behind decorative content.
- Reorder missions.
- Remove attempt count visibility.
- Make training look available before qualification.
- Make certification look automatic.
- Give Admin Assistant UI final approval or certificate controls.
- Clone Salesforce branding.
- Replace required field validation with generic error-only messages.
- Remove keyboard access from high-density forms.

### 36.5 AI May

AI tools may:

- Improve visual hierarchy.
- Add animations for progress and gamification.
- Add helpful empty states.
- Use icons and charts.
- Add inline tips.
- Improve mobile ergonomics.
- Add source-card zoom controls.
- Add keyboard shortcuts if discoverable and non-required.
- Optimize table filters and search.

---

## 37. Change Control

Any UX/UI change that alters workflow order, required screens, role permissions, assessment integrity, training unlock, certification behavior, template versioning, or Data Dictionary field meaning must be approved and reflected in this document before implementation.

| Version | Date | Change Summary | Author |
|---|---|---|---|
| 1.0 | 2026-07-09 | Initial implementation-ready UX/UI Specification created from approved DEAP source documents, Data Dictionary, Functional Specification, and Salesforce workflow analysis. | Codex |

