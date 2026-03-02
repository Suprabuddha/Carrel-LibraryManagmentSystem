# Program Structure

> [← Back to README](../README.md) | [Interfaces →](./interfaces.md) | [Data Models →](./data-models.md)

---

## 1. Namespace & Assembly Overview

| Property | Value |
|----------|-------|
| **Root Namespace** | `Carrel` |
| **Assembly Name** | `Carrel` |
| **Sub-Namespace** | `Carrel.Validation` (for validation classes) |

---

## 2. Class Hierarchy

```
Carrel (Root Namespace)
├── Data Models
│   ├── Book                              [Class/Book.vb]
│   └── Admin                             [Login.xaml.vb, line 168]
│
├── Utility Classes
│   ├── Camera : IDisposable              [Class/Camera.vb]
│   ├── QrDecoder : IDisposable           [Class/QRDecoder.vb]
│   └── QrGenerator                       [Class/QrGenerator.vb]
│
├── Service Layer
│   ├── AdminService                      [Sevices/AdminService.vb]
│   ├── BookService                       [Sevices/BookService.vb]
│   ├── MemberService                     [Sevices/MemberService.vb]
│   ├── AuthorService                     [Sevices/AuthorService.vb]
│   └── DepartmentService                [Sevices/DepartmentService.vb]
│
├── UI Windows (WPF)
│   ├── StartUp : Window                  [StartUp.xaml.vb]
│   ├── Login : Window                    [Login.xaml.vb]
│   └── DashBoard : Window                [DashBoard.xaml.vb]
│
├── UI UserControls (WPF)
│   ├── BookForm : UserControl            [BookForm.xaml.vb]
│   ├── MemberForm : UserControl          [MemberForm.xaml.vb]
│   ├── AdminForm : UserControl           [AdminForm.xaml.vb]
│   ├── MemberPopup : UserControl         [MemberPopup.xaml.vb]
│   ├── AdminPopup : UserControl          [Adminpopup.xaml.vb]
│   ├── ViewBook : UserControl            [ViewBook.xaml.vb]
│   ├── Delete : UserControl              [Delete.xaml.vb]
│   ├── ChangeSemDialog : UserControl     [ChangeSemDialog.xaml.vb]
│   ├── Card : UserControl                [Card.xaml.vb]
│   └── PrintPopup : UserControl          [PrintPopup.xaml.vb]
│
└── Carrel.Validation (Sub-Namespace)
    ├── IsbnLength : ValidationRule        [Validations/ISBNLength.vb]
    ├── None : ValidationRule              [Validations/None.vb]
    └── NotEmpty : ValidationRule          [Validations/NotEmpty.vb]
```

---

## 3. Detailed Class Documentation

### 3.1 Data Model Classes

#### `Book` — `LibraryManagement/Class/Book.vb`

```vb
Public Class Book
```

| Field | Type | Access | Description |
|-------|------|--------|-------------|
| `ISBN` | `String` | Public | 10-digit International Standard Book Number |
| `Title` | `String` | Public | Book title |
| `Author` | `String` | Public | Author name |
| `Publisher` | `String` | Public | Publisher name |
| `Edition` | `Integer` | Public | Edition number |
| `Price` | `Integer` | Public | Price value (integer) |
| `Rack` | `String` | Public | Library rack location |

> **Note:** This is a plain data class with no methods, no constructor, and public fields (not properties).

---

#### `Admin` — `LibraryManagement/Login.xaml.vb` (line 168)

```vb
Public Class Admin
```

| Field | Type | Access | Description |
|-------|------|--------|-------------|
| `Uid` | `String` | Public | Unique Admin ID (format: `ADM-XXX`) |
| `FName` | `String` | Public | Admin first name |

> **Note:** Defined at the bottom of `Login.xaml.vb`, used for JSON deserialization of QR code data.

---

### 3.2 Utility Classes

#### `Camera` — `LibraryManagement/Class/Camera.vb`

```vb
Public Class Camera
    Implements IDisposable
```

**XML Doc Summary:** *This class is responsible for performing all the actions related to the webcam or an external camera.*

