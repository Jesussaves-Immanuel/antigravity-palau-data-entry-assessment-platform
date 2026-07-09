# DEAP - Design System

**Document ID:** DDS-001  
**Version:** 1.0  
**Status:** Draft for Implementation  
**Project:** Palau Data Entry Assessment Platform (DEAP)  
**Repository:** DEAP Repository v1.0  
**Created:** 2026-07-09  
**Owner:** Palau DEAP Product Team  
**Primary Audience:** AI coding platforms, UI engineers, UX designers, frontend developers, QA engineers, product engineers

---

## 1. Purpose

This document defines the DEAP design system for building a consistent, accessible, responsive, AI-friendly user interface.

The design system must support DEAP's core purpose: assessing, qualifying, training, and certifying Volunteers for accurate production Salesforce data entry work. It must make high-accuracy data entry feel clear, efficient, trustworthy, and modern without copying Salesforce branding or UI.

---

## 2. Dependencies

| Dependency | Document / Source | Usage |
|---|---|---|
| DEP-001 | `00_Project_Charter_v1.0.md` | Defines product vision, roles, core principles, gamification, and mandatory workflow rules. |
| DEP-002 | `01_Requirements_Consolidation.md` | Defines mission order, assessment framework, template requirements, and qualification rules. |
| DEP-003 | `02_Domain_Model.md` | Defines entities that UI components must represent. |
| DEP-004 | `03_Data_Dictionary.md` | Defines canonical fields, field IDs, data types, validation, and state values. |
| DEP-005 | `04_Functional_Specification.md` | Defines functional behavior, system states, and workflow logic. |
| DEP-006 | `05_UX_UI_Specification.md` | Defines screens, routes, interaction behavior, responsive requirements, and accessibility requirements. |
| DEP-007 | `DEAP_Project_Handover_Pack.md` | Defines product constitution, AI collaboration boundaries, and requirement that DEAP is not a Salesforce clone. |
| DEP-008 | `Full Salesforce Study phase 1-7_Google_ai_studio_code.md` | Defines data-entry interaction patterns, keyboard behavior, modal structure, validation behavior, and high-density form needs for CRM simulation. |

---

## 3. Scope

### 3.1 In Scope

- Design principles.
- Visual identity direction.
- Color token system.
- Typography token system.
- Spacing, sizing, radius, border, shadow, and layout tokens.
- Responsive breakpoints.
- Accessibility standards.
- Component inventory.
- Component anatomy and states.
- Form design standards.
- Data-entry design standards.
- Dashboard and analytics design standards.
- Gamification presentation standards.
- Notification and feedback standards.
- Motion standards.
- Content style.
- AI implementation guidance.
- Acceptance criteria.

### 3.2 Out of Scope

- Final production brand assets such as official logos or ministry brand marks.
- Final database schema.
- API contracts.
- Detailed assessment scoring algorithms.
- Live Salesforce synchronization.
- Any redesign of approved workflows, roles, attempt limits, qualification logic, training unlock, or certification rules.

---

## 4. Mandatory Requirements vs AI Creative Freedom

### 4.1 Mandatory Requirements

AI coding tools must preserve:

- Approved DEAP workflows from `04_Functional_Specification.md`.
- UX screen requirements from `05_UX_UI_Specification.md`.
- Field meanings and state values from `03_Data_Dictionary.md`.
- Role permission boundaries.
- Assessment order.
- Attempt limit visibility.
- Training locked state before qualification.
- Certificate locked or unavailable state before eligibility and issue.
- Admin Assistant restrictions.
- Assessment Attempt read-only history.
- Template versioning states.
- Accessibility requirements.
- Responsive behavior for mobile, tablet, and desktop.
- DEAP's non-Salesforce visual identity.

### 4.2 AI Creative Freedom

AI coding tools may choose:

- Final color shade tuning within the token roles below.
- Final font family from accessible web-safe or open-source options.
- Icon library, with preference for a consistent outline icon set.
- Chart implementation.
- Animation easing and duration within motion limits.
- Empty-state illustration style.
- Gamification badge art style.
- Component implementation framework.
- CSS methodology.

Creative choices must keep the product professional, accessible, and efficient for repeated assessment and admin work.

---

## 5. Design Personality

DEAP should feel:

- Trustworthy.
- Clear.
- Encouraging.
- Operationally efficient.
- Modern but not flashy.
- Calm under timed pressure.
- Friendly enough for Volunteers.
- Dense enough for Admins and data-entry tasks.

DEAP should not feel:

- Like Salesforce branding.
- Like a marketing site once a user is inside the app.
- Like a game that reduces assessment seriousness.
- Like a decorative dashboard where data is hard to scan.
- Like a single-color theme with no hierarchy.

---

## 6. Visual Identity Direction

### 6.1 Approved Direction

