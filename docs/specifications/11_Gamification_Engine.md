# 11. Gamification Engine

## Metadata

| Field | Value |
| --- | --- |
| Document ID | DGE-001 |
| Document Name | Gamification Engine |
| Project | Palau Data Entry Assessment Platform (DEAP) |
| Repository Version | v1.0 |
| Document Version | 1.0 |
| Status | Draft for Implementation |
| Created Date | 2026-07-09 |
| Owner | DEAP Product and Engineering Team |
| Primary Audience | AI coding platforms, software engineers, QA engineers, product owners, administrators |
| Source of Truth | Repository documents and approved DEAP requirements |

## Document Purpose

This document defines the implementation-ready specification for the DEAP Gamification Engine. The Gamification Engine motivates Volunteers through XP, badges, rank progression, progress indicators, milestone celebrations, and dashboard summaries while preserving assessment integrity.

Gamification is a motivational layer only. It must never replace scoring, Admin review, qualification, training unlock, certificate issuance, assessment attempt limits, or audit requirements.

This document gives AI coding platforms a clear contract for gamification data, events, reward rules, idempotency, anti-abuse protections, role permissions, APIs, UI integration, acceptance criteria, and implementation boundaries.

## Dependencies

This document depends on and must remain consistent with:

| Dependency | Relationship |
| --- | --- |
| `00_Project_Charter_v1.0.md` | Defines approved gamification features: XP, badges, rank progression, progress bars, milestone celebrations, and performance dashboard. |
| `01_Requirements_Consolidation.md` | Defines consolidated workflow, qualification, training, and gamification expectations. |
| `02_Domain_Model.md` | Defines Badge as a core gamification reward and Volunteer ownership of a Gamification Profile. |
| `03_Data_Dictionary.md` | Defines canonical fields `GAM-001` through `GAM-004` and `BAD-001` through `BAD-007`. |
| `04_Functional_Specification.md` | Defines functional gamification behavior and dashboard integration. |
| `05_UX_UI_Specification.md` | Defines Volunteer dashboard, gamification display, progress, and milestone UI requirements. |
| `06_Design_System.md` | Defines gamification visual standards and accessibility rules. |
| `07_Database_Design.md` | Defines `gamification_profiles`, `badges`, and `badge_awards`. |
| `08_API_Specification.md` | Defines `/api/v1/gamification` endpoint group and response/error conventions. |
| `09_Assessment_Engine.md` | Defines gamification event emission after assessment milestones. |
| `10_Template_Engine.md` | Defines optional template and assessment reward configuration through approved assessment metadata. |

## Scope

The Gamification Engine includes:

- Gamification profile initialization.
- XP award processing.
- Badge definition management.
- Badge award processing.
- Rank calculation.
- Milestone recognition.
- Progress summary generation.
- Volunteer dashboard gamification data.
- Admin badge configuration support.
- Gamification event handling.
- Idempotency and duplicate-award prevention.
- Audit and analytics event emission.

The Gamification Engine does not include:

- Assessment scoring calculations.
- Admin qualification decisions.
- Training unlock decisions.
- Certificate issuance or revocation.
- Attempt limit enforcement.
- Template publication rules.
- Analytics dashboard calculations beyond gamification-specific summaries.
- Social leaderboards unless explicitly approved later.

## Mandatory Requirements vs AI Creative Freedom

### Mandatory Requirements

AI coding tools must implement the following exactly:

- Gamification must not imply final qualification.
- XP, badges, and rank must not qualify a Volunteer.
- XP, badges, and rank must not unlock training.
- XP, badges, and rank must not issue or revoke certificates.
- Gamification must not allow Volunteers to exceed the maximum official attempt limit of `5`.
- Practice activity must not affect official scoring or qualification.
- Official gamification rewards derived from assessment outcomes must be based on immutable submitted attempts or approved workflow events.
- Duplicate XP awards must be prevented for non-repeatable events.
- Duplicate badge awards must be prevented unless repeatable badges are explicitly approved.
- Gamification updates must be auditable.
- Badge definitions must use stable unique `badge_code` values.
- Gamification profile `xp_total` must never be negative.
- Gamification must not expose expected answers during active assessments.
- Gamification must respect role-based access controls.
- Gamification UI must be accessible and must not obscure critical assessment results or next actions.

