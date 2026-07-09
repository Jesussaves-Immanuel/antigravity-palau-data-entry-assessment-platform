# 14. Analytics and Reporting

## Metadata

| Field | Value |
| --- | --- |
| Document ID | DAR-001 |
| Document Name | Analytics and Reporting |
| Project | Palau Data Entry Assessment Platform (DEAP) |
| Repository Version | v1.0 |
| Document Version | 1.0 |
| Status | Draft for Implementation |
| Created Date | 2026-07-09 |
| Owner | DEAP Product and Engineering Team |
| Primary Audience | AI coding platforms, software engineers, data engineers, QA engineers, administrators, product owners |
| Source of Truth | Repository documents and approved DEAP requirements |

## Document Purpose

This document defines the implementation-ready specification for DEAP analytics and reporting. Analytics must help Admins understand registration, assessment progress, assessment quality, scoring outcomes, qualification flow, training completion, certification readiness, and operational health.

Analytics is an insight layer only. It must not become an authority for assessment scoring, qualification approval, training unlock, certificate issuance, role permissions, template publication, dataset mutation, or audit creation.

This document gives AI coding platforms a clear contract for metric definitions, reporting views, data sources, dimensions, freshness, permissions, API integration, edge cases, acceptance criteria, and implementation guidance.

## Dependencies

This document depends on and must remain consistent with:

| Dependency | Relationship |
| --- | --- |
| `00_Project_Charter_v1.0.md` | Defines DEAP goals, measurable qualification standards, dashboards, and Admin reporting needs. |
| `01_Requirements_Consolidation.md` | Defines analytics as an approved architecture engine and preserves workflow rules. |
| `02_Domain_Model.md` | Defines entities used as analytics sources: Volunteer, Assessment, Attempt, Review, Training, Certificate, Badge, Notification, and Audit Log. |
| `03_Data_Dictionary.md` | Defines canonical analytics fields `ANA-001` through `ANA-007` and canonical metric keys. |
| `04_Functional_Specification.md` | Defines analytics functional requirements and Admin/Admin Assistant boundaries. |
| `05_UX_UI_Specification.md` | Defines Admin analytics UI requirements, filters, empty states, and dashboard behavior. |
| `06_Design_System.md` | Defines dashboard, table, chart, metric card, accessibility, and responsive display standards. |
| `07_Database_Design.md` | Defines optional `analytics_snapshots` and source tables for metrics. |
| `08_API_Specification.md` | Defines `/api/v1/analytics` endpoint group and access rules. |
| `09_Assessment_Engine.md` | Defines analytics events from assessment sessions and submitted attempts. |
| `11_Gamification_Engine.md` | Defines gamification analytics event boundaries. |
| `12_Training_Module.md` | Defines training completion and attendance data used in reporting. |
| `13_Admin_Portal.md` | Defines Admin dashboard, analytics access, and reporting boundaries. |

## Scope

Analytics and Reporting includes:

- Core operational metrics.
- Assessment performance metrics.
- Volunteer funnel metrics.
- Qualification metrics.
- Training progress metrics.
- Certification metrics.
- Content readiness metrics for templates, datasets, and training modules.
- Gamification summary metrics where useful.
- Audit-friendly reporting metadata.
- Admin analytics dashboards.
- Admin Assistant analytics visibility where permitted.
- Reporting filters and dimensions.
- Optional materialized analytics snapshots.
- Analytics API behavior.
- Export/report guidance where permitted.

Analytics and Reporting does not include:

- Final scoring algorithms.
- Admin qualification decisions.
- Training unlock decisions.
- Certificate issue or revocation.
- Template publication or archive actions.
- Dataset publication or archive actions.
- Audit log creation.
- Private leaderboard or public ranking disclosure.
- External business intelligence platform integration as a v1.0 requirement.

## Mandatory Requirements vs AI Creative Freedom

### Mandatory Requirements

AI coding tools must implement the following exactly:

