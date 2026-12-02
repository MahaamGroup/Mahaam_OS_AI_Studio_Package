# Mahaam OS — UI Specification Document
## Version 1.0

---

# 1. Purpose

This document defines the user interface structure and interaction requirements for Mahaam OS.

The purpose is to create an enterprise-grade interface that allows users to manage:

- Customers
- Leads
- Opportunities
- Services
- Cases
- Workflows
- Tasks
- Documents
- Reports

---

# 2. UI Design Principles

The interface must follow these principles:

---

## 2.1 Enterprise Simplicity

The UI should be:

- Clear
- Professional
- Efficient
- Suitable for daily operational use

Avoid:

- Excessive animations
- Decorative elements
- Consumer-style interfaces

---

## 2.2 Information Density

Because Mahaam OS is an operational system:

The interface should optimize:

- Visibility
- Quick decision making
- Fast navigation

---

## 2.3 Role-Based Experience

Different users should see different information based on:

- Role
- Permission
- Responsibility

---

## 2.4 RTL and International Support

The UI must support:

Primary:

- Persian RTL

Secondary:

- English LTR

Future:

- German
- French

---

# 3. Global Application Layout

The application layout:

```text
+------------------------------------------------+

| Header                                         |

+------------------------------------------------+

| Sidebar | Main Content                         |

|         |                                      |

|         |                                      |

+------------------------------------------------+

```

---

# 4. Header Component

The header should include:

## User Area

Display:

- User name
- Profile
- Logout

---

## Notifications

Display:

- New notifications
- Pending actions

---

## Search

Global search capability:

Search:

- Customers
- Organizations
- Cases
- Opportunities
- Documents

---

# 5. Sidebar Navigation

Main navigation:

```text
Dashboard

CRM

Leads

Opportunities

Services

Cases

Tasks

Documents

Reports

Administration

```

---

# 6. Dashboard UI

## Purpose

Provide operational overview.

---

# 6.1 Management Dashboard

For managers.

Display:

## KPI Cards

Examples:

- Active Customers
- Open Opportunities
- Active Cases
- Delayed Tasks

---

## Pipeline Widget

Show:

- Lead pipeline
- Opportunity stages

---

## Workflow Status

Show:

- Active workflows
- Delayed processes

---

## Team Performance

Show:

- Task completion
- Workload

---

# 6.2 User Dashboard

For employees.

Display:

- My tasks
- My leads
- My cases
- Notifications
- Upcoming deadlines

---

# 7. CRM UI

---

# 7.1 Contact List Page

Purpose:

Manage people.

---

Components:

## Search Bar

Search by:

- Name
- Mobile
- Email
- Profession

---

## Filters

Filter by:

- Customer type
- Status
- Owner

---

## Table Columns

Recommended:

- Name
- Mobile
- Profession
- Status
- Owner
- Last Activity

---

Actions:

- Create Contact
- Edit
- View Profile

---

# 7.2 Contact Detail Page

Central customer view.

Layout:

## Header Section

Display:

- Name
- Customer status
- Owner
- Contact information

---

## Tabs

Required:

```text
Overview

Timeline

Opportunities

Cases

Tasks

Documents

Notes

```

---

# 7.3 Organization Detail Page

Display:

- Company information
- Related persons
- Cases
- Opportunities
- Activities

---

# 8. Lead Management UI

---

# 8.1 Lead List

Display:

- Lead name
- Source
- Interested service
- Status
- Assigned user

---

Actions:

- Create Lead
- Assign
- Qualify
- Convert

---

# 8.2 Lead Detail

Display:

- Contact information
- Qualification information
- Activities
- Conversion status

---

# 9. Opportunity UI

---

# 9.1 Pipeline View

Main visualization:

Kanban board.

Example:

```text
New

↓

Qualification

↓

Proposal

↓

Negotiation

↓

Won / Lost

```

---

Each card displays:

- Customer
- Service
- Value
- Probability
- Owner

---

# 9.2 Opportunity Detail

Display:

- Customer
- Service
- Estimated value
- Stage
- Activities
- Related case

---

# 10. Service Management UI

---

# 10.1 Service Catalog

Display:

- Categories
- Services
- Packages

---

Actions:

- Create
- Edit
- Activate
- Archive

---

# 11. Case Management UI

---

# 11.1 Case List

Display:

- Case number
- Customer
- Service
- Status
- Owner
- Priority

---

Filters:

- Status
- Owner
- Service
- Date

---

# 11.2 Case Detail Page

This is one of the most important screens.

Layout:

## Case Header

Display:

- Customer
- Service
- Status
- Current workflow stage
- Owner

---

## Main Tabs

```text
Overview

Workflow

Tasks

Documents

Timeline

Notes

```

---

# 11.3 Workflow View

Display:

Visual process progress.

Example:

```text
✓ Assessment

✓ Documents

→ Review

○ Completion

```

---

Show:

- Current stage
- Completed stages
- Pending actions

---

# 12. Task Management UI

---

# 12.1 Task List

Display:

- Task title
- Assigned user
- Priority
- Due date
- Status

---

Views:

- List
- Calendar

---

# 12.2 Task Detail

Display:

- Description
- Related customer/case
- History
- Comments

---

# 13. Document Management UI

---

# 13.1 Document Center

Display:

- File name
- Type
- Related object
- Status
- Version

---

# 13.2 Document Review Screen

Actions:

- Approve
- Reject
- Request correction

---

# 14. Activity Timeline UI

Unified timeline:

Example:


```text
10:30

Phone call recorded


12:00

Document uploaded


15:00

Task completed

```

---

# 15. Notification UI

Notification center:

Display:

- New tasks
- Workflow changes
- Approval requests

---

# 16. Administration UI

---

# 16.1 User Management

Pages:

- User list
- Create user
- Edit user
- Assign roles

---

# 16.2 Role Management

Display:

- Roles
- Permissions
- Access matrix

---

# 16.3 System Settings

Manage:

- General settings
- Language
- Notifications
- Master data

---

# 17. Forms Requirements

All forms must support:

- Validation
- Required fields
- Error messages
- Save confirmation
- Cancel action

---

# 18. Table Requirements

All major tables should support:

- Pagination
- Sorting
- Filtering
- Search
- Export capability (future)

---

# 19. Mobile and Responsive Requirements

The first version should support:

- Desktop
- Tablet

Mobile browser support:

Basic responsive behavior.

---

# 20. UI Components Library

The implementation should use reusable components:

Examples:

- Buttons
- Forms
- Tables
- Cards
- Modals
- Tabs
- Timeline
- Status badges

---

# 21. UI Security Requirements

The UI must:

- Hide unauthorized actions
- Prevent access to unauthorized pages
- Respect backend permissions

Frontend permission checks must never replace backend security.

---

# 22. UX Rules

The system should minimize:

- Duplicate data entry
- Repeated navigation
- Unnecessary clicks

---

# 23. Future UI Extensions

Architecture should allow future addition of:

- Customer portal
- Partner portal
- Mobile application
- AI assistant interface

---

# 24. Final UI Principle

Mahaam OS interface must feel like:

A professional enterprise operation center.

Not:

A simple contact management application.

---

END OF DOCUMENT