### AI Creative Freedom

AI coding tools may choose implementation details for:

- XP point amounts.
- Rank names.
- Badge artwork.
- Badge descriptions.
- Milestone celebration animation style.
- Dashboard visualization style.
- Internal event bus implementation.
- Reward rule configuration format.
- Caching strategy.
- Background job processor.
- Admin badge management UI refinements.

Creative freedom must never override assessment integrity, qualification, training, certification, authorization, audit, or data dictionary requirements.

## Core Concepts

### Gamification Profile

A Gamification Profile stores the Volunteer gamification summary.

Canonical table:

- `gamification_profiles`

Canonical fields:

- `GAM-001` `volunteer_id`
- `GAM-002` `xp_total`
- `GAM-003` `rank`
- `GAM-004` `badges_earned_count`

Each Volunteer must have zero or one active Gamification Profile. The profile may be created during Volunteer registration or lazily created when the first gamification event is processed.

### XP

XP is a non-negative integer reward total used to show progress and motivation.

XP must:

- Be awarded only from approved reward events.
- Be calculated deterministically.
- Never become negative.
- Never replace assessment scores.
- Never imply qualification.

### Rank

Rank is a display label derived from XP total or approved milestone state.

Rank may be configurable. Example rank ladder:

| Rank | Minimum XP |
| --- | ---: |
| `new_recruit` | 0 |
| `data_ready` | 100 |
| `accuracy_builder` | 250 |
| `crm_practitioner` | 500 |
| `quality_specialist` | 800 |
| `mission_ready` | 1200 |

Rank names and thresholds are AI creative freedom unless later product policy fixes them. Rank must not be used as a qualification gate.

### Badge

A Badge is a reusable achievement definition.

Canonical table:

- `badges`

Canonical fields:

- `BAD-001` `badge_code`
- `BAD-002` `badge_name`
- `BAD-003` `badge_description`

### Badge Award

A Badge Award records that a Volunteer earned a Badge.

Canonical table:

- `badge_awards`

Canonical fields:

- `BAD-004` `volunteer_id`
- `BAD-005` `badge_id`
- `BAD-006` `awarded_at`
- `BAD-007` `award_reason`

Badge Awards must be append-only for normal users. Revocation is not part of v1.0 gamification unless later governance approves it.

### Milestone

A milestone is a significant event worthy of feedback, such as completing a mission, passing all assessments automatically, receiving Admin qualification, completing training, or receiving a certificate.

Milestones may display celebrations, but they must not obscure required next steps or critical warnings.

## Approved Reward Sources

Gamification rewards may be triggered by:

| Source | Reward Eligibility |
| --- | --- |
| Volunteer registration completed | May award onboarding XP or badge. |
| Mission started | May award small engagement XP if configured. |
| Mission submitted | May award completion XP when a valid attempt is created. |
| Mission auto-passed | May award performance XP or badge. |
| First-attempt mission pass | May award badge if configured. |
| All missions auto-passed | May award badge, but must still require Admin review for qualification. |
| Admin qualification approved | May award badge or XP after Admin decision. |
| Training module completed | May award training XP or badge after qualification. |
| Live training attended | May award attendance badge if configured. |
| Certificate issued | May award certificate milestone badge. |

Rewards must not be triggered by:

- Viewing a page repeatedly.
- Refreshing the dashboard.
- Autosave activity alone.
- Failed API retry duplicates.
- Unsubmitted draft sessions.
- Administrative correction unless explicitly recorded as a reward event.
- Direct client-side claims without server validation.

## Reward Event Model

The engine should process structured reward events.

Recommended event fields:

