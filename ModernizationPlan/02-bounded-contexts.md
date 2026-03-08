# 02 — Bounded Contexts and Context Map

> Carrel Library Management System — Microservice Decomposition

---

## 1. Bounded Context Definitions

### 1.1 Catalog Management Context

| Property | Value |
|----------|-------|
| **Service Name** | Catalog Service |
| **Domain Responsibility** | Book and author catalog lifecycle management |
| **Aggregates Owned** | Book Aggregate (root), Author Aggregate (reference) |
| **Commands Handled** | AddBook, EditBook, DeleteBook, PrintBookQr, GetBookById, GetBooksByISBN, GetBookStatistics, GetAvailableByISBN, GetLatestBook, AddAuthor, GetAuthors |
| **Domain Events Published** | BookAdded, BookEdited, BookDeleted, BookQrPrinted, AuthorAdded |
| **Domain Events Subscribed** | BookBorrowed, BookReturned (from Circulation — to update availability view cache) |
| **Policies Enforced** | P1 (ISBN 10 digits), P3 (batch creation), P4 (edit by ISBN) |
| **Database Tables** | Book (catalog fields), Author |
| **Rationale** | Book and Author have strong data affinity — Author is referenced by name in Book.AUTHOR. Both are managed together in BookForm + AuthorService. BookService catalog methods (8 of 12) operate on catalog data. |
| **Team Ownership** | Catalog Team |

### 1.2 Circulation Management Context

| Property | Value |
|----------|-------|
| **Service Name** | Circulation Service |
| **Domain Responsibility** | Book borrowing, returning, and availability tracking |
| **Aggregates Owned** | Circulation Record (new aggregate — borrowing state extracted from Book) |
| **Commands Handled** | BorrowBook, ReturnBook, GetBorrowedBooks, GetBooksIssued, CheckBookAvailability |
| **Domain Events Published** | BookBorrowed, BookReturned |
| **Domain Events Subscribed** | BookDeleted (from Catalog — cleanup active borrows), MemberDeleted (from Member — return active borrows) |
| **Policies Enforced** | P1 (availability on borrow), P2 (availability on return), P8 (borrow/return toggle), P9 (MAXBOOKS — NEW enforcement) |
| **Database Tables** | Circulation (new table — borrow history), Book availability view |
| **Rationale** | Borrow/return is a distinct business process with its own rules (MAXBOOKS, availability tracking). Currently embedded in Book table fields (AVAILABLE, BORROWEDBY, BORROWEDON) but warrants separation for: (a) independent scaling, (b) borrow history (current system overwrites), (c) MAXBOOKS enforcement. |
| **Team Ownership** | Circulation Team |

### 1.3 Member Management Context

| Property | Value |
|----------|-------|
| **Service Name** | Member Service |
| **Domain Responsibility** | Library member and department lifecycle management |
| **Aggregates Owned** | Member Aggregate (root), Department Aggregate (reference) |
| **Commands Handled** | AddMember, EditMember, DeleteMember, GetMember, GetMemberById, GetMemberStatistics, GetLatestMember, AddDepartment, GetDepartments |
| **Domain Events Published** | MemberAdded, MemberEdited, MemberDeleted, MemberSemesterIncremented, MemberGraduated, DepartmentAdded |
| **Domain Events Subscribed** | SemesterChanged (from Academic Operations — execute member deletion/increment) |
| **Policies Enforced** | SEM range 1-6, department must exist, phone 10-digit, defaults MAXBOOKS=2, DUES=0 |
| **Database Tables** | Member, Dept |
| **Rationale** | Member and Department have strong data affinity — DEPT is referenced by code in Member.DEPT. Both are managed together in MemberForm + DepartmentService. MemberService methods (7) plus DepartmentService methods (2) form a cohesive set. |
| **Team Ownership** | Member Team |

### 1.4 Identity & Access Management Context

| Property | Value |
|----------|-------|
| **Service Name** | Identity & Access Service |
| **Domain Responsibility** | Admin management, authentication, authorization, session management, audit logging |
| **Aggregates Owned** | Admin Aggregate (root), Session (new entity), AuditLog (new entity) |
| **Commands Handled** | AddAdmin, EditAdmin, GetAdmin, GetLatestAdmin, AuthenticateAdmin, VerifyAdminPin, StartSession, EndSession, ValidateSession |
| **Domain Events Published** | AdminAdded, AdminEdited, AdminAuthenticated, AdminAuthenticationFailed, SessionStarted, SessionEnded |
| **Domain Events Subscribed** | None (upstream authentication provider) |
| **Policies Enforced** | PIN hashing (bcrypt), rate limiting, account lockout, session timeout, QR token validation, RBAC |
| **Database Tables** | Admin, Session (new), AuditLog (new) |
| **Rationale** | Authentication and admin management are cohesive security concerns. AdminService auth methods (MatchPin, CheckUser) and admin CRUD (GetAdmin, AddAdmin, EditAdmin, GetLastUid) all operate on the Admin aggregate. ChangeSem is extracted to Academic Operations as it operates on Member data. |
| **Team Ownership** | Security / Platform Team |

