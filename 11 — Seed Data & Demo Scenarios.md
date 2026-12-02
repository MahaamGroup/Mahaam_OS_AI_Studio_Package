# Mahaam OS — Seed Data & Demo Scenarios
## Version 1.0

---

# 1. Purpose

This document defines initial demo data and business scenarios required for testing Mahaam OS.

The purpose is to:

- Validate system functionality
- Test relationships between modules
- Demonstrate real operational workflows
- Provide realistic development data

---

# 2. Seed Data Principles

Demo data must:

- Represent realistic business usage
- Cover different modules
- Demonstrate relationships
- Not contain real personal information

---

# 3. Default System Users

The system should create initial users.

---

# 3.1 Super Admin

```text
Name:

System Administrator


Role:

Super Admin


Email:

admin@mahaam.local

```

Permissions:

Full access.

---

# 3.2 CRM Manager

```text
Name:

CRM Manager


Role:

CRM Manager


Email:

crm.manager@mahaam.local

```

Permissions:

CRM management.

---

# 3.3 Sales User

```text
Name:

Sales Specialist


Role:

Sales User


Email:

sales@mahaam.local

```

Permissions:

- Leads
- Opportunities
- Customers assigned to user

---

# 3.4 Case Operator

```text
Name:

Case Specialist


Role:

Employee


Email:

operator@mahaam.local

```

Permissions:

- Cases
- Tasks
- Documents

---

# 4. Sample Organizations

Create sample organizations.

---

## Organization 1

```text
Name:

International Medical Center


Type:

Healthcare Institution


Country:

Germany

```

---

## Organization 2

```text
Name:

European Business Consulting Group


Type:

Business Partner


Country:

Austria

```

---

# 5. Sample Contacts

---

## Contact 1

```text
First Name:

Ali


Last Name:

Ahmadi


Profession:

Physician


Nationality:

Iranian


Language:

Persian

```

Status:

Potential Customer

---

## Contact 2

```text
First Name:

Sara


Last Name:

Karimi


Profession:

Business Owner


Nationality:

Iranian

```

Status:

Potential Investor

---

# 6. Sample Customers

---

## Customer 1

```text
Name:

Dr. Ali Ahmadi


Customer Type:

Individual


Customer Level:

VIP


Status:

Active

```

---

## Customer 2

```text
Name:

Karimi Trading Company


Customer Type:

Corporate


Status:

Active

```

---

# 7. Sample Services

---

## Service Category

```text
International Development

```

---

Services:

---

## Service 1

```text
Name:

Professional Development Program


Category:

International Development

```

---

## Service 2

```text
Name:

Specialized Business Delegation


Category:

Business Services

```

---

## Service 3

```text
Name:

Medical Specialized Travel


Category:

Specialized Travel

```

---

# 8. Sample Leads

---

## Lead 1

```text
Name:

Mohammad Reza Hosseini


Source:

Website


Interested Service:

Professional Development Program


Status:

Qualified

```

Assigned:

Sales Specialist

---

## Lead 2

```text
Name:

Nima Ebrahimi


Source:

Conference


Interested Service:

Business Delegation


Status:

New

```

---

# 9. Lead Conversion Scenario

Scenario:

A qualified lead becomes a customer.

Flow:


```text
Lead Created

↓

Lead Qualified

↓

Opportunity Created

↓

Customer Created

```

Expected result:

- Lead history remains.
- Customer record is created.
- Opportunity is linked.

---

# 10. Sample Opportunities

---

## Opportunity 1

```text
Name:

Germany Professional Program


Customer:

Dr. Ali Ahmadi


Service:

Professional Development Program


Stage:

Proposal


Estimated Value:

35000 EUR


Probability:

60%

```

---

## Opportunity 2

```text
Name:

Business Expansion Consultation


Customer:

Karimi Trading Company


Stage:

Negotiation


Probability:

70%

```

---

# 11. Sample Workflow Templates

---

# Workflow 1

## Name

Professional Development Process

---

Stages:


```text
1.

Initial Assessment


2.

Document Collection


3.

Expert Review


4.

Final Processing


5.

Completion

```

---

# Workflow 2

## Name

Specialized Travel Process

---

Stages:


```text
1.

Requirement Collection


2.

Partner Coordination


3.

Travel Preparation


4.

Execution


5.

Follow-up

```

---

# 12. Sample Case

Create:

```text
Case Number:

CASE-10001


Customer:

Dr. Ali Ahmadi


Service:

Professional Development Program


Status:

In Progress

```

---

Workflow:

Professional Development Process

---

Current Stage:

Document Collection

---

# 13. Sample Tasks

---

Task 1

```text
Title:

Review Customer Documents


Assigned:

Case Specialist


Priority:

High


Status:

Open


Due Date:

5 Days

```

---

Task 2

```text
Title:

Schedule Expert Consultation


Assigned:

Sales Specialist


Priority:

Medium

```

---

# 14. Sample Documents

---

Document 1

```text
Name:

Passport Copy


Related To:

CASE-10001


Status:

Uploaded


Visibility:

Customer Visible

```

---

Document 2

```text
Name:

Internal Evaluation Report


Related To:

CASE-10001


Status:

Approved


Visibility:

Internal Only

```

---

# 15. Sample Activities

Create timeline:

---

Activity 1

```text
Type:

Call


Description:

Initial customer consultation completed.

```

---

Activity 2

```text
Type:

Meeting


Description:

Service explanation meeting completed.

```

---

Activity 3

```text
Type:

Document Upload


Description:

Passport uploaded by customer.

```

---

# 16. Dashboard Test Data

Management dashboard should show:

---

## KPI

```text
Active Customers:

2


Open Opportunities:

2


Active Cases:

1


Pending Tasks:

2

```

---

## Pipeline

```text
New:

1


Proposal:

1


Negotiation:

1


Won:

0

```

---

# 17. Permission Testing Scenarios

---

# Scenario 1

Sales User:

Can:

✓ View assigned leads

✓ Create opportunity


Cannot:

✗ Manage users

✗ View audit logs

---

# Scenario 2

Case Operator:

Can:

✓ Update assigned case

✓ Upload documents


Cannot:

✗ Change system permissions

---

# Scenario 3

Customer Portal User:

Can:

✓ View own case milestone

✓ Upload requested documents


Cannot:

✗ View internal notes

---

# 18. Workflow Testing Scenario

Expected flow:


```text
Create Case

↓

Start Workflow

↓

Generate Tasks

↓

Upload Required Documents

↓

Approve Documents

↓

Move Stage

↓

Complete Case

```

---

# 19. Search Testing

Global search should find:

- Customers
- Contacts
- Cases
- Opportunities
- Documents

---

# 20. Final Requirement

Seed data should allow a developer or manager to immediately understand:

- How the system works
- How modules are connected
- How business processes operate

---

END OF DOCUMENT