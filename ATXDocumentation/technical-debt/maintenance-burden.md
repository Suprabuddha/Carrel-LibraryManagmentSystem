# Maintenance Burden

> [← Security Vulnerabilities](./security-vulnerabilities.md) | [Remediation Plan →](./remediation-plan.md)

---

## 1. Architectural Maintenance Issues

### 1.1 No MVVM Pattern 🟠 High
- **Impact:** UI logic and business logic are intertwined in code-behind files
- **Consequence:** Any UI change risks breaking business logic; any logic change risks breaking UI
- **Affected Files:** All 13 `.xaml.vb` code-behind files
- **Remediation:** Introduce ViewModels with ICommand and INotifyPropertyChanged; separate data binding from code-behind

### 1.2 God Class — DashBoard 🟠 High
- **Location:** `DashBoard.xaml.vb`
- **Impact:** Single class manages: camera lifecycle, timer control, QR scanning, all dialog open/close, statistics refresh, FAB state, keyboard shortcuts
- **Consequence:** High risk of side effects from any modification; difficult to understand and maintain
- **Remediation:** Extract dialog management, camera management, and QR routing into separate classes

### 1.3 No Dependency Injection 🟠 High
- **Impact:** All service methods are `Shared` (static); cannot substitute implementations
- **Consequence:** Cannot mock services for testing; cannot swap implementations; cannot manage lifecycle
- **Remediation:** Introduce service interfaces (IBookService, IAdminService, etc.) and a DI container

### 1.4 Tight Window Coupling via Application.Current.Windows 🟡 Medium
- **Location:** `MemberForm.xaml.vb` (line 10), `MemberPopup.xaml.vb` (line 17), `AdminPopup.xaml.vb` (line 14), `Delete.xaml.vb` (line 14), `ViewBook.xaml.vb`
- **Impact:** UserControls enumerate all windows to find the DashBoard instance
- **Consequence:** Fragile — breaks if window order changes or multiple instances exist
- **Remediation:** Pass DashBoard reference via constructor or use messaging/events

---

## 2. Code Quality Issues

### 2.1 ArrayList Instead of Generic Collections 🟡 Medium
- **Location:** `AdminService.GetAdmin`, `BookService.GetLastAdded`, `BookService.GetBookById`, `MemberService.GetMember`, `AuthorService.GetAuthors`, `DepartmentService.GetDept`
- **Impact:** No type safety; requires casting; positional access (data(0), data(1)) is error-prone
- **Remediation:** Use `List(Of String)` or better yet, return strongly-typed model objects

### 2.2 Late-Bound Dynamic Objects 🟡 Medium
- **Location:** Service method parameters (`admin As Object`, `book As Object`, `member As Object`)
- **Impact:** `Option Strict Off` allows late binding but eliminates compile-time type checking
- **Consequence:** Runtime errors from typos in property names; no IntelliSense support
- **Remediation:** Define proper DTO classes; use `Option Strict On`

### 2.3 Empty Catch Blocks 🟠 Medium
- **Location:** `QRDecoder.ScanQr` (`Class/QRDecoder.vb`, lines 21-22)
- **Impact:** `ArgumentNullException` and `NullReferenceException` are silently swallowed
- **Consequence:** Masks legitimate errors during QR scanning; difficult to debug
- **Remediation:** Log exceptions even if not displaying them; or use conditional checks instead of exception-based flow

### 2.4 Async Sub (Fire-and-Forget) 🟠 High
- **Location:** `AuthorService.AddAuthor` (`Sevices/AuthorService.vb`, line 28), `DepartmentService.AddDepatment` (`Sevices/DepartmentService.vb`, line 28)
- **Impact:** Exceptions from `Async Sub` methods cannot be caught by callers
- **Consequence:** Author/department additions may fail silently; potential application crash
- **Remediation:** Change to `Async Function ... As Task`; await the result

