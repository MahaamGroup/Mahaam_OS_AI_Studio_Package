# Mahaam OS — Database Schema Specification
## Version 1.0

---

# 1. Database Overview

## Database Technology

Recommended:

PostgreSQL

---

## ORM

Recommended:

Prisma ORM

---

# 2. Database Design Principles

The database must follow these principles:

## 2.1 Data Integrity

All important business entities must have:

- Unique identifiers
- Timestamps
- Ownership information
- Status tracking

---

## 2.2 Relationship-Based Design

The system must preserve relationships between:

- People
- Organizations
- Customers
- Services
- Cases
- Activities

---

## 2.3 Historical Data Preservation

Important business changes must not overwrite history.

Examples:

- Status changes
- Ownership changes
- Document versions
- Customer interactions

---

# 3. Common Fields

Most main entities should include:

```text
id

created_at

updated_at

created_by

updated_by

status

is_active

```

---

# 4. User Management Domain

---

# 4.1 users

Purpose:

System users.

Fields:


```text
id

first_name

last_name

email

mobile

password_hash

avatar

status

last_login_at

created_at

updated_at

```

---

Relationships:

User can have:

- Roles
- Tasks
- Activities
- Assigned Cases
- Assigned Leads

---

# 4.2 roles

Purpose:

Define user roles.

Fields:


```text
id

name

description

created_at

```

Examples:

```text
Admin

Sales Manager

Sales User

Case Manager

Finance

Viewer

```

---

# 4.3 permissions

Purpose:

Define system permissions.

Fields:


```text
id

code

name

module

description

```

Examples:

```text
contact.view

contact.create

case.manage

user.manage

```

---

# 4.4 user_roles

Relationship table.


Fields:


```text
user_id

role_id

```

---

# 4.5 role_permissions

Relationship table.


Fields:


```text
role_id

permission_id

```

---

# 5. Identity and Relationship Domain

---

# 5.1 persons

Purpose:

Store individual people.

Important:

A person is not automatically a customer.

Fields:


```text
id

first_name

last_name

middle_name

gender

date_of_birth

nationality

passport_number

email

mobile

phone

preferred_language

profession_id

notes

```

---

Examples:

- Doctor
- Investor
- Manager
- Partner Contact

---

# 5.2 organizations

Purpose:

Store companies and institutions.


Fields:


```text
id

name

legal_name

organization_type

country_id

city_id

website

email

phone

address

description

```

Examples:

- Hospital
- Company
- University
- Partner Organization

---

# 5.3 relationships

Purpose:

Manage flexible relationships.

Fields:


```text
id

person_id

organization_id

relationship_type

start_date

end_date

notes

```

Examples:

A person can be:

- Customer
- Partner
- Speaker
- Referral Source

---

# 6. Customer Domain

---

# 6.1 customers

Purpose:

Customer profile.

Fields:


```text
id

person_id

organization_id

customer_type

customer_status

customer_level

owner_user_id

source_id

```

---

Customer Types:

```text
Individual

Corporate

VIP

Partner

```

---

Customer Status:


```text
Lead

Prospect

Active

Inactive

Archived

```

---

# 7. Lead Management Domain

---

# 7.1 leads

Purpose:

Potential customers before conversion.


Fields:


```text
id

person_id

organization_id

source_id

interested_service_id

lead_status

assigned_user_id

qualification_score

notes

created_at

```

---

Lead Status:


```text
New

Contacted

Qualified

Rejected

Converted

```

---

# 7.2 lead_activities

Purpose:

Track lead interactions.


Fields:


```text
id

lead_id

activity_type

description

user_id

activity_date

```

---

# 8. Opportunity Domain

---

# 8.1 opportunities

Purpose:

Potential business deals.


Fields:


```text
id

customer_id

service_id

name

stage

estimated_value

currency

probability

expected_close_date

owner_user_id

status

```

---

Opportunity Stages:


```text
New

Qualification

Consultation

Proposal

Negotiation

Won

Lost

```

---

# 9. Service Management Domain

---

# 9.1 service_categories

Fields:


```text
id

name

description

parent_id

```

---

# 9.2 services

Purpose:

Master service catalog.


Fields:


```text
id

category_id

name

code

description

status

owner_user_id

version

```

---

Examples:


```text
International Development

Specialized Travel

Healthcare Services

Business Services

```

---

# 9.3 service_packages

Fields:


```text
id

service_id

name

description

price

currency

duration

status

```

---

# 10. Case Management Domain

---

# 10.1 cases

Purpose:

Actual customer service delivery.


Fields:


```text
id

customer_id

opportunity_id

service_id

package_id

case_number

title

status

priority

owner_user_id

start_date

end_date

```

---

Case Status:


```text
Open

In Progress

Waiting

Completed

Cancelled

```

---

# 11. Workflow Domain

---

# 11.1 workflow_templates

Purpose:

Reusable processes.


Fields:


```text
id

name

description

service_id

version

status

```

---

# 11.2 workflow_instances

Purpose:

Running workflows.


Fields:


```text
id

template_id

case_id

current_stage

status

started_at

completed_at

```

---

# 11.3 workflow_steps

Fields:


```text
id

template_id

name

sequence

required

```

---

# 12. Task Management Domain

---

# 12.1 tasks

Purpose:

Employee activities.


Fields:


```text
id

title

description

assigned_user_id

created_by

priority

status

due_date

related_entity_type

related_entity_id

```

---

Task Status:


```text
Open

In Progress

Completed

Cancelled

```

---

# 13. Document Management Domain

---

# 13.1 documents

Purpose:

Document metadata.


Fields:


```text
id

name

document_type

file_path

file_size

mime_type

owner_type

owner_id

uploaded_by

status

version

```

---

Document Status:


```text
Required

Uploaded

Under Review

Approved

Rejected

Need Correction

```

---

# 13.2 document_versions

Fields:


```text
id

document_id

version_number

file_path

uploaded_by

created_at

```

---

# 14. Activity Timeline Domain

---

# 14.1 activities

Purpose:

Unified interaction history.


Fields:


```text
id

activity_type

subject

description

user_id

related_type

related_id

activity_date

```

---

Activity Types:


```text
Call

Meeting

Email

Note

Message

Task

```

---

# 15. Notification Domain

---

# 15.1 notifications

Fields:


```text
id

user_id

title

message

type

is_read

created_at

```

---

# 16. Partner Management Domain

---

# 16.1 partners

Fields:


```text
id

organization_id

partner_type

country_id

status

agreement_status

owner_user_id

```

---

# 17. Geographic Master Data

---

# 17.1 countries

Fields:


```text
id

name

english_name

iso_code

currency

language

```

---

# 17.2 cities

Fields:


```text
id

country_id

name

english_name

```

---

# 18. Profession Master Data

---

# 18.1 professions

Fields:


```text
id

name

english_name

category

```

---

Examples:


```text
Physician

Engineer

Lawyer

Investor

Manager

```

---

# 19. Financial Foundation

---

# 19.1 payments

Fields:


```text
id

customer_id

case_id

amount

currency

payment_status

payment_date

```

---

# 20. Audit Domain

---

# 20.1 audit_logs

Purpose:

Track system changes.


Fields:


```text
id

user_id

action

entity_type

entity_id

old_value

new_value

created_at

```

---

# 21. Main Entity Relationships

High-level:


```text
Person

 |

Customer

 |

Case

 |

Workflow

 |

Tasks

 |

Documents


```


Sales:


```text
Lead

↓

Opportunity

↓

Customer

↓

Case

```

Services:


```text
Service

↓

Package

↓

Case

```

---

# 22. Database Constraints

The system must enforce:

- Unique customer identifiers
- Duplicate prevention
- Required relationships
- Foreign key integrity
- Soft deletion where required

---

# 23. Index Requirements

Important indexes:

```text
customers.mobile

customers.email

persons.mobile

leads.status

opportunities.stage

cases.status

tasks.assigned_user_id

documents.owner_id

```

---

# 24. Future Extension Compatibility

The database must allow future addition of:

- AI recommendations
- Advanced analytics
- Customer portal
- External integrations
- Mobile applications

without major restructuring.

---

END OF DOCUMENT