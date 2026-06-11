# University Library Management System

## What This Is

A digital library management system for a university library. Students use it to search the catalog, request and borrow books, return books, and view due dates; librarians use it to manage the catalog, approve borrowing requests, and track overdue books.

The system replaces spreadsheet-based library operations with a structured web application built with FastAPI, React, PostgreSQL, and Docker.

## Core Value

Students can reliably find available books and complete the borrowing workflow while librarians can keep borrowing records accurate.

## Requirements

### Validated

(None yet - ship to validate)

### Active

- [ ] Students and librarians can register and log in with role-specific access.
- [ ] Students can search and filter the book catalog.
- [ ] Librarians can add, edit, and remove book records.
- [ ] The system tracks book availability accurately.
- [ ] Students can submit borrow requests for available books.
- [ ] Librarians can approve or reject borrow requests.
- [ ] The system records borrowed books, due dates, and returns.
- [ ] Librarians can identify overdue borrowed books.
- [ ] The application can be deployed with Docker using FastAPI, React, and PostgreSQL.

### Out of Scope

- Payment processing - not needed for the first university library workflow.
- E-book reading - the system manages physical book discovery and borrowing, not digital reading.
- Mobile application - web application is the required v1 surface.
- Email overdue alerts - useful later, but deferred beyond the first usable version.
- Librarian borrowing statistics dashboard - useful later, but not part of the core circulation v1.

## Context

Students at the university currently cannot easily find or borrow books. Librarians manage books and borrowing records with spreadsheets, which makes availability tracking, approvals, due dates, and overdue monitoring harder to maintain accurately.

The first usable version should focus on core circulation:

- User login and registration with student and librarian roles
- Book catalog with search and filtering
- Book availability tracking
- Borrow request and approval workflow
- Return tracking and due date management

Future additions include overdue email alerts and a librarian dashboard with borrowing statistics.

## Constraints

- **Tech stack**: FastAPI backend, React frontend, PostgreSQL database - chosen by the project requirements.
- **Deployment**: Docker deployment is required - the project should run consistently across student team environments.
- **Team**: 4-person student team - phases should be sized for parallel student work without excessive coordination overhead.
- **Timeline**: 4 weeks - v1 must stay focused on core catalog and circulation workflows.
- **Platform**: Web application only - mobile apps and e-book reading are out of scope.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Build for a university library | Primary users are students and librarians at the university. | - Pending |
| Focus v1 on core circulation | Finding, borrowing, approving, returning, and tracking due dates are the central workflow problems. | - Pending |
| Use FastAPI, React, PostgreSQL, and Docker | These technologies are explicitly required for the project. | - Pending |
| Defer email alerts and statistics dashboard | They are useful enhancements but not required for the first usable circulation system. | - Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `$gsd-transition`):
1. Requirements invalidated? -> Move to Out of Scope with reason
2. Requirements validated? -> Move to Validated with phase reference
3. New requirements emerged? -> Add to Active
4. Decisions to log? -> Add to Key Decisions
5. "What This Is" still accurate? -> Update if drifted

**After each milestone** (via `$gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check - still the right priority?
3. Audit Out of Scope - reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-11 after initialization*