| Member | Type | Access | Signature | Returns | Description |
|--------|------|--------|-----------|---------|-------------|
| `Camera` | Field | Public | `VideoCaptureDevice` | — | AForge video capture device |
| `VideoDevices` | Field | Public | `FilterInfoCollection` | — | Available video input devices |
| `Frame` | Field | Public | `Bitmap` | — | Current captured frame |
| `disposed` | Field | Private | `Boolean = False` | — | Dispose tracking flag |
| `handle` | Field | Private | `SafeHandle` | — | Safe handle for disposal |
| `StartCamera()` | Method | Public | `Sub StartCamera()` | void | Initializes and starts webcam at index 0 |
| `Capturer()` | Method | Public | `Sub Capturer(sender As Object, eventArgs As NewFrameEventArgs)` | void | Frame capture event handler; clones frame to Bitmap |
| `StopCamera()` | Method | Public | `Sub StopCamera()` | void | Signals camera to stop |
| `Dispose()` | Method | Public | `Sub Dispose() Implements IDisposable.Dispose` | void | Public dispose (calls Dispose(True)) |
| `Dispose(Boolean)` | Method | Protected | `Overridable Sub Dispose(disposing As Boolean)` | void | Protected dispose pattern implementation |

---

#### `QrDecoder` — `LibraryManagement/Class/QRDecoder.vb`

```vb
Public Class QrDecoder
    Implements IDisposable
```

**XML Doc Summary:** *This is used to decode the QR codes frames from the webcam.*

| Member | Type | Access | Signature | Returns | Description |
|--------|------|--------|-----------|---------|-------------|
| `_camera` | Field | Private | `Camera` | — | Camera reference (unused) |
| `_result` | Field | Private | `Result` | — | ZXing decode result |
| `_string` | Field | Private | `Object` (late-bound) | — | Decoded string value |
| `_reader` | Field | Private ReadOnly | `BarcodeReader` | — | ZXing barcode reader instance |
| `disposed` | Field | Private | `Boolean = False` | — | Dispose tracking |
| `handle` | Field | Private | `SafeHandle` | — | Safe handle for disposal |
| `ScanQr()` | Method | Public | `Function ScanQr(frame As Bitmap)` | `Object` (implicit) | Decodes QR from bitmap frame |
| `Dispose()` | Method | Public | `Sub Dispose() Implements IDisposable.Dispose` | void | Public dispose |
| `Dispose(Boolean)` | Method | Protected | `Overridable Sub Dispose(disposing As Boolean)` | void | Protected dispose pattern |

> **Note:** `ScanQr` silently swallows `ArgumentNullException` and `NullReferenceException` with empty catch blocks. Only other exceptions trigger `MsgBox`.

---

#### `QrGenerator` — `LibraryManagement/Class/QrGenerator.vb`

```vb
Public Class QrGenerator
```

**XML Doc Summary:** *Generates QR code from a string using the ZXing.NET library.*

| Member | Type | Access | Signature | Returns | Description |
|--------|------|--------|-----------|---------|-------------|
| `Generate()` | Method | Public Shared | `Function Generate(QRstring As String) As ImageSource` | `ImageSource` | Generates 150×150 QR code and returns as ImageSource |
| `ImageSourceForBitmap()` | Method | Private Shared | `Function ImageSourceForBitmap(bmp As Bitmap)` | `Object` (implicit) | Converts GDI+ Bitmap to WPF ImageSource via HBITMAP |

> **Note:** All methods are `Shared` (static). No instance state. Potential GDI handle leak in `ImageSourceForBitmap` (HBITMAP not released).

---

### 3.3 Service Layer Classes

#### `AdminService` — `LibraryManagement/Sevices/AdminService.vb`

```vb
Public Class AdminService
```

**XML Doc Summary:** *This class is used to working with operations related to an Admin. This normally affects the Admin and Member table.*

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `MatchPin` | Public | `Function MatchPin(uid As String, pin As Integer) As Integer` | `Integer` | Verifies PIN matches UID in Admin table (returns count: 0 or 1) |
| `CheckUser` | Public | `Function CheckUser(uid As String, name As String) As Integer` | `Integer` | Verifies UID + FName match in Admin table |
| `GetAdmin` | Friend Shared | `Function GetAdmin(uid As String) As ArrayList` | `ArrayList` | Returns all admin details (FName, LName, Phone, Pin, SecurityQuestion, Answer) |
| `AddAdmin` | Public Shared Async | `Function AddAdmin(admin As Object) As Task(Of Integer)` | `Task(Of Integer)` | Inserts admin as JSON into JSON table (trigger processes) |
| `EditAdmin` | Friend Shared Async | `Function EditAdmin(admin As Object, uid As String) As Task(Of Integer)` | `Task(Of Integer)` | Updates admin details by UID |
| `GetLastUid` | Friend Shared | `Function GetLastUid() As String` | `String` | Returns UID of last-added admin record |
| `ChangeSem` | Public Shared | `Sub ChangeSem()` | void | Deletes semester-6 members, increments remaining semesters |

