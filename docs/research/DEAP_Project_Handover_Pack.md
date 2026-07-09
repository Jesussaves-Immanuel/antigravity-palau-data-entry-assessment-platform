DEAP Project Handover Pack.

# DEAP MASTER PROJECT HANDOVER PACK
## Palau Data Entry Assessment Platform (DEAP)

Version: 1.0
Status: MASTER SOURCE OF TRUTH
Project Stage: Architecture & Engineering Specification
Prepared For: Future ChatGPT Conversations & AI Coding Platforms

---

# IMPORTANT

This document is the official handover package for the DEAP project.

It is intended to preserve every important design decision, engineering decision, business rule, architectural choice, implementation philosophy, and project direction discussed from the beginning of the project.

Every future ChatGPT conversation, AI coding platform, or human developer should treat this document as the authoritative source of truth.

If any future discussion contradicts this document, this document takes precedence unless explicitly revised.

---

# PROJECT OVERVIEW

## Project Name

Palau Data Entry Assessment Platform

(DEAP)

---

## Project Type

Responsive Web Application

Designed primarily for desktop while remaining fully usable on tablets and mobile devices.

---

## Purpose

DEAP exists to assess, qualify, train and certify volunteers before they are granted access to production Salesforce data entry.

The application is intended to eliminate poor data quality by ensuring every volunteer proves competence before touching live data.

DEAP is therefore both an assessment platform and a qualification platform.

Training only begins after qualification.

---

# THE ORIGINAL PROBLEM

The current workflow depends heavily on manual observation by trainers.

Different volunteers perform differently.

There is no standardized way to determine whether someone is actually ready for production Salesforce work.

Some volunteers learn quickly.

Some require additional practice.

Some make frequent typing mistakes.

Some struggle with navigating Salesforce.

Some perform well in typing but poorly when copying information from a physical card.

This project exists to solve that problem.

---

# THE SOLUTION

Build a professional assessment platform that simulates real production work before volunteers gain access to Salesforce.

The application should:

• Evaluate volunteer readiness

• Measure typing ability

• Simulate Salesforce data entry

• Simulate spreadsheet data entry

• Train qualified volunteers

• Certify successful volunteers

• Notify administrators

---

# WHAT DEAP IS

DEAP is:

✔ Assessment Platform

✔ Qualification Platform

✔ Training Platform

✔ Certification Platform

✔ Analytics Platform

✔ Gamified Experience

✔ Administration Portal

✔ Dynamic Template System

✔ Salesforce Workflow Simulator

✔ Spreadsheet Simulation Platform

---

# WHAT DEAP IS NOT

DEAP is NOT:

✘ Salesforce

✘ A Salesforce clone

✘ A Learning Management System

✘ An Online Course

✘ A Typing Website

✘ A Quiz Website

✘ A General Education Platform

---

# PRODUCT VISION

To create the most realistic, engaging, configurable and measurable volunteer assessment platform possible, enabling Palau to confidently deploy only qualified volunteers into live Salesforce data entry.

---

# PRODUCT MISSION

Every volunteer who finishes DEAP should be better prepared for production work than when they started.

Whether they pass immediately or not.

---

# CORE PRODUCT PHILOSOPHY

The following principles are considered permanent unless explicitly changed.

Accuracy before speed.

Quality before quantity.

Assessment before training.

Training before certification.

Certification before production access.

Professional gamification.

Realistic simulations.

Enterprise-level architecture.

Configurable administration.

Long-term maintainability.

AI-assisted implementation.

---

# PRODUCT GOALS

The platform must:

Reduce production data errors.

Improve volunteer confidence.

Standardize volunteer assessment.

Reduce trainer workload.

Provide measurable qualification.

Support future changes without software redevelopment.

Scale to different datasets.

Scale to different forms.

Scale to future assessment types.

---

# TARGET USERS

Primary Users

Volunteer Data Entry Workers

Secondary Users

Administrators

Admin Assistants

Future Trainers

---

# USER ROLES

Volunteer

Responsible for:

Registration

Assessments

Training

Certification

Viewing performance

