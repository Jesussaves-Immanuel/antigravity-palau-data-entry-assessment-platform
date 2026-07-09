# DEAP - Assessment Engine

**Document ID:** DAE-001  
**Version:** 1.0  
**Status:** Draft for Implementation  
**Project:** Palau Data Entry Assessment Platform (DEAP)  
**Repository:** DEAP Repository v1.0  
**Created:** 2026-07-09  
**Owner:** Palau DEAP Product Team  
**Primary Audience:** AI coding platforms, backend engineers, full-stack engineers, QA engineers, product engineers, data/analytics engineers

---

## 1. Purpose

This document defines the DEAP Assessment Engine: the validation, scoring, attempt lifecycle, feedback, auditability, and result-generation rules used to assess Volunteers across all five approved missions.

The Assessment Engine must determine whether a submitted attempt automatically passes, but it must never grant final qualification by itself. Qualification always requires automatic pass plus Admin approval.

---

## 2. Dependencies

| Dependency | Document / Source | Usage |
|---|---|---|
| DEP-001 | `00_Project_Charter_v1.0.md` | Defines attempt limit, assessment order, qualification rule, training unlock, certification rule, and AI boundaries. |
| DEP-002 | `01_Requirements_Consolidation.md` | Defines assessment framework, mission sequence, template requirements, and CRM workflow. |
| DEP-003 | `02_Domain_Model.md` | Defines Assessment, Assessment Session, Assessment Attempt, Template, Dataset, and Audit Log entities. |
| DEP-004 | `03_Data_Dictionary.md` | Defines all assessment fields, scoring fields, validation fields, and Field IDs. |
| DEP-005 | `04_Functional_Specification.md` | Defines assessment workflows, session lifecycle, automatic scoring, Admin review, and edge cases. |
| DEP-006 | `05_UX_UI_Specification.md` | Defines assessment UI states, autosave states, timer states, and result UI requirements. |
| DEP-007 | `06_Design_System.md` | Defines UI state labels and components that consume engine outputs. |
| DEP-008 | `07_Database_Design.md` | Defines persistence model for sessions, attempts, result tables, immutability, and transactions. |
| DEP-009 | `08_API_Specification.md` | Defines session start/autosave/submit APIs, result APIs, error codes, and idempotency. |
| DEP-010 | `Full Salesforce Study phase 1-7_Google_ai_studio_code.md` | Defines CRM data-entry workflow, Salesforce-like required fields, field mappings, and expected interaction sequence. |
| DEP-011 | `church participation form-ghana-final - fed to Ai.docx` | Defines source card fields used by CRM Simulation datasets. |

---

## 3. Scope

### 3.1 In Scope

- Assessment Engine responsibilities.
- Official attempt lifecycle.
- Practice-session boundary.
- Validation pipeline.
- Scoring pipeline.
- Normalization rules.
- Mission-specific scoring contracts.
- Timer and timeout handling.
- Autosave and draft handling.
- Feedback generation.
- Pass/fail calculation.
- Admin review handoff.
- Gamification event emission.
- Analytics event emission.
- Audit logging requirements.
- Error handling.
- Acceptance criteria.
- AI implementation guidance.

### 3.2 Out of Scope

- Final UI implementation.
- Final database migration SQL.
- API route implementation details beyond engine contract.
- Template authoring UI internals.
- Training module behavior after qualification.
- Certificate issue behavior after training completion.
- Production Salesforce synchronization.

---

## 4. Mandatory Requirements vs AI Creative Freedom

### 4.1 Mandatory Requirements

AI coding tools must preserve:

- Assessment order.
- Maximum official attempts: `5`.
- Official attempts are immutable.
- Official attempts are permanently recorded.
- Practice sessions never affect official scores.
- Assessment Session tracks live/draft work.
- Assessment Attempt records final submitted results.
- Automatic pass does not equal final qualification.
- Qualification requires Admin approval.
- Training unlocks only after qualification.
- Certificates are outside the Assessment Engine and require training completion.
- Dataset items and template versions used by attempts remain historically available.
- Scores must be reproducible from stored submitted answers, scoring rules, template version, and dataset item.
- Expected answers must never be exposed during active assessment.

### 4.2 AI Creative Freedom

AI coding tools may choose:

