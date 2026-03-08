# 01 — Event Storming Results

> Carrel Library Management System — AI-Assisted Event Storming

---

## 1. Domain Events Catalog

Domain events represent significant state changes in the system. Named using the **[Entity][PastTenseVerb]** convention.

### 1.1 Book Domain Events

| # | Event Name | Description | Source Component | Data Payload | Downstream Effects |
|---|-----------|-------------|------------------|--------------|-------------------|
| E1 | **BookAdded** | A new book (or batch of copies) was added to the catalog | BookService.AddBook | ISBN, Title, Author, Publisher, Edition, Price, Rack, UID, NumberOfCopies | Statistics refresh, QR generation available |
| E2 | **BookEdited** | Book details were updated (all copies by ISBN) | BookService.EditBooks | ISBN, Title, Author, Publisher, Edition, Price, Rack | Catalog view refresh |
| E3 | **BookDeleted** | A single book copy was removed from the catalog | BookService.Delete | BookUID | Statistics refresh, Circulation cleanup |
| E4 | **BookBorrowed** | A book was checked out to a member | BookService.Borrowed | BookUID, MemberUID, BorrowedOn | AVAILABLE=0, Statistics update |
| E5 | **BookReturned** | A borrowed book was returned | BookService.Returned | BookUID | AVAILABLE=1, BORROWEDBY=NULL, Statistics update |
| E6 | **BookQrPrinted** | A QR card was generated/printed for a book | QrGenerator.Generate | BookUID | QRPRINTED flag update |

### 1.2 Member Domain Events

| # | Event Name | Description | Source Component | Data Payload | Downstream Effects |
|---|-----------|-------------|------------------|--------------|-------------------|
| E7 | **MemberAdded** | A new library member was registered | MemberService.AddMember | FName, LName, Phone, Dept, Sem, UID | Statistics refresh, QR available |
| E8 | **MemberEdited** | Member details were updated | MemberService.EditMember | UID, FName, LName, Phone, Dept, Sem | Member view refresh |
| E9 | **MemberDeleted** | A member was removed from the system | MemberService.Delete | MemberUID | Circulation cleanup, Statistics refresh |
| E10 | **MemberSemesterIncremented** | A member's semester was advanced by 1 | AdminService.ChangeSem (UPDATE) | MemberUID, OldSem, NewSem | Member data updated |
| E11 | **MemberGraduated** | A semester-6 member was removed during semester change | AdminService.ChangeSem (DELETE) | MemberUID | Circulation cleanup |

### 1.3 Admin Domain Events

| # | Event Name | Description | Source Component | Data Payload | Downstream Effects |
|---|-----------|-------------|------------------|--------------|-------------------|
| E12 | **AdminAdded** | A new admin account was created | AdminService.AddAdmin | UID, FName, LName, Phone | QR card generation available |
| E13 | **AdminEdited** | Admin profile was updated | AdminService.EditAdmin | UID, FName, LName, Phone, PIN_changed | Profile refresh |
| E14 | **AdminAuthenticated** | An admin successfully logged in via QR + PIN | AdminService.CheckUser + MatchPin | AdminUID, FName, Timestamp | Session started, DashBoard opened |
| E15 | **AdminAuthenticationFailed** | A login attempt was rejected | Login.QrScanned / TxtPIN_TextChanged | AdminUID (if known), FailureReason, Timestamp | Error message displayed |

### 1.4 Reference Data Events

| # | Event Name | Description | Source Component | Data Payload | Downstream Effects |
|---|-----------|-------------|------------------|--------------|-------------------|
| E16 | **AuthorAdded** | A new author was added to the catalog | AuthorService.AddAuthor | AuthorName | Author dropdown refresh |
| E17 | **DepartmentAdded** | A new department was added | DepartmentService.AddDepatment | DeptName | Department dropdown refresh |

### 1.5 System / Temporal Events

