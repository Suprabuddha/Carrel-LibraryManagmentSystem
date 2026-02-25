# Component Architecture

## Table of Contents
- [Overview](#overview)
- [Component Organization](#component-organization)
- [Presentation Layer Components](#presentation-layer-components)
- [Service Layer Components](#service-layer-components)
- [Data Access Components](#data-access-components)
- [Utility Components](#utility-components)
- [Integration Components](#integration-components)
- [Component Interaction Patterns](#component-interaction-patterns)

## Overview

The Carrel Library Management System is organized into a three-tier architecture with clear separation of concerns across presentation, business logic, and data access layers. The component structure follows a service-oriented pattern with domain-specific service classes providing encapsulated business operations.

### Architectural Layers

```
┌─────────────────────────────────────────────────────────┐
│         Presentation Layer (WPF/XAML)                   │
│  14 XAML Forms + Code-Behind + Material Design UI       │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│         Business Logic Layer (Services)                  │
│  5 Service Classes + Validation + Utility Classes       │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│         Data Access Layer (ADO.NET)                      │
│  Direct SQL + JSON Trigger Pattern + LocalDB            │
└─────────────────────────────────────────────────────────┘
```

### Component Principles

- **Separation of Concerns**: UI, business logic, and data access are separated
- **Service Encapsulation**: Business operations encapsulated in service classes
- **Shared Nothing**: Services are stateless with no shared state
- **Event-Driven UI**: WPF event handlers coordinate user interactions
- **Async Operations**: Database operations use async/await for responsiveness

---

## Component Organization

### Physical File Structure

```
LibraryManagement/
│
├── [Presentation Layer]
│   ├── StartUp.xaml/vb              # Entry point window
│   ├── Login.xaml/vb                # Authentication UI
│   ├── DashBoard.xaml/vb            # Main navigation hub
│   ├── BookForm.xaml/vb             # Book management UI
│   ├── MemberForm.xaml/vb           # Member management UI
│   ├── AdminForm.xaml/vb            # Admin management UI
│   ├── ViewBook.xaml/vb             # Book viewing/search UI
│   ├── Card.xaml/vb                 # ID card generation UI
│   ├── MemberPopup.xaml/vb          # Member details dialog
│   ├── Adminpopup.xaml/vb           # Admin details dialog
│   ├── PrintPopup.xaml/vb           # Print preview dialog
│   ├── ChangeSemDialog.xaml/vb      # Semester change utility
│   ├── Delete.xaml/vb               # Delete confirmation UI
│   └── Application.xaml/vb          # App resources & startup
│
├── Sevices/ [Business Logic Layer]
│   ├── BookService.vb               # Book operations
│   ├── MemberService.vb             # Member operations
│   ├── AdminService.vb              # Admin operations
│   ├── AuthorService.vb             # Author master data
│   └── DepartmentService.vb         # Department master data
│
├── Class/ [Domain & Utility Layer]
│   ├── Book.vb                      # Book domain model
│   ├── Camera.vb                    # Webcam integration
│   ├── QRDecoder.vb                 # QR scanning utility
│   └── QrGenerator.vb               # QR generation utility
│
├── Validations/ [Validation Layer]
│   ├── ISBNLength.vb                # 10-digit validation
│   ├── NotEmpty.vb                  # Required field validation
│   └── None.vb                      # Dummy validation
│
└── [Configuration]
    ├── App.config                   # Connection strings & settings
    ├── packages.config              # NuGet dependencies
    └── LibraryManagement.vbproj     # Project definition
```

---

## Presentation Layer Components

### UI Component Hierarchy

```
Application (Root)
│
├── StartUp Window (Entry Point)
│   └── Navigate to Login
│
├── Login Window (Authentication)
│   ├── Uses: Camera
│   ├── Uses: QRDecoder
│   ├── Uses: AdminService (authentication)
│   └── Navigate to DashBoard
│
├── DashBoard Window (Main Hub)
│   ├── Uses: BookService (statistics)
│   ├── Uses: MemberService (statistics)
│   └── Navigate to:
│       ├── BookForm
│       ├── MemberForm
│       ├── AdminForm
│       └── ViewBook
│
├── BookForm Window (Book Management)
│   ├── Uses: BookService (CRUD operations)
│   ├── Uses: AuthorService (dropdown)
│   └── Opens: Delete dialog
│
├── MemberForm Window (Member Management)
│   ├── Uses: MemberService (CRUD operations)
│   ├── Uses: DepartmentService (dropdown)
│   └── Opens: Card window
│
├── AdminForm Window (Admin Management)
│   ├── Uses: AdminService (CRUD operations)
│   └── Opens: Card window
│
├── ViewBook Window (Book Search/View)
│   ├── Uses: BookService (search & details)
│   └── Opens: MemberPopup
│
├── Card Window (ID Card Generation)
│   ├── Uses: QrGenerator
│   ├── Uses: MemberService/AdminService
│   └── Opens: PrintPopup
│
├── MemberPopup Dialog (Member Details)
│   ├── Uses: MemberService
│   ├── Uses: BookService (borrowed books)
│   └── Opens: ChangeSemDialog
│
├── Adminpopup Dialog (Admin Details)
│   ├── Uses: AdminService
│   └── Opens: ChangeSemDialog
│
├── PrintPopup Dialog (Print Preview)
│   └── Prints ID card
│
├── ChangeSemDialog (Semester Management)
│   └── Uses: AdminService.ChangeSem
│
└── Delete Dialog (Confirmation)
    └── Confirms delete operations
```

---

### Key UI Components

#### StartUp Window
- **Purpose:** Application entry point and splash screen
- **Navigation:** Launches Login window
- **Dependencies:** None
- **Lifecycle:** Shows briefly, then opens Login

#### Login Window
- **Purpose:** QR-based authentication for admin users
- **Key Features:**
  - Real-time camera feed display
  - QR code scanning loop
  - PIN entry validation
  - Two-step authentication (QR + PIN)
- **Dependencies:**
  - Camera (webcam capture)
  - QRDecoder (QR scanning)
  - AdminService (authentication)
- **Navigation:** Opens DashBoard on successful login

#### DashBoard Window
- **Purpose:** Central navigation hub and statistics display
- **Key Features:**
  - Total books count
  - Total issued books count
  - Total members count
  - Navigation buttons to all modules
- **Dependencies:**
  - BookService.TotalBooks()
  - BookService.TotalBooksIssued()
  - MemberService.TotalMembers()
- **Navigation:** Gateway to all functional modules

#### BookForm Window
- **Purpose:** Add, edit, and delete books
- **Key Features:**
  - ISBN-based book lookup
  - Auto-populate author dropdown
  - Multi-copy addition support
  - Edit existing books by ISBN
  - Delete individual book copies
- **Dependencies:**
  - BookService (all CRUD operations)
  - AuthorService (author list)
- **Validation:** ISBNLength, NotEmpty rules

#### MemberForm Window
- **Purpose:** Register and edit library members
- **Key Features:**
  - Member registration
  - Department dropdown
  - Semester selection (1-6)
  - Phone number validation
  - Auto-generate member ID card
- **Dependencies:**
  - MemberService (CRUD operations)
  - DepartmentService (department list)
- **Post-Action:** Opens Card window after registration

#### AdminForm Window
- **Purpose:** Manage administrative users
- **Key Features:**
  - Admin registration
  - PIN setup
  - Security question configuration
  - Auto-generate admin ID card with QR
- **Dependencies:**
  - AdminService (CRUD operations)
- **Post-Action:** Opens Card window after registration

#### ViewBook Window
- **Purpose:** Search and view book details
- **Key Features:**
  - Book search/lookup
  - Display book details
  - Show availability status
  - View borrower information
- **Dependencies:**
  - BookService (search & details)
- **Navigation:** Opens MemberPopup to view borrower

#### Card Window
- **Purpose:** Generate ID cards with QR codes
- **Key Features:**
  - Display member/admin photo placeholder
  - Generate QR code (UID|FirstName format)
  - Format: 150x150 pixel QR
  - Print button integration
- **Dependencies:**
  - QrGenerator (QR generation)
  - MemberService/AdminService (data retrieval)
- **Navigation:** Opens PrintPopup for printing

---

## Service Layer Components

### Service Component Responsibilities

```
┌─────────────────────────────────────────────────────────┐
│                    Service Layer                         │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  BookService          MemberService      AdminService   │
│  ├─ Add Book          ├─ Add Member     ├─ Add Admin   │
│  ├─ Edit Book         ├─ Edit Member    ├─ Edit Admin  │
│  ├─ Delete Book       ├─ Delete Member  ├─ Check User  │
│  ├─ Borrow Book       ├─ Get Member     ├─ Match PIN   │
│  ├─ Return Book       ├─ Get Last UID   ├─ Get Admin   │
│  ├─ Get Book          ├─ Total Members  ├─ Get Last UID│
│  ├─ Get Available     └─────────────    ├─ Change Sem  │
│  ├─ Get Borrowed                         └─────────────│
│  ├─ Get Number                                           │
│  ├─ Total Books                                          │
│  └─ Total Issued                                         │
│                                                          │
│  AuthorService        DepartmentService                  │
│  ├─ Get Authors       ├─ Get Departments                │
│  └─ Add Author        └─ Add Department                 │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

### BookService Component

**Responsibility:** Book catalog management and circulation operations

#### Core Capabilities
- **Catalog Management:** Add, edit, delete books
- **Circulation:** Borrow and return operations
- **Query:** Search, count, availability checks
- **Reporting:** Statistics for dashboard

#### External Dependencies
- System.Data.SqlClient (database access)
- Newtonsoft.Json (JSON serialization)
- Configuration.ConfigurationManager (connection string)

#### Database Tables
- Primary: BOOK
- Intermediate: JSON (for insertions via trigger)

#### Method Categories
1. **CRUD Operations:** AddBook, EditBooks, Delete
2. **Circulation:** Borrowed, Returned, GetBooksBorrowed
3. **Queries:** GetBookById, GetLastAdded
4. **Statistics:** TotalBooks, TotalBooksIssued, GetNumber, GetAvailable

---

### MemberService Component

**Responsibility:** Library member registration and management

#### Core Capabilities
- **Registration:** Add new members with auto-ID generation
- **Management:** Edit and delete member records
- **Query:** Retrieve member details
- **Reporting:** Member count statistics

#### External Dependencies
- System.Data.SqlClient
- Newtonsoft.Json
- Configuration.ConfigurationManager

#### Database Tables
- Primary: MEMBER
- Intermediate: JSON (for insertions)

#### Method Categories
1. **CRUD Operations:** AddMember, EditMember, Delete
2. **Queries:** GetMember, GetLastUid, GetMemberById
3. **Statistics:** TotalMembers

---

### AdminService Component

**Responsibility:** Administrative user management and authentication

#### Core Capabilities
- **Authentication:** Two-step QR + PIN validation
- **Management:** Add, edit admin users
- **Query:** Retrieve admin details
- **Utilities:** Semester batch update operations

#### External Dependencies
- System.Data.SqlClient
- Newtonsoft.Json
- Configuration.ConfigurationManager

#### Database Tables
- Primary: ADMIN, MEMBER (for ChangeSem)
- Intermediate: JSON (for insertions)

#### Method Categories
1. **Authentication:** CheckUser, MatchPin
2. **CRUD Operations:** AddAdmin, EditAdmin, GetAdmin
3. **Queries:** GetLastUid
4. **Utilities:** ChangeSem (affects MEMBER table)

#### Authentication Flow
```
1. QR Scan → Extract UID + Name
2. CheckUser(uid, name) → Validate QR data
3. PIN Entry → User inputs PIN
4. MatchPin(uid, pin) → Validate credentials
5. Success → Open DashBoard
```

---

### AuthorService Component

**Responsibility:** Author master data management

#### Core Capabilities
- **Query:** Retrieve all authors for dropdown
- **Management:** Add new authors dynamically

#### External Dependencies
- System.Data.SqlClient
- Configuration.ConfigurationManager

#### Database Tables
- Primary: AUTHOR

#### Usage Pattern
```vb
' BookForm loads authors for dropdown
Dim authors = AuthorService.GetAuthors()
cmbAuthor.ItemsSource = authors

' If new author entered, add to database
If Not authors.Contains(newAuthor) Then
    AuthorService.AddAuthor(newAuthor)
End If
```

---

### DepartmentService Component

**Responsibility:** Department master data management

#### Core Capabilities
- **Query:** Retrieve all departments for dropdown
- **Management:** Add new departments dynamically

#### External Dependencies
- System.Data.SqlClient
- Configuration.ConfigurationManager

#### Database Tables
- Primary: DEPT

#### Usage Pattern
```vb
' MemberForm loads departments for dropdown
Dim departments = DepartmentService.GetDept()
cmbDepartment.ItemsSource = departments

' If new department entered, add to database
If Not departments.Contains(newDept) Then
    DepartmentService.AddDepatment(newDept)
End If
```

---

## Data Access Components

### ADO.NET Integration Pattern

All service classes follow a consistent data access pattern:

```vb
' Pattern template used across all services
Dim connection = New SqlConnection(
    ConfigurationManager.ConnectionStrings("Carrel").ConnectionString)
Dim query = New SqlCommand("SQL STATEMENT", connection)

Try
    query.Parameters.Add(New SqlParameter("@param", value))
    connection.Open()
    Return Await query.ExecuteNonQueryAsync() ' or ExecuteScalar/ExecuteReader
Catch ex As Exception
    MsgBox(ex.ToString())
    Throw
Finally
    query.Connection.Close()
End Try
```

### Data Access Characteristics

- **No ORM:** Direct ADO.NET, no Entity Framework or Dapper
- **Parameterized Queries:** All queries use SqlParameter for safety
- **Manual Object Mapping:** SqlDataReader results manually mapped to objects
- **Connection Management:** Explicit open/close in Try/Finally blocks
- **Async Operations:** Modern async/await for database calls
- **Error Handling:** Try/Catch with MsgBox for user notification

### JSON Trigger Pattern

Unique insertion pattern using database triggers:

```
Application
    ↓
JSON Serialization (Newtonsoft.Json)
    ↓
INSERT INTO JSON (CATEGORY, DATA, NUMBER)
    ↓
Database Trigger ON INSERT
    ↓
Parse JSON → INSERT INTO target table
    ↓
Auto-generate UID
```

**Benefits:**
- Centralized UID generation logic in database
- Consistent insertion pattern across entities
- Database-level data transformation

**Drawbacks:**
- Complex debugging (trigger execution hidden)
- Tight coupling to database trigger logic
- Limited error feedback from trigger failures

---

## Utility Components

### Camera Component

**Responsibility:** Webcam capture and frame extraction

#### Core Capabilities
- Initialize and start webcam capture
- Convert video frames to Bitmap
- Stop camera and release resources

#### External Dependencies
- AForge.Video (video processing)
- AForge.Video.DirectShow (webcam access)
- System.Drawing (Bitmap handling)

#### Lifecycle
```vb
Dim camera As New Camera()
camera.StartCamera()           ' Initialize webcam
' Loop: camera.Frame available  ' Access current frame
camera.StopCamera()            ' Stop capture
camera.Dispose()               ' Release resources
```

#### Implementation Details
- Uses DirectShow for camera enumeration
- Defaults to first camera (index 0)
- NewFrame event captures frames as Bitmap
- Implements IDisposable pattern

---

### QRDecoder Component

**Responsibility:** Decode QR codes from camera frames

#### Core Capabilities
- Scan Bitmap for QR codes
- Decode QR content to string
- Graceful handling of no-QR-found scenarios

#### External Dependencies
- ZXing (ZXing.Net barcode library)
- System.Drawing (Bitmap)

#### Usage Pattern
```vb
Dim decoder As New QRDecoder()
Dim qrContent = decoder.ScanQr(camera.Frame)

If qrContent IsNot Nothing Then
    ' QR code found and decoded
    ProcessQRData(qrContent)
Else
    ' No QR code in frame, continue scanning
End If

decoder.Dispose()
```

#### Error Handling
- ArgumentNullException: Caught silently (empty frame)
- NullReferenceException: Caught silently (no QR found)
- Other exceptions: Displayed to user via MsgBox

---

### QrGenerator Component

**Responsibility:** Generate QR codes for ID cards

#### Core Capabilities
- Generate QR code from string data
- Convert to WPF ImageSource for display
- Fixed 150x150 pixel output

#### External Dependencies
- ZXing (ZXing.Net barcode library)
- System.Drawing (Bitmap creation)
- System.Windows.Interop (Bitmap to ImageSource conversion)

#### Usage Pattern
```vb
' Generate QR with format: "UID|FirstName"
Dim qrData = $"{uid}|{firstName}"
Dim qrImage = QrGenerator.Generate(qrData)
imgQRCode.Source = qrImage  ' Display in Image control
```

#### QR Data Format
```
Pattern: "UID|FirstName"
Examples:
  - "ADM001|John"
  - "MEM2023001|Jane"
```

**Purpose of Format:**
1. UID: For database lookup
2. FirstName: For quick validation (CheckUser method)

---

## Integration Components

### External Library Integration

#### AForge Integration
```
Camera Component
    ↓ Uses
AForge.Video.DirectShow
    ↓ Provides
VideoCaptureDevice (webcam access)
FilterInfoCollection (device enumeration)
NewFrameEventArgs (frame capture events)
```

**Integration Point:** Camera.vb encapsulates all AForge logic

---

#### ZXing.Net Integration
```
QRDecoder Component
    ↓ Uses
ZXing.BarcodeReader
    ↓ Provides
Decode(Bitmap) → Result

QrGenerator Component
    ↓ Uses
ZXing.BarcodeWriter
    ↓ Provides
Write(String) → Bitmap
```

**Integration Points:**
- QRDecoder.vb (scanning)
- QrGenerator.vb (generation)

---

#### Newtonsoft.Json Integration
```
Service Layer (All Services)
    ↓ Uses
Newtonsoft.Json.JsonConvert
    ↓ Provides
SerializeObject(object) → JSON string
```

**Usage Pattern:**
```vb
Dim jsonString = JsonConvert.SerializeObject(dynamicObject)
query.Parameters.Add(New SqlParameter("@JSONString", jsonString))
```

---

#### MaterialDesign Integration
```
XAML Resources (Application.xaml)
    ↓ References
MaterialDesignThemes.Wpf
MaterialDesignColors
    ↓ Provides
Theme dictionaries
UI control templates
Color schemes
```

**Integration Point:** Application.xaml resource dictionaries

---

### Database Integration

```
Service Layer Components
    ↓ Uses
ADO.NET (System.Data.SqlClient)
    ↓ Connects to
SQL Server LocalDB
    ↓ Database: CARREL
Tables: BOOK, MEMBER, ADMIN, AUTHOR, DEPT, JSON
```

**Connection String:** Defined in App.config
```xml
<add name="Carrel"
     connectionString="Data Source=(localdb)\MSSQLLocalDB;
                      Initial Catalog=CARREL;
                      Integrated Security=True;..." />
```

---

## Component Interaction Patterns

### Typical User Flow: Add Book

```
User → BookForm
    ↓ [Fill form fields]
BookForm → Validate inputs (ISBNLength, NotEmpty)
    ↓ [Validation passes]
BookForm → Create anonymous object
    ↓ [Pass to service]
BookService.AddBook(bookObject, count)
    ↓ [JSON serialize]
Newtonsoft.Json.SerializeObject(bookObject)
    ↓ [Insert to JSON table]
SQL Server: INSERT INTO JSON
    ↓ [Trigger fires]
SQL Server: Parse JSON → INSERT INTO BOOK (count times)
    ↓ [Generate UIDs]
SQL Server: Auto-generate UID for each copy
    ↓ [Return result]
BookService → Return rows affected
    ↓ [Success feedback]
BookForm → Display success message
```

---

### Typical User Flow: Member Registration with ID Card

```
User → MemberForm
    ↓ [Fill registration form]
MemberForm → Validate inputs
    ↓ [Validation passes]
MemberForm → MemberService.AddMember(memberObject)
    ↓ [JSON serialize & insert]
SQL Server: Trigger → INSERT INTO MEMBER
    ↓ [Auto-generate UID]
SQL Server: Generate UID (e.g., "MEM2023001")
    ↓ [Retrieve UID]
MemberService.GetLastUid()
    ↓ [Open Card window]
Card Window → Display member info
    ↓ [Generate QR]
QrGenerator.Generate("MEM2023001|John")
    ↓ [Display QR on card]
Card Window → Show ID card with QR
    ↓ [Print]
PrintPopup → Print ID card
```

---

### Typical User Flow: Login

```
User → Login Window
    ↓ [Camera starts]
Camera.StartCamera()
    ↓ [Continuous frame capture]
Camera.Frame updated every frame
    ↓ [Scan frames for QR]
QRDecoder.ScanQr(camera.Frame)
    ↓ [QR detected]
QRDecoder → Return "ADM001|John"
    ↓ [Parse QR data]
Split by "|" → uid = "ADM001", name = "John"
    ↓ [Validate QR data]
AdminService.CheckUser(uid, name)
    ↓ [QR valid, prompt PIN]
Login Window → Show PIN entry
    ↓ [User enters PIN]
User → Enter PIN (e.g., 1234)
    ↓ [Validate PIN]
AdminService.MatchPin(uid, pin)
    ↓ [Authentication successful]
Login Window → Camera.StopCamera()
    ↓ [Navigate to dashboard]
DashBoard Window → Load statistics
```

---

### Typical User Flow: Book Issue/Return

```
DashBoard → Navigate to ViewBook
    ↓ [Scan book QR]
QRDecoder → Get Book UID
    ↓ [Check availability]
BookService.GetBookById(bookUid)
    ↓ [If available]
ViewBook → Scan Member QR
    ↓ [Get member UID]
QRDecoder → Return member UID
    ↓ [Issue book]
BookService.Borrowed(bookUid, memberUid)
    ↓ [Update database]
SQL: UPDATE BOOK SET BORROWEDBY=memberUid, AVAILABLE=0
    ↓ [Play sound]
System.Media.SoundPlayer → Play scanner beep
    ↓ [Show confirmation]
ViewBook → Display success message

[For Return:]
ViewBook → Scan book QR
    ↓ [Get book UID]
QRDecoder → Return book UID
    ↓ [Return book]
BookService.Returned(bookUid)
    ↓ [Update database]
SQL: UPDATE BOOK SET BORROWEDBY=NULL, AVAILABLE=1
    ↓ [Play sound & confirm]
ViewBook → Play beep & show success
```

---

## Related Documentation

- [Program Structure](../reference/program-structure.md)
- [Dependencies](dependencies.md)
- [System Overview](system-overview.md)
- [API Reference](../reference/interfaces.md)
- [Business Logic](../behavior/business-logic.md)

---

*This component architecture document describes the organization, responsibilities, and interaction patterns of all components based on static code analysis.*