The interface should use a clean civic-operations style: light surfaces, strong readability, restrained color, clear status indicators, and subtle gamification accents.

Recommended visual qualities:

- Light-first interface with accessible contrast.
- Neutral surfaces with purposeful accent colors.
- Clear form controls.
- Compact but comfortable admin tables.
- Mission progress indicators that feel motivating but not childish.
- CRM simulation screens that look like a custom professional tool, not Salesforce.

### 6.2 Avoided Directions

Avoid:

- Salesforce logo, colors, brand patterns, or lookalike component styling.
- Heavy gradients as the main visual identity.
- One-note purple, blue, beige, brown, or orange themes.
- Oversized marketing cards inside operational screens.
- Rounded pill-only UI for everything.
- Decorative background blobs or orb patterns.
- Low-contrast muted text.
- Tiny touch targets.

---

## 7. Color System

### 7.1 Color Token Model

Implementation must define colors by semantic role, not by direct arbitrary usage.

| Token | Purpose | Recommended Value | Usage |
|---|---|---|---|
| `color.background.app` | App page background | `#F6F8FB` | Main authenticated app background. |
| `color.background.surface` | Primary surface | `#FFFFFF` | Panels, forms, tables, dialogs. |
| `color.background.subtle` | Subtle surface | `#EEF3F7` | Secondary bands, empty states, source panels. |
| `color.background.inverse` | Dark surface | `#172033` | High-emphasis header or inverse areas when needed. |
| `color.text.primary` | Primary text | `#172033` | Main readable text. |
| `color.text.secondary` | Secondary text | `#526071` | Metadata and helper text. |
| `color.text.muted` | Muted text | `#6F7C8B` | Low-emphasis labels; must still pass contrast. |
| `color.text.inverse` | Text on dark | `#FFFFFF` | Text on inverse surfaces. |
| `color.border.default` | Default border | `#D6DEE8` | Inputs, panels, tables. |
| `color.border.strong` | Strong border | `#AEBBCC` | Focus-adjacent structure, dividers. |
| `color.brand.primary` | Primary brand/action | `#2563EB` | Main actions, links, active state. |
| `color.brand.primary_hover` | Primary hover | `#1D4ED8` | Hover for primary actions. |
| `color.brand.secondary` | Secondary accent | `#0F766E` | Success-oriented progress and secondary identity. |
| `color.accent.gold` | Achievement accent | `#B7791F` | Badges, milestones, certificate accents. |
| `color.status.success` | Success | `#15803D` | Passed, saved, completed, issued. |
| `color.status.warning` | Warning | `#B45309` | Timer warning, review needed, attempts low. |
| `color.status.error` | Error | `#B91C1C` | Failed validation, rejected, expired critical error. |
| `color.status.info` | Info | `#2563EB` | Neutral information. |
| `color.status.locked` | Locked | `#64748B` | Locked missions, training unavailable. |

### 7.2 Color Usage Rules

| Rule ID | Rule |
|---|---|
| COL-001 | Use semantic tokens in components, not raw colors. |
| COL-002 | Do not rely on color alone to communicate state. Use icons, text, and labels. |
| COL-003 | Primary action color must be reserved for the main action on a screen. |
| COL-004 | Error red must be used only for errors, destructive actions, or critical failures. |
| COL-005 | Success green must not be used for general decoration. |
| COL-006 | Gamification accents must not overpower assessment content. |
| COL-007 | Text contrast must meet WCAG 2.1 AA. |

---

## 8. Typography System

### 8.1 Font Family

Recommended:

- Primary UI font: `Inter`, `Roboto`, `Source Sans 3`, or system sans-serif.
- Monospace font: `JetBrains Mono`, `Roboto Mono`, `SFMono-Regular`, or system monospace.

Implementation may choose another accessible sans-serif font if readability remains strong.

### 8.2 Type Scale

| Token | Size | Line Height | Weight | Usage |
|---|---:|---:|---:|---|
| `text.display` | `36px` | `44px` | `700` | Public landing headline only. |
| `text.h1` | `28px` | `36px` | `700` | Page titles. |
| `text.h2` | `22px` | `30px` | `650` | Major section headings. |
| `text.h3` | `18px` | `26px` | `650` | Card/panel headings. |
| `text.body` | `16px` | `24px` | `400` | Standard reading text. |
| `text.body_sm` | `14px` | `20px` | `400` | Forms, tables, helper text. |
| `text.caption` | `12px` | `16px` | `500` | Metadata, badges, compact labels. |
| `text.mono` | `13px` | `20px` | `400` | Code-like IDs, field IDs, audit values. |

### 8.3 Typography Rules

| Rule ID | Rule |
|---|---|
| TYP-001 | Do not scale font sizes with viewport width. |
| TYP-002 | Letter spacing must be `0` by default. |
| TYP-003 | Page titles should be concise and specific. |
| TYP-004 | Compact panels, tables, and forms must not use hero-scale text. |
| TYP-005 | Field labels must remain readable at mobile widths. |
| TYP-006 | Long labels must wrap without overlapping inputs or controls. |

