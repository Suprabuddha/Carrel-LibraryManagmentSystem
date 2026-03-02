# Data Models

> [← Back to README](../README.md) | [← Interfaces](./interfaces.md) | [API Reference →](./api-reference.md)

---

## 1. Application-Level Data Models

### 1.1 `Book` Class — `LibraryManagement/Class/Book.vb`

A plain data class representing a library book. Used for JSON serialization when adding books via the JSON intermediary table pattern.

```vb
Public Class Book
    Public ISBN As String
    Public Title As String
    Public Author As String
    Public Publisher As String
    Public Edition As Integer
    Public Price As Integer
    Public Rack As String
End Class
```

| Field | VB.NET Type | DB Column | DB Type | Notes |
|-------|------------|-----------|---------|-------|
| `ISBN` | `String` | `ISBN` | `NCHAR(10)` | 10-digit identifier, indexed |
| `Title` | `String` | `TITLE` | `NCHAR(50)` | Book title |
| `Author` | `String` | `AUTHOR` | `NCHAR(30)` | Author name |
| `Publisher` | `String` | `PUBLISHER` | `NCHAR(30)` | Publisher name |
| `Edition` | `Integer` | `EDITION` | `TINYINT` | Edition number |
| `Price` | `Integer` | `PRICE` | `INT` | Price in currency units |
| `Rack` | `String` | `RACK` | `NCHAR(5)` | Library rack location code |

> **Note:** The `Book` class maps only to a subset of the database `Book` table columns. Database-only fields include: `ID`, `UID` (computed), `AVAILABLE`, `QRPRINTED`, `BORROWEDBY`, `BORROWEDON`, `ADDEDON`.

---

### 1.2 `Admin` Class — `LibraryManagement/Login.xaml.vb` (line 168)

A minimal data class used for QR code JSON deserialization during the authentication flow.

```vb
Public Class Admin
    Public Uid As String
    Public FName As String
End Class
```

| Field | VB.NET Type | DB Column | DB Type | Notes |
|-------|------------|-----------|---------|-------|
| `Uid` | `String` | `UID` | Computed `NCHAR(7)` | Format: `ADM-XXX` |
| `FName` | `String` | `FNAME` | `NCHAR(20)` | Admin first name |

> **Note:** This class only represents 2 of the 8 database Admin table columns. Full admin data is accessed via `AdminService.GetAdmin()` which returns an `ArrayList`.

---

## 2. Database Table Schemas (see also: [Database Documentation](../specialized/sql-server/database-schema.md))

### 2.1 `Book` Table

| Column | Type | Constraints | Default | Description |
|--------|------|-------------|---------|-------------|
| `ID` | `INT` | NOT NULL | NEXT VALUE FOR BookSequence | Auto-generated sequence ID |
| `UID` | `NCHAR(12)` | Computed, NOT NULL | `'BOOK-' + RIGHT('0000000' + CAST(ID AS VARCHAR), 7)` | Unique ID: `BOOK-XXXXXXX` |
| `ISBN` | `NCHAR(10)` | NOT NULL | — | 10-digit ISBN (non-clustered index) |
| `TITLE` | `NCHAR(50)` | NOT NULL | — | Book title |
| `AUTHOR` | `NCHAR(30)` | NOT NULL | — | Author name |
| `PUBLISHER` | `NCHAR(30)` | NOT NULL | — | Publisher name |
| `EDITION` | `TINYINT` | NOT NULL | — | Edition number |
| `PRICE` | `INT` | NOT NULL | — | Price |
| `AVAILABLE` | `BIT` | NOT NULL | `1` | 1 = available, 0 = borrowed |
| `RACK` | `NCHAR(5)` | NOT NULL | — | Rack location |
| `QRPRINTED` | `BIT` | NOT NULL | `0` | QR card printed flag |
| `BORROWEDBY` | `NCHAR(9)` | NULL | `NULL` | Member UID who borrowed |
| `BORROWEDON` | `NCHAR(20)` | NULL | `NULL` | Borrow date string |
| `ADDEDON` | `NCHAR(20)` | NOT NULL | `FORMAT(GETDATE(), 'dd MMMM yyyy')` | Date added |

### 2.2 `Admin` Table

| Column | Type | Constraints | Default | Description |
|--------|------|-------------|---------|-------------|
| `ID` | `TINYINT` | NOT NULL | NEXT VALUE FOR AdminSequence | Auto-generated sequence ID |
| `UID` | `NCHAR(7)` | Computed, NOT NULL | `'ADM-' + RIGHT('000' + CAST(ID AS VARCHAR), 3)` | Unique ID: `ADM-XXX` |
| `FNAME` | `NCHAR(20)` | NOT NULL | — | First name |
| `LNAME` | `NCHAR(20)` | NOT NULL | — | Last name |
| `PHONE` | `NCHAR(10)` | NOT NULL | — | Phone number |
| `PIN` | `NCHAR(4)` | NOT NULL | — | 4-digit PIN (⚠️ plain text) |
| `SECURITYQUESTION` | `NCHAR(50)` | NOT NULL | — | Security question (⚠️ plain text) |
| `ANSWER` | `NCHAR(20)` | NOT NULL | — | Security answer (⚠️ plain text) |

