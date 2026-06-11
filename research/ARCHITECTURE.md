# Architecture Research

**Domain:** University library management system
**Researched:** 2026-06-11
**Confidence:** HIGH

## Standard Architecture

### System Overview

```text
React Web App
  - Student pages: catalog, borrow requests, my loans
  - Librarian pages: book management, request approvals, overdue list
        |
        v
FastAPI Backend
  - Auth/router dependencies
  - Books service
  - Borrow requests service
  - Loans/returns service
        |
        v
PostgreSQL
  - users
  - books
  - book_copies or inventory counts
  - borrow_requests
  - loans
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Auth module | Registration, login, password hashing, current user, role checks | FastAPI router, JWT tokens, dependency functions. |
| Catalog module | Book CRUD, search, filters, availability read model | SQLAlchemy models and service functions. |
| Borrow request module | Student requests and librarian approval/rejection | Status enum plus transaction checks. |
| Loan module | Approved borrow records, due dates, returns, overdue query | Loan table with borrowed_at, due_at, returned_at. |
| React student UI | Discovery and self-service borrowing views | React Router pages with TanStack Query. |
| React librarian UI | Catalog maintenance and circulation operations | Protected routes and role-aware API calls. |

## Recommended Project Structure

```text
backend/
  app/
    main.py
    core/
      config.py
      security.py
    db/
      session.py
      base.py
    models/
      user.py
      book.py
      borrow_request.py
      loan.py
    schemas/
      user.py
      book.py
      borrow_request.py
      loan.py
    routers/
      auth.py
      books.py
      borrow_requests.py
      loans.py
    services/
      availability.py
      circulation.py
  alembic/
  tests/
frontend/
  src/
    api/
    routes/
    pages/
      student/
      librarian/
    components/
    auth/
docker-compose.yml
```

### Structure Rationale

- **routers/**: HTTP boundary only; keep business rules out of route handlers.
- **services/**: Own circulation invariants such as "only available books can be approved" and "returns close active loans."
- **models/** and **schemas/**: Keep database shape separate from API contracts.
- **frontend/pages/student** and **frontend/pages/librarian**: Keeps role workflows clear for a 4-person team.

## Architectural Patterns

### Pattern 1: Modular Monolith

**What:** One FastAPI backend with separated modules.
**When to use:** This project is small, has one database, and a 4-week timeline.
**Trade-offs:** Simpler deployment and testing; requires discipline to keep services separated.

### Pattern 2: Backend-Enforced RBAC

**What:** Every protected endpoint checks the authenticated user and required role.
**When to use:** All student/librarian boundaries.
**Trade-offs:** Slightly more backend boilerplate, but prevents UI bypass.

### Pattern 3: Transactional Circulation Service

**What:** Approval, loan creation, availability update, and return operations happen in database transactions.
**When to use:** Any workflow changing book availability or loan status.
**Trade-offs:** Requires careful service design, but prevents inconsistent availability.

## Data Flow

### Borrow Request Flow

```text
Student searches catalog
  -> selects available book
  -> submits borrow request
  -> backend validates role and availability
  -> request stored as pending
  -> librarian approves
  -> backend creates loan with due date and updates availability
  -> student sees active loan and due date
```

### Return Flow

```text
Librarian opens active loans
  -> marks loan returned
  -> backend sets returned_at
  -> availability updates
  -> book becomes borrowable again
```

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-1k users | Modular monolith, indexed PostgreSQL queries, Docker Compose deployment. |
| 1k-100k users | Add pagination, search indexes, caching for catalog reads, background email jobs. |
| 100k+ users | Consider dedicated search service and background workers; not needed for this project. |

### Scaling Priorities

1. **First bottleneck:** Catalog search without indexes. Fix with indexed columns and pagination.
2. **Second bottleneck:** Availability race conditions. Fix with transactions and row-level checks.

## Anti-Patterns

### Anti-Pattern 1: UI-Only Authorization

**What people do:** Hide librarian buttons in React but leave backend endpoints unprotected.
**Why it's wrong:** Students can call APIs directly.
**Do this instead:** Enforce role checks in FastAPI dependencies.

### Anti-Pattern 2: State Stored in Too Many Places

**What people do:** Store availability count, request status, and loan status without clear ownership.
**Why it's wrong:** Data drifts and users see wrong availability.
**Do this instead:** Define one authoritative model for availability and update it transactionally.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Email provider | Background task or worker | Defer to v1.x after overdue logic is stable. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| React -> FastAPI | JSON REST API | Use typed API helpers and consistent error shapes. |
| FastAPI -> PostgreSQL | SQLAlchemy sessions | One session per request; explicit transactions for circulation. |
| Auth -> domain routers | FastAPI dependencies | Current user and role dependencies gate protected endpoints. |

## Sources

- https://fastapi.tiangolo.com/tutorial/sql-databases/ - SQL database app structure.
- https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/ - protected endpoint pattern.
- https://docs.sqlalchemy.org/en/20/ - ORM/session architecture.
- https://docs.docker.com/compose/ - multi-service local deployment.

---
*Architecture research for: University library management system*
*Researched: 2026-06-11*
