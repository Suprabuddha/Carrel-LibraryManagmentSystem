# Catalog Service — Microservice Implementation Document

> Bounded Context: Catalog Management | Carrel Library Management System Modernization

---

## 1. Service Overview

| Property | Value |
|----------|-------|
| **Service Name** | Catalog Service |
| **Domain** | Book and author catalog lifecycle management |
| **Bounded Context** | Catalog Management |
| **Team Ownership** | Catalog Team |
| **Technology Stack** | C# / .NET 8, ASP.NET Core Web API, Entity Framework Core, PostgreSQL |
| **Container** | Docker, deployed on AWS ECS Fargate |
| **Source Monolith Components** | BookService.vb (8 of 12 methods), AuthorService.vb (2 methods), Book.vb model |

---

## 2. Domain Model

### 2.1 Aggregates

**Book Aggregate (Root)**
- Fields: ID (UUID), UID (computed BOOK-XXXXXXX), ISBN, Title, Author, Publisher, Edition, Price, Rack, QrPrinted, AddedOn
- Lifecycle: Created → Available → (Borrowed/Returned managed by Circulation) → Deleted

**Author Aggregate (Reference Data)**
- Fields: ID (UUID), Name
- Lifecycle: Created (immutable reference data, no update/delete in original system)

### 2.2 Domain Events Published

| Event | Payload | Topic |
|-------|---------|-------|
| BookAdded | `{ bookUid, isbn, title, author, publisher, edition, price, rack, numberOfCopies, addedOn }` | `catalog-events` |
| BookEdited | `{ isbn, title, author, publisher, edition, price, rack, copiesAffected }` | `catalog-events` |
| BookDeleted | `{ bookUid, isbn }` | `catalog-events` |
| BookQrPrinted | `{ bookUid }` | `catalog-events` |
| AuthorAdded | `{ authorId, name }` | `catalog-events` |

### 2.3 Domain Events Subscribed

| Event | Source | Action |
|-------|--------|--------|
| BookBorrowed | Circulation Service | Update local availability cache/projection (set available=false for bookUid) |
| BookReturned | Circulation Service | Update local availability cache/projection (set available=true for bookUid) |

### 2.4 Commands

| Command | Handler | Produces |
|---------|---------|----------|
| AddBook | BookCommandHandler | BookAdded |
| EditBook | BookCommandHandler | BookEdited |
| DeleteBook | BookCommandHandler | BookDeleted |
| PrintBookQr | BookCommandHandler | BookQrPrinted |
| AddAuthor | AuthorCommandHandler | AuthorAdded |
| GetBookById | BookQueryHandler | — (query) |
| GetBooksByISBN | BookQueryHandler | — (query) |
| GetBookStatistics | BookQueryHandler | — (query) |
| GetAuthors | AuthorQueryHandler | — (query) |

---

## 3. Complete API Design

### 3.1 POST /api/v1/catalog/books — Add Book(s)

**Replaces:** `BookService.AddBook(book, number)`

| Property | Value |
|----------|-------|
| **Auth** | JWT Bearer token required (role: ADMIN) |
| **Rate Limit** | 30 requests/minute |

**Request Body:**
```json
{
  "isbn": "1234567890",
  "title": "Introduction to Algorithms",
  "author": "Thomas Cormen",
  "publisher": "MIT Press",
  "edition": 3,
  "price": 500,
  "rack": "A1",
  "numberOfCopies": 5
}
```

**Validation Rules:**
- `isbn`: Required, exactly 10 digits (regex: `^\d{10}$`)
- `title`: Required, max 200 chars, alphanumeric with spaces
- `author`: Required, max 100 chars
- `publisher`: Required, max 100 chars
- `edition`: Optional, integer 1-99
- `price`: Required, integer > 0
- `rack`: Optional, max 5 chars, alphanumeric
- `numberOfCopies`: Required, integer 1-100

**Response (201 Created):**
```json
{
  "books": [
    { "uid": "BOOK-0000001", "isbn": "1234567890", "title": "Introduction to Algorithms" }
  ],
  "totalCreated": 5,
  "message": "5 copies added successfully"
}
```

**Error Responses:**
- `400 Bad Request` — Validation failure
- `401 Unauthorized` — Missing/invalid JWT
- `403 Forbidden` — Insufficient role
- `409 Conflict` — Duplicate UID (internal error)

### 3.2 GET /api/v1/catalog/books/{uid} — Get Book by UID