---

## 9. Spacing and Layout Tokens

### 9.1 Spacing Scale

| Token | Value | Usage |
|---|---:|---|
| `space.0` | `0` | Reset. |
| `space.1` | `4px` | Tight inline gaps. |
| `space.2` | `8px` | Small gaps, compact controls. |
| `space.3` | `12px` | Form label/input spacing. |
| `space.4` | `16px` | Standard component spacing. |
| `space.5` | `20px` | Panel internal spacing. |
| `space.6` | `24px` | Section spacing. |
| `space.8` | `32px` | Large screen section gaps. |
| `space.10` | `40px` | Page-level separation. |
| `space.12` | `48px` | Public entry spacing. |

### 9.2 Layout Tokens

| Token | Value | Usage |
|---|---:|---|
| `layout.max_width.content` | `1200px` | Standard page content max width. |
| `layout.max_width.form` | `900px` | Wide forms and CRM panels. |
| `layout.max_width.dialog` | `560px` | Standard dialog. |
| `layout.sidebar.width` | `280px` | Desktop navigation/sidebar. |
| `layout.header.height` | `56px` | App header. |
| `layout.sticky_footer.height` | `64px` | Mobile sticky action area. |

### 9.3 Layout Rules

| Rule ID | Rule |
|---|---|
| LAY-001 | Volunteer assessment screens must prioritize the active task over decorative content. |
| LAY-002 | Admin screens may use denser layouts but must remain scannable. |
| LAY-003 | Cards must not be nested inside cards. |
| LAY-004 | Repeated item cards should use border radius `8px` or less unless future design approval changes this. |
| LAY-005 | Fixed-format controls such as grids, timers, counters, and icon buttons must have stable dimensions. |
| LAY-006 | Mobile layouts must not have horizontal overflow. |

---

## 10. Radius, Borders, and Shadows

### 10.1 Radius Tokens

| Token | Value | Usage |
|---|---:|---|
| `radius.none` | `0` | Tables, flush elements. |
| `radius.sm` | `4px` | Inputs, compact controls. |
| `radius.md` | `6px` | Buttons, badges, chips. |
| `radius.lg` | `8px` | Cards, panels, dialogs. |
| `radius.full` | `999px` | Circular icon buttons, progress dots only. |

### 10.2 Border Tokens

| Token | Value | Usage |
|---|---|---|
| `border.default` | `1px solid color.border.default` | Inputs, cards, panels. |
| `border.strong` | `1px solid color.border.strong` | Active areas, tables, dividers. |
| `border.focus` | `2px solid color.brand.primary` | Keyboard focus. |
| `border.error` | `1px solid color.status.error` | Invalid fields. |

### 10.3 Shadow Tokens

| Token | Value | Usage |
|---|---|---|
| `shadow.none` | none | Default for most operational surfaces. |
| `shadow.sm` | Subtle 1 to 2 layer shadow | Menus, popovers. |
| `shadow.md` | Medium soft shadow | Dialogs. |
| `shadow.focus` | Focus ring shadow | Accessible focus enhancement. |

Shadow usage must be restrained. Borders and spacing should carry most structure.

---

## 11. Breakpoints and Responsive Behavior

| Token | Range | Required Behavior |
|---|---|---|
| `breakpoint.mobile` | `< 768px` | Single-column layouts, sticky primary actions, full-width forms. |
| `breakpoint.tablet` | `768px` to `1023px` | One or two-column layouts depending density. |
| `breakpoint.desktop` | `>= 1024px` | Multi-column dashboards and high-density forms. |
| `breakpoint.wide` | `>= 1440px` | Wider content areas where useful, without stretching text excessively. |

Responsive rules:

- Volunteer workflows must be complete on mobile.
- CRM source cards must remain accessible on mobile.
- Spreadsheet grid may switch to row-card layout on mobile.
- Admin tables may convert to responsive lists.
- Sticky footers must not cover form fields.
- Touch targets must be at least `44px` high.

---

## 12. Accessibility Standards

### 12.1 Baseline

DEAP must target WCAG 2.1 AA.

### 12.2 Mandatory Accessibility Rules

| Rule ID | Rule |
|---|---|
| A11Y-001 | All form controls must have programmatic labels. |
| A11Y-002 | Required fields must be indicated visually and accessibly. |
| A11Y-003 | Error messages must be associated with the relevant field. |
| A11Y-004 | Keyboard users must be able to complete every workflow. |
| A11Y-005 | Focus order must follow workflow order. |
| A11Y-006 | Focus outlines must be visible and must not be removed. |
| A11Y-007 | Icon-only buttons must have accessible names. |
| A11Y-008 | Dialogs must trap focus and restore focus on close. |
| A11Y-009 | Timers must be perceivable and include warning states. |
| A11Y-010 | Color must not be the only state indicator. |
| A11Y-011 | Dynamic status updates such as autosave, errors, and submission state should be announced when appropriate. |
| A11Y-012 | All text must meet contrast requirements. |