Downloading certificate

---

Administrator

Responsible for:

Managing volunteers

Managing assessments

Managing templates

Managing datasets

Managing training

Approving certification

Analytics

System management

---

Admin Assistant

Responsible for:

Volunteer support

Dataset management

Training uploads

Template assistance

Reports

Cannot approve certification.

Cannot modify core system settings.

---

Trainer

The trainer is the application itself.

It guides volunteers through every assessment and every training module.

---

# PROJECT SCOPE

Included

Volunteer registration

Authentication

Google login

Email login

Volunteer profile

Readiness assessment

Typing assessment

CRM simulation

Spreadsheet simulation

Data Quality Challenge

Training

Certification

Analytics

Template management

Dataset management

Administration

Gamification

Responsive UI

Audit logs

Notifications

---

Out of Scope

Production Salesforce integration (initial release)

Live synchronization with Salesforce

Real-time collaboration

Offline mode

AI grading of handwriting

OCR-based automatic extraction (future enhancement)

Voice data entry (future enhancement)

---

# SOURCES OF TRUTH

Every engineering decision must be traceable back to one or more of these sources.

Source 1

Business requirements provided by the project owner.

Source 2

Volunteer Readiness Google Form.

Source 3

Church Participation Card.

Source 4

Salesforce workflow analysis produced from Google AI Studio.

No future feature should contradict these sources unless intentionally approved.

---

# DEVELOPMENT PHILOSOPHY

This project will not be built by manually coding first.

It will be engineered first.

Documentation precedes implementation.

Every important decision must exist inside the engineering repository before implementation begins.

---

# AI IMPLEMENTATION PHILOSOPHY

The engineering repository defines:

Business rules

Architecture

Data model

Workflows

Permissions

Validation

Requirements

The AI coding platform is responsible for:

Beautiful UI

Animations

Responsive layouts

Code quality

Architecture implementation

Performance optimization

Accessibility

Best engineering practices

The AI should enhance implementation without changing approved business behaviour.

---

# REPOSITORY PHILOSOPHY

The repository is the project's brain.

The chat is only the workshop.

Future conversations should update the repository rather than relying on conversational memory.

The repository becomes the permanent source of truth.

---

# CURRENT PROJECT STATUS

Architecture Phase

Completed

Requirements Phase

Completed

Domain Modelling

Completed

Engineering Repository

Started

Implementation

Not Started

---

# DOCUMENTS COMPLETED

00_Project_Charter.md

Status: Complete

01_Requirements_Consolidation.md

Status: Complete

02_Domain_Model.md

Status: Complete

---

# NEXT DOCUMENT

03_Data_Dictionary.md

This becomes the master catalogue of every field used anywhere within DEAP.

Every future document references this catalogue.

No field definitions should be duplicated elsewhere.

---

END OF PART 1
# DEAP MASTER PROJECT HANDOVER PACK
## PART 2 — COMPLETE PROJECT HISTORY, DECISION LOG & ENGINEERING DIRECTION

Version: 1.0

---

# HOW THE PROJECT STARTED

The original idea was to build an application that tests prospective Palau data entry volunteers before allowing them to perform actual data entry on Salesforce.

The initial requirement was not to build Salesforce itself, but to build a realistic testing application that mimics the workflow volunteers experience when performing live data entry.

The primary objective was accuracy.

Speed was important, but secondary.

The application needed to determine whether a volunteer is genuinely ready to work on production Salesforce.

---

# INITIAL DISCOVERY

During the first discussions, one major concern emerged.

Simply creating forms would not adequately test volunteers.

Real data entry requires:

• Reading information from physical documents.

• Navigating between sections.

• Understanding workflow.

• Maintaining concentration.

• Typing accurately.

• Handling multiple pages.

• Working under time pressure.

Therefore the application evolved from "typing test" into a realistic assessment platform.

---

# SALESFORCE ANALYSIS DECISION

To understand the production workflow, a recording was made of an experienced volunteer entering data into Salesforce.

Instead of copying Salesforce blindly, we decided to reverse engineer the workflow.

Google AI Studio was selected to analyse the recording.

