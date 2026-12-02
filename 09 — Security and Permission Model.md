# Mahaam OS — Security and Permission Model
## Version 1.0

---

# 1. Purpose

This document defines the security architecture, access control model, data visibility rules, and protection requirements of Mahaam OS.

The goal is to ensure:

- Secure access
- Controlled information sharing
- Protection of customer data
- Operational accountability
- Auditability

---

# 2. Security Principles

Mahaam OS must follow these principles:

---

## 2.1 Least Privilege Principle

Users should only access information required for their responsibilities.

No user should automatically have access to all organizational data.

---

## 2.2 Permission-Based Architecture

Access must be controlled through:

- Roles
- Permissions
- Ownership
- Data scope

---

## 2.3 Backend Security First

Frontend permission controls are only for user experience.

The backend must always enforce:

- Authentication
- Authorization
- Data access rules

---

## 2.4 Audit Everything Important

Important actions must be traceable.

The system must record:

- Who
- What
- When
- Before value
- After value

---

# 3. Authentication Security

## Authentication Method

Recommended:

JWT-based authentication

with:

- Access Token
- Refresh Token

---

# 4. Password Security

Requirements:

- Passwords must never be stored as plain text.
- Password hashing must use secure algorithms.
- Password reset must use secure verification.

---

# 5. Role-Based Access Control (RBAC)

Mahaam OS uses:

Role Based Access Control.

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

# 6. System Roles

---

# 6.1 Super Admin

Purpose:

Complete system administration.

Permissions:

- Manage users
- Manage roles
- Manage permissions
- View all data
- Configure system
- View audit logs

---

# 6.2 CRM Manager

Purpose:

Manage customer relationships.

Permissions:

- Manage contacts
- Manage customers
- Manage leads
- Manage opportunities
- Manage cases
- View CRM reports

---

# 6.3 Internal Manager

Purpose:

Operational supervision.

Permissions:

- View department operations
- Monitor workflows
- Approve important actions
- Review performance

---

# 6.4 Department Manager

Purpose:

Manage a business unit.

Examples:

- International Development
- Specialized Travel
- Healthcare
- Business Services

Permissions:

- View department customers
- Manage department cases
- Assign tasks
- View team performance

---

# 6.5 Employee / Operator

Purpose:

Daily operational work.

Permissions:

- View assigned customers
- Update assigned cases
- Complete tasks
- Add activities
- Upload documents

---

# 6.6 Customer Portal User

Purpose:

External customer access.

Important:

Customer Portal User is NOT an internal employee.

---

Customer can:

- View own case status
- View approved milestones
- Upload requested documents
- View approved documents
- Receive official messages

---

Customer cannot:

- View internal notes
- View employee comments
- View internal workflow
- View financial internal data
- View other customers

---

# 7. Data Visibility Model

Access is controlled by:

## 7.1 Ownership

Example:

Employee sees:

- Own leads
- Own tasks
- Assigned cases

---

## 7.2 Department Scope

Example:

Department Manager sees:

- Department cases
- Department customers
- Department reports

---

## 7.3 Global Scope

Only authorized roles see:

- All customers
- All cases
- All reports

---

# 8. Customer Portal Security Model

Internal Case data must never be directly exposed.

Architecture:


```text
Internal Case Data

        |

        |

Customer View Layer

        |

        |

Customer Portal

```

---

# 9. Customer Visibility Rules

Each information object must have visibility level.

Example:

## Documents

Visibility:

```text
Internal Only

Customer Visible

Customer Required Signature

```

---

## Notes

Visibility:

```text
Internal Note

Customer Message

```

---

## Workflow

Internal:

```text
Legal Review

Financial Check

Internal Approval

```

Customer:

```text
Assessment Completed

Documents Received

Processing Started

```

---

# 10. Permission Categories

Permissions should be grouped by module.

Example:

---

## CRM Permissions

```text
crm.contact.view

crm.contact.create

crm.contact.edit

crm.contact.delete

```

---

## Case Permissions

```text
case.view

case.create

case.edit

case.assign

case.close

```

---

## Workflow Permissions

```text
workflow.view

workflow.start

workflow.modify

workflow.approve

```

---

## Document Permissions

```text
document.view

document.upload

document.approve

document.delete

```

---

# 11. Dynamic Permission Support

The system should allow future creation of new permissions without major code changes.

---

# 12. Audit Logging

The system must record:

## User Actions

Examples:

- Login
- Logout
- Create record
- Update record
- Delete record

---

## Business Actions

Examples:

- Opportunity stage changed
- Case assigned
- Document approved
- Workflow completed

---

Audit record:

```text
User

Action

Entity

Entity ID

Old Value

New Value

Timestamp

IP Address

```

---

# 13. Sensitive Data Protection

Sensitive information includes:

- Passport information
- Personal identification
- Financial information
- Contracts
- Private documents

---

Requirements:

- Restricted access
- Controlled download
- Audit download actions

---

# 14. File Security

Documents must support:

- Access permission
- Ownership
- Visibility level
- Download authorization

---

Direct public file URLs are not allowed.

---

# 15. API Security

Every protected API endpoint must validate:

1. Authentication

2. Permission

3. Resource ownership

4. Business rules

---

# 16. Session Security

Requirements:

- Token expiration
- Secure refresh mechanism
- Logout invalidation
- Session monitoring

---

# 17. Backup Security

Backups must include:

- Database backup
- Document storage backup
- Configuration backup

---

Backup access must be restricted.

---

# 18. Development Security Rules

Developers must not:

- Hardcode passwords
- Store secrets in source code
- Disable permission checks
- Skip validation

---

# 19. Future Security Extensions

Architecture should allow:

- Two-factor authentication
- Advanced encryption
- External identity providers
- Customer identity verification

---

# 20. Final Security Principle

Mahaam OS manages valuable organizational knowledge and customer information.

Security must be built into the architecture from the beginning, not added later.

---

END OF DOCUMENT