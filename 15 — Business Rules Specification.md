# Mahaam OS — Business Rules Specification
## Version 1.0

---

# 1. Purpose

This document defines the business rules and operational logic of Mahaam OS.

The purpose is to ensure that the application does not only store data, but correctly represents Mahaam business processes.

Business rules define:

- How entities relate.
- How information moves through the system.
- Who can perform actions.
- When automated actions occur.

---

# 2. Core Business Model

Mahaam OS follows a relationship-driven and case-based business model.

The primary lifecycle is:

```text
Contact

↓

Lead

↓

Opportunity

↓

Customer

↓

Service

↓

Case

↓

Workflow

↓

Completion

↓

Relationship Expansion
```

---

# 3. Entity Separation Rules

## Rule 3.1 — Contact

Contact represents any person or organization known by the system.

Examples:

- Website inquiry
- Event participant
- Marketing contact
- Previous customer
- Potential customer

A Contact does not automatically mean a Customer.

---

## Rule 3.2 — Customer

Customer represents a contact with an active or valuable business relationship.

A Contact may become a Customer when one of the following occurs:

- Contract is created.
- Paid service begins.
- Active case is opened.
- Management approves customer status.

---

## Rule 3.3 — Case

Case represents a specific business process or service delivery instance.

Examples:

- Residency process
- Business development project
- Specialized travel service
- Investment consultation

A Customer may have multiple Cases.

---

# 4. Lead Management Rules

## Rule 4.1

Every new incoming inquiry should initially enter the Lead process.

Sources may include:

- Website
- Event
- Referral
- Manual entry
- Import

---

## Rule 4.2

A Lead must have:

- Source
- Assigned owner
- Status
- Interested service

---

## Rule 4.3

Lead statuses:

```text
New

↓

Contacted

↓

Qualified

↓

Opportunity Created

↓

Converted

↓

Lost
```

---

# 5. Opportunity Rules

## Rule 5.1

An Opportunity represents a potential commercial transaction.

Each Opportunity requires:

- Customer or qualified Lead
- Service
- Estimated value
- Sales owner
- Pipeline stage

---

## Rule 5.2

Opportunity stages:

```text
Initial Assessment

↓

Needs Analysis

↓

Proposal

↓

Negotiation

↓

Won / Lost
```

---

## Rule 5.3

Changing important Opportunity stages must create an audit record.

---

# 6. Customer Creation Rules

Customer creation must preserve history.

When a Lead converts:

The system must:

- Keep original Lead record.
- Create Customer profile.
- Transfer communication history.
- Link Opportunity.
- Preserve audit trail.

---

# 7. Service Rules

Services are configurable business offerings.

A Service may define:

- Required documents.
- Workflow template.
- Default tasks.
- Responsible department.
- Customer visibility settings.

---

# 8. Case Management Rules

## Rule 8.1

A Case must always belong to:

- Customer
- Service
- Responsible owner

---

## Rule 8.2

Case status must not replace Workflow.

Status is a summary.

Workflow controls execution.

---

Incorrect:

```text
Case.status = Processing
```

Correct:

```text
Case

↓

Workflow Instance

↓

Stages

↓

Tasks

↓

Completion
```

---

# 9. Workflow Rules

## Rule 9.1

Workflows must be template-based.

Different services should reuse configurable templates.

---

## Rule 9.2

Workflow consists of:

- Template
- Instance
- Stages
- Transitions
- Tasks
- History

---

## Rule 9.3

Moving between stages may trigger:

- Task creation
- Notification
- Document request
- Approval request

---

# 10. Task Management Rules

Tasks must support:

- Assignment
- Priority
- Deadline
- Status
- Related entity

---

A Task may belong to:

- Customer
- Opportunity
- Case
- Workflow stage

---

# 11. Document Rules

Documents are independent entities.

Every document requires:

- Owner
- Related entity
- Visibility level
- Upload history

---

Visibility options:

```text
Internal Only

Customer Visible

Customer Required Signature
```

---

# 12. Customer Portal Rules

Customer Portal must never expose internal CRM information.

The customer can see:

- Public milestone
- Approved documents
- Official messages
- Required documents
- General progress

---

The customer cannot see:

- Internal notes
- Internal scores
- Employee discussions
- Private evaluations

---

# 13. Milestone Rules

Milestones are customer-facing progress indicators.

They are different from internal workflow stages.

Example:

Internal:

```text
Legal Review

Financial Check

Partner Coordination

Internal Approval
```

Customer view:

```text
Application Received

Evaluation Completed

Documents Under Review

Next Step Preparation
```

---

# 14. Permission Rules

Every sensitive action requires permission validation.

Examples:

Only authorized users can:

- Change workflow templates.
- Modify permissions.
- View internal notes.
- Approve customer documents.

---

# 15. Dynamic Field Rules

Business users should be able to add configurable fields without code changes.

Dynamic fields must support:

- Entity selection
- Field type
- Required status
- Visibility
- Permission control

---

# 16. Communication Rules

All customer interactions should be traceable.

Communication history may include:

- Calls
- Emails
- Messages
- Meetings
- Notes

---

# 17. Automation Rules

The system should support automated actions:

Examples:

- Reminder creation
- Deadline alerts
- Notification generation
- Document request
- Follow-up task creation

---

# 18. Audit Rules

Important business changes must be logged.

Examples:

- Status changes
- Permission changes
- Document approvals
- Workflow transitions
- Customer updates

---

# 19. AI Assistant Rules

AI capabilities must assist users but must not bypass business rules.

AI may:

- Summarize records.
- Extract information.
- Suggest actions.
- Assist decisions.

AI may not:

- Change critical data without permission.
- Override workflow rules.
- Access unauthorized information.

---

# 20. Final Business Principle

Mahaam OS must operate as a business operating system.

The goal is not only storing information.

The goal is controlling, improving, and scaling business processes.

---

END OF DOCUMENT