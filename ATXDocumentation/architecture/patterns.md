# Architectural & Design Patterns

> [← Back to README](../README.md) | [← Dependencies](./dependencies.md)

---

## 1. Code-Behind Pattern (Primary UI Pattern)

**Location:** All `.xaml.vb` files

The application uses the WPF **code-behind** pattern exclusively. There is no implementation of MVVM (Model-View-ViewModel), which is the standard WPF architectural pattern.

| Characteristic | Observation |
|---------------|-------------|
| View-Logic Separation | ❌ None — business logic directly in code-behind |
| Data Binding | Minimal — direct property assignment via code |
| Commands | ❌ Not used — event handlers instead |
| ViewModels | ❌ Not present |
| Testability | ❌ UI logic cannot be unit tested |

---

## 2. Service Layer Pattern (Data Access)

**Location:** `Sevices/` directory

All database operations are encapsulated in service classes. However, these are **not** proper service abstractions:

| Characteristic | Implementation |
|---------------|----------------|
| Interface Abstraction | ❌ No interfaces defined |
| Dependency Injection | ❌ Not used — static/shared methods called directly |
| Connection Management | Per-method `New SqlConnection()` with manual `Open()`/`Close()` |
| Query Style | Inline SQL strings with parameterized values |
| Return Types | Mixed: `ArrayList`, `Object`, `DataView`, `String`, `Integer`, `Task(Of T)` |
| Async Support | Partial — some methods async, others synchronous |

---

## 3. JSON Intermediary Table Pattern

**Location:** `Database/CARREL.sql` (trigger), Service `AddBook`/`AddAdmin`/`AddMember` methods

A unique pattern where entity creation goes through a JSON intermediary:

```
Application → Serialize entity to JSON → INSERT into JSON table
                                              │
                                              ▼ (AFTER INSERT Trigger)
                                         Parse JSON category
                                              │
                                    ┌─────────┼─────────┐
                                    ▼         ▼         ▼
                                  BOOK       MEM       ADM
                                    │         │         │
                                    ▼         ▼         ▼
                              INSERT into  INSERT   INSERT
                              Book table   into     into
                                          Member   Admin
```

**Purpose:** Centralizes entity creation logic in the database trigger, allowing the application to use a single INSERT pattern regardless of entity type.

**Trade-offs:**
- ✅ Simplified application insert logic
- ❌ Complex trigger logic with OPENJSON parsing
- ❌ Debugging difficulty (logic split between app and DB)
- ❌ No transaction control from application side

---

## 4. IDisposable Pattern

**Location:** `Class/Camera.vb`, `Class/QRDecoder.vb`

Both classes implement the standard .NET Dispose pattern:

```vb
Public Sub Dispose() Implements IDisposable.Dispose
    Dispose(True)
    GC.SuppressFinalize(Me)
End Sub

Protected Overridable Sub Dispose(disposing As Boolean)
    If disposed Then Return
    If disposing Then handle.Dispose()
    disposed = True
End Sub
```

**Issues:**
- `SafeFileHandle` with `IntPtr.Zero` is a placeholder — no real handle to dispose
- Camera's `VideoCaptureDevice` is not disposed in the pattern
- QrDecoder's `BarcodeReader` is not disposed in the pattern
- `Using` statements are NOT used in callers (manual dispose calls instead)

---

## 5. Timer-Driven Polling Pattern

**Location:** `Login.xaml.vb`, `DashBoard.xaml.vb`

QR scanning uses a `DispatcherTimer` polling loop:

```
Timer Tick (every 0.2s)
    → Get camera frame (Bitmap)
    → Create new QrDecoder
    → Attempt QR decode
    → If decoded: stop timer → process result
    → If not decoded: wait for next tick
```

**Characteristics:**
- Polling interval: 200ms (configurable)
- New `QrDecoder` instance created on each tick (no reuse)
- Camera and timer stop/start managed around dialog open/close events
- Resource-intensive continuous polling

---

## 6. Singleton-Like Window Navigation Pattern

**Location:** Application flow across windows

```
StartUp → Login → DashBoard (single instance, never re-created)
```

- `StartUp` creates `Login`, then closes itself
- `Login` creates `DashBoard`, then closes itself
- `DashBoard` is the permanent window; dialogs are hosted within it
- Alt+F4 is disabled on DashBoard
- Only way to exit: scan admin QR while AdminPopupDialog is open → closes DashBoard

---

## 7. Dialog Host Pattern (Material Design)

**Location:** `DashBoard.xaml`

DashBoard uses MaterialDesign `DialogHost` controls to host popup content:

```
DashBoard
  ├── BookFormDialog (DialogHost)
  ├── MemberFormDialog (DialogHost)
  ├── MemberPopupDialog (DialogHost)
  ├── AdminPopupDialog (DialogHost)
  ├── ViewBookDialog (DialogHost)
  └── FAB (PopupBox with add actions)
```

Each dialog has `DialogOpened` and `DialogClosing` event handlers that manage camera lifecycle and FAB state.

---

## 8. Anti-Patterns Identified

| Anti-Pattern | Location | Description |
|-------------|----------|-------------|
| **God Class** | `DashBoard.xaml.vb` | Manages all dialogs, camera, timer, navigation, and statistics |
| **Primitive Obsession** | All service classes | `ArrayList` and `Object` instead of typed models |
| **Static Cling** | Service layer | All service methods are `Shared`; no abstraction possible |
| **Magic Strings** | QR routing | `Contains("ADM")`, `Contains("MEM")`, `Contains("BOOK")` |
| **Async Sub** | `AuthorService.AddAuthor`, `DepartmentService.AddDepatment` | Fire-and-forget async; exceptions silently lost |
| **Empty Catch Blocks** | `QRDecoder.ScanQr` | `ArgumentNullException` and `NullReferenceException` silently swallowed |
| **Hardcoded Values** | Multiple locations | Camera index `0`, semester limit `6`, PIN length `4` |

---

> [← Dependencies](./dependencies.md) | [Back to README](../README.md)

*Generated by ATX Comprehensive Codebase Analysis*
