# 07 — Database Strategy

> Carrel Library Management System — Database Decomposition and Migration

---

## 1. Table-to-Service Assignment

| Monolith Table | Target Service | Target Schema | Action |
|---------------|---------------|---------------|--------|
| **Book** | Catalog Service | `catalog.books` | Migrate (catalog fields); availability fields synced from Circulation |
| **Author** | Catalog Service | `catalog.authors` | Migrate directly |
| **Admin** | Identity & Access Service | `identity.admins` | Migrate with PIN hashing transformation |
| **Member** | Member Service | `member.members` | Migrate with FK constraint addition |
| **Dept** | Member Service | `member.departments` | Migrate directly |
| **JSON** | ❌ **ELIMINATED** | — | JSON intermediary table and AddData trigger removed entirely |

### New Tables (Not in Monolith)

| Table | Service | Purpose |
|-------|---------|---------|
| `identity.sessions` | Identity & Access | JWT session tracking |
| `identity.audit_log` | Identity & Access | Admin action audit trail |
| `circulation.circulation_records` | Circulation | Borrow/return history (replaces Book.BORROWEDBY overwrite pattern) |
| `academic.semester_operations` | Academic Operations | Semester change saga audit |

---

## 2. Database Engine per Service

| Service | Engine | Justification |
|---------|--------|--------------|
| Catalog Service | PostgreSQL 15+ | Relational data with rich querying (ISBN lookups, statistics) |
| Circulation Service | PostgreSQL 15+ | Transactional borrow/return with unique constraints |
| Member Service | PostgreSQL 15+ | Relational with FK constraints (Member→Dept) |
| Identity & Access Service | PostgreSQL 15+ | Security-sensitive data with encryption support |
| Academic Operations Service | PostgreSQL 15+ | Light usage, primarily audit trail |

**Rationale:** PostgreSQL chosen uniformly for operational simplicity, strong constraint support, JSON capabilities for audit logs, and AWS RDS compatibility.

---

## 3. JSON Intermediary Pattern Elimination

### Original Pattern
```
App → Serialize entity to JSON → INSERT INTO JSON table → AFTER INSERT trigger → OPENJSON → INSERT INTO target table
```

### New Pattern
```
App → Create entity object → EF Core DbContext.Add() → Direct INSERT INTO target table
```

### What Changes
- **JSON table:** Dropped entirely
- **AddData trigger:** Dropped entirely
- **OPENJSON parsing:** Eliminated
- **BookSequence/AdminSequence/MemberSequence:** Replaced with UUID generation
- **Batch book insertion:** Application loop replaces trigger loop (create N book entities in a transaction)

---

## 4. ID Strategy Migration

| Original | New | Migration |
|----------|-----|-----------|
| BookSequence (INT, 1-9,999,999) → computed BOOK-XXXXXXX | UUID v4 + application-generated BOOK-XXXXXXX UID | UID format preserved for backward compatibility; UUID is internal PK |
| AdminSequence (TINYINT, 1-255) → computed ADM-XXX | UUID v4 + application-generated ADM-XXX UID | UID format preserved |
| MemberSequence (SMALLINT, 1-9,999) → computed MEM-XXXX | UUID v4 + application-generated MEM-XXXX UID | UID format preserved |
| Author/Dept IDENTITY(1,1) | UUID v4 | Internal IDs, no format preservation needed |

**UID Generation:** Application-level service generates UIDs using a thread-safe counter or database sequence, maintaining the BOOK-XXXXXXX/ADM-XXX/MEM-XXXX format for QR code compatibility.

---

## 5. Security Transformations

| Field | Original | New | Transformation |
|-------|----------|-----|----------------|
| Admin.PIN | NCHAR(4) plain text | VARCHAR(128) bcrypt hash | `bcrypt.hash(pin, saltRounds=12)` during migration |
| Admin.ANSWER | NVARCHAR(MAX) plain text | VARCHAR(128) bcrypt hash | `bcrypt.hash(answer.toLowerCase(), saltRounds=12)` |
| Admin.PHONE | NCHAR(10) plain text | CHAR(10) + application-level encryption | Encrypt via AWS KMS at application layer |
| Member.PHONE | NCHAR(10) plain text | CHAR(10) + application-level encryption | Encrypt via AWS KMS |
| Connection | Encrypt=False | TLS required | PostgreSQL SSL mode=require |
| Database transport | TrustServerCertificate=True | Proper certificate validation | RDS CA certificate bundle |

---

## 6. Data Consistency Strategy

### Within a Service: Strong Consistency
Each service owns its database exclusively. All operations within a service boundary use database transactions (ACID).

