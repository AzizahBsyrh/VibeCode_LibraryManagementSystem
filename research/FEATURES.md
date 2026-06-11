# Feature Research

**Domain:** University library management system
**Researched:** 2026-06-11
**Confidence:** HIGH

## Feature Landscape

### Table Stakes (Users Expect These)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Role-based login and registration | Students and librarians need different permissions. | MEDIUM | Backend must enforce roles, not just hide UI. |
| Searchable catalog | Students need to find books by title, author, category, or keyword. | MEDIUM | Add indexes and predictable filters early. |
| Book CRUD for librarians | Librarians need to replace spreadsheet catalog management. | LOW | Include validation for ISBN, title, author, category, and copy count/status. |
| Availability tracking | Students need to know whether a book can be borrowed. | MEDIUM | Track copies or loan state consistently. |
| Borrow request workflow | Librarians approve borrowing instead of automatic checkout. | MEDIUM | Statuses: pending, approved, rejected, cancelled. |
| Loan records and due dates | Circulation requires traceable active and past borrow records. | MEDIUM | Due date should be generated on approval. |
| Return tracking | Librarians need to close loans and make copies available again. | MEDIUM | Return operation must be transactional. |
| Overdue tracking | Librarians need to identify late returns. | LOW | Computed from due date and returned_at. |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Email overdue alerts | Reduces manual follow-up. | MEDIUM | Defer until core due-date tracking is reliable. |
| Librarian statistics dashboard | Helps show borrowing trends. | MEDIUM | Requires trustworthy loan history first. |
| Saved searches or favorites | Improves student discovery. | LOW | Nice later; not core to circulation. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Payment/fine processing | Libraries often have fines. | Payment rules, compliance, and edge cases are too large for v1. | Track overdue status only. |
| E-book reader | Sounds library-adjacent. | Introduces digital rights, file hosting, and reading UX. | Physical catalog and borrowing only. |
| Mobile app | Students may use phones. | Separate app costs too much for 4 weeks. | Responsive web UI. |

## Feature Dependencies

```text
Authentication and roles
  -> Librarian book management
  -> Student borrow requests

Book catalog
  -> Availability tracking
  -> Borrow requests
  -> Loan records and due dates
  -> Return tracking
  -> Overdue tracking

Loan history
  -> Statistics dashboard
  -> Email overdue alerts
```

### Dependency Notes

- **Borrow requests require catalog and roles:** A request must know the student, target book/copy, and librarian authority.
- **Due dates require approved loans:** Do not create due dates for pending requests.
- **Overdue tracking requires returns:** Overdue is meaningful only when active loans and returned loans are distinct.
- **Statistics require reliable history:** Dashboards should wait until loan state transitions are stable.

## MVP Definition

### Launch With (v1)

- [ ] Login and registration with student/librarian roles - essential for permissions.
- [ ] Book catalog search and filtering - core student discovery problem.
- [ ] Librarian book CRUD - replaces spreadsheet catalog maintenance.
- [ ] Availability tracking - prevents misleading borrow requests.
- [ ] Borrow request approval workflow - central circulation operation.
- [ ] Loan, return, and due-date tracking - central librarian recordkeeping.
- [ ] Overdue list for librarians - required operational follow-up.
- [ ] Dockerized deployment - explicit project constraint.

### Add After Validation (v1.x)

- [ ] Email overdue alerts - add once due dates and overdue state are verified.
- [ ] Borrowing statistics dashboard - add once loan history is trustworthy.

### Future Consideration (v2+)

- [ ] Reservation queue for unavailable books - useful but adds fairness and cancellation rules.
- [ ] Import existing spreadsheet data - valuable if time remains, but schema should come first.
- [ ] Barcode scanning - operationally useful but hardware/process dependent.

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Auth and roles | HIGH | MEDIUM | P1 |
| Catalog search/filter | HIGH | MEDIUM | P1 |
| Librarian book CRUD | HIGH | LOW | P1 |
| Availability tracking | HIGH | MEDIUM | P1 |
| Borrow approval workflow | HIGH | MEDIUM | P1 |
| Return and due dates | HIGH | MEDIUM | P1 |
| Overdue list | MEDIUM | LOW | P1 |
| Email alerts | MEDIUM | MEDIUM | P2 |
| Stats dashboard | MEDIUM | MEDIUM | P2 |

## Sources

- Project context from `.planning/PROJECT.md`.
- https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/ - role-protected API implications.
- https://www.postgresql.org/docs/current/ - relational constraints and indexes suitable for circulation records.

---
*Feature research for: University library management system*
*Researched: 2026-06-11*