- Exact scoring formula weights where not yet configured, provided configuration controls them.
- Validation library.
- String similarity algorithm.
- Typing diff algorithm.
- Feedback wording templates.
- Internal service/module boundaries.
- Runtime implementation language.
- Whether scoring is synchronous or asynchronous, provided user-facing behavior and auditability remain intact.

Creative choices must not alter official business rules or hide scoring criteria from future maintainers.

---

## 5. Assessment Engine Responsibilities

| Responsibility | Description |
|---|---|
| Eligibility Check | Confirm Volunteer can start the mission and has not exceeded attempts. |
| Session Initialization | Create Assessment Session with attempt number, timer, template, and dataset references. |
| Autosave Support | Store draft payload without producing official score. |
| Payload Validation | Validate required fields, data types, formats, dependencies, and workflow-specific rules. |
| Normalization | Normalize submitted and expected values before comparison. |
| Scoring | Calculate raw score, normalized score, accuracy, speed, and pass/fail. |
| Error Detail Generation | Produce field-level or item-level scoring error details. |
| Feedback Generation | Produce human-readable feedback without revealing future answers. |
| Attempt Creation | Persist immutable Assessment Attempt and mission-specific results. |
| Event Emission | Emit events for notifications, analytics, gamification, and audit. |
| Admin Review Handoff | Mark automatic pass state for Admin review without final qualification. |

---

## 6. Core Concepts

### 6.1 Assessment

The configured mission definition. Uses:

- `ASM-001` Assessment Code.
- `ASM-003` Assessment Type.
- `ASM-004` Sequence Order.
- `ASM-007` Attempt Limit.
- `ASM-008` Passing Score.
- `ASM-011` Validation Rules.
- `ASM-012` Scoring Rules.
- `ASM-013` Feedback Rules.
- `ASM-014` Gamification Rewards.

### 6.2 Assessment Session

Live working state. Uses:

- `SES-001` Volunteer ID.
- `SES-002` Assessment ID.
- `SES-003` Attempt Number.
- `SES-004` Started At.
- `SES-005` Expires At.
- `SES-006` Last Autosaved At.
- `SES-008` Session Status.
- `SES-009` Current Step Key.
- `SES-010` Draft Payload.

### 6.3 Assessment Attempt

Immutable submitted record. Uses:

- `ATT-001` Session ID.
- `ATT-004` Attempt Number.
- `ATT-005` Submitted At.
- `ATT-006` Duration Seconds.
- `ATT-007` Answer Payload.
- `ATT-008` Raw Score.
- `ATT-009` Normalized Score.
- `ATT-010` Accuracy Percent.
- `ATT-011` Speed Metric.
- `ATT-012` Auto Passed.
- `ATT-013` Feedback Summary.
- `ATT-014` Error Details.
- `ATT-015` Immutable Flag.

---

## 7. Official Attempt Lifecycle

### 7.1 Lifecycle Steps

1. Volunteer requests mission start.
2. Engine checks mission sequence and attempt count.
3. Engine creates Assessment Session.
4. Volunteer works in active session.
5. Engine autosaves draft payload where supported.
6. Volunteer submits.
7. Engine validates submitted payload.
8. Engine normalizes values.
9. Engine scores submission.
10. Engine writes immutable Assessment Attempt.
11. Engine writes mission-specific result records.
12. Engine updates session status to `submitted`.
13. Engine emits audit, notification, analytics, and gamification events.
14. If automatic pass criteria are met, Volunteer becomes ready for Admin review, not automatically qualified.

### 7.2 Attempt Count Rule

Official attempts count only after valid submission produces an Assessment Attempt.

Rules:

- Attempt number must be `1` through `5`.
- A sixth official attempt must be blocked.
- Abandoned draft sessions do not become official attempts unless submitted according to timeout policy.
- Practice sessions, if implemented, must be stored separately and must not count toward official attempts.

---

## 8. Practice Session Boundary

Practice sessions are allowed as a future extension but must be separate from official attempts.

Mandatory practice rules:

- Practice scores do not affect qualification.
- Practice attempts do not consume the five official attempts.
- Practice data must not be mixed with official Assessment Attempts.
- Practice UI must clearly state that it is practice.
- Practice feedback may be more instructional than official feedback.

Recommended persistence:

