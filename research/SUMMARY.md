# Project Research Summary

**Project:** University Library Management System
**Domain:** University library management system
**Researched:** 2026-06-11
**Confidence:** HIGH

## Executive Summary

This is a web-based circulation and catalog management system for a university library. The best approach is a modular monolith: React for student and librarian workflows, FastAPI for a typed REST API, PostgreSQL for relational circulation records, and Docker Compose for reproducible team development and deployment.

The product should prioritize catalog discovery and circulation correctness over broad administrative features. The core risk is not building screens; it is keeping role permissions, availability, borrow approvals, loan state, due dates, and returns consistent under real workflows.

For a 4-person team and 4-week timeline, the roadmap should be coarse and vertical: first establish the deployable app and auth boundary, then catalog and availability, then borrowing/approval, then returns/overdue polish.

## Key Findings

### Recommended Stack

Use FastAPI, React, PostgreSQL, SQLAlchemy/Alembic, and Docker Compose. This matches the required stack while preserving clear module boundaries and testable circulation rules.

**Core technologies:**
- FastAPI: Backend API, validation, auth dependencies, OpenAPI docs.
- React + Vite: Frontend for student and librarian workflows.
- PostgreSQL: Transactional database for catalog, requests, loans, and due dates.
- SQLAlchemy + Alembic: ORM and migration management.
- Docker Compose: Reproducible backend/frontend/database environment.

### Expected Features

**Must have (table stakes):**
- Role-based registration/login for students and librarians.
- Searchable/filterable book catalog.
- Librarian book CRUD.
- Accurate availability tracking.
- Borrow request approval workflow.
- Loan records, due dates, returns, and overdue list.
- Dockerized deployment.

**Should have (competitive):**
- Email overdue alerts.
- Librarian statistics dashboard.

**Defer (v2+):**
- Payment/fine processing.
- E-book reading.
- Mobile application.
- Reservation queue unless time remains after core circulation works.

### Architecture Approach

Use one FastAPI backend with separate modules for auth, books, borrow requests, and loans. Keep HTTP route handlers thin and put circulation invariants in services. React should separate student and librarian pages, but backend role checks remain authoritative.

**Major components:**
1. Auth and RBAC - registration, login, current user, student/librarian access.
2. Catalog - book CRUD, search, filters, availability.
3. Borrow requests - student request submission and librarian approval/rejection.
4. Loans/returns - due dates, active loans, returned_at, overdue list.
5. Docker/PostgreSQL foundation - reproducible services and migrations.

### Critical Pitfalls

1. **Inaccurate availability** - avoid by defining one source of truth and updating it transactionally.
2. **Authorization only in frontend** - avoid by enforcing roles in FastAPI dependencies.
3. **Borrow approval race conditions** - avoid by re-checking availability inside the approval transaction.
4. **Due dates without clear state** - avoid by separating requests from loans and tracking returned_at.
5. **Docker added at the end** - avoid by creating Compose setup early.

## Implications for Roadmap

### Phase 1: Foundation, Auth, and Deployment
**Rationale:** Every workflow depends on users, roles, database access, and a runnable environment.
**Delivers:** Docker Compose, FastAPI app, React app, PostgreSQL, migrations, registration/login, role checks.
**Addresses:** Auth and deployment table stakes.
**Avoids:** UI-only authorization and late Docker problems.

### Phase 2: Catalog and Availability
**Rationale:** Borrowing cannot work until books and availability are represented correctly.
**Delivers:** Librarian book CRUD, student catalog search/filter, availability display.
**Uses:** PostgreSQL indexes, SQLAlchemy models, React query forms.
**Avoids:** Inaccurate availability and client-only filtering.

### Phase 3: Borrow Requests and Approval
**Rationale:** This is the central circulation workflow and depends on roles and catalog.
**Delivers:** Student borrow requests, librarian approval/rejection, loan creation with due dates.
**Implements:** Transactional circulation service.
**Avoids:** Approval race conditions.

### Phase 4: Returns, Overdue Tracking, and Polish
**Rationale:** The workflow is incomplete until books can return and librarians can identify overdue loans.
**Delivers:** Return tracking, overdue list, student due dates, workflow tests, final deployment polish.
**Avoids:** Due-date and loan-state ambiguity.

### Phase Ordering Rationale

- Auth and Docker come first because all later work depends on roles, services, and database connectivity.
- Catalog comes before borrowing because requests need book identity and availability.
- Approval comes before returns because loans are created from approved requests.
- Overdue tracking comes last because it depends on due dates and return state.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1:** FastAPI auth implementation details and Docker Compose service wiring.
- **Phase 3:** Transactional approval and availability model.

Phases with standard patterns:
- **Phase 2:** CRUD, search, and filtering are standard FastAPI/PostgreSQL/React patterns.
- **Phase 4:** Overdue queries and returned_at state are straightforward once loan state is clear.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Stack is user-specified and aligns with official docs. |
| Features | HIGH | Requirements match common circulation workflows and user-provided scope. |
| Architecture | HIGH | Modular monolith is appropriate for team size and timeline. |
| Pitfalls | HIGH | Pitfalls follow directly from auth, transaction, and circulation state risks. |

**Overall confidence:** HIGH

### Gaps to Address

- **Availability model:** Decide during Phase 2 whether to track individual book copies or a count-based inventory. Individual copies are more accurate; counts are faster for v1.
- **Loan duration policy:** Define default due date interval during requirements or Phase 3 planning.
- **Registration policy:** Decide whether librarian accounts can self-register or must be seeded/created by an existing librarian.

## Sources

### Primary (HIGH confidence)
- https://fastapi.tiangolo.com/tutorial/sql-databases/ - FastAPI database pattern.
- https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/ - FastAPI authentication and protected endpoint pattern.
- https://react.dev/learn/start-a-new-react-project - React project guidance.
- https://vite.dev/guide/ - Vite setup guidance.
- https://www.postgresql.org/docs/current/ - PostgreSQL current documentation.
- https://docs.docker.com/compose/ - Docker Compose documentation.
- https://docs.sqlalchemy.org/en/20/ - SQLAlchemy 2 documentation.

---
*Research completed: 2026-06-11*
*Ready for roadmap: yes*
