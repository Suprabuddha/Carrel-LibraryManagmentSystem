# Class Diagram

## Core Classes and Relationships

This diagram shows the main classes in the Carrel Library Management System and their relationships.

```mermaid
classDiagram
    %% Service Layer Classes
    class BookService {
        <<Service>>
        +AddBook(book, number) Task~int~
        +GetBookById(id) Book
        +GetAllBooks() List~Book~
        +BorrowBook(bookId, memberId) bool
        +ReturnBook(bookId, memberId) bool
        +SearchBooks(term) List~Book~
    }
    
    class MemberService {
        <<Service>>
        +AddMember(member) Task~int~
        +GetMemberById(id) Member
        +GetAllMembers() List~Member~
        +UpdateMember(member) bool
        +DeleteMember(id) bool
    }
    
    class AdminService {
        <<Service>>
        +Authenticate(username, password) Admin
        +CreateAdmin(admin) Task~int~
        +GetAdminById(id) Admin
        +UpdateAdmin(admin) bool
    }
    
    class AuthorService {
        <<Service>>
        +GetAllAuthors() List~Author~
        +GetAuthorById(id) Author
    }
    
    class DepartmentService {
        <<Service>>
        +GetAllDepartments() List~Department~
    }
    
    %% Domain Models
    class Book {
        <<Model>>
        +Title string
        +ISBN string
        +Author string
        +Quantity int
        +Validate() bool
    }
    
    class Member {
        <<Model>>
        +FirstName string
        +LastName string
        +Phone string
        +Department string
        +MemberId string
    }
    
    class Admin {
        <<Model>>
        +FirstName string
        +LastName string
        +Phone string
        +Pin string
        ⚠️ Should be PasswordHash
    }
    
    %% Utility Classes
    class Camera {
        <<Utility>>
        +Start() void
        +Stop() void
        +NewFrame event
        -videoDevices FilterInfoCollection
        -camera VideoCaptureDevice
        Uses AForge ⚠️
    }
    
    class QRDecoder {
        <<Utility>>
        +StartScanning() void
        +StopScanning() void
        +DecodeQR(bitmap) string
        -reader BarcodeReader
        -camera Camera
    }
    
    class QrGenerator {
        <<Utility>>
        +GenerateQR(text) Bitmap
        -writer BarcodeWriter
    }
    
    %% Validation Classes
    class ISBNLength {
        <<ValidationRule>>
        +Validate(value, culture) ValidationResult
        ⚠️ Only checks length, not checksum
    }
    
    class NotEmpty {
        <<ValidationRule>>
        +Validate(value, culture) ValidationResult
    }
    
    %% UI Forms (Representative)
    class LoginForm {
        <<Window>>
        -qrDecoder QRDecoder
        -adminService AdminService
        +AuthenticateWithQR() void
    }
    
    class BookForm {
        <<Window>>
        -bookService BookService
        -authorService AuthorService
        +SaveBook() void
        +LoadAuthors() void
    }
    
    class DashBoard {
        <<Window>>
        -bookService BookService
        -memberService MemberService
        +LoadStatistics() void
    }
    
    %% Relationships
    
    %% Service uses Model
    BookService ..> Book : uses
    MemberService ..> Member : uses
    AdminService ..> Admin : uses
    
    %% UI uses Services
    LoginForm --> AdminService : authenticates
    LoginForm --> QRDecoder : scans QR
    BookForm --> BookService : manages books
    BookForm --> AuthorService : loads authors
    DashBoard --> BookService : statistics
    DashBoard --> MemberService : statistics
    
    %% Utility relationships
    QRDecoder --> Camera : uses
    Camera ..> "AForge.Video" : depends
    QRDecoder ..> "ZXing.Net" : depends
    QrGenerator ..> "ZXing.Net" : depends
    
    %% Service dependencies
    BookService ..> "Newtonsoft.Json" : serializes
    MemberService ..> "Newtonsoft.Json" : serializes
    AdminService ..> "Newtonsoft.Json" : serializes
    
    %% All services use database
    BookService ..> "SQL Server" : queries
    MemberService ..> "SQL Server" : queries
    AdminService ..> "SQL Server" : queries
    AuthorService ..> "SQL Server" : queries
    DepartmentService ..> "SQL Server" : queries
    
    %% Validation
    BookForm ..> ISBNLength : validates
    BookForm ..> NotEmpty : validates
```

## Class Details

### Service Layer

#### BookService
**Purpose**: Manages book inventory and borrowing operations  
**Key Methods**:
- `AddBook`: Inserts new book with JSON serialization
- `BorrowBook`: Decrements quantity, creates borrow record
- `ReturnBook`: Increments quantity, updates borrow record
- `SearchBooks`: Searches by title, author, or ISBN

**Dependencies**:
- Newtonsoft.Json (🔴 CVE-2024-21907)
- SQL Server LocalDB

#### AdminService
**Purpose**: Admin authentication and management  
**Key Methods**:
- `Authenticate`: Validates PIN (⚠️ should use password hashing)
- `CreateAdmin`: Creates new admin account

**Security Issues**:
- ⚠️ Plain text PINs (should use bcrypt/Argon2)
- No password complexity requirements
- No failed login tracking

---

### Domain Models

#### Book
**Properties**: Title, ISBN, Author, Quantity  
**Issues**:
- No explicit class definition (uses Object in some places)
- Should implement INotifyPropertyChanged for WPF binding

#### Admin
**Properties**: FirstName, LastName, Phone, Pin  
**Critical Issue**:
- Pin stored in plain text
- Should be PasswordHash with bcrypt/Argon2

---

### Utility Layer

#### Camera
**Purpose**: Video capture for QR scanning  
**Critical Issue**:
- Depends on AForge 2.2.5 (unmaintained since 2013)
- Must be replaced with OpenCvSharp or MediaCapture API

#### QRDecoder
**Purpose**: Decodes QR codes from camera frames  
**Dependencies**:
- Camera (AForge transitive dependency)
- ZXing.Net (outdated)

---

### Validation Layer

#### ISBNLength
**Purpose**: Validates ISBN format  
**Current Implementation**: Only checks length (10 digits)  
**Missing**: 
- ISBN-10 checksum validation
- ISBN-13 support (13 digits)
- Format validation (hyphens, X check digit)

---

## Design Patterns

### Current Patterns

**Service Layer Pattern**: ✅ Used
- Separates business logic from UI
- Services are static classes (not ideal for testing)

**Validation Pattern**: ✅ Used (WPF ValidationRule)
- Validates user input at UI level
- Should add server-side validation

### Missing Patterns

**Repository Pattern**: ❌ Not Used
- Services directly create SqlConnection
- Difficult to unit test
- Tight coupling to SQL Server

**Dependency Injection**: ❌ Not Used
- All dependencies directly instantiated
- Cannot mock for testing
- Violates SOLID principles

**MVVM Pattern**: ❌ Not Fully Used
- Some forms have code-behind business logic
- Should use ViewModels consistently

---

## Inheritance Hierarchy

```
System.Windows.Controls.ValidationRule
    ├─ ISBNLength
    ├─ NotEmpty
    └─ None

System.Windows.Window
    ├─ Login
    ├─ DashBoard
    ├─ BookForm
    ├─ MemberForm
    ├─ AdminForm
    └─ [10 more forms]

System.IDisposable
    ├─ Camera
    └─ QRDecoder
```

---

## Related Documentation
- [Component Diagram](component-diagram.md)
- [Dependency Graph](dependency-graph.md)
- [Program Structure](../../reference/program-structure.md)
- [Data Models](../../reference/data-models.md)