| # | Event Name | Description | Source Component | Data Payload | Downstream Effects |
|---|-----------|-------------|------------------|--------------|-------------------|
| E18 | **SemesterChanged** | The academic semester was advanced system-wide | AdminService.ChangeSem | MembersDeleted, MembersIncremented, TriggeredBy | Member deletion (SEM=6), Member increment (SEM>0) |
| E19 | **ApplicationStarted** | The application was launched | StartUp.xaml.vb | Timestamp | Database warmup, Login screen shown |
| E20 | **SessionStarted** | An admin session began after authentication | Login → DashBoard | AdminUID, Timestamp | DashBoard active, camera started |
| E21 | **SessionEnded** | The admin session was terminated | DashBoard (admin QR while AdminPopup open) | AdminUID, Timestamp | Application closed |
| E22 | **QrCodeScanned** | A QR code was decoded by the scanner | QrDecoder.ScanQr | QrContent, QrType (ADM/MEM/BOOK), Context | Context-sensitive routing |

---

## 2. Commands Catalog

Commands represent user intentions that trigger domain events. Named using the **[Verb][Entity]** imperative convention.

### 2.1 Book Commands

| # | Command | Description | Actor | Input Parameters | Validation Rules | Produces Event(s) | Service Method |
|---|---------|-------------|-------|------------------|------------------|--------------------|----------------|
| C1 | **AddBook** | Add one or more copies of a book | Admin | ISBN, Title, Author, Publisher, Edition, Price, Rack, Number | ISBN=10 digits, required fields (NotEmpty), numeric Price, Number≥1 | BookAdded | BookService.AddBook |
| C2 | **EditBook** | Update book details for all copies by ISBN | Admin | ISBN, Title, Author, Publisher, Edition, Price, Rack | ISBN=10 digits (read-only), required fields | BookEdited | BookService.EditBooks |
| C3 | **DeleteBook** | Remove a single book copy | Admin | BookUID | UID must exist, confirmation required | BookDeleted | BookService.Delete |
| C4 | **BorrowBook** | Check out a book to a member | Admin (via QR scan) | BookUID, MemberUID | Book must be AVAILABLE=1, book not already in member's list | BookBorrowed | BookService.Borrowed |
| C5 | **ReturnBook** | Return a borrowed book | Admin (via QR scan) | BookUID | Book must be in member's borrowed list (AVAILABLE=0) | BookReturned | BookService.Returned |
| C6 | **PrintBookQr** | Generate/print QR card for a book | Admin | BookUID | Book must exist | BookQrPrinted | QrGenerator.Generate |
| C7 | **GetBookById** | Retrieve book details | Admin/System | BookUID | UID must exist | — (query) | BookService.GetBookById |
| C8 | **GetBookStatistics** | Retrieve catalog statistics | System | — | — | — (query) | BookService.TotalBooks, TotalBooksIssued, GetAvailable |

### 2.2 Member Commands

| # | Command | Description | Actor | Input Parameters | Validation Rules | Produces Event(s) | Service Method |
|---|---------|-------------|-------|------------------|------------------|--------------------|----------------|
| C9 | **AddMember** | Register a new library member | Admin | FName, LName, Phone, Dept, Sem | FName required, phone 10-digit, Sem 1-6 | MemberAdded | MemberService.AddMember |
| C10 | **EditMember** | Update member details | Admin | UID, FName, LName, Phone, Dept, Sem | UID must exist, same validation as add | MemberEdited | MemberService.EditMember |
| C11 | **DeleteMember** | Remove a member | Admin | MemberUID | UID must exist, confirmation required | MemberDeleted | MemberService.Delete |
| C12 | **GetMemberStatistics** | Retrieve member count | System | — | — | — (query) | MemberService.TotalMembers |

### 2.3 Admin Commands

| # | Command | Description | Actor | Input Parameters | Validation Rules | Produces Event(s) | Service Method |
|---|---------|-------------|-------|------------------|------------------|--------------------|----------------|
| C13 | **AddAdmin** | Create a new admin account | Admin | FName, LName, Phone, PIN, SecurityQuestion, Answer | All required, phone 10-digit, PIN 4-digit numeric | AdminAdded | AdminService.AddAdmin |
| C14 | **EditAdmin** | Update admin profile | Admin | UID, FName, LName, Phone, PIN, SecurityQuestion, Answer | UID must exist | AdminEdited | AdminService.EditAdmin |
| C15 | **AuthenticateAdmin** | Verify admin identity via QR code | System | QrData {UID, FName} | QR must contain 'ADM' prefix, CheckUser must return 1 | AdminAuthenticated or AdminAuthenticationFailed | AdminService.CheckUser |
| C16 | **VerifyAdminPin** | Verify admin PIN after QR scan | Admin | UID, PIN | PIN must be 4 digits, MatchPin must return 1 | AdminAuthenticated or AdminAuthenticationFailed | AdminService.MatchPin |