- Separate `practice_sessions` and `practice_results` tables/collections if implemented.
- Or explicit `mode = practice` records in separate storage, never in `assessment_attempts`.

---

## 9. Validation Pipeline

### 9.1 Validation Order

1. Authentication and role validation.
2. Volunteer ownership validation.
3. Session state validation.
4. Timer/expiration validation.
5. Assessment availability validation.
6. Attempt limit validation.
7. Template version validation.
8. Dataset item availability validation.
9. Field-level validation.
10. Cross-field validation.
11. Mission-specific validation.

### 9.2 Field-Level Validation

Field-level validation must use:

- Data Dictionary required flags.
- Template field rules.
- Data type rules.
- Format rules.
- Enum options.
- Numeric ranges.
- Lookup/reference requirements.

### 9.3 Cross-Field Validation

Examples:

- `RDY-003` required when `RDY-002` is true.
- Ghana town dependency on Ghana district where configured.
- Campaign Member requires Campaign, Contact, and Status.
- Certificate/training checks are not Assessment Engine actions but must be respected by downstream workflows.

### 9.4 Validation Output

Validation errors must include:

```json
{
  "field": "last_name",
  "fieldId": "CON-004",
  "message": "Last Name is required.",
  "severity": "error"
}
```

---

## 10. Normalization Rules

### 10.1 Text Normalization

Default text normalization for scoring may:

- Trim leading/trailing whitespace.
- Collapse repeated internal whitespace where configured.
- Compare case-insensitively for fields where case is not meaningful.
- Preserve exact input for audit in `ATT-007`.

### 10.2 Phone Normalization

Phone comparison may:

- Remove spaces and common separators.
- Preserve leading `+`.
- Avoid forcing Ghana-only formats unless configured.

### 10.3 Email Normalization

Email comparison should:

- Trim whitespace.
- Compare case-insensitively.
- Validate basic email format.

### 10.4 Number Normalization

Number comparison should:

- Reject negative values where prohibited.
- Treat numeric strings and numeric values equivalently only after validation.
- Reject non-numeric values for numeric fields.

### 10.5 Address Normalization

Address scoring should be configurable:

- Exact mode for strict fields.
- Trim/case-insensitive mode for standard address text.
- Fuzzy mode for source-card transcription when configured.

---

## 11. Scoring Model

### 11.1 Required Outputs

Each submitted attempt must produce:

- `ATT-008` Raw Score.
- `ATT-009` Normalized Score from `0` to `100`.
- `ATT-012` Auto Passed.
- `ATT-013` Feedback Summary where possible.
- `ATT-014` Error Details where possible.

Where applicable:

- `ATT-010` Accuracy Percent.
- `ATT-011` Speed Metric.

### 11.2 Score Calculation Contract

The engine should calculate:

```text
raw_score = sum(earned_points)
max_score = sum(possible_points)
normalized_score = (raw_score / max_score) * 100
auto_passed = normalized_score >= assessment.passing_score
```

If a mission uses special scoring, it must still produce `raw_score`, `normalized_score`, and `auto_passed`.

### 11.3 Weighted Fields

Scoring rules may define weights:

```json
{
  "fields": {
    "ORG-001": { "points": 10, "required": true, "matchMode": "normalized_exact" },
    "CON-004": { "points": 10, "required": true, "matchMode": "normalized_exact" }
  }
}
```

Required fields may:

- Block submission if missing.
- Or count as zero if configured as scoreable but not blocking.

The behavior must be explicit in `ASM-011` and `ASM-012`.

### 11.4 Accuracy Percent

Accuracy percent should represent correct scored units divided by total scored units.

Examples:

- Typing: correct characters divided by expected characters.
- CRM: correct fields divided by scored fields, optionally weighted.
- Spreadsheet: correct cells divided by scored cells.
- Data Quality: correct corrections divided by challenge items.

---

## 12. Mission 1 - Volunteer Readiness Scoring

### 12.1 Purpose

Mission 1 evaluates readiness, tools, experience, availability, and confidence.

Field references:

- `RDY-001` through `RDY-010`.
- Volunteer profile fields `VOL-002` through `VOL-006`.

### 12.2 Validation Rules

Mandatory validation:

- Required readiness fields must be present.
- `RDY-004` must be `1` through `5`.
- `RDY-003` is required when `RDY-002` is true.
- Email and phone fields must validate via Data Dictionary rules.

### 12.3 Scoring Guidance

Readiness scoring should be configuration-driven.

Recommended scoring dimensions:

| Dimension | Example Fields | Purpose |
|---|---|---|
| Experience | `RDY-002`, `RDY-003`, `RDY-005` | Measures prior exposure. |
| Tools | `RDY-006` | Checks equipment readiness. |
| Skill Confidence | `RDY-004`, `RDY-008` | Measures self-reported ability. |
| Availability | `RDY-007` | Measures scheduling fit. |

### 12.4 Outputs

- `RDY-009` Readiness Score.
- `RDY-010` Readiness Recommendation.
- Attempt score fields `ATT-008` through `ATT-014`.

---

## 13. Mission 2 - Typing Assessment Scoring

### 13.1 Purpose

Mission 2 measures typing speed and accuracy.

Field references:

- `TYP-001` through `TYP-006`.

### 13.2 Required Metrics

| Metric | Field ID | Calculation |
|---|---|---|
| Word Count | `TYP-003` | Count words in prompt or typed response according to configured method. |
| Words Per Minute | `TYP-004` | `word_count / duration_minutes`. |
| Character Accuracy | `TYP-005` | Correct characters divided by expected characters. |
| Typing Errors | `TYP-006` | Diff between prompt and typed text. |

### 13.3 Recommended Diff Behavior

The engine should compare prompt and typed response using a deterministic diff algorithm.

It should identify:

- Insertions.
- Deletions.
- Substitutions.
- Extra whitespace.
- Missing punctuation where configured.

### 13.4 Scoring Guidance

Recommended score components:

- Accuracy as primary component.
- Speed as secondary component.
- Completion as supporting component.

Accuracy must matter more than speed, consistent with the product principle "Accuracy before speed."

---

## 14. Mission 3 - CRM Data Entry Simulation Scoring

### 14.1 Purpose

Mission 3 measures whether a Volunteer can accurately perform the real CRM data-entry workflow using simulated source data.

Mandatory workflow:

1. Organization Registration.
2. Contact Registration.
3. Campaign Assignment.

Field references:

- Source card: `CPC-001` through `CPC-023`.
- Organization: `ORG-001` through `ORG-027`.
- Contact: `CON-001` through `CON-037`.
- Campaign: `CAM-001` through `CAM-007`.

### 14.2 Validation Rules

Mandatory validation:

- `ORG-001` required.
- `CON-004` required.
- `CAM-004`, `CAM-005`, and `CAM-007` required.
- Email fields validate when provided.
- Quantity fields reject negative values.
- Lookup/reference fields must resolve where required.

### 14.3 Scoring Units

Recommended scoring units:

- Organization field accuracy.
- Contact field accuracy.
- Campaign assignment accuracy.
- Workflow completion.
- Optional speed metric.

### 14.4 Match Modes

CRM scoring should support match modes:

| Match Mode | Use |
|---|---|
| `exact` | IDs, enums, required campaign status. |
| `normalized_exact` | Names, emails, phone numbers after normalization. |
| `numeric_exact` | Quantities and attendance. |
| `fuzzy_text` | Address lines or handwritten source text when configured. |
| `presence` | Optional fields where capturing any reasonable value is acceptable. |

### 14.5 Error Details

Error details should identify:

- Field ID.
- Submitted value.
- Expected value if safe for post-attempt feedback.
- Match mode.
- Points earned.
- Points possible.
- Severity.

Expected values must not be exposed during active assessment.

---

## 15. Mission 4 - Spreadsheet Simulation Scoring

### 15.1 Purpose

Mission 4 measures structured spreadsheet data-entry accuracy.

Field references:

- `XLS-001` through `XLS-007`.

### 15.2 Scoring Units

Recommended scoring units:

- Cell-level correctness.
- Row-level accuracy.
- Overall accuracy.
- Completion speed if configured.

### 15.3 Validation Rules

- Required cells must not be blank.
- Numeric cells must parse as numbers.
- Email/phone fields in spreadsheet cells must validate if configured.
- Submitted cell values must be stored for review.

### 15.4 Outputs

- Cell correctness in `XLS-006`.
- Row accuracy in `XLS-007`.
- Overall score in `ATT-009`.
- Error details in `ATT-014`.