---

## 13. Iconography

### 13.1 Icon Direction

Use a consistent outline icon style. Recommended icon source: a common open-source icon set such as Lucide, Heroicons, or Material Symbols.

### 13.2 Required Icon Usage

| Use Case | Recommended Icon Meaning |
|---|---|
| Start mission | Play or arrow-forward. |
| Resume | Rotate or continue arrow. |
| Lock | Lock. |
| Passed / completed | Check. |
| Failed / rejected | X or alert. |
| Warning | Triangle alert. |
| Timer | Clock. |
| Autosave saved | Cloud check or check. |
| Search | Magnifying glass. |
| Filter | Funnel. |
| Download certificate | Download. |
| Certificate | Award or file badge. |
| Template | Layout or file settings. |
| Dataset | Database or table. |
| Audit | List checks or history. |
| Notification | Bell. |

### 13.3 Icon Rules

| Rule ID | Rule |
|---|---|
| ICO-001 | Do not use icon-only controls without accessible names and tooltips where helpful. |
| ICO-002 | Do not manually draw icons when a consistent icon library provides the icon. |
| ICO-003 | Icons must support high contrast and adapt to state colors. |
| ICO-004 | Icons must reinforce meaning, not replace required labels in critical workflows. |

---

## 14. Component System

### 14.1 Component Naming

Recommended component names:

- `AppShell`
- `RoleNavigation`
- `PageHeader`
- `StatusBadge`
- `MissionStepper`
- `AssessmentTimer`
- `AutosaveStatus`
- `Button`
- `IconButton`
- `Input`
- `Textarea`
- `Select`
- `MultiSelect`
- `Checkbox`
- `RadioGroup`
- `Toggle`
- `SearchableCombobox`
- `FormSection`
- `FieldError`
- `DataTable`
- `ResponsiveList`
- `Modal`
- `ConfirmDialog`
- `Toast`
- `Alert`
- `EmptyState`
- `LockedState`
- `SourceCardViewer`
- `SpreadsheetGrid`
- `AssessmentResultSummary`
- `MetricCard`
- `ChartPanel`
- `NotificationPanel`

### 14.2 Component State Model

All interactive components must define applicable states:

- Default.
- Hover.
- Focus.
- Active.
- Disabled.
- Loading.
- Success.
- Warning.
- Error.
- Read-only.

---

## 15. Buttons

### 15.1 Button Variants

| Variant | Purpose |
|---|---|
| `primary` | Main action on a screen. |
| `secondary` | Secondary action. |
| `tertiary` | Low-emphasis action. |
| `danger` | Destructive or high-risk action. |
| `ghost` | Toolbar or low-emphasis inline action. |
| `icon` | Compact icon action with accessible name. |

### 15.2 Button Rules

| Rule ID | Rule |
|---|---|
| BTN-001 | Each screen should have one visually dominant primary action where possible. |
| BTN-002 | Destructive actions must use danger styling and confirmation when critical. |
| BTN-003 | Buttons must have loading and disabled states. |
| BTN-004 | Button labels must describe the action, such as `Start Mission`, `Submit Attempt`, `Approve Volunteer`. |
| BTN-005 | Icon-only buttons must have accessible names and should have tooltips. |
| BTN-006 | Touch button height must be at least `44px` on mobile. |

---

## 16. Form Controls

### 16.1 Form Anatomy

Each form field should support:

- Label.
- Required marker.
- Input/control.
- Helper text.
- Error text.
- Success or validation state where useful.

### 16.2 Form Control Usage

| Control | Use For |
|---|---|
| Text input | Short strings. |
| Textarea | Long notes, descriptions, addresses when not split. |
| Email input | Email fields. |
| Phone input | Phone and WhatsApp fields. |
| Number input | Quantities, ratings, durations when directly entered. |
| Select | Single enum choice. |
| MultiSelect | Available days and multi-choice configured fields. |
| Checkbox | Boolean flags and involvement checklist items. |
| RadioGroup | Small mutually exclusive options. |
| Toggle | Binary settings where immediate state is clear. |
| SearchableCombobox | Lookup/reference fields. |
| File/Asset selector | Training material and source-card assets. |

### 16.3 Validation States

| State | Required Presentation |
|---|---|
| Default | Label and control visible. |
| Focus | Visible focus ring. |
| Required missing | Field error and summary when applicable. |
| Invalid format | Field-level error with specific reason. |
| Loading lookup | Loading indicator inside or near control. |
| Valid | Optional subtle confirmation for complex async validation. |
| Read-only | Clear non-editable visual state without hiding value. |

