# Test Specifications

> [← Component Order](./component-order.md) | [Validation Criteria →](./validation-criteria.md)

---

## 1. Service Layer Tests

### AdminService Tests

| Test Case | Method | Input | Expected Output |
|-----------|--------|-------|-----------------|
| Valid PIN match | `MatchPin` | uid="ADM-001", pin=1234 (matching) | Returns 1 |
| Invalid PIN | `MatchPin` | uid="ADM-001", pin=9999 (wrong) | Returns 0 |
| Valid user check | `CheckUser` | uid="ADM-001", name="TEST" (matching) | Returns 1 |
| Invalid user | `CheckUser` | uid="ADM-999", name="INVALID" | Returns 0 |
| Get admin details | `GetAdmin` | uid="ADM-001" | Returns ArrayList with 6 items [FName, LName, Phone, Pin, SecurityQ, Answer] |
| Add admin | `AddAdmin` | Valid admin object | Returns 1 (rows affected) |
| Edit admin | `EditAdmin` | Valid admin object + uid | Returns 1 (rows affected) |
| Get last UID | `GetLastUid` | None | Returns string matching "ADM-XXX" pattern |
| Change semester | `ChangeSem` | None | Deletes SEM=6 members; increments remaining |

### BookService Tests

| Test Case | Method | Input | Expected Output |
|-----------|--------|-------|-----------------|
| Add single book | `AddBook` | Valid book, number=1 | Returns 1 |
| Add multiple books | `AddBook` | Valid book, number=3 | Returns 1 (JSON table insert) |
| Get borrowed books | `GetBooksBorrowed` | memberUid with borrowings | Returns DataView with UID, Title, BorrowedOn |
| Get last added | `GetLastAdded` | None | Returns ArrayList with 7 items |
| Return book | `Returned` | bookId of borrowed book | Returns 1; AVAILABLE=1, BORROWEDBY=NULL |
| Borrow book | `Borrowed` | bookId, memberId | Returns 1; AVAILABLE=0, BORROWEDBY=memberId |
| Get book by ID | `GetBookById` | Valid bookId | Returns ArrayList with 11 items |
| Count by ISBN | `GetNumber` | Valid ISBN | Returns count string |
| Total books | `TotalBooks` | None | Returns count string |
| Total issued | `TotalBooksIssued` | None | Returns count string |
| Available by ISBN | `GetAvailable` | Valid ISBN | Returns count string |
| Edit books | `EditBooks` | Valid book object | Returns row count |
| Delete book | `Delete` | Valid uid | Returns 1 |

### MemberService Tests

| Test Case | Method | Input | Expected Output |
|-----------|--------|-------|-----------------|
| Add member | `AddMember` | Valid member object | Returns 1 |
| Delete member | `Delete` | Valid uid | Returns True |
| Total members | `TotalMembers` | None | Returns count string |
| Get last UID | `GetLastUid` | None | Returns "MEM-XXXX" pattern |
| Edit member | `EditMember` | uid + member object | Returns 1 |
| Get member | `GetMember` | Valid uid | Returns ArrayList with 7 items |
| Get member by ID | `GetMemberById` | Valid memberId | Returns first name string |

### AuthorService & DepartmentService Tests

| Test Case | Method | Expected Output |
|-----------|--------|-----------------|
| Get all authors | `GetAuthors` | ArrayList of author names |
| Add new author | `AddAuthor` | Completes without error |
| Get all departments | `GetDept` | ArrayList of dept names |
| Add new department | `AddDepatment` | Completes without error |

---

## 2. Validation Class Tests

| Test Case | Class | Input | Expected |
|-----------|-------|-------|----------|
| Valid ISBN (10 digits) | IsbnLength | "1234567890" | ValidationResult(True) |
| Short ISBN (9 digits) | IsbnLength | "123456789" | ValidationResult(False, "Must be a 10 digit number") |
| Long ISBN (11 digits) | IsbnLength | "12345678901" | ValidationResult(False, "Must be a 10 digit number") |
| Empty ISBN | IsbnLength | "" | ValidationResult(False, ...) |
| None always passes | None | Any value | ValidationResult(True) |
| NotEmpty with text | NotEmpty | "Hello" | ValidationResult(True) |
| NotEmpty with empty | NotEmpty | "" | ValidationResult(False, "Field is required.") |
| NotEmpty with null | NotEmpty | Nothing | ValidationResult(False, "Field is required.") |
| NotEmpty with spaces | NotEmpty | "   " | ValidationResult(False, "Field is required.") |

---

## 3. QR Infrastructure Tests

### QrGenerator Tests

| Test Case | Input | Expected |
|-----------|-------|----------|
| Generate QR from string | "ADM-001" | Non-null ImageSource with valid bitmap |
| Generate QR from empty | "" | Should still produce valid QR |
| Generate QR from long string | JSON string | Valid 150x150 QR code |

### QrDecoder Tests

| Test Case | Input | Expected |
|-----------|-------|----------|
| Decode valid QR bitmap | Bitmap with QR code | Returns decoded string |
| Decode empty bitmap | Bitmap without QR | Returns Nothing/empty |
| Decode null frame | Nothing | Returns empty (no exception) |

---

## 4. Business Logic Tests

### Borrow/Return Logic

| Test Case | Scenario | Expected |
|-----------|----------|----------|
| Borrow available book | Book AVAILABLE=1 | AVAILABLE=0, BORROWEDBY=memberUID |
| Return borrowed book | Book in member's list | AVAILABLE=1, BORROWEDBY=NULL |
| CheckBookInList - found | Book UID in BorrowedList | Returns True (book returned) |
| CheckBookInList - not found | Book UID not in list | Returns False (borrow proceeds) |

### Semester Change Logic

| Test Case | Scenario | Expected |
|-----------|----------|----------|
| SEM=6 members deleted | 3 members with SEM=6 | All 3 deleted |
| Remaining incremented | Members with SEM 1-5 | SEM becomes 2-6 |
| SEM=0 not incremented | Members with SEM=0 | No change (WHERE SEM > 0) |

---

## 5. Database Trigger Tests

| Test Case | JSON Input | Expected |
|-----------|-----------|----------|
| Book insert via trigger | CATEGORY='BOOK', valid JSON, NUMBER=1 | 1 row in Book table |
| Batch book insert | CATEGORY='BOOK', valid JSON, NUMBER=5 | 5 rows in Book table |
| Member insert via trigger | CATEGORY='MEM', valid JSON | 1 row in Member table |
| Admin insert via trigger | CATEGORY='ADM', valid JSON | 1 row in Admin table |
| UID generation - Book | After insert | UID matches BOOK-XXXXXXX pattern |
| UID generation - Admin | After insert | UID matches ADM-XXX pattern |
| UID generation - Member | After insert | UID matches MEM-XXXX pattern |

---

> [← Component Order](./component-order.md) | [Validation Criteria →](./validation-criteria.md)

*Generated by ATX Comprehensive Codebase Analysis*