Seven structured prompts were used to analyse:

- Screen layout
- Navigation
- Input fields
- Validation
- User workflow
- Data relationships
- UI behaviour
- Interaction patterns
- Form progression

The outputs from Google AI Studio became one of the official Sources of Truth.

---

# MAJOR ARCHITECTURAL DECISION #1

DEAP WILL NOT CLONE SALESFORCE

This became one of the most important decisions in the project.

Reason:

Copying Salesforce exactly creates unnecessary complexity, legal considerations, and maintenance burden.

Instead DEAP will recreate:

• Workflow

• Information grouping

• Navigation flow

• Typing experience

• Validation concepts

• Section progression

while using its own visual identity and branding.

The objective is behavioural realism, not visual duplication.

---

# MAJOR ARCHITECTURAL DECISION #2

SIMULATE THE WORK — NOT THE SOFTWARE

Instead of asking:

"Can they use Salesforce?"

The application asks:

"Can they accurately perform the work that Salesforce requires?"

This shifts the focus from software familiarity to data-entry competence.

---

# GOOGLE FORM DECISION

The volunteer readiness questionnaire was chosen as Mission 1.

It captures:

- Personal details
- Experience
- Excel proficiency
- Salesforce familiarity
- Availability
- Confidence
- Equipment readiness

This stage is both registration and the first assessment.

---

# ASSESSMENT PHILOSOPHY

Originally, the idea was simply to give volunteers several tests.

After discussion, the platform evolved into a structured assessment journey.

Every assessment has a clear purpose.

Mission 1
Volunteer Readiness

Mission 2
Typing Accuracy & Speed

Mission 3
CRM Data Entry Simulation

Mission 4
Spreadsheet Simulation

Mission 5
Data Quality Challenge

Each mission evaluates a different competency.

---

# TRAINING DECISION

Originally training was considered part of the assessment.

After discussion this changed.

Final decision:

Assessment comes first.

Training only unlocks after qualification.

Reason:

The purpose of DEAP is to determine who qualifies.

Training prepares qualified volunteers for production work.

---

# CERTIFICATION DECISION

Certification is never automatic.

A volunteer must satisfy ALL conditions.

Automatic assessment pass.

AND

Administrator approval.

AND

Training completed.

Only then can a certificate be issued.

The system also notifies administrators that the volunteer is ready for live Salesforce access.

---

# USER ROLE DECISION

Four roles were approved.

Volunteer

Admin

Admin Assistant

Trainer (the application itself)

The application is responsible for coaching, guiding, providing feedback, and tracking progress.

---

# ATTEMPT POLICY

Maximum official attempts:

5

Immediate retry is permitted.

Every attempt is permanently recorded.

No attempt history may ever be deleted or overwritten.

Practice sessions are stored separately from official attempts.

---

# GAMIFICATION EVOLUTION

Initially, the project considered general gamification.

This was refined significantly.

The platform should feel professional rather than childish.

Approved mechanics:

XP

Coins (virtual currency for motivation, not purchases)

Achievement badges

Mission completion

Rank levels

Progress bars

Milestone celebrations

Performance dashboard

The purpose of gamification is motivation, not entertainment.

---

# TEMPLATE ENGINE DECISION

This became one of the largest architectural improvements.

Instead of hardcoding forms, administrators should manage them.

Templates must support:

Creation

Editing

Publishing

Versioning

Archiving

Previewing

Field mapping

Validation rules

Future church participation cards

Future datasets

Future Salesforce field changes

This ensures the platform remains usable even when business forms evolve.

---

# FIELD MAPPING DECISION

Every field will eventually have a canonical definition.

A field must know:

Business name

Internal name

Database column

Salesforce equivalent

Excel equivalent

Validation rules

Display order

Searchability

Reporting behaviour

Template usage

This will be documented in 03_Data_Dictionary.md.

---

# ASSESSMENT SESSION DECISION

A distinction was introduced between:

Assessment Session

and

Assessment Attempt

Assessment Session represents the live activity while a volunteer is working.

Assessment Attempt represents the final recorded result.

