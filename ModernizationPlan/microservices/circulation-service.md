# Circulation Service — Microservice Implementation Document

> Bounded Context: Circulation Management | Carrel Library Management System Modernization

---

## 1. Service Overview

| Property | Value |
|----------|-------|
| **Service Name** | Circulation Service |
| **Domain** | Book borrowing, returning, and availability tracking |
| **Bounded Context** | Circulation Management |
| **Team Ownership** | Circulation Team |
| **Technology Stack** | C# / .NET 8, ASP.NET Core Web API, Entity Framework Core, PostgreSQL |
| **Container** | Docker, deployed on AWS ECS Fargate |
| **Source Monolith Components** | BookService.vb (4 of 12 methods: Borrowed, Returned, GetBooksBorrowed, TotalBooksIssued) |

---

## 2. Domain Model

### 2.1 Aggregates

**Circulation Record Aggregate (New)**
- Extracted from Book table fields: AVAILABLE, BORROWEDBY, BORROWEDON
- Tracks full borrow/return history (original monolith overwrites on each borrow)
- Fields: ID, BookUID, MemberUID, BorrowedOn, ReturnedOn, Status (ACTIVE/RETURNED/CANCELLED)

### 2.2 Domain Events Published

| Event | Payload | Topic |
|-------|---------|-------|
| BookBorrowed | `{ bookUid, memberUid, borrowedOn, circulationId }` | `circulation-events` |
| BookReturned | `{ bookUid, memberUid, returnedOn, circulationId }` | `circulation-events` |

### 2.3 Domain Events Subscribed

| Event | Source | Queue | Action |
|-------|--------|-------|--------|
| BookDeleted | Catalog Service | `circulation-svc-catalog-events` | Cancel any active borrow for the deleted book |
| MemberDeleted | Member Service | `circulation-svc-member-events` | Return all active borrows for the deleted member |
| MemberGraduated | Member Service | `circulation-svc-member-events` | Return all active borrows for graduating member |

---

## 3. Complete API Design

### 3.1 POST /api/v1/circulation/borrow — Borrow a Book

**Replaces:** `BookService.Borrowed(bookId, memberId)`

| Property | Value |
|----------|-------|
| **Auth** | JWT Bearer token required (role: ADMIN) |

**Request Body:**
```json
{
  "bookUid": "BOOK-0000001",
  "memberUid": "MEM-0001"
}
```

**Validation Rules:**
- `bookUid`: Required, must exist in Catalog Service, must be available
- `memberUid`: Required, must exist in Member Service
- **MAXBOOKS enforcement (NEW):** Member's active borrow count must be < MAXBOOKS (default 2)

**Processing:**
1. Validate bookUid exists via Catalog Service (`GET /api/v1/catalog/books/{uid}`)
2. Validate memberUid exists and get MAXBOOKS via Member Service (`GET /api/v1/members/{uid}`)
3. Check active borrows count for member < MAXBOOKS
4. Check no active borrow exists for this bookUid
5. Create Circulation Record with status=ACTIVE
6. Publish BookBorrowed event (Catalog Service updates availability cache)

**Response (201 Created):**
```json
{
  "circulationId": "uuid-circ",
  "bookUid": "BOOK-0000001",
  "memberUid": "MEM-0001",
  "borrowedOn": "2024-01-15",
  "status": "ACTIVE",
  "memberBorrowedCount": 1,
  "memberMaxBooks": 2
}
```

**Error Responses:**
- `400 Bad Request` — Validation failure
- `404 Not Found` — Book or member not found
- `409 Conflict` — Book already borrowed OR member at MAXBOOKS limit

### 3.2 POST /api/v1/circulation/return — Return a Book

**Replaces:** `BookService.Returned(bookId)`

**Request Body:**
```json
{
  "bookUid": "BOOK-0000001"
}
```

**Processing:**
1. Find active Circulation Record for bookUid
2. Update record: status=RETURNED, returnedOn=today
3. Publish BookReturned event

**Response (200 OK):**
```json
{
  "circulationId": "uuid-circ",
  "bookUid": "BOOK-0000001",
  "memberUid": "MEM-0001",
  "borrowedOn": "2024-01-15",
  "returnedOn": "2024-02-01",
  "status": "RETURNED"
}
```

