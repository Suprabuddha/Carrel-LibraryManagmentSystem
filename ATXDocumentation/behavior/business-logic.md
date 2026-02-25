# Business Logic Documentation

## Table of Contents
- [Overview](#overview)
- [Library Management Domain](#library-management-domain)
- [Authentication and Security](#authentication-and-security)
- [Book Management Rules](#book-management-rules)
- [Member Management Rules](#member-management-rules)
- [Circulation Management](#circulation-management)
- [Administrative Operations](#administrative-operations)
- [Master Data Management](#master-data-management)
- [Business Constraints](#business-constraints)

## Overview

The Carrel Library Management System implements comprehensive business logic for managing an educational institution's library. The system enforces rules for book cataloging, member registration, borrowing/returning operations, and administrative controls through a QR code-based authentication and tracking mechanism.

### Core Business Domains

1. **Authentication Domain**: QR-based two-factor authentication for admin users
2. **Book Catalog Domain**: ISBN-based book management with multi-copy tracking
3. **Member Domain**: Student/member lifecycle management with semester tracking
4. **Circulation Domain**: Book borrowing and returning operations
5. **Administration Domain**: System administration and batch operations

---

## Library Management Domain

### Domain Concepts

#### Library Entities

**Book**
- Uniquely identified by system-generated UID (e.g., "BK001", "BK002")
- Cataloged by ISBN (10-digit identifier)
- Multiple physical copies can share the same ISBN
- Each physical copy has its own UID
- Tracks availability status (available/borrowed)

**Member**
- Students registered to use library services
- Uniquely identified by system-generated UID (e.g., "MEM001")
- Associated with a department and current semester
- Has borrowing limits (MaxBooks field)
- Can accumulate dues/fines

**Admin**
- Administrative users with system access
- Uniquely identified by system-generated UID (e.g., "ADM001")
- Authenticated via QR code + 4-digit PIN
- Can perform all system operations

---

### Business Entity Lifecycles

#### Book Lifecycle
```
State 1: Cataloged (Initial)
├─ ISBN assigned
├─ UID generated automatically
├─ Available = 1 (true)
├─ BorrowedBy = NULL
└─ BorrowedOn = NULL

State 2: Borrowed
├─ Available = 0 (false)
├─ BorrowedBy = Member UID
└─ BorrowedOn = Current Date

State 3: Returned → Back to State 1
├─ Available = 1 (true)
├─ BorrowedBy = NULL
└─ BorrowedOn = NULL

State 4: Removed
└─ Deleted from database
```

#### Member Lifecycle
```
State 1: Registered (Semester 1-5)
├─ UID generated
├─ ID card with QR generated
├─ MaxBooks assigned (default system value)
├─ Dues initialized to 0
└─ Can borrow books

State 2: Final Semester (Semester 6)
├─ Still active
├─ Can borrow books
└─ Flagged for graduation cleanup

State 3: Graduated/Removed
├─ Removed during semester rollover
└─ Cannot access system

State 4: Semester Updated (Annual)
├─ Semester incremented by 1
└─ Semester 6 members removed
```

---

## Authentication and Security

### QR-Based Two-Factor Authentication

#### Authentication Business Rules

**Rule AUTH-001: QR Code Format**
- QR codes must contain JSON structure with UID and FName
- Alternative format: "UID|FName" (pipe-delimited)
- Example: `{"UID":"ADM001","FName":"John"}` or `"ADM001|John"`

**Rule AUTH-002: Admin Card Validation**
- Only admin QR codes (containing "ADM") are accepted at login
- Member cards (containing "MEM") are rejected with error message
- Book QR codes are rejected at login

**Rule AUTH-003: Two-Step Verification**
```
Step 1: QR Scan Validation
├─ Extract UID and FirstName from QR
├─ Call AdminService.CheckUser(uid, firstname)
├─ Count matching records in ADMIN table
├─ If count = 1: Proceed to Step 2
└─ If count = 0: Display "Admin not found", retry scan

Step 2: PIN Validation
├─ User enters 4-digit PIN
├─ Call AdminService.MatchPin(uid, pin)
├─ Count matching records where UID and PIN match
├─ If count = 1: Authentication successful, open Dashboard
└─ If count = 0: Display "Wrong Pin!", clear PIN field
```

**Rule AUTH-004: PIN Requirements**
- PIN must be exactly 4 digits (no more, no less)
- Only numeric characters accepted (0-9)
- No alphabetic or special characters allowed
- PIN validation triggers automatically when 4th digit entered

**Rule AUTH-005: Login Session**
- No session timeout implemented
- User remains logged in until explicitly logging out
- Camera continuously runs after login (on Dashboard)
- QR scanning remains active throughout session

**Rule AUTH-006: Authentication Feedback**
- Successful QR scan: Scanner beep sound played
- Invalid admin: Background turns orange-red, 2-second delay
- Wrong PIN: Message box alert, PIN field cleared
- Visual feedback: PIN dots fill as digits entered

---

### Security Patterns

#### Database Authentication Pattern
```vb
' Step 1: Validate QR data exists in database
Function CheckUser(uid As String, name As String) As Integer
    ' SELECT COUNT(*) FROM ADMIN WHERE UID=@UID AND FName=@Name
    ' Returns: 1 if match found, 0 if not
End Function

' Step 2: Validate PIN matches for UID
Function MatchPin(uid As String, pin As Integer) As Integer
    ' SELECT COUNT(*) FROM ADMIN WHERE UID=@UID AND PIN=@PIN
    ' Returns: 1 if match found, 0 if not
End Function
```

**Security Strength:**
- ✅ Something you have (QR card)
- ✅ Something you know (PIN)
- ✅ Two separate validation steps

**Security Weaknesses:**
- ⚠️ PIN stored in plain text (not hashed)
- ⚠️ No brute force protection
- ⚠️ No failed login attempt tracking
- ⚠️ No account lockout mechanism
- ⚠️ No session timeout

---

## Book Management Rules

### Book Cataloging Rules

**Rule BOOK-001: ISBN Uniqueness**
- ISBN does not need to be unique in system
- Multiple physical copies can share same ISBN
- Each physical copy receives unique system UID
- UID is auto-generated by database trigger

**Rule BOOK-002: Book Addition Process**
```
1. User enters book details (ISBN, Title, Author, etc.)
2. User specifies number of copies to add
3. System creates anonymous object with book details
4. System serializes object to JSON
5. System inserts JSON into JSON table with count
6. Database trigger processes insertion:
   ├─ Parse JSON to extract book fields
   ├─ Loop for number of copies specified
   ├─ Generate unique UID for each copy
   └─ Insert into BOOK table (one row per copy)
7. All copies initially marked as Available = 1
```

**Rule BOOK-003: ISBN Validation**
- ISBN must be exactly 10 characters long
- Validation enforced at UI layer (ISBNLength validator)
- Validation occurs during data entry (immediate feedback)
- No database constraint on ISBN length

**Rule BOOK-004: Required Book Fields**
- ISBN: Required (10 digits)
- Title: Required (NotEmpty validation)
- Author: Required (NotEmpty validation)
- Publisher: Optional
- Edition: Optional (numeric)
- Price: Optional (numeric)
- Rack: Optional (shelf location code)

**Rule BOOK-005: Book Editing**
- Books edited by ISBN, not by UID
- Editing a book updates ALL copies with that ISBN
- Cannot edit individual book copies separately
- Updates affect: Title, Author, Publisher, Edition, Price, Rack
- Does NOT affect: UID, Available status, Borrowing information

**Example Impact:**
```
Scenario: 5 copies of ISBN "1234567890" exist
Action: Edit book with ISBN "1234567890"
Result: All 5 copies updated with new Title, Author, etc.
```

**Rule BOOK-006: Book Deletion**
- Books deleted by UID (individual copy)
- Deleting one copy does not affect other copies with same ISBN
- Can delete borrowed books (no constraint checking)
- Deletion is permanent (no soft delete)

---

### Book Search and Viewing Rules

**Rule BOOK-007: Book Lookup Methods**
1. **By UID**: Retrieve specific book copy details
   - Returns: Complete book details + borrowing status
2. **By ISBN**: Count copies with same ISBN
   - Returns: Total count of copies
3. **By ISBN + Available**: Count available copies
   - Returns: Count where ISBN matches AND Available = 1

**Rule BOOK-008: Book Availability Display**
```
Book Details View Shows:
├─ ISBN, Title, Author, Publisher, Edition, Price, Rack
├─ Availability Status (Available or Borrowed)
├─ If Borrowed:
│   ├─ Borrower UID
│   ├─ Borrower Name (looked up from MEMBER table)
│   └─ Date Borrowed
└─ Added On Date
```

**Rule BOOK-009: Last Added Book**
- System tracks most recently added book
- Query: `SELECT * FROM BOOK WHERE ID = (SELECT MAX(ID) FROM BOOK)`
- Returns details of single book copy (highest ID)
- Used for confirmation after adding books

---

## Member Management Rules

### Member Registration Rules

**Rule MEM-001: Member Registration Process**
```
1. User enters member details (first name, last name, phone, dept, semester)
2. System validates:
   ├─ First Name: Not empty
   ├─ Last Name: Not empty
   ├─ Phone: Exactly 10 digits
   ├─ Department: Must be selected from dropdown
   └─ Semester: Must be selected (1-6)
3. System creates anonymous object with member data
4. System serializes to JSON
5. System inserts into JSON table with category 'MEM'
6. Database trigger:
   ├─ Parses JSON
   ├─ Generates unique UID (e.g., "MEM001")
   ├─ Inserts into MEMBER table
   └─ Sets default values (MaxBooks, Dues=0)
7. System retrieves generated UID
8. System opens Card window to generate ID card with QR
```

**Rule MEM-002: Member ID Structure**
- UID format: "MEM" + numeric sequence (e.g., "MEM001", "MEM002")
- Auto-generated by database, not by application
- Unique across all members
- Never reused even after member deletion

**Rule MEM-003: Member Phone Validation**
- Phone must be exactly 10 digits
- Same validation rule as ISBN (ISBNLength validator)
- Only numeric characters allowed
- No formatting (no dashes, spaces, parentheses)

**Rule MEM-004: Department Assignment**
- Member must be assigned to exactly one department
- Department must exist in DEPT master table
- If new department entered, added to DEPT table first
- Department dropdown populated from DEPT table on form load

**Rule MEM-005: Semester Tracking**
- Semester range: 1 to 6 (hardcoded in system)
- New members typically start at semester 1
- Semester can be edited manually
- Semester auto-incremented during ChangeSem operation

---

### Member Lifecycle Rules

**Rule MEM-006: Member Editing**
- Members can be edited at any time
- Editable fields: First Name, Last Name, Phone, Department, Semester
- UID cannot be changed (immutable identifier)
- MaxBooks and Dues typically not editable via form

**Rule MEM-007: Member Deletion**
- Members can be deleted by UID
- No validation for outstanding borrowed books
- Deletion is immediate and permanent
- No cascading delete (borrowed books remain in system)

**Security Risk:** Deleting member with borrowed books creates orphaned records

---

### Semester Management Rules

**Rule MEM-008: Semester Change Operation (ChangeSem)**
```
Operation: AdminService.ChangeSem()
Executes:
1. DELETE FROM MEMBER WHERE SEM = 6
   ├─ Removes all 6th semester students
   └─ Simulates graduation
2. UPDATE MEMBER SET SEM = SEM + 1 WHERE SEM > 0
   ├─ Increments semester for all remaining members
   └─ Semester 1 → 2, Semester 2 → 3, etc.

Result:
├─ Semester 5 students → Semester 6 (final semester)
├─ Semester 6 students → Removed from system
└─ All other students → Next semester
```

**Rule MEM-009: Semester Change Timing**
- Triggered manually by admin via ChangeSemDialog
- Typically performed at end of academic year
- No automatic scheduling
- No rollback mechanism
- Permanent operation

**Rule MEM-010: Semester Constraints**
- Hardcoded maximum: 6 semesters
- Can be customized by modifying query in AdminService.ChangeSem
- Comment in code shows how to change max semester
- No configuration file setting for this value

---

### Member Borrowing Limits

**Rule MEM-011: MaxBooks Limit**
- Each member has MaxBooks field (maximum books allowed)
- Default value set by database during member creation
- **NOT ENFORCED** by application code
- Member can borrow beyond limit (no checking in BookService.Borrowed)

**Implementation Gap:** MaxBooks limit exists in data model but not enforced in business logic

---

## Circulation Management

### Book Borrowing Rules

**Rule CIRC-001: Borrowing Prerequisites**
```
Required Conditions:
├─ Book must exist (valid UID)
├─ Book must be available (Available = 1)
├─ Member must exist (valid UID)
└─ No validation for:
    ├─ Member borrowing limit (MaxBooks)
    ├─ Outstanding dues
    └─ Suspended members
```

**Rule CIRC-002: Borrowing Process**
```
1. Scan book QR code → Extract book UID
2. Scan member QR code → Extract member UID
3. Validate book availability:
   ├─ Query BOOK table for book UID
   ├─ Check Available = 1
   └─ If not available: Show error
4. Execute borrow operation:
   ├─ Call BookService.Borrowed(bookUid, memberUid)
   ├─ UPDATE BOOK SET:
   │   ├─ BORROWEDBY = memberUid
   │   ├─ BORROWEDON = current date (format: "dd MMMM yyyy")
   │   └─ AVAILABLE = 0
   └─ Play scanner beep sound
5. Update UI to show borrowed status
```

**Rule CIRC-003: Date Format for Borrowing**
- Date stored as VARCHAR string, not DATE type
- Format: "dd MMMM yyyy" (e.g., "25 February 2025")
- Created using: `Format(DateTime.Now, "dd MMMM yyyy")`
- **Risk:** String dates cannot be used for date arithmetic

**Rule CIRC-004: Borrow Date Validation**
- No validation of borrow date
- No future date checking
- No due date calculation
- No automatic due date field

---

### Book Returning Rules

**Rule CIRC-005: Returning Prerequisites**
```
Required Conditions:
├─ Book must exist (valid UID)
├─ Book must be borrowed (BorrowedBy IS NOT NULL)
└─ No validation for:
    ├─ Returning to correct member
    ├─ Overdue status
    ├─ Fine calculation
    └─ Book condition
```

**Rule CIRC-006: Returning Process**
```
1. Scan book QR code → Extract book UID
2. Validate book is borrowed:
   ├─ Query BOOK table
   └─ Check BorrowedBy IS NOT NULL
3. Execute return operation:
   ├─ Call BookService.Returned(bookUid)
   ├─ UPDATE BOOK SET:
   │   ├─ BORROWEDBY = NULL
   │   ├─ BORROWEDON = NULL
   │   └─ AVAILABLE = 1
   └─ Play scanner beep sound
4. Update UI to show available status
```

**Rule CIRC-007: Return Validation**
- System does NOT verify who is returning the book
- Any admin can return any book
- No member verification required during return
- No fine calculation or dues update

---

### Circulation Queries

**Rule CIRC-008: Books Borrowed by Member**
```
Query: BookService.GetBooksBorrowed(memberId)
Returns: DataView with columns:
├─ UID (Book UID)
├─ TITLE (Book title)
└─ BORROWEDON (Borrow date string)

Displayed in: MemberPopup dialog (member details)
```

**Rule CIRC-009: Total Books Issued**
```
Query: BookService.TotalBooksIssued()
Returns: Count of books where BORROWEDBY IS NOT NULL
Displayed on: Dashboard statistics card
```

---

## Administrative Operations

### Admin Management Rules

**Rule ADMIN-001: Admin Registration**
```
Process:
1. Enter admin details (first name, last name, phone)
2. Set 4-digit PIN
3. Choose security question and answer
4. System creates JSON object
5. Insert via JSON trigger → ADMIN table
6. Generate unique UID (e.g., "ADM001")
7. Create ID card with QR code containing:
   Format: {"UID":"ADM001","FName":"John"}
8. Print ID card for admin
```

**Rule ADMIN-002: Admin PIN Requirements**
- Must be 4-digit numeric value
- Stored as INTEGER in database
- **Security Issue:** Stored in plain text (not hashed)
- No PIN complexity requirements
- No PIN history checking

**Rule ADMIN-003: Security Question**
- Required during admin registration
- Used for password recovery (not implemented in UI)
- Security question and answer stored in plain text
- No interface for password recovery in current system

**Rule ADMIN-004: Admin Editing**
- Admins can edit their own or other admin details
- Editable: First Name, Last Name, Phone, PIN, Security Q&A
- UID cannot be changed
- No audit trail of changes

---

### Dashboard Statistics

**Rule ADMIN-005: Dashboard Metrics**
```
Dashboard displays three key metrics:
1. Total Books: COUNT(*) FROM BOOK
   ├─ Includes all books (available and borrowed)
   └─ Updated on Dashboard load and dialog close

2. Total Books Issued: COUNT(*) FROM BOOK WHERE BORROWEDBY IS NOT NULL
   ├─ Count of currently borrowed books
   └─ Updated on Dashboard load and dialog close

3. Total Members: COUNT(*) FROM MEMBER
   ├─ Count of registered members
   └─ Updated on Dashboard load and dialog close

Update Triggers:
├─ Dashboard load
├─ MemberPopup close
├─ MemberForm close
├─ BookForm close
└─ ViewBook close
```

---

### QR Scanning Behavior on Dashboard

**Rule ADMIN-006: Context-Aware QR Scanning**
```
Dashboard QR Scanning Logic:

IF MemberPopupDialog is open:
├─ IF QR contains "BOOK":
│   ├─ Check if book in member's borrowed list
│   ├─ If yes: Return book (Returned operation)
│   ├─ If no: Borrow book (Borrowed operation)
│   └─ Refresh member details
├─ IF QR contains "MEM":
│   └─ Close MemberPopup (switch to different member)
└─ ELSE: Error message

ELSE IF AdminPopupDialog is open:
├─ IF QR contains "ADM":
│   └─ Close Dashboard (logout functionality)
└─ ELSE: Ignore

ELSE IF ViewBookDialog is open:
├─ IF QR contains "BOOK":
│   └─ Close ViewBook and reload with new book
└─ ELSE: Ignore

ELSE (No dialog open):
├─ IF QR contains "MEM":
│   └─ Open MemberPopup with member details
├─ IF QR contains "ADM":
│   └─ Open AdminPopup with admin details
└─ IF QR contains "BOOK":
    └─ Open ViewBook with book details
```

**Rule ADMIN-007: Continuous Camera Operation**
- Camera runs continuously on Dashboard
- QR scan timer ticks every 0.2 seconds
- Scans for QR codes 5 times per second
- Stops only when dialog opens or dashboard closes
- Auto-restarts when dialogs close

---

## Master Data Management

### Author Management

**Rule MASTER-001: Author Addition**
- Authors added dynamically when entering book details
- If author not in dropdown, user can type new author name
- System checks if author exists in AUTHOR table
- If not exists: `AuthorService.AddAuthor(authorName)` called
- Author dropdown refreshed to include new author

**Rule MASTER-002: Author Dropdown Population**
- Authors dropdown populated on BookForm load
- Query: `SELECT * FROM AUTHOR`
- Returns all author names in ascending order
- Dropdown allows custom text entry (editable combo box)

---

### Department Management

**Rule MASTER-003: Department Addition**
- Departments added dynamically when registering members
- If department not in dropdown, user can type new department
- System checks if department exists in DEPT table
- If not exists: `DepartmentService.AddDepatment(deptName)` called
- Department dropdown refreshed

**Rule MASTER-004: Department Dropdown Population**
- Department dropdown populated on MemberForm load
- Query: `SELECT * FROM DEPT`
- Returns all department names
- Dropdown allows custom text entry

---

## Business Constraints

### Hard Constraints (Enforced)

**Constraint HARD-001: ISBN Length**
- Enforced by: UI validation (ISBNLength validator)
- Rule: Must be exactly 10 characters
- Feedback: Immediate validation error on form

**Constraint HARD-002: Phone Length**
- Enforced by: UI validation (ISBNLength validator)
- Rule: Must be exactly 10 digits
- Feedback: Immediate validation error on form

**Constraint HARD-003: Required Fields**
- Enforced by: UI validation (NotEmpty validator)
- Fields: Book Title, Book Author, Member First Name, Member Last Name
- Feedback: Cannot submit form with empty required fields

**Constraint HARD-004: PIN Length**
- Enforced by: UI logic (text changed event)
- Rule: Exactly 4 digits
- Feedback: Automatic PIN validation when 4th digit entered

**Constraint HARD-005: Numeric PIN**
- Enforced by: UI input validation (PreviewTextInput event)
- Rule: Only digits 0-9 allowed
- Feedback: Non-numeric characters rejected during input

---

### Soft Constraints (Not Enforced)

**Constraint SOFT-001: MaxBooks Limit**
- Exists in database schema
- **NOT enforced** during borrowing
- Members can exceed borrowing limit
- **Business Rule Gap**

**Constraint SOFT-002: Outstanding Dues**
- Dues field exists in MEMBER table
- **NOT checked** before allowing borrowing
- No dues calculation implemented
- No fine management system

**Constraint SOFT-003: Member With Borrowed Books**
- Members with borrowed books can be deleted
- No constraint checking before deletion
- Creates orphaned book records (BorrowedBy references deleted member)
- **Data Integrity Risk**

**Constraint SOFT-004: Overdue Books**
- No due date tracking
- No overdue calculation
- No overdue notifications
- **Missing Feature**

**Constraint SOFT-005: Book Condition Tracking**
- No book condition field
- No damage tracking
- No lost book handling
- **Missing Feature**

**Constraint SOFT-006: Borrowing History**
- No audit trail of past borrows/returns
- Only current borrowed status tracked
- Cannot see member's borrowing history
- **Missing Feature**

---

### Database-Level Constraints

**Constraint DB-001: Unique Identifiers (Assumed)**
- UIDs (UID field) expected to be unique
- Enforced by database (assumed UNIQUE constraint or primary key)
- Auto-generated by database triggers
- Not validated at application level

**Constraint DB-002: Foreign Key Relationships (Assumed)**
```
Expected but not confirmed in code:
├─ BOOK.BORROWEDBY → MEMBER.UID (foreign key)
├─ MEMBER.DEPT → DEPT.DEPTNAME (foreign key)
└─ BOOK.AUTHOR → AUTHOR.AUTHORNAME (foreign key)

Note: Foreign keys not visible in service layer code
Database schema definition needed for confirmation
```

---

### Implicit Business Rules (Inferred from Code)

**Rule IMPLICIT-001: Single Concurrent Session**
- No evidence of multi-user session management
- LocalDB connection string suggests single-user mode
- No session locking or collision handling

**Rule IMPLICIT-002: Admin-Only Operations**
- All operations require admin authentication
- No member self-service interface
- Members cannot view their own records without admin

**Rule IMPLICIT-003: No Reservation System**
- Cannot reserve books
- No waiting list for borrowed books
- First-come, first-served basis

**Rule IMPLICIT-004: No Book Categories/Genres**
- Books not categorized beyond ISBN
- No genre, subject, or classification system
- Search relies on ISBN, title, or author only

---

## Related Documentation

- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
- [API Reference](../reference/interfaces.md)
- [Data Models](../reference/data-models.md)

---

*This business logic documentation captures all business rules, constraints, and domain logic extracted through static code analysis without executing the application.*
