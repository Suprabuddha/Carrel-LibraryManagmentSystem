# Remediation Plan

> [← Maintenance Burden](./maintenance-burden.md) | [Back to Report](../technical-debt-report.md)

---

## Prioritized Action Items

Actions are organized by severity priority. No AWS-managed transformations apply to this VB.NET WPF codebase.

---

## 🔴 Priority 1: Critical — Security

### Action 1.1: Implement Password Hashing
- **What:** Replace plain text PIN storage with salted hash (bcrypt/PBKDF2)
- **Where:** `AdminService.MatchPin`, `AdminService.AddAdmin`, `AdminService.EditAdmin`, `CARREL.sql` Admin table
- **Steps:**
  1. Add a hashing library (e.g., BCrypt.Net-Next)
  2. Modify `AddAdmin` to hash PIN before storage
  3. Modify `MatchPin` to hash input and compare with stored hash
  4. Alter Admin table: change `PIN NCHAR(4)` to `PIN_HASH NVARCHAR(128)`
  5. Hash and update all existing PINs via migration script
  6. Similarly hash security question answers

### Action 1.2: Enable Database Encryption
- **What:** Set `Encrypt=True` in connection string; configure TLS for SQL Server
- **Where:** `App.config` connection string
- **Steps:**
  1. Change `Encrypt=False` to `Encrypt=True`
  2. Change `TrustServerCertificate=True` to `False` with proper cert
  3. Configure SQL Server LocalDB with TLS certificate

### Action 1.3: Remove Raw Exception Display
- **What:** Replace `MsgBox(ex.ToString())` with generic error messages
- **Where:** All service classes, Login, DashBoard
- **Steps:**
  1. Introduce a logging framework (NLog, Serilog)
  2. Replace all `MsgBox(ex.ToString())` with `Logger.Error(ex)` + user-friendly message
  3. Add global unhandled exception handler in `Application.xaml.vb`

### Action 1.4: Strengthen Authentication
- **What:** Increase PIN length, add lockout mechanism
- **Where:** `Login.xaml.vb`, Admin table schema
- **Steps:**
  1. Increase minimum PIN length to 6+ digits
  2. Add login attempt counter and lockout after N failures
  3. Add timeout between failed attempts

### Action 1.5: Implement Audit Logging
- **What:** Log all administrative actions with timestamps and admin UID
- **Where:** New audit table in database; logging calls in all service write methods
- **Steps:**
  1. Create `AuditLog` table (Timestamp, AdminUID, Action, EntityType, EntityUID, Details)
  2. Add logging calls in AddAdmin, EditAdmin, AddBook, EditBook, Delete, ChangeSem, etc.
  3. Consider trigger-based audit logging in SQL Server for tamper-resistance

---

## 🟠 Priority 2: High — Framework & Architecture

### Action 2.1: Migrate to .NET 8+
- **What:** Upgrade from .NET Framework 4.6.1 to .NET 8 LTS
- **Where:** Project file, all dependencies
- **Steps:**
  1. Convert `.vbproj` from old-style to SDK-style project format
  2. Update `TargetFramework` to `net8.0-windows`
  3. Replace `packages.config` with PackageReference format
  4. Update all NuGet packages to .NET 8-compatible versions
  5. Replace `System.Drawing` usage with `System.Drawing.Common` or alternatives
  6. Test all functionality against .NET 8 runtime

### Action 2.2: Replace AForge with Modern Camera Library
- **What:** Replace abandoned AForge with actively maintained alternative
- **Where:** `Camera.vb`, all camera-related code
- **Steps:**
  1. Evaluate alternatives: Emgu CV, OpenCvSharp, or Windows.Media.Capture
  2. Implement replacement camera wrapper maintaining same interface
  3. Update `QrDecoder` to work with new frame format if needed

### Action 2.3: Update NuGet Packages
- **What:** Update all outdated packages to latest compatible versions
- **Package Updates:**
  - MaterialDesignThemes: 2.3.1.953 → latest 5.x
  - MaterialDesignColors: 1.1.3 → latest 3.x
  - Newtonsoft.Json: 10.0.3 → 13.x (or migrate to System.Text.Json)
  - ZXing.Net: 0.16.2 → latest 0.16.x

