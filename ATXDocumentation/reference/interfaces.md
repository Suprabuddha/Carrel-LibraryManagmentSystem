# Public API Reference

## Table of Contents
- [Overview](#overview)
- [Service APIs](#service-apis)
- [Utility APIs](#utility-apis)
- [Validation APIs](#validation-apis)
- [Data Contracts](#data-contracts)
- [Integration Points](#integration-points)

## Overview

This document catalogs all public and friend (internal) interfaces exposed by the Carrel Library Management System. The application does not use explicit interface declarations (Interface keyword) but follows a service-oriented architecture with clearly defined public APIs across service classes.

### API Organization

The application exposes APIs through three primary layers:
1. **Service Layer**: Business logic operations (BookService, MemberService, AdminService, etc.)
2. **Utility Layer**: Technical utilities (Camera, QRDecoder, QrGenerator)
3. **Validation Layer**: WPF validation rule implementations

### Access Modifiers

- **Public**: Accessible from any code
- **Friend**: Accessible within the same assembly (internal to application)
- **Private**: Accessible only within the defining class

---

## Service APIs

### BookService API

**Namespace:** Global (no explicit namespace)  
**Assembly:** Carrel.exe

#### Public Methods

##### GetBookById
Retrieves complete book information by unique identifier.

```vb
Public Shared Function GetBookById(bookId As String) As Object
```

**Parameters:**
- `bookId` (String): Unique identifier of the book

**Returns:** Object (ArrayList) containing:
- Index 0: ISBN (String)
- Index 1: Title (String)
- Index 2: Author (String)
- Index 3: Publisher (String)
- Index 4: Edition (String)
- Index 5: Price (String)
- Index 6: Rack (String)
- Index 7: Available (String) - "1" or "0"
- Index 8: BorrowedBy (String) - Member UID or empty
- Index 9: BorrowedOn (String) - Date or empty
- Index 10: AddedOn (String) - Date

**Throws:** Exception if database error occurs

**Usage Example:**
```vb
Dim bookData = BookService.GetBookById("BK001")
Dim title = bookData(1).ToString()
Dim isAvailable = bookData(7).ToString() = "1"
```

---

##### GetNumber
Returns count of books with the same ISBN.

```vb
Public Shared Function GetNumber(isbn As String) As String
```

**Parameters:**
- `isbn` (String): ISBN number to search

**Returns:** String representation of count

**Throws:** Exception with message box on database error

---

##### TotalBooks
Retrieves total count of all books in the library.

```vb
Public Async Shared Function TotalBooks() As Task(Of String)
```

**Returns:** Task(Of String) - Total book count

**Throws:** Exception with message box on database error

**Usage Example:**
```vb
Dim total = Await BookService.TotalBooks()
lblTotalBooks.Content = total
```

---

##### TotalBooksIssued
Returns count of currently borrowed books.

```vb
Public Async Shared Function TotalBooksIssued() As Task(Of String)
```

**Returns:** Task(Of String) - Count of issued books

**Throws:** Exception with message box on database error

---

##### GetAvailable
Returns count of available (not borrowed) books for a specific ISBN.

```vb
Public Shared Function GetAvailable(isbn As String) As String
```

**Parameters:**
- `isbn` (String): ISBN number

**Returns:** String representation of available count

**Throws:** Exception with message box on database error

---

##### EditBooks
Updates book information for all books with matching ISBN.

```vb
Public async Shared Function EditBooks(book As Object) As Task(Of Integer)
```

**Parameters:**
- `book` (Object): Dynamic object with properties:
  - `Title` (String)
  - `Author` (String)
  - `Publisher` (String)
  - `Edition` (Integer)
  - `Price` (Integer)
  - `Rack` (String)
  - `ISBN` (String)

**Returns:** Task(Of Integer) - Number of rows affected

**Throws:** Exception on database error

---

##### Delete
Removes a book by unique identifier.

```vb
Public Async Shared Function Delete(uid As String) As Task(Of Integer)
```

**Parameters:**
- `uid` (String): Unique identifier of book to delete

**Returns:** Task(Of Integer) - Number of rows affected (should be 1)

**Throws:** Exception with message box on database error

---

#### Friend (Internal) Methods

##### AddBook
Adds new books to the library via JSON trigger mechanism.

```vb
Friend Shared Async Function AddBook(book As Object, number As Integer) As Task(Of Integer)
```

**Parameters:**
- `book` (Object): Dynamic object containing book properties (ISBN, Title, Author, Publisher, Edition, Price, Rack)
- `number` (Integer): Quantity of books to add

**Returns:** Task(Of Integer) - Number of rows affected

**Throws:** Exception with message box on database error

**Note:** Inserts JSON serialized book into JSON table; database trigger handles insertion into BOOK table

---

##### GetBooksBorrowed
Retrieves list of books borrowed by a specific member.

```vb
Friend Shared function GetBooksBorrowed(memberId As String)
```

**Parameters:**
- `memberId` (String): Unique identifier of member

**Returns:** DataView containing columns:
- UID (Book unique ID)
- TITLE (Book title)
- BORROWEDON (Borrow date)

**Throws:** Exception with message box on database error

---

##### GetLastAdded
Retrieves details of the most recently added book.

```vb
Friend Shared Function GetLastAdded() As ArrayList
```

**Returns:** ArrayList containing (in order):
- ISBN, Title, Author, Publisher, Edition, Price, Rack

**Throws:** Exception with message box on database error

---

##### Returned
Marks a borrowed book as returned.

```vb
Friend Shared Async Function Returned(bookId As String) As Task(Of Integer)
```

**Parameters:**
- `bookId` (String): Unique identifier of book being returned

**Returns:** Task(Of Integer) - Number of rows affected (1 if successful)

**Throws:** Exception with message box on database error

**Side Effects:** Sets BORROWEDBY and BORROWEDON to NULL, sets AVAILABLE to 1

---

##### Borrowed
Records a book being borrowed by a member.

```vb
Friend Shared Async Function Borrowed(bookId As String, memberId As String) as Task(Of Integer)
```

**Parameters:**
- `bookId` (String): Unique identifier of book
- `memberId` (String): Unique identifier of member borrowing the book

**Returns:** Task(Of Integer) - Number of rows affected

**Throws:** Exception with message box on database error

**Side Effects:** Sets BORROWEDBY to memberId, BORROWEDON to current date, AVAILABLE to 0

---

### MemberService API

**Namespace:** Global  
**Assembly:** Carrel.exe

#### Public Methods

##### TotalMembers
Returns total count of registered library members.

```vb
Public Async Shared Function TotalMembers() As Task(Of String)
```

**Returns:** Task(Of String) - Total member count

**Throws:** Exception with message box on database error

---

##### GetMemberById
Retrieves member's first name by unique identifier.

```vb
Public Shared Function GetMemberById(memberId As String) As String
```

**Parameters:**
- `memberId` (String): Unique identifier of member

**Returns:** String - First name of member

**Throws:** Exception on database error

---

#### Friend (Internal) Methods

##### AddMember
Registers a new library member via JSON trigger mechanism.

```vb
Friend Async Shared Function AddMember(member As Object) As Task(Of Integer)
```

**Parameters:**
- `member` (Object): Dynamic object containing:
  - `FName` (String): First name
  - `LName` (String): Last name
  - `Phone` (String): Phone number
  - `Dept` (String): Department
  - `Sem` (Integer): Semester

**Returns:** Task(Of Integer) - Number of rows affected

**Throws:** Exception with message box on database error

**Note:** Uses JSON serialization and database trigger for insertion

---

##### Delete
Removes a member from the database.

```vb
Friend Async Shared Function Delete(uid As String) As Task(Of Boolean)
```

**Parameters:**
- `uid` (String): Unique identifier of member to delete

**Returns:** Task(Of Boolean) - True if successful (at least 1 row affected)

**Throws:** Exception with message box on database error

---

##### GetLastUid
Retrieves unique identifier of most recently added member.

```vb
Friend Shared Function GetLastUid() As String
```

**Returns:** String - UID of last member

**Throws:** Exception with message box on database error

**Usage:** Called after member registration to generate QR code for ID card

---

##### EditMember
Updates member details.

```vb
Friend Shared Async Function EditMember(uid As String, member As Object) As Task(Of Integer)
```

**Parameters:**
- `uid` (String): Unique identifier of member
- `member` (Object): Dynamic object with properties:
  - `FName` (String)
  - `LName` (String)
  - `Phone` (String)
  - `Dept` (String)
  - `Sem` (Integer)

**Returns:** Task(Of Integer) - Number of rows affected

**Throws:** Exception on database error

---

##### GetMember
Retrieves complete member information.

```vb
Friend Shared Function GetMember(uid As String)
```

**Parameters:**
- `uid` (String): Unique identifier of member

**Returns:** ArrayList containing (in order):
- FName, LName, Phone, Dept, Sem, MaxBooks, Dues

**Throws:** Exception on database error

---

### AdminService API

**Namespace:** Global  
**Assembly:** Carrel.exe

#### Public Methods

##### MatchPin
Validates admin authentication credentials (UID + PIN).

```vb
Public Function MatchPin(uid As String, pin As Integer) As Integer
```

**Parameters:**
- `uid` (String): Unique identifier from QR code
- `pin` (Integer): PIN entered by user

**Returns:** Integer - 1 if match found, 0 otherwise

**Throws:** Returns False on exception

**Usage:** Called during login after QR code scan to verify PIN

---

##### CheckUser
Validates QR code data matches database record.

```vb
Public Function CheckUser(uid As String, name As String) As Integer
```

**Parameters:**
- `uid` (String): Unique identifier from QR code
- `name` (String): First name from QR code

**Returns:** Integer - 1 if match found, 0 otherwise

**Throws:** Returns False on exception

**Usage:** First authentication step to verify QR code validity

---

#### Friend (Internal) Methods

##### GetAdmin
Retrieves complete admin user details.

```vb
Friend Shared Function GetAdmin(uid As String) As ArrayList
```

**Parameters:**
- `uid` (String): Unique identifier of admin

**Returns:** ArrayList containing:
- FName, LName, Phone, Pin, SecurityQuestion, Answer

**Throws:** Exception on database error

---

##### AddAdmin
Registers a new admin user via JSON trigger.

```vb
Public Shared Async Function AddAdmin(admin As Object) As Task(Of Integer)
```

**Parameters:**
- `admin` (Object): Dynamic object with properties:
  - `FName`, `LName`, `Phone`, `Pin`, `SecurityQuestion`, `Answer`

**Returns:** Task(Of Integer) - Number of rows affected

**Throws:** Exception with message box on database error

---

##### EditAdmin
Updates admin user details.

```vb
Friend Shared Async Function EditAdmin(admin As Object, uid As String) As Task(Of Integer)
```

**Parameters:**
- `admin` (Object): Dynamic object with admin properties
- `uid` (String): Unique identifier of admin

**Returns:** Task(Of Integer) - Number of rows affected

**Throws:** Exception on database error

---

##### GetLastUid
Retrieves UID of most recently added admin.

```vb
Friend Shared Function GetLastUid() As String
```

**Returns:** String - Admin UID for QR generation

**Throws:** Exception with message box on database error

---

#### Public Shared Methods

##### ChangeSem
Increments all member semesters and removes graduating members.

```vb
Public Shared Sub ChangeSem()
```

**Side Effects:**
- Deletes all members where SEM = 6
- Increments SEM by 1 for all remaining members where SEM > 0

**Throws:** Exception with message box on database error

**Note:** Hardcoded to 6 semesters; comment in code shows how to customize

---

### AuthorService API

**Namespace:** Global  
**Assembly:** Carrel.exe

#### Public Methods

##### GetAuthors
Retrieves list of all authors from database.

```vb
Public Shared Function GetAuthors() As ArrayList
```

**Returns:** ArrayList of author names (String)

**Throws:** Exception with message box on database error

**Usage:** Populates author dropdown in BookForm

---

#### Friend (Internal) Methods

##### AddAuthor
Adds new author to database if not already present.

```vb
Friend Shared Async Sub AddAuthor(author As String)
```

**Parameters:**
- `author` (String): Author name to add

**Returns:** Void (Sub)

**Throws:** Exception with message box on database error

---

### DepartmentService API

**Namespace:** Global  
**Assembly:** Carrel.exe

#### Public Methods

##### GetDept
Retrieves list of all departments from database.

```vb
Public Shared Function GetDept() As ArrayList
```

**Returns:** ArrayList of department names (String)

**Throws:** Exception with message box on database error

**Usage:** Populates department dropdown in MemberForm

---

#### Friend (Internal) Methods

##### AddDepatment
Adds new department to database if not already present.

```vb
Friend Shared Async Sub AddDepatment(dept As String)
```

**Parameters:**
- `dept` (String): Department name to add

**Returns:** Void (Sub)

**Throws:** Exception with message box on database error

**Note:** Method name has typo "Depatment" instead of "Department"

---

## Utility APIs

### Camera API

**Namespace:** Global  
**Implements:** IDisposable  
**Dependencies:** AForge.Video, AForge.Video.DirectShow

#### Public Fields

```vb
Public Camera As VideoCaptureDevice
Public VideoDevices As FilterInfoCollection
Public Frame As Bitmap
```

#### Public Methods

##### StartCamera
Initializes and starts webcam video capture.

```vb
Public Sub StartCamera()
```

**Side Effects:**
- Enumerates video input devices
- Starts first available camera (index 0)
- Attaches NewFrame event handler

**Throws:** Message box "Camera not found!" if no camera available

**Note:** TODO comment indicates future support for external camera selection

---

##### Capturer
Event handler that converts video frames to Bitmap.

```vb
Public Sub Capturer(sender As Object, eventArgs As NewFrameEventArgs)
```

**Parameters:**
- `sender`: Event sender (camera device)
- `eventArgs`: NewFrameEventArgs containing frame data

**Side Effects:** Updates public Frame field with current frame Bitmap

---

##### StopCamera
Stops video capture.

```vb
Public Sub StopCamera()
```

**Side Effects:** Signals camera device to stop capture

---

##### Dispose
Releases camera resources (IDisposable implementation).

```vb
Public Sub Dispose() Implements IDisposable.Dispose
```

**Usage:** Should be called in Finally block or Using statement

---

### QRDecoder API

**Namespace:** Global  
**Implements:** IDisposable  
**Dependencies:** ZXing (ZXing.Net)

#### Public Methods

##### ScanQr
Decodes QR code from camera frame bitmap.

```vb
Public Function ScanQr(frame As Bitmap) As String
```

**Parameters:**
- `frame` (Bitmap): Camera frame to scan for QR code

**Returns:** String - Decoded QR code content, or Nothing if no QR detected

**Exception Handling:**
- ArgumentNullException: Caught silently (no QR in frame)
- NullReferenceException: Caught silently (no QR in frame)
- Other exceptions: Message box displayed

**Usage Example:**
```vb
Dim decoder As New QRDecoder()
Dim qrData = decoder.ScanQr(camera.Frame)
If qrData IsNot Nothing Then
    ' Process QR data
End If
```

---

##### Dispose
Releases decoder resources (IDisposable implementation).

```vb
Public Sub Dispose() Implements IDisposable.Dispose
```

---

### QrGenerator API

**Namespace:** Global  
**Dependencies:** ZXing (ZXing.Net), System.Drawing

#### Public Shared Methods

##### Generate
Creates QR code image from string data.

```vb
public Shared Function Generate(QRstring As String) As ImageSource
```

**Parameters:**
- `QRstring` (String): Data to encode in QR code

**Returns:** ImageSource - WPF-compatible image for display in Image control

**QR Code Settings:**
- Format: QR_CODE
- Width: 150 pixels
- Height: 150 pixels

**Usage Example:**
```vb
imgQRCode.Source = QrGenerator.Generate("ADM-001|John Doe")
```

---

## Validation APIs

All validation classes inherit from `System.Windows.Controls.ValidationRule` (WPF framework).

### ISBNLength Validation

**Namespace:** Carrel.Validation  
**Inherits:** ValidationRule

#### Public Methods

##### Validate
Validates input length equals 10 characters.

```vb
Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult
```

**Parameters:**
- `value` (Object): Input value to validate
- `cultureInfo` (CultureInfo): Culture context (unused)

**Returns:** ValidationResult
- Valid: `New ValidationResult(True, "")`
- Invalid: `New ValidationResult(False, "Must be a 10 digit number")`

**Usage:** Applied to ISBN and phone number text boxes in XAML

---

### NotEmpty Validation

**Namespace:** Carrel.Validation  
**Inherits:** ValidationRule

#### Public Methods

##### Validate
Ensures input is not null, empty, or whitespace.

```vb
Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult
```

**Returns:** ValidationResult
- Valid: `ValidationResult.ValidResult`
- Invalid: `New ValidationResult(False, "Field is required.")`

**Logic:** Uses `String.IsNullOrWhiteSpace` check

---

### None Validation

**Namespace:** Carrel.Validation  
**Inherits:** ValidationRule

#### Public Methods

##### Validate
Dummy validation that always passes.

```vb
Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult
```

**Returns:** Always `New ValidationResult(True, "")`

**Purpose:** Placeholder when validation binding required but no actual validation needed

---

## Data Contracts

### Dynamic Objects

The application uses dynamic objects (not strongly-typed classes) for data transfer. Properties are accessed via indexer syntax: `object("PropertyName")`.

#### Book Object Contract

Used in: `BookService.AddBook`, `BookService.EditBooks`

```vb
' Expected properties:
object("ISBN")      ' String
object("Title")     ' String
object("Author")    ' String
object("Publisher") ' String
object("Edition")   ' Integer
object("Price")     ' Integer
object("Rack")      ' String
```

#### Member Object Contract

Used in: `MemberService.AddMember`, `MemberService.EditMember`

```vb
' Expected properties:
object("FName")  ' String - First name
object("LName")  ' String - Last name
object("Phone")  ' String - Phone number
object("Dept")   ' String - Department
object("Sem")    ' Integer - Semester
```

#### Admin Object Contract

Used in: `AdminService.AddAdmin`, `AdminService.EditAdmin`

```vb
' Expected properties:
object("FName")             ' String
object("LName")             ' String
object("Phone")             ' String
object("Pin")               ' Integer or String
object("SecurityQuestion")  ' String
object("Answer")            ' String
```

---

## Integration Points

### Database Integration

All service classes integrate with SQL Server LocalDB via ADO.NET:

**Connection String:** Retrieved from `Configuration.ConfigurationManager.ConnectionStrings("Carrel")`

**Pattern:**
```vb
Dim connection = New SqlConnection(ConfigurationManager.ConnectionStrings("Carrel").ConnectionString)
Dim query = New SqlCommand("SQL QUERY", connection)
' Add parameters
connection.Open()
' Execute query
connection.Close()
```

### External Library Integration

#### AForge Integration
- **Package:** AForge.Video, AForge.Video.DirectShow
- **Usage:** Camera class for webcam access
- **Integration Point:** DirectShow video device enumeration and capture

#### ZXing.Net Integration
- **Package:** ZXing.Net
- **Usage:** QRDecoder and QrGenerator classes
- **Integration Point:** BarcodeReader for decoding, BarcodeWriter for encoding

#### Newtonsoft.Json Integration
- **Package:** Newtonsoft.Json
- **Usage:** Service layer JSON serialization
- **Integration Point:** `JsonConvert.SerializeObject(object)` for database trigger pattern

#### MaterialDesignThemes Integration
- **Package:** MaterialDesignThemes.Wpf, MaterialDesignColors
- **Usage:** UI theming and controls
- **Integration Point:** XAML resource dictionaries and control templates

---

## Related Documentation

- [Data Models](data-models.md)
- [Program Structure](program-structure.md)
- [Business Logic](../behavior/business-logic.md)
- [Dependencies](../architecture/dependencies.md)

---

*This API reference documents all public and internal interfaces for integration and migration purposes. All method signatures, parameters, and return types are documented based on static code analysis.*