### Cross-Service: Eventual Consistency
Domain events propagate state changes between services asynchronously. Brief windows of inconsistency are acceptable for:
- Catalog availability cache (updated via BookBorrowed/BookReturned events)
- Statistics counts (refreshed on page load)

### Saga Pattern: Semester Change
The only operation requiring cross-service coordination:

```
Academic Operations → publishes SemesterChanged
  → Member Service: DELETE SEM=6, INCREMENT SEM>0 (within single transaction)
    → publishes MemberGraduated events
      → Circulation Service: RETURN active borrows (eventual)
  → confirms SemesterChangeCompleted back to Academic Operations
```

**Compensating Transaction:** If Member Service fails mid-operation, it rolls back its transaction and publishes SemesterChangeFailed. Academic Operations marks the operation as FAILED.

---

## 7. Shared Reference Data Strategy

| Reference Data | Owner Service | Consumers | Strategy |
|---------------|--------------|-----------|----------|
| **Authors** | Catalog Service | BookForm (front-end only) | Catalog-owned; front-end fetches author list directly from Catalog API. No other service needs author data. |
| **Departments** | Member Service | MemberForm (front-end only) | Member-owned; front-end fetches department list directly from Member API. No other service needs department data. |

**Decision:** No data replication needed for reference data. Both Author and Department lists are consumed only by the front-end for form dropdowns, not by other microservices.

---

## 8. Data Migration Approach per Service

### 8.1 Catalog Service Migration
```sql
-- From SQL Server CARREL.dbo.Book → PostgreSQL catalog.books
INSERT INTO catalog.books (uid, isbn, title, author, publisher, edition, price, rack, qr_printed, added_on, available, borrowed_by, borrowed_on)
SELECT UID, ISBN, TITLE, AUTHOR, PUBLISHER, CAST(EDITION AS SMALLINT), PRICE, RACK, QRPRINTED, ADDEDON, AVAILABLE, BORROWEDBY, BORROWEDON
FROM [CARREL].dbo.Book;

-- From SQL Server CARREL.dbo.Author → PostgreSQL catalog.authors
INSERT INTO catalog.authors (name)
SELECT NAME FROM [CARREL].dbo.Author;
```

### 8.2 Identity & Access Migration
```
For each admin in CARREL.dbo.Admin:
  1. Generate UUID
  2. pin_hash = bcrypt.hash(admin.PIN, 12)
  3. answer_hash = bcrypt.hash(admin.ANSWER.toLowerCase(), 12)
  4. INSERT INTO identity.admins with hashed values
  5. Set role = 'ADMIN' (default), failed_attempts = 0
```

### 8.3 Member Service Migration
```sql
-- First migrate departments
INSERT INTO member.departments (name)
SELECT DISTINCT NAME FROM [CARREL].dbo.Dept;

-- Then migrate members with FK lookup
INSERT INTO member.members (uid, first_name, last_name, phone, dept_id, semester, max_books, dues)
SELECT m.UID, m.FNAME, m.LNAME, m.PHONE, d.id, m.SEM, m.MAXBOOKS, COALESCE(CAST(m.DUES AS INTEGER), 0)
FROM [CARREL].dbo.Member m
JOIN member.departments d ON d.name = m.DEPT;
```

### 8.4 Circulation Service Migration
```sql
-- Create active circulation records from current borrow state
INSERT INTO circulation.circulation_records (book_uid, member_uid, book_title, borrowed_on, status)
SELECT b.UID, b.BORROWEDBY, b.TITLE, CAST(b.BORROWEDON AS DATE), 'ACTIVE'
FROM [CARREL].dbo.Book b
WHERE b.BORROWEDBY IS NOT NULL;
```

---

## 9. Constraints Added (Missing from Original)

| Constraint | Table | Purpose | Original State |
|-----------|-------|---------|----------------|
| CHECK (semester BETWEEN 1 AND 6) | member.members | Enforce valid semester | No constraint |
| CHECK (price > 0) | catalog.books | Enforce positive price | No constraint |
| CHECK (max_books > 0) | member.members | Enforce positive limit | No constraint |
| CHECK (dues >= 0) | member.members | Enforce non-negative dues | No constraint |
| FK member.dept_id → departments.id | member.members | Enforce valid department | No FK (name reference only) |
| UNIQUE idx_circ_active_book | circulation.records | Prevent double-borrow | No constraint |
| CHECK (isbn ~ '^\d{10}$') | catalog.books | Enforce ISBN format | Client-side only |

---

> **Previous:** [06 — Strangler Fig Plan](./06-strangler-fig-plan.md) | **Next:** [08 — Integration Patterns](./08-integration-patterns.md)

*Generated by AI-Assisted Database Strategy*
