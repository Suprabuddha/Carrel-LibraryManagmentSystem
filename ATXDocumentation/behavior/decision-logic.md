# Decision Logic

> [← Back to README](../README.md) | [← Workflows](./workflows.md) | [Error Handling →](./error-handling.md)

---

## 1. QR Code Routing Decision Tree (`DashBoard.xaml.vb` → `QrScanned`)

The DashBoard's `QrScanned` method implements a context-sensitive routing system based on which dialog is currently open:

```
QR String Scanned
       │
       ├── MemberPopupDialog.IsOpen?
       │   ├── YES ────────────────────────────┐
       │   │   ├── Contains("BOOK")?            │
       │   │   │   ├── YES → CheckBookInList()  │
       │   │   │   │         ├── Found → Return book
       │   │   │   │         └── Not Found → Borrow book
       │   │   │   │
       │   │   ├── Contains("MEM")?             │
       │   │   │   └── YES → Close MemberPopup  │
       │   │   │                                 │
       │   │   └── ELSE → MsgBox "scan a book"  │
       │   │                                     │
       │   └── NO ─────────────────────────────┐│
       │       │                                ││
       ├── AdminPopupDialog.IsOpen?             ││
       │   ├── YES ────────────────────────┐    ││
       │   │   └── Contains("ADM")?        │    ││
       │   │       └── YES → Close app     │    ││
       │   │                               │    ││
       │   └── NO ─────────────────────┐   │    ││
       │       │                       │   │    ││
       ├── ViewBookDialog.IsOpen?      │   │    ││
       │   ├── YES ────────────────┐   │   │    ││
       │   │   └── Contains("BOOK")│   │   │    ││
       │   │       └── YES → Close │   │   │    ││
       │   │         ViewBookDialog│   │   │    ││
       │   │                       │   │   │    ││
       │   └── NO (Main context)───┘───┘───┘────┘│
       │       │                                  │
       │       ├── Contains("MEM")?               │
       │       │   └── MemberPopup.GetData()      │
       │       │                                  │
       │       ├── Contains("ADM")?               │
       │       │   └── Deserialize Admin JSON     │
       │       │       AdminPopup.GetData(uid)    │
       │       │                                  │
       │       └── Contains("BOOK")?              │
       │           └── ViewBook.ViewBookById()    │
       │
       └── [End]
```

**Source:** `DashBoard.xaml.vb`, `QrScanned()` method (lines ~64-125)

---

## 2. Add vs Edit Decision Logic

All entity forms use a hidden `LblUID` label to determine whether to add or edit:

### BookForm (`BookForm.xaml.vb`, `AddBook()`)
```
LblUID.Content == "" ?
  ├── YES → BookService.AddBook(book, number)     [INSERT via JSON table]
  └── NO  → BookService.EditBooks(book)            [UPDATE by ISBN]
```

### MemberForm (`MemberForm.xaml.vb`, `AddMember()`)
```
LblUID.Content == "" ?
  ├── YES → MemberService.AddMember(member)        [INSERT via JSON table]
  └── NO  → MemberService.EditMember(uid, member)  [UPDATE by UID]
```

### AdminForm (`AdminForm.xaml.vb`, `AddAdmin()`)
```
LblUID.Content == "" ?
  ├── YES → AdminService.AddAdmin(admin)           [INSERT via JSON table]
  └── NO  → AdminService.EditAdmin(admin, uid)     [UPDATE by UID]
```

---

## 3. Borrow/Return Decision (`MemberPopup.CheckBookInList`)

```
Scan Book QR while MemberPopup open
       │
       ▼
CheckBookInList(bookId)
       │
       ├── Iterate through BorrowedList.Items
       │   │
       │   ├── item.row("UID").Contains(bookId)?
       │   │   ├── YES → BookService.Returned(bookId)
       │   │   │         flag = True
       │   │   │
       │   │   └── NO → Continue iteration
       │   │
       │   └── End iteration
       │
       ├── flag == True?
       │   └── Return True (book was returned)
       │
       └── flag == False?
           └── Return False
                   │
                   ▼ (in DashBoard.QrScanned)
           BookService.Borrowed(bookId, memberId)
```

**Source:** `MemberPopup.xaml.vb`, `CheckBookInList()` (line ~72)

---

## 4. Login State Machine (`Login.xaml.vb`)

```
State: SCANNING
  │
  ▼ QR Decoded
  │
  ├── Contains("ADM")? NO → MsgBox "Invalid Card" → SCANNING
  │
  └── YES → Deserialize Admin JSON
        │
        ▼
  CheckUser(uid, fname) == 1?
  │
  ├── NO → Background=OrangeRed → "Admin not found" → Delay(2000) → SCANNING
  │
  └── YES → StopCamera → StopTimer

State: PIN_ENTRY
  │
  ▼ UpdateScreen() → Enable TxtPIN → Focus
  │
  ├── PIN Length < 4 → Update dot indicators (visual feedback)
  │
  └── PIN Length == 4
        │
        ├── MatchPin(uid, pin) == 1?
        │   ├── YES → StopCamera → Open DashBoard → Close Login
        │   └── NO  → MsgBox "Wrong Pin!" → Clear PIN → PIN_ENTRY
```

---

## 5. Delete Entity Decision (`Delete.xaml.vb`)

```
BtnDelete Click
  │
  ├── cat == "MEM"?
  │   └── MemberService.Delete(id)
  │       → Close MemberPopupDialog
  │       → Snackbar "Deleted Member."
  │
  └── cat == "BOOK"?
      └── BookService.Delete(id)
          → Close ViewBookDialog
          → Snackbar "Deleted Book."
```

---

## 6. Semester Change Safety Check (`ChangeSemDialog.xaml.vb`)

```
TxtSem.TextChanged
  │
  ├── TxtSem.Text == "SEMESTER"?
  │   ├── YES → BtnOK.IsEnabled = True
  │   └── NO  → BtnOK.IsEnabled = False
  │
  └── BtnOK Click → AdminService.ChangeSem()
```

**Purpose:** Requires exact text match "SEMESTER" to prevent accidental triggering of destructive operation.

---

## 7. Book Availability Display (`ViewBook.xaml.vb`)

```
data(7) [AVAILABLE field]
  │
  ├── True (1)  → LblBorrowed = "BOOK NOT ISSUED"
  │               Background = Green (127,255,0)
  │
  └── False (0) → LblBorrowed = "Borrowed By [Name] [UID] On [Date]"
                  Background = Red (227,1,1)
                  (calls MemberService.GetMemberById for name)
```

---

> [← Workflows](./workflows.md) | [Error Handling →](./error-handling.md)

*Generated by ATX Comprehensive Codebase Analysis*
