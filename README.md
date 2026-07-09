# Palau Data Entry Assessment Platform (DEAP)

Documentation-first engineering repository for the Palau Data Entry Assessment Platform.

DEAP is a web-based volunteer qualification and training platform that assesses, qualifies, trains, and certifies volunteers for production Salesforce data entry through realistic simulations, measurable assessments, gamification, and structured training.

## Repository Structure

- docs/ - authoritative project specifications and supporting documentation
- app/ - application implementation workspace
- assets/ - static assets and design resources
- prompts/ - prompt templates and AI workflow helpers
- AI_CONTEXT.md - AI-facing repository context summary
- AI_INSTRUCTIONS.md - implementation instructions for AI agents
- PROJECT_STATE.md - current repository and documentation status

## Repository Governance

- **Documentation is the source of truth.** Markdown specifications define business rules.
- **Code must never contradict the documentation.**
- Documents must be read and followed in numerical dependency order before implementation.

## Document Index

| # | Document | Status |
| --- | --- | --- |
| 00 | [Project Charter](docs/specifications/00_Project_Charter_v1.0.md) | Complete |
| 01 | [Requirements Consolidation](docs/specifications/01_Requirements_Consolidation.md) | Complete |
| 02 | [Domain Model](docs/specifications/02_Domain_Model.md) | Complete |
| 03 | [Data Dictionary](docs/specifications/03_Data_Dictionary.md) | Complete |
| 04 | [Functional Specification](docs/specifications/04_Functional_Specification.md) | Complete |
| 05 | [UX/UI Specification](docs/specifications/05_UX_UI_Specification.md) | Complete |
| 06 | [Design System](docs/specifications/06_Design_System.md) | Complete |
| 07 | [Database Design](docs/specifications/07_Database_Design.md) | Complete |
| 08 | [API Specification](docs/specifications/08_API_Specification.md) | Complete |
| 09 | [Assessment Engine](docs/specifications/09_Assessment_Engine.md) | Complete |
| 10 | [Template Engine](docs/specifications/10_Template_Engine.md) | Complete |
| 11 | [Gamification Engine](docs/specifications/11_Gamification_Engine.md) | Complete |
| 12 | [Training Module](docs/specifications/12_Training_Module.md) | Complete |
| 13 | [Admin Portal](docs/specifications/13_Admin_Portal.md) | Complete |
| 14 | [Analytics and Reporting](docs/specifications/14_Analytics_and_Reporting.md) | Complete |
| 15 | [Security and Permissions](docs/specifications/15_Security_and_Permissions.md) | Complete |
| 16 | [AI Context Pack](docs/ai/16_AI_Context_Pack.md) | Complete |
| 17 | [Final AI Build Prompt](docs/ai/17_Final_AI_Build_Prompt.md) | Complete |

## Supporting Documents

| Document | Purpose |
| --- | --- |
| [DEAP Project Handover Pack](docs/research/DEAP_Project_Handover_Pack.md) | Master source-of-truth handover for design decisions |
| [CHANGELOG.md](docs/operations/CHANGELOG.md) | Repository change history |
| [PROJECT_STATE.md](PROJECT_STATE.md) | Current documentation and implementation status |

## Core Workflow

1. Volunteer registers and completes five sequential assessment missions.
2. Automatic scoring produces pass/fail; Admin approval is required for qualification.
3. Training unlocks only after qualification.
4. Certificate is issued by Admin only after training completion.
5. Gamification motivates without altering scoring or qualification rules.

## Primary Audience

- AI coding platforms
- Software engineers
- QA engineers
- Product owners
- Administrators

## License

See repository owner for licensing terms.