### 1.5 Academic Operations Context

| Property | Value |
|----------|-------|
| **Service Name** | Academic Operations Service |
| **Domain Responsibility** | Semester lifecycle management and academic calendar operations |
| **Aggregates Owned** | SemesterOperation (new orchestration aggregate — audit trail) |
| **Commands Handled** | ChangeSemester, GetSemesterStatus, GetSemesterHistory |
| **Domain Events Published** | SemesterChanged, MemberGraduated, MemberSemesterIncremented |
| **Domain Events Subscribed** | SemesterChangeCompleted (from Member Service confirmation) |
| **Policies Enforced** | P5 (graduation delete), P6 (semester advancement), confirmation safety check |
| **Database Tables** | SemesterOperation (new audit table) |
| **Rationale** | Semester change is a destructive, cross-aggregate operation that currently lives in AdminService but operates on the Member table. It requires saga orchestration: (1) return all borrowed books for graduating members, (2) delete SEM=6 members, (3) increment remaining. Isolating this as a separate service enables proper saga coordination and audit trailing. |
| **Team Ownership** | Academic / Platform Team |

---

## 2. Aggregate Distribution Validation

| Bounded Context | Aggregates | Count | % of Total (5) |
|----------------|-----------|-------|-----------------|
| Catalog Management | Book, Author | 2 | 40% |
| Circulation Management | Circulation Record (new) | 1 | 20% |
| Member Management | Member, Department | 2 | 40% |
| Identity & Access Management | Admin (+Session, AuditLog) | 1 (+2 new) | 20% |
| Academic Operations | SemesterOperation (new) | 1 (new) | 20% |

**✅ Validation: No single bounded context contains more than 50% of all identified aggregates.** Catalog and Member each have 40% (2 of 5 original aggregates). The new aggregates (Circulation Record, SemesterOperation) are additions, not redistributions.

---

## 3. Context Map

### 3.1 Visual Context Map

```
┌─────────────────────┐
│   Identity & Access  │
│      Service         │
│  (Admin, Session,    │──────── Published Language (JWT) ────────────┐
│   AuditLog)          │                                               │
└─────────┬───────────┘                                               │
          │                                                            │
          │ JWT tokens consumed by all services                       │
          │                                                            │
┌─────────▼───────────┐     Shared Kernel      ┌─────────────────────┐│
│   Catalog Service    │◄═══════════════════════►│ Circulation Service ││
│  (Book, Author)      │    (Book entity         │ (Circulation Record)││
│                      │     shared concept)     │                    ││
└─────────┬───────────┘                          └──────┬─────────────┘│
          │                                             │              │
          │ BookDeleted event                          │ BookBorrowed  │
          │────────────────────────────────────────────►│ BookReturned │
          │                                             │              │
          │                                    ┌────────▼────────────┐ │
          │                                    │  Member Service     │ │
          │ Customer-Supplier                  │ (Member, Dept)      │◄┘
          │ (Author owned by Catalog,          │                     │
          │  consumed by Book forms)           └────────┬────────────┘
          │                                             │
          │                                             │ Customer-Supplier
          │                                             │ (Member data consumed
          │                                             │  by Circulation for
          │                                    ┌────────▼────────────┐ validation)
          │                                    │ Academic Operations  │
          │                                    │    Service           │
          │                                    │ (SemesterOperation)  │
          │                                    └─────────────────────┘
```

### 3.2 Relationship Classifications

| Upstream Context | Downstream Context | Relationship Type | Description |
|------------------|-------------------|-------------------|-------------|
| **Catalog** ↔ **Circulation** | Shared Kernel | Both contexts share the concept of "Book" — Catalog owns the book catalog data, Circulation owns the borrowing state. They share the BookUID as a correlation identifier. |
| **Catalog** → **Circulation** | Customer-Supplier | Catalog publishes BookDeleted events; Circulation subscribes to clean up active borrows when a book is deleted. |
| **Circulation** → **Catalog** | Customer-Supplier | Circulation publishes BookBorrowed/BookReturned events; Catalog subscribes to update availability view cache. |
| **Member** → **Circulation** | Customer-Supplier | Member publishes MemberDeleted; Circulation subscribes to return all active borrows when a member is deleted. Circulation calls Member Service (sync) for member validation during borrow. |
| **Academic Operations** → **Member** | Customer-Supplier | Academic Operations orchestrates semester change saga; Member Service executes the delete/increment operations. |
| **Academic Operations** → **Circulation** | Customer-Supplier | Academic Operations coordinates with Circulation to return borrowed books for graduating members before deletion. |
| **Identity & Access** → **All** | Published Language | Identity & Access Service issues JWT tokens in a standardized format consumed by all other services for authentication/authorization. |
| **Catalog** ← **Front-End** | Anti-Corruption Layer | Front-end translates Catalog API responses into its own view models, not directly coupling to Catalog's domain model. |

---

## 4. Cross-Context Dependencies