### 2.3 `Member` Table

| Column | Type | Constraints | Default | Description |
|--------|------|-------------|---------|-------------|
| `ID` | `SMALLINT` | NOT NULL | NEXT VALUE FOR MemberSequence | Auto-generated sequence ID |
| `UID` | `NCHAR(9)` | Computed, NOT NULL | `'MEM-' + RIGHT('0000' + CAST(ID AS VARCHAR), 4)` | Unique ID: `MEM-XXXX` |
| `FNAME` | `NCHAR(20)` | NOT NULL | — | First name |
| `LNAME` | `NCHAR(20)` | NOT NULL | — | Last name |
| `PHONE` | `NCHAR(10)` | NOT NULL | — | Phone number |
| `DEPT` | `NCHAR(5)` | NOT NULL | — | Department code |
| `SEM` | `TINYINT` | NOT NULL | — | Current semester (1-6) |
| `MAXBOOKS` | `TINYINT` | NOT NULL | `2` | Max borrowable books |
| `DUES` | `INT` | NOT NULL | `0` | Outstanding dues |

### 2.4 `Author` Table

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `ID` | `INT` | IDENTITY(1,1), NOT NULL | Auto-increment ID |
| `NAME` | `NCHAR(30)` | NOT NULL | Author name |

### 2.5 `Dept` Table

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `ID` | `INT` | IDENTITY(1,1), NOT NULL | Auto-increment ID |
| `NAME` | `NCHAR(5)` | NOT NULL | Department code |

### 2.6 `JSON` Table (Intermediary)

| Column | Type | Constraints | Default | Description |
|--------|------|-------------|---------|-------------|
| `CATEGORY` | `NCHAR(10)` | NOT NULL | — | Entity type: `BOOK`, `MEM`, or `ADM` |
| `DATA` | `NVARCHAR(MAX)` | NOT NULL | — | JSON-serialized entity data |
| `NUMBER` | `INT` | NULL | `1` | Number of records to insert |

---

## 3. Entity Relationship Diagram

```
┌──────────────┐       ┌───────────────┐
│    Admin      │       │    Author     │
│──────────────│       │───────────────│
│ ID (PK, seq) │       │ ID (PK, auto) │
│ UID (computed)│       │ NAME          │
│ FNAME        │       └───────────────┘
│ LNAME        │              │
│ PHONE        │              │ referenced by name in
│ PIN          │              ▼
│ SECURITYQ    │       ┌───────────────┐       ┌──────────────┐
│ ANSWER       │       │    Book       │       │    Dept      │
└──────────────┘       │───────────────│       │──────────────│
       │               │ ID (PK, seq)  │       │ ID (PK, auto)│
       │ manages       │ UID (computed)│       │ NAME         │
       ▼               │ ISBN (indexed)│       └──────────────┘
┌──────────────┐       │ TITLE         │              │
│   Member     │       │ AUTHOR        │              │ referenced by
│──────────────│       │ PUBLISHER     │              │ name in
│ ID (PK, seq) │◄──────│ BORROWEDBY    │       ┌──────┘
│ UID (computed)│borrows│ BORROWEDON    │       │
│ FNAME        │       │ AVAILABLE     │       ▼
│ LNAME        │       │ EDITION       │  Member.DEPT
│ PHONE        │       │ PRICE         │
│ DEPT ────────┼───────│ RACK          │
│ SEM          │       │ QRPRINTED     │
│ MAXBOOKS     │       │ ADDEDON       │
│ DUES         │       └───────────────┘
└──────────────┘
                       ┌───────────────┐
                       │    JSON       │
                       │───────────────│
                       │ CATEGORY      │ ──► Trigger dispatches to
                       │ DATA (JSON)   │     Book, Admin, or Member
                       │ NUMBER        │
                       └───────────────┘
```

---

## 4. Data Transfer Patterns

| Pattern | Description | Used By |
|---------|-------------|---------|
| **ArrayList** | Untyped list of field values (positional access) | `GetAdmin`, `GetLastAdded`, `GetMember`, `GetBookById` |
| **Dynamic Object** | Late-bound object with dictionary-style field access | `EditAdmin`, `EditBooks`, `EditMember` |
| **JSON Serialization** | Object → JSON string → JSON table → trigger → target table | `AddAdmin`, `AddBook`, `AddMember` |
| **DataView** | ADO.NET DataTable default view for data binding | `GetBooksBorrowed` |
| **Scalar** | Single value (count, string) | `MatchPin`, `CheckUser`, `TotalBooks`, `GetMemberById` |

---

> [← Interfaces](./interfaces.md) | [API Reference →](./api-reference.md)

*Generated by ATX Comprehensive Codebase Analysis*