### 2.4 Academic Operations Commands

| # | Command | Description | Actor | Input Parameters | Validation Rules | Produces Event(s) | Service Method |
|---|---------|-------------|-------|------------------|------------------|--------------------|----------------|
| C17 | **ChangeSemester** | Advance academic semester system-wide | Admin | Confirmation text | Must type exactly 'SEMESTER' to enable | SemesterChanged, MemberGraduated (×N), MemberSemesterIncremented (×N) | AdminService.ChangeSem |

### 2.5 Reference Data Commands

| # | Command | Description | Actor | Input Parameters | Validation Rules | Produces Event(s) | Service Method |
|---|---------|-------------|-------|------------------|------------------|--------------------|----------------|
| C18 | **AddAuthor** | Add a new author to the catalog | Admin (inline) | AuthorName | Name required | AuthorAdded | AuthorService.AddAuthor |
| C19 | **AddDepartment** | Add a new department | Admin (inline) | DeptName | Name required | DepartmentAdded | DepartmentService.AddDepatment |

### 2.6 Session Commands

| # | Command | Description | Actor | Input Parameters | Validation Rules | Produces Event(s) | Service Method |
|---|---------|-------------|-------|------------------|------------------|--------------------|----------------|
| C20 | **StartSession** | Begin admin session after authentication | System | AdminUID | Admin must be authenticated | SessionStarted | Login → DashBoard navigation |
| C21 | **EndSession** | Terminate admin session | Admin (via QR) | AdminUID | Must scan admin QR while AdminPopup open | SessionEnded | DashBoard close |
| C22 | **ScanQrCode** | Decode a QR code from camera | System | CameraFrame | Frame must contain valid QR | QrCodeScanned | QrDecoder.ScanQr |

### 2.7 Multi-Service Commands (⚠️ Saga Candidates)

| Command | Services Involved | Reason |
|---------|-------------------|--------|
| **ChangeSemester** (C17) | AdminService → Member table (DELETE + UPDATE) | Destructive cross-entity operation: deletes SEM=6 members, increments remaining. Currently executed as two sequential SQL statements without transaction wrapping. |
| **BorrowBook** (C4) | BookService (updates Book), MemberPopup (reads Member) | Cross-context: Book availability update triggered from Member context. Requires member validation + book update. |
| **ReturnBook** (C5) | BookService (updates Book), MemberPopup (reads Member) | Cross-context: Book availability update triggered from Member context. |

---

## 3. Aggregates Catalog

Aggregates are consistency boundaries — clusters of entities modified together as a unit.

### 3.1 Book Aggregate

| Property | Value |
|----------|-------|
| **Aggregate Root** | Book entity |
| **Database Table** | Book (14 columns) |
| **ID Strategy** | BookSequence → UID computed as `BOOK-XXXXXXX` |
| **Child Entities** | None (flat entity) |
| **Invariants** | ISBN must be 10 digits; AVAILABLE is 0 or 1; BORROWEDBY is null when AVAILABLE=1; PRICE > 0 |
| **Lifecycle States** | Created → Available → Borrowed → Returned → Available → ... → Deleted |
| **Commands** | AddBook, EditBook, DeleteBook, BorrowBook, ReturnBook, PrintBookQr |
| **Service Alignment** | BookService (12 methods) — aligns well |

### 3.2 Member Aggregate

| Property | Value |
|----------|-------|
| **Aggregate Root** | Member entity |
| **Database Table** | Member (9 columns) |
| **ID Strategy** | MemberSequence → UID computed as `MEM-XXXX` |
| **Child Entities** | None (flat entity) |
| **Invariants** | SEM between 1 and 6; MAXBOOKS default 2 (⚠️ NOT enforced); DUES default 0 (⚠️ NOT used); Phone 10 digits |
| **Lifecycle States** | Created(SEM=1) → Active(SEM 1-5) → Graduated(SEM=6 → Deleted on semester change) |
| **Commands** | AddMember, EditMember, DeleteMember |
| **Service Alignment** | MemberService (7 methods) — aligns well |

