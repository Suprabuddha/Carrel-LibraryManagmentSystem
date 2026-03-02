# Project Overview — Carrel Library Management System

> [← Back to README](./README.md) | [Technical Debt Report →](./technical-debt-report.md)

---

## 1. Project Summary

**Carrel** is an open-source WPF desktop application designed to manage library operations including book tracking, member management, administrator authentication, and QR code–based identification. The application provides a Material Design–styled graphical user interface for library staff to manage books, members, and borrowing workflows.

**Status:** Not production-ready (as stated by authors)

---

## 2. Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Language** | VB.NET | Visual Basic 14 (VS2017) |
| **UI Framework** | WPF (Windows Presentation Foundation) | .NET 4.6.1 |
| **Target Framework** | .NET Framework | 4.6.1 |
| **Build Tool** | MSBuild | 15.0 (Visual Studio 2017) |
| **Database** | SQL Server LocalDB | MSSQLLocalDB |
| **Solution Format** | Visual Studio Solution | Format Version 12.00 |
| **Output Type** | WinExe | — |
| **Root Namespace** | `Carrel` | — |
| **Assembly Name** | `Carrel` | — |

### External NuGet Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| AForge | 2.2.5 | Core framework for camera support |
| AForge.Video | 2.2.5 | Video capture abstraction |
| AForge.Video.DirectShow | 2.2.5 | DirectShow video device integration |
| MaterialDesignColors | 1.1.3 | Material Design color palettes |
| MaterialDesignThemes | 2.3.1.953 | Material Design WPF controls & theming |
| Newtonsoft.Json | 10.0.3 | JSON serialization/deserialization |
| ZXing.Net | 0.16.2 | QR code encoding/decoding |

### System Framework References

- `System.Configuration` — App.config access
- `System.Data` / `System.Data.SqlClient` — SQL Server connectivity
- `System.Drawing` — Image manipulation
- `System.Windows.Forms` — MessageBox and interop
- `PresentationCore`, `PresentationFramework`, `WindowsBase` — WPF runtime
- `System.Xaml` — XAML parsing

---

## 3. Project Structure

```
Carrel-LibraryManagementSystem/
├── LibraryManagement.sln                 # Visual Studio solution file
├── ReadMe.md                              # Original project readme
├── TestQR.png                             # Test QR code for default admin login
├── LICENSE                                # MIT License
├── Database/
│   └── CARREL.sql                         # Database creation script (schema + seed data)
└── LibraryManagement/                     # Main project directory
    ├── LibraryManagement.vbproj           # VB.NET project file
    ├── packages.config                    # NuGet package references
    ├── App.config                         # Application configuration (connection string)
    ├── Application.xaml / .xaml.vb        # WPF Application definition & startup
    ├── bitmap_KOY_icon.ico                # Application icon
    │
    ├── [XAML UI Windows & Code-Behind]
    │   ├── StartUp.xaml / .xaml.vb        # Splash screen window
    │   ├── Login.xaml / .xaml.vb          # QR + PIN login window
    │   ├── DashBoard.xaml / .xaml.vb      # Main dashboard (hub for all operations)
    │   ├── BookForm.xaml / .xaml.vb       # Add/Edit book form
    │   ├── MemberForm.xaml / .xaml.vb     # Add/Edit member form
    │   ├── AdminForm.xaml / .xaml.vb      # Add/Edit admin form
    │   ├── MemberPopup.xaml / .xaml.vb    # Member detail popup
    │   ├── Adminpopup.xaml / .xaml.vb     # Admin detail popup
    │   ├── ViewBook.xaml / .xaml.vb       # Book detail view
    │   ├── Delete.xaml / .xaml.vb         # Delete confirmation dialog
    │   ├── ChangeSemDialog.xaml / .xaml.vb # Change semester dialog
    │   ├── Card.xaml / .xaml.vb           # QR Card display/print
    │   └── PrintPopup.xaml / .xaml.vb     # Print popup dialog
    │
    ├── Class/                             # Domain & utility classes
    │   ├── Book.vb                        # Book data model
    │   ├── Camera.vb                      # Webcam wrapper (AForge)
    │   ├── QRDecoder.vb                   # QR code scanner (ZXing)
    │   └── QrGenerator.vb                 # QR code generator (ZXing)
    │
    ├── Sevices/                           # Service layer (note: typo in folder name)
    │   ├── AdminService.vb                # Admin CRUD + authentication operations
    │   ├── BookService.vb                 # Book CRUD + borrowing operations
    │   ├── MemberService.vb               # Member CRUD operations
    │   ├── AuthorService.vb               # Author lookup/add operations
    │   └── DepartmentService.vb           # Department lookup/add operations
    │
    ├── Validations/                       # WPF ValidationRule implementations
    │   ├── ISBNLength.vb                  # ISBN 10-digit length validation
    │   ├── None.vb                        # Pass-through (no validation)
    │   └── NotEmpty.vb                    # Non-empty string validation
    │
    ├── My Project/                        # Auto-generated project settings
    │   ├── AssemblyInfo.vb
    │   ├── app.manifest
    │   ├── Resources.resx / .Designer.vb
    │   ├── Settings.settings / .Designer.vb
    │   └── MyExtensions/MyWpfExtension.vb
    │
    └── Resources/
        └── ScannerBeep.wav                # Audio feedback for QR scanning
```