- Analytics must use canonical field meanings from `03_Data_Dictionary.md`.
- Analytics must include the canonical metric keys defined in this document.
- Analytics must not mutate workflow records.
- Analytics must not approve or reject qualification.
- Analytics must not unlock training.
- Analytics must not issue or revoke certificates.
- Analytics must not modify assessment attempts.
- Analytics must not expose expected answers during active assessments.
- Analytics must not expose private Volunteer data to unauthorized users.
- Admin Assistants may view analytics only where permitted.
- Analytics outputs must show or expose `computed_at` when data is materialized or cached.
- Time-bound metrics must include `metric_period_start` and `metric_period_end`.
- Metric calculations must be reproducible from persisted records or clearly marked as snapshot-based.
- Stale analytics must be identifiable.
- Analytics must preserve the distinction between automatic pass and final qualification.
- Analytics must preserve the distinction between training completion and certificate issue.

### AI Creative Freedom

AI coding tools may choose implementation details for:

- Chart types.
- Dashboard layout.
- Metric card styling.
- Query optimization strategy.
- Live computation versus materialized snapshots.
- Cache duration.
- Export file format where reporting is permitted.
- Dimension picker UI.
- Report grouping and drilldown layout.
- Background recomputation jobs.

Creative freedom must never override workflow rules, role permissions, data privacy, scoring reproducibility, auditability, or Data Dictionary definitions.

## Core Analytics Concepts

### Analytics Metric

An Analytics Metric is a computed numeric value with a stable key, label, optional period, optional dimensions, and computation timestamp.

Canonical fields:

- `ANA-001` `metric_key`
- `ANA-002` `metric_label`
- `ANA-003` `metric_value`
- `ANA-004` `metric_period_start`
- `ANA-005` `metric_period_end`
- `ANA-006` `dimensions`
- `ANA-007` `computed_at`

### Analytics Snapshot

An Analytics Snapshot is an optional materialized metric record stored in `analytics_snapshots`.

Snapshots may be used for:

- Expensive metrics.
- Dashboard performance.
- Periodic reporting.
- Historical metric comparisons.
- Audit-friendly reporting of what was shown at a point in time.

Metrics may also be computed live when performance and consistency requirements are met.

### Dimension

A dimension is a filter or grouping property used to segment metrics.

Approved dimensions include:

- `date_range`
- `assessment_id`
- `assessment_type`
- `mission_key`
- `template_id`
- `template_version`
- `dataset_id`
- `volunteer_status`
- `qualification_status`
- `training_status`
- `certification_status`
- `attempt_number`
- `auto_passed`
- `cohort`
- `source`
- `role`

Additional dimensions may be added if they do not expose sensitive data or change metric meaning.

### Reporting View

A Reporting View is a UI or API response that combines metrics, dimensions, charts, tables, and supporting metadata for Admin decision support.

Reporting views must be read-only unless they link to separate authorized operational workflows.

## Canonical Metrics

The following metric keys are mandatory.

| Metric Key | Label | Definition | Primary Source |
| --- | --- | --- | --- |
| `volunteer_registration_count` | Volunteer Registration Count | Count of registered Volunteers. | `volunteers` |
| `assessment_completion_rate` | Assessment Completion Rate | Completed attempts divided by started sessions. | `assessment_sessions`, `assessment_attempts` |
| `mission_pass_rate` | Mission Pass Rate | Passed attempts divided by submitted attempts per mission. | `assessment_attempts` |
| `average_accuracy_percent` | Average Accuracy Percent | Average field, row, character, or correction accuracy across relevant assessments. | `assessment_attempts`, mission-specific result tables |
| `average_duration_seconds` | Average Duration Seconds | Average completion time by assessment or mission. | `assessment_attempts` |
| `qualification_rate` | Qualification Rate | Qualified Volunteers divided by Volunteers who completed all required assessments. | `volunteers`, `admin_reviews`, `assessment_attempts` |
| `training_completion_rate` | Training Completion Rate | Volunteers who completed training divided by qualified Volunteers. | `volunteers`, `training_progress` |
| `certification_count` | Certification Count | Count of issued certificates. | `certificates` |