### 3.3 Admin Aggregate

| Property | Value |
|----------|-------|
| **Aggregate Root** | Admin entity |
| **Database Table** | Admin (8 columns) |
| **ID Strategy** | AdminSequence → UID computed as `ADM-XXX` |
| **Child Entities** | None (flat entity) |
| **Invariants** | PIN exactly 4 digits (⚠️ stored plain text); UID unique; FName required |
| **Lifecycle States** | Created → Active (no deactivation mechanism) |
| **Commands** | AddAdmin, EditAdmin, AuthenticateAdmin, VerifyAdminPin |
| **Service Alignment** | AdminService (7 methods, but ChangeSem operates on Member table — misalignment) |

### 3.4 Author Aggregate (Reference Data)

| Property | Value |
|----------|-------|
| **Aggregate Root** | Author entity |
| **Database Table** | Author (2 columns: ID, NAME) |
| **ID Strategy** | IDENTITY(1,1) auto-increment |
| **Invariants** | Name is non-empty |
| **Lifecycle** | Created (no update/delete operations exist) |
| **Commands** | AddAuthor |
| **Service Alignment** | AuthorService (2 methods) |

### 3.5 Department Aggregate (Reference Data)

| Property | Value |
|----------|-------|
| **Aggregate Root** | Dept entity |
| **Database Table** | Dept (2 columns: ID, NAME) |
| **ID Strategy** | IDENTITY(1,1) auto-increment |
| **Invariants** | Name is non-empty |
| **Lifecycle** | Created (no update/delete operations exist) |
| **Commands** | AddDepartment |
| **Service Alignment** | DepartmentService (2 methods) |

### Aggregate-to-Service Cross-Reference

| Aggregate | Current Service | Alignment | Notes |
|-----------|----------------|-----------|-------|
| Book | BookService (12 methods) | ✅ Strong | All book operations in one service |
| Member | MemberService (7 methods) | ✅ Strong | All member CRUD in one service |
| Admin | AdminService (7 methods) | ⚠️ Partial | ChangeSem operates on Member table, not Admin |
| Author | AuthorService (2 methods) | ✅ Aligned | Small, focused service |
| Department | DepartmentService (2 methods) | ✅ Aligned | Small, focused service |

---

## 4. Policies Catalog

Policies are reactive rules: **When [Event] occurs → [Command] is triggered, because [Business Rule].**

### 4.1 Intra-Aggregate Policies

| # | Policy | When Event | Then Command | Business Rule | Enforcement |
|---|--------|-----------|--------------|---------------|-------------|
| P1 | Book availability on borrow | BookBorrowed (E4) | Update AVAILABLE=0, set BORROWEDBY | A borrowed book is no longer available | ✅ Enforced in BookService.Borrowed |
| P2 | Book availability on return | BookReturned (E5) | Update AVAILABLE=1, clear BORROWEDBY | A returned book becomes available again | ✅ Enforced in BookService.Returned |
| P3 | Batch book creation | BookAdded (E1) with NUMBER>1 | Create N copies with same ISBN | Multiple copies share ISBN but get unique UIDs | ✅ Enforced in SQL trigger AddData |
| P4 | Edit all copies by ISBN | BookEdited (E2) | Update WHERE ISBN=@ISBN | All copies of a book are identical (same metadata) | ✅ Enforced in BookService.EditBooks |

### 4.2 Cross-Aggregate Policies (⚠️ Integration Points)

| # | Policy | When Event | Then Command | Business Rule | Enforcement |
|---|--------|-----------|--------------|---------------|-------------|
| P5 | Semester graduation | SemesterChanged (E18) | DeleteMember WHERE SEM=6 | Members completing semester 6 are graduated (removed) | ✅ Enforced in AdminService.ChangeSem SQL |
| P6 | Semester advancement | SemesterChanged (E18) | Update Member SET SEM=SEM+1 WHERE SEM>0 | All active members advance one semester | ✅ Enforced in AdminService.ChangeSem SQL |
| P7 | Session on authentication | AdminAuthenticated (E14) | StartSession (C20) | Successful login opens the library management session | ✅ Enforced in Login.TxtPIN_TextChanged |
| P8 | QR context routing | QrCodeScanned (E22) | BorrowBook OR ReturnBook (context-dependent) | When MemberPopup is open and Book QR is scanned, determine borrow/return via CheckBookInList | ✅ Enforced in DashBoard.QrScanned |