### 16.4 Form Rules

| Rule ID | Rule |
|---|---|
| FRM-001 | Required fields must not be identified by color alone. |
| FRM-002 | Error messages must be specific and actionable. |
| FRM-003 | Inputs must preserve user-entered data after server validation failure. |
| FRM-004 | Long forms must use sections and may use sticky action footers. |
| FRM-005 | High-density CRM forms must support keyboard-first entry. |
| FRM-006 | Optional advanced sections may collapse only if required fields remain easy to discover. |

---

## 17. Status Badges and State Labels

### 17.1 Status Categories

| Category | Example States | Token |
|---|---|---|
| Neutral | Draft, Not Started, Pending | `color.status.info` or neutral token. |
| Success | Passed, Qualified, Completed, Issued | `color.status.success` |
| Warning | Needs Review, Attempts Low, Expiring | `color.status.warning` |
| Error | Failed, Rejected, Expired, Revoked | `color.status.error` |
| Locked | Locked, Not Eligible, Unavailable | `color.status.locked` |

### 17.2 Badge Rules

| Rule ID | Rule |
|---|---|
| BADGE-001 | Badges must include text, not only color. |
| BADGE-002 | Badges must be compact but readable. |
| BADGE-003 | Status colors must be used consistently across Volunteer and Admin screens. |
| BADGE-004 | Certificate and gamification badges must be visually distinct from status badges. |

---

## 18. Mission Stepper

### 18.1 Required States

| State | Presentation |
|---|---|
| Locked | Lock icon, muted style, prerequisite text. |
| Available | Primary accent, start action nearby. |
| In Progress | Active indicator and resume action. |
| Submitted | Pending or submitted state. |
| Passed | Success indicator. |
| Failed | Error or warning indicator with retry info. |
| Exhausted | Error/locked hybrid with no retry action. |

### 18.2 Mission Stepper Rules

| Rule ID | Rule |
|---|---|
| STEP-001 | Mission order must be fixed. |
| STEP-002 | Attempt count must be visible when relevant. |
| STEP-003 | Locked states must explain why they are locked. |
| STEP-004 | The next valid action must be clear. |
| STEP-005 | Mobile stepper may collapse but must still communicate current mission and progress. |

---

## 19. Assessment Timer

### 19.1 Timer States

| State | Required Presentation |
|---|---|
| Not started | Timer shown on start screen if time limit exists. |
| Running | Timer visible and readable. |
| Warning | Visual and text warning near final period. |
| Expired | Expired state with next action. |
| Submitted | Timer no longer active; duration shown in result. |

### 19.2 Timer Rules

| Rule ID | Rule |
|---|---|
| TIMER-001 | Timer must remain visible during timed assessments. |
| TIMER-002 | Timer warning must not rely on color alone. |
| TIMER-003 | Timer must not cause layout shift as digits change. |
| TIMER-004 | Timer must be readable on mobile. |

---

## 20. Autosave Indicator

### 20.1 States

| State | Presentation |
|---|---|
| Unsaved | Subtle warning that current changes are not saved. |
| Saving | Spinner or progress indicator. |
| Saved | Check indicator and timestamp or concise confirmation. |
| Failed | Warning/error state with retry copy. |
| Offline | Connection issue state and preservation warning. |

### 20.2 Rules

| Rule ID | Rule |
|---|---|
| SAVE-001 | Autosave status must be visible during active assessments where autosave exists. |
| SAVE-002 | Autosave failure must not be communicated only through a disappearing toast. |
| SAVE-003 | Autosave indicator must be compact and non-distracting. |

---

## 21. Cards, Panels, and Sections

### 21.1 Usage

| Component | Use For |
|---|---|
| Card | Repeated summary items such as mission cards or metric cards. |
| Panel | Form groups, dashboard regions, admin detail sections. |
| Section | Full-width layout band or page section. |

### 21.2 Rules

| Rule ID | Rule |
|---|---|
| CARD-001 | Do not put cards inside cards. |
| CARD-002 | Page sections should not all look like floating cards. |
| CARD-003 | Individual repeated items may use cards. |
| CARD-004 | Border radius should be `8px` or less. |
| CARD-005 | Card hover effects must not shift layout. |

---

## 22. Tables and Data Lists

### 22.1 Table Usage

Use tables for:

- Volunteer management.
- Review queues.
- Attempt history.
- Template lists.
- Dataset lists.
- Audit logs.
- Analytics supporting data.

### 22.2 Table Requirements

| Requirement ID | Requirement |
|---|---|
| TBL-001 | Tables must support readable headers. |
| TBL-002 | Tables must support empty states. |
| TBL-003 | Tables must support loading states. |
| TBL-004 | Row actions must be accessible by keyboard. |
| TBL-005 | Mobile tables must become responsive lists or controlled scroll areas. |
| TBL-006 | Critical status values must use status badges plus text. |
| TBL-007 | Long values must truncate safely with accessible full value access. |

