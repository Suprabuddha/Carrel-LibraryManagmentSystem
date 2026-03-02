# Database Schema — SQL Server LocalDB (CARREL)

> [← Back to README](../../README.md) | [← Data Models](../../reference/data-models.md)

---

## 1. Database Overview

| Property | Value |
|----------|-------|
| **Database Name** | CARREL |
| **Engine** | SQL Server LocalDB (`(localdb)\MSSQLLocalDB`) |
| **Tables** | 6 (Book, Admin, Member, Author, Dept, JSON) |
| **Sequences** | 3 (BookSequence, AdminSequence, MemberSequence) |
| **Triggers** | 1 (AddData on JSON table) |
| **Indexes** | 1 non-clustered (BOOK_ISBN on Book.ISBN) + 3 clustered primary keys on UID |

---

## 2. Sequences

| Sequence | Type | Start | Min | Max | Cycle | Purpose |
|----------|------|-------|-----|-----|-------|---------|
| `BookSequence` | INT | 1 | 0 | 9,999,999 | YES | ~10M books capacity |
| `AdminSequence` | TINYINT | 1 | 0 | 255 | NO | Max 255 admins |
| `MemberSequence` | SMALLINT | 1 | 0 | 9,999 | YES | ~10K members with recycling |

**Source:** `Database/CARREL.sql`, lines 13-41

---

## 3. Tables

### 3.1 Book Table (lines 50-66)

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `ID` | INT | NOT NULL | Sequence | `NEXT VALUE FOR BookSequence` |
| `UID` | AS (computed) | NOT NULL | `'BOOK-' + RIGHT(CONVERT(VARCHAR(7), ID), 7)` | PERSISTED, UNIQUE, **PRIMARY KEY** |
| `ISBN` | NCHAR(10) | NOT NULL | — | Non-clustered index `BOOK_ISBN` |
| `TITLE` | NVARCHAR(MAX) | NOT NULL | — | |
| `AUTHOR` | NVARCHAR(MAX) | NOT NULL | — | Contains JSON array of authors |
| `PUBLISHER` | NVARCHAR(MAX) | NOT NULL | — | |
| `EDITION` | NVARCHAR(3) | NULL | — | |
| `PRICE` | SMALLINT | NOT NULL | — | |
| `AVAILABLE` | BIT | NOT NULL | `1` | 1=available, 0=borrowed |
| `RACK` | NVARCHAR(2) | NULL | — | |
| `QRPRINTED` | BIT | NOT NULL | `0` | QR card printed flag |
| `BORROWEDBY` | NVARCHAR(MAX) | NULL | NULL | Member UID who borrowed |
| `BORROWEDON` | NVARCHAR(MAX) | NULL | NULL | Borrow date string |
| `ADDEDON` | DATE | NOT NULL | `CONVERT(DATE, GETDATE(), 6)` | Date added |

### 3.2 Admin Table (lines 74-85)

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `ID` | TINYINT | NOT NULL | Sequence | `NEXT VALUE FOR AdminSequence` |
| `UID` | AS (computed) | NOT NULL | `'ADM-' + RIGHT('00' + CONVERT(VARCHAR(4), ID), 3)` | PERSISTED, UNIQUE, **PRIMARY KEY** |
| `FNAME` | NVARCHAR(MAX) | NOT NULL | — | |
| `LNAME` | NVARCHAR(MAX) | NULL | — | |
| `PHONE` | NCHAR(10) | NOT NULL | — | |
| `PIN` | NCHAR(4) | NOT NULL | — | ⚠️ Plain text storage |
| `SECURITYQUESTION` | NVARCHAR(MAX) | NOT NULL | — | ⚠️ Plain text |
| `ANSWER` | NVARCHAR(MAX) | NOT NULL | — | ⚠️ Plain text |

### 3.3 Member Table (lines 88-100)

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `ID` | SMALLINT | NOT NULL | Sequence | `NEXT VALUE FOR MemberSequence` |
| `UID` | AS (computed) | NOT NULL | `'MEM-' + RIGHT('000' + CONVERT(VARCHAR(4), ID), 4)` | PERSISTED, UNIQUE, **PRIMARY KEY** |
| `FNAME` | NVARCHAR(MAX) | NOT NULL | — | |
| `LNAME` | NVARCHAR(MAX) | NULL | — | |
| `PHONE` | NCHAR(10) | NOT NULL | — | |
| `DEPT` | NVARCHAR(5) | NOT NULL | — | Department code |
| `SEM` | TINYINT | NULL | — | Current semester (1-6) |
| `MAXBOOKS` | TINYINT | NOT NULL | `2` | Max borrowable books |
| `DUES` | NVARCHAR(MAX) | NULL | — | Outstanding dues |

### 3.4 Author Table (line 102-105)

| Column | Type | Nullable | Notes |
|--------|------|----------|-------|
| `ID` | INT | NOT NULL | IDENTITY(1,1) |
| `NAME` | NVARCHAR(MAX) | NOT NULL | Author name |

### 3.5 Dept Table (lines 68-71)

| Column | Type | Nullable | Notes |
|--------|------|----------|-------|
| `ID` | INT | NOT NULL | IDENTITY(1,1) |
| `NAME` | NVARCHAR(MAX) | NOT NULL | Department code |

### 3.6 JSON Table (lines 108-113) — Intermediary

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `CATEGORY` | NVARCHAR(4) | NOT NULL | — | `'BOOK'`, `'MEM'`, or `'ADM'` |
| `DATA` | NVARCHAR(MAX) | NOT NULL | — | JSON-serialized entity |
| `NUMBER` | SMALLINT | NULL | `1` | Record count (for batch book inserts) |

---

## 4. Trigger: AddData (`CARREL.sql`, lines 120-171)

