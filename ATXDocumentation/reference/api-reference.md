# API Reference — Service Layer Methods

> [← Back to README](../README.md) | [← Data Models](./data-models.md)

---

This document catalogs all service layer methods with their complete signatures, parameters, return types, and SQL queries executed.

## 1. AdminService (`LibraryManagement/Sevices/AdminService.vb`)

### `MatchPin(uid, pin)` — Line 16
- **Access:** `Public` (instance)
- **Async:** No
- **Parameters:** `uid As String`, `pin As Integer`
- **Returns:** `Integer` (0 or 1)
- **SQL:** `SELECT COUNT(*) FROM Admin WHERE UID=@UID AND PIN=@PIN`
- **Error Handling:** Try/Catch → MsgBox + Return False; Finally → connection.Close()

### `CheckUser(uid, name)` — Line 33
- **Access:** `Public` (instance)
- **Async:** No
- **Parameters:** `uid As String`, `name As String`
- **Returns:** `Integer` (0 or 1)
- **SQL:** `SELECT COUNT(*) FROM Admin WHERE UID=@UID AND FName=@Name`
- **Error Handling:** Try/Catch → MsgBox + Return False; Finally → connection.Close()

### `GetAdmin(uid)` — Line 50
- **Access:** `Friend Shared`
- **Async:** No
- **Parameters:** `uid As String`
- **Returns:** `ArrayList` [FName, LName, Phone, Pin, SecurityQuestion, Answer]
- **SQL:** `SELECT * FROM ADMIN WHERE UID = @UID`
- **Error Handling:** Try/Catch → Throw; Finally → connection.Close()

### `AddAdmin(admin)` — Line 72
- **Access:** `Public Shared Async`
- **Async:** Yes → `Task(Of Integer)`
- **Parameters:** `admin As Object` (dynamic: {FName, LName, Phone, Pin, SecurityQuestion, Answer})
- **Returns:** `Task(Of Integer)` (rows affected)
- **SQL:** `INSERT INTO JSON (CATEGORY,DATA) VALUES ('ADM',@JSONString)`
- **Error Handling:** Try/Catch → MsgBox + Throw; Finally → connection.Close()

### `EditAdmin(admin, uid)` — Line 91
- **Access:** `Friend Shared Async`
- **Async:** Yes → `Task(Of Integer)`
- **Parameters:** `admin As Object`, `uid As String`
- **Returns:** `Task(Of Integer)` (rows affected)
- **SQL:** `UPDATE Admin SET FNAME=@FName, LNAME=@LName, PHONE=@Phone, PIN=@Pin, SECURITYQUESTION=@SecurityQ, ANSWER=@Answer WHERE UID=@UID`
- **Error Handling:** Try/Finally → connection.Close() (no Catch)

### `GetLastUid()` — Line 112
- **Access:** `Friend Shared`
- **Async:** No
- **Returns:** `String` (last admin UID)
- **SQL:** `SELECT UID FROM ADMIN WHERE ID = (SELECT MAX(ID) FROM ADMIN)`
- **Error Handling:** Try/Catch → MsgBox + Throw; Finally → connection.Close()

### `ChangeSem()` — Line 129
- **Access:** `Public Shared`
- **Async:** No
- **Returns:** void
- **SQL #1:** `DELETE Member WHERE SEM = 6`
- **SQL #2:** `UPDATE Member SET SEM = SEM+1 WHERE SEM > 0`
- **Error Handling:** Try/Catch → MsgBox + Throw; Finally → connection.Close()

---

## 2. BookService (`LibraryManagement/Sevices/BookService.vb`)

### `AddBook(book, number)` — Line 13
- **Access:** `Friend Shared Async`
- **Parameters:** `book As Object`, `number As Integer`
- **Returns:** `Task(Of Integer)`
- **SQL:** `INSERT INTO JSON VALUES ('BOOK',@JSONString,@Number)`

### `GetBooksBorrowed(memberId)` — Line 30
- **Access:** `Friend Shared`
- **Parameters:** `memberId As String`
- **Returns:** `DataView`
- **SQL:** `SELECT UID, TITLE, BORROWEDON FROM BOOK WHERE BORROWEDBY = @memberID`

### `GetLastAdded()` — Line 49
- **Access:** `Friend Shared`
- **Returns:** `ArrayList` [ISBN, Title, Author, Publisher, Edition, Price, Rack]
- **SQL:** `SELECT * FROM BOOK WHERE ID = (SELECT MAX(ID) FROM BOOK)`

### `Returned(bookId)` — Line 72
- **Access:** `Friend Shared Async`
- **Parameters:** `bookId As String`
- **Returns:** `Task(Of Integer)`
- **SQL:** `UPDATE Book SET BORROWEDBY=NULL, BORROWEDON=NULL, AVAILABLE=1 WHERE UID=@BookID`