**Error Responses:**
- `404 Not Found` — No active borrow found for this book

### 3.3 GET /api/v1/circulation/borrowed/{memberUid} — Get Borrowed Books

**Replaces:** `BookService.GetBooksBorrowed(memberId)`

**Response (200 OK):**
```json
{
  "memberUid": "MEM-0001",
  "borrowedBooks": [
    {
      "circulationId": "uuid-circ",
      "bookUid": "BOOK-0000001",
      "bookTitle": "Introduction to Algorithms",
      "borrowedOn": "2024-01-15"
    }
  ],
  "totalBorrowed": 1,
  "maxBooks": 2,
  "remainingCapacity": 1
}
```

### 3.4 GET /api/v1/circulation/stats — Get Circulation Statistics

**Replaces:** `BookService.TotalBooksIssued()`

**Response (200 OK):**
```json
{
  "totalBooksIssued": 23,
  "totalActiveBorrows": 23,
  "totalReturnsToday": 5,
  "totalBorrowsToday": 8
}
```

### 3.5 GET /api/v1/circulation/availability/{bookUid} — Check Book Availability

**New endpoint** for availability checks.

**Response (200 OK):**
```json
{
  "bookUid": "BOOK-0000001",
  "available": true,
  "currentBorrower": null,
  "borrowedOn": null
}
```

---

## 4. Database Schema

### 4.1 Circulation Table (New)

```sql
CREATE TABLE circulation.circulation_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    book_uid        VARCHAR(12) NOT NULL,
    member_uid      VARCHAR(9) NOT NULL,
    book_title      VARCHAR(200),          -- Denormalized for display
    borrowed_on     DATE NOT NULL DEFAULT CURRENT_DATE,
    returned_on     DATE,
    status          VARCHAR(10) NOT NULL DEFAULT 'ACTIVE'
                    CHECK (status IN ('ACTIVE', 'RETURNED', 'CANCELLED')),
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_circ_book_uid ON circulation.circulation_records(book_uid);
CREATE INDEX idx_circ_member_uid ON circulation.circulation_records(member_uid);
CREATE INDEX idx_circ_status ON circulation.circulation_records(status);
CREATE UNIQUE INDEX idx_circ_active_book ON circulation.circulation_records(book_uid) WHERE status = 'ACTIVE';
```

**Key Design Decision:** The partial unique index `idx_circ_active_book` ensures only one active borrow per book at database level, preventing double-borrowing.

### 4.2 Data Migration from Monolith

| Source | Target | Transformation |
|--------|--------|----------------|
| Book.BORROWEDBY (non-null) | circulation_records.member_uid | Create ACTIVE record for each currently borrowed book |
| Book.BORROWEDON | circulation_records.borrowed_on | Parse date string to DATE |
| Book.UID | circulation_records.book_uid | Direct copy |
| Book.TITLE | circulation_records.book_title | Denormalized copy |

**Note:** Historical borrow data does not exist in the monolith (each borrow overwrites the previous). Migration only captures the current state.

---

## 5. Business Rules & Decision Logic

### 5.1 Borrow/Return Toggle Logic (from CheckBookInList)

Original monolith pattern: scanning the same book QR while MemberPopup is open toggles between borrow and return.

**Modernized Logic:**
1. Front-end checks if `bookUid` is in the member's currently borrowed list (from GET /borrowed/{memberUid})
2. If found → call POST /return
3. If not found → call POST /borrow
4. Decision logic moves to the front-end; API endpoints are explicit (borrow OR return)

### 5.2 MAXBOOKS Enforcement (NEW — Previously Unenforced)

| Rule | Implementation |
|------|---------------|
| **Original:** MAXBOOKS column default 2, never checked | **New:** Enforced at API level in POST /borrow |
| Check: `SELECT COUNT(*) FROM circulation_records WHERE member_uid=@uid AND status='ACTIVE'` must be < member's MAXBOOKS | Fetched from Member Service via GET /api/v1/members/{uid} |
| Error: `409 Conflict` with message "Member has reached maximum borrow limit" | |

### 5.3 DUES Tracking (NEW — Previously Unused)

| Rule | Implementation |
|------|---------------|
| **Original:** DUES column default 0, never read or written | **New:** Future capability — Circulation Service can calculate overdue fees |
| On return: if `returnedOn - borrowedOn > duePeriodDays`, calculate fee | Fee published as event for Member Service to update |