| Field | Required | Description |
| --- | --- | --- |
| `event_id` | Yes | Unique event identifier for idempotency. |
| `event_type` | Yes | Machine-readable reward event type. |
| `volunteer_id` | Yes | Volunteer receiving the reward. |
| `source_entity_type` | Yes | Source object such as `assessment_attempt`, `admin_review`, `training_progress`, or `certificate`. |
| `source_entity_id` | Yes | Source record identifier. |
| `occurred_at` | Yes | Timestamp of the source event. |
| `payload` | No | Structured event details. |
| `created_by` | No | User or system actor that created the event. |

Recommended event types:

- `volunteer.registered`
- `mission.started`
- `mission.submitted`
- `mission.auto_passed`
- `mission.first_attempt_pass`
- `mission.all_auto_passed`
- `admin.qualification_approved`
- `training.module_completed`
- `training.live_attended`
- `certificate.issued`

## Reward Rule Model

Reward rules define how events become XP and badge awards.

Recommended rule fields:

| Field | Required | Description |
| --- | --- | --- |
| `rule_code` | Yes | Stable unique rule identifier. |
| `event_type` | Yes | Event type the rule listens to. |
| `xp_award` | Yes | Non-negative XP amount. |
| `badge_code` | No | Badge to award when rule matches. |
| `repeatable` | Yes | Whether the same Volunteer can receive the reward multiple times. |
| `conditions` | No | Additional deterministic conditions. |
| `enabled` | Yes | Whether the rule is active. |

Example reward rule:

```json
{
  "rule_code": "mission_first_attempt_pass",
  "event_type": "mission.first_attempt_pass",
  "xp_award": 75,
  "badge_code": "FIRST_PASS",
  "repeatable": false,
  "conditions": {
    "attempt_number": 1,
    "auto_passed": true
  },
  "enabled": true
}
```

## Default Reward Catalog

The following default catalog is recommended for v1.0 seed data. Product owners may adjust XP values before launch.

| Rule Code | Event Type | Suggested XP | Suggested Badge | Repeatable |
| --- | --- | ---: | --- | --- |
| `registration_complete` | `volunteer.registered` | 25 | `WELCOME_READY` | No |
| `mission_submitted` | `mission.submitted` | 50 | None | Yes, once per official submitted attempt |
| `mission_auto_passed` | `mission.auto_passed` | 100 | `MISSION_PASS` | Yes, once per mission |
| `mission_first_attempt_pass` | `mission.first_attempt_pass` | 75 | `FIRST_PASS` | Yes, once per mission |
| `all_missions_auto_passed` | `mission.all_auto_passed` | 200 | `ASSESSMENT_FINISHER` | No |
| `admin_qualified` | `admin.qualification_approved` | 150 | `QUALIFIED_VOLUNTEER` | No |
| `training_completed` | `training.module_completed` | 100 | `TRAINING_COMPLETE` | Yes, once per module |
| `certificate_issued` | `certificate.issued` | 200 | `CERTIFIED_READY` | No |

Mandatory clarification:

- `ASSESSMENT_FINISHER` must not mean qualified.
- `QUALIFIED_VOLUNTEER` may be awarded only after Admin qualification approval.
- `CERTIFIED_READY` may be awarded only after certificate issue.

## Badge Definition Guidance

Recommended badge seed definitions:

| Badge Code | Badge Name | Purpose |
| --- | --- | --- |
| `WELCOME_READY` | Welcome Ready | Awarded after registration/profile setup. |
| `MISSION_PASS` | Mission Passed | Awarded after an official mission auto-pass. |
| `FIRST_PASS` | First Pass | Awarded after passing a mission on the first official attempt. |
| `ASSESSMENT_FINISHER` | Assessment Finisher | Awarded after all missions are automatically passed. |
| `QUALIFIED_VOLUNTEER` | Qualified Volunteer | Awarded after Admin qualification approval. |
| `TRAINING_COMPLETE` | Training Complete | Awarded after training completion. |
| `CERTIFIED_READY` | Certified Ready | Awarded after certificate issuance. |

Badge names and descriptions may be refined, but badge codes must remain stable once released.

## Processing Flow

