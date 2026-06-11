# Pitfalls Research

**Domain:** University library management system
**Researched:** 2026-06-11
**Confidence:** HIGH

## Critical Pitfalls

### Pitfall 1: Inaccurate Availability

**What goes wrong:**
Students see books as available when pending approvals, active loans, or returns have not been reflected correctly.

**Why it happens:**
Teams store availability as an independent field and forget to update it across every workflow.

**How to avoid:**
Define one source of truth for availability. Prefer book copy statuses or a carefully transaction-managed availability count.

**Warning signs:**
Availability is changed in many route handlers, or approval/return logic lives outside a shared circulation service.

**Phase to address:**
Catalog and circulation foundation.

---

### Pitfall 2: Authorization Only in the Frontend

**What goes wrong:**
Students can call librarian APIs by bypassing hidden UI controls.

**Why it happens:**
Teams protect React routes but forget backend role checks.

**How to avoid:**
Add FastAPI dependencies for current user and required role; test protected endpoints directly.

**Warning signs:**
Endpoint handlers accept user_id from the request body, or role checks appear only in React components.

**Phase to address:**
Authentication and roles.

---

### Pitfall 3: Borrow Approval Race Conditions

**What goes wrong:**
Two requests are approved for the same last available copy.

**Why it happens:**
Availability is checked before approval but not locked or rechecked inside the approval transaction.

**How to avoid:**
Approval must re-check availability in the same transaction that creates the loan and updates availability/copy state.

**Warning signs:**
Approval code does "if available" and then writes multiple records without transaction boundaries.

**Phase to address:**
Borrow approval workflow.

---

### Pitfall 4: Due Dates Without Clear State

**What goes wrong:**
Pending requests, rejected requests, active loans, and returned loans blur together, making overdue logic unreliable.

**Why it happens:**
Teams use a single borrowed_books table without explicit statuses and timestamps.

**How to avoid:**
Separate borrow request status from loan lifecycle; use approved_at, due_at, returned_at.

**Warning signs:**
Overdue query checks only a generic status string or lacks returned_at.

**Phase to address:**
Loan and return tracking.

---

### Pitfall 5: Docker Added at the End

**What goes wrong:**
The app works locally for one team member but fails during final deployment.

**Why it happens:**
Docker is treated as packaging instead of part of the development environment.

**How to avoid:**
Create Docker Compose early with backend, frontend, and PostgreSQL services.

**Warning signs:**
Hard-coded localhost database URLs, missing env files, and no database migration command in setup docs.

**Phase to address:**
Foundation.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| No migrations | Faster first schema | Team databases drift quickly. | Never after first model is added. |
| Single "admin" boolean | Quick role check | Harder to extend and audit. | Acceptable only if named clearly as role enum soon after. |
| Manual date strings | Fast forms | Broken comparisons and time-zone bugs. | Never; use date/datetime types. |
| Search by client-side filtering only | Easy demo | Does not scale and hides backend filtering needs. | Only for mock data, not v1. |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| FastAPI + PostgreSQL | Opening global sessions or leaking sessions. | Use one session per request and close reliably. |
| React + auth | Storing role as trusted client state. | Decode/display role client-side, but enforce on backend. |
| Docker Compose | Backend starts before database is ready. | Add retries or health checks and migration instructions. |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Unindexed catalog search | Slow title/author/category searches. | Add indexes and pagination. | Hundreds or thousands of books. |
| Loading all books for filtering | Slow browser and network usage. | Server-side filters and query params. | Medium catalogs. |
| N+1 queries for loans/books/users | Slow librarian lists. | Use joins or eager loading where needed. | Active circulation views. |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Plaintext passwords | Account compromise. | Strong password hashing. |
| Missing role checks | Unauthorized book edits or approvals. | Backend role dependencies and tests. |
| Trusting request user_id | Students act as other users. | Use authenticated current user from token/session. |
| Overly broad CORS | Cross-site abuse in deployment. | Restrict origins by environment. |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Search with no empty/error states | Students think the system is broken. | Show no-results, loading, and error states. |
| Hidden request status | Students do not know whether a borrow request was approved. | Provide "My Requests" and "My Loans." |
| Librarian approval list lacks context | Librarians cannot make quick decisions. | Show student, book, availability, request date, and actions together. |

## "Looks Done But Isn't" Checklist

- [ ] **Authentication:** Backend role checks are tested, not just UI route guards.
- [ ] **Catalog:** Search and filters run server-side and handle empty states.
- [ ] **Availability:** Approval and return update availability transactionally.
- [ ] **Borrowing:** Pending, approved, rejected, active loan, returned, and overdue states are distinct.
- [ ] **Docker:** Fresh clone can run backend, frontend, and database with documented commands.

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Docker added late | Foundation | `docker compose up --build` starts all services. |
| UI-only authorization | Auth and roles | Student token cannot call librarian endpoints. |
| Inaccurate availability | Catalog/circulation foundation | Availability changes after approval and return. |
| Approval race conditions | Borrow workflow | Approval re-checks availability transactionally. |
| Due dates without clear state | Loan/return tracking | Overdue list excludes returned loans. |

## Sources

- https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/ - backend auth and current-user patterns.
- https://fastapi.tiangolo.com/tutorial/sql-databases/ - database session patterns.
- https://docs.sqlalchemy.org/en/20/ - transaction/session guidance.
- https://docs.docker.com/compose/ - Docker Compose service orchestration.

---
*Pitfalls research for: University library management system*
*Researched: 2026-06-11*
