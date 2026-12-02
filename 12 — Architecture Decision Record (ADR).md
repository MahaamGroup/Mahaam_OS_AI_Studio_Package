# Mahaam OS — Architecture Decision Record (ADR)
## Version 1.0

---

# 1. Purpose

This document records the key architectural decisions of Mahaam OS.

The purpose is to:

- Preserve architectural consistency.
- Prevent unnecessary redesign during development.
- Explain why major technical decisions were selected.
- Guide future developers and AI systems.

---

# ADR-001 — Enterprise Modular Architecture

## Status

Accepted

---

## Decision

Mahaam OS will be developed using a modular enterprise architecture.

The system must be divided into independent but connected business modules.

---

## Modules

Core modules:

- Authentication
- User Management
- CRM
- Lead Management
- Opportunity Management
- Service Management
- Case Management
- Workflow Engine
- Task Management
- Document Management
- Reporting
- Audit Logging

---

## Reason

Mahaam OS is expected to grow into a larger operational platform.

A monolithic uncontrolled structure would create:

- Maintenance problems
- Development conflicts
- Scalability limitations

---

# ADR-002 — API-Based Application Architecture

## Status

Accepted

---

## Decision

Frontend applications must communicate with backend services only through APIs.

Direct database access from frontend is prohibited.

---

## Reason

This allows future support for:

- Mobile application
- Customer portal
- Partner portal
- External integrations

---

# ADR-003 — Backend Owns Business Logic

## Status

Accepted

---

## Decision

All business rules must be implemented in backend services.

Frontend responsibility:

- Display data
- Collect user input
- User interaction

Backend responsibility:

- Validation
- Rules
- Permissions
- State transitions

---

## Reason

Business logic must remain consistent regardless of client application.

---

# ADR-004 — PostgreSQL as Primary Database

## Status

Accepted

---

## Decision

PostgreSQL is the primary database engine.

---

## Reason

Required capabilities:

- Strong relational model
- Transactions
- Complex relationships
- Data integrity
- Enterprise reliability

---

# ADR-005 — ORM Usage

## Status

Accepted

---

## Decision

An ORM layer should be used.

Recommended:

Prisma ORM

---

## Reason

Benefits:

- Type safety
- Migration management
- Faster development
- Cleaner database interaction

---

# ADR-006 — Workflow Engine as Core Capability

## Status

Accepted

---

## Decision

Workflow management is a first-class system capability.

It must not be implemented as simple status fields only.

---

## Reason

Mahaam services depend on:

- Multi-step processes
- Document requirements
- Human approvals
- Task generation

---

Incorrect approach:

```text
case.status = "processing"
```

Correct approach:

```text
Case

↓

Workflow Instance

↓

Stages

↓

Tasks

↓

Transitions

```

---

# ADR-007 — Generic Workflow Design

## Status

Accepted

---

## Decision

Workflow Engine must be generic.

Different services must use templates.

---

Incorrect:

```text
GermanyProcessCode

MedicalTravelCode

BusinessTripCode
```

---

Correct:

```text
Workflow Engine

+

Workflow Templates
```

---

# ADR-008 — Role Based Access Control

## Status

Accepted

---

## Decision

Security must use RBAC.

Structure:

```text
User

↓

Role

↓

Permission

↓

Resource

```

---

## Reason

Mahaam OS handles sensitive information.

---

# ADR-009 — Auditability by Design

## Status

Accepted

---

## Decision

Important business actions must be logged.

---

Examples:

- Customer update
- Opportunity stage change
- Document approval
- Permission change

---

## Reason

Enterprise operations require accountability.

---

# ADR-010 — Document Management Architecture

## Status

Accepted

---

## Decision

Documents are managed as independent entities.

Files must not simply exist as database attachments.

---

Each document requires:

- Metadata
- Owner
- Relationship
- Visibility
- Version history

---

# ADR-011 — Customer Data as Central Entity

## Status

Accepted

---

## Decision

Customer information is the central relationship object.

All related activities connect through customer identity.

---

Relationship:

```text
Customer

↓

Opportunities

↓

Cases

↓

Tasks

↓

Documents

↓

Timeline

```

---

# ADR-012 — Internationalization Support

## Status

Accepted

---

## Decision

The system must support multiple languages.

Initial:

- Persian RTL
- English LTR

Future:

- German
- French

---

# ADR-013 — Avoid Vendor Lock-In

## Status

Accepted

---

## Decision

The architecture must avoid unnecessary dependency on specific SaaS platforms.

---

Reason:

Mahaam requires:

- Data ownership
- Internal deployment capability
- Long-term control

---

# ADR-014 — Production First Approach

## Status

Accepted

---

## Decision

Version 1 must be built as a production foundation.

Not:

- Temporary prototype
- Throwaway MVP

---

The first version must have:

- Correct architecture
- Security foundation
- Expandable modules

---

# ADR-015 — AI Development Constraint

## Status

Accepted

---

## Decision

AI-generated code must respect approved architecture decisions.

If AI identifies an architectural problem:

It must:

1. Explain the issue.
2. Provide alternatives.
3. Wait for approval before changing architecture.

---

# Final Architecture Rule

Mahaam OS architecture must optimize for:

- Reliability
- Maintainability
- Security
- Scalability
- Business adaptability

Not merely speed of initial coding.

---

END OF DOCUMENT