**Replaces:** `BookService.GetBookById(bookId)`

**Response (200 OK):**
```json
{
  "uid": "BOOK-0000001",
  "isbn": "1234567890",
  "title": "Introduction to Algorithms",
  "author": "Thomas Cormen",
  "publisher": "MIT Press",
  "edition": 3,
  "price": 500,
  "rack": "A1",
  "qrPrinted": false,
  "addedOn": "2024-01-15",
  "available": true,
  "borrowedBy": null,
  "borrowedOn": null
}
```

**Error Responses:** `404 Not Found` — Book UID does not exist

### 3.3 GET /api/v1/catalog/books?isbn={isbn} — Get Books by ISBN

**Replaces:** `BookService.GetNumber(isbn)` and `BookService.GetAvailable(isbn)`

**Query Parameters:** `isbn` (required, 10 digits), `availableOnly` (optional boolean)

**Response (200 OK):**
```json
{
  "isbn": "1234567890",
  "totalCopies": 5,
  "availableCopies": 3,
  "books": [
    { "uid": "BOOK-0000001", "available": true },
    { "uid": "BOOK-0000002", "available": false, "borrowedBy": "MEM-0001" }
  ]
}
```

### 3.4 GET /api/v1/catalog/books/latest — Get Last Added Book

**Replaces:** `BookService.GetLastAdded()`

**Response (200 OK):** Same schema as GET /books/{uid}

### 3.5 PUT /api/v1/catalog/books/{isbn} — Edit Book (all copies by ISBN)

**Replaces:** `BookService.EditBooks(book)`

**Request Body:**
```json
{
  "title": "Updated Title",
  "author": "Updated Author",
  "publisher": "Updated Publisher",
  "edition": 4,
  "price": 600,
  "rack": "B2"
}
```

**Response (200 OK):**
```json
{
  "isbn": "1234567890",
  "copiesUpdated": 5,
  "message": "All copies updated successfully"
}
```

### 3.6 DELETE /api/v1/catalog/books/{uid} — Delete Single Book

**Replaces:** `BookService.Delete(uid)`

**Response (200 OK):**
```json
{ "uid": "BOOK-0000001", "deleted": true, "message": "Book deleted successfully" }
```

**Error Responses:** `404 Not Found`, `409 Conflict` — Book is currently borrowed

### 3.7 GET /api/v1/catalog/books/stats — Get Book Statistics

**Replaces:** `BookService.TotalBooks()`, `BookService.TotalBooksIssued()`

**Response (200 OK):**
```json
{
  "totalBooks": 150,
  "totalBooksIssued": 23,
  "totalAvailable": 127
}
```

### 3.8 GET /api/v1/catalog/authors — Get All Authors

**Replaces:** `AuthorService.GetAuthors()`

**Response (200 OK):**
```json
{
  "authors": [
    { "id": "uuid-1", "name": "Thomas Cormen" },
    { "id": "uuid-2", "name": "E Balaguruswamy" }
  ],
  "total": 24
}
```

### 3.9 POST /api/v1/catalog/authors — Add Author

**Replaces:** `AuthorService.AddAuthor(author)`

**Request Body:**
```json
{ "name": "New Author Name" }
```

**Response (201 Created):**
```json
{ "id": "uuid-new", "name": "New Author Name" }
```

---

## 4. Database Schema

### 4.1 Engine & Configuration
- **Engine:** PostgreSQL 15+
- **Schema:** `catalog`
- **ID Strategy:** UUID v4 (replacing BookSequence/IDENTITY)
- **UID Generation:** Application-side: `BOOK-` + zero-padded sequence from application-managed counter

### 4.2 Book Table

```sql
CREATE TABLE catalog.books (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    uid             VARCHAR(12) UNIQUE NOT NULL,  -- BOOK-XXXXXXX
    isbn            CHAR(10) NOT NULL,
    title           VARCHAR(200) NOT NULL,
    author          VARCHAR(200) NOT NULL,
    publisher       VARCHAR(200) NOT NULL,
    edition         SMALLINT CHECK (edition > 0),
    price           INTEGER NOT NULL CHECK (price > 0),
    rack            VARCHAR(5),
    qr_printed      BOOLEAN NOT NULL DEFAULT FALSE,
    added_on        DATE NOT NULL DEFAULT CURRENT_DATE,
    available       BOOLEAN NOT NULL DEFAULT TRUE,
    borrowed_by     VARCHAR(9),   -- Denormalized from Circulation for query performance
    borrowed_on     DATE,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_books_isbn ON catalog.books(isbn);
CREATE INDEX idx_books_available ON catalog.books(available);
CREATE INDEX idx_books_uid ON catalog.books(uid);
```

