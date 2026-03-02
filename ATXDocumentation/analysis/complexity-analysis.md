# Complexity Analysis

> [← Code Metrics](./code-metrics.md) | [Dependency Analysis →](./dependency-analysis.md)

---

## 1. Complexity Hotspots

### 1.1 DashBoard.QrScanned() — 🔴 Very High
- **File:** `DashBoard.xaml.vb`, lines ~64-125
- **Cyclomatic Complexity:** ~12 (estimated)
- **Reason:** Nested `If/ElseIf` checking dialog state × QR content type
- **Decision Points:**
  - 4 dialog state checks (MemberPopup, AdminPopup, ViewBook, default)
  - 3 QR content type checks per state (ADM, MEM, BOOK)
  - Additional `CheckBookInList` branching within MemberPopup state
- **Maintainability Risk:** Any new dialog or QR entity type requires modifying this method

### 1.2 Login.TxtPIN_TextChanged() — 🟠 High
- **File:** `Login.xaml.vb`, lines ~93-127
- **Cyclomatic Complexity:** ~8 (estimated)
- **Reason:** `Select Case` on PIN length (0-4) with side effects at each case
- **Side Effects:** Visual dot updates, authentication call, window creation at case 4
- **Issues:** UI logic mixed with authentication logic in same handler

### 1.3 BookForm.AddBook() — 🟡 Medium
- **File:** `BookForm.xaml.vb`, lines ~48-77
- **Cyclomatic Complexity:** ~6 (estimated)
- **Reason:** Nested `If` for add vs edit + success/failure branching + snackbar callbacks
- **Issue:** Lambda callbacks inside `Enqueue` create implicit complexity

### 1.4 MemberPopup.CheckBookInList() — 🟡 Medium
- **File:** `MemberPopup.xaml.vb`, lines ~72-84
- **Cyclomatic Complexity:** ~4 (estimated)
- **Reason:** Loop over borrowed list with Contains check + async service call inside loop
- **Issue:** Async operation (`BookService.Returned`) called inside a For Each loop

### 1.5 AdminService.ChangeSem() — 🟡 Medium
- **File:** `Sevices/AdminService.vb`, lines ~129-148
- **Cyclomatic Complexity:** ~2 (estimated, but high business impact)
- **Reason:** Two destructive SQL operations executed sequentially without transaction
- **Issue:** If first query succeeds but second fails, data integrity is compromised

---

## 2. Class-Level Complexity Assessment

| Class | Complexity Rating | Reasons |
|-------|------------------|---------|
| `DashBoard` | 🔴 Very High | God class; manages all dialogs, camera, timer, QR routing, statistics |
| `Login` | 🟠 High | State machine (scanning → auth → PIN → dashboard); camera lifecycle |
| `MemberPopup` | 🟡 Medium | Borrow/return logic; edit/delete coordination with DashBoard |
| `BookForm` | 🟡 Medium | Add/edit branching; author list management; validation |
| `BookService` | 🟡 Medium | 12 methods with mixed sync/async; complex SQL for borrow/return |
| `AdminPopup` | 🟡 Medium | Multiple sub-dialogs (AdminForm, ChangeSem, PrintPopup) |
| `ViewBook` | 🟡 Low-Med | Book display with edit/delete coordination |
| `AdminService` | 🟡 Low-Med | 7 methods; mostly straightforward CRUD + semester change |
| `MemberService` | 🟢 Low | Standard CRUD operations |
| `Camera` | 🟢 Low | Simple wrapper; 4 methods |
| `QrDecoder` | 🟢 Low | Single-method scanner |
| `QrGenerator` | 🟢 Very Low | 2 static methods |
| Validations | 🟢 Very Low | Single overridden method each |

---

## 3. Coupling Metrics

### Afferent Coupling (Ca) — Who depends on this component

| Component | Ca | Depended on by |
|-----------|-----|---------------|
| `BookService` | 5 | DashBoard, BookForm, ViewBook, MemberPopup, Delete |
| `MemberService` | 5 | DashBoard, MemberForm, MemberPopup, ViewBook, Delete |
| `AdminService` | 5 | Login, DashBoard, AdminPopup, AdminForm, ChangeSemDialog |
| `Camera` | 2 | Login, DashBoard |
| `QrDecoder` | 2 | Login, DashBoard |
| `QrGenerator` | 3 | MemberPopup, AdminPopup, ViewBook |
| `DashBoard` | 1 | Login (creates it) |

### Efferent Coupling (Ce) — What does this component depend on

| Component | Ce | Depends on |
|-----------|-----|-----------|
| `DashBoard` | 12+ | Camera, QrDecoder, all services, all forms/popups, Json, MaterialDesign |
| `Login` | 5 | Camera, QrDecoder, AdminService, Admin class, Json |
| `MemberPopup` | 4 | MemberService, BookService, MemberForm, Delete |
| `BookForm` | 3 | BookService, AuthorService, DashBoard |
| `MemberForm` | 3 | MemberService, DepartmentService, DashBoard |

### Instability (I = Ce / (Ca + Ce))

| Component | Ca | Ce | I | Assessment |
|-----------|-----|-----|-----|-----------|
| `BookService` | 5 | 3 | 0.38 | Relatively stable |
| `MemberService` | 5 | 3 | 0.38 | Relatively stable |
| `AdminService` | 5 | 3 | 0.38 | Relatively stable |
| `Camera` | 2 | 2 | 0.50 | Moderate |
| `DashBoard` | 1 | 12 | 0.92 | Very unstable (expected for controller) |

---

## 4. Async Pattern Complexity

| Pattern | Count | Risk |
|---------|-------|------|
| `Async Function ... As Task(Of T)` | 12 | ✅ Safe — exceptions observable |
| `Async Sub` (fire-and-forget) | 2 | 🔴 Dangerous — exceptions unobservable |
| Synchronous methods | ~18 | ✅ N/A |
| Mixed sync call to async | Several | 🟡 Potential deadlocks |

**Specific Async Sub locations:**
1. `AuthorService.AddAuthor` — `Sevices/AuthorService.vb`, line 28
2. `DepartmentService.AddDepatment` — `Sevices/DepartmentService.vb`, line 28

---

## 5. Timer-Based Complexity

The application uses `DispatcherTimer` for continuous QR scanning, creating complex lifecycle management:

```
Timer Start → Frame Capture → QR Decode → Process Result
                                             │
                                    Stop Timer + Camera
                                             │
                                    Open Dialog / Navigate
                                             │
                                    Restart Timer + Camera
```

**Lifecycle events managing camera/timer:**
- `DashBoard`: 9 event handlers manage camera start/stop around dialog open/close
- `Login`: 3 event handlers for camera lifecycle
- Total: 12 event handlers coordinating timer/camera state

---

> [← Code Metrics](./code-metrics.md) | [Dependency Analysis →](./dependency-analysis.md)

*Generated by ATX Comprehensive Codebase Analysis*