### `Borrowed(bookId, memberId)` — Line 92
- **Access:** `Friend Shared Async`
- **Parameters:** `bookId As String`, `memberId As String`
- **Returns:** `Task(Of Integer)`
- **SQL:** `UPDATE Book SET BORROWEDBY=@MemberID, BORROWEDON=@NOW, AVAILABLE=0 WHERE UID=@BookID`

### `GetBookById(bookId)` — Line 113
- **Access:** `Public Shared`
- **Parameters:** `bookId As String`
- **Returns:** `Object` (ArrayList with 11 fields)
- **SQL:** `SELECT * FROM BOOK WHERE UID = @BookID`

### `GetNumber(isbn)` — Line 140
- **Access:** `Public Shared`
- **Parameters:** `isbn As String`
- **Returns:** `String` (count)
- **SQL:** `SELECT COUNT(ISBN) FROM BOOK WHERE ISBN = @ISBN`

### `TotalBooks()` — Line 157
- **Access:** `Public Shared Async`
- **Returns:** `Task(Of String)` (count)
- **SQL:** `SELECT COUNT(*) FROM BOOK`

### `TotalBooksIssued()` — Line 174
- **Access:** `Public Shared Async`
- **Returns:** `Task(Of String)` (count)
- **SQL:** `SELECT COUNT(*) FROM BOOK WHERE BORROWEDBY IS NOT NULL`

### `GetAvailable(isbn)` — Line 192
- **Access:** `Public Shared`
- **Parameters:** `isbn As String`
- **Returns:** `String` (count)
- **SQL:** `SELECT COUNT(ISBN) FROM BOOK WHERE ISBN = @ISBN AND AVAILABLE = 1`

### `EditBooks(book)` — Line 212
- **Access:** `Public Shared Async`
- **Parameters:** `book As Object` (dynamic)
- **Returns:** `Task(Of Integer)`
- **SQL:** `UPDATE Book SET Title=@Title, Author=@Author, Publisher=@Publisher, Edition=@edition, Price=@Price, Rack=@Rack WHERE ISBN=@ISBN`

### `Delete(uid)` — Line 232
- **Access:** `Public Shared Async`
- **Parameters:** `uid As String`
- **Returns:** `Task(Of Integer)`
- **SQL:** `DELETE FROM Book WHERE UID = @UID`

---

## 3. MemberService (`LibraryManagement/Sevices/MemberService.vb`)

### `AddMember(member)` — Line 12
- **SQL:** `INSERT INTO JSON (CATEGORY,DATA) VALUES ('MEM',@JSONString)`

### `Delete(uid)` — Line 27
- **SQL:** `DELETE FROM Member WHERE UID = @UID`
- **Returns:** `Task(Of Boolean)`

### `TotalMembers()` — Line 42
- **SQL:** `SELECT COUNT(*) FROM Member`

### `GetLastUid()` — Line 56
- **SQL:** `SELECT UID FROM MEMBER WHERE ID = (SELECT MAX(ID) FROM MEMBER)`

### `EditMember(uid, member)` — Line 70
- **SQL:** `UPDATE Member SET FNAME=@FName, LNAME=@LName, PHONE=@Phone, DEPT=@Dept, SEM=@Sem WHERE UID=@UID`

### `GetMember(uid)` — Line 90
- **SQL:** `SELECT * FROM MEMBER WHERE UID = @UID`
- **Returns:** `ArrayList` [FName, LName, Phone, Dept, Sem, MaxBooks, Dues]

### `GetMemberById(memberId)` — Line 114
- **SQL:** `SELECT FNAME FROM MEMBER WHERE UID = @MemberID`
- **Returns:** `String`

---

## 4. AuthorService (`LibraryManagement/Sevices/AuthorService.vb`)

### `GetAuthors()` — Line 10
- **SQL:** `SELECT * FROM AUTHOR`
- **Returns:** `ArrayList` (author names)

### `AddAuthor(author)` — Line 28
- **SQL:** `INSERT INTO AUTHOR VALUES (@Author)`
- **Returns:** void (Async Sub)

---

## 5. DepartmentService (`LibraryManagement/Sevices/DepartmentService.vb`)

### `GetDept()` — Line 10
- **SQL:** `SELECT * FROM DEPT`
- **Returns:** `ArrayList` (department names)

### `AddDepatment(dept)` — Line 28
- **SQL:** `INSERT INTO DEPT VALUES (@DEPT)`
- **Returns:** void (Async Sub)

---

> [← Data Models](./data-models.md) | [Back to README](../README.md)

*Generated by ATX Comprehensive Codebase Analysis*
