# DEAP - Final AI Build Prompt

Version: 1.0

Status: Approved

## 1. Purpose

This document provides the final implementation prompt for AI coding systems that will build or extend the DEAP platform. It translates the repository’s approved documentation into a concise, actionable execution brief.

## 2. Mission

Build a web-based volunteer qualification and training platform that follows the documented DEAP specification exactly. The implementation must preserve the approved workflow, governance rules, and role boundaries described in the repository documentation.

## 3. Required Implementation Principles

1. Treat the Markdown specification set as the source of truth.
2. Do not introduce workflow changes that conflict with documented rules.
3. Preserve the documented role hierarchy: Volunteer, Admin, and Admin Assistant.
4. Maintain the approved assessment sequence and scoring model.
5. Enforce training unlock and certification rules after qualification and training completion.
6. Support versioned templates and immutable assessment history.
7. Keep analytics and reporting read-only and permission-aware.
8. Implement role-based security, auditability, and data protection controls.

## 4. Implementation Instructions

- Start by reviewing the numbered specification documents in order.
- Use the domain model and data dictionary as the canonical data structure references.
- Implement the API, database, UI, and administration layers in a way that aligns with the approved architecture.
- Preserve all business logic that governs attempts, approval, training, and certification.
- Ensure that any future changes to the workflow or rules are first reflected in the documentation.

## 5. Non-Negotiable Constraints

The following constraints are mandatory:

- Maximum assessment attempts remain five.
- Qualification requires both automatic scoring and admin approval.
- Training unlocks only after qualification.
- Certificates are issued only after training completion.
- Assessment data is never overwritten.
- Audit history must be preserved.
- Admin Assistants cannot issue final approvals.

## 6. Delivery Expectations

The resulting implementation should be:

- Documentation-aligned.
- Secure and permission-aware.
- Structured for maintainability and future extension.
- Consistent with the DEAP governance model.
- Ready for review against the specification documents.
