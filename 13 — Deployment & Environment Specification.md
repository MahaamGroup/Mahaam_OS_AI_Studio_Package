# Mahaam OS — Deployment & Environment Specification
## Version 1.0

---

# 1. Purpose

This document defines the deployment architecture, runtime environment, configuration requirements, and operational setup of Mahaam OS.

The goal is to ensure that the generated application can be deployed reliably in a real business environment.

---

# 2. Deployment Philosophy

Mahaam OS must be designed as a production-capable enterprise application.

The system must support:

- Internal company deployment
- Future cloud deployment
- Data ownership
- Controlled access
- Backup and recovery

---

# 3. Initial Deployment Target

## Primary Environment

Mahaam OS Version 1 will initially run on an internal company server environment.

Target:

- On-premise deployment
- Controlled network access
- Internal data ownership

---

# 4. Recommended Runtime Architecture

The recommended deployment structure:


```text
                    Users

                      |

                      |

              Reverse Proxy

                      |

        +-------------+-------------+

        |                           |

   Frontend                    Backend API

   Next.js                     NestJS


                      |

                      |

                 PostgreSQL


                      |

                      |

              File Storage System

```

---

# 5. Containerization

The preferred deployment method:

Docker-based architecture.

---

Required containers:

```text
mahaam-frontend

mahaam-backend

mahaam-database

mahaam-storage

```

---

# 6. Environment Separation

The project must support:

## Development Environment

Purpose:

Local development.

---

## Testing Environment

Purpose:

Quality validation.

---

## Production Environment

Purpose:

Real business usage.

---

# 7. Environment Configuration

Sensitive configuration must not be stored in source code.

Use environment variables.

Example:

```env
DATABASE_URL=

JWT_SECRET=

APP_URL=

FILE_STORAGE_PATH=

NODE_ENV=

```

---

# 8. Backend Deployment Requirements

Backend must provide:

## Health Check Endpoint

Example:

```http
GET /health
```

Response:

```json
{
 "status":"ok"
}
```

---

## Logging

Backend should log:

- Errors
- Important operations
- Security events

---

# 9. Frontend Deployment Requirements

Frontend must support:

- Production build
- Environment configuration
- API URL configuration

---

Example:

```env
NEXT_PUBLIC_API_URL=
```

---

# 10. Database Deployment

Database:

PostgreSQL

---

Requirements:

- Migration support
- Backup capability
- User access control
- Data integrity

---

Database changes must always use migrations.

Direct production schema modification is prohibited.

---

# 11. File Storage Architecture

Uploaded documents must not be stored randomly inside application folders.

Required structure:


```text
storage/

├── documents/

├── attachments/

├── exports/

└── backups/

```

---

Each file requires metadata:

- Filename
- Owner
- Entity relation
- Upload date
- Permission level

---

# 12. Backup Strategy

The system must support backup of:

## Database

Includes:

- Customers
- Cases
- Opportunities
- Tasks
- System configuration

---

## Documents

Includes:

- Uploaded files
- Attachments

---

## Configuration

Includes:

- Environment settings
- Deployment configuration

---

# 13. Backup Frequency Recommendation

Production:

Daily database backup.

Regular document backup.

---

# 14. Recovery Requirements

The system should support:

- Database restoration
- File restoration
- Configuration restoration

---

# 15. Security Requirements

Deployment must ensure:

- HTTPS support
- Secure credentials
- Restricted database access
- Protected file access

---

# 16. Network Architecture

Initial deployment:

Internal LAN access.

Future support:

- VPN access
- Secure external access
- Cloud deployment

---

# 17. Domain and URL Configuration

The system should not hardcode domain names.

Configuration must support:

Example:

Development:

```text
localhost

```

Production:

```text
crm.mahaam.ir

```

---

# 18. Installation Process

The project must include:

## Installation Guide

Containing:

1. Required software

2. Environment configuration

3. Database setup

4. Migration execution

5. Initial admin creation

6. Application startup

---

# 19. Database Migration Process

Required commands:

Example:

```bash
migration create

migration run

migration rollback

```

---

# 20. Production Monitoring

Future-ready architecture should allow:

- Application monitoring
- Error tracking
- Performance monitoring

---

# 21. Update Strategy

Application updates must support:

- Version control
- Database migrations
- Rollback possibility

---

# 22. Disaster Recovery Principle

Critical business data must never depend on a single server state.

---

# 23. Future Deployment Expansion

Architecture should allow migration to:

- VPS
- Private cloud
- Public cloud

without major redesign.

---

# 24. Final Deployment Principle

Mahaam OS must be deployable as a serious business system with controlled data ownership and operational reliability.

The first version must not be treated as a temporary prototype.

---

END OF DOCUMENT