---

## 16. Mission 5 - Data Quality Challenge Scoring

### 16.1 Purpose

Mission 5 measures whether Volunteers can identify and correct data quality issues.

Field references:

- `DQC-001` through `DQC-006`.

### 16.2 Scoring Units

Recommended scoring units:

- Error identification.
- Correction accuracy.
- Error type classification.
- Completion.

### 16.3 Validation Rules

- Submitted correction is required for correction tasks.
- Error type must be one of the allowed values.
- Challenge item must reference a valid Dataset Item.

### 16.4 Outputs

- `DQC-006` Correction Is Correct.
- Attempt score and feedback.
- Error details by challenge item.

---

## 17. Timer and Timeout Handling

### 17.1 Timer Rules

- Timer starts only after the session starts.
- `SES-004` stores start time.
- `SES-005` stores expiration time for timed assessments.
- `ATT-006` stores duration.

### 17.2 Timeout Policies

Assessment configuration must define timeout behavior:

| Policy | Behavior |
|---|---|
| `auto_submit` | Submit current draft when timer expires. |
| `block_submit` | Mark session expired and block normal submission. |
| `allow_late_with_penalty` | Accept late submission with configured penalty. |

Default recommended policy: `auto_submit` for objective assessments where autosave exists; otherwise `block_submit`.

### 17.3 Timeout Requirements

- Timeout behavior must be deterministic.
- Timeout status must be stored.
- Late or expired submissions must not silently count as normal.

---

## 18. Feedback Generation

### 18.1 Feedback Purpose

Feedback should help Volunteers understand performance without compromising future assessment integrity.

### 18.2 Feedback Rules

| Rule ID | Rule |
|---|---|
| FDB-001 | Feedback must be based on stored scoring results. |
| FDB-002 | Feedback must not reveal future dataset answers. |
| FDB-003 | Feedback may show categories of errors. |
| FDB-004 | Feedback may show field-level errors after submission if assessment policy permits. |
| FDB-005 | Feedback should distinguish automatic pass from final qualification. |

### 18.3 Feedback Examples

Allowed:

- "Your CRM accuracy was strong, but several phone fields were formatted incorrectly."
- "You passed automatically. An Admin still needs to review your qualification."

Avoid:

- Revealing exact answers for reusable future dataset items before they are retired.

---

## 19. Auto-Pass and Admin Review Handoff

### 19.1 Auto-Pass

The engine sets `ATT-012` to true when normalized score meets or exceeds `ASM-008`.

### 19.2 Admin Review Handoff

When required assessment conditions are satisfied:

- Update Volunteer qualification status to `auto_passed` or review-ready equivalent.
- Notify Admins or place Volunteer in review queue.
- Do not set final `qualified` status.
- Do not unlock training.

Only Admin approval unlocks training.

---

## 20. Gamification and Analytics Events

### 20.1 Gamification Events

The engine may emit:

- `mission.completed`
- `mission.auto_passed`
- `mission.high_accuracy`
- `mission.first_attempt_pass`

Gamification must not:

- Qualify Volunteers.
- Unlock training.
- Issue certificates.

### 20.2 Analytics Events

The engine should emit:

- Session started.
- Session autosaved.
- Attempt submitted.
- Attempt scored.
- Attempt failed.
- Attempt auto-passed.
- Attempt limit reached.

Events should support metrics defined in `03_Data_Dictionary.md`.

---

## 21. Audit Requirements

Assessment Engine must audit:

- Assessment attempt submission.
- Attempt limit blocks where useful.
- Scoring engine errors.
- Admin-visible scoring corrections if ever approved.

Audit records must include:

- Actor user ID when available.
- Entity type.
- Entity ID.
- Action.
- Metadata.
- Occurred at.

Field references: `AUD-001` through `AUD-008`.

---

## 22. Engine Error Codes

