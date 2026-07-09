# DEAP — Domain Model

**Document ID:** DMD-001  
**Version:** 1.0  
**Status:** Approved

## Purpose
Define the core business entities, relationships, and ownership rules for the Palau Data Entry Assessment Platform (DEAP).

## Core Entities

### Volunteer
Represents a registered applicant taking assessments.

Owns:
- Profile
- Assessment history
- Training progress
- Certification status
- Gamification profile

### Admin
Full system administrator.

### Admin Assistant
Operational administrator.

Restrictions:
- Cannot approve certifications.
- Cannot change system settings.

### Assessment
Reusable assessment definition.

Types:
- Volunteer Readiness
- Typing Assessment
- CRM Simulation
- Spreadsheet Simulation
- Data Quality Challenge
- Future Plugins

### Assessment Session
Tracks live assessment progress, timer, autosave and resume state.

### Assessment Attempt
Permanent record of one completed assessment attempt.

### Assessment Template
Defines simulation structure.

Contains:
- Sections
- Fields
- Validation
- Salesforce Mapping
- Excel Mapping
- Database Mapping
- Version

### Assessment Section
Logical grouping of fields.

### Assessment Field
Defines one input field.

### Dataset
Collection of simulated records.

### Dataset Item
Single simulated record.

### Training Module
Unlocked after qualification.

### Certificate
Issued after assessment pass, admin approval and training completion.

### Badge
Gamification reward.

### Notification
System communication.

### Audit Log
Immutable history of critical actions.

## Relationships

- Volunteer → many Assessment Sessions
- Volunteer → many Assessment Attempts
- Volunteer → many Notifications
- Volunteer → one Training Progress
- Volunteer → zero or one Certificate
- Assessment → many Templates
- Assessment → many Attempts
- Template → many Sections
- Section → many Fields
- Dataset → many Dataset Items

## Business Rules

- Assessment history is immutable.
- Templates are versioned.
- Maximum attempts = 5.
- Qualification = Automatic Pass + Admin Approval.
- Training unlocks after qualification.

## AI Guidance

### Mandatory
- Preserve entity names.
- Preserve relationships.
- Preserve business rules.

### AI Creative Freedom
- Database technology
- ORM
- Indexing
- Caching
- Performance optimization