### 2.5 No Using Statements for Disposable Objects 🟡 Medium
- **Location:** All service methods create `SqlConnection` without `Using`
- **Impact:** If exceptions occur before `Finally` block executes, connections may leak
- **Remediation:** Wrap all `SqlConnection` and `SqlCommand` in `Using` blocks

### 2.6 Commented-Out Code 🟡 Medium
- **Location:** `Card.xaml.vb` — entire class body is commented out (~30 lines)
- **Impact:** Dead code increases confusion; implies incomplete feature
- **Remediation:** Remove commented code; use version control history to recover if needed

### 2.7 GDI Handle Leak 🟡 Medium
- **Location:** `QrGenerator.ImageSourceForBitmap` (`Class/QrGenerator.vb`)
- **Impact:** `bmp.GetHbitmap()` creates a GDI handle that is never released via `DeleteObject`
- **Consequence:** Continuous QR generation will gradually consume GDI resources
- **Remediation:** Call `DeleteObject(handle)` after creating the ImageSource

---

## 3. Naming and Convention Issues

### 3.1 Typo in Folder Name ⚪ Low
- **Issue:** Service folder named `Sevices` instead of `Services`
- **Location:** `LibraryManagement/Sevices/`
- **Impact:** Confusing for new developers; looks unprofessional

### 3.2 Typo in Method Name ⚪ Low
- **Issue:** `AddDepatment` instead of `AddDepartment`
- **Location:** `DepartmentService.vb`, line 28
- **Impact:** Inconsistent API; may cause confusion

### 3.3 Inconsistent Method Access Modifiers ⚪ Low
- **Issue:** `AdminService.MatchPin` and `CheckUser` are instance methods while all others are `Shared`
- **Location:** `AdminService.vb`
- **Impact:** Inconsistent usage patterns; requires unnecessary instantiation

### 3.4 Inconsistent Casing ⚪ Low
- **Issue:** Mixed casing in variable names and method calls (e.g., `AUTHOR`, `memberID`, `UID`)
- **Location:** Throughout service layer
- **Impact:** Reduced readability

### 3.5 Magic Strings ⚪ Low
- **Issue:** String literals like `"ADM"`, `"MEM"`, `"BOOK"`, `"SEMESTER"` used without constants
- **Location:** `DashBoard.xaml.vb`, `Delete.xaml.vb`, `ChangeSemDialog.xaml.vb`
- **Impact:** Typo risk; maintenance burden if prefixes change

---

## 4. Hardcoded Values

| Value | Location | Description |
|-------|----------|-------------|
| `0` (camera index) | `Camera.vb`, line 18 | Always uses first camera; no dynamic selection |
| `6` (max semester) | `AdminService.ChangeSem` | Hardcoded semester limit |
| `0.2` (timer interval) | `Login.xaml.vb`, `DashBoard.xaml.vb` | QR scanning frequency |
| `5000` (splash delay) | `StartUp.xaml.vb` | Splash screen duration |
| `150` (QR size) | `QrGenerator.vb` | QR code pixel dimensions |
| `4` (PIN length) | `Login.xaml.vb` | PIN digit count (implicit in Select Case) |
| `2` (max books) | `CARREL.sql` | Default MAXBOOKS value |

---

## 5. Missing Infrastructure

| Missing Component | Impact | Priority |
|-------------------|--------|----------|
| Logging framework | No diagnostic information persisted | 🟠 High |
| Unit test project | Zero test coverage; regression risk | 🟠 High |
| CI/CD pipeline | No automated build/test/deploy | 🟡 Medium |
| Configuration management | Hardcoded values throughout | 🟡 Medium |
| Error handling middleware | Inconsistent error patterns | 🟡 Medium |

---

> [← Security Vulnerabilities](./security-vulnerabilities.md) | [Remediation Plan →](./remediation-plan.md)

*Generated by ATX Comprehensive Codebase Analysis*