## Metric Calculation Rules

### Volunteer Registration Count

Formula:

```text
count(volunteers where registration_status = 'registered')
```

Rules:

- Exclude draft Volunteer profiles unless explicitly reporting draft registrations.
- Blocked or inactive Volunteers may be included only when dimensions make status clear.

### Assessment Completion Rate

Formula:

```text
submitted_attempt_count / started_session_count
```

Rules:

- Started sessions include sessions created for official assessments.
- Submitted attempts include immutable official attempts.
- Practice sessions must be excluded unless the report explicitly labels practice mode.
- Abandoned sessions may lower completion rate if included in started sessions.

### Mission Pass Rate

Formula:

```text
auto_passed_attempt_count / submitted_attempt_count
```

Rules:

- Calculate by mission or assessment.
- Use `ATT-012` for automatic pass.
- Do not treat Admin qualification as mission pass.
- A Volunteer may have multiple attempts; reporting must state whether rate is attempt-based or Volunteer-latest-attempt-based.

### Average Accuracy Percent

Formula:

```text
average(accuracy_percent)
```

Rules:

- Use `ATT-010` where present.
- Mission-specific accuracy fields may feed this metric when normalized to `0` through `100`.
- Exclude attempts where accuracy is not applicable unless explicitly reported as missing.

### Average Duration Seconds

Formula:

```text
average(duration_seconds)
```

Rules:

- Use `ATT-006`.
- Exclude invalid negative durations by validation; if encountered, flag data quality issue.
- Segment by assessment type when possible.

### Qualification Rate

Formula:

```text
qualified_volunteer_count / completed_assessment_sequence_volunteer_count
```

Rules:

- Qualified means `qualification_status = 'qualified'`.
- Automatic pass alone is not qualification.
- Rejected Volunteers must not be counted as qualified.
- Admin review outcome must remain visible where used.

### Training Completion Rate

Formula:

```text
training_completed_volunteer_count / qualified_volunteer_count
```

Rules:

- Training completed means `training_status = 'completed'`.
- Training locked Volunteers are not part of the denominator unless explicitly reporting all Volunteers.
- Live attendance requirements must be reflected through the Training Module completion logic.

### Certification Count

Formula:

```text
count(certificates where certificate_status = 'issued')
```

Rules:

- Revoked certificates must not count as active issued certificates.
- Historical certificate counts may include revoked certificates only if explicitly labeled.
- Certificate issue requires Admin action and training completion.

## Recommended Additional Metrics

The following metrics are recommended but not mandatory for v1.0:

| Metric Key | Purpose |
| --- | --- |
| `review_queue_count` | Count Volunteers awaiting Admin review. |
| `average_attempts_to_pass` | Average number of official attempts needed to auto-pass a mission. |
| `attempt_limit_exhaustion_count` | Count Volunteers who reached attempt limit. |
| `training_in_progress_count` | Count qualified Volunteers currently in training. |
| `certificate_ready_count` | Count training-complete Volunteers awaiting certificate issue. |
| `template_publish_count` | Count published templates by type. |
| `dataset_publish_count` | Count published datasets by type. |
| `badge_award_count` | Count badges awarded by badge code. |
| `source_card_quality_issue_count` | Count dataset or attempt records flagged with data quality issues. |

Recommended metrics must be clearly labeled as additional and must not replace canonical metrics.

## Data Sources

Analytics may read from:

| Source | Analytics Use |
| --- | --- |
| `users` | Active users, roles, last login, Admin activity. |
| `volunteers` | Registration, qualification, training, certification, ready-for-live-Salesforce status. |
| `assessments` | Mission type, attempt limit, passing score, lifecycle status. |
| `assessment_sessions` | Started, active, submitted, abandoned, expired sessions. |
| `assessment_attempts` | Submitted attempt count, score, pass, accuracy, duration, speed. |
| Mission result tables | Typing, CRM, spreadsheet, and quality-specific metrics. |
| `admin_reviews` | Review status, qualification decision, reviewer activity. |
| `assessment_templates` | Template lifecycle, type, version, publish state. |
| `datasets` and `dataset_items` | Dataset lifecycle and source content readiness. |
| `training_modules` | Published and archived training content. |
| `training_progress` | Training status and completion. |
| `live_training_attendance` | Attendance requirements and completion. |
| `certificates` | Certificate issue, revocation, active certificate count. |
| `gamification_profiles` and `badge_awards` | Optional engagement summaries. |
| `notifications` | Notification volume and delivery/read state where useful. |
| `audit_logs` | Operational activity and compliance review. |
| `analytics_snapshots` | Optional materialized metrics. |

Analytics must not read from untrusted client-only state.

## Event Inputs

Analytics may be updated from trusted system events.

Approved events include:

- `session.started`
- `session.autosaved`
- `attempt.submitted`
- `attempt.scored`
- `attempt.failed`
- `attempt.auto_passed`
- `attempt.limit_reached`
- `admin.volunteer_approved`
- `admin.volunteer_rejected`
- `training.unlocked`
- `training.completed`
- `certificate.issued`
- `certificate.revoked`
- `template.published`
- `template.archived`
- `dataset.published`
- `dataset.archived`
- `gamification.badge_awarded`

Events must be derived from trusted backend workflows.

## Reporting Views

### Overview Dashboard

The Overview Dashboard must show:

- Volunteer registration count.
- Assessment completion rate.
- Mission pass rate.
- Average accuracy percent.
- Average duration.
- Qualification rate.
- Training completion rate.
- Certification count.
- Computation timestamp or data freshness indicator.

### Assessment Analytics

Assessment Analytics must show:

- Completion rate by mission.
- Pass rate by mission.
- Average score by mission.
- Average accuracy by mission.
- Average duration by mission.
- Attempt distribution by mission.
- Attempt limit exhaustion count where implemented.

Assessment Analytics must not expose expected answers during active assessments.

### Volunteer Funnel Analytics

Volunteer Funnel Analytics must show:

- Registered Volunteers.
- Volunteers who started assessments.
- Volunteers who submitted each mission.
- Volunteers who auto-passed all required assessments.
- Volunteers awaiting Admin review.
- Qualified Volunteers.
- Volunteers in training.
- Training-complete Volunteers.
- Certified Volunteers.

The funnel must clearly label that automatic pass is not final qualification.

### Training Analytics

Training Analytics must show:

- Qualified Volunteers.
- Training unlocked count.
- Training in-progress count.
- Training completion rate.
- Module completion rates.
- Live attendance completion where configured.
- Volunteers ready for certification review.

Training completion must not be shown as certificate issue.

### Certification Analytics

Certification Analytics must show:

- Certificate ready count.
- Active issued certificate count.
- Revoked certificate count where permitted.
- Certificate issue trend.
- Ready-for-live-Salesforce count.

Certificate analytics must distinguish issued certificates from certification eligibility.

### Content Analytics

Content Analytics should show:

- Draft templates.
- Published templates.
- Archived templates.
- Draft datasets.
- Published datasets.
- Archived datasets.
- Published training modules.
- Archived training modules.
- Content gaps affecting assessment or training availability.

### Audit and Operations Reports

Audit and Operations Reports may show:

- Admin approval count.
- Rejection count and reason categories where appropriate.
- Certificate issue and revocation counts.
- Template publication activity.
- Dataset publication activity.
- Training attendance recording activity.
- Failed or blocked permission attempts where permitted.

Sensitive audit details must remain in the Audit Log viewer, not broad analytics charts, unless security policy permits.

## Filters and Dimensions

Analytics screens should support:

- Date range.
- Mission or assessment.
- Assessment type.
- Qualification status.
- Training status.
- Certification status.
- Attempt number.
- Auto-pass state.
- Template version.
- Dataset.
- Cohort where implemented.

Filters must:

- Use stable keys.
- Preserve metric meaning.
- Show active filter state.
- Support empty result states.
- Avoid silently changing denominators without visible context.

## Freshness and Snapshot Rules

Analytics may be live or materialized.

Live metric requirements:

- Query must be derived from trusted persistent records.
- Query must perform acceptably for Admin dashboard use.
- Response should include generated timestamp.

Snapshot metric requirements:

- Store `computed_at`.
- Store period start and end for time-bound metrics.
- Store dimensions used to compute the metric.
- Show stale state when data is older than the configured freshness window.
- Allow recomputation through trusted background job or Admin-only operational process where implemented.

If snapshot data is stale, the UI must not pretend it is real-time.

## Privacy and Access Rules

Analytics access is role-restricted.

| Role | Analytics Access |
| --- | --- |
| Admin | Full analytics access. |
| Admin Assistant | Analytics access only where permitted; no final action controls. |
| Volunteer | No Admin analytics access. Volunteer may see own dashboard metrics only. |
| Public user | No analytics access. |

Analytics must not expose:

- Expected answers during active assessments.
- Private Volunteer details to unauthorized users.
- Sensitive audit details outside approved audit views.
- Certificate revocation details beyond authorized roles.
- Source-card data beyond authorized operational review.

## API Contract Alignment

Analytics implementation must align with `08_API_Specification.md`.