| Code | Meaning |
|---|---|
| `ENGINE_VALIDATION_FAILED` | Payload failed validation. |
| `ENGINE_SCORING_FAILED` | Scoring could not complete. |
| `ENGINE_TIMEOUT_EXPIRED` | Session expired before submission. |
| `ENGINE_ATTEMPT_LIMIT_REACHED` | Official attempt limit reached. |
| `ENGINE_TEMPLATE_MISSING` | Required template unavailable. |
| `ENGINE_DATASET_MISSING` | Required dataset unavailable. |
| `ENGINE_DATASET_ITEM_MISSING` | Required dataset item unavailable. |
| `ENGINE_IMMUTABILITY_VIOLATION` | Attempt mutation was attempted. |
| `ENGINE_EXPECTED_ANSWER_EXPOSURE_BLOCKED` | Request would expose expected answers during active assessment. |

API layer may map these to error codes from `08_API_Specification.md`.

---

## 23. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | Maximum official attempts per assessment is `5`. |
| BR-002 | Official Assessment Attempts are immutable. |
| BR-003 | Assessment Sessions are draft/live records and do not equal official attempts until submitted. |
| BR-004 | Practice sessions never affect official scores. |
| BR-005 | Accuracy has priority over speed. |
| BR-006 | Auto-pass is not final qualification. |
| BR-007 | Final qualification requires Admin approval. |
| BR-008 | Training unlock is outside automatic scoring and occurs only after qualification. |
| BR-009 | Expected answers must not be exposed during active assessments. |
| BR-010 | Scores must be reproducible from persisted attempt data and scoring rules. |
| BR-011 | Dataset items and template versions used by attempts must remain available for audit. |
| BR-012 | The CRM Simulation scoring workflow must preserve Organization, Contact, Campaign Assignment order. |

---

## 24. Functional Requirements

| Requirement ID | Requirement |
|---|---|
| FR-001 | Engine must check mission eligibility before session creation. |
| FR-002 | Engine must enforce attempt limits. |
| FR-003 | Engine must support autosave without creating official attempts. |
| FR-004 | Engine must validate submitted payloads. |
| FR-005 | Engine must normalize submitted and expected values before scoring where configured. |
| FR-006 | Engine must score all five mission types. |
| FR-007 | Engine must create immutable Assessment Attempts. |
| FR-008 | Engine must store mission-specific result details. |
| FR-009 | Engine must produce pass/fail and feedback outputs. |
| FR-010 | Engine must hand automatic pass cases to Admin review. |
| FR-011 | Engine must emit audit, notification, analytics, and gamification events. |
| FR-012 | Engine must prevent expected answer exposure during active assessments. |

---

## 25. Non-Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NFR-001 | Scoring must be deterministic. |
| NFR-002 | Scoring must be reproducible from stored data. |
| NFR-003 | Attempt submission must be transactional or transaction-equivalent. |
| NFR-004 | Engine must be testable with fixture datasets. |
| NFR-005 | Engine must handle mobile/network interruptions through session draft persistence. |
| NFR-006 | Engine must protect sensitive submitted data. |
| NFR-007 | Engine must not rely on client-only validation. |
| NFR-008 | Engine must support future scoring rule changes through versioned templates/configuration. |
| NFR-009 | Engine must preserve historical scoring context. |
| NFR-010 | Engine must expose structured error details for UI and API consumers. |

---

## 26. Edge Cases

| Edge Case ID | Scenario | Required Engine Handling |
|---|---|---|
| EC-001 | Volunteer reaches five attempts. | Block new official session or submission according to workflow. |
| EC-002 | Volunteer refreshes during session. | Preserve and resume draft where supported. |
| EC-003 | Timer expires. | Apply configured timeout policy. |
| EC-004 | Duplicate submit request arrives. | Return existing attempt or block duplicate. |
| EC-005 | Required dataset item missing. | Block submission with engine error. |
| EC-006 | Published template was archived after session start. | Continue using historical template version referenced by session. |
| EC-007 | Source card has missing optional value. | Do not penalize unless scoring rules mark it required. |
| EC-008 | Source card has unreadable required value. | Apply configured uncertainty or best-effort scoring rule. |
| EC-009 | Email format invalid. | Validation error before scoring. |
| EC-010 | Phone number formatting differs but digits match. | Apply configured phone normalization. |
| EC-011 | Admin tries to edit score after submission. | Block unless future approved append-only correction workflow exists. |
| EC-012 | Engine fails during scoring. | Roll back attempt creation or mark failed state only if approved. |
| EC-013 | Attempt result requested during active session. | Do not expose expected answers. |
| EC-014 | Practice score is high. | Do not count toward qualification or official attempt history. |

