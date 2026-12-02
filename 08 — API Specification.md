# Mahaam OS — API Specification Document
## Version 1.0

---

# 1. Purpose

This document defines the REST API architecture and endpoint requirements for Mahaam OS.

The API layer is the communication bridge between:

- Frontend Application
- Backend Services
- Future External Integrations

---

# 2. API Design Principles

The API must follow:

- REST architecture
- Clear resource naming
- Versioning
- Authentication protection
- Permission validation
- Consistent response formats

---

# 3. API Base Structure

All APIs must follow:

```text
/api/v1/{resource}
```

Example:

```text
/api/v1/contacts

/api/v1/cases

/api/v1/tasks
```

---

# 4. Authentication API

---

## 4.1 Login

### Endpoint

```http
POST /api/v1/auth/login
```

Purpose:

Authenticate users.

---

Request:

```json
{
  "email": "user@example.com",
  "password": "password"
}
```

---

Response:

```json
{
  "accessToken": "...",
  "refreshToken": "...",
  "user": {}
}
```

---

## 4.2 Refresh Token

```http
POST /api/v1/auth/refresh
```

Purpose:

Generate new access token.

---

## 4.3 Logout

```http
POST /api/v1/auth/logout
```

---

# 5. User Management API

---

# 5.1 Users List

```http
GET /api/v1/users
```

Permission:

Admin only.

---

# 5.2 Create User

```http
POST /api/v1/users
```

---

Request:

```json
{
"name":"",
"email":"",
"roleId":""
}
```

---

# 5.3 Update User

```http
PATCH /api/v1/users/{id}
```

---

# 5.4 User Profile

```http
GET /api/v1/users/me
```

---

# 6. Role and Permission API

---

## Roles

List:

```http
GET /api/v1/roles
```

Create:

```http
POST /api/v1/roles
```

Update:

```http
PATCH /api/v1/roles/{id}
```

---

## Permissions

```http
GET /api/v1/permissions
```

---

# 7. CRM API

---

# 7.1 Contacts

## List Contacts

```http
GET /api/v1/contacts
```

Supports:

- Search
- Filter
- Pagination

---

## Create Contact

```http
POST /api/v1/contacts
```

---

## Get Contact

```http
GET /api/v1/contacts/{id}
```

---

## Update Contact

```http
PATCH /api/v1/contacts/{id}
```

---

## Delete Contact

```http
DELETE /api/v1/contacts/{id}
```

---

# 7.2 Organizations

List:

```http
GET /api/v1/organizations
```

Create:

```http
POST /api/v1/organizations
```

Detail:

```http
GET /api/v1/organizations/{id}
```

---

# 8. Lead API

---

## Lead List

```http
GET /api/v1/leads
```

---

Filters:

- Status
- Owner
- Source
- Date

---

## Create Lead

```http
POST /api/v1/leads
```

---

## Update Lead

```http
PATCH /api/v1/leads/{id}
```

---

## Qualify Lead

```http
POST /api/v1/leads/{id}/qualify
```

---

## Convert Lead

```http
POST /api/v1/leads/{id}/convert
```

---

# 9. Opportunity API

---

## Opportunity List

```http
GET /api/v1/opportunities
```

---

## Create Opportunity

```http
POST /api/v1/opportunities
```

---

## Opportunity Detail

```http
GET /api/v1/opportunities/{id}
```

---

## Change Stage

```http
PATCH /api/v1/opportunities/{id}/stage
```

Example:

```json
{
"stage":"Proposal"
}
```

---

# 10. Service Management API

---

## Service Categories

```http
GET /api/v1/service-categories
```

---

## Services

List:

```http
GET /api/v1/services
```

Create:

```http
POST /api/v1/services
```

Update:

```http
PATCH /api/v1/services/{id}
```

---

## Service Packages

```http
GET /api/v1/services/{id}/packages
```

---

# 11. Case Management API

---

## Case List

```http
GET /api/v1/cases
```

---

## Create Case

```http
POST /api/v1/cases
```

---

## Case Detail

```http
GET /api/v1/cases/{id}
```

---

## Update Case Status

```http
PATCH /api/v1/cases/{id}/status
```

---

# 12. Workflow API

---

## Workflow Templates

List:

```http
GET /api/v1/workflows/templates
```

---

Create:

```http
POST /api/v1/workflows/templates
```

---

## Start Workflow

```http
POST /api/v1/workflows/start
```

Request:

```json
{
"templateId":"",
"caseId":""
}
```

---

## Workflow Instance Detail

```http
GET /api/v1/workflows/{id}
```

---

## Complete Step

```http
POST /api/v1/workflows/{id}/steps/{stepId}/complete
```

---

# 13. Task API

---

## Task List

```http
GET /api/v1/tasks
```

---

Filters:

- User
- Status
- Priority
- Due date

---

## Create Task

```http
POST /api/v1/tasks
```

---

## Update Task

```http
PATCH /api/v1/tasks/{id}
```

---

## Complete Task

```http
POST /api/v1/tasks/{id}/complete
```

---

# 14. Document API

---

## Upload Document

```http
POST /api/v1/documents/upload
```

---

## Document List

```http
GET /api/v1/documents
```

---

## Document Detail

```http
GET /api/v1/documents/{id}
```

---

## Review Document

```http
PATCH /api/v1/documents/{id}/review
```

Request:

```json
{
"status":"Approved"
}
```

---

# 15. Activity API

---

## Timeline

```http
GET /api/v1/{entity}/{id}/timeline
```

Example:

```text
/api/v1/customers/123/timeline
```

---

## Create Activity

```http
POST /api/v1/activities
```

---

# 16. Notification API

---

## Notifications

```http
GET /api/v1/notifications
```

---

## Mark Read

```http
PATCH /api/v1/notifications/{id}/read
```

---

# 17. Dashboard API

---

## User Dashboard

```http
GET /api/v1/dashboard/user
```

---

## Management Dashboard

```http
GET /api/v1/dashboard/management
```

---

# 18. Reporting API

---

## Reports List

```http
GET /api/v1/reports
```

---

## Generate Report

```http
POST /api/v1/reports/generate
```

---

# 19. Search API

Global search:

```http
GET /api/v1/search?q=
```

Must search:

- Contacts
- Organizations
- Cases
- Opportunities
- Documents

---

# 20. Audit API

---

## Audit Logs

```http
GET /api/v1/audit-logs
```

Permission:

Administrator / Management

---

# 21. API Response Format

All responses should follow:

Success:

```json
{
"success":true,
"data":{},
"message":""
}
```

---

Error:

```json
{
"success":false,
"error":{
"code":"",
"message":""
}
}
```

---

# 22. Validation Requirements

Backend must validate:

- Required fields
- Data format
- Permission
- Ownership
- Business rules

---

# 23. Security Requirements

Every protected endpoint must verify:

1. Authentication

2. Authorization

3. Resource access permission

---

# 24. API Documentation

The system should generate:

- OpenAPI documentation
- Swagger interface

---

# 25. Future Integration Readiness

The API architecture should support future connection with:

- Telephony systems
- Email providers
- Messaging platforms
- External partner systems
- AI services

---

# 26. Final API Principle

The API layer is the business gateway of Mahaam OS.

Frontend applications, mobile applications, and external integrations must communicate through this layer.

No direct database access from clients is allowed.

---

END OF DOCUMENT