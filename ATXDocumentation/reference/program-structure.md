# Program Structure Reference

## Table of Contents
- [Overview](#overview)
- [Namespace Organization](#namespace-organization)
- [Class Hierarchy](#class-hierarchy)
- [Service Layer](#service-layer)
- [Business Classes](#business-classes)
- [Validation Framework](#validation-framework)
- [UI Components](#ui-components)
- [Cross-Reference Index](#cross-reference-index)

## Overview

The Carrel Library Management System follows a three-tier architecture implemented in Visual Basic .NET with Windows Presentation Foundation (WPF) for the UI layer. The codebase consists of 30 VB.NET source files and 14 XAML UI definitions organized into distinct functional layers.

### Project Metrics
- **Total Classes:** 26 (excluding generated code and UI code-behind base classes)
- **Service Classes:** 5 
- **Business/Utility Classes:** 4
- **Validation Classes:** 3
- **UI Forms:** 14 XAML/VB pairs
- **Total Lines of Code:** ~3,000+ (approximate, excluding XAML)

### File Organization Structure
```
LibraryManagement/
├── Sevices/              # Business logic layer (5 classes)
├── Class/                # Domain models and utilities (4 classes)
├── Validations/          # Input validation rules (3 classes)
├── *.xaml/.xaml.vb      # UI presentation layer (14 forms)
└── My Project/          # VB.NET project infrastructure
```

## Namespace Organization

### Root Namespace: `Carrel`
The application uses `Carrel` as the root namespace (defined in project properties).

### Sub-Namespaces

#### `Carrel.Validation`
Contains all custom validation rule implementations for WPF data binding.
- `ISBNLength` - Validates 10-digit ISBN/phone numbers
- `NotEmpty` - Ensures required fields are not empty
- `None` - Dummy validation rule (always returns true)

#### Implicit Global Namespace
Service classes and domain models reside in the global/root namespace without explicit namespace declarations:
- `BookService`
- `MemberService`
- `AdminService`
- `AuthorService`
- `DepartmentService`
- `Book`
- `Camera`
- `QRDecoder`
- `QrGenerator`

## Class Hierarchy

### Complete Class Inventory

#### 1. Service Layer Classes
```
BookService (Public Class)
├── Methods: 13 public/friend methods
└── Purpose: Book catalog management, borrowing, returning

MemberService (Public Class)
├── Methods: 7 public/friend methods
└── Purpose: Library member registration and management

AdminService (Public Class)
├── Methods: 8 public/friend methods
└── Purpose: Administrative user management and authentication

AuthorService (Public Class)
├── Methods: 2 public/friend methods
└── Purpose: Author master data management

DepartmentService (Public Class)
├── Methods: 2 public/friend methods
└── Purpose: Department master data management
```

#### 2. Domain/Business Classes
```
Book (Public Class)
├── Properties: 7 public fields
└── Purpose: Data transfer object for book information

Camera (Public Class)
├── Implements: IDisposable
├── Methods: 4 public methods
└── Purpose: Webcam integration via AForge library

QRDecoder (Public Class)
├── Implements: IDisposable
├── Methods: 1 public method (ScanQR)
└── Purpose: QR code scanning and decoding via ZXing.Net

QrGenerator (Public Class)
├── Methods: 1 public static method (Generate)
└── Purpose: QR code generation for ID cards
```

#### 3. Validation Classes
```
Carrel.Validation.IsbnLength (Public Class)
├── Inherits: ValidationRule (WPF)
├── Methods: 1 override method (Validate)
└── Purpose: Validates 10-digit ISBN or phone numbers

Carrel.Validation.NotEmpty (Public Class)
├── Inherits: ValidationRule (WPF)
├── Methods: 1 override method (Validate)
└── Purpose: Ensures required text fields are not empty

Carrel.Validation.None (Public Class)
├── Inherits: ValidationRule (WPF)
├── Methods: 1 override method (Validate)
└── Purpose: Placeholder validation (always passes)
```

#### 4. UI Form Classes (Code-Behind)
All UI classes inherit from `System.Windows.Window` or related WPF base classes:
```
Application           - Application entry point and resources
StartUp              - Initial splash/entry window
Login                - QR-based authentication form
DashBoard            - Main navigation hub
BookForm             - Add/edit book interface
ViewBook             - Book search and viewing
MemberForm           - Member registration form
AdminForm            - Admin user management
Card                 - ID card generation and printing
MemberPopup          - Member details dialog
Adminpopup           - Admin details dialog
PrintPopup           - Print preview dialog
ChangeSemDialog      - Semester change utility
Delete               - Record deletion confirmation
```

## Service Layer

### BookService Class

**File:** `Sevices/BookService.vb`  
**Visibility:** Public Class  
**Dependencies:** System.Data, System.Data.SqlClient, Newtonsoft.Json

#### Public Methods

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `GetBookById` | Object (ArrayList) | bookId: String | Retrieves complete book details by UID | No |
| `GetNumber` | String | isbn: String | Counts books with same ISBN | No |
| `TotalBooks` | Task(Of String) | None | Returns total book count | Yes |
| `TotalBooksIssued` | Task(Of String) | None | Returns count of borrowed books | Yes |
| `GetAvailable` | String | isbn: String | Returns available count for ISBN | No |
| `EditBooks` | Task(Of Integer) | book: Object | Updates book details by ISBN | Yes |
| `Delete` | Task(Of Integer) | uid: String | Deletes book by UID | Yes |

#### Friend Methods (Internal)

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `AddBook` | Task(Of Integer) | book: Object, number: Integer | Adds new books via JSON table trigger | Yes |
| `GetBooksBorrowed` | DataView | memberId: String | Lists books borrowed by member | No |
| `GetLastAdded` | ArrayList | None | Retrieves last added book details | No |
| `Returned` | Task(Of Integer) | bookId: String | Marks book as returned | Yes |
| `Borrowed` | Task(Of Integer) | bookId: String, memberId: String | Records book borrowing | Yes |

#### Data Access Pattern
- Direct ADO.NET using `SqlConnection` and `SqlCommand`
- Connection string retrieved from `ConfigurationManager.ConnectionStrings("Carrel")`
- Uses parameterized queries to prevent SQL injection
- JSON serialization for complex object insertion (triggers on database side)
- Async/await pattern for non-blocking database operations

#### Database Tables Accessed
- `BOOK` - Primary book catalog table
- `JSON` - Intermediate table for trigger-based insertions

---

### MemberService Class

**File:** `Sevices/MemberService.vb`  
**Visibility:** Public Class  
**Dependencies:** System.Data.SqlClient, Newtonsoft.Json

#### Public Methods

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `TotalMembers` | Task(Of String) | None | Returns total member count | Yes |
| `GetMemberById` | String | memberId: String | Gets member first name by UID | No |

#### Friend Methods (Internal)

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `AddMember` | Task(Of Integer) | member: Object | Registers new library member | Yes |
| `Delete` | Task(Of Boolean) | uid: String | Removes member by UID | Yes |
| `GetLastUid` | String | None | Retrieves last registered member UID | No |
| `EditMember` | Task(Of Integer) | uid: String, member: Object | Updates member details | Yes |
| `GetMember` | ArrayList | uid: String | Gets complete member details | No |

#### Data Access Pattern
- Similar to BookService - direct ADO.NET access
- JSON serialization for member insertion via trigger
- Returns ArrayList for complex data retrieval

#### Database Tables Accessed
- `MEMBER` - Member registration table
- `JSON` - Intermediate table for trigger-based insertions

---

### AdminService Class

**File:** `Sevices/AdminService.vb`  
**Visibility:** Public Class  
**Dependencies:** System.Configuration, System.Data.SqlClient, Newtonsoft.Json

#### Public Methods

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `MatchPin` | Integer | uid: String, pin: Integer | Validates admin PIN for login | No |
| `CheckUser` | Integer | uid: String, name: String | Validates UID and name match | No |

#### Friend Methods (Internal)

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `GetAdmin` | ArrayList | uid: String | Retrieves admin details | No |
| `AddAdmin` | Task(Of Integer) | admin: Object | Registers new admin user | Yes |
| `EditAdmin` | Task(Of Integer) | admin: Object, uid: String | Updates admin details | Yes |
| `GetLastUid` | String | None | Gets last registered admin UID | No |

#### Public Shared Methods

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `ChangeSem` | Sub (Void) | None | Increments semester, removes 6th semester students | No |

#### Authentication Logic
- `MatchPin`: Counts records where UID and PIN match (returns 0 or 1)
- `CheckUser`: Validates QR code data against database (UID + First Name)

#### Database Tables Accessed
- `ADMIN` - Administrative users table
- `MEMBER` - Modified by ChangeSem operation
- `JSON` - Intermediate table for trigger-based insertions

---

### AuthorService Class

**File:** `Sevices/AuthorService.vb`  
**Visibility:** Public Class  
**Dependencies:** System.Data.SqlClient

#### Public Methods

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `GetAuthors` | ArrayList | None | Retrieves all author names | No |

#### Friend Methods (Internal)

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `AddAuthor` | Sub (Void) | author: String | Adds new author to database | Yes |

#### Database Tables Accessed
- `AUTHOR` - Author master data table

---

### DepartmentService Class

**File:** `Sevices/DepartmentService.vb`  
**Visibility:** Public Class  
**Dependencies:** System.Data.SqlClient

#### Public Methods

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `GetDept` | ArrayList | None | Retrieves all departments | No |

#### Friend Methods (Internal)

| Method | Return Type | Parameters | Description | Async |
|--------|-------------|------------|-------------|-------|
| `AddDepatment` | Sub (Void) | dept: String | Adds new department | Yes |

#### Database Tables Accessed
- `DEPT` - Department master data table

---

## Business Classes

### Book Class

**File:** `Class/Book.vb`  
**Type:** Data Transfer Object (DTO)  
**Visibility:** Public Class

#### Properties (Public Fields)

| Field Name | Type | Description |
|------------|------|-------------|
| `ISBN` | String | International Standard Book Number (10 digits) |
| `Title` | String | Book title |
| `Author` | String | Author name |
| `Publisher` | String | Publisher name |
| `Edition` | Integer | Edition number |
| `Price` | Integer | Book price |
| `Rack` | String | Physical location/rack number |

#### Usage
- Simple data container for book information
- Used for data binding in UI forms
- Passed to BookService methods after JSON serialization

---

### Camera Class

**File:** `Class/Camera.vb`  
**Visibility:** Public Class  
**Implements:** IDisposable  
**Dependencies:** System.Drawing, AForge.Video, AForge.Video.DirectShow

#### Public Fields

| Field | Type | Description |
|-------|------|-------------|
| `Camera` | VideoCaptureDevice | AForge camera device instance |
| `VideoDevices` | FilterInfoCollection | Collection of available video devices |
| `Frame` | Bitmap | Current captured frame |

#### Public Methods

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `StartCamera` | Sub (Void) | None | Initializes and starts webcam capture |
| `Capturer` | Sub (Void) | sender: Object, eventArgs: NewFrameEventArgs | Event handler to capture frames as Bitmap |
| `StopCamera` | Sub (Void) | None | Stops camera capture |
| `Dispose` | Sub (Void) | None | Releases camera resources (IDisposable) |

#### Implementation Notes
- Uses AForge.Video.DirectShow for camera access
- Defaults to first camera device (index 0)
- TODO comment indicates plan to support dynamic camera switching
- Implements IDisposable pattern with SafeFileHandle
- NewFrame event converted to Bitmap for QR processing

---

### QRDecoder Class

**File:** `Class/QRDecoder.vb`  
**Visibility:** Public Class  
**Implements:** IDisposable  
**Dependencies:** System.Drawing, ZXing

#### Private Fields

| Field | Type | Description |
|-------|------|-------------|
| `_camera` | Camera | Camera instance reference |
| `_result` | Result | ZXing decode result |
| `_string` | String | Decoded QR string |
| `_reader` | BarcodeReader (ReadOnly) | ZXing barcode reader instance |

#### Public Methods

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `ScanQr` | String | frame: Bitmap | Decodes QR code from camera frame |
| `Dispose` | Sub (Void) | None | Releases resources (IDisposable) |

#### Implementation Notes
- Uses ZXing.Net BarcodeReader for QR decoding
- Catches ArgumentNullException and NullReferenceException silently (no QR found)
- Returns decoded string or Nothing if no QR detected
- Processes each frame from Camera class

---

### QrGenerator Class

**File:** `Class/QrGenerator.vb`  
**Visibility:** Public Class  
**Dependencies:** System.Drawing, ZXing

#### Public Shared Methods

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `Generate` | ImageSource | QRstring: String | Generates QR code as WPF ImageSource |

#### Private Shared Methods

| Method | Return Type | Parameters | Description |
|--------|-------------|------------|-------------|
| `ImageSourceForBitmap` | ImageSource | bmp: Bitmap | Converts GDI+ Bitmap to WPF ImageSource |

#### Implementation Notes
- Generates 150x150 pixel QR codes
- Uses ZXing.BarcodeWriter with QR_CODE format
- Converts Bitmap to WPF-compatible ImageSource via Interop
- Static methods - no instance required

---

## Validation Framework

### Base Class: ValidationRule
All validation classes inherit from `System.Windows.Controls.ValidationRule` (WPF framework class).

### ISBNLength Validation

**File:** `Validations/ISBNLength.vb`  
**Namespace:** Carrel.Validation  
**Inherits:** ValidationRule

#### Method

```vb
Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult
```

**Logic:**
- Checks if input string length equals 10
- Returns `ValidationResult(True, "")` if valid
- Returns `ValidationResult(False, "Must be a 10 digit number")` if invalid

**Usage:**
- ISBN validation in BookForm
- Phone number validation in MemberForm

---

### NotEmpty Validation

**File:** `Validations/NotEmpty.vb`  
**Namespace:** Carrel.Validation  
**Inherits:** ValidationRule

#### Method

```vb
Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult
```

**Logic:**
- Uses `String.IsNullOrWhiteSpace` to check if field is empty
- Returns `ValidationResult(False, "Field is required.")` if empty
- Returns `ValidationResult.ValidResult` if not empty
- Handles null values by converting to empty string

---

### None Validation

**File:** `Validations/None.vb`  
**Namespace:** Carrel.Validation  
**Inherits:** ValidationRule

#### Method

```vb
Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult
```

**Logic:**
- Always returns `ValidationResult(True, "")`
- Acts as placeholder/dummy validation
- Used when validation binding is required but no actual validation needed

---

## UI Components

### XAML Form Structure

Each UI component consists of:
1. **XAML file** (*.xaml) - UI markup defining visual structure
2. **Code-behind file** (*.xaml.vb) - Event handlers and UI logic

#### Form Inventory

| Form File | Purpose | Key Features |
|-----------|---------|--------------|
| `Application.xaml` | Application resources | Material Design theme definitions |
| `StartUp.xaml` | Entry window | Initial splash/welcome screen |
| `Login.xaml` | Authentication | QR code scanning, PIN entry |
| `DashBoard.xaml` | Main hub | Navigation to all modules |
| `BookForm.xaml` | Book management | Add/edit books, ISBN validation |
| `ViewBook.xaml` | Book viewing | Search books, view details |
| `MemberForm.xaml` | Member registration | Add/edit members, department selection |
| `AdminForm.xaml` | Admin management | Add/edit admin users |
| `Card.xaml` | ID card generation | Generate member cards with QR |
| `MemberPopup.xaml` | Member details | Modal popup for member info |
| `Adminpopup.xaml` | Admin details | Modal popup for admin info |
| `PrintPopup.xaml` | Print preview | Print ID cards |
| `ChangeSemDialog.xaml` | Semester utility | Batch update semesters |
| `Delete.xaml` | Delete confirmation | Record deletion interface |

### Common UI Patterns

#### Material Design Integration
- Uses MaterialDesignThemes.Wpf package
- MaterialDesignColors for theming
- Material Design UI controls throughout application

#### Data Binding
- Two-way binding for form inputs
- Validation rules bound via `Binding.ValidationRules`
- ItemsSource binding for dropdowns (Authors, Departments)

#### Async UI Updates
- Event handlers use Async/Await for database calls
- Prevents UI freezing during database operations
- Updates UI after async operations complete

---

## Cross-Reference Index

### Classes Calling Service Methods

| UI Form | Service Methods Called |
|---------|------------------------|
| BookForm | BookService.AddBook, EditBooks, GetBookById |
| ViewBook | BookService.GetBookById, GetNumber, GetAvailable |
| DashBoard | BookService.TotalBooks, TotalBooksIssued, MemberService.TotalMembers |
| MemberForm | MemberService.AddMember, EditMember, DepartmentService.GetDept |
| AdminForm | AdminService.AddAdmin, EditAdmin, GetAdmin |
| Login | AdminService.CheckUser, MatchPin |
| Card | QrGenerator.Generate, MemberService.GetLastUid |

### Service Inter-dependencies

```
BookService
├── References: Newtonsoft.Json (external)
└── Referenced by: BookForm, ViewBook, DashBoard, Delete

MemberService
├── References: Newtonsoft.Json (external)
└── Referenced by: MemberForm, DashBoard, Card, Delete

AdminService
├── References: Newtonsoft.Json (external)
└── Referenced by: AdminForm, Login, Adminpopup

AuthorService
└── Referenced by: BookForm (author dropdown population)

DepartmentService
└── Referenced by: MemberForm (department dropdown population)

QrGenerator
├── References: ZXing (external)
└── Referenced by: Card (ID card QR generation)

QRDecoder
├── References: ZXing (external)
├── References: Camera (internal)
└── Referenced by: Login (QR scanning authentication)

Camera
├── References: AForge (external)
└── Referenced by: QRDecoder, Login
```

### Database Table Relationships

| Service | Tables Accessed | Access Type |
|---------|----------------|-------------|
| BookService | BOOK, JSON | Read, Insert, Update, Delete |
| MemberService | MEMBER, JSON | Read, Insert, Update, Delete |
| AdminService | ADMIN, MEMBER, JSON | Read, Insert, Update |
| AuthorService | AUTHOR | Read, Insert |
| DepartmentService | DEPT | Read, Insert |

---

## Related Documentation

- [Architecture Overview](../architecture/system-overview.md)
- [Data Models](data-models.md)
- [API Reference](interfaces.md)
- [Business Logic](../behavior/business-logic.md)
- [Database Schema](../specialized/database/schema-documentation.md)

---

*This document provides complete structural reference for the Carrel Library Management System. All classes, methods, and their relationships are documented for reimplementation or migration purposes.*