### 5.4 Book Availability Display

Original logic from ViewBook.xaml.vb:
- `AVAILABLE=1` → Green "BOOK NOT ISSUED"
- `AVAILABLE=0` → Red "Borrowed By [Name] [UID] On [Date]"

New: GET /availability/{bookUid} returns structured data; front-end applies color coding.

---

## 6. Error Handling Strategy

**Standard Error Response:**
```json
{
  "error": {
    "code": "CIRC-001",
    "message": "Book BOOK-0000001 is not currently borrowed",
    "correlationId": "uuid",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

| Code | Description |
|------|-------------|
| CIRC-001 | No active borrow found for book |
| CIRC-002 | Book is already borrowed |
| CIRC-003 | Member not found |
| CIRC-004 | Member at MAXBOOKS limit |
| CIRC-005 | Book not found in catalog |
| CIRC-006 | Invalid request |

---

## 7. Integration Patterns

### 7.1 Synchronous REST Calls (Outbound)

| Target Service | Endpoint | Purpose | Caching |
|---------------|----------|---------|---------|
| Catalog Service | GET /api/v1/catalog/books/{uid} | Validate book exists, get title for denormalization | 5-min cache |
| Member Service | GET /api/v1/members/{uid} | Validate member, get MAXBOOKS value | 5-min cache |

### 7.2 Events Published (Outbound)

| Event | Topic | Subscribers |
|-------|-------|-------------|
| BookBorrowed | `circulation-events` | Catalog Service (availability cache) |
| BookReturned | `circulation-events` | Catalog Service (availability cache) |

### 7.3 Events Subscribed (Inbound)

| Event | Source Topic | Queue | Handler |
|-------|-------------|-------|---------|
| BookDeleted | `catalog-events` | `circ-svc-catalog-q` | Cancel active borrow, set status=CANCELLED |
| MemberDeleted | `member-events` | `circ-svc-member-q` | Return all active borrows for member |
| MemberGraduated | `member-events` | `circ-svc-member-q` | Return all active borrows for member |

### 7.4 Saga: Handle MemberDeleted

When a member is deleted (manually or via semester graduation):
1. Receive MemberDeleted event
2. Query all ACTIVE circulation records for member_uid
3. For each: set status=RETURNED, returned_on=today
4. Publish BookReturned events for each (so Catalog updates availability)

---

## 8. Legacy Method Mapping

| # | Original Method | Original Service | New Endpoint | HTTP Method |
|---|----------------|------------------|--------------|-------------|
| 1 | `BookService.Borrowed(bookId, memberId)` | BookService.vb | `/api/v1/circulation/borrow` | POST |
| 2 | `BookService.Returned(bookId)` | BookService.vb | `/api/v1/circulation/return` | POST |
| 3 | `BookService.GetBooksBorrowed(memberId)` | BookService.vb | `/api/v1/circulation/borrowed/{memberUid}` | GET |
| 4 | `BookService.TotalBooksIssued()` | BookService.vb | `/api/v1/circulation/stats` | GET |

**✅ All 4 circulation-related BookService methods mapped.**

---

## 9. Test Specifications

| Test | Expected Result | Priority |
|------|----------------|----------|
| Borrow available book → creates ACTIVE record | CirculationRecord created, BookBorrowed published | High |
| Borrow already-borrowed book → 409 Conflict | Error response, no record created | High |
| Borrow when member at MAXBOOKS → 409 Conflict | Error response with limit message | High |
| Return borrowed book → status=RETURNED | Record updated, BookReturned published | High |
| Return non-borrowed book → 404 Not Found | Error response | Medium |
| GetBorrowed returns active borrows for member | List of active borrows with titles and dates | Medium |
| BookDeleted event → cancel active borrow | Status=CANCELLED for affected record | Medium |
| MemberDeleted event → return all active borrows | All member's borrows returned, BookReturned events published | High |
| Concurrent borrow attempts → only one succeeds | Unique index prevents double-borrow | High |
| Stats returns correct counts | Matches database state | Medium |

---

> **Previous:** [Catalog Service](./catalog-service.md) | **Next:** [Member Service](./member-service.md)

*Generated by AI-Assisted Microservice Design*
