# Workflows

> [← Back to README](../README.md) | [← Business Logic](./business-logic.md) | [Decision Logic →](./decision-logic.md)

---

## 1. Application Startup Flow

```
[Application Launch]
       │
       ▼
┌──────────────────────┐
│ StartUp Window       │
│ • InitializeComponent│
│ • InitialConnection()│  ←── Warm-up SQL query: SELECT 'STARTUP'
│ • Task.Delay(5000)   │  ←── 5-second splash display
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Login Window         │
│ • StartCamera()      │  ←── AForge webcam init (index 0)
│ • Start Timer(0.2s)  │  ←── Begin QR scanning loop
│ • Initialize anim    │
└──────────┬───────────┘
           │ QR Scanned (admin)
           ▼
┌──────────────────────┐
│ PIN Verification     │
│ • Update screen      │
│ • Show PIN entry     │
│ • Validate 4 digits  │
└──────────┬───────────┘
           │ PIN correct
           ▼
┌──────────────────────┐
│ DashBoard Window     │
│ • Start camera/timer │
│ • Show statistics    │
│ • Continuous QR scan │
└──────────────────────┘
```

---

## 2. Book Management Flow

### 2.1 Add New Book
```
[DashBoard] → FAB Click → "Add Book"
       │
       ▼
┌──────────────────────────┐
│ BookForm                  │
│ • CmbAuthor loaded from DB│
│ • Fill: ISBN, Title, etc. │
│ • Add authors to list     │
│ • Enter copy count        │
└──────────┬───────────────┘
           │ BtnAccept Click
           ▼
┌──────────────────────────┐
│ BookForm.AddBook()        │
│ • Create JObject          │
│ • Serialize authors to JSON│
│ • Check if LblUID empty   │
│   YES → BookService.AddBook│
│   NO  → BookService.Edit  │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ BookService.AddBook()     │
│ • Serialize to JSON       │
│ • INSERT INTO JSON table  │
│   CATEGORY='BOOK'         │
│   DATA=@JSONString        │
│   NUMBER=@Number          │
└──────────┬───────────────┘
           │ (SQL Trigger fires)
           ▼
┌──────────────────────────┐
│ AddData Trigger           │
│ • Parse CATEGORY='BOOK'   │
│ • OPENJSON parses DATA    │
│ • INSERT INTO Book (×N)   │
│   with NEXT VALUE FOR seq │
└──────────┬───────────────┘
           │
           ▼
  [Snackbar: "N Book(s) Added"]
```

### 2.2 Book Borrow/Return
```
[DashBoard with MemberPopup open]
       │
       ▼ Scan Book QR
┌──────────────────────────┐
│ DashBoard.QrScanned()     │
│ • Contains("BOOK")? YES   │
│ • CheckBookInList(bookId) │
└──────┬───────────────────┘
       │
  ┌────┴────┐
  │         │
  ▼ Found   ▼ Not Found
RETURN     BORROW
  │         │
  ▼         ▼
Returned() Borrowed()
  │         │
  ▼         ▼
SET NULL   SET BorrowedBy
AVAIL=1    AVAIL=0
  │         │
  └────┬────┘
       ▼
  [Refresh MemberPopup data]
  [Restart camera/timer]
```

---

## 3. Member Management Flow

### 3.1 View Member (QR Scan)
```
[DashBoard: no dialog open]
       │
       ▼ Scan Member QR (contains "MEM")
┌──────────────────────────┐
│ MemberPopup.GetData(uid)  │
│ • MemberService.GetMember │
│ • BookService.GetBorrowed │
│ • Populate labels/list    │
│ • Generate QR image       │
│ • Open MemberPopupDialog  │
└──────────────────────────┘
       │
       ▼
  [MemberPopup visible]
  Actions: Edit, Delete, Print, Borrow/Return (scan book)
```

### 3.2 Add New Member
```
[DashBoard] → FAB Click → "Add Member"
       │
       ▼
┌──────────────────────────┐
│ MemberForm                │
│ • CmbDept loaded from DB  │
│ • Fill fields             │
└──────────┬───────────────┘
           │ BtnAccept Click
           ▼
  LblUID empty?
  YES → MemberService.AddMember (JSON table insert → trigger)
  NO  → MemberService.EditMember (direct UPDATE)
```

---

## 4. Admin Management Flow

### 4.1 View Admin (QR Scan)
```
[DashBoard: no dialog open]
       │
       ▼ Scan Admin QR (contains "ADM")
┌──────────────────────────┐
│ AdminPopup.GetData(uid)   │
│ • AdminService.GetAdmin   │
│ • Populate labels         │
│ • Generate QR image       │
│ • Open AdminPopupDialog   │
└──────────────────────────┘
       │
       ▼
  [AdminPopup visible]
  Actions: Edit, Add Admin, Change Semester, Print Card
```

### 4.2 Change Semester
```
[AdminPopup] → BtnChangeSem Click
       │
       ▼
┌──────────────────────────┐
│ ChangeSemDialog           │
│ • User types "SEMESTER"   │
│ • BtnOK enabled           │
└──────────┬───────────────┘
           │ BtnOK Click
           ▼
┌──────────────────────────┐
│ AdminService.ChangeSem()  │
│ 1. DELETE where SEM=6     │
│ 2. UPDATE SEM = SEM+1     │
│    WHERE SEM > 0           │
└──────────────────────────┘
```

---

## 5. Logout / Exit Flow

```
[DashBoard: AdminPopupDialog open]
       │
       ▼ Scan Admin QR (contains "ADM")
┌──────────────────────────┐
│ DashBoard.QrScanned()     │
│ • AdminPopupDialog.IsOpen │
│ • Contains("ADM") → true  │
│ • StopCameraAndTimer()    │
│ • Me.Close()              │
└──────────────────────────┘
       │
       ▼
  [Application exits]
```

> **Note:** Alt+F4 is disabled on DashBoard. The only exit path is scanning an admin QR while the AdminPopupDialog is open.

---

> [← Business Logic](./business-logic.md) | [Decision Logic →](./decision-logic.md)

*Generated by ATX Comprehensive Codebase Analysis*
