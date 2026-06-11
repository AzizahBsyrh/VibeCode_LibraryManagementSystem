# Requirements: University Library Management System

**Defined:** 2026-06-11
**Core Value:** Students can reliably find available books and complete the borrowing workflow while librarians can keep borrowing records accurate.

## v1 Requirements

Requirements for the first usable release. Each maps to roadmap phases.

### Authentication

- [ ] **AUTH-01**: Student can register with an account.
- [ ] **AUTH-02**: Student and librarian can log in with role-based access.
- [ ] **AUTH-03**: System enforces student and librarian permissions in the backend.

### Catalog

- [ ] **CAT-01**: Librarian can add book records.
- [ ] **CAT-02**: Librarian can edit book records.
- [ ] **CAT-03**: Librarian can remove book records.
- [ ] **CAT-04**: Student can search books by title, author, category, or keyword.
- [ ] **CAT-05**: Student can filter catalog results.
- [ ] **CAT-06**: Student can see whether a book is available.

### Borrowing

- [ ] **BOR-01**: Student can submit a borrow request for an available book.
- [ ] **BOR-02**: Student can view borrow request status.
- [ ] **BOR-03**: Librarian can approve a borrow request.
- [ ] **BOR-04**: Librarian can reject a borrow request.
- [ ] **BOR-05**: Approved borrow requests create active loan records.
- [ ] **BOR-06**: Approved borrow requests assign a due date.

### Returns

- [ ] **RET-01**: Librarian can mark a borrowed book as returned.
- [ ] **RET-02**: Student can view active borrowed books.
- [ ] **RET-03**: Student can view due dates for active borrowed books.
- [ ] **RET-04**: Librarian can view overdue borrowed books.

### Deployment

- [ ] **DEV-01**: Team can run backend, frontend, and PostgreSQL with Docker Compose.

## v2 Requirements

Deferred to a future release. Tracked now so they do not disappear.

### Notifications

- **NOTIF-01**: System sends overdue alerts by email.

### Analytics

- **ANALYTICS-01**: Librarian can view borrowing statistics dashboard.

### Expansion

- **EXP-01**: System supports a reservation queue for unavailable books.
- **EXP-02**: System can import spreadsheet data from the current library workflow.

## Out of Scope

Explicitly excluded from the first release.

| Feature | Reason |
|---------|--------|
| Payment processing | Not needed for the first usable university library workflow. |
| E-book reading | The system manages physical catalog and circulation, not digital content consumption. |
| Mobile application | Web application is the required v1 surface and fits the timeline. |

## Traceability

Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| CAT-01 | Phase 2 | Pending |
| CAT-02 | Phase 2 | Pending |
| CAT-03 | Phase 2 | Pending |
| CAT-04 | Phase 2 | Pending |
| CAT-05 | Phase 2 | Pending |
| CAT-06 | Phase 2 | Pending |
| BOR-01 | Phase 3 | Pending |
| BOR-02 | Phase 3 | Pending |
| BOR-03 | Phase 3 | Pending |
| BOR-04 | Phase 3 | Pending |
| BOR-05 | Phase 3 | Pending |
| BOR-06 | Phase 3 | Pending |
| RET-01 | Phase 4 | Pending |
| RET-02 | Phase 4 | Pending |
| RET-03 | Phase 4 | Pending |
| RET-04 | Phase 4 | Pending |
| DEV-01 | Phase 1 | Pending |

**Coverage:**
- v1 requirements: 19 total
- Mapped to phases: 19
- Unmapped: 0

---
*Requirements defined: 2026-06-11*
*Last updated: 2026-06-11 after initial definition*
