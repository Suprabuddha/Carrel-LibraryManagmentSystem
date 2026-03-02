# Interfaces & Public API Contracts

> [← Back to README](../README.md) | [← Program Structure](./program-structure.md) | [Data Models →](./data-models.md)

---

## 1. Interface Implementations

### 1.1 `IDisposable` Interface

The following classes implement `System.IDisposable`:

#### Camera (`LibraryManagement/Class/Camera.vb`, line 10)

```vb
Public Class Camera
    Implements IDisposable
```

| Contract Method | Implementation | Notes |
|----------------|----------------|-------|
| `IDisposable.Dispose()` | `Public Sub Dispose()` (line 37) | Calls `Dispose(True)` + `GC.SuppressFinalize(Me)` |

**Dispose Pattern:**
- Uses `SafeFileHandle` as the managed handle resource
- Tracks disposal state with `disposed` boolean flag
- `Dispose(Boolean)` only disposes the `SafeFileHandle`, NOT the `VideoCaptureDevice`

#### QrDecoder (`LibraryManagement/Class/QRDecoder.vb`, line 10)

```vb
Public Class QrDecoder
    Implements IDisposable
```

| Contract Method | Implementation | Notes |
|----------------|----------------|-------|
| `IDisposable.Dispose()` | `Public Sub Dispose()` (line 32) | Calls `Dispose(True)` + `GC.SuppressFinalize(Me)` |

**Dispose Pattern:**
- Identical structure to Camera class
- Uses `SafeFileHandle` for managed resource tracking
- `BarcodeReader` instance is NOT disposed

---

## 2. Inheritance Contracts

### 2.1 `ValidationRule` (WPF System.Windows.Controls)

All validation classes inherit from `System.Windows.Controls.ValidationRule` and override the `Validate` method.

| Class | Source File | Override |
|-------|------------|----------|
| `IsbnLength` | `Validations/ISBNLength.vb`, line 7 | `Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult` |
| `None` | `Validations/None.vb`, line 7 | `Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult` |
| `NotEmpty` | `Validations/NotEmpty.vb`, line 4 | `Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult` |

**Contract:** `Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult`

---

## 3. Public Service API Surface

### 3.1 AdminService — Public API

| Method | Accessibility | Async | Static | Signature |
|--------|--------------|-------|--------|-----------|
| `MatchPin` | Public | No | No (instance) | `Function MatchPin(uid As String, pin As Integer) As Integer` |
| `CheckUser` | Public | No | No (instance) | `Function CheckUser(uid As String, name As String) As Integer` |
| `GetAdmin` | Friend Shared | No | Yes | `Function GetAdmin(uid As String) As ArrayList` |
| `AddAdmin` | Public Shared Async | Yes | Yes | `Function AddAdmin(admin As Object) As Task(Of Integer)` |
| `EditAdmin` | Friend Shared Async | Yes | Yes | `Function EditAdmin(admin As Object, uid As String) As Task(Of Integer)` |
| `GetLastUid` | Friend Shared | No | Yes | `Function GetLastUid() As String` |
| `ChangeSem` | Public Shared | No | Yes | `Sub ChangeSem()` |

> **Note:** `MatchPin` and `CheckUser` are instance methods; all others are `Shared` (static). Mixed instance/static design is inconsistent.

### 3.2 BookService — Public API

| Method | Accessibility | Async | Static | Signature |
|--------|--------------|-------|--------|-----------|
| `AddBook` | Friend Shared Async | Yes | Yes | `Function AddBook(book As Object, number As Integer) As Task(Of Integer)` |
| `GetBooksBorrowed` | Friend Shared | No | Yes | `Function GetBooksBorrowed(memberId As String)` → DataView |
| `GetLastAdded` | Friend Shared | No | Yes | `Function GetLastAdded() As ArrayList` |
| `Returned` | Friend Shared Async | Yes | Yes | `Function Returned(bookId As String) As Task(Of Integer)` |
| `Borrowed` | Friend Shared Async | Yes | Yes | `Function Borrowed(bookId As String, memberId As String) As Task(Of Integer)` |
| `GetBookById` | Public Shared | No | Yes | `Function GetBookById(bookId As String) As Object` |
| `GetNumber` | Public Shared | No | Yes | `Function GetNumber(isbn As String) As String` |
| `TotalBooks` | Public Shared Async | Yes | Yes | `Function TotalBooks() As Task(Of String)` |
| `TotalBooksIssued` | Public Shared Async | Yes | Yes | `Function TotalBooksIssued() As Task(Of String)` |
| `GetAvailable` | Public Shared | No | Yes | `Function GetAvailable(isbn As String) As String` |
| `EditBooks` | Public Shared Async | Yes | Yes | `Function EditBooks(book As Object) As Task(Of Integer)` |
| `Delete` | Public Shared Async | Yes | Yes | `Function Delete(uid As String) As Task(Of Integer)` |