### 4.3 Author Table

```sql
CREATE TABLE catalog.authors (
    id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name  VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### 4.4 Migration from Monolith

| Monolith Column | New Column | Transformation |
|-----------------|-----------|----------------|
| ID (INT, sequence) | id (UUID) | New UUID generated, old ID preserved in migration mapping |
| UID (computed NCHAR(12)) | uid (VARCHAR(12)) | Direct copy — format preserved |
| ISBN (NCHAR(10)) | isbn (CHAR(10)) | Direct copy |
| TITLE (NVARCHAR(MAX)) | title (VARCHAR(200)) | Truncate if >200 chars |
| AUTHOR (NVARCHAR(MAX)) | author (VARCHAR(200)) | Direct copy |
| PUBLISHER (NVARCHAR(MAX)) | publisher (VARCHAR(200)) | Direct copy |
| EDITION (NVARCHAR(3)) | edition (SMALLINT) | Parse to integer |
| PRICE (SMALLINT) | price (INTEGER) | Widen type |
| AVAILABLE (BIT) | available (BOOLEAN) | Direct mapping |
| RACK (NVARCHAR(2)) | rack (VARCHAR(5)) | Direct copy |
| QRPRINTED (BIT) | qr_printed (BOOLEAN) | Direct mapping |
| BORROWEDBY (NVARCHAR(MAX)) | borrowed_by (VARCHAR(9)) | Denormalized cache, authoritative data in Circulation |
| BORROWEDON (NVARCHAR(MAX)) | borrowed_on (DATE) | Parse date string |
| ADDEDON (DATE) | added_on (DATE) | Direct copy |

**JSON Intermediary Pattern Elimination:** AddBook now inserts directly into `catalog.books` table via Entity Framework Core, replacing the JSON table → OPENJSON trigger pattern.

---

## 5. Business Rules & Decision Logic

### 5.1 Book Addition Rules
- **BR1 (ISBN_LENGTH):** ISBN must be exactly 10 digits — enforced at API validation layer AND database CHECK constraint
- **Batch Insertion:** `numberOfCopies` parameter creates N rows with same ISBN but unique UIDs, replacing the SQL trigger loop pattern
- **UID Generation:** Application generates sequential UIDs using a distributed-safe counter (e.g., database sequence or Snowflake ID mapped to BOOK-XXXXXXX format)

### 5.2 Book Edit Rules
- **BR7 (EDIT_BY_ISBN):** PUT /api/v1/catalog/books/{isbn} updates ALL copies sharing the ISBN. Response includes `copiesUpdated` count.
- **ISBN is immutable** — cannot be changed after creation (enforced by using ISBN as the edit identifier)

### 5.3 Add vs Edit Decision
- Original monolith used hidden LblUID to distinguish add/edit mode in the UI
- In the microservice: POST = always create new, PUT = always update existing
- Decision logic is now in the front-end (which API to call) rather than a server-side branch

### 5.4 Book Deletion Rules
- Single book deleted by UID (not by ISBN)
- If book is currently borrowed (available=false), return `409 Conflict` — must be returned first
- Publishes BookDeleted event for Circulation cleanup

### 5.5 QR Code Generation
- QR content: `{ "Uid": "BOOK-0000001" }` — kept simple, book details fetched via API
- QR generation moves to the front-end (client-side library like qrcode.react)
- QrPrinted flag updated via PATCH /api/v1/catalog/books/{uid}/qr-printed

---

## 6. Error Handling Strategy

| Original Pattern | New Pattern |
|-----------------|-------------|
| `MsgBox(ex.ToString()) + Throw` (BookService) | Structured JSON error response with correlation ID. No raw exceptions exposed. |
| `MsgBox + Throw` (double display) | Single error response; front-end handles display |
| No logging | Structured logging via Serilog to CloudWatch |

**Standard Error Response Format:**
```json
{
  "error": {
    "code": "CATALOG-001",
    "message": "Book with UID BOOK-0000001 not found",
    "correlationId": "uuid-correlation",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

**Error Codes:**
| Code | Description |
|------|-------------|
| CATALOG-001 | Book not found |
| CATALOG-002 | ISBN validation failed |
| CATALOG-003 | Book currently borrowed (cannot delete) |
| CATALOG-004 | Author not found |
| CATALOG-005 | Duplicate author name |
| CATALOG-006 | Invalid request body |

---

## 7. Integration Patterns

### 7.1 Events Published
- **Topic:** `arn:aws:sns:region:account:catalog-events`
- **Message Format:** JSON with event type header for filtering
- **Delivery:** At-least-once via SNS → SQS

### 7.2 Events Subscribed
- **Queue:** `catalog-service-circulation-events` (SQS subscribed to `circulation-events` SNS topic)
- **Events:** BookBorrowed, BookReturned
- **Action:** Update `available`, `borrowed_by`, `borrowed_on` fields in local books table (denormalized cache)

### 7.3 Synchronous APIs Called By
- **Circulation Service** — GET /api/v1/catalog/books/{uid} for book details during borrow/return
- **Front-End BFF** — All catalog endpoints

### 7.4 Circuit Breaker Configuration
- Retry: 3 attempts with exponential backoff (1s, 2s, 4s)
- Circuit breaker: Open after 5 consecutive failures, half-open after 30s
- Timeout: 5s per request

---

## 8. Legacy Method Mapping

| # | Original Method | Original Service | New Endpoint | HTTP Method |
|---|----------------|------------------|--------------|-------------|
| 1 | `BookService.AddBook(book, number)` | BookService.vb | `/api/v1/catalog/books` | POST |
| 2 | `BookService.GetLastAdded()` | BookService.vb | `/api/v1/catalog/books/latest` | GET |
| 3 | `BookService.GetBookById(bookId)` | BookService.vb | `/api/v1/catalog/books/{uid}` | GET |
| 4 | `BookService.GetNumber(isbn)` | BookService.vb | `/api/v1/catalog/books?isbn={isbn}` | GET |
| 5 | `BookService.TotalBooks()` | BookService.vb | `/api/v1/catalog/books/stats` | GET |
| 6 | `BookService.GetAvailable(isbn)` | BookService.vb | `/api/v1/catalog/books?isbn={isbn}&availableOnly=true` | GET |
| 7 | `BookService.EditBooks(book)` | BookService.vb | `/api/v1/catalog/books/{isbn}` | PUT |
| 8 | `BookService.Delete(uid)` | BookService.vb | `/api/v1/catalog/books/{uid}` | DELETE |
| 9 | `AuthorService.GetAuthors()` | AuthorService.vb | `/api/v1/catalog/authors` | GET |
| 10 | `AuthorService.AddAuthor(author)` | AuthorService.vb | `/api/v1/catalog/authors` | POST |

**✅ All 8 BookService methods + 2 AuthorService methods = 10 methods mapped.**

---

## 9. Test Specifications

### 9.1 Unit Tests (from original test-specifications.md)

| Test | Expected Result | Priority |
|------|----------------|----------|
| AddBook single book → 1 record created | Book with unique UID in database | High |
| AddBook with number=5 → 5 records created | 5 books with same ISBN, different UIDs | High |
| GetBookById returns all 11 fields | Complete book object | High |
| GetNumber returns correct count for ISBN | String count matching database | Medium |
| TotalBooks returns total count | Integer count of all books | Medium |
| TotalBooksIssued returns issued count | Count where borrowed_by IS NOT NULL | Medium |
| GetAvailable returns available count for ISBN | Count where available=true AND isbn=@isbn | Medium |
| EditBooks updates all copies by ISBN | All copies updated, copiesUpdated count correct | High |
| Delete removes single book by UID | 1 row deleted, BookDeleted event published | High |
| GetAuthors returns all authors | ArrayList of author names | Medium |
| AddAuthor inserts new author | Author created, no duplicates | Medium |

### 9.2 API Contract Tests

| Test | Endpoint | Expected |
|------|----------|----------|
| POST /books with valid body | 201 Created | Book created with UID |
| POST /books with invalid ISBN (9 digits) | 400 Bad Request | Validation error |
| GET /books/{uid} with existing UID | 200 OK | Complete book JSON |
| GET /books/{uid} with non-existent UID | 404 Not Found | Error response |
| DELETE /books/{uid} of borrowed book | 409 Conflict | Cannot delete borrowed book |
| PUT /books/{isbn} updates all copies | 200 OK | copiesUpdated > 0 |

---

> **Context:** [02 — Bounded Contexts](../02-bounded-contexts.md) | **Next Service:** [Circulation Service](./circulation-service.md)

*Generated by AI-Assisted Microservice Design*
