# 09 — API Design and Legacy Traceability Matrix

> Carrel Library Management System — Complete REST API Specifications

---

## 1. API Versioning Strategy

| Property | Value |
|----------|-------|
| **Strategy** | URI-based versioning: `/api/v1/...` |
| **Current Version** | v1 |
| **Backward Compatibility** | v1 maintained for minimum 12 months after v2 release |
| **Deprecation** | Sunset header + 6 month deprecation notice |

---

## 2. Standard Error Response Format

```json
{
  "error": {
    "code": "SERVICE-NNN",
    "message": "Human-readable error description",
    "details": [],
    "correlationId": "uuid",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

---

## 3. Pagination Strategy

For list endpoints:
```
GET /api/v1/catalog/books?page=1&pageSize=20
```

Response:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 150,
    "totalPages": 8
  }
}
```

---

## 4. Complete API Endpoint Catalog

### 4.1 Identity & Access Service

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/auth/login` | Authenticate (QR + PIN) | No |
| POST | `/api/v1/auth/logout` | End session | Yes |
| POST | `/api/v1/auth/validate` | Validate JWT | Yes |
| POST | `/api/v1/auth/refresh` | Refresh token | Yes (refresh token) |
| POST | `/api/v1/admin` | Create admin | Yes (SUPER_ADMIN) |
| GET | `/api/v1/admin/{uid}` | Get admin details | Yes (ADMIN+) |
| PUT | `/api/v1/admin/{uid}` | Update admin | Yes (ADMIN+) |
| GET | `/api/v1/admin/latest` | Get last added admin | Yes (ADMIN+) |

### 4.2 Catalog Service

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/catalog/books` | Add book(s) | Yes (ADMIN+) |
| GET | `/api/v1/catalog/books/{uid}` | Get book by UID | Yes (READONLY+) |
| GET | `/api/v1/catalog/books?isbn={isbn}` | Get books by ISBN | Yes (READONLY+) |
| GET | `/api/v1/catalog/books/latest` | Get last added book | Yes (READONLY+) |
| PUT | `/api/v1/catalog/books/{isbn}` | Edit all copies by ISBN | Yes (ADMIN+) |
| DELETE | `/api/v1/catalog/books/{uid}` | Delete single book | Yes (ADMIN+) |
| GET | `/api/v1/catalog/books/stats` | Get book statistics | Yes (READONLY+) |
| GET | `/api/v1/catalog/authors` | Get all authors | Yes (READONLY+) |
| POST | `/api/v1/catalog/authors` | Add author | Yes (ADMIN+) |

### 4.3 Circulation Service

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/circulation/borrow` | Borrow a book | Yes (ADMIN+) |
| POST | `/api/v1/circulation/return` | Return a book | Yes (ADMIN+) |
| GET | `/api/v1/circulation/borrowed/{memberUid}` | Get borrowed books | Yes (READONLY+) |
| GET | `/api/v1/circulation/stats` | Get circulation stats | Yes (READONLY+) |
| GET | `/api/v1/circulation/availability/{bookUid}` | Check availability | Yes (READONLY+) |

### 4.4 Member Service

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/members` | Add member | Yes (ADMIN+) |
| GET | `/api/v1/members/{uid}` | Get member details | Yes (READONLY+) |
| GET | `/api/v1/members/{uid}/name` | Get member name | Yes (READONLY+) |
| PUT | `/api/v1/members/{uid}` | Edit member | Yes (ADMIN+) |
| DELETE | `/api/v1/members/{uid}` | Delete member | Yes (ADMIN+) |
| GET | `/api/v1/members/stats` | Get member statistics | Yes (READONLY+) |
| GET | `/api/v1/members/latest` | Get last added member | Yes (READONLY+) |
| GET | `/api/v1/members/departments` | Get all departments | Yes (READONLY+) |
| POST | `/api/v1/members/departments` | Add department | Yes (ADMIN+) |