The Gamification Engine must process reward events through a trusted server-side workflow.

Required flow:

1. Receive trusted event from Assessment Engine, Admin workflow, Training workflow, or Certification workflow.
2. Validate actor and source event.
3. Validate event idempotency.
4. Load enabled reward rules for the event type.
5. Evaluate rule conditions.
6. Apply XP changes transactionally.
7. Calculate updated rank.
8. Award badges where applicable.
9. Update `badges_earned_count`.
10. Emit audit and analytics events.
11. Return updated gamification summary or complete background job.

Gamification processing must be safe to retry. Retried events must not double-award non-repeatable rewards.

## Idempotency and Duplicate Prevention

Idempotency is mandatory for event-based rewards.

Implementation must prevent:

- Duplicate XP for the same non-repeatable event.
- Duplicate Badge Award for the same Volunteer and Badge unless repeatable badges are explicitly approved.
- XP inflation from API retries.
- XP inflation from duplicate background job execution.
- XP inflation from duplicate client clicks.

Recommended controls:

- Unique processed event key.
- Unique `(volunteer_id, badge_id)` for non-repeatable badges.
- Source entity id plus rule code uniqueness.
- Transactional update of profile and awards.
- Server-generated event records.

If a reward event is retried, the engine should return the existing result or no-op safely.

## Practice Mode Rules

Practice activity may optionally show practice progress, but it must remain separate from official gamification used on Volunteer dashboards unless product policy explicitly allows practice rewards.

Mandatory practice rules:

- Practice scores do not affect qualification.
- Practice attempts do not consume official attempts.
- Practice rewards must be visually and logically distinguishable if implemented.
- Practice rewards must not award official qualification, training, or certificate badges.
- Practice rewards must not appear as official proof of readiness.

Recommended v1.0 approach:

- Do not award official XP for practice activity.
- If practice feedback is needed, show local progress indicators without persistent XP.

## User Interface Requirements

Gamification UI must follow `05_UX_UI_Specification.md` and `06_Design_System.md`.

Volunteer dashboard should show:

- XP total.
- Current rank.
- Progress to next rank if ranks are configured.
- Badge count.
- Earned badges.
- Recent milestone.
- Next valid workflow action.

UI must not:

- Present badges as certificates.
- Present auto-pass badges as final qualification.
- Hide Admin review requirements.
- Hide training lock state.
- Hide certificate requirements.
- Obscure scores, feedback, attempt limits, locked states, or warnings.
- Use celebration motion that blocks critical actions.

Required copy distinction examples:

- "Assessment milestone earned. Admin review is still required for qualification."
- "Training badge earned after training completion."
- "Certificate badge earned. Your official certificate remains available in Certificates."

## Admin Requirements

Administrators must be able to:

- View badge definitions.
- Create badge definitions.
- Edit draft or unused badge definitions where safe.
- Archive or disable badge definitions where supported.
- View Volunteer gamification summaries.
- View badge award history.
- Review reward activity for audit or support.

Admin Assistants may view or support gamification where permitted, but must not gain final approval or certificate powers through gamification workflows.

Direct manual XP changes should not be part of v1.0 unless explicitly approved. If manual adjustment is later approved, it must be audit-only, permission-restricted, reason-required, and append-only.

## API Contract Alignment

Gamification implementation must align with `08_API_Specification.md`.

Required endpoints:

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/gamification/me` | Return authenticated Volunteer XP, rank, badge count, and earned badges. |
| `GET /api/v1/gamification/badges` | Return badge definitions visible to the caller. |
| `POST /api/v1/gamification/badges` | Create badge definition as an authorized Admin. |

Recommended future endpoints, if implemented:

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/admin/gamification/volunteers/{volunteerId}` | Admin view of a Volunteer gamification profile and awards. |
| `GET /api/v1/admin/gamification/events` | Admin reward event audit/support view. |
| `POST /api/v1/admin/gamification/rules` | Admin reward rule configuration, if dynamic rule management is approved. |

Required error behavior:

| Error Code | Required Use |
| --- | --- |
| `UNAUTHENTICATED` | Caller is not authenticated. |
| `FORBIDDEN` | Caller lacks role or ownership permission. |
| `NOT_FOUND` | Requested profile, badge, or award is not visible or does not exist. |
| `VALIDATION_ERROR` | Badge or rule payload is invalid. |
| `DUPLICATE_RECORD` | Badge code or non-repeatable award already exists. |
| `INTERNAL_ERROR` | Unexpected processing failure. |

## Database Alignment

The engine must use the persistence model from `07_Database_Design.md`.

Required tables:

- `gamification_profiles`
- `badges`
- `badge_awards`

Required constraints:

- `gamification_profiles.volunteer_id` unique.
- `gamification_profiles.xp_total` non-negative.
- `badges.badge_code` unique.
- `badge_awards` unique by `(volunteer_id, badge_id)` unless repeatable badges are explicitly approved.

Recommended additional implementation table:

- `gamification_events`

Recommended `gamification_events` columns:

| Column | Purpose |
| --- | --- |
| `id` | Unique event record. |
| `event_id` | External or generated idempotency key. |
| `event_type` | Reward event type. |
| `volunteer_id` | Reward recipient. |
| `source_entity_type` | Source record type. |
| `source_entity_id` | Source record ID. |
| `rule_code` | Reward rule applied. |
| `xp_awarded` | XP awarded by this event. |
| `badge_id` | Badge awarded, if any. |
| `status` | `processed`, `skipped`, or `failed`. |
| `reason` | Processing explanation. |
| `created_at` | Event timestamp. |

This table is recommended for idempotency and auditability. If omitted, equivalent idempotency and audit behavior must be implemented elsewhere.

## Permission Model

| Role | Gamification Permissions |
| --- | --- |
| Volunteer | View own gamification profile, XP, rank, and badges. |
| Admin | View all profiles, manage badge definitions, inspect reward activity, configure approved rules if implemented. |
| Admin Assistant | View and support gamification where granted; cannot use gamification to approve qualification or issue certificates. |
| System | Process trusted reward events and update gamification state. |

All mutation endpoints must enforce server-side authorization.

## Audit Requirements

The system must audit critical gamification actions:

- `gamification.profile_created`
- `gamification.xp_awarded`
- `gamification.rank_updated`
- `gamification.badge_created`
- `gamification.badge_updated`
- `gamification.badge_awarded`
- `gamification.reward_skipped_duplicate`
- `gamification.reward_processing_failed`
- `gamification.rule_created` if dynamic rules are implemented
- `gamification.rule_updated` if dynamic rules are implemented

Audit records must include:

- Actor or system actor.
- Volunteer ID when applicable.
- Badge ID when applicable.
- Rule code when applicable.
- Source entity type.
- Source entity ID.
- XP delta.
- Previous XP total when practical.
- New XP total when practical.
- Timestamp.
- Request or event correlation ID.

## Analytics Integration

Gamification may emit analytics events for:

- XP awarded.
- Badge awarded.
- Rank changed.
- Milestone reached.
- Badge distribution.
- Engagement trend.

Analytics must not use gamification as a substitute for assessment pass rate, qualification rate, training completion rate, or certification count.

## Functional Requirements

### DGE-FR-001: Initialize Gamification Profile

The system must create a Gamification Profile for each Volunteer.

Acceptance criteria:

- Profile references the correct Volunteer.
- `xp_total` starts at `0` unless an approved registration reward is applied transactionally.
- `badges_earned_count` starts at `0`.
- Profile creation is idempotent.

### DGE-FR-002: Process Reward Event

The system must process trusted reward events.

Acceptance criteria:

- Event type is validated.
- Volunteer exists and is eligible to receive the reward.
- Matching enabled reward rules are evaluated.
- Rewards are applied transactionally.
- Duplicate processing is prevented.

### DGE-FR-003: Award XP

The system must award XP according to approved reward rules.

Acceptance criteria:

- XP awards are non-negative.
- `xp_total` never becomes negative.
- XP is not awarded from untrusted client claims.
- XP updates are auditable.

