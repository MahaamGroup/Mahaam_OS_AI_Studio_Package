# Mahaam OS — Development Rules Document
## Version 1.0

---

# 1. Purpose

This document defines mandatory development standards for building Mahaam OS.

The purpose is to ensure:

- Clean architecture
- Maintainable code
- Consistent development practices
- Long-term scalability
- Enterprise-level quality

---

# 2. General Development Principles

The development team and AI coding system must follow these principles:

---

## 2.1 Build the Complete Foundation

Do not create a temporary prototype that requires major rewriting later.

The first implementation must include:

- Correct architecture
- Correct database structure
- Correct module boundaries
- Correct permission model

---

## 2.2 Do Not Optimize for Speed at the Cost of Architecture

Avoid:

- Quick hacks
- Hardcoded business logic
- Duplicate code
- Temporary solutions without documentation

---

## 2.3 Think Long-Term

All implementation decisions should consider future expansion:

- More users
- More services
- More countries
- More integrations
- AI capabilities

---

# 3. Mandatory Pre-Coding Analysis Phase

Before writing any code, AI Studio MUST perform a complete analysis of all provided documents.

Required documents:

1. Product Requirements Document
2. System Architecture Document
3. Database Schema Specification
4. Features Specification
5. UI Specification
6. Workflow Specification
7. API Specification
8. Security and Permission Model
9. Development Rules

---

Before coding, AI Studio must provide:

## Understanding Report

Including:

- Product understanding
- Architecture understanding
- Main modules
- Database understanding
- User roles
- Workflow understanding
- Potential conflicts
- Missing information
- Technical risks

---

Coding must NOT start before approval of this analysis report.

---

# 4. Technology Rules

The implementation should follow:

---

## Frontend

Recommended:

- Next.js
- React
- TypeScript

---

## Backend

Recommended:

- NestJS
- TypeScript

---

## Database

Required:

- PostgreSQL

---

## ORM

Recommended:

- Prisma ORM

---

# 5. Code Organization Rules

The application must use modular architecture.

---

Backend example:

```text
src/

├── auth

├── users

├── crm

├── leads

├── opportunities

├── services

├── cases

├── workflows

├── tasks

├── documents

├── notifications

├── reports

└── common
```

---

Each module should contain:

```text
module/

├── controller

├── service

├── repository

├── dto

├── entity/model

├── validation

└── tests
```

---

# 6. Frontend Rules

Frontend must be component-based.

Required:

- Reusable components
- Clear separation
- Consistent UI patterns

---

Example:

```text
components/

├── Button

├── Table

├── Form

├── Modal

├── Timeline

└── StatusBadge
```

---

# 7. Business Logic Rules

Business logic must exist in Backend.

Forbidden:

Putting business rules inside:

- React components
- Frontend utilities
- Database triggers only

---

Correct:

```text
Frontend

↓

API

↓

Backend Service

↓

Database
```

---

# 8. Database Rules

The database must:

- Use migrations
- Preserve relationships
- Use foreign keys
- Avoid unnecessary duplication

---

Required:

Every important table should include:

```text
id

created_at

updated_at

created_by

updated_by

status
```

---

# 9. Naming Convention

Use English names for:

- Database tables
- Variables
- APIs
- Code files

---

Examples:

Correct:

```text
customer

opportunity

workflow_instance
```

Incorrect:

```text
moshtari

forosh

parvande
```

---

# 10. API Development Rules

All APIs must:

- Follow REST principles
- Have consistent responses
- Validate input
- Check permissions

---

Every endpoint requires:

1. Authentication check

2. Authorization check

3. Validation

---

# 11. Error Handling

The system must provide:

- Clear errors
- User-friendly messages
- Developer logs

---

Do not expose:

- Database errors
- Internal stack traces
- Sensitive information

---

# 12. Validation Rules

All user input must be validated.

Examples:

- Required fields
- Email format
- Phone format
- File type
- File size

---

# 13. Testing Requirements

The system should include:

---

## Unit Tests

For:

- Services
- Business rules
- Validation

---

## Integration Tests

For:

- APIs
- Database operations

---

## User Flow Tests

For critical flows:

Example:

Lead → Opportunity → Customer → Case

---

# 14. Documentation Requirements

The project must include:

- README.md
- Installation guide
- Environment configuration guide
- API documentation

---

# 15. Environment Configuration

Never hardcode:

- Database credentials
- API keys
- Secrets

Use environment variables.

Example:

```text
DATABASE_URL

JWT_SECRET

FILE_STORAGE_PATH

```

---

# 16. Logging Rules

The system should log:

- Errors
- Important operations
- Security events

---

Logs must not expose:

- Passwords
- Tokens
- Private documents

---

# 17. File Management Rules

Uploaded files must:

- Have controlled access
- Not use public URLs
- Store metadata separately

---

# 18. Git and Version Control Rules

The project should use:

- Clear commits
- Meaningful messages
- Feature branches when possible

---

Example:

Good:

```text
Add opportunity pipeline module
```

Bad:

```text
update
```

---

# 19. AI Development Rules

When AI generates code:

It must:

- Explain major decisions
- Avoid unnecessary dependencies
- Follow existing architecture
- Preserve previous functionality

---

AI must not:

- Remove existing modules without approval
- Change database architecture without explanation
- Replace working architecture with simpler alternatives

---

# 20. Feature Completion Definition

A feature is complete only when:

All are completed:

✓ Database changes

✓ Backend APIs

✓ Business logic

✓ Permissions

✓ Frontend screens

✓ Validation

✓ Error handling

✓ Tests

✓ Documentation

---

# 21. Development Sequence

Recommended order:

---

## Phase 1

Foundation:

- Project setup
- Authentication
- Database
- User management
- Permissions

---

## Phase 2

CRM:

- Contacts
- Organizations
- Customers
- Timeline

---

## Phase 3

Sales:

- Leads
- Opportunities
- Pipeline

---

## Phase 4

Operations:

- Services
- Cases
- Workflow
- Tasks
- Documents

---

## Phase 5

Management:

- Dashboard
- Reports
- Audit

---

# 22. Quality Standard

The final product must be:

- Production-ready
- Maintainable
- Extensible
- Secure

---

# 23. Final Rule

Mahaam OS must be developed as a serious enterprise platform, not as a temporary demo application.

Every implementation decision must support long-term organizational growth.

---

END OF DOCUMENT