### 4.5 Academic Operations Service

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/academic/semester/change` | Initiate semester change | Yes (SUPER_ADMIN) |
| GET | `/api/v1/academic/semester/status/{opId}` | Get operation status | Yes (ADMIN+) |
| GET | `/api/v1/academic/semester/history` | Get semester history | Yes (ADMIN+) |

### 4.6 BFF (Backend for Frontend)

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| GET | `/api/v1/dashboard/stats` | Aggregated statistics | Yes (READONLY+) |

---

## 5. Inter-Service API Contracts

### 5.1 Service-to-Service Authentication
- **Method:** mTLS (mutual TLS) via AWS Certificate Manager
- **Service identity:** X.509 certificates per service
- **JWT propagation:** Incoming user JWT forwarded in `Authorization` header for audit trail

### 5.2 Circuit Breaker Configuration

| Call Path | Timeout | Retries | Circuit Breaker |
|-----------|---------|---------|-----------------|
| Circulation → Catalog | 5s | 3 | Open after 5 failures |
| Circulation → Member | 5s | 3 | Open after 5 failures |

---

## 6. Legacy-to-Modern Traceability Matrix

**All 30 original monolith service methods mapped to new microservice API endpoints:**

### AdminService (7 methods → Identity & Access + Academic Operations)

| # | Original Method | Original Signature | New Service | New Endpoint | HTTP |
|---|----------------|-------------------|-------------|--------------|------|
| 1 | `AdminService.MatchPin` | `MatchPin(uid, pin) → Integer` | Identity & Access | `/api/v1/auth/login` | POST |
| 2 | `AdminService.CheckUser` | `CheckUser(uid, name) → Integer` | Identity & Access | `/api/v1/auth/login` | POST |
| 3 | `AdminService.GetAdmin` | `GetAdmin(uid) → ArrayList` | Identity & Access | `/api/v1/admin/{uid}` | GET |
| 4 | `AdminService.AddAdmin` | `AddAdmin(admin) → Task(Of Integer)` | Identity & Access | `/api/v1/admin` | POST |
| 5 | `AdminService.EditAdmin` | `EditAdmin(admin, uid) → Task(Of Integer)` | Identity & Access | `/api/v1/admin/{uid}` | PUT |
| 6 | `AdminService.GetLastUid` | `GetLastUid() → String` | Identity & Access | `/api/v1/admin/latest` | GET |
| 7 | `AdminService.ChangeSem` | `ChangeSem() → void` | Academic Operations | `/api/v1/academic/semester/change` | POST |

### BookService (12 methods → Catalog + Circulation)

| # | Original Method | Original Signature | New Service | New Endpoint | HTTP |
|---|----------------|-------------------|-------------|--------------|------|
| 8 | `BookService.AddBook` | `AddBook(book, number) → Task(Of Integer)` | Catalog | `/api/v1/catalog/books` | POST |
| 9 | `BookService.GetBooksBorrowed` | `GetBooksBorrowed(memberId) → DataView` | Circulation | `/api/v1/circulation/borrowed/{memberUid}` | GET |
| 10 | `BookService.GetLastAdded` | `GetLastAdded() → ArrayList` | Catalog | `/api/v1/catalog/books/latest` | GET |
| 11 | `BookService.Returned` | `Returned(bookId) → Task(Of Integer)` | Circulation | `/api/v1/circulation/return` | POST |
| 12 | `BookService.Borrowed` | `Borrowed(bookId, memberId) → Task(Of Integer)` | Circulation | `/api/v1/circulation/borrow` | POST |
| 13 | `BookService.GetBookById` | `GetBookById(bookId) → Object` | Catalog | `/api/v1/catalog/books/{uid}` | GET |
| 14 | `BookService.GetNumber` | `GetNumber(isbn) → String` | Catalog | `/api/v1/catalog/books?isbn={isbn}` | GET |
| 15 | `BookService.TotalBooks` | `TotalBooks() → Task(Of String)` | Catalog | `/api/v1/catalog/books/stats` | GET |
| 16 | `BookService.TotalBooksIssued` | `TotalBooksIssued() → Task(Of String)` | Circulation | `/api/v1/circulation/stats` | GET |
| 17 | `BookService.GetAvailable` | `GetAvailable(isbn) → String` | Catalog | `/api/v1/catalog/books?isbn={isbn}&availableOnly=true` | GET |
| 18 | `BookService.EditBooks` | `EditBooks(book) → Task(Of Integer)` | Catalog | `/api/v1/catalog/books/{isbn}` | PUT |
| 19 | `BookService.Delete` | `Delete(uid) → Task(Of Integer)` | Catalog | `/api/v1/catalog/books/{uid}` | DELETE |

### MemberService (7 methods → Member Service)

| # | Original Method | Original Signature | New Service | New Endpoint | HTTP |
|---|----------------|-------------------|-------------|--------------|------|
| 20 | `MemberService.AddMember` | `AddMember(member) → Task(Of Integer)` | Member | `/api/v1/members` | POST |
| 21 | `MemberService.Delete` | `Delete(uid) → Task(Of Boolean)` | Member | `/api/v1/members/{uid}` | DELETE |
| 22 | `MemberService.TotalMembers` | `TotalMembers() → Task(Of String)` | Member | `/api/v1/members/stats` | GET |
| 23 | `MemberService.GetLastUid` | `GetLastUid() → String` | Member | `/api/v1/members/latest` | GET |
| 24 | `MemberService.EditMember` | `EditMember(uid, member) → Task(Of Integer)` | Member | `/api/v1/members/{uid}` | PUT |
| 25 | `MemberService.GetMember` | `GetMember(uid) → ArrayList` | Member | `/api/v1/members/{uid}` | GET |
| 26 | `MemberService.GetMemberById` | `GetMemberById(memberId) → String` | Member | `/api/v1/members/{uid}/name` | GET |

### AuthorService (2 methods → Catalog Service)

| # | Original Method | Original Signature | New Service | New Endpoint | HTTP |
|---|----------------|-------------------|-------------|--------------|------|
| 27 | `AuthorService.GetAuthors` | `GetAuthors() → ArrayList` | Catalog | `/api/v1/catalog/authors` | GET |
| 28 | `AuthorService.AddAuthor` | `AddAuthor(author) → void (Async Sub)` | Catalog | `/api/v1/catalog/authors` | POST |

### DepartmentService (2 methods → Member Service)

| # | Original Method | Original Signature | New Service | New Endpoint | HTTP |
|---|----------------|-------------------|-------------|--------------|------|
| 29 | `DepartmentService.GetDept` | `GetDept() → ArrayList` | Member | `/api/v1/members/departments` | GET |
| 30 | `DepartmentService.AddDepatment` | `AddDepatment(dept) → void (Async Sub)` | Member | `/api/v1/members/departments` | POST |

---

### Traceability Summary

| Original Service | Methods | Target Service(s) | Methods Mapped |
|-----------------|---------|-------------------|----------------|
| AdminService | 7 | Identity & Access (6) + Academic Operations (1) | 7/7 ✅ |
| BookService | 12 | Catalog (8) + Circulation (4) | 12/12 ✅ |
| MemberService | 7 | Member (7) | 7/7 ✅ |
| AuthorService | 2 | Catalog (2) | 2/2 ✅ |
| DepartmentService | 2 | Member (2) | 2/2 ✅ |
| **Total** | **30** | **5 services** | **30/30 ✅** |

---

> **Previous:** [08 — Integration Patterns](./08-integration-patterns.md) | **Back to:** [README](./README.md)

*Generated by AI-Assisted API Design*
