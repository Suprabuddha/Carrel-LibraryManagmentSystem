# Project Overview: Carrel Library Management System

## Project Summary

**Project Name:** Carrel Library Management System  
**Project Type:** Windows Desktop Application  
**Primary Language:** Visual Basic .NET (VB.NET)  
**Framework:** .NET Framework 4.6.1  
**UI Framework:** Windows Presentation Foundation (WPF) with Material Design  
**Database:** SQL Server LocalDB  
**Assembly Name:** Carrel  

## Technology Stack

### Core Technologies
- **Language:** Visual Basic .NET (VB.NET)
- **Framework:** .NET Framework 4.6.1 (released November 2015)
- **Platform:** Windows Desktop (WinExe)
- **UI Framework:** WPF (Windows Presentation Foundation)
- **Build Tool:** MSBuild (ToolsVersion 15.0)

### External Dependencies (NuGet Packages)

| Package | Version | Purpose | Release Date |
|---------|---------|---------|--------------|
| AForge | 2.2.5 | Video/Camera processing framework | 2013 |
| AForge.Video | 2.2.5 | Video capture and processing | 2013 |
| AForge.Video.DirectShow | 2.2.5 | DirectShow video device access | 2013 |
| MaterialDesignThemes | 2.3.1.953 | Material Design UI framework for WPF | 2018 |
| MaterialDesignColors | 1.1.3 | Color schemes for Material Design | 2017 |
| MaterialDesignThemes.MahApps | 0.0.11 | MahApps integration for Material Design | 2017 |
| Newtonsoft.Json | 10.0.3 | JSON serialization/deserialization | August 2017 |
| ZXing.Net | 0.16.2 | Barcode/QR code generation and scanning | 2018 |

### Framework Dependencies
- System.Core
- System.Data
- System.Configuration
- System.Drawing
- System.Windows.Forms
- System.Xaml
- WindowsBase
- PresentationCore
- PresentationFramework

## Project Structure

```
Carrel-LibraryManagmentSystem/
├── Database/
│   └── CARREL.sql                    # SQL Server database schema and initialization
├── LibraryManagement/                # Main application project
│   ├── Sevices/                      # Business logic layer (5 files)
│   │   ├── AdminService.vb
│   │   ├── AuthorService.vb
│   │   ├── BookService.vb
│   │   ├── DepartmentService.vb
│   │   └── MemberService.vb
│   ├── Class/                        # Utility and domain classes (4 files)
│   │   ├── Book.vb
│   │   ├── Camera.vb
│   │   ├── QRDecoder.vb
│   │   └── QrGenerator.vb
│   ├── Validations/                  # Input validation rules (3 files)
│   │   ├── ISBNLength.vb
│   │   ├── None.vb
│   │   └── NotEmpty.vb
│   ├── XAML Forms/                   # UI presentation layer (14 forms)
│   │   ├── StartUp.xaml/.vb         # Application entry point
│   │   ├── Login.xaml/.vb           # QR-based authentication
│   │   ├── DashBoard.xaml/.vb       # Main navigation dashboard
│   │   ├── BookForm.xaml/.vb        # Book management
│   │   ├── ViewBook.xaml/.vb        # Book viewing/search
│   │   ├── MemberForm.xaml/.vb      # Member registration
│   │   ├── AdminForm.xaml/.vb       # Admin management
│   │   ├── Card.xaml/.vb            # ID card generation
│   │   ├── MemberPopup.xaml/.vb     # Member details popup
│   │   ├── Adminpopup.xaml/.vb      # Admin details popup
│   │   ├── PrintPopup.xaml/.vb      # Print preview dialog
│   │   ├── ChangeSemDialog.xaml/.vb # Semester change dialog
│   │   ├── Delete.xaml/.vb          # Record deletion interface
│   │   └── Application.xaml/.vb     # Application resources
│   ├── My Project/                   # VB.NET project metadata
│   │   ├── AssemblyInfo.vb
│   │   ├── Resources.Designer.vb
│   │   ├── Settings.Designer.vb
│   │   └── MyExtensions/
│   ├── Resources/                    # Embedded resources
│   │   └── ScannerBeep.wav
│   ├── LibraryManagement.vbproj     # Project file
│   ├── packages.config               # NuGet package manifest
│   ├── App.config                    # Application configuration
│   └── bitmap_KOY_icon.ico          # Application icon
├── LibraryManagement.sln            # Visual Studio solution file
└── ReadMe.md                        # Project documentation

```

## File Metrics

### Code Distribution
- **Total VB.NET Files:** 30
  - Service Classes: 5 files
  - Utility Classes: 4 files
  - Validation Classes: 3 files
  - Form Code-Behind: 13 files
  - Generated/Project Files: 5 files