**Type:** `AFTER INSERT` on `JSON` table

**Logic:**
```
1. Read CATEGORY, DATA, NUMBER from INSERTED
2. IF CATEGORY contains 'BOOK':
   - WHILE COUNT > 0:
     - Get NEXT VALUE FOR BookSequence
     - JSON_MODIFY to add ID to JSON
     - INSERT INTO Book using OPENJSON
     - Decrement count
3. IF CATEGORY contains 'MEM':
   - Get NEXT VALUE FOR MemberSequence
   - JSON_MODIFY to add ID
   - INSERT INTO Member using OPENJSON
4. IF CATEGORY contains 'ADM':
   - Get NEXT VALUE FOR AdminSequence
   - JSON_MODIFY to add ID
   - INSERT INTO Admin using OPENJSON
```

**Key Functions Used:**
- `JSON_MODIFY()` — Adds the sequence-generated ID to the JSON data
- `OPENJSON()` WITH schema — Parses JSON into a row set for INSERT
- `CHARINDEX()` — Checks category type
- `NEXT VALUE FOR` — Generates sequential IDs

---

## 5. Seed Data (`CARREL.sql`, lines 174-186)

### Authors (24 entries)
Mohana H.K, E Balaguruswamy, M Morris Mano, Chitra Ravi, B.G Prasanthi, Nethra H.S, Bharathi A, Soogamma T.Makal, Ashok N.Kamthane, R.P.Jain, Satyrs S.S, Shamkant B. Navathe, Ronald E Walpole, Lafore Robert, S.Ramesh, Abraham Silberschatz, Gurumit Singh, M.G.Venkateshmurthy, Forouzan, Billey E. Gillett, John C Martin, Dhamdhere, Behrouz A. Forouzan, Robert W Sebesta

### Departments (10 entries)
BA, BCA, B.Com, B.Sc, BHM, BBA, M.Com, MCA, M.Sc, MBA

### Test Admin
```json
{
  "FName": "TEST",
  "LName": "TEST",
  "Phone": "9876543210",
  "Pin": "0000",
  "SecurityQuestion": "First Phone number",
  "Answer": "1234567890"
}
```
Inserted via JSON table → trigger → Admin table. Default PIN: `0000`.

---

## 6. SQL Query Catalog (from Service Layer)

| Service | Method | SQL Operation | Table |
|---------|--------|--------------|-------|
| AdminService | MatchPin | `SELECT COUNT(*) WHERE UID=@UID AND PIN=@PIN` | Admin |
| AdminService | CheckUser | `SELECT COUNT(*) WHERE UID=@UID AND FName=@Name` | Admin |
| AdminService | GetAdmin | `SELECT * WHERE UID=@UID` | Admin |
| AdminService | AddAdmin | `INSERT INTO JSON CATEGORY='ADM'` | JSON→Admin |
| AdminService | EditAdmin | `UPDATE Admin SET ... WHERE UID=@UID` | Admin |
| AdminService | GetLastUid | `SELECT UID WHERE ID=(SELECT MAX(ID))` | Admin |
| AdminService | ChangeSem | `DELETE WHERE SEM=6; UPDATE SET SEM=SEM+1` | Member |
| BookService | AddBook | `INSERT INTO JSON CATEGORY='BOOK'` | JSON→Book |
| BookService | GetBooksBorrowed | `SELECT UID,TITLE,BORROWEDON WHERE BORROWEDBY=@ID` | Book |
| BookService | GetLastAdded | `SELECT * WHERE ID=(SELECT MAX(ID))` | Book |
| BookService | Returned | `UPDATE SET BORROWEDBY=NULL, AVAILABLE=1` | Book |
| BookService | Borrowed | `UPDATE SET BORROWEDBY=@MemberID, AVAILABLE=0` | Book |
| BookService | GetBookById | `SELECT * WHERE UID=@BookID` | Book |
| BookService | GetNumber | `SELECT COUNT(ISBN) WHERE ISBN=@ISBN` | Book |
| BookService | TotalBooks | `SELECT COUNT(*)` | Book |
| BookService | TotalBooksIssued | `SELECT COUNT(*) WHERE BORROWEDBY IS NOT NULL` | Book |
| BookService | GetAvailable | `SELECT COUNT(ISBN) WHERE ISBN=@ISBN AND AVAILABLE=1` | Book |
| BookService | EditBooks | `UPDATE SET ... WHERE ISBN=@ISBN` | Book |
| BookService | Delete | `DELETE WHERE UID=@UID` | Book |
| MemberService | AddMember | `INSERT INTO JSON CATEGORY='MEM'` | JSON→Member |
| MemberService | Delete | `DELETE WHERE UID=@UID` | Member |
| MemberService | TotalMembers | `SELECT COUNT(*)` | Member |
| MemberService | GetLastUid | `SELECT UID WHERE ID=(SELECT MAX(ID))` | Member |
| MemberService | EditMember | `UPDATE SET ... WHERE UID=@UID` | Member |
| MemberService | GetMember | `SELECT * WHERE UID=@UID` | Member |
| MemberService | GetMemberById | `SELECT FNAME WHERE UID=@MemberID` | Member |
| AuthorService | GetAuthors | `SELECT * FROM AUTHOR` | Author |
| AuthorService | AddAuthor | `INSERT INTO AUTHOR VALUES(@Author)` | Author |
| DepartmentService | GetDept | `SELECT * FROM DEPT` | Dept |
| DepartmentService | AddDepatment | `INSERT INTO DEPT VALUES(@DEPT)` | Dept |

---

> [← Data Models](../../reference/data-models.md) | [Back to README](../../README.md)

*Generated by ATX Comprehensive Codebase Analysis*