### 4.3 Unenforced Policies (⚠️ Business Rule Gaps)

| # | Policy | Expected Behavior | Current State | Impact |
|---|--------|-------------------|---------------|--------|
| P9 | **MAXBOOKS limit** | When BorrowBook, check count of borrowed books ≤ MAXBOOKS (default 2) | ❌ **NOT ENFORCED** — MAXBOOKS column exists with default value 2 but is never checked before allowing a borrow | Members can borrow unlimited books |
| P10 | **DUES tracking** | When ReturnBook, calculate and track overdue fees | ❌ **NOT USED** — DUES column exists with default value 0 but is never read or written by application code | No late fee mechanism exists |
| P11 | **Book availability pre-check** | When BorrowBook, verify AVAILABLE=1 before updating | ❌ **NOT EXPLICITLY CHECKED** — The borrow simply updates the record regardless of current state | A book could theoretically be double-borrowed |

---

## 5. Business Rules Catalog

### 5.1 Enforced Business Rules

| # | Rule ID | Description | Enforcement Location | Type |
|---|---------|-------------|---------------------|------|
| BR1 | ISBN_LENGTH | ISBN must be exactly 10 digits | IsbnLength ValidationRule (client-side only) | Validation |
| BR2 | REQUIRED_FIELDS | Form fields marked required must not be empty | NotEmpty ValidationRule (client-side only) | Validation |
| BR3 | NUMERIC_ONLY | ISBN, Price, Number, Phone, PIN accept only digits | PreviewTextInput regex (client-side only) | Input Filter |
| BR4 | ALPHA_ONLY | Name fields accept only letters | PreviewTextInput regex (client-side only) | Input Filter |
| BR5 | SEM_CHANGE_CONFIRM | Semester change requires typing exactly 'SEMESTER' | ChangeSemDialog.TxtSem_TextChanged | Safety Check |
| BR6 | QR_ADM_PREFIX | Login QR must contain 'ADM' prefix to be valid | Login.QrScanned | Authentication |
| BR7 | EDIT_BY_ISBN | Editing a book updates ALL copies with same ISBN | BookService.EditBooks WHERE ISBN=@ISBN | Data Consistency |
| BR8 | BORROW_RETURN_TOGGLE | Same book QR scan = return if borrowed, borrow if not | MemberPopup.CheckBookInList | Workflow |
| BR9 | PIN_4_DIGIT | Admin PIN must be exactly 4 numeric digits | Login number pad + TxtPIN_TextChanged | Authentication |
| BR10 | SEM_GRADUATE_DELETE | Members with SEM=6 are deleted during semester change | AdminService.ChangeSem | Academic Policy |
| BR11 | SEM_INCREMENT | Members with SEM>0 have semester incremented during change | AdminService.ChangeSem | Academic Policy |
| BR12 | EXIT_VIA_QR | App exit only possible by scanning admin QR while AdminPopup open | DashBoard.QrScanned | Security |

### 5.2 Unenforced Business Rules (Defined but Not Implemented)

| # | Rule ID | Description | Where Defined | Gap Impact |
|---|---------|-------------|---------------|------------|
| BR13 | **MAXBOOKS_LIMIT** | Members should not be able to borrow more than MAXBOOKS (default 2) | Member table MAXBOOKS column | Members can borrow unlimited books |
| BR14 | **DUES_TRACKING** | Overdue book fees should be tracked | Member table DUES column | No financial accountability |
| BR15 | **FK_BORROWEDBY** | Book.BORROWEDBY should reference a valid Member.UID | No FK constraint in schema | Referential integrity not guaranteed |
| BR16 | **FK_BOOK_AUTHOR** | Book.AUTHOR should reference Author.NAME | No FK constraint in schema | Author consistency not enforced |
| BR17 | **FK_MEMBER_DEPT** | Member.DEPT should reference Dept.NAME | No FK constraint in schema | Department consistency not enforced |
| BR18 | **CHECK_SEM_RANGE** | Member.SEM should be between 1 and 6 | No CHECK constraint in schema | Invalid semester values possible |
| BR19 | **CHECK_PRICE_POS** | Book.PRICE should be > 0 | No CHECK constraint in schema | Zero or negative prices possible |

