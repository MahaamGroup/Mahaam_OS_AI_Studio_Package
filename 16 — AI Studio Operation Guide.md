# Mahaam OS — AI Studio Operation Guide
## Version 1.0

---

# 1. Purpose

This document defines the operational method for developing Mahaam OS using Google AI Studio.

The purpose is to ensure:

- Controlled development
- Continuous validation
- Architectural consistency
- Complete implementation

---

# 2. Development Philosophy

AI Studio must operate as a senior software development team.

The process must follow:

```text
Analyze

↓

Plan

↓

Implement

↓

Test

↓

Review

↓

Continue
```

---

# 3. Development Stages

Development is divided into controlled phases.

Each phase requires:

1. Planning
2. Implementation
3. Testing
4. Review
5. Approval

---

# Phase 0 — Understanding

## Goal

Ensure complete understanding before coding.

---

Required AI output:

## System Understanding Report

Including:

- Product understanding
- Architecture understanding
- Database understanding
- Module relationships
- Risks
- Questions

---

AI must stop after this phase.

No coding allowed.

---

# Phase 1 — Foundation

## Objective

Create the technical foundation.

---

Implementation:

- Project initialization
- Backend setup
- Frontend setup
- Database connection
- Authentication
- User management
- Roles
- Permissions

---

Required review:

Confirm:

- Application runs
- Database works
- Login works
- Permissions work

---

# Phase 2 — CRM Core

## Objective

Create relationship management foundation.

---

Implementation:

- Contacts
- Organizations
- Customer profiles
- Timeline
- Search

---

Validation:

Test:

- Create contact
- Update contact
- Search
- View history

---

# Phase 3 — Sales Management

## Objective

Manage commercial processes.

---

Implementation:

- Leads
- Qualification
- Conversion
- Opportunities
- Pipeline

---

Validation:

Test:

```text
Lead

↓

Qualified

↓

Opportunity

↓

Customer
```

---

# Phase 4 — Service and Case Management

## Objective

Manage service delivery.

---

Implementation:

- Services
- Service packages
- Cases
- Case lifecycle

---

Validation:

Test:

- Create service
- Create case
- Assign owner

---

# Phase 5 — Workflow Engine

## Objective

Create process automation foundation.

---

Implementation:

- Workflow templates
- Workflow instances
- Stages
- Transitions
- Task generation

---

Validation:

Test:

```text
Workflow Start

↓

Stage Change

↓

Task Creation

↓

Completion
```

---

# Phase 6 — Task and Document Management

## Objective

Support operational execution.

---

Implementation:

- Tasks
- Assignments
- Deadlines
- Documents
- Versions
- Permissions

---

Validation:

Test:

- Upload document
- Assign task
- Complete task

---

# Phase 7 — Reporting and Management

## Objective

Provide visibility.

---

Implementation:

- Dashboards
- Reports
- KPIs
- Activity monitoring

---

# 4. AI Communication Protocol

Before each phase:

AI must provide:

```text
Phase Objective

Implementation Plan

Database Changes

Backend Changes

Frontend Changes

Risks
```

---

After each phase:

AI must provide:

```text
Completed Items

Files Created/Modified

Database Changes

API Changes

Tests Performed

Known Issues
```

---

# 5. Approval Protocol

AI must wait after every major phase.

Required user approval:

```text
Approved. Continue to next phase.
```

---

# 6. Change Management Rules

If AI identifies a required architectural change:

It must NOT implement immediately.

It must provide:

1. Problem explanation.

2. Current limitation.

3. Proposed alternatives.

4. Impact analysis.

5. Recommendation.

Then wait for approval.

---

# 7. Feature Protection Rule

AI must not remove or simplify features because of complexity.

If a feature is difficult:

AI must:

- Explain difficulty.
- Suggest implementation options.
- Preserve requirement.

---

# 8. Code Generation Rules

AI must:

- Keep modules separated.
- Avoid duplicated logic.
- Follow existing patterns.
- Maintain documentation.

---

AI must not:

- Create isolated temporary solutions.
- Hardcode business processes.
- Skip testing.

---

# 9. Debugging Protocol

When an error occurs:

AI must provide:

1. Error description.

2. Root cause analysis.

3. Solution.

4. Validation result.

---

# 10. Version Control Practice

Each completed phase should represent a stable milestone.

Recommended:

```text
v0.1 Foundation

v0.2 CRM

v0.3 Sales

v0.4 Operations

v1.0 Production Foundation
```

---

# 11. Final Delivery Requirement

At completion AI must provide:

## Source Code

- Frontend
- Backend
- Database migrations

---

## Documentation

- Installation Guide
- API Documentation
- Architecture Documentation
- User Guide

---

## Validation

- Test results
- Known limitations
- Deployment instructions

---

# 12. Final Principle

Mahaam OS development must be managed as an enterprise software project.

Speed is important.

However:

Completeness, consistency, and maintainability have higher priority.

---

END OF DOCUMENT