This supports:

Autosave

Recovery

Session tracking

Resume logic (if enabled)

Auditability

---

# ADMIN PHILOSOPHY

Administrators should manage content rather than depend on developers.

Therefore administrators can:

Manage templates

Manage datasets

Manage training

Manage assessments

View analytics

Approve volunteers

Generate reports

The platform should be configurable without software redevelopment.

---

# DOCUMENTATION PHILOSOPHY

A major project decision was to stop relying on conversation history.

Instead, every approved idea becomes a versioned Markdown document.

The repository—not the chat—is the permanent source of truth.

---

# AI COLLABORATION PHILOSOPHY

AI coding tools should not simply follow instructions blindly.

They should contribute engineering expertise where appropriate.

However, they must never alter approved business rules.

Mandatory to preserve:

Business workflows

Assessment order

Qualification rules

Certification process

User roles

Attempt limits

Template versioning

AI may enhance:

UI

UX

Animations

Performance

Accessibility

Architecture

Maintainability

Developer experience

---

# CURRENT PROJECT MILESTONE

The project has completed:

✔ Product definition

✔ Product philosophy

✔ Architecture

✔ Requirements consolidation

✔ Domain modelling

The next milestone is to define every field used anywhere in DEAP.

This will become the Data Dictionary.

Once complete, the Functional Specification, Database Design, APIs, UX, and AI Build Pack can all reference the same canonical field definitions.

---

END OF PART 2

# DEAP MASTER PROJECT HANDOVER PACK
## PART 3 — IMPLEMENTATION ROADMAP, REPOSITORY STRUCTURE & CONTINUATION GUIDE

Version: 1.0

---

# CURRENT PROJECT STATUS

Project Name

Palau Data Entry Assessment Platform (DEAP)

Project Phase

Architecture & Engineering Specification

Overall Progress

Approximately 25%

Current Stage

Beginning detailed engineering documentation before AI implementation.

The project is intentionally documentation-first to minimize ambiguity, reduce AI hallucination, and maximize implementation quality.

---

# COMPLETED DOCUMENTS

## 00_Project_Charter.md

Status

Completed

Defines:

• Vision
• Mission
• Goals
• Scope
• User roles
• Success metrics
• AI philosophy

---

## 01_Requirements_Consolidation.md

Status

Completed

Defines:

• Sources of truth
• Business rules
• Qualification workflow
• Assessment roadmap
• Architecture overview

---

## 02_Domain_Model.md

Status

Completed

Defines:

Core entities

Relationships

Business ownership

Responsibilities

Entity lifecycle

AI guidance

---

# NEXT DOCUMENT

## 03_Data_Dictionary.md

Status

Not Started

Priority

★★★★★ Critical

Purpose

This document becomes the master catalogue for every field used anywhere in DEAP.

Every future document must reference it instead of redefining fields.

Sources for the Data Dictionary:

1. Volunteer Readiness Google Form
2. Church Participation Card
3. Salesforce workflow analysis
4. Spreadsheet assessment
5. Internal system fields

Each field should include:

- Field ID
- Business name
- Internal name
- Database column
- Data type
- UI control
- Validation
- Required/Optional
- Default value
- Salesforce mapping
- Excel mapping
- Report visibility
- Searchability
- Filterability
- Exportability
- Editable by
- Used in which missions
- Notes

---

# ENGINEERING REPOSITORY ROADMAP

The repository will eventually contain the following documents.

00_Project_Charter.md

01_Requirements_Consolidation.md

02_Domain_Model.md

03_Data_Dictionary.md

04_Functional_Specification.md

05_UX_UI_Specification.md

06_Design_System.md

07_Database_Design.md

08_API_Specification.md

09_Assessment_Engine.md

10_Template_Engine.md

11_Gamification_Engine.md

12_Training_Module.md

13_Admin_Portal.md

14_Analytics_and_Reporting.md

15_Security_and_Permissions.md

16_AI_Context_Pack.md

17_Final_AI_Build_Prompt.md

README.md

CHANGELOG.md

---

# IMPLEMENTATION ORDER