---

#### `BookService` — `LibraryManagement/Sevices/BookService.vb`

```vb
Public Class BookService
```

**XML Doc Summary:** *Handles all the functions related to books in the library.*

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `AddBook` | Friend Shared Async | `Function AddBook(book As Object, number As Integer) As Task(Of Integer)` | `Task(Of Integer)` | Inserts book(s) as JSON into JSON table |
| `GetBooksBorrowed` | Friend Shared | `Function GetBooksBorrowed(memberId As String)` | `Object` (DataView) | Returns borrowed books (UID, Title, BorrowedOn) for a member |
| `GetLastAdded` | Friend Shared | `Function GetLastAdded() As ArrayList` | `ArrayList` | Returns details of most recently added book |
| `Returned` | Friend Shared Async | `Function Returned(bookId As String) As Task(Of Integer)` | `Task(Of Integer)` | Clears BorrowedBy/BorrowedOn, sets Available=1 |
| `Borrowed` | Friend Shared Async | `Function Borrowed(bookId As String, memberId As String) As Task(Of Integer)` | `Task(Of Integer)` | Sets BorrowedBy, BorrowedOn, Available=0 |
| `GetBookById` | Public Shared | `Function GetBookById(bookId As String) As Object` | `Object` (ArrayList) | Returns all book details by UID |
| `GetNumber` | Public Shared | `Function GetNumber(isbn As String) As String` | `String` | Returns count of books with same ISBN |
| `TotalBooks` | Public Shared Async | `Function TotalBooks() As Task(Of String)` | `Task(Of String)` | Returns total book count |
| `TotalBooksIssued` | Public Shared Async | `Function TotalBooksIssued() As Task(Of String)` | `Task(Of String)` | Returns count of currently borrowed books |
| `GetAvailable` | Public Shared | `Function GetAvailable(isbn As String) As String` | `String` | Returns count of available books with given ISBN |
| `EditBooks` | Public Shared Async | `Function EditBooks(book As Object) As Task(Of Integer)` | `Task(Of Integer)` | Updates book details by ISBN |
| `Delete` | Public Shared Async | `Function Delete(uid As String) As Task(Of Integer)` | `Task(Of Integer)` | Deletes a book by UID |

---

#### `MemberService` — `LibraryManagement/Sevices/MemberService.vb`

```vb
Public Class MemberService
```

**XML Doc Summary:** *Handles functions related to a Member of the library.*

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `AddMember` | Friend Shared Async | `Function AddMember(member As Object) As Task(Of Integer)` | `Task(Of Integer)` | Inserts member as JSON into JSON table |
| `Delete` | Friend Shared Async | `Function Delete(uid As String) As Task(Of Boolean)` | `Task(Of Boolean)` | Deletes member by UID |
| `TotalMembers` | Public Shared Async | `Function TotalMembers() As Task(Of String)` | `Task(Of String)` | Returns total member count |
| `GetLastUid` | Friend Shared | `Function GetLastUid() As String` | `String` | Returns UID of last-added member |
| `EditMember` | Friend Shared Async | `Function EditMember(uid As String, member As Object) As Task(Of Integer)` | `Task(Of Integer)` | Updates member details by UID |
| `GetMember` | Friend Shared | `Function GetMember(uid As String)` | `Object` (ArrayList) | Returns all member details by UID |
| `GetMemberById` | Public Shared | `Function GetMemberById(memberId As String) As String` | `String` | Returns member first name by UID |

---

#### `AuthorService` — `LibraryManagement/Sevices/AuthorService.vb`

```vb
Public Class AuthorService
```