### DGE-FR-004: Calculate Rank

The system must calculate rank from approved rank rules.

Acceptance criteria:

- Rank changes when XP crosses configured threshold.
- Rank is stored on the Gamification Profile.
- Rank does not affect qualification, training unlock, or certification.

### DGE-FR-005: Manage Badge Definitions

The system must allow authorized Admins to create badge definitions.

Acceptance criteria:

- `badge_code` is required and unique.
- `badge_name` is required.
- Invalid badge definitions are rejected.
- Badge creation is audited.

### DGE-FR-006: Award Badges

The system must award badges according to approved reward rules.

Acceptance criteria:

- Badge exists before award.
- Non-repeatable duplicate awards are prevented.
- `awarded_at` is set once.
- `award_reason` is stored when available.
- `badges_earned_count` is updated.

### DGE-FR-007: Show Volunteer Gamification Summary

The system must show Volunteers their gamification summary.

Acceptance criteria:

- Volunteer sees own XP, rank, badge count, and earned badges.
- Volunteer cannot view another Volunteer's private gamification profile.
- UI clearly distinguishes gamification from qualification and certification.

### DGE-FR-008: Support Admin Review of Gamification

The system must allow Admins to inspect gamification state for support and operational oversight.

Acceptance criteria:

- Admin can view Volunteer gamification profile.
- Admin can view earned badges.
- Admin can view relevant reward history where implemented.
- Admin Assistant access is restricted by permission.

### DGE-FR-009: Preserve Assessment Integrity

The system must prevent gamification from changing assessment or qualification outcomes.

Acceptance criteria:

- XP does not change attempt score.
- Badges do not change `auto_passed`.
- Rank does not change `qualification_status`.
- Gamification does not unlock training.
- Gamification does not issue certificates.

### DGE-FR-010: Emit Audit and Analytics Events

The system must emit audit and analytics events for gamification activity.

Acceptance criteria:

- Critical reward activity creates audit records.
- Analytics events are derived from trusted processing.
- Failed reward processing is logged for operations.

## Business Rules

| Rule ID | Rule |
| --- | --- |
| DGE-BR-001 | Gamification must encourage engagement without compromising assessment integrity. |
| DGE-BR-002 | XP, badges, and rank must never qualify a Volunteer. |
| DGE-BR-003 | XP, badges, and rank must never unlock training. |
| DGE-BR-004 | XP, badges, and rank must never issue or revoke certificates. |
| DGE-BR-005 | Assessment scoring remains owned by the Assessment Engine. |
| DGE-BR-006 | Final qualification requires automatic pass plus Admin approval. |
| DGE-BR-007 | Training unlock occurs only after qualification. |
| DGE-BR-008 | Certificate issue occurs only after training completion. |
| DGE-BR-009 | Official attempt limit remains `5`. |
| DGE-BR-010 | Official rewards based on assessment outcomes must come from immutable submitted attempts or trusted workflow events. |
| DGE-BR-011 | Non-repeatable reward events must be idempotent. |
| DGE-BR-012 | Non-repeatable badges must not be duplicated for the same Volunteer. |
| DGE-BR-013 | Badge codes must be stable and unique. |
| DGE-BR-014 | XP total must be non-negative. |
| DGE-BR-015 | Gamification must not expose expected answers during active assessments. |
| DGE-BR-016 | Gamification celebrations must not obscure required next steps or warnings. |
| DGE-BR-017 | Admin Assistants cannot gain final approval or certificate powers through gamification workflows. |

## Non-Functional Requirements