### 4.1 Synchronous Dependencies (REST API Calls)

| Caller | Callee | Purpose | Frequency |
|--------|--------|---------|-----------|
| Circulation Service | Catalog Service | Get book details for borrow/return display | Per borrow/return |
| Circulation Service | Member Service | Validate member exists, check MAXBOOKS | Per borrow |
| Front-End BFF | All Services | Statistics aggregation for dashboard | Per page load |

### 4.2 Asynchronous Dependencies (Event Bus)

| Publisher | Event | Subscriber(s) | Purpose |
|-----------|-------|---------------|---------|
| Catalog Service | BookDeleted | Circulation Service | Clean up active borrows for deleted book |
| Circulation Service | BookBorrowed | Catalog Service | Update availability cache |
| Circulation Service | BookReturned | Catalog Service | Update availability cache |
| Member Service | MemberDeleted | Circulation Service | Return all active borrows for deleted member |
| Academic Operations | SemesterChanged | Member Service | Execute member delete/increment |
| Member Service | MemberGraduated | Circulation Service | Return borrows for graduated members |

---

## 5. Boundary Validation Against Coupling Analysis

### 5.1 Current Monolith Coupling (from dependency-analysis.md)

| Component | Instability (I) | Mapped To Context |
|-----------|-----------------|-------------------|
| BookService (I=0.50) | Relatively stable | Catalog + Circulation (split) |
| MemberService (I=0.38) | Relatively stable | Member Management |
| AdminService (I=0.38) | Relatively stable | Identity & Access + Academic Operations (split) |
| Camera/QrDecoder (I=0.50-0.67) | Moderate | Front-End (eliminated — browser APIs) |
| DashBoard (I=0.92) | Very unstable (god class) | Front-End (decomposed into multiple components) |

### 5.2 Service Split Validation

**BookService Split (12 methods → 2 services):**
- **Catalog Service** gets: AddBook, GetLastAdded, GetBookById, GetNumber, TotalBooks, GetAvailable, EditBooks, Delete (8 methods)
- **Circulation Service** gets: Borrowed, Returned, GetBooksBorrowed, TotalBooksIssued (4 methods)
- ✅ Clean split — catalog methods don't depend on circulation methods and vice versa

**AdminService Split (7 methods → 2 services):**
- **Identity & Access Service** gets: MatchPin, CheckUser, GetAdmin, AddAdmin, EditAdmin, GetLastUid (6 methods)
- **Academic Operations Service** gets: ChangeSem (1 method)
- ✅ Clean split — ChangeSem operates on Member table, not Admin table

### 5.3 High-Coupling Component Resolution

The 5 bidirectional coupling patterns identified in the monolith (DashBoard ↔ MemberPopup/AdminPopup/BookForm/MemberForm/ViewBook) are resolved by:
1. **Front-end decomposition** — DashBoard god class becomes multiple React components
2. **API-mediated communication** — UI components call microservice APIs instead of directly invoking service methods
3. **Event-driven updates** — Statistics refresh via React Query invalidation instead of direct method calls

### 5.4 Cross-Service Communication Volume Assessment

| Communication Path | Expected Volume | Pattern | Risk |
|-------------------|-----------------|---------|------|
| Circulation → Catalog | Medium (per borrow/return for book info) | Sync REST + Cache | Low — cacheable |
| Circulation → Member | Medium (per borrow for MAXBOOKS check) | Sync REST + Cache | Low — cacheable |
| Catalog → Circulation (events) | Low (book deletions rare) | Async Event | Very Low |
| Member → Circulation (events) | Low (member deletions rare) | Async Event | Very Low |
| Academic → Member/Circulation (saga) | Very Low (once per semester) | Async Saga | Medium — complex but infrequent |

**✅ No excessive cross-service communication identified.** The highest-volume paths (Circulation → Catalog/Member) are cacheable REST calls that don't require real-time data.

---

## 6. Bounded Context Summary Table

| # | Context | Aggregates | Commands | Events Published | Events Subscribed | Service Methods Covered |
|---|---------|-----------|----------|-----------------|-------------------|-------------------------|
| 1 | Catalog Management | Book, Author | 10 | 5 | 2 | BookService (8) + AuthorService (2) = 10 |
| 2 | Circulation Management | Circulation Record | 5 | 2 | 2 | BookService (4) = 4 |
| 3 | Member Management | Member, Department | 9 | 6 | 1 | MemberService (7) + DepartmentService (2) = 9 |
| 4 | Identity & Access | Admin, Session, AuditLog | 9 | 6 | 0 | AdminService (6) = 6 |
| 5 | Academic Operations | SemesterOperation | 3 | 3 | 1 | AdminService (1) = 1 |
| | **Totals** | **5 original + 3 new** | **36** | **22** | **6** | **30/30 methods covered ✅** |

---

> **Previous:** [01 — Event Storming Results](./01-event-storming-results.md) | **Next:** [03 — Microservice Designs](./03-microservice-designs.md)

*Generated by AI-Assisted Event Storming Analysis*
