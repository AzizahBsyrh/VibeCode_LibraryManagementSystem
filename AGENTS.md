<!-- GSD:project-start source:PROJECT.md -->

## Project

**University Library Management System**

A digital library management system for a university library. Students use it to search the catalog, request and borrow books, return books, and view due dates; librarians use it to manage the catalog, approve borrowing requests, and track overdue books.

The system replaces spreadsheet-based library operations with a structured web application built with FastAPI, React, PostgreSQL, and Docker.

**Core Value:** Students can reliably find available books and complete the borrowing workflow while librarians can keep borrowing records accurate.

### Constraints

- **Tech stack**: FastAPI backend, React frontend, PostgreSQL database - chosen by the project requirements.
- **Deployment**: Docker deployment is required - the project should run consistently across student team environments.
- **Team**: 4-person student team - phases should be sized for parallel student work without excessive coordination overhead.
- **Timeline**: 4 weeks - v1 must stay focused on core catalog and circulation workflows.
- **Platform**: Web application only - mobile apps and e-book reading are out of scope.

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Python | 3.12+ | Backend runtime | Current, stable Python baseline with strong FastAPI and SQLAlchemy support. |
| FastAPI | Current stable | REST API backend | Fits typed request/response schemas, auth dependencies, OpenAPI docs, and fast iteration. |
| React | 19.x | Frontend UI | Required by project; strong fit for catalog search, forms, role-specific screens, and admin workflows. |
| Vite | Current stable | React build tooling | Standard modern React dev/build tool with fast feedback for student teams. |
| PostgreSQL | 17/18-compatible | Relational database | Strong fit for transactional circulation data, constraints, indexes, and reporting. |
| Docker Compose | Current stable | Local and deployment orchestration | Required by project; keeps backend, frontend, and database reproducible across team machines. |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| SQLAlchemy | 2.x | ORM and database unit of work | Use for relational models, transactions, migrations, and query composition. |
| Alembic | Current stable | Database migrations | Use from the first schema change to avoid manual database drift. |
| Pydantic | 2.x | Request/response validation | FastAPI uses Pydantic models for typed input/output boundaries. |
| python-jose or PyJWT | Current stable | JWT handling | Use if token-based auth is implemented in the FastAPI backend. |
| passlib[argon2] or pwdlib | Current stable | Password hashing | Use for secure password storage; never store plaintext passwords. |
| React Router | Current stable | Frontend routing | Use for role-specific screens and protected routes. |
| TanStack Query | Current stable | Frontend server-state cache | Use for catalog search, borrow requests, and invalidating availability after changes. |
| React Hook Form + Zod | Current stable | Form handling and validation | Use for login, book forms, borrow forms, and filters. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| pytest | Backend tests | Cover auth, book CRUD, borrow approval, returns, and overdue calculations. |
| Ruff | Python lint/format | Fast, simple Python formatting/linting for student teams. |
| ESLint + TypeScript | Frontend correctness | Use TypeScript even if minimal; catalog and role logic benefit from typed APIs. |
| Docker Compose profiles or env files | Environment management | Keep dev defaults simple and avoid hard-coding secrets. |

## Installation

# Backend

# Frontend

# Deployment

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| FastAPI | Django | Use Django if the team wants a batteries-included admin panel and ORM conventions over API-first flexibility. |
| SQLAlchemy | SQLModel | SQLModel can be simpler for small projects, but SQLAlchemy is more established and explicit for transactions. |
| PostgreSQL | SQLite | SQLite is fine for demos, but not for concurrent circulation workflows and realistic deployment. |
| TanStack Query | Plain fetch in components | Plain fetch is acceptable for a tiny demo, but cache invalidation matters for availability and request status. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Spreadsheet import as the system of record | Keeps the old source-of-truth problem. | PostgreSQL tables with migrations. |
| Storing availability as only a mutable book count | Easy to desync when requests, approvals, and returns overlap. | Derive availability from book copy status and active loans, or update inside transactions. |
| Passwords in plaintext or reversible encryption | High security risk. | Strong one-way password hashing. |
| One shared admin role for all users | Breaks student/librarian boundaries. | Explicit role field and protected backend dependencies. |

## Stack Patterns by Variant

- Use a modular FastAPI monolith with clear routers: auth, books, borrow_requests, loans.
- Because it keeps deployment simple while preserving separation.
- Consider adding a minimal librarian-only UI rather than adopting Django mid-project.
- Because changing frameworks would cost more than building the required screens.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| FastAPI current | Pydantic 2.x | Current FastAPI docs use modern Pydantic patterns. |
| SQLAlchemy 2.x | Alembic current | Use SQLAlchemy 2 style sessions and migrations. |
| React 19.x | Vite current | Vite is the common React app scaffold. |
| PostgreSQL 17/18 | psycopg 3.x | Use the modern psycopg package for Python PostgreSQL connectivity. |

## Sources

- https://fastapi.tiangolo.com/tutorial/sql-databases/ - FastAPI SQL database pattern.
- https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/ - FastAPI OAuth2/JWT security pattern.
- https://react.dev/learn/start-a-new-react-project - React project setup guidance.
- https://vite.dev/guide/ - Vite project setup.
- https://www.postgresql.org/docs/current/ - PostgreSQL current documentation.
- https://docs.docker.com/compose/ - Docker Compose documentation.
- https://docs.sqlalchemy.org/en/20/ - SQLAlchemy 2 documentation.

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:

- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
