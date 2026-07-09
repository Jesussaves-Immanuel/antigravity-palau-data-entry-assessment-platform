# DEAP — Requirements Consolidation Report

Document ID: DDR-001

Version: 1.0

## 1. Sources of Truth

| Source                         | Purpose                                                     |
| ------------------------------ | ----------------------------------------------------------- |
| Business Requirements          | Defines workflow, roles, qualification rules, and training. |
| Google Form                    | Defines Volunteer Readiness assessment.                     |
| Church Participation Card      | Defines real-world data-entry source document.              |
| Salesforce Reverse Engineering | Defines production workflow, fields, and navigation.        |

## 2. Canonical Workflow

Volunteer Registration

Readiness Assessment

Typing Assessment

CRM Simulation

Spreadsheet Simulation

Data Quality Challenge

Automatic Scoring

Admin Approval

Training

Certification

Ready for Salesforce

## 3. Mission 1 — Volunteer Readiness

Fields:

* Full Name

* Phone Number

* Email Address

* Age

* Home Address

* Data Entry Experience (Yes/No)

* Experience Description

* Excel Proficiency (1–5)

* Salesforce Experience (Yes/No)

* Own Laptop (Yes/No)

* Available Days

* Typing Confidence

## 4. CRM Simulation Workflow

The simulation must mimic the production workflow identified in the Salesforce analysis.

Task A — Organization Registration

* Church / Ministry information.

* Address details.

* Attendance information.

Task B — Contact Registration

* Representative details.

* Phone and email.

* Position.

* Link contact to organization.

Task C — Campaign Assignment

* Assign contact to campaign.

* Record participation status.

## 5. Template Engine Requirements

Admins and Admin Assistants can:

* Create templates.

* Edit templates.

* Duplicate templates.

* Archive templates.

* Version templates.

* Preview templates.

* Publish templates.

* Map fields to Salesforce, Excel, and internal database fields.

## 6. Assessment Framework

Every assessment consists of:

* Metadata.

* Instructions.

* Time limit.

* Attempt limit.

* Dataset.

* Template (optional).

* Validation rules.

* Scoring rules.

* Feedback rules.

* Gamification rewards.

## 7. Qualification Rules

| Rule               | Value                            |
| ------------------ | -------------------------------- |
| Maximum Attempts   | 5                                |
| Pass Requirement   | Automatic Score + Admin Approval |
| Training Unlock    | After Qualification              |
| Certificate Issued | After Training Completion        |
| Attempt History    | Must be preserved                |

## 8. AI Implementation Boundaries

Mandatory:

* Business workflows.

* Assessment order.

* User roles.

* Qualification logic.

* Template versioning.

* Attempt limits.

* Certification process.

AI Freedom:

* Visual design.

* Responsive behavior.

* Animations.

* Accessibility.

* Dashboard layouts.

* Code organization.

* Performance optimization.

## 9. Approved Architecture

Assessment Engine

Template Engine

Dataset Engine

Gamification Engine

Training Engine

Certification Engine

Analytics Engine

Admin Portal
