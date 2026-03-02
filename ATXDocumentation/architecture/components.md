# Components

> [← Back to README](../README.md) | [← System Overview](./system-overview.md) | [Dependencies →](./dependencies.md)

---

## 1. UI Components

### 1.1 StartUp Window (`StartUp.xaml` / `StartUp.xaml.vb`)
- **Type:** Window (splash screen)
- **Responsibility:** Display animated splash screen, warm up database connection, transition to Login
- **Lifecycle:** Creates initial DB connection → waits 5s → opens Login → closes self
- **Dependencies:** `System.Configuration`, `System.Data.SqlClient`

### 1.2 Login Window (`Login.xaml` / `Login.xaml.vb`)
- **Type:** Window (authentication)
- **Responsibility:** QR-based admin authentication with PIN verification
- **Lifecycle:** Starts camera → continuous QR scanning → validates admin → PIN entry → opens DashBoard
- **Dependencies:** `Camera`, `QrDecoder`, `AdminService`, `Newtonsoft.Json`
- **Contains:** Number pad buttons (0-9), PIN dot indicators, camera preview area

### 1.3 DashBoard Window (`DashBoard.xaml` / `DashBoard.xaml.vb`)
- **Type:** Window (main application hub)
- **Responsibility:** Central controller for all library operations; continuous QR scanning with context-sensitive routing
- **Dependencies:** ALL services, ALL forms/popups, `Camera`, `QrDecoder`, `Newtonsoft.Json`, `MaterialDesignThemes.Wpf`
- **Contains:**
  - Floating Action Button (FAB) for add book/member
  - DialogHost containers for all popup dialogs
  - Snackbar for notifications
  - Statistics cards (total books, issued, members)
  - Embedded instances: `MemberPopup`, `AdminPopup`, `BookForm`, `MemberForm`, `ViewBook`, `Delete`, `ChangeSemDialog`, `PrintPopup`, `Card`

### 1.4 BookForm (`BookForm.xaml` / `BookForm.xaml.vb`)
- **Type:** UserControl (form)
- **Responsibility:** Add new books and edit existing books
- **Dependencies:** `BookService`, `AuthorService`

### 1.5 MemberForm (`MemberForm.xaml` / `MemberForm.xaml.vb`)
- **Type:** UserControl (form)
- **Responsibility:** Add new members and edit existing members
- **Dependencies:** `MemberService`, `DepartmentService`

### 1.6 AdminForm (`AdminForm.xaml` / `AdminForm.xaml.vb`)
- **Type:** UserControl (form)
- **Responsibility:** Add new admins and edit existing admins
- **Dependencies:** `AdminService`

### 1.7 MemberPopup (`MemberPopup.xaml` / `MemberPopup.xaml.vb`)
- **Type:** UserControl (popup dialog)
- **Responsibility:** Display member details, borrowed books list, enable borrow/return/edit/delete
- **Dependencies:** `MemberService`, `BookService`, `MemberForm`, `Delete`

### 1.8 AdminPopup (`Adminpopup.xaml` / `Adminpopup.xaml.vb`)
- **Type:** UserControl (popup dialog)
- **Responsibility:** Display admin details, access admin management (add admin, change semester, print card)
- **Dependencies:** `AdminService`, `AdminForm`, `ChangeSemDialog`, `PrintPopup`, `Card`

### 1.9 ViewBook (`ViewBook.xaml` / `ViewBook.xaml.vb`)
- **Type:** UserControl (popup dialog)
- **Responsibility:** Display book details with availability info
- **Dependencies:** `BookService`, `MemberService`, `BookForm`, `Delete`

### 1.10 Delete (`Delete.xaml` / `Delete.xaml.vb`)
- **Type:** UserControl (confirmation dialog)
- **Responsibility:** Confirm entity deletion
- **Dependencies:** `BookService`, `MemberService`

### 1.11 ChangeSemDialog (`ChangeSemDialog.xaml` / `ChangeSemDialog.xaml.vb`)
- **Type:** UserControl (confirmation dialog)
- **Responsibility:** Confirm semester change operation
- **Dependencies:** `AdminService`

### 1.12 Card (`Card.xaml` / `Card.xaml.vb`)
- **Type:** UserControl (display)
- **Responsibility:** Display QR card for printing
- **Dependencies:** `QrGenerator`
- **⚠️ Note:** Code-behind is entirely commented out

### 1.13 PrintPopup (`PrintPopup.xaml` / `PrintPopup.xaml.vb`)
- **Type:** UserControl (print dialog)
- **Responsibility:** Print preview and print functionality for QR cards
- **Dependencies:** `Card`

---

## 2. Service Components

| Component | File | Responsibility | Database Tables |
|-----------|------|---------------|-----------------|
| `AdminService` | `Sevices/AdminService.vb` | Admin CRUD, authentication (MatchPin, CheckUser), semester management | Admin, Member, JSON |
| `BookService` | `Sevices/BookService.vb` | Book CRUD, borrow/return operations, statistics | Book, JSON |
| `MemberService` | `Sevices/MemberService.vb` | Member CRUD, statistics | Member, JSON |
| `AuthorService` | `Sevices/AuthorService.vb` | Author list retrieval and addition | Author |
| `DepartmentService` | `Sevices/DepartmentService.vb` | Department list retrieval and addition | Dept |

---

## 3. QR Infrastructure Components

| Component | File | Responsibility | External Dependency |
|-----------|------|---------------|-------------------|
| `Camera` | `Class/Camera.vb` | Webcam initialization, frame capture, lifecycle | AForge.Video.DirectShow |
| `QrDecoder` | `Class/QRDecoder.vb` | QR code detection and decoding from bitmap frames | ZXing.NET |
| `QrGenerator` | `Class/QrGenerator.vb` | QR code image generation from strings | ZXing.NET |

---

## 4. Validation Components

| Component | File | Validates |
|-----------|------|-----------|
| `IsbnLength` | `Validations/ISBNLength.vb` | String length == 10 (ISBN, phone numbers) |
| `None` | `Validations/None.vb` | Always passes (no validation) |
| `NotEmpty` | `Validations/NotEmpty.vb` | String not null/whitespace |

---

## 5. Component Interaction Map

```
StartUp ──→ Login ──→ DashBoard
                         │
              ┌──────────┼──────────────────────┐
              │          │                      │
              ▼          ▼                      ▼
         BookForm   MemberForm             AdminForm
              │          │                      │
              ▼          ▼                      ▼
         BookService MemberService         AdminService
         AuthorSvc   DepartmentSvc
              │          │                      │
              └──────────┼──────────────────────┘
                         ▼
                    SQL Server LocalDB
```

---

> [← System Overview](./system-overview.md) | [Dependencies →](./dependencies.md)

*Generated by ATX Comprehensive Codebase Analysis*
