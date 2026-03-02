# Component Migration Order

> [← Back to README](../README.md) | [Test Specifications →](./test-specifications.md)

---

## Migration Strategy

Components should be migrated in dependency order — from least-dependent to most-dependent. This ensures each migrated component's dependencies are already available.

---

## Phase 1: Data Layer (No Application Dependencies)

### 1.1 Database Schema (`Database/CARREL.sql`)
- **Priority:** First — all other components depend on this
- **Scope:** 6 tables, 3 sequences, 1 trigger, 1 index, seed data
- **Notes:** Schema can be migrated independently; consider Entity Framework Code First for .NET 8
- **Key Decisions:**
  - Keep or replace the JSON intermediary table pattern?
  - Add missing constraints (CHECK, foreign keys)?
  - Add audit logging table?
  - Implement proper password hashing in schema

---

## Phase 2: Data Models

### 2.1 Book Model (`Class/Book.vb`)
- **Dependencies:** None
- **Scope:** 7 public fields
- **Migration Notes:** Convert to proper class with properties; add additional DB-only fields

### 2.2 Admin Model (`Login.xaml.vb` — Admin class)
- **Dependencies:** None
- **Scope:** 2 public fields
- **Migration Notes:** Extract to separate file; expand to include all admin fields

---

## Phase 3: Service Layer (Depends on Models + Database)

### 3.1 AuthorService (`Sevices/AuthorService.vb`)
- **Dependencies:** SqlClient, ConfigurationManager
- **Scope:** 2 methods
- **Migration Notes:** Simplest service; good candidate for first service migration

### 3.2 DepartmentService (`Sevices/DepartmentService.vb`)
- **Dependencies:** SqlClient, ConfigurationManager
- **Scope:** 2 methods
- **Migration Notes:** Fix typo `AddDepatment` → `AddDepartment`; convert Async Sub to Async Function

### 3.3 BookService (`Sevices/BookService.vb`)
- **Dependencies:** SqlClient, ConfigurationManager, Newtonsoft.Json
- **Scope:** 12 methods
- **Migration Notes:** Largest service; convert to Microsoft.Data.SqlClient; replace ArrayList returns with typed models

### 3.4 MemberService (`Sevices/MemberService.vb`)
- **Dependencies:** SqlClient, ConfigurationManager, Newtonsoft.Json
- **Scope:** 7 methods
- **Migration Notes:** Similar patterns to BookService

### 3.5 AdminService (`Sevices/AdminService.vb`)
- **Dependencies:** SqlClient, ConfigurationManager, Newtonsoft.Json
- **Scope:** 7 methods (including authentication)
- **Migration Notes:** Most critical — handles auth and semester change; implement password hashing

---

## Phase 4: Utility Classes (Depends on External Libraries)

### 4.1 QrGenerator (`Class/QrGenerator.vb`)
- **Dependencies:** ZXing.Net, System.Drawing
- **Scope:** 2 static methods
- **Migration Notes:** Update ZXing.Net version; fix GDI handle leak

### 4.2 QrDecoder (`Class/QRDecoder.vb`)
- **Dependencies:** ZXing.Net, System.Drawing
- **Scope:** 1 method + IDisposable
- **Migration Notes:** Fix empty catch blocks; properly dispose BarcodeReader

### 4.3 Camera (`Class/Camera.vb`)
- **Dependencies:** AForge (must be replaced)
- **Scope:** 4 methods + IDisposable
- **Migration Notes:** **Requires replacement library** (Emgu CV, OpenCvSharp, or MediaCapture). This is the highest-risk migration item.

---

## Phase 5: Validation Classes

### 5.1 IsbnLength, None, NotEmpty (`Validations/`)
- **Dependencies:** WPF ValidationRule
- **Scope:** 3 simple classes
- **Migration Notes:** Minimal changes needed; WPF ValidationRule still works in .NET 8

---

## Phase 6: UI Layer (Depends on Everything Else)

### 6.1 StartUp (`StartUp.xaml/.xaml.vb`)
- **Dependencies:** SqlClient, ConfigurationManager
- **Scope:** Splash screen + DB warmup
- **Migration Notes:** Update XAML resource references for new MaterialDesign version

### 6.2 Login (`Login.xaml/.xaml.vb`)
- **Dependencies:** Camera, QrDecoder, AdminService, Admin model
- **Scope:** Authentication flow + PIN entry
- **Migration Notes:** Separate authentication logic into ViewModel

### 6.3 DashBoard (`DashBoard.xaml/.xaml.vb`)
- **Dependencies:** ALL services, ALL forms, Camera, QrDecoder, MaterialDesign
- **Scope:** Main application hub
- **Migration Notes:** **Most complex migration**; decompose God class; implement MVVM
- **Sub-components to extract:**
  - Camera/Timer management → CameraManager class
  - QR routing → QrRoutingService
  - Dialog management → DialogService
  - Statistics → DashboardViewModel

### 6.4 All Forms and Popups
- **Order:** BookForm, MemberForm, AdminForm → MemberPopup, AdminPopup → ViewBook, Delete → ChangeSemDialog, Card, PrintPopup
- **Migration Notes:** Convert from code-behind to MVVM; remove DashBoard window enumeration coupling

---

## Migration Order Summary

```
Phase 1: Database Schema ───────────────────────────── Foundation
Phase 2: Book, Admin models ────────────────────────── Data types
Phase 3: Author/Dept → Book/Member → Admin services ── Business logic
Phase 4: QrGenerator → QrDecoder → Camera ──────────── QR infrastructure
Phase 5: Validation classes ────────────────────────── Input validation
Phase 6: StartUp → Login → DashBoard + all forms ───── UI layer
```

---

> [← Back to README](../README.md) | [Test Specifications →](./test-specifications.md)

*Generated by ATX Comprehensive Codebase Analysis*
