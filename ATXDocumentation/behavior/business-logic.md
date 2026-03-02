# Business Logic

> [← Back to README](../README.md) | [Workflows →](./workflows.md)

---

## 1. Library Management Operations

### 1.1 Book Management

#### Add Book (`BookForm.xaml.vb` → `BookService.AddBook`)
1. User fills BookForm fields: ISBN, Title, Author(s), Publisher, Edition, Price, Rack, Number of copies
2. Authors are collected into a list and serialized to JSON
3. A dynamic `JObject` is created with all book properties
4. `BookService.AddBook(book, number)` serializes the object to JSON and inserts into `JSON` table with `CATEGORY='BOOK'` and `NUMBER=count`
5. SQL trigger `AddData` on `JSON` table parses the JSON and inserts `N` records into `Book` table using `NEXT VALUE FOR BookSequence`
6. Snackbar notification confirms success with "PRINT QR" action

#### Edit Book (`ViewBook.xaml.vb` → `BookService.EditBooks`)
1. User opens ViewBook popup → clicks Edit
2. BookForm auto-fills from ViewBook data; ISBN field disabled
3. `BookService.EditBooks(book)` updates ALL books with the same ISBN (Title, Author, Publisher, Edition, Price, Rack)
4. **Note:** Edit updates by ISBN, meaning all copies of a book are updated simultaneously

#### Delete Book (`Delete.xaml.vb` → `BookService.Delete`)
1. Delete dialog opened with category="BOOK" and UID
2. User confirms → `BookService.Delete(uid)` removes single book by UID
3. ViewBookDialog is closed; snackbar notification

#### Borrow Book (`MemberPopup.xaml.vb` / `DashBoard.xaml.vb`)
1. With MemberPopup open, scan a Book QR
2. `CheckBookInList` checks if book UID is already in member's borrowed list
3. If NOT in list → `BookService.Borrowed(bookId, memberId)` sets `BORROWEDBY=memberId`, `BORROWEDON=today`, `AVAILABLE=0`
4. If IN list → `BookService.Returned(bookId)` is called instead (return flow)

#### Return Book (`MemberPopup.xaml.vb` → `BookService.Returned`)
1. Automatically triggered when scanning a book QR that is already in the member's borrowed list
2. `BookService.Returned(bookId)` sets `BORROWEDBY=NULL`, `BORROWEDON=NULL`, `AVAILABLE=1`

### 1.2 Member Management

#### Add Member (`MemberForm.xaml.vb` → `MemberService.AddMember`)
1. User fills: FName, LName, Phone, Department, Semester
2. Dynamic `JObject` created and serialized to JSON
3. `MemberService.AddMember(member)` inserts into `JSON` table with `CATEGORY='MEM'`
4. SQL trigger inserts into `Member` table with default `MAXBOOKS=2`, `DUES=0`
5. Snackbar notification with "VIEW" action to open MemberPopup

#### Edit Member (`MemberPopup.xaml.vb` → `MemberService.EditMember`)
1. MemberPopup Edit button → auto-fills MemberForm with current data
2. `MemberService.EditMember(uid, member)` updates FName, LName, Phone, Dept, Sem

#### Delete Member (`Delete.xaml.vb` → `MemberService.Delete`)
1. Delete dialog with category="MEM" and UID
2. Confirmation → `MemberService.Delete(uid)` removes member record

### 1.3 Admin Management

#### Add Admin (`AdminForm.xaml.vb` → `AdminService.AddAdmin`)
1. Fill: FName, LName, Phone, PIN, SecurityQuestion, Answer
2. `AdminService.AddAdmin(admin)` inserts into `JSON` table with `CATEGORY='ADM'`
3. Trigger creates admin record with sequence-generated ID
4. Snackbar with "PRINT" action to generate admin card

#### Edit Admin (`AdminPopup.xaml.vb` → `AdminService.EditAdmin`)
1. AdminPopup Edit button → auto-fills AdminForm
2. `AdminService.EditAdmin(admin, uid)` updates all admin fields

### 1.4 Semester Change (`ChangeSemDialog.xaml.vb` → `AdminService.ChangeSem`)
- **Rule:** User must type "SEMESTER" exactly to enable the OK button
- **Operation 1:** `DELETE Member WHERE SEM = 6` — removes all semester-6 members
- **Operation 2:** `UPDATE Member SET SEM = SEM+1 WHERE SEM > 0` — increments all remaining members' semesters
- **Business Impact:** Destructive operation that permanently deletes member records

### 1.5 Author/Department Management
- **Authors:** Added via BookForm; if author not in dropdown, `AuthorService.AddAuthor()` adds to database
- **Departments:** Added via MemberForm; if department not in dropdown, `DepartmentService.AddDepatment()` adds to database

---

## 2. Authentication Rules

### QR-Based Login (`Login.xaml.vb`)

| Step | Logic | Source Reference |
|------|-------|-----------------|
| 1. Scan QR | Camera captures frame → QrDecoder extracts string | `Login.xaml.vb`, `SendImage_Tick()` |
| 2. Validate Format | String must contain "ADM" | `QrScanned()`, line ~47 |
| 3. Deserialize | `JsonConvert.DeserializeObject(Of Admin)(str)` | `QrScanned()`, line ~49 |
| 4. Verify Credentials | `AdminService.CheckUser(uid, fname)` must return 1 | `QrScanned()`, line ~51 |
| 5. PIN Entry | 4-digit PIN entered via number pad | `TxtPIN_TextChanged()` |
| 6. PIN Verification | `AdminService.MatchPin(uid, pin)` must return 1 | `TxtPIN_TextChanged()`, line ~112 |
| 7. Access Granted | DashBoard created and shown; Login closed | `TxtPIN_TextChanged()`, line ~114 |

**Failure Modes:**
- Invalid QR (no "ADM"): MsgBox "Invalid Card! Please scan an Admin card."
- Admin not found: Background turns OrangeRed, text "Admin not found", 2s delay, rescan
- Wrong PIN: MsgBox "Wrong Pin!", PIN cleared for retry

---

## 3. Borrowing Business Rules

| Rule | Implementation | Source |
|------|---------------|--------|
| Book availability tracked by `AVAILABLE` flag | `BIT` column: 1=available, 0=borrowed | `Book` table schema |
| Borrower tracked by `BORROWEDBY` | Stores member UID (NCHAR(9)) | `BookService.Borrowed()` |
| Borrow date tracked by `BORROWEDON` | Formatted as "dd MMMM yyyy" | `BookService.Borrowed()` |
| Return clears borrower fields | Sets `BORROWEDBY=NULL`, `BORROWEDON=NULL`, `AVAILABLE=1` | `BookService.Returned()` |
| Max books per member | `MAXBOOKS` field (default 2) — NOT enforced in code | `Member` table |
| Dues tracking | `DUES` field (default 0) — NOT used in application code | `Member` table |
| Same-scan borrow/return | If book in borrowed list → return; else → borrow | `MemberPopup.CheckBookInList()` |

---

> [← Back to README](../README.md) | [Workflows →](./workflows.md)

*Generated by ATX Comprehensive Codebase Analysis*