- **XAML UI Files:** 14 forms
- **SQL Database Scripts:** 1 file
- **Configuration Files:** 2 files (App.config, packages.config)

### Project Complexity Indicators
- **Forms Count:** 14 distinct user interface windows
- **Service Layer Classes:** 5 specialized service classes
- **Validation Rules:** 3 custom validation implementations
- **External Dependencies:** 8 NuGet packages
- **Target Framework:** .NET Framework 4.6.1

## Domain Overview

### Business Domain: Library Management
The system implements a comprehensive library management solution for educational institutions, featuring:

1. **Book Management**
   - Book cataloging and registration
   - ISBN validation
   - Book borrowing and returning
   - Book search and viewing

2. **Member Management**
   - Student/member registration
   - QR code-based ID card generation
   - Member lookup and management
   - Semester tracking

3. **Administrative Functions**
   - Admin user management
   - Privilege assignment
   - System administration

4. **Authentication & Security**
   - QR code-based login system
   - PIN-based authentication
   - Role-based access control

5. **Supporting Features**
   - Camera integration for QR scanning
   - Barcode/QR code generation
   - Print functionality for ID cards
   - Author and department management

## Architecture Pattern

### Three-Tier Architecture
1. **Presentation Layer:** WPF XAML forms with Material Design theming
2. **Business Logic Layer:** Service classes providing domain operations
3. **Data Access Layer:** Direct ADO.NET connections to SQL Server LocalDB

### Key Architectural Components
- **Service Layer Pattern:** Encapsulates business logic in dedicated service classes
- **Event-Driven UI:** WPF event handlers and command bindings
- **Direct Database Access:** SqlConnection and SqlCommand for data operations
- **Async/Await Pattern:** Asynchronous database operations to maintain UI responsiveness

## Configuration

### Application Configuration (App.config)
- Connection strings to SQL Server LocalDB
- Application settings
- Framework configuration

### Project Configuration
- **Target Framework:** v4.6.1
- **Output Type:** Windows Executable (WinExe)
- **Platform Target:** AnyCPU
- **Option Strict:** Off
- **Option Explicit:** On
- **Option Infer:** On

## Build and Compilation

### Build Configurations
- **Debug:** Full debug symbols, documentation generation (Carrel.xml)
- **Release:** Optimized, minimal debug info, documentation generation

### Compiler Settings
- Auto-generate binding redirects: Enabled
- Prefer 32-bit: Disabled (can run as 64-bit)
- Warnings suppressed: 42xxx series (VB.NET specific warnings)

## Development Environment

### Required Tools
- Visual Studio 2017 or later (ToolsVersion 15.0)
- .NET Framework 4.6.1 SDK
- SQL Server LocalDB
- NuGet Package Manager

### Hardware Requirements (for camera features)
- Windows desktop/laptop
- Compatible webcam (for QR code scanning via AForge)

## Database

### Database Platform
- **Type:** SQL Server LocalDB
- **Connection:** Local database instance
- **Schema:** Defined in CARREL.sql
- **Access Method:** ADO.NET (SqlConnection, SqlCommand)

### Expected Tables (based on service classes)
- BOOK - Book catalog
- MEMBER - Library members
- ADMIN - Administrative users
- AUTHOR - Book authors
- DEPARTMENT - Departments/categories
- JSON - Special table for JSON-based operations

## Integration Points

### External System Integrations
- **Camera Hardware:** DirectShow-compatible webcams via AForge
- **Barcode/QR Scanners:** ZXing.Net decoding library
- **Printer:** Windows printing subsystem for ID cards

## Project Status Indicators

### Age of Technology Stack (as of 2025)
- **.NET Framework 4.6.1:** ~10 years old (released 2015)
- **Newtonsoft.Json 10.0.3:** ~8 years old (2017)
- **AForge 2.2.5:** ~12 years old (2013, unmaintained)
- **MaterialDesignThemes 2.3.1:** ~7 years old (2018)
- **ZXing.Net 0.16.2:** ~7 years old (2018)

### Language Status
- **VB.NET:** Legacy language, limited modern development, Microsoft focus on C#

## Documentation References

For detailed information, see:
- [Architecture Documentation](architecture/system-overview.md)
- [Program Structure](reference/program-structure.md)
- [Business Logic](behavior/business-logic.md)
- [Technical Debt Report](technical-debt-report.md)
- [Database Schema](specialized/database/schema.md)

---

*This overview provides a high-level understanding of the Carrel Library Management System. For detailed analysis of components, dependencies, and migration guidance, refer to the specialized documentation sections.*