---

## 23. Dialogs and Modals

### 23.1 Dialog Types

| Dialog | Use For |
|---|---|
| ConfirmDialog | Approvals, rejections, destructive actions, certificate issue/revoke. |
| FormDialog | Compact creation or editing when full page is unnecessary. |
| PreviewDialog | Template, dataset, or certificate preview. |
| InfoDialog | Short explanations or locked-state details. |

### 23.2 Dialog Rules

| Rule ID | Rule |
|---|---|
| DLG-001 | Dialogs must trap focus while open. |
| DLG-002 | Dialogs must restore focus on close. |
| DLG-003 | Critical dialogs must have clear title, body, primary action, and cancel action. |
| DLG-004 | Dialogs must be usable on mobile. |
| DLG-005 | Do not use dialogs for long high-density workflows when a full page is better. |

---

## 24. Toasts, Alerts, and Feedback

### 24.1 Feedback Types

| Type | Use For |
|---|---|
| Toast | Non-critical confirmation such as saved, submitted, copied. |
| Inline Alert | Persistent warnings, locked states, validation summaries. |
| Field Error | Specific form validation. |
| Banner | Page-level system message or review status. |

### 24.2 Rules

| Rule ID | Rule |
|---|---|
| FB-001 | Critical errors must not be toast-only. |
| FB-002 | Validation errors must appear next to fields. |
| FB-003 | Success toasts may auto-dismiss. |
| FB-004 | Warning and error alerts should remain until resolved or dismissed. |
| FB-005 | Messages should state what happened and what the user can do next. |

---

## 25. Source Card Viewer

### 25.1 Purpose

The Source Card Viewer supports Mission 3 by showing Church Participation Card data or dummy source material during CRM Simulation.

### 25.2 Required Features

- Display image or structured source payload.
- Zoom controls when image-based.
- Pan or fit-to-screen when image-based.
- Field grouping for structured view.
- Accessible alternative text or structured text.
- Persistent availability during CRM data entry.

### 25.3 Rules

| Rule ID | Rule |
|---|---|
| SCV-001 | Source data must remain accessible during Organization and Contact entry. |
| SCV-002 | Expected answer data must never be shown during active assessment. |
| SCV-003 | Viewer controls must be keyboard accessible. |
| SCV-004 | Mobile source viewer may use a drawer or tab but must remain easy to reopen. |

---

## 26. Spreadsheet Grid

### 26.1 Purpose

The Spreadsheet Grid supports Mission 4 by simulating structured spreadsheet entry.

### 26.2 Required Features

- Row and column headers.
- Current cell focus indicator.
- Keyboard navigation.
- Cell edit state.
- Validation state after submission or review.
- Responsive alternative for mobile.

### 26.3 Rules

| Rule ID | Rule |
|---|---|
| GRID-001 | Active cell must be visually clear. |
| GRID-002 | Grid must not reveal correct answers during active assessment. |
| GRID-003 | Keyboard navigation should support arrows, Tab, Shift+Tab, and Enter where practical. |
| GRID-004 | Mobile layout may use row cards if grid density is not usable. |

---

## 27. Dashboard and Analytics Components

### 27.1 Metric Cards

Metric cards must include:

- Metric label.
- Metric value.
- Optional trend or comparison.
- Optional filter context.
- Empty/loading state.

### 27.2 Charts

Charts must:

- Have readable labels.
- Include numeric values or accessible data table alternatives.
- Use color plus labels or patterns.
- Avoid decorative chart complexity.
- Support empty states.

### 27.3 Dashboard Rules

| Rule ID | Rule |
|---|---|
| DASH-001 | Admin dashboards must prioritize scanability. |
| DASH-002 | Volunteer dashboards must prioritize next action. |
| DASH-003 | Charts must not hide key numbers. |
| DASH-004 | Filters must be visible and understandable. |
| DASH-005 | Dashboard cards must not be nested. |

---

## 28. Gamification Design

### 28.1 Purpose

Gamification should encourage completion without weakening assessment integrity.

### 28.2 Elements

- XP progress.
- Badges.
- Rank.
- Mission completion celebrations.
- Milestone messages.

### 28.3 Rules

| Rule ID | Rule |
|---|---|
| GAME-001 | Gamification must not imply qualification. |
| GAME-002 | Celebration must not interrupt active timed assessment work. |
| GAME-003 | Badge art may be expressive but should remain professional. |
| GAME-004 | XP and badge states must be accessible and readable. |
| GAME-005 | Gamification colors should use accent tokens, not replace status colors. |

---

## 29. Motion and Animation

### 29.1 Motion Tokens