---

## 27. Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AC-001 | `09_Assessment_Engine.md` exists in the repository root. |
| AC-002 | The document includes metadata, document ID, version, dependencies, business rules, functional requirements, non-functional requirements, edge cases, acceptance criteria, and AI implementation guidance. |
| AC-003 | The document defines official Assessment Session and Assessment Attempt lifecycle. |
| AC-004 | The document defines validation, normalization, scoring, feedback, auto-pass, and Admin review handoff. |
| AC-005 | The document defines scoring guidance for all five missions. |
| AC-006 | The document preserves official attempt limit, immutability, practice-session boundary, and qualification rules. |
| AC-007 | The document defines auditability, reproducibility, event emission, and expected-answer protection. |
| AC-008 | The document clearly distinguishes mandatory requirements from AI creative freedom. |
| AC-009 | The document is copyable Markdown and implementation-ready for AI coding platforms. |

---

## 28. AI Implementation Guidance

### 28.1 Recommended Module Structure

AI coding tools may implement the engine using modules such as:

| Module | Responsibility |
|---|---|
| `eligibilityService` | Mission order and attempt count checks. |
| `sessionService` | Session start, autosave, resume, timeout. |
| `validationService` | Field, cross-field, template, and mission validation. |
| `normalizationService` | Value normalization before scoring. |
| `scoringService` | Generic scoring orchestration. |
| `readinessScorer` | Mission 1 scoring. |
| `typingScorer` | Mission 2 scoring. |
| `crmScorer` | Mission 3 scoring. |
| `spreadsheetScorer` | Mission 4 scoring. |
| `dataQualityScorer` | Mission 5 scoring. |
| `feedbackService` | Feedback summary generation. |
| `attemptWriter` | Transactional immutable attempt persistence. |
| `assessmentEvents` | Notifications, analytics, gamification, audit. |

### 28.2 Recommended Submission Flow

```text
submitAssessment(sessionId, answerPayload)
  -> load session
  -> verify owner and status
  -> verify timer policy
  -> load assessment, template version, dataset items
  -> validate payload
  -> normalize values
  -> score by assessment type
  -> create immutable attempt transactionally
  -> write mission-specific result rows
  -> update session submitted
  -> emit events
  -> return result summary
```

### 28.3 Testing Guidance

Generated implementations should include tests for:

- Attempt limit enforcement.
- Mission order enforcement.
- Autosave does not create attempt.
- Session submit creates exactly one attempt.
- Duplicate submit handling.
- Attempt immutability.
- Timer expiration policy.
- Readiness conditional validation.
- Typing diff and WPM calculation.
- CRM required fields.
- CRM source card mapping.
- Spreadsheet cell scoring.
- Data quality correction scoring.
- Auto-pass threshold.
- Auto-pass does not qualify Volunteer.
- Expected answers hidden during active assessment.
- Practice score does not affect official score.
- Historical template/dataset reproducibility.

### 28.4 AI Must Not

AI tools must not:

- Treat draft sessions as official attempts.
- Let Volunteers exceed five official attempts.
- Make speed more important than accuracy.
- Expose expected answers during active assessment.
- Qualify Volunteers automatically after auto-pass.
- Unlock training from the scoring engine alone.
- Mutate official attempt records.
- Delete scoring context required for audit.
- Hard-code scoring in a way that cannot be traced to assessment rules.

### 28.5 AI May

AI tools may:

- Add configurable scoring presets.
- Add fuzzy matching for handwritten or address fields.
- Add richer feedback categories.
- Add item-level scoring breakdowns.
- Add heatmaps for common typing mistakes as a future analytics feature.
- Add async scoring jobs if result state remains clear and reliable.

---

## 29. Change Control

Any Assessment Engine change that alters assessment order, attempt limits, scoring reproducibility, official attempt immutability, practice-session boundaries, auto-pass behavior, Admin review handoff, training unlock, or Data Dictionary field meaning must be approved and reflected in this document before implementation.

| Version | Date | Change Summary | Author |
|---|---|---|---|
| 1.0 | 2026-07-09 | Initial implementation-ready Assessment Engine specification created from approved DEAP source documents, Data Dictionary, Functional Specification, Database Design, and API Specification. | Codex |

