# Data Models and Structures

## Table of Contents
- [Overview](#overview)
- [Domain Models](#domain-models)
- [Database Schema Models](#database-schema-models)
- [Data Transfer Objects](#data-transfer-objects)
- [UI Data Models](#ui-data-models)
- [Data Flow Patterns](#data-flow-patterns)

## Overview

The Carrel Library Management System uses a hybrid data modeling approach combining:
1. **Explicit Domain Models**: Strongly-typed VB.NET classes (Book)
2. **Dynamic Objects**: Runtime-typed objects using property indexer syntax
3. **ArrayList Collections**: Legacy VB.NET collection pattern for query results
4. **DataView Objects**: ADO.NET data structures for UI binding

### Data Modeling Characteristics

- **Option Strict: Off** - Allows implicit type conversions and late binding
- **Loose Typing**: Heavy use of Object type and dynamic property access
- **JSON Serialization**: Objects serialized to JSON for database trigger pattern
- **No ORM**: Direct ADO.NET with manual object construction

---

## Domain Models

### Book Class

**File:** `Class/Book.vb`  
**Purpose:** Data container for book catalog information  
**Type Safety:** Strongly typed

#### Structure

```vb
Public Class Book
    Public ISBN as String
    Public Title as String
    Public Author as String
    Public Publisher as String
    Public Edition As Integer
    Public Price As Integer
    Public Rack as String
End Class
```

#### Field Definitions

| Field | Type | Description | Constraints | Example |
|-------|------|-------------|-------------|---------|
| ISBN | String | International Standard Book Number | 10 characters (validated in UI) | "0123456789" |
| Title | String | Book title | Required | "Clean Code" |
| Author | String | Author name | Required | "Robert Martin" |
| Publisher | String | Publisher name | Optional | "Prentice Hall" |
| Edition | Integer | Edition number | Numeric | 1, 2, 3 |
| Price | Integer | Book price | Numeric (currency) | 499 |
| Rack | String | Physical shelf location | Alphanumeric | "A-23" |

#### Usage Pattern

```vb
' Creating a new book
Dim newBook As New Book With {
    .ISBN = "1234567890",
    .Title = "Sample Book",
    .Author = "John Doe",
    .Publisher = "ABC Publishers",
    .Edition = 1,
    .Price = 299,
    .Rack = "B-15"
}

' Converting to dynamic object for service call
Dim bookObject = New With {
    .ISBN = newBook.ISBN,
    .Title = newBook.Title,
    .Author = newBook.Author,
    .Publisher = newBook.Publisher,
    .Edition = newBook.Edition,
    .Price = newBook.Price,
    .Rack = newBook.Rack
}

Await BookService.AddBook(bookObject, 5)
```

#### Data Flow

```
UI Form Input (TextBoxes)
    ↓
Book Class Instance
    ↓
Anonymous Object / Dynamic Object
    ↓
JSON Serialization (Newtonsoft.Json)
    ↓
Database JSON Table
    ↓
Trigger → BOOK Table
```

---

## Database Schema Models

### BOOK Table Model

**Database Table:** BOOK  
**Primary Key:** ID (auto-increment)  
**Unique Key:** UID (generated unique identifier)

#### Inferred Schema

Based on service class queries, the BOOK table structure:

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| ID | INT | No | Auto-increment primary key |
| UID | VARCHAR | No | Unique identifier (e.g., "BK001") |
| ISBN | VARCHAR(10) | No | International Standard Book Number |
| TITLE | VARCHAR | No | Book title |
| AUTHOR | VARCHAR | No | Author name |
| PUBLISHER | VARCHAR | Yes | Publisher name |
| EDITION | INT | Yes | Edition number |
| PRICE | INT | Yes | Book price |
| RACK | VARCHAR | Yes | Shelf/rack location |
| AVAILABLE | BIT | No | Availability flag (1=available, 0=borrowed) |
| BORROWEDBY | VARCHAR | Yes | Member UID who borrowed the book |
| BORROWEDON | VARCHAR/DATE | Yes | Date book was borrowed |
| ADDEDON | VARCHAR/DATE | No | Date book was added to catalog |

#### Queries Revealing Schema

```sql
-- From BookService.GetBookById
SELECT * FROM BOOK WHERE UID = @BookID

-- From BookService.Borrowed
UPDATE Book SET BORROWEDBY = @MemberID, BORROWEDON = @NOW, AVAILABLE = 0 
WHERE UID = @BooKID

-- From BookService.Returned
UPDATE Book SET BORROWEDBY = @null, BORROWEDON = @null, AVAILABLE = 1  
WHERE UID = @BookID

-- From BookService.GetBooksBorrowed
SELECT UID, TITLE, BORROWEDON FROM BOOK WHERE BORROWEDBY = @memberID
```

---

### MEMBER Table Model

**Database Table:** MEMBER  
**Primary Key:** ID (auto-increment)  
**Unique Key:** UID (generated unique identifier)

#### Inferred Schema

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| ID | INT | No | Auto-increment primary key |
| UID | VARCHAR | No | Unique identifier (e.g., "MEM001") |
| FNAME | VARCHAR | No | First name |
| LNAME | VARCHAR | No | Last name |
| PHONE | VARCHAR(10) | No | Phone number |
| DEPT | VARCHAR | No | Department (foreign key to DEPT table) |
| SEM | INT | No | Current semester (1-6) |
| MAXBOOKS | INT | No | Maximum books allowed to borrow |
| DUES | DECIMAL | Yes | Outstanding dues/fines |
| ADDEDON | DATE | No | Registration date |

#### Member Lifecycle States

```
State 1: Active (SEM 1-5)
    ↓ ChangeSem operation
State 2: Final Semester (SEM = 6)
    ↓ ChangeSem operation
State 3: Removed (Deleted from table)
```

---

### ADMIN Table Model

**Database Table:** ADMIN  
**Primary Key:** ID (auto-increment)  
**Unique Key:** UID (generated unique identifier)

#### Inferred Schema

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| ID | INT | No | Auto-increment primary key |
| UID | VARCHAR | No | Unique identifier (e.g., "ADM001") |
| FNAME | VARCHAR | No | First name |
| LNAME | VARCHAR | No | Last name |
| PHONE | VARCHAR(10) | No | Phone number |
| PIN | INT | No | Authentication PIN (4-6 digits) |
| SECURITYQUESTION | VARCHAR | No | Security question for password recovery |
| ANSWER | VARCHAR | No | Answer to security question |
| ADDEDON | DATE | No | Registration date |

#### Authentication Model

```
QR Code Scan → Extracts: UID + First Name
    ↓
CheckUser(uid, name) → Validates UID/Name match
    ↓ (if valid)
PIN Entry by User
    ↓
MatchPin(uid, pin) → Validates PIN
    ↓ (if valid)
Authenticated Session
```

---

### AUTHOR Table Model

**Database Table:** AUTHOR  
**Primary Key:** ID (auto-increment)

#### Inferred Schema

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| ID | INT | No | Auto-increment primary key |
| AUTHORNAME | VARCHAR | No | Author name (unique) |

**Usage:** Master data table for author dropdown in book management

---

### DEPT Table Model

**Database Table:** DEPT  
**Primary Key:** ID (auto-increment)

#### Inferred Schema

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| ID | INT | No | Auto-increment primary key |
| DEPTNAME | VARCHAR | No | Department name (unique) |

**Usage:** Master data table for department dropdown in member management

---

### JSON Table Model

**Database Table:** JSON  
**Purpose:** Intermediate table for trigger-based insertions

#### Inferred Schema

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| ID | INT | No | Auto-increment primary key |
| CATEGORY | VARCHAR | No | Record type: 'BOOK', 'MEM', 'ADM' |
| DATA | TEXT/JSON | No | JSON serialized object data |
| NUMBER | INT | Yes | Quantity (used for books) |
| CREATEDON | TIMESTAMP | No | Record creation timestamp |

#### Trigger Pattern

```
Application Layer
    ↓
JSON Serialization (Newtonsoft.Json)
    ↓
INSERT INTO JSON (CATEGORY, DATA, NUMBER)
    ↓
Database Trigger (ON INSERT)
    ↓
Parse JSON
    ↓
INSERT INTO target table (BOOK/MEMBER/ADMIN)
    ↓
Generate UID
```

**Example JSON Data:**
```json
// Book insertion
{
  "ISBN": "1234567890",
  "Title": "Sample Book",
  "Author": "John Doe",
  "Publisher": "ABC",
  "Edition": 1,
  "Price": 299,
  "Rack": "A-12"
}

// Member insertion
{
  "FName": "Jane",
  "LName": "Smith",
  "Phone": "1234567890",
  "Dept": "Computer Science",
  "Sem": 1
}
```

---

## Data Transfer Objects

### Dynamic Object Patterns

The application uses VB.NET anonymous types and dynamic objects extensively.

#### Book DTO Pattern

```vb
' Creating anonymous object for book data
Dim bookData = New With {
    .ISBN = txtISBN.Text,
    .Title = txtTitle.Text,
    .Author = cmbAuthor.Text,
    .Publisher = txtPublisher.Text,
    .Edition = CInt(txtEdition.Text),
    .Price = CInt(txtPrice.Text),
    .Rack = txtRack.Text
}

' Passing to service (accepted as Object parameter)
Await BookService.AddBook(bookData, numberOfCopies)
```

#### Member DTO Pattern

```vb
Dim memberData = New With {
    .FName = txtFirstName.Text,
    .LName = txtLastName.Text,
    .Phone = txtPhone.Text,
    .Dept = cmbDepartment.Text,
    .Sem = CInt(cmbSemester.Text)
}

Await MemberService.AddMember(memberData)
```

#### Admin DTO Pattern

```vb
Dim adminData = New With {
    .FName = txtFirstName.Text,
    .LName = txtLastName.Text,
    .Phone = txtPhone.Text,
    .Pin = CInt(txtPin.Password),
    .SecurityQuestion = cmbSecurityQuestion.Text,
    .Answer = txtAnswer.Text
}

Await AdminService.AddAdmin(adminData)
```

---

### ArrayList Return Pattern

Service methods return ArrayList for multi-field data retrieval.

#### Book Details ArrayList

**Method:** `BookService.GetBookById(bookId)`

```vb
Dim data As ArrayList = BookService.GetBookById("BK001")

' Index-based access:
Dim isbn = data(0).ToString()        ' ISBN
Dim title = data(1).ToString()       ' TITLE
Dim author = data(2).ToString()      ' AUTHOR
Dim publisher = data(3).ToString()   ' PUBLISHER
Dim edition = data(4).ToString()     ' EDITION
Dim price = data(5).ToString()       ' PRICE
Dim rack = data(6).ToString()        ' RACK
Dim available = data(7).ToString()   ' AVAILABLE (1 or 0)
Dim borrowedBy = data(8).ToString()  ' BORROWEDBY (UID or empty)
Dim borrowedOn = data(9).ToString()  ' BORROWEDON (date or empty)
Dim addedOn = data(10).ToString()    ' ADDEDON (date)
```

**Risk:** No compile-time type safety; index errors possible at runtime

---

#### Member Details ArrayList

**Method:** `MemberService.GetMember(uid)`

```vb
Dim data As ArrayList = MemberService.GetMember("MEM001")

' Index-based access:
Dim fname = data(0).ToString()     ' FNAME
Dim lname = data(1).ToString()     ' LNAME
Dim phone = data(2).ToString()     ' PHONE
Dim dept = data(3).ToString()      ' DEPT
Dim sem = data(4).ToString()       ' SEM
Dim maxBooks = data(5).ToString()  ' MAXBOOKS
Dim dues = data(6).ToString()      ' DUES
```

---

#### Admin Details ArrayList

**Method:** `AdminService.GetAdmin(uid)`

```vb
Dim data As ArrayList = AdminService.GetAdmin("ADM001")

' Index-based access:
Dim fname = data(0).ToString()        ' FNAME
Dim lname = data(1).ToString()        ' LNAME
Dim phone = data(2).ToString()        ' PHONE
Dim pin = data(3).ToString()          ' PIN
Dim securityQ = data(4).ToString()    ' SECURITYQUESTION
Dim answer = data(5).ToString()       ' ANSWER
```

---

### DataView Pattern

**Method:** `BookService.GetBooksBorrowed(memberId)`

Returns `DataView` for binding to DataGrid controls.

```vb
Dim borrowedBooks As DataView = BookService.GetBooksBorrowed("MEM001")

' DataGrid binding in XAML:
' <DataGrid ItemsSource="{Binding BorrowedBooks}" />

' Columns available:
' - UID (Book unique ID)
' - TITLE (Book title)
' - BORROWEDON (Borrow date)
```

---

## UI Data Models

### Form Binding Models

#### BookForm Data Binding

```
TextBox Controls             Book Class Properties
────────────────            ───────────────────────
txtISBN.Text          →     Book.ISBN
txtTitle.Text         →     Book.Title
cmbAuthor.Text        →     Book.Author
txtPublisher.Text     →     Book.Publisher
txtEdition.Text       →     Book.Edition (Integer)
txtPrice.Text         →     Book.Price (Integer)
txtRack.Text          →     Book.Rack
```

**Validation Rules Applied:**
- ISBN: ISBNLength validation (10 characters)
- Title: NotEmpty validation
- Author: NotEmpty validation

---

#### MemberForm Data Binding

```
Control                      Member Property
───────────────             ──────────────────
txtFirstName.Text     →     Member.FName
txtLastName.Text      →     Member.LName
txtPhone.Text         →     Member.Phone
cmbDepartment.Text    →     Member.Dept
cmbSemester.Text      →     Member.Sem (Integer)
```

**Validation Rules Applied:**
- Phone: ISBNLength validation (10 digits)
- First Name: NotEmpty validation
- Last Name: NotEmpty validation

---

#### Login Data Model

**QR Code Data Structure:**

```
Format: "UID|FirstName"
Example: "ADM001|John"

Parsed Structure:
├── UID: String - Unique identifier
└── FirstName: String - First name for validation
```

**Login Flow Data:**
```vb
' Step 1: Scan QR code
Dim qrData As String = qrDecoder.ScanQr(frame)
Dim parts() As String = qrData.Split("|"c)
Dim uid = parts(0)
Dim name = parts(1)

' Step 2: Validate QR data
Dim isValid = adminService.CheckUser(uid, name)

' Step 3: PIN entry
Dim pin As Integer = CInt(txtPin.Password)

' Step 4: Authenticate
Dim authenticated = adminService.MatchPin(uid, pin)
```

---

## Data Flow Patterns

### Add Operation Data Flow

```
UI Form (XAML/WPF)
    ↓ [User Input]
TextBox/ComboBox Controls
    ↓ [Extract Values]
Anonymous Object / New With { }
    ↓ [Parameter]
Service Method (AddBook/AddMember/AddAdmin)
    ↓ [JSON Serialization]
Newtonsoft.Json.JsonConvert.SerializeObject(object)
    ↓ [SQL Parameter]
INSERT INTO JSON (CATEGORY, DATA, NUMBER)
    ↓ [Database Trigger]
Parse JSON + INSERT INTO target table
    ↓ [Generate UID]
Database Auto-generates Unique ID (UID)
    ↓ [Return]
UID returned to application
    ↓ [QR Generation]
QrGenerator.Generate(uid + "|" + name)
    ↓ [Display]
ID Card with QR Code
```

---

### Retrieve Operation Data Flow

```
UI Event (Button Click / Form Load)
    ↓ [UID Parameter]
Service Method (GetBookById/GetMember/GetAdmin)
    ↓ [SQL Query]
SELECT * FROM table WHERE UID = @UID
    ↓ [SqlDataReader]
reader.Read() - Read first row
    ↓ [ArrayList Construction]
data.Add(reader("Column").ToString())
    ↓ [Return ArrayList]
Service returns ArrayList
    ↓ [Index Access]
value = arrayList(index).ToString()
    ↓ [UI Update]
txtControl.Text = value
```

---

### Update Operation Data Flow

```
UI Form (Pre-filled with existing data)
    ↓ [Modify Values]
TextBox controls with edited values
    ↓ [Extract Values]
Anonymous Object with updated properties
    ↓ [Parameters]
Service Method (EditBooks/EditMember/EditAdmin)
    ↓ [SQL UPDATE]
UPDATE table SET columns = @values WHERE UID = @UID
    ↓ [Execute]
ExecuteNonQueryAsync()
    ↓ [Return]
Rows affected count (1 = success)
    ↓ [UI Feedback]
Success message or error handling
```

---

### Delete Operation Data Flow

```
UI (Delete Button Click)
    ↓ [UID Selection]
Selected record UID from DataGrid
    ↓ [Confirmation]
Delete confirmation dialog
    ↓ [Service Call]
Service.Delete(uid)
    ↓ [SQL DELETE]
DELETE FROM table WHERE UID = @UID
    ↓ [Execute]
ExecuteNonQueryAsync()
    ↓ [Return]
Boolean or Integer (success indicator)
    ↓ [UI Refresh]
Reload data grid / Close form
```

---

### Borrow/Return Book Data Flow

#### Borrow Flow
```
Scan Member QR → Get Member UID
    ↓
Scan Book QR → Get Book UID
    ↓
Validate Book Available (AVAILABLE = 1)
    ↓
BookService.Borrowed(bookUid, memberUid)
    ↓
UPDATE BOOK SET 
    BORROWEDBY = memberUid,
    BORROWEDON = CurrentDate,
    AVAILABLE = 0
    ↓
Sound notification (Scanner beep)
```

#### Return Flow
```
Scan Book QR → Get Book UID
    ↓
Validate Book is Borrowed (BORROWEDBY IS NOT NULL)
    ↓
BookService.Returned(bookUid)
    ↓
UPDATE BOOK SET 
    BORROWEDBY = NULL,
    BORROWEDON = NULL,
    AVAILABLE = 1
    ↓
Sound notification (Scanner beep)
```

---

## Data Type Mapping

### VB.NET to Database Type Mapping

| VB.NET Type | Database Type | Example Value | Notes |
|-------------|---------------|---------------|-------|
| String | VARCHAR/NVARCHAR | "Sample Text" | Default text type |
| Integer | INT | 42 | 32-bit integer |
| Boolean | BIT | 1 or 0 | Stored as numeric |
| Date/DateTime | DATE/DATETIME | "2025-02-25" | Often stored as VARCHAR |
| Decimal | DECIMAL(18,2) | 99.99 | For currency/dues |
| ArrayList | N/A | Collection | Application-level only |
| Object | JSON (TEXT) | {...} | Serialized for storage |
| DataView | RESULT SET | Tabular data | Query result binding |

---

### String Date Format Pattern

The application uses custom date formatting:

```vb
Format(DateTime.Now, "dd MMMM yyyy")
' Output: "25 February 2025"
```

**Storage:** Dates stored as VARCHAR strings, not DATE types
**Risk:** No database-level date validation or constraints
**Implication:** Sorting and date comparisons may not work correctly

---

## Related Documentation

- [Program Structure](program-structure.md)
- [API Reference](interfaces.md)
- [Database Schema](../specialized/database/schema-documentation.md)
- [Business Logic](../behavior/business-logic.md)
- [Dependencies](../architecture/dependencies.md)

---

*This data model documentation captures all data structures, flow patterns, and type mappings based on static code analysis. All inferred schemas are derived from SQL queries and service method implementations.*