**XML Doc Summary:** *Contains all the functions related to an Author.*

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `GetAuthors` | Public Shared | `Function GetAuthors() As ArrayList` | `ArrayList` | Returns all author names from Author table |
| `AddAuthor` | Friend Shared Async | `Sub AddAuthor(author As String)` | void (Async Sub) | Inserts new author into Author table |

---

#### `DepartmentService` — `LibraryManagement/Sevices/DepartmentService.vb`

```vb
Public Class DepartmentService
```

**XML Doc Summary:** *This class is responsible managing the departments in the library, works with the Department table.*

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `GetDept` | Public Shared | `Function GetDept() As ArrayList` | `ArrayList` | Returns all department names from Dept table |
| `AddDepatment` | Friend Shared Async | `Sub AddDepatment(dept As String)` | void (Async Sub) | Inserts new department into Dept table |

> **Note:** Typo in method name: `AddDepatment` (missing 'r').

---

### 3.4 Validation Classes (Namespace: `Carrel.Validation`)

#### `IsbnLength` — `LibraryManagement/Validations/ISBNLength.vb`

```vb
Public Class IsbnLength
    Inherits ValidationRule
```

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `Validate` | Public Overrides | `Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult` | `ValidationResult` | Returns valid if trimmed length is exactly 10 |

#### `None` — `LibraryManagement/Validations/None.vb`

```vb
Public Class None
    Inherits ValidationRule
```

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `Validate` | Public Overrides | `Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult` | `ValidationResult` | Always returns `ValidationResult(True, "")` |

#### `NotEmpty` — `LibraryManagement/Validations/NotEmpty.vb`

```vb
Public Class NotEmpty
    Inherits ValidationRule
```

| Method | Access | Signature | Returns | Description |
|--------|--------|-----------|---------|-------------|
| `Validate` | Public Overrides | `Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult` | `ValidationResult` | Returns false with "Field is required." if null/whitespace |

---

### 3.5 WPF Window/UserControl Classes

#### `Login` — `LibraryManagement/Login.xaml.vb`

| Member | Type | Access | Description |
|--------|------|--------|-------------|
| `_camera` | Field | Private ReadOnly | Camera instance for QR scanning |
| `_sendImage` | Field | Private WithEvents | DispatcherTimer for frame capture interval |
| `_delayTimer` | Field | Private WithEvents | DispatcherTimer for delays |
| `_movetxt` | Field | Private | Storyboard for text animation |
| `_admin` | Field | Private | Admin object populated from QR scan |
| `_loginService` | Field | Private ReadOnly | AdminService instance |
| `Me_Loaded()` | Method | Private | Initializes animation, starts camera and timer |
| `SendImage_Tick()` | Method | Public | Timer tick handler: captures frame, decodes QR |
| `QrScanned(str)` | Method | Public Async | Processes QR string, validates admin credentials |
| `UpdateScreen()` | Method | Private | Shows PIN entry UI after successful QR scan |
| `BtnClose_Click()` | Method | Private | Shuts down application |
| `StopAllServices()` | Method | Private | Stops camera and timer |
| `TxtPIN_PrieviewTextInput()` | Method | Private | Regex filter: digits only |
| `TxtPIN_TextChanged()` | Method | Private | PIN visual feedback + auto-login at 4 digits |
| `ClearDots()` | Method | Private | Resets PIN dot indicators to white |
| `AddNumberToPin(number)` | Method | Private | Appends digit to PIN textbox |
| Number pad click handlers (10) | Methods | Private | Button click → AddNumberToPin |

---

## 4. IDisposable Pattern Map

| Class | Implements IDisposable | SafeHandle | Dispose(Boolean) Pattern | Resources Disposed |
|-------|----------------------|------------|--------------------------|-------------------|
| `Camera` | ✅ Yes | `SafeFileHandle` | ✅ Yes | SafeHandle only (camera not disposed) |
| `QrDecoder` | ✅ Yes | `SafeFileHandle` | ✅ Yes | SafeHandle only (reader not disposed) |

> **⚠️ Issue:** Both classes implement IDisposable but their `Dispose(Boolean)` methods only dispose the `SafeFileHandle`. The actual camera (`VideoCaptureDevice`) and reader (`BarcodeReader`) resources are not disposed in the Dispose pattern.

---

> [← Back to README](../README.md) | [Interfaces →](./interfaces.md)

*Generated by ATX Comprehensive Codebase Analysis*
