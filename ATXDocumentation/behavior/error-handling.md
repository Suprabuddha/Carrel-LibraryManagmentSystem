# Error Handling

> [← Back to README](../README.md) | [← Decision Logic](./decision-logic.md)

---

## 1. Error Handling Patterns Catalog

### Pattern 1: Try/Catch with MsgBox + Return False
**Used In:** `AdminService.MatchPin`, `AdminService.CheckUser`
```vb
Try
    connection.Open()
    Return command.ExecuteScalar()
Catch ex As Exception
    MsgBox(ex.ToString())
    Return False
Finally
    command.Connection.Close()
End Try
```
**Risk:** Exposes raw exception details to users via `MsgBox`. Returns `False` (implicitly converts to `0`) which may cause logic errors.

### Pattern 2: Try/Catch with MsgBox + Throw
**Used In:** `AdminService.AddAdmin`, `BookService.AddBook`, `MemberService.AddMember`, most service methods
```vb
Try
    connection.Open()
    Return Await query.ExecuteNonQueryAsync()
Catch ex As Exception
    MsgBox(ex.ToString())
    Throw
Finally
    query.Connection.Close()
End Try
```
**Risk:** Shows exception to user AND re-throws, meaning caller may also show a MsgBox — potential double error display.

### Pattern 3: Try/Catch with Throw Only (No MsgBox)
**Used In:** `AdminService.GetAdmin`, `BookService.GetBookById`, `MemberService.GetMember`, `MemberService.GetMemberById`
```vb
Try
    connection.Open()
    Return query.ExecuteReader
Catch ex As Exception
    Throw
Finally
    query.Connection.Close()
End Try
```
**Note:** Cleaner pattern — lets the caller handle user notification.

### Pattern 4: Try/Finally Only (No Catch)
**Used In:** `AdminService.EditAdmin`, `MemberService.EditMember`
```vb
Try
    connection.Open()
    Return Await query.ExecuteNonQueryAsync()
Finally
    query.Connection.Close()
End Try
```
**Note:** Exceptions propagate unhandled to caller. Connection always closed.

### Pattern 5: Empty Catch Blocks (Silent Swallowing)
**Used In:** `QRDecoder.ScanQr` (`Class/QRDecoder.vb`, line 21-22)
```vb
Try
    _result = _reader.Decode(frame)
    _string = _result.ToString.Trim
Catch ex As ArgumentNullException
    ' EMPTY - silently swallowed
Catch a As NullReferenceException
    ' EMPTY - silently swallowed
Catch ex As Exception
    MsgBox(ex.Message)
End Try
```
**Risk:** `ArgumentNullException` and `NullReferenceException` are silently ignored. This is intentional — frames without QR codes return null, but the pattern hides legitimate errors too.

### Pattern 6: Catch with User-Friendly Message
**Used In:** `MemberPopup.GetData`, `AdminPopup.GetData`, `ViewBook.ViewBookById`, `Camera.StartCamera`
```vb
Catch ex As Exception
    MsgBox("Member not found")  ' or "Admin not found", "Book not found!", "Camera not found!"
    _dashBoard.StartCameraAndTimer()
End Try
```
**Note:** Better UX but loses diagnostic information. Camera/timer restarted to allow continued operation.

---

## 2. Connection Management Patterns

| Pattern | Used In | Correctness |
|---------|---------|-------------|
| `Finally: connection.Close()` | All service methods | ✅ Connection always closed |
| `Using` statement | Not used anywhere | ⚠️ Should be used instead of manual close |
| Connection per method | All service methods | ⚠️ Relies on ADO.NET connection pooling |

---

## 3. Async Error Handling

### Async Function (Safe)
**Used In:** `BookService.AddBook`, `AdminService.AddAdmin`, `MemberService.AddMember`
```vb
Friend Shared Async Function AddBook(book As Object, number As Integer) As Task(Of Integer)
```
Exceptions can be observed by the caller via `Await`.

### Async Sub (Dangerous — Fire-and-Forget)
**Used In:** `AuthorService.AddAuthor`, `DepartmentService.AddDepatment`
```vb
Friend Shared Async Sub AddAuthor(author As String)
```
**⚠️ Critical Risk:** Exceptions from `Async Sub` methods cannot be caught by the caller. They will be raised on the `SynchronizationContext` and may crash the application or be silently lost.

---

## 4. Error Handling Coverage Map

| Component | Error Handler | Connection Close | Exception Detail |
|-----------|--------------|-----------------|------------------|
| `AdminService.MatchPin` | MsgBox + Return False | ✅ Finally | Raw exception |
| `AdminService.CheckUser` | MsgBox + Return False | ✅ Finally | Raw exception |
| `AdminService.GetAdmin` | Throw | ✅ Finally | Propagated |
| `AdminService.AddAdmin` | MsgBox + Throw | ✅ Finally | Raw + propagated |
| `AdminService.EditAdmin` | None (Finally only) | ✅ Finally | Propagated |
| `AdminService.GetLastUid` | MsgBox + Throw | ✅ Finally | Raw + propagated |
| `AdminService.ChangeSem` | MsgBox + Throw | ✅ Finally | Raw + propagated |
| `BookService.*` | MsgBox + Throw (most) | ✅ Finally | Raw + propagated |
| `MemberService.*` | MsgBox + Throw (most) | ✅ Finally | Raw + propagated |
| `AuthorService.AddAuthor` | MsgBox + Throw (Async Sub) | ✅ Finally | ⚠️ Unobservable |
| `DepartmentService.AddDepatment` | MsgBox + Throw (Async Sub) | ✅ Finally | ⚠️ Unobservable |
| `Camera.StartCamera` | MsgBox("Camera not found!") | N/A | User-friendly |
| `QrDecoder.ScanQr` | Mixed (empty + MsgBox) | N/A | ⚠️ Partial swallowing |
| `DashBoard.QrScanned` | MsgBox per context | N/A | Raw exception |
| `Login.QrScanned` | MsgBox | N/A | Raw exception |
| `ViewBook.ViewBookById` | MsgBox("Book not found!") | N/A | User-friendly |
| `MemberPopup.GetData` | MsgBox("Member not found") | N/A | User-friendly |
| `AdminPopup.GetData` | MsgBox("Admin not found") | N/A | User-friendly |

---

## 5. Identified Error Handling Issues

| # | Issue | Severity | Location |
|---|-------|----------|----------|
| 1 | Raw exception messages shown to users via MsgBox | 🟠 Medium | All services |
| 2 | Empty catch blocks swallow exceptions silently | 🟠 Medium | `QRDecoder.ScanQr` |
| 3 | Async Sub methods can't be awaited; exceptions lost | 🔴 High | `AuthorService`, `DepartmentService` |
| 4 | Double error display (MsgBox in service + MsgBox in caller) | 🟡 Low | Multiple call chains |
| 5 | No logging framework — errors only shown via MsgBox | 🟠 Medium | Entire codebase |
| 6 | `Return False` in integer functions (implicit type conversion) | 🟡 Low | `MatchPin`, `CheckUser` |
| 7 | No centralized error handling or global exception handler | 🟠 Medium | Application-wide |
| 8 | No `Using` statements for disposable objects | 🟠 Medium | All service methods |

---

> [← Decision Logic](./decision-logic.md) | [Back to README](../README.md)

*Generated by ATX Comprehensive Codebase Analysis*