---

## 4. Source File Inventory

### 4.1 XAML UI Files (13 windows/user controls)

| File | Type | Purpose |
|------|------|---------|
| `Application.xaml` | Application | WPF Application definition, resource dictionaries |
| `StartUp.xaml` | Window | Splash screen with animated book icon |
| `Login.xaml` | Window | QR code scanning + PIN entry authentication |
| `DashBoard.xaml` | Window | Main application hub with dialogs and FABs |
| `BookForm.xaml` | UserControl | Book add/edit form |
| `MemberForm.xaml` | UserControl | Member add/edit form |
| `AdminForm.xaml` | UserControl | Admin add/edit form |
| `MemberPopup.xaml` | UserControl | Member detail popup with borrow/return actions |
| `Adminpopup.xaml` | UserControl | Admin detail popup with admin actions |
| `ViewBook.xaml` | UserControl | Book detail display |
| `Delete.xaml` | UserControl | Delete confirmation dialog |
| `ChangeSemDialog.xaml` | UserControl | Semester change confirmation dialog |
| `Card.xaml` | UserControl | QR card for printing |
| `PrintPopup.xaml` | UserControl | Print preview/popup |

### 4.2 Code-Behind Files (13 .vb files)

Each XAML file above has a corresponding `.xaml.vb` code-behind file containing event handlers, business logic, and UI manipulation code.

### 4.3 Class Layer (4 files)

| File | Class | Purpose |
|------|-------|---------|
| `Book.vb` | `Book` | Data model representing a library book |
| `Camera.vb` | `Camera` | Webcam capture wrapper using AForge (IDisposable) |
| `QRDecoder.vb` | `QrDecoder` | QR code scanning using ZXing (IDisposable) |
| `QrGenerator.vb` | `QrGenerator` | QR code image generation using ZXing |

### 4.4 Services Layer (5 files)

| File | Class | Purpose |
|------|-------|---------|
| `AdminService.vb` | `AdminService` | Admin CRUD, authentication, semester management |
| `BookService.vb` | `BookService` | Book CRUD, borrowing/returning, statistics |
| `MemberService.vb` | `MemberService` | Member CRUD, statistics |
| `AuthorService.vb` | `AuthorService` | Author list retrieval and addition |
| `DepartmentService.vb` | `DepartmentService` | Department list retrieval and addition |

### 4.5 Validation Classes (3 files)

| File | Class | Inherits | Purpose |
|------|-------|----------|---------|
| `ISBNLength.vb` | `IsbnLength` | `ValidationRule` | Validates ISBN is exactly 10 digits |
| `None.vb` | `None` | `ValidationRule` | Always returns valid (pass-through) |
| `NotEmpty.vb` | `NotEmpty` | `ValidationRule` | Validates field is not empty |

### 4.6 Database Script (1 file)

| File | Purpose |
|------|---------|
| `Database/CARREL.sql` | Complete database schema: tables, sequences, computed columns, triggers, indexes, seed data |

### 4.7 Configuration Files

| File | Purpose |
|------|---------|
| `LibraryManagement.vbproj` | MSBuild project file (VB.NET WPF) |
| `packages.config` | NuGet package references (7 packages) |
| `App.config` | Connection string, runtime configuration |

---

## 5. Key Application Characteristics

| Characteristic | Detail |
|----------------|--------|
| **Architecture** | 3-tier: UI (WPF) → Service Layer → SQL Server LocalDB |
| **UI Pattern** | Code-behind (no MVVM) |
| **Authentication** | QR code + 4-digit PIN |
| **Data Access** | Direct ADO.NET (SqlConnection/SqlCommand) |
| **JSON Pattern** | Entities serialized to JSON → inserted into JSON intermediary table → SQL trigger dispatches to target tables |
| **QR Usage** | Login authentication, entity identification (admin/member/book), card printing |
| **Theming** | Material Design via MaterialDesignInXamlToolkit |

---

> [← Back to README](./README.md) | [Architecture →](./architecture/system-overview.md)

*Generated by ATX Comprehensive Codebase Analysis*