The order below is mandatory because each document depends on the previous ones.

1. Project Charter ✅
2. Requirements Consolidation ✅
3. Domain Model ✅
4. Data Dictionary
5. Functional Specification
6. UX/UI Specification
7. Design System
8. Database Design
9. API Specification
10. Assessment Engine
11. Template Engine
12. Gamification Engine
13. Training Module
14. Admin Portal
15. Analytics
16. Security
17. AI Context Pack
18. Final AI Build Prompt

---

# SOURCES OF TRUTH

Every engineering decision must trace back to one or more of these.

Source 1

Business requirements supplied by the project owner.

Source 2

Volunteer Readiness Google Form.

Source 3

Church Participation Card.

Source 4

Salesforce reverse engineering study produced using Google AI Studio.

No feature should contradict these without an explicit design decision.

---

# PRODUCT CONSTITUTION (NON-NEGOTIABLE RULES)

These rules govern the entire project.

1. DEAP is not a Salesforce clone.

2. Business workflows must never be changed without approval.

3. Assessment history is immutable.

4. Training only unlocks after qualification.

5. Certification requires:
   - Automatic pass
   - Admin approval
   - Training completion

6. Maximum official attempts: 5.

7. Practice sessions never affect official scores.

8. Templates are versioned.

9. Admins must be able to create and modify templates without developer involvement.

10. The Data Dictionary is the canonical definition of every field.

11. The repository is the project's source of truth.

12. The chat is only the workshop.

---

# AI IMPLEMENTATION CHARTER

AI coding tools MUST preserve:

- Business logic
- User roles
- Assessment sequence
- Qualification workflow
- Certification rules
- Attempt limits
- Template versioning
- Audit history

AI coding tools MAY improve:

- UI
- UX
- Accessibility
- Animations
- Responsiveness
- Performance
- Code architecture
- Testing
- Maintainability
- Error handling

If an AI proposes a change that affects business behaviour, it should present it as an **Optional Enhancement** rather than implementing it automatically.

---

# OUTSTANDING FUTURE IDEAS (PARKING LOT)

The following ideas were intentionally postponed to avoid expanding the initial scope:

- OCR-based reading of scanned cards
- AI-generated practice datasets
- Voice-assisted data entry
- Team leaderboards
- Seasonal challenges
- AI coaching assistant
- Heatmaps for common typing mistakes
- Keyboard shortcut training
- Offline assessment mode
- Salesforce API integration
- Advanced analytics dashboards
- Adaptive practice recommendations
- Multi-language support

These are not part of Version 1 but should remain documented for future evaluation.

---

# HOW TO CONTINUE THIS PROJECT

Every new ChatGPT conversation should begin by loading:

1. This Project Handover Pack
2. Completed Markdown documents
3. Future project documents

The new conversation should continue the repository without redesigning or reinterpreting approved decisions.

The immediate task is:

Create `03_Data_Dictionary.md` as an enterprise-grade, implementation-ready specification.

---

# MASTER CONTINUATION PROMPT

You are continuing the engineering and architecture of the **Palau Data Entry Assessment Platform (DEAP)**.

Treat the attached handover pack and repository as the complete source of truth.

Do not redesign previously approved decisions.

Do not summarize existing documents.

Continue building the repository exactly where it stopped.

Every document must be:

- Enterprise-grade
- AI-native
- Implementation-ready
- Versioned
- Written in Markdown
- Suitable for AI coding platforms and human engineers

For every document produced:

- Include metadata (ID, version, status)
- State dependencies
- Include business rules
- Include functional requirements
- Include non-functional requirements
- Include edge cases
- Include acceptance criteria
- Include AI implementation guidance
- Clearly separate mandatory requirements from areas where the AI has creative freedom

The next document to produce is:

`03_Data_Dictionary.md`

---

# FINAL NOTE

The objective of this repository is not merely to document DEAP.

The objective is to create a complete engineering specification that enables AI coding tools to build DEAP with minimal ambiguity, while preserving the project's business rules, architectural intent, and long-term maintainability.

END OF MASTER HANDOVER PACK v1.0
