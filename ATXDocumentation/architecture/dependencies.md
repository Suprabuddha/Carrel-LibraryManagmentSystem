# Dependency Analysis

## Table of Contents
- [Overview](#overview)
- [External Dependencies](#external-dependencies)
- [Internal Dependencies](#internal-dependencies)
- [Dependency Graph](#dependency-graph)
- [Framework Dependencies](#framework-dependencies)
- [Transitive Dependencies](#transitive-dependencies)
- [Dependency Risks](#dependency-risks)

## Overview

The Carrel Library Management System has a moderate dependency footprint with 7 direct NuGet package dependencies plus numerous .NET Framework assemblies. The application demonstrates a mix of modern (async/await) and legacy (Option Strict Off, ArrayList) patterns, creating both opportunities and challenges for migration.

### Dependency Summary

| Category | Count | Details |
|----------|-------|---------|
| Direct NuGet Dependencies | 7 | AForge (3), MaterialDesign (3), JSON (1), ZXing (1) |
| Framework Dependencies | 12+ | System.Data, WPF assemblies, etc. |
| Target Framework | 1 | .NET Framework 4.6.1 |
| Internal Service Classes | 5 | BookService, MemberService, etc. |
| Internal Utility Classes | 4 | Book, Camera, QRDecoder, QrGenerator |

---

## External Dependencies

### NuGet Package Dependencies

All dependencies are defined in `packages.config`:

#### 1. AForge Framework (Video Processing)

```xml
<package id="AForge" version="2.2.5" targetFramework="net461" />
<package id="AForge.Video" version="2.2.5" targetFramework="net461" />
<package id="AForge.Video.DirectShow" version="2.2.5" targetFramework="net461" />
```

**Purpose:** Webcam capture for QR code scanning  
**Version:** 2.2.5 (Released: 2013)  
**Age:** ~12 years old  
**Maintenance Status:** ⚠️ **UNMAINTAINED** - No updates since 2013  
**License:** LGPL v3 (open source)

**Usage in Application:**
- Camera.vb: DirectShow video device enumeration and capture
- NewFrame event handling for frame-by-frame capture
- Bitmap frame extraction

**Components Used:**
- `AForge.dll` - Core framework
- `AForge.Video.dll` - Video processing
- `AForge.Video.DirectShow.dll` - DirectShow device access

**Known Issues:**
- No support for modern video APIs (MediaCapture, etc.)
- Limited cross-platform capability
- Potential compatibility issues with Windows 10/11
- No .NET Core/.NET 5+ support

**Risk Level:** 🔴 **HIGH**
- Unmaintained for 12+ years
- No security updates
- May break on future Windows versions
- Blocks migration to .NET Core/5+

---

#### 2. MaterialDesignThemes (UI Framework)

```xml
<package id="MaterialDesignColors" version="1.1.3" targetFramework="net461" />
<package id="MaterialDesignThemes" version="2.3.1.953" targetFramework="net461" />
<package id="MaterialDesignThemes.MahApps" version="0.0.11" targetFramework="net461" />
```

**Purpose:** Material Design UI theming for WPF  
**Versions:** 
- MaterialDesignColors: 1.1.3 (2017)
- MaterialDesignThemes: 2.3.1.953 (2018)
- MaterialDesignThemes.MahApps: 0.0.11 (2017)  
**Age:** ~7-8 years old  
**Maintenance Status:** ⚠️ **OUTDATED** - Active project but using very old version  
**Latest Version:** 4.9.0+ (as of 2024)  
**License:** MIT (open source)

**Usage in Application:**
- Application.xaml: Theme resource dictionaries
- XAML controls: Material Design styled buttons, textboxes, dialogs
- Color schemes throughout UI

**Components Used:**
- `MaterialDesignThemes.Wpf.dll` - Main theme engine
- `MaterialDesignColors.dll` - Color palette definitions
- `MaterialDesignThemes.MahApps.dll` - MahApps integration

**Current vs Latest:**
```
Current: 2.3.1.953 (2018)
Latest:  4.9.0+ (2024)
Gap:     ~6 major versions behind
```

**Risk Level:** 🟡 **MEDIUM**
- Significant version lag (6+ years)
- Missing new Material Design 3 features
- Potential security vulnerabilities in old version
- Breaking API changes in newer versions
- Upgrade path requires significant testing

---

#### 3. Newtonsoft.Json (JSON Serialization)

```xml
<package id="Newtonsoft.Json" version="10.0.3" targetFramework="net461" />
```

**Purpose:** JSON serialization for database trigger pattern  
**Version:** 10.0.3 (Released: August 2017)  
**Age:** ~8 years old  
**Maintenance Status:** ⚠️ **OUTDATED** - Active project but old version  
**Latest Version:** 13.0.3+ (as of 2024)  
**License:** MIT (open source)

**Usage in Application:**
- BookService.vb: Serialize book objects to JSON
- MemberService.vb: Serialize member objects to JSON
- AdminService.vb: Serialize admin objects to JSON
- Pattern: `JsonConvert.SerializeObject(object)` → Database JSON column

**Current vs Latest:**
```
Current: 10.0.3 (2017)
Latest:  13.0.3 (2024)
Gap:     3 major versions behind
```

**Known Vulnerabilities:**
- CVE-2024-21907 (High Severity) - Affects versions < 13.0.1
- Denial of Service vulnerability
- Fixed in version 13.0.1

**Risk Level:** 🔴 **HIGH**
- Known security vulnerability (DoS)
- 3 major versions behind
- Easy upgrade path (backwards compatible)
- **RECOMMENDED: Immediate upgrade to 13.0.3+**

**Alternative Consideration:**
- System.Text.Json (built-in to .NET Core/.NET 5+)
- Better performance, no external dependency
- Requires code changes for migration

---

#### 4. ZXing.Net (Barcode/QR Code Library)

```xml
<package id="ZXing.Net" version="0.16.2" targetFramework="net461" />
```

**Purpose:** QR code generation and scanning  
**Version:** 0.16.2 (Released: 2018)  
**Age:** ~7 years old  
**Maintenance Status:** ⚠️ **OUTDATED** - Active project but old version  
**Latest Version:** 0.16.9+ (as of 2024)  
**License:** Apache 2.0 (open source)

**Usage in Application:**
- QRDecoder.vb: Decode QR from camera Bitmap using BarcodeReader
- QrGenerator.vb: Generate QR code Bitmap using BarcodeWriter
- Login.xaml.vb: QR-based authentication
- Card.xaml.vb: ID card QR generation

**Components Used:**
- `zxing.dll` - Core barcode processing
- `zxing.presentation.dll` - WPF presentation helpers

**Current vs Latest:**
```
Current: 0.16.2 (2018)
Latest:  0.16.9 (2024)
Gap:     7 patch versions behind
```

**Risk Level:** 🟡 **MEDIUM**
- Moderately outdated
- Patch versions may include bug fixes
- No known critical vulnerabilities
- Upgrade recommended for bug fixes

---

### Dependency Version Matrix

| Package | Current | Released | Age | Latest | Gap | Risk |
|---------|---------|----------|-----|--------|-----|------|
| AForge | 2.2.5 | 2013 | 12y | 2.2.5 | N/A (unmaintained) | 🔴 HIGH |
| AForge.Video | 2.2.5 | 2013 | 12y | 2.2.5 | N/A (unmaintained) | 🔴 HIGH |
| AForge.Video.DirectShow | 2.2.5 | 2013 | 12y | 2.2.5 | N/A (unmaintained) | 🔴 HIGH |
| MaterialDesignThemes | 2.3.1.953 | 2018 | 7y | 4.9.0+ | ~6 major | 🟡 MEDIUM |
| MaterialDesignColors | 1.1.3 | 2017 | 8y | 2.3.0+ | ~1 major | 🟡 MEDIUM |
| MaterialDesignThemes.MahApps | 0.0.11 | 2017 | 8y | 0.3.0+ | Minor | 🟡 MEDIUM |
| Newtonsoft.Json | 10.0.3 | 2017 | 8y | 13.0.3 | 3 major | 🔴 HIGH |
| ZXing.Net | 0.16.2 | 2018 | 7y | 0.16.9 | 7 patch | 🟡 MEDIUM |

---

## Framework Dependencies

### .NET Framework 4.6.1

**Target Framework:** .NET Framework 4.6.1  
**Released:** November 2015  
**Age:** ~10 years old  
**Status:** ⚠️ **OUT OF SUPPORT** (as of April 2022)  
**Current LTS:** .NET Framework 4.8.1 (last version of .NET Framework)

**Support Timeline:**
- .NET Framework 4.6.1: **Out of support since April 26, 2022**
- .NET Framework 4.8: In support until Windows EOL
- .NET Framework 4.8.1: Current final version

**Migration Path:**
1. Short-term: Upgrade to .NET Framework 4.8.1
2. Long-term: Migrate to .NET 6/8 (LTS versions)

**Risk Level:** 🔴 **HIGH**
- No longer receiving security updates
- Missing 10 years of .NET improvements
- Blocks access to modern C#/VB.NET features

---

### System Assemblies

**Referenced Framework Assemblies:**

```xml
<!-- Core .NET -->
<Reference Include="System" />
<Reference Include="System.Core" />
<Reference Include="System.Data" />
<Reference Include="System.Configuration" />

<!-- WPF -->
<Reference Include="System.Xaml" />
<Reference Include="WindowsBase" />
<Reference Include="PresentationCore" />
<Reference Include="PresentationFramework" />

<!-- Windows Forms (limited use) -->
<Reference Include="System.Windows.Forms" />

<!-- Graphics -->
<Reference Include="System.Drawing" />
```

**Assembly Dependencies:**

| Assembly | Purpose | Scope |
|----------|---------|-------|
| System | Core .NET types | Global |
| System.Core | LINQ, Async/Await | Global |
| System.Data | ADO.NET data access | Service layer |
| System.Data.SqlClient | SQL Server connectivity | Service layer |
| System.Configuration | App.config access | Service layer |
| System.Xaml | XAML parsing | UI layer |
| WindowsBase | WPF base classes | UI layer |
| PresentationCore | WPF core | UI layer |
| PresentationFramework | WPF controls | UI layer |
| System.Drawing | GDI+ graphics (Bitmap) | Camera, QR |
| System.Windows.Forms | SoundPlayer | Audio notifications |

---

## Internal Dependencies

### Service Layer Dependencies

#### BookService Dependencies
```
BookService
├── System.Data.SqlClient (database access)
├── Newtonsoft.Json (JSON serialization)
├── Configuration.ConfigurationManager (connection string)
└── No internal class dependencies
```

**Consumers:**
- BookForm.xaml.vb (CRUD operations)
- ViewBook.xaml.vb (search & view)
- DashBoard.xaml.vb (statistics)
- Delete.xaml.vb (deletion)
- MemberPopup.xaml.vb (borrowed books)

---

#### MemberService Dependencies
```
MemberService
├── System.Data.SqlClient
├── Newtonsoft.Json
├── Configuration.ConfigurationManager
└── No internal class dependencies
```

**Consumers:**
- MemberForm.xaml.vb (CRUD operations)
- DashBoard.xaml.vb (statistics)
- Card.xaml.vb (UID retrieval)
- MemberPopup.xaml.vb (member details)
- Delete.xaml.vb (deletion)

---

#### AdminService Dependencies
```
AdminService
├── System.Data.SqlClient
├── Newtonsoft.Json
├── Configuration.ConfigurationManager
└── No internal class dependencies
```

**Consumers:**
- AdminForm.xaml.vb (CRUD operations)
- Login.xaml.vb (authentication)
- Adminpopup.xaml.vb (admin details)
- Card.xaml.vb (UID retrieval)
- ChangeSemDialog.xaml.vb (semester update)

---

#### AuthorService Dependencies
```
AuthorService
├── System.Data.SqlClient
├── Configuration.ConfigurationManager
└── No internal class dependencies
```

**Consumers:**
- BookForm.xaml.vb (author dropdown)

---

#### DepartmentService Dependencies
```
DepartmentService
├── System.Data.SqlClient
├── Configuration.ConfigurationManager
└── No internal class dependencies
```

**Consumers:**
- MemberForm.xaml.vb (department dropdown)

---

### Utility Layer Dependencies

#### Camera Dependencies
```
Camera
├── AForge.Video (video processing)
├── AForge.Video.DirectShow (device access)
├── System.Drawing (Bitmap)
└── Implements: IDisposable
```

**Consumers:**
- Login.xaml.vb (QR scanning)
- QRDecoder (frame processing)

---

#### QRDecoder Dependencies
```
QRDecoder
├── ZXing (barcode reading)
├── System.Drawing (Bitmap)
├── Internal: Camera (composition, not inheritance)
└── Implements: IDisposable
```

**Consumers:**
- Login.xaml.vb (authentication QR scan)
- ViewBook.xaml.vb (book/member QR scan)

---

#### QrGenerator Dependencies
```
QrGenerator
├── ZXing (barcode writing)
├── System.Drawing (Bitmap creation)
├── System.Windows.Interop (Bitmap to ImageSource)
└── No internal class dependencies
```

**Consumers:**
- Card.xaml.vb (ID card QR generation)

---

#### Book Dependencies
```
Book (Domain Model)
└── No dependencies (plain data class)
```

**Consumers:**
- BookForm.xaml.vb (data binding)
- Service layer (data transfer)

---

### Validation Layer Dependencies

```
Carrel.Validation.ISBNLength
├── Inherits: System.Windows.Controls.ValidationRule
└── System.Globalization.CultureInfo

Carrel.Validation.NotEmpty
├── Inherits: System.Windows.Controls.ValidationRule
└── System.Globalization.CultureInfo

Carrel.Validation.None
├── Inherits: System.Windows.Controls.ValidationRule
└── System.Globalization.CultureInfo
```

**Consumers:**
- BookForm.xaml (ISBN validation)
- MemberForm.xaml (phone validation)
- All forms with required fields

---

## Dependency Graph

### High-Level Dependency Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│                   (14 XAML Forms + VB)                       │
└─────────────────────────────────────────────────────────────┘
              ↓                ↓                ↓
    ┌─────────────┐  ┌────────────────┐  ┌──────────────┐
    │  Services   │  │   Utilities    │  │ Validations  │
    │  (5 classes)│  │  (4 classes)   │  │ (3 classes)  │
    └─────────────┘  └────────────────┘  └──────────────┘
         ↓                   ↓                    ↓
    ┌─────────────┐  ┌────────────────┐  ┌──────────────┐
    │ ADO.NET +   │  │ AForge +       │  │ WPF          │
    │ Json.NET    │  │ ZXing          │  │ Framework    │
    └─────────────┘  └────────────────┘  └──────────────┘
         ↓                   
    ┌─────────────────────┐
    │  SQL Server LocalDB │
    └─────────────────────┘
```

---

### Detailed Component Dependency Graph

```mermaid
graph TD
    %% UI Layer
    Login[Login.xaml.vb] --> Camera
    Login --> QRDecoder
    Login --> AdminService
    
    DashBoard[DashBoard.xaml.vb] --> BookService
    DashBoard --> MemberService
    
    BookForm[BookForm.xaml.vb] --> BookService
    BookForm --> AuthorService
    BookForm --> ISBNLength
    BookForm --> NotEmpty
    
    MemberForm[MemberForm.xaml.vb] --> MemberService
    MemberForm --> DepartmentService
    MemberForm --> ISBNLength
    MemberForm --> NotEmpty
    
    AdminForm[AdminForm.xaml.vb] --> AdminService
    
    ViewBook[ViewBook.xaml.vb] --> BookService
    ViewBook --> QRDecoder
    
    Card[Card.xaml.vb] --> QrGenerator
    Card --> MemberService
    Card --> AdminService
    
    MemberPopup[MemberPopup.xaml.vb] --> MemberService
    MemberPopup --> BookService
    
    Adminpopup[Adminpopup.xaml.vb] --> AdminService
    
    ChangeSemDialog[ChangeSemDialog.xaml.vb] --> AdminService
    
    %% Service Layer
    BookService --> SQLClient[System.Data.SqlClient]
    BookService --> JsonNet[Newtonsoft.Json]
    
    MemberService --> SQLClient
    MemberService --> JsonNet
    
    AdminService --> SQLClient
    AdminService --> JsonNet
    
    AuthorService --> SQLClient
    
    DepartmentService --> SQLClient
    
    %% Utility Layer
    Camera --> AForge[AForge.Video]
    Camera --> AForgeDS[AForge.Video.DirectShow]
    
    QRDecoder --> ZXing[ZXing.Net]
    QRDecoder --> Drawing[System.Drawing]
    
    QrGenerator --> ZXing
    QrGenerator --> Drawing
    QrGenerator --> Interop[System.Windows.Interop]
    
    %% Validation Layer
    ISBNLength --> ValidationRule[WPF ValidationRule]
    NotEmpty --> ValidationRule
    None --> ValidationRule
    
    %% Database
    SQLClient --> LocalDB[(SQL Server LocalDB)]
```

---

### Critical Dependency Chains

#### Authentication Flow Dependencies
```
Login.xaml.vb
    → Camera → AForge.Video.DirectShow → DirectShow API
    → QRDecoder → ZXing.Net → BarcodeReader
    → AdminService → ADO.NET → SQL Server LocalDB
```

**Critical Path:** Any failure in AForge or ZXing breaks authentication

---

#### Book Management Dependencies
```
BookForm.xaml.vb
    → BookService → Newtonsoft.Json → JSON serialization
    → BookService → ADO.NET → SQL Server
    → AuthorService → ADO.NET → SQL Server
```

**Critical Path:** Newtonsoft.Json vulnerability affects all data operations

---

#### ID Card Generation Dependencies
```
Card.xaml.vb
    → QrGenerator → ZXing.Net → BarcodeWriter
    → MemberService/AdminService → ADO.NET → SQL Server
```

**Critical Path:** ZXing failure prevents ID card generation

---

## Transitive Dependencies

### AForge Transitive Dependencies

```
AForge.Video.DirectShow
    ↓ depends on
AForge.Video
    ↓ depends on
AForge (core)
    ↓ depends on
DirectX components (COM interop)
Windows Media Foundation
```

**Risk:** Deep integration with Windows-specific APIs  
**Impact:** Cross-platform migration extremely difficult

---

### MaterialDesign Transitive Dependencies

```
MaterialDesignThemes.Wpf
    ↓ depends on
MaterialDesignColors
    ↓ depends on
System.Windows (WPF framework)
```

**Risk:** Tied to WPF framework  
**Impact:** Cannot migrate to other UI frameworks without complete rewrite

---

### ZXing.Net Transitive Dependencies

```
ZXing.Net
    ↓ depends on
System.Drawing (GDI+)
```

**Risk:** System.Drawing not recommended for .NET Core/5+  
**Impact:** May require migration to SkiaSharp or ImageSharp

---

## Dependency Risks

### Security Vulnerabilities

#### Critical: Newtonsoft.Json 10.0.3
**CVE-2024-21907** - Denial of Service  
**Severity:** High (7.5 CVSS)  
**Affected Versions:** < 13.0.1  
**Fix:** Upgrade to 13.0.3+

**Impact:**
- All service layer operations vulnerable
- Potential DoS attack vector via malformed JSON
- Affects book, member, and admin data operations

**Remediation Priority:** 🔴 **IMMEDIATE**

---

### Maintenance Risks

#### AForge Framework (Unmaintained)
**Last Update:** 2013  
**Risk Level:** 🔴 **CRITICAL**

**Risks:**
1. No security patches for 12+ years
2. Incompatibility with modern Windows versions
3. No support for new camera APIs
4. Blocking .NET Core/.NET 5+ migration
5. Potential license compliance issues (LGPL)

**Alternatives:**
- OpenCvSharp (OpenCV wrapper for .NET)
- MediaCapture API (Windows.Media.Capture)
- DirectShow.NET (updated DirectShow wrapper)
- Emgu CV (commercial OpenCV wrapper)

**Migration Effort:** 🔴 **HIGH** - Requires significant code rewrite

---

#### MaterialDesignThemes (6 versions behind)
**Current:** 2.3.1.953 (2018)  
**Latest:** 4.9.0+ (2024)  
**Risk Level:** 🟡 **MEDIUM**

**Risks:**
1. Missing security patches
2. Missing new features and improvements
3. API breaking changes in newer versions
4. Potential rendering issues on Windows 11

**Upgrade Challenges:**
- Breaking API changes between major versions
- Requires extensive UI testing
- Color scheme migrations
- Control template updates

**Migration Effort:** 🟡 **MEDIUM** - Requires testing across all 14 forms

---

### Platform Compatibility Risks

#### .NET Framework 4.6.1 (Out of Support)
**Risk Level:** 🔴 **CRITICAL**

**Risks:**
1. No security updates since April 2022
2. Missing 10 years of performance improvements
3. No access to modern C# features
4. Limited cloud deployment options
5. Increasing difficulty finding developers

**Migration Path:**
```
Current: .NET Framework 4.6.1
    ↓ (Short-term)
.NET Framework 4.8.1 (final version)
    ↓ (Long-term - RECOMMENDED)
.NET 8 LTS (cross-platform, modern, supported)
```

**Migration Blockers:**
- VB.NET limited support in .NET Core/.NET 5+
- WPF not available on Linux/macOS (Windows only)
- AForge has no .NET Core/.NET 5+ version
- System.Drawing compatibility issues

---

### Circular Dependencies

**Analysis Result:** ✅ **No circular dependencies detected**

The application follows a clean layered architecture:
```
UI → Services → Database
UI → Utilities → External Libraries
```

No service depends on UI components  
No utility classes depend on services  
No circular references between services

---

### Tight Coupling Issues

#### Database Coupling
**Issue:** Service classes directly create SqlConnection and SqlCommand  
**Risk:** Hard to test, hard to mock database  
**Impact:** Unit testing requires real database

**Example:**
```vb
' Tight coupling to SqlConnection
Dim connection = New SqlConnection(
    ConfigurationManager.ConnectionStrings("Carrel").ConnectionString)
```

**Recommendation:** Introduce repository pattern or dependency injection

---

#### AForge Coupling
**Issue:** Camera class tightly coupled to AForge API  
**Risk:** Cannot swap video capture library  
**Impact:** Vendor lock-in to unmaintained library

**Recommendation:** Create abstraction layer (IVideoCaptureDevice interface)

---

#### WPF Coupling
**Issue:** Entire UI layer uses WPF-specific controls  
**Risk:** Cannot migrate to other UI frameworks  
**Impact:** Windows-only application

**Recommendation:** Consider MAUI or Avalonia for cross-platform

---

## Dependency Upgrade Recommendations

### Priority 1: Immediate (Security Critical)

1. **Newtonsoft.Json: 10.0.3 → 13.0.3**
   - Fixes CVE-2024-21907
   - Backwards compatible
   - Low risk upgrade

2. **.NET Framework: 4.6.1 → 4.8.1**
   - Restore security support
   - Minimal breaking changes
   - Required for Windows 11 support

---

### Priority 2: High (Maintenance Risk)

3. **MaterialDesignThemes: 2.3.1.953 → 4.9.0+**
   - Security patches
   - UI improvements
   - Requires UI testing

4. **ZXing.Net: 0.16.2 → 0.16.9**
   - Bug fixes
   - Low risk upgrade

---

### Priority 3: Strategic (Long-term)

5. **Replace AForge with modern alternative**
   - Critical for long-term maintenance
   - Enables .NET Core/.NET 5+ migration
   - High effort, high value

6. **Migrate to .NET 8 LTS**
   - Modern platform
   - Performance improvements
   - Long-term support
   - Requires addressing VB.NET limitations

---

## Related Documentation

- [Technical Debt Report](../technical-debt-report.md)
- [Security Vulnerabilities](../technical-debt/security-vulnerabilities.md)
- [Outdated Components](../technical-debt/outdated-components.md)
- [Components](components.md)
- [Program Structure](../reference/program-structure.md)

---

*This dependency analysis documents all external and internal dependencies based on static code analysis of project files, source code, and configuration.*