| Token | Value | Usage |
|---|---:|---|
| `motion.fast` | `100ms` | Button, hover, focus transitions. |
| `motion.base` | `180ms` | Menus, small state changes. |
| `motion.slow` | `280ms` | Dialogs, page-level reveals. |

### 29.2 Motion Rules

| Rule ID | Rule |
|---|---|
| MOT-001 | Motion must be subtle and functional. |
| MOT-002 | Motion must respect reduced-motion user preference. |
| MOT-003 | Animations must not delay assessment work. |
| MOT-004 | Loading animations must not cause layout shift. |
| MOT-005 | Gamification animation must never obscure critical results or actions. |

---

## 30. Content Style

### 30.1 Voice

DEAP copy should be:

- Clear.
- Encouraging.
- Direct.
- Respectful.
- Specific.

### 30.2 Copy Rules

| Rule ID | Rule |
|---|---|
| COPY-001 | Use active voice for actions. |
| COPY-002 | Button labels must describe the action. |
| COPY-003 | Error messages must explain how to fix the issue. |
| COPY-004 | Locked states must explain the prerequisite. |
| COPY-005 | Do not use playful copy where assessment integrity or rejection is involved. |
| COPY-006 | Avoid technical jargon for Volunteers unless necessary. |
| COPY-007 | Admin copy may be more operational and concise. |

### 30.3 Recommended Action Labels

| Context | Label |
|---|---|
| Begin assessment | `Start Mission` |
| Continue assessment | `Resume Mission` |
| Submit assessment | `Submit Attempt` |
| Retry assessment | `Retry Mission` |
| Admin qualification | `Approve Volunteer` |
| Admin rejection | `Reject Volunteer` |
| Training | `Start Training` / `Continue Training` |
| Certificate | `Issue Certificate` / `Download Certificate` |
| Template version | `Create New Version` |

---

## 31. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | Design system must not alter approved workflows. |
| BR-002 | Design system must support all required screens from `05_UX_UI_Specification.md`. |
| BR-003 | Design system must preserve role permission boundaries. |
| BR-004 | Design system must support mobile, tablet, and desktop. |
| BR-005 | Design system must support WCAG 2.1 AA accessibility. |
| BR-006 | Design system must not copy Salesforce branding or UI identity. |
| BR-007 | Design system must support high-density CRM and spreadsheet data-entry workflows. |
| BR-008 | Design system must make attempt limits, locked states, scores, training status, and certification status clear. |
| BR-009 | Design system must support template and dataset version/status visibility. |
| BR-010 | Design system must support audit-friendly read-only historical views. |

---

## 32. Functional Requirements

| Requirement ID | Requirement |
|---|---|
| FR-001 | The system must provide reusable design tokens for color, typography, spacing, radius, borders, shadows, breakpoints, and motion. |
| FR-002 | The system must provide reusable components for forms, buttons, navigation, dashboards, tables, dialogs, notifications, assessments, source cards, and spreadsheet grids. |
| FR-003 | Components must support required states: default, hover, focus, active, disabled, loading, success, warning, error, and read-only. |
| FR-004 | Components must support role-specific app layouts for Volunteer, Admin, and Admin Assistant. |
| FR-005 | Components must support all five mission workflows. |
| FR-006 | Components must support field-level validation from the Data Dictionary. |
| FR-007 | Components must support responsive layouts for phone, tablet, and desktop. |
| FR-008 | Components must support keyboard-first data entry for CRM and spreadsheet simulations. |
| FR-009 | Components must support analytics and reporting displays. |
| FR-010 | Components must support gamification without compromising assessment integrity. |

---

## 33. Non-Functional Requirements

| Requirement ID | Requirement |
|---|---|
| NFR-001 | Design system implementation must be accessible by default. |
| NFR-002 | Design system implementation must be componentized and reusable. |
| NFR-003 | Tokens must be centralized and easy for AI coding tools to reference. |
| NFR-004 | Components must avoid layout shift during loading, validation, and timer updates. |
| NFR-005 | Components must be usable across modern browsers. |
| NFR-006 | Components must support reduced-motion preferences. |
| NFR-007 | Components must preserve data-entry speed and accuracy. |
| NFR-008 | Design system must be extensible for future modules and plugins. |
| NFR-009 | Design system must be testable with visual, accessibility, and interaction tests. |
| NFR-010 | Design system must support future localization-friendly layouts. |

---

## 34. Edge Cases