### 3.3 MemberService — Public API

| Method | Accessibility | Async | Static | Signature |
|--------|--------------|-------|--------|-----------|
| `AddMember` | Friend Shared Async | Yes | Yes | `Function AddMember(member As Object) As Task(Of Integer)` |
| `Delete` | Friend Shared Async | Yes | Yes | `Function Delete(uid As String) As Task(Of Boolean)` |
| `TotalMembers` | Public Shared Async | Yes | Yes | `Function TotalMembers() As Task(Of String)` |
| `GetLastUid` | Friend Shared | No | Yes | `Function GetLastUid() As String` |
| `EditMember` | Friend Shared Async | Yes | Yes | `Function EditMember(uid As String, member As Object) As Task(Of Integer)` |
| `GetMember` | Friend Shared | No | Yes | `Function GetMember(uid As String)` → ArrayList |
| `GetMemberById` | Public Shared | No | Yes | `Function GetMemberById(memberId As String) As String` |

### 3.4 AuthorService — Public API

| Method | Accessibility | Async | Static | Signature |
|--------|--------------|-------|--------|-----------|
| `GetAuthors` | Public Shared | No | Yes | `Function GetAuthors() As ArrayList` |
| `AddAuthor` | Friend Shared Async | Yes (Async Sub) | Yes | `Sub AddAuthor(author As String)` |

> **⚠️ Warning:** `AddAuthor` is an `Async Sub` (fire-and-forget) — exceptions from this method cannot be caught by callers.

### 3.5 DepartmentService — Public API

| Method | Accessibility | Async | Static | Signature |
|--------|--------------|-------|--------|-----------|
| `GetDept` | Public Shared | No | Yes | `Function GetDept() As ArrayList` |
| `AddDepatment` | Friend Shared Async | Yes (Async Sub) | Yes | `Sub AddDepatment(dept As String)` |

> **⚠️ Warning:** `AddDepatment` is an `Async Sub` (fire-and-forget) — same exception-handling concern as `AddAuthor`.

---

## 4. Implicit Contracts (Dynamic / Late-Bound)

Due to `Option Strict Off` and use of dynamic `Object` parameters, several service methods accept objects with expected (but not enforced at compile time) properties:

| Service Method | Expected Object Shape |
|---------------|----------------------|
| `AdminService.AddAdmin(admin)` | `{FName, LName, Phone, Pin, SecurityQuestion, Answer}` |
| `AdminService.EditAdmin(admin, uid)` | `{FName, LName, Phone, Pin, SecurityQuestion, Answer}` |
| `BookService.AddBook(book, number)` | `{ISBN, Title, Author, Publisher, Edition, Price, Rack}` |
| `BookService.EditBooks(book)` | `{ISBN, Title, Author, Publisher, Edition, Price, Rack}` |
| `MemberService.AddMember(member)` | `{FName, LName, Phone, Dept, Sem}` |
| `MemberService.EditMember(uid, member)` | `{FName, LName, Phone, Dept, Sem}` |

---

## 5. QR Code Data Contract

The QR codes encode JSON strings with implicit contracts:

**Admin QR Code:**
```json
{"Uid": "ADM-001", "FName": "TestAdmin"}
```

**Member QR Code:** (inferred from UID prefix `MEM-`)
```json
{"Uid": "MEM-0001", "FName": "MemberName"}
```

**Book QR Code:** (inferred from UID prefix `BOOK-`)
```json
{"Uid": "BOOK-0000001", ...}
```

---

> [← Program Structure](./program-structure.md) | [Data Models →](./data-models.md)

*Generated by ATX Comprehensive Codebase Analysis*