---

## 6. Event-Command-Aggregate Mapping Matrix

| Command | Aggregate | Event(s) Produced | Cross-Aggregate? | Saga Needed? |
|---------|-----------|-------------------|-------------------|--------------|
| AddBook (C1) | Book | BookAdded (E1) | No | No |
| EditBook (C2) | Book | BookEdited (E2) | No | No |
| DeleteBook (C3) | Book | BookDeleted (E3) | Yes → Circulation cleanup | No |
| BorrowBook (C4) | Book | BookBorrowed (E4) | Yes → Member validation | No (but needs MAXBOOKS check) |
| ReturnBook (C5) | Book | BookReturned (E5) | Yes → Member context | No |
| PrintBookQr (C6) | Book | BookQrPrinted (E6) | No | No |
| AddMember (C9) | Member | MemberAdded (E7) | No | No |
| EditMember (C10) | Member | MemberEdited (E8) | No | No |
| DeleteMember (C11) | Member | MemberDeleted (E9) | Yes → Circulation cleanup | No |
| AddAdmin (C13) | Admin | AdminAdded (E12) | No | No |
| EditAdmin (C14) | Admin | AdminEdited (E13) | No | No |
| AuthenticateAdmin (C15) | Admin | AdminAuthenticated (E14) / AdminAuthenticationFailed (E15) | No | No |
| VerifyAdminPin (C16) | Admin | AdminAuthenticated (E14) / AdminAuthenticationFailed (E15) | No | No |
| **ChangeSemester (C17)** | **Member** (operated from Admin context) | **SemesterChanged (E18), MemberGraduated (E11) ×N, MemberSemesterIncremented (E10) ×N** | **Yes → Admin triggers Member changes, Circulation cleanup needed** | **Yes — Saga required** |
| AddAuthor (C18) | Author | AuthorAdded (E16) | No | No |
| AddDepartment (C19) | Department | DepartmentAdded (E17) | No | No |
| StartSession (C20) | — (system) | SessionStarted (E20) | No | No |
| EndSession (C21) | — (system) | SessionEnded (E21) | No | No |
| ScanQrCode (C22) | — (system) | QrCodeScanned (E22) | No | No |

---

## 7. Event Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ADMIN ACTIONS                                 │
│                                                                      │
│  AuthenticateAdmin ──→ AdminAuthenticated ──→ StartSession           │
│  AddBook ──→ BookAdded ──→ [Statistics Refresh]                      │
│  EditBook ──→ BookEdited                                             │
│  DeleteBook ──→ BookDeleted ──→ [Circulation Cleanup]                │
│  AddMember ──→ MemberAdded ──→ [Statistics Refresh]                  │
│  DeleteMember ──→ MemberDeleted ──→ [Circulation Cleanup]            │
│  AddAdmin ──→ AdminAdded                                             │
│  EditAdmin ──→ AdminEdited                                           │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │ BORROW/RETURN FLOW (QR-driven)                               │    │
│  │                                                               │    │
│  │  ScanQrCode ──→ QrCodeScanned ──→ [Context Routing]          │    │
│  │    └──→ CheckBookInList                                       │    │
│  │          ├──→ BorrowBook ──→ BookBorrowed                     │    │
│  │          └──→ ReturnBook ──→ BookReturned                     │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │ SEMESTER CHANGE SAGA (⚠️ cross-aggregate, destructive)       │    │
│  │                                                               │    │
│  │  ChangeSemester ──→ SemesterChanged                           │    │
│  │    ├──→ MemberGraduated (×N for SEM=6 members)                │    │
│  │    │     └──→ [Should trigger: Return borrowed books]         │    │
│  │    └──→ MemberSemesterIncremented (×N for SEM>0 members)     │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                      │
│  EndSession ──→ SessionEnded ──→ [Application Close]                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

> **Next:** [02 — Bounded Contexts](./02-bounded-contexts.md)

*Generated by AI-Assisted Event Storming Analysis*