Required endpoints:

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/analytics/overview` | Core dashboard metrics. |
| `GET /api/v1/analytics/assessments` | Assessment-level metrics. |
| `GET /api/v1/analytics/volunteers` | Volunteer funnel and status metrics. |

Recommended query parameters:

| Parameter | Purpose |
| --- | --- |
| `from` | Start date or datetime. |
| `to` | End date or datetime. |
| `assessmentId` | Filter by assessment. |
| `assessmentType` | Filter by mission type. |
| `qualificationStatus` | Filter by qualification status. |
| `trainingStatus` | Filter by training status. |
| `certificationStatus` | Filter by certification status. |
| `cohort` | Filter by cohort if implemented. |
| `granularity` | Group by day, week, month, or total where implemented. |

Response payloads must include:

- Metric key.
- Metric label.
- Metric value.
- Period start and end where applicable.
- Dimensions where applicable.
- Computed timestamp.
- Data freshness metadata where applicable.

## Database Alignment

Analytics may use the optional `analytics_snapshots` table from `07_Database_Design.md`.

Required fields when materialized:

| Field | Requirement |
| --- | --- |
| `metric_key` | Stable canonical key. |
| `metric_label` | User-visible label. |
| `metric_value` | Numeric metric value. |
| `metric_period_start` | Required for time-bound snapshots. |
| `metric_period_end` | Required for time-bound snapshots. |
| `dimensions` | JSON dimension values where used. |
| `computed_at` | Required timestamp of calculation. |

If metrics are computed live, equivalent response fields must still be available in the API response.

## Reporting and Export Rules

Reporting exports may be added if permitted.

Export requirements:

- Respect role permissions.
- Use the same filtered dataset visible in the UI.
- Include generated timestamp.
- Include filter metadata.
- Avoid exporting expected answers.
- Avoid exporting private Volunteer data to unauthorized roles.
- Mark whether metrics are live or snapshot-based.

Recommended formats:

- CSV for tabular summaries.
- XLSX for Admin operational reporting if spreadsheet tooling is implemented.
- PDF for formal summary reports if later approved.

## Functional Requirements

### DAR-FR-001: Provide Overview Analytics

The system must provide overview analytics for Admin dashboard use.

Acceptance criteria:

- Canonical core metrics are returned.
- `computed_at` or equivalent generated timestamp is present.
- Metrics are readable by Admin users.
- Admin Assistant access is controlled by permission.

### DAR-FR-002: Provide Assessment Analytics

The system must provide assessment-level analytics.

Acceptance criteria:

- Completion rate, pass rate, accuracy, duration, and attempt distribution can be viewed by mission.
- Practice data is excluded unless explicitly labeled.
- Expected answers are not exposed.

### DAR-FR-003: Provide Volunteer Funnel Analytics

The system must provide funnel reporting from registration to certification.

Acceptance criteria:

- Funnel stages distinguish registration, assessment completion, auto-pass, Admin qualification, training, and certification.
- Automatic pass is not labeled as qualification.
- Training completion is not labeled as certificate issue.

### DAR-FR-004: Provide Training Analytics

The system must provide training progress and completion metrics.

Acceptance criteria:

- Qualified, training in-progress, training completed, and certification-ready counts are visible.
- Live attendance requirements are reflected where configured.
- Training metrics do not unlock certification.

### DAR-FR-005: Provide Certification Analytics

The system must provide certification metrics.

Acceptance criteria:

- Issued certificates are counted.
- Revoked certificates are not counted as active issued certificates.
- Ready-for-live-Salesforce count is distinguishable from certificate-ready count.

### DAR-FR-006: Support Filters and Dimensions

The system must support approved filters and dimensions.

Acceptance criteria:

- Date range filtering works.
- Mission or assessment filtering works where applicable.
- Status filtering works where applicable.
- Active filter state is visible in UI and response metadata.

### DAR-FR-007: Support Snapshot or Live Metrics

The system must support either live computation or materialized snapshots.

Acceptance criteria:

- Live metrics include generated timestamp.
- Snapshot metrics include `computed_at`.
- Stale snapshots are identifiable.
- Metric definitions remain consistent regardless of computation mode.

### DAR-FR-008: Preserve Read-Only Analytics Boundary

The system must keep analytics read-only.

Acceptance criteria:

- Analytics endpoints do not approve qualification.
- Analytics endpoints do not unlock training.
- Analytics endpoints do not issue or revoke certificates.
- Analytics endpoints do not mutate attempts, templates, datasets, or audit logs.

### DAR-FR-009: Support Reporting Exports Where Permitted

The system may support exports for authorized reporting.

Acceptance criteria:

- Export uses current filters.
- Export includes generated timestamp and filter metadata.
- Export respects role permissions.
- Export does not leak restricted data.

### DAR-FR-010: Surface Data Quality and Freshness

The system must communicate analytics freshness and data limitations.

Acceptance criteria:

- Empty states explain when no data exists.
- Stale snapshots are labeled.
- Missing source data is surfaced as unavailable rather than fabricated.
- Invalid source values are excluded or flagged according to metric rules.

## Business Rules

| Rule ID | Rule |
| --- | --- |
| DAR-BR-001 | Analytics is read-only insight and must not mutate workflow state. |
| DAR-BR-002 | Analytics must not qualify Volunteers. |
| DAR-BR-003 | Analytics must not unlock training. |
| DAR-BR-004 | Analytics must not issue or revoke certificates. |
| DAR-BR-005 | Analytics must not mutate submitted attempts. |
| DAR-BR-006 | Analytics must not expose expected answers during active assessments. |
| DAR-BR-007 | Admin Assistants may view analytics only where permitted. |
| DAR-BR-008 | Automatic pass and final qualification must remain distinct. |
| DAR-BR-009 | Training completion and certificate issue must remain distinct. |
| DAR-BR-010 | Revoked certificates must not count as active issued certificates. |
| DAR-BR-011 | Practice data must be excluded from official metrics unless explicitly labeled. |
| DAR-BR-012 | Time-bound metrics must include period boundaries. |
| DAR-BR-013 | Cached or materialized metrics must expose computation timestamp. |
| DAR-BR-014 | Metric definitions must remain stable and traceable to source records. |

## Non-Functional Requirements

| Requirement ID | Requirement |
| --- | --- |
| DAR-NFR-001 | Analytics queries must perform acceptably for Admin dashboard use. |
| DAR-NFR-002 | Metric calculations must be deterministic and reproducible. |
| DAR-NFR-003 | Analytics APIs must enforce authorization server-side. |
| DAR-NFR-004 | Analytics UI must be accessible and readable without color alone. |
| DAR-NFR-005 | Charts must not obscure numeric metric values. |
| DAR-NFR-006 | Analytics responses must not leak restricted fields. |
| DAR-NFR-007 | Snapshot jobs must be safe to retry where implemented. |
| DAR-NFR-008 | Analytics must degrade gracefully when source data is missing or delayed. |
| DAR-NFR-009 | Reporting exports must include metadata needed to interpret results. |
| DAR-NFR-010 | Analytics implementation must support future metrics without redefining canonical fields. |

## Edge Cases

| Edge Case ID | Scenario | Required Behavior |
| --- | --- | --- |
| DAR-EC-001 | Analytics has no source data. | Show empty state and return zero or unavailable according to metric definition. |
| DAR-EC-002 | Snapshot is stale. | Show stale indicator and `computed_at`; allow recomputation if implemented. |
| DAR-EC-003 | Started sessions exist with no submitted attempts. | Completion rate may be zero; do not fabricate attempts. |
| DAR-EC-004 | Practice attempts exist. | Exclude from official metrics unless report explicitly labels practice data. |
| DAR-EC-005 | Volunteer auto-passed but not Admin-qualified. | Count in auto-pass metrics, not qualification metrics. |
| DAR-EC-006 | Volunteer completed training but certificate not issued. | Count in training completion, not certification count. |
| DAR-EC-007 | Certificate was revoked. | Exclude from active issued certificate count; include only in revoked or historical report. |
| DAR-EC-008 | Attempt has missing accuracy value for non-accuracy mission. | Exclude from average accuracy denominator. |
| DAR-EC-009 | Attempt has invalid negative duration due to data error. | Exclude or flag; do not include in average duration. |
| DAR-EC-010 | Admin Assistant opens analytics without permission. | Return `FORBIDDEN` or hide route with permission message. |
| DAR-EC-011 | Analytics export requested by unauthorized role. | Return `FORBIDDEN`. |
| DAR-EC-012 | Filter combination returns no rows. | Show empty state with active filters. |
| DAR-EC-013 | Dashboard count differs from detail list due to refresh timing. | Re-fetch detail list and show latest trusted data. |
| DAR-EC-014 | Source table migration changes field names. | Preserve Data Dictionary contract through adapter or update specs before implementation. |
| DAR-EC-015 | Materialized snapshot job fails midway. | Preserve prior valid snapshot or mark failed; do not publish partial metrics as complete. |

## Acceptance Criteria

Analytics and Reporting is accepted when:

- Overview analytics returns all canonical metrics.
- Assessment analytics shows completion, pass, accuracy, duration, and attempts by mission.
- Volunteer funnel analytics distinguishes registration, assessment completion, auto-pass, qualification, training, and certification.
- Training analytics distinguishes training unlock, in-progress, completion, and certification readiness.
- Certification analytics distinguishes eligibility, issued certificates, revoked certificates, and ready-for-live-Salesforce state.
- Metrics include `computed_at` or generated timestamp.
- Time-bound metrics include period start and end.
- Filters and dimensions preserve metric meaning.
- Admin users can access analytics.
- Admin Assistant access is permission-controlled.
- Analytics does not mutate workflow records.
- Analytics does not expose expected answers during active assessments.
- Analytics follows API contracts in `08_API_Specification.md`.
- Analytics follows Data Dictionary fields in `03_Data_Dictionary.md`.
- Analytics follows UI and design requirements in `05_UX_UI_Specification.md` and `06_Design_System.md`.

## AI Implementation Guidance

AI coding tools should implement analytics as a read-only reporting subsystem backed by trusted source records and optional materialized snapshots.

### Recommended Implementation Modules

Recommended modules:

- `AnalyticsService`
- `MetricDefinitionRegistry`
- `MetricQueryService`
- `AnalyticsSnapshotService`
- `AnalyticsEventConsumer`
- `AnalyticsAccessPolicy`
- `AnalyticsExportService`
- `OverviewAnalyticsController`
- `AssessmentAnalyticsController`
- `VolunteerAnalyticsController`
- `AnalyticsDashboard`
- `MetricCard`
- `MetricChart`
- `AnalyticsFilterBar`

### Server-Side Rules

Server-side implementation must:

- Enforce Admin or permitted Admin Assistant access.
- Use canonical metric definitions.
- Keep analytics endpoints read-only.
- Exclude restricted data from unauthorized responses.
- Include freshness metadata.
- Keep practice data separate from official metrics.
- Preserve automatic pass versus qualification distinction.
- Preserve training completion versus certificate issue distinction.

### Client-Side Rules

Client-side implementation should:

- Show metric cards with clear labels and values.
- Show charts with visible numeric values.
- Show active filters.
- Show empty states.
- Show stale-data indicators.
- Avoid using analytics charts as mutation controls.
- Disable or hide analytics routes for unauthorized roles.
- Link metrics to operational detail screens only when the user has permission.

### Testing Guidance

Automated tests should cover:

- Overview metric calculations.
- Assessment completion rate.
- Mission pass rate.
- Average accuracy.
- Average duration.
- Qualification rate excludes auto-pass-only Volunteers.
- Training completion rate uses qualified Volunteers as denominator.
- Certification count excludes revoked certificates.
- Practice data exclusion.
- Date range filters.
- Status filters.
- Snapshot freshness metadata.
- Admin access allowed.
- Admin Assistant access permission-controlled.
- Volunteer access denied.
- Analytics endpoints do not mutate workflow records.
- Expected answers are not included in analytics responses.

### AI Coding Guardrails

AI coding tools must not:

- Use analytics as a qualification engine.
- Use analytics as a training unlock engine.
- Use analytics as a certificate issue engine.
- Mutate attempts from analytics.
- Expose expected answers through reports.
- Mix practice and official metrics without labels.
- Count auto-pass as final qualification.
- Count training completion as certificate issue.
- Count revoked certificates as active certificates.
- Add public leaderboards with private performance data.

AI coding tools may:

- Add additional read-only metrics.
- Add export functionality for permitted roles.
- Add drilldowns to existing authorized detail views.
- Add materialized views or snapshots.
- Add scheduled recomputation jobs.
- Add cohort filters.
- Add content readiness metrics.

## Traceability Matrix

| Analytics Area | Source Dependency | Implementation Target |
| --- | --- | --- |
| Analytics fields | `03_Data_Dictionary.md` | `ANA-001` through `ANA-007` |
| Snapshot storage | `07_Database_Design.md` | `analytics_snapshots` |
| Analytics APIs | `08_API_Specification.md` | `/api/v1/analytics` |
| Assessment metrics | `09_Assessment_Engine.md` | Attempts and analytics events |
| Volunteer funnel | `04_Functional_Specification.md` | Volunteer and Admin review states |
| Training metrics | `12_Training_Module.md` | Training progress and live attendance |
| Certification metrics | `04_Functional_Specification.md`, `13_Admin_Portal.md` | Certificates and ready-for-live-Salesforce state |
| Admin UI | `05_UX_UI_Specification.md`, `06_Design_System.md` | `/admin/analytics` |
| Permissions | `08_API_Specification.md`, `13_Admin_Portal.md` | Admin and Admin Assistant access |
| Audit boundary | `13_Admin_Portal.md` | Read-only operational reporting |

## Completion Standard

Analytics and Reporting is complete when DEAP can provide authorized Admin users with accurate, traceable, permission-controlled, read-only operational metrics across registration, assessment, qualification, training, certification, content readiness, and system health without altering workflow decisions or exposing restricted data.