### Action 2.4: Introduce MVVM Pattern
- **What:** Refactor code-behind into ViewModels
- **Where:** All `.xaml.vb` files
- **Steps:**
  1. Create ViewModel classes for each View
  2. Implement `INotifyPropertyChanged` for data binding
  3. Replace event handlers with `ICommand` implementations
  4. Move business logic from code-behind to ViewModels
  5. Introduce a messaging system (e.g., MVVM Light Messenger or CommunityToolkit.Mvvm)

### Action 2.5: Introduce Dependency Injection
- **What:** Define service interfaces; use DI container
- **Where:** Service layer, all consumers
- **Steps:**
  1. Create interfaces: `IAdminService`, `IBookService`, `IMemberService`, etc.
  2. Convert service methods from `Shared` to instance methods
  3. Register services in a DI container (Microsoft.Extensions.DependencyInjection)
  4. Inject services into ViewModels via constructor

### Action 2.6: Add Unit Test Project
- **What:** Create test project with tests for all service methods
- **Steps:**
  1. Add xUnit or NUnit test project to solution
  2. Write tests for all service methods (with mocked DB connections)
  3. Write tests for validation classes
  4. Write tests for QR code generation/parsing logic
  5. Integrate into CI/CD pipeline

---

## 🟡 Priority 3: Medium — Code Quality

### Action 3.1: Fix Async Sub Methods
- **What:** Convert `Async Sub` to `Async Function ... As Task`
- **Where:** `AuthorService.AddAuthor`, `DepartmentService.AddDepatment`
- **Steps:**
  1. Change method signatures to return `Task`
  2. Update callers to `Await` the result
  3. Also fix the typo: `AddDepatment` → `AddDepartment`

### Action 3.2: Replace ArrayList with Typed Collections
- **What:** Replace all `ArrayList` return types with `List(Of T)` or model objects
- **Where:** All service methods returning ArrayList
- **Steps:**
  1. Create model classes for admin details, member details, book details
  2. Update service methods to return strongly-typed objects
  3. Update consumers to use typed properties instead of positional access

### Action 3.3: Add Using Statements
- **What:** Wrap all `SqlConnection`/`SqlCommand` in `Using` blocks
- **Where:** All service methods
- **Steps:**
  1. Replace `Dim connection = New SqlConnection(...)` with `Using connection = ...`
  2. Remove manual `connection.Close()` from `Finally` blocks
  3. Ensures deterministic resource cleanup

### Action 3.4: Fix GDI Handle Leak
- **What:** Release HBITMAP handle in `QrGenerator.ImageSourceForBitmap`
- **Where:** `Class/QrGenerator.vb`
- **Steps:**
  1. Import `DeleteObject` from gdi32.dll
  2. Call `DeleteObject(handle)` after `CreateBitmapSourceFromHBitmap`

### Action 3.5: Implement Proper Logging
- **What:** Add structured logging framework
- **Where:** Application-wide
- **Steps:**
  1. Add NLog or Serilog package
  2. Configure file/console sinks
  3. Replace all `MsgBox` error calls with logger calls + user-friendly MsgBox

### Action 3.6: Remove Dead Code
- **What:** Remove commented-out code in `Card.xaml.vb`
- **Where:** `Card.xaml.vb`

### Action 3.7: Extract Hardcoded Values
- **What:** Move magic numbers and strings to configuration/constants
- **Where:** Camera index, semester limit, timer intervals, QR size, PIN length

---

## ⚪ Priority 4: Low — Naming & Conventions

### Action 4.1: Fix Typos
- Rename `Sevices/` folder → `Services/`
- Rename `AddDepatment` → `AddDepartment`

### Action 4.2: Standardize Access Modifiers
- Make `AdminService.MatchPin` and `CheckUser` either both `Shared` or both instance (prefer `Shared` for consistency)

### Action 4.3: Enable Option Strict On
- Add `<OptionStrict>On</OptionStrict>` to project file
- Fix all late-binding compilation errors with proper typing

### Action 4.4: Define Constants for Magic Strings
- Create a constants module for `"ADM"`, `"MEM"`, `"BOOK"`, `"SEMESTER"`, etc.

---

> [← Maintenance Burden](./maintenance-burden.md) | [Back to Report](../technical-debt-report.md)

*Generated by ATX Comprehensive Codebase Analysis*
