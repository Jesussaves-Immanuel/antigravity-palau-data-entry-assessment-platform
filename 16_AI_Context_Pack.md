# DEAP - AI Context Pack

Version: 1.0

Status: Approved

## 1. Purpose

This document consolidates the canonical implementation context for AI coding agents, engineering teams, and repository reviewers. Its purpose is to preserve the documentation-first governance model and ensure that implementation work remains aligned with the approved business rules.

## 2. Source of Truth Hierarchy

The following repository documents are the authoritative sources for implementation decisions:

1. [00_Project_Charter_v1.0.md](00_Project_Charter_v1.0.md)
2. [01_Requirements_Consolidation.md](01_Requirements_Consolidation.md)
3. [02_Domain_Model.md](02_Domain_Model.md)
4. [03_Data_Dictionary.md](03_Data_Dictionary.md)
5. [04_Functional_Specification.md](04_Functional_Specification.md)
6. [05_UX_UI_Specification.md](05_UX_UI_Specification.md)
7. [06_Design_System.md](06_Design_System.md)
8. [07_Database_Design.md](07_Database_Design.md)
9. [08_API_Specification.md](08_API_Specification.md)
10. [09_Assessment_Engine.md](09_Assessment_Engine.md)
11. [10_Template_Engine.md](10_Template_Engine.md)
12. [11_Gamification_Engine.md](11_Gamification_Engine.md)
13. [12_Training_Module.md](12_Training_Module.md)
14. [13_Admin_Portal.md](13_Admin_Portal.md)
15. [14_Analytics_and_Reporting.md](14_Analytics_and_Reporting.md)
16. [15_Security_and_Permissions.md](15_Security_and_Permissions.md)

## 3. Canonical Workflow Summary

The approved workflow is:

1. Volunteer registers and logs in.
2. Volunteer completes five sequential assessment missions.
3. Automatic scoring evaluates the attempt.
4. Admin review and approval are required for qualification.
5. Training becomes available only after qualification.
6. Certification is issued only after training completion.
7. The volunteer becomes eligible for live Salesforce data entry operations.

## 4. Non-Negotiable Business Rules

The following rules are mandatory and must not be changed by implementation work:

- Maximum assessment attempts are five.
- Passing requires automatic scoring plus admin approval.
- Training unlocks only after qualification.
- Certificates may be issued only after training completion.
- Templates must support versioning.
- Assessment data must never be overwritten.
- All attempts must be retained for audit and review purposes.
- Admin Assistants may support operations but may not issue final approvals.
- Analytics and reporting must remain read-focused and permission-bound.
- Security controls must preserve role boundaries, immutable records, and auditability.

## 5. Implementation Guardrails

Implementation work may improve architecture, performance, accessibility, visual quality, and developer experience, but it must not change:

- The business workflow.
- User roles and permissions.
- Qualification logic.
- Attempt limits.
- Template versioning rules.
- Certification workflow.
- Assessment order.

## 6. Recommended Build Sequence

The recommended implementation order is:

1. Establish the data model and repository conventions.
2. Implement authentication, roles, and permission boundaries.
3. Build the assessment experience and scoring logic.
4. Implement template and version management.
5. Build training unlock and certification flows.
6. Deliver admin operations and review workflows.
7. Implement analytics and reporting surfaces.
8. Apply security hardening and audit controls.

## 7. Acceptance Checklist

Implementation is considered compliant when:

- The codebase follows the documented workflow.
- No business rule is altered without a corresponding specification update.
- Role-based access is enforced.
- Assessment history and audit data are preserved.
- All implementation changes remain traceable to the approved documentation set.