| Edge Case ID | Scenario | Required Design Handling |
|---|---|---|
| EC-001 | Long field label on mobile. | Wrap label without overlapping input or controls. |
| EC-002 | Long table value. | Truncate safely and provide full value access. |
| EC-003 | Timer digits change width. | Use stable timer dimensions. |
| EC-004 | Source card image is large. | Provide zoom, pan, fit, or structured view. |
| EC-005 | User prefers reduced motion. | Reduce or disable non-essential animations. |
| EC-006 | User navigates by keyboard only. | All interactive controls remain reachable and visible on focus. |
| EC-007 | Chart has no data. | Show empty state instead of blank chart. |
| EC-008 | Admin table has many columns on mobile. | Convert to responsive list or controlled scroll. |
| EC-009 | Validation returns many errors. | Show summary plus field-level messages. |
| EC-010 | Toast disappears before user reads it. | Critical errors must also appear persistently. |
| EC-011 | Certificate revoked after issue. | Show revoked status distinctly from issued and not eligible. |
| EC-012 | Published template is read-only. | Display read-only state and Create New Version action. |
| EC-013 | Admin Assistant lacks permission. | Hide or disable restricted action and provide clear permission message if attempted. |
| EC-014 | Badge name is long. | Wrap or truncate without breaking layout. |
| EC-015 | CRM form has many optional fields. | Use clear sections and optional collapsible advanced groups. |

---

## 35. Acceptance Criteria

| Acceptance ID | Criteria |
|---|---|
| AC-001 | `06_Design_System.md` exists in the repository root. |
| AC-002 | The document includes metadata, document ID, version, dependencies, business rules, functional requirements, non-functional requirements, edge cases, acceptance criteria, and AI implementation guidance. |
| AC-003 | The document defines semantic color tokens. |
| AC-004 | The document defines typography, spacing, layout, radius, border, shadow, breakpoint, and motion tokens. |
| AC-005 | The document defines component inventory and component state requirements. |
| AC-006 | The document defines form, button, status, mission stepper, timer, autosave, table, dialog, notification, source-card, spreadsheet, dashboard, and gamification standards. |
| AC-007 | The document defines accessibility requirements targeting WCAG 2.1 AA. |
| AC-008 | The document defines responsive requirements for mobile, tablet, and desktop. |
| AC-009 | The document clearly distinguishes mandatory requirements from AI creative freedom. |
| AC-010 | The document preserves approved workflows and does not copy Salesforce branding. |
| AC-011 | The document is copyable Markdown and implementation-ready for AI coding platforms. |

---

## 36. AI Implementation Guidance

### 36.1 General Guidance

AI coding tools should implement the design system before building the full interface. Tokenize visual decisions first, then compose components from those tokens.

Recommended build order:

1. Define design tokens.
2. Build base typography and layout primitives.
3. Build Button, IconButton, and StatusBadge.
4. Build form controls and validation components.
5. Build AppShell and RoleNavigation.
6. Build MissionStepper, AssessmentTimer, and AutosaveStatus.
7. Build DataTable and ResponsiveList.
8. Build Dialog, Toast, Alert, EmptyState, and LockedState.
9. Build SourceCardViewer and SpreadsheetGrid.
10. Build MetricCard and ChartPanel.
11. Build gamification components.

### 36.2 Implementation Rules for AI

AI tools must:

- Use semantic tokens instead of hard-coded visual values.
- Use accessible labels for all controls.
- Preserve focus states.
- Preserve role restrictions in UI and backend behavior.
- Preserve mission order.
- Preserve locked and read-only states.
- Keep components reusable.
- Avoid nested cards.
- Avoid Salesforce branding and Salesforce lookalike styling.

### 36.3 Testing Guidance

Generated implementations should include tests for:

- Token availability.
- Button variants and states.
- Form field labels and error association.
- Keyboard navigation.
- Dialog focus trap and focus restore.
- Timer stable width.
- Autosave status states.
- Mission stepper states.
- Status badge contrast and text.
- Mobile no-horizontal-overflow on core screens.
- Data table responsive behavior.
- Source card viewer controls.
- Spreadsheet grid focus state.
- Reduced-motion behavior.
- Admin Assistant restricted action visibility.

### 36.4 AI Must Not

AI tools must not:

- Invent a new workflow.
- Hide required statuses.
- Use color-only state communication.
- Remove keyboard access.
- Use low-contrast text.
- Build a Salesforce clone.
- Make gamification overpower assessment seriousness.
- Use decorative elements that reduce data-entry clarity.
- Put cards inside cards.
- Use giant hero styling inside operational dashboards.

### 36.5 AI May

AI tools may:

- Improve visual polish.
- Choose final accessible colors within semantic token roles.
- Choose final font family.
- Add tasteful motion.
- Add empty-state illustrations.
- Add badge artwork.
- Add chart variants.
- Add responsive refinements.
- Add keyboard shortcuts where discoverable and optional.

---

## 37. Change Control

Any design system change that alters workflow order, role permissions, assessment integrity, training unlock, certification behavior, template versioning, Data Dictionary field meaning, or UX requirements must be approved and reflected in this document before implementation.

| Version | Date | Change Summary | Author |
|---|---|---|---|
| 1.0 | 2026-07-09 | Initial implementation-ready Design System created from approved DEAP source documents, UX/UI Specification, Functional Specification, and Data Dictionary. | Codex |

