# Roadmap: University Library Management System

## Overview

Build a vertical MVP for a university library workflow in four coarse phases. The first phase establishes the deployable app and role-based access, the second phase makes the catalog usable and trustworthy, the third phase adds the core borrow-approval workflow, and the fourth phase closes the loop with returns, overdue tracking, and polish.

## Phases

- [ ] **Phase 1: Foundation, Auth, and Deployment** - Set up the stack, role-based login, and Dockerized runtime.
- [ ] **Phase 2: Catalog and Availability** - Make book management and discovery work reliably.
- [ ] **Phase 3: Borrow Requests and Approval** - Implement the borrowing approval flow and active loans.
- [ ] **Phase 4: Returns, Overdue Tracking, and Polish** - Finish returns, overdue visibility, and end-to-end stabilization.

## Phase Details

### Phase 1: Foundation, Auth, and Deployment
**Goal**: Deliver a runnable FastAPI, React, PostgreSQL, and Docker Compose base with student/librarian registration, login, and backend role enforcement.
**Mode**: mvp
**Depends on**: Nothing (first phase)
**Requirements**: [AUTH-01, AUTH-02, AUTH-03, DEV-01]
**Success Criteria** (what must be TRUE):
  1. Student can register and log in, and a librarian can log in with role-specific access.
  2. Backend routes reject unauthorized access instead of relying on the frontend alone.
  3. The team can start the backend, frontend, and PostgreSQL services with Docker Compose.
**Plans**: 3 plans

Plans:
- [ ] 01-01: Create project scaffolding, database models, and migration setup.
- [ ] 01-02: Implement registration, login, token/session handling, and role checks.
- [ ] 01-03: Wire the React app to auth flows and make the stack runnable in Docker Compose.

### Phase 2: Catalog and Availability
**Goal**: Make book management and catalog discovery work with trustworthy availability information.
**Mode**: mvp
**Depends on**: Phase 1
**Requirements**: [CAT-01, CAT-02, CAT-03, CAT-04, CAT-05, CAT-06]
**Success Criteria** (what must be TRUE):
  1. Librarian can add, edit, and remove book records.
  2. Student can search and filter the catalog by key book attributes.
  3. Student can see whether a book is available before submitting a borrow request.
**Plans**: 3 plans

Plans:
- [ ] 02-01: Build book data models, API routes, and librarian CRUD screens.
- [ ] 02-02: Implement catalog search, filtering, and availability read views for students.
- [ ] 02-03: Stabilize availability logic and validate catalog behavior with tests.

### Phase 3: Borrow Requests and Approval
**Goal**: Add the central circulation flow from student request to librarian approval and active loan creation.
**Mode**: mvp
**Depends on**: Phase 2
**Requirements**: [BOR-01, BOR-02, BOR-03, BOR-04, BOR-05, BOR-06]
**Success Criteria** (what must be TRUE):
  1. Student can submit a borrow request and see its status.
  2. Librarian can approve or reject a request from an operational queue.
  3. Approving a request creates an active loan and assigns a due date without breaking availability.
**Plans**: 3 plans

Plans:
- [ ] 03-01: Build borrow request data model, API, and student submission UI.
- [ ] 03-02: Implement librarian approval/rejection flow with transactional loan creation.
- [ ] 03-03: Add request-status views and circulation tests for the approval path.

### Phase 4: Returns, Overdue Tracking, and Polish
**Goal**: Close the circulation loop with returns, overdue visibility, and end-to-end stabilization.
**Mode**: mvp
**Depends on**: Phase 3
**Requirements**: [RET-01, RET-02, RET-03, RET-04]
**Success Criteria** (what must be TRUE):
  1. Librarian can mark a borrowed book as returned and availability updates correctly.
  2. Student can view active loans and due dates from their account.
  3. Librarian can view overdue borrowed books without manual database checks.
**Plans**: 2 plans

Plans:
- [ ] 04-01: Implement return workflow, student loan views, and overdue queries.
- [ ] 04-02: Run end-to-end verification, fix integration gaps, and prepare the release state.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation, Auth, and Deployment | 0/3 | Not started | - |
| 2. Catalog and Availability | 0/3 | Not started | - |
| 3. Borrow Requests and Approval | 0/3 | Not started | - |
| 4. Returns, Overdue Tracking, and Polish | 0/2 | Not started | - |