| Requirement ID | Requirement |
| --- | --- |
| DGE-NFR-001 | Reward processing must be idempotent and safe to retry. |
| DGE-NFR-002 | Reward processing should be transactional across XP, rank, badge award, and count updates. |
| DGE-NFR-003 | Gamification summary reads must be fast enough for Volunteer dashboard loading. |
| DGE-NFR-004 | Badge and XP UI must be accessible to keyboard and screen-reader users. |
| DGE-NFR-005 | Gamification data must not leak other Volunteers' private information. |
| DGE-NFR-006 | Reward rule evaluation must be deterministic. |
| DGE-NFR-007 | Gamification events must be auditable. |
| DGE-NFR-008 | Rank and badge display must remain understandable without color alone. |
| DGE-NFR-009 | Gamification must degrade gracefully if reward processing is delayed. |
| DGE-NFR-010 | Gamification architecture must support future reward rules without redesigning assessment scoring. |

## Edge Cases

| Edge Case ID | Scenario | Required Behavior |
| --- | --- | --- |
| DGE-EC-001 | Same reward event is processed twice. | Do not double-award non-repeatable XP or badges. |
| DGE-EC-002 | Volunteer refreshes result page repeatedly. | Do not award additional XP. |
| DGE-EC-003 | Assessment submission succeeds but gamification processing fails. | Preserve submitted attempt; retry gamification safely or log failure. |
| DGE-EC-004 | Badge definition is missing when reward rule references it. | Skip badge award, log processing failure or configuration error, and do not block assessment result. |
| DGE-EC-005 | XP update would become negative. | Reject update and log error. |
| DGE-EC-006 | Volunteer earns all automatic pass badges. | Show milestone, but continue to require Admin review for qualification. |
| DGE-EC-007 | Admin rejects qualification after Volunteer earned assessment badges. | Keep assessment badges unless later revocation policy is approved; show qualification status separately. |
| DGE-EC-008 | Certificate badge exists but certificate is revoked. | Certificate status must be shown from certificate records; badge must not be treated as active certificate proof. |
| DGE-EC-009 | Practice activity produces high performance. | Do not change official XP, qualification, official attempts, or certificates unless practice rewards are explicitly approved and separated. |
| DGE-EC-010 | Admin Assistant attempts to create badge without permission. | Return `FORBIDDEN` and audit if required. |
| DGE-EC-011 | Rank threshold configuration changes. | Recalculate ranks through controlled job or apply new ranks prospectively according to policy. |
| DGE-EC-012 | Badge code is changed after awards exist. | Block change or create new badge definition; preserve historical awards. |
| DGE-EC-013 | Reward event arrives before Gamification Profile exists. | Create profile idempotently and process reward. |
| DGE-EC-014 | Background job retries after partial failure. | Complete missing work without duplicating completed reward effects. |
| DGE-EC-015 | Client sends fake reward event. | Reject; only trusted server workflows may create official reward events. |

## Acceptance Criteria

The Gamification Engine is accepted when:

- A Gamification Profile can be created for a Volunteer.
- XP can be awarded from trusted reward events.
- XP total remains non-negative.
- Rank can be calculated and displayed.
- Badge definitions can be created by authorized Admins.
- Badges can be awarded from trusted reward events.
- Duplicate non-repeatable rewards are prevented.
- Duplicate non-repeatable badges are prevented.
- Volunteer dashboard can display XP, rank, badge count, and earned badges.
- Gamification UI distinguishes rewards from qualification and certification.
- Gamification does not change attempt scores.
- Gamification does not qualify Volunteers.
- Gamification does not unlock training.
- Gamification does not issue or revoke certificates.
- Gamification processing is auditable.
- Gamification APIs follow `08_API_Specification.md`.
- Gamification persistence follows `07_Database_Design.md`.
- Gamification fields follow `03_Data_Dictionary.md`.
- Gamification visual behavior follows `05_UX_UI_Specification.md` and `06_Design_System.md`.

## AI Implementation Guidance

AI coding tools should implement the Gamification Engine as an event-driven motivational subsystem.

### Recommended Implementation Modules

Recommended modules:

- `GamificationService`
- `RewardEventService`
- `RewardRuleService`
- `XpService`
- `RankService`
- `BadgeService`
- `BadgeAwardService`
- `GamificationProfileRepository`
- `BadgeRepository`
- `BadgeAwardRepository`
- `GamificationAuditService`
- `GamificationSummaryPresenter`

### Server-Side Rules

Server-side implementation must:

- Accept only trusted reward sources.
- Validate event idempotency.
- Evaluate enabled reward rules.
- Apply XP and badge updates transactionally.
- Recalculate rank after XP changes.
- Update badge counts after badge awards.
- Enforce role permissions.
- Emit audit records.
- Return structured API errors.

### Client-Side Rules

Client-side implementation should:

- Display XP, rank, and badges as motivational indicators.
- Never present gamification as final qualification.
- Never use badges as certificate substitutes.
- Show locked training and certificate states separately.
- Keep celebration animation subtle and interruptible.
- Provide accessible text for badge names and rank state.
- Avoid triggering reward mutations directly from untrusted UI events.

### Event Integration Guidance

Assessment Engine integration:

- Emit reward event after a valid immutable attempt is created.
- Include attempt ID, assessment ID, attempt number, auto-pass state, score, and mission type where safe.
- Do not include expected answer payloads.

Admin Review integration:

- Emit reward event only after Admin qualification approval.
- Do not emit qualification reward from auto-pass alone.

Training integration:

- Emit reward event only after training completion criteria are satisfied.
- Respect locked training state.

Certification integration:

- Emit reward event only after certificate issue succeeds.
- Do not issue certificate from gamification.

### Testing Guidance

Automated tests should cover:

- Profile creation.
- Profile creation idempotency.
- XP award success.
- Duplicate event no-op behavior.
- Badge definition creation.
- Duplicate badge code rejection.
- Badge award success.
- Duplicate badge award prevention.
- Rank threshold calculation.
- Reward event retry after failure.
- Permission denial for unauthorized badge creation.
- Volunteer cannot read another Volunteer's gamification profile.
- Auto-pass reward does not qualify Volunteer.
- Qualification reward occurs only after Admin approval.
- Training reward occurs only after training completion.
- Certificate badge occurs only after certificate issue.
- Gamification does not expose expected answers.

### AI Coding Guardrails

AI coding tools must not:

- Use XP as a passing score.
- Use badges as qualification proof.
- Use rank as a training unlock condition.
- Use gamification as a certificate issue trigger.
- Let the client directly grant official XP or badges.
- Double-award XP on retries.
- Mutate assessment attempts to apply gamification.
- Expose expected answers in reward events.
- Add public leaderboards without explicit approval.
- Add competitive ranking that reveals private Volunteer performance without explicit approval.

AI coding tools may:

- Add accessible badge artwork.
- Add configurable rank ladders.
- Add milestone animation.
- Add admin-only reward event inspection.
- Add badge filters and categories.
- Add cached gamification summaries.
- Add background reward processing if idempotency is guaranteed.

## Traceability Matrix

| Gamification Area | Source Dependency | Implementation Target |
| --- | --- | --- |
| XP and rank | `00_Project_Charter_v1.0.md`, `03_Data_Dictionary.md` | `gamification_profiles` |
| Badge definitions | `02_Domain_Model.md`, `03_Data_Dictionary.md` | `badges` |
| Badge awards | `03_Data_Dictionary.md`, `07_Database_Design.md` | `badge_awards` |
| Reward events | `09_Assessment_Engine.md` | Trusted event processing |
| Dashboard display | `04_Functional_Specification.md`, `05_UX_UI_Specification.md` | Volunteer dashboard |
| Visual behavior | `06_Design_System.md` | Gamification components |
| API access | `08_API_Specification.md` | `/api/v1/gamification` |
| Qualification boundary | `00_Project_Charter_v1.0.md`, `09_Assessment_Engine.md` | Admin review workflow |
| Training boundary | `04_Functional_Specification.md` | Training workflow |
| Certificate boundary | `04_Functional_Specification.md` | Certification workflow |

## Completion Standard

The Gamification Engine is complete when DEAP can safely motivate Volunteers with XP, badges, ranks, progress, and milestones while preserving assessment integrity, role permissions, attempt limits, qualification rules, training unlock rules, certification rules, auditability, and historical scoring boundaries.
