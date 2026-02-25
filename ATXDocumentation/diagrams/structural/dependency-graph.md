# Dependency Graph

## System Dependencies

This diagram shows all internal and external dependencies in the Carrel Library Management System.

```mermaid
graph LR
    subgraph "External NuGet Dependencies"
        AForge[AForge 2.2.5<br/>🔴 UNMAINTAINED]
        AForgeVideo[AForge.Video 2.2.5<br/>🔴 UNMAINTAINED]
        AForgeDS[AForge.Video.DirectShow 2.2.5<br/>🔴 UNMAINTAINED]
        JSON[Newtonsoft.Json 10.0.3<br/>🔴 CVE-2024-21907]
        Material[MaterialDesignThemes 2.3.1<br/>⚠️ 6 versions behind]
        MaterialColors[MaterialDesignColors 1.1.3<br/>⚠️ Outdated]
        MaterialMahApps[MaterialDesignThemes.MahApps 0.0.11<br/>⚠️ Outdated]
        ZXing[ZXing.Net 0.16.2<br/>⚠️ 7 versions behind]
    end
    
    subgraph ".NET Framework Dependencies"
        Framework[.NET Framework 4.6.1<br/>🔴 OUT OF SUPPORT]
        SystemData[System.Data]
        SystemDrawing[System.Drawing]
        WPF[WPF Framework]
    end
    
    subgraph "Service Layer"
        BookSvc[BookService]
        MemberSvc[MemberService]
        AdminSvc[AdminService]
        AuthorSvc[AuthorService]
        DeptSvc[DepartmentService]
    end
    
    subgraph "Utility Layer"
        Camera[Camera]
        QRDec[QRDecoder]
        QRGen[QrGenerator]
    end
    
    subgraph "Data Layer"
        DB[(SQL Server LocalDB)]
    end
    
    %% Framework dependencies
    BookSvc --> Framework
    MemberSvc --> Framework
    AdminSvc --> Framework
    Camera --> Framework
    QRDec --> Framework
    
    %% Service to NuGet
    BookSvc --> JSON
    MemberSvc --> JSON
    AdminSvc --> JSON
    
    %% Service to System
    BookSvc --> SystemData
    MemberSvc --> SystemData
    AdminSvc --> SystemData
    AuthorSvc --> SystemData
    DeptSvc --> SystemData
    
    %% Utility to NuGet
    Camera --> AForge
    Camera --> AForgeVideo
    Camera --> AForgeDS
    QRDec --> ZXing
    QRGen --> ZXing
    QRDec --> SystemDrawing
    QRGen --> SystemDrawing
    
    %% Internal dependencies
    QRDec --> Camera
    
    %% All services to DB
    BookSvc --> DB
    MemberSvc --> DB
    AdminSvc --> DB
    AuthorSvc --> DB
    DeptSvc --> DB
    
    %% UI to Material Design
    WPF --> Material
    WPF --> MaterialColors
    WPF --> MaterialMahApps
    
    %% Styling
    classDef critical fill:#ffcccc,stroke:#ff0000,stroke-width:3px
    classDef warning fill:#ffffcc,stroke:#ffaa00,stroke-width:2px
    classDef outdated fill:#ffffee,stroke:#ccaa00
    
    class AForge,AForgeVideo,AForgeDS,JSON,Framework critical
    class Material,MaterialColors,MaterialMahApps,ZXing warning
```

## Dependency Analysis

### Critical Risk Dependencies (🔴 Immediate Action Required)

#### 1. .NET Framework 4.6.1
- **Status**: Out of support since April 26, 2022
- **Risk**: No security updates
- **Impact**: All application components
- **Recommendation**: Update to .NET Framework 4.8.1 immediately

#### 2. Newtonsoft.Json 10.0.3
- **Status**: Vulnerable (CVE-2024-21907)
- **Risk**: Denial of Service vulnerability
- **Impact**: BookService, MemberService, AdminService
- **Recommendation**: Update to 13.0.3+ immediately

#### 3. AForge 2.2.5 (all packages)
- **Status**: Unmaintained since 2013 (12 years)
- **Risk**: No security updates, compatibility issues
- **Impact**: Camera, QRDecoder (blocks QR authentication)
- **Recommendation**: Replace with OpenCvSharp or MediaCapture API

---

### High Priority Dependencies (⚠️ Update Soon)

#### 4. MaterialDesignThemes 2.3.1.953
- **Status**: 6 major versions behind (current: 5.x)
- **Risk**: Missing security patches, features
- **Impact**: All 14 UI forms
- **Recommendation**: Update to 5.x with thorough UI testing

#### 5. ZXing.Net 0.16.2
- **Status**: 7 patch versions behind (current: 0.16.9)
- **Risk**: Missing bug fixes
- **Impact**: QRDecoder, QrGenerator
- **Recommendation**: Update to 0.16.9

---

## Dependency Chains

### Critical Path 1: QR Authentication Flow

```
Login Form
  → QRDecoder
    → Camera
      → AForge.Video.DirectShow (🔴 UNMAINTAINED)
        → AForge.Video (🔴 UNMAINTAINED)
          → AForge (🔴 UNMAINTAINED)
  → AdminService
    → Newtonsoft.Json (🔴 VULNERABLE)
      → SQL Server LocalDB
```

**Risk Assessment**: CRITICAL  
**Blockers**: 
- AForge unmaintained (12 years)
- Newtonsoft.Json vulnerable (CVE-2024-21907)

**Impact**: Authentication system completely dependent on unmaintained/vulnerable libraries

---

### Critical Path 2: Book Management

```
BookForm
  → BookService
    → Newtonsoft.Json (🔴 VULNERABLE)
      → SQL Server LocalDB
  → AuthorService
    → SQL Server LocalDB
```

**Risk Assessment**: HIGH  
**Blocker**: Newtonsoft.Json CVE-2024-21907

---

## Transitive Dependencies

### AForge Dependency Chain
```
Application
  → Camera.vb
    → AForge.Video.DirectShow.dll
      → AForge.Video.dll
        → AForge.dll
          → DirectShow COM Components (Windows)
            → Windows Media Foundation
```

**Risk**: Deep integration with Windows-specific, aging APIs

---

### MaterialDesign Dependency Chain
```
Application.xaml
  → MaterialDesignThemes.Wpf
    → MaterialDesignColors
      → System.Windows (WPF)
```

---

## Dependency Update Order

Based on risk and dependencies, recommended update order:

### Priority 1 (Week 1):
1. ✅ Newtonsoft.Json 10.0.3 → 13.0.3 (IMMEDIATE)
   - No dependencies block this
   - Backwards compatible
   - Fixes CVE-2024-21907

### Priority 2 (Weeks 2-4):
2. ✅ .NET Framework 4.6.1 → 4.8.1
   - Restores security support
   - Minimal breaking changes
   - Must be done before other updates

### Priority 3 (Months 2-3):
3. ✅ AForge → OpenCvSharp
   - Complex migration
   - Unblocks .NET Core migration
   - Critical for long-term viability

4. ✅ MaterialDesignThemes → 5.x
   - UI-only changes
   - Can be done in parallel with AForge
   - Requires extensive testing

5. ✅ ZXing.Net → 0.16.9
   - Simple update
   - Low risk
   - Can be done anytime

---

## Circular Dependencies

**Analysis Result**: ✅ No circular dependencies detected

The application follows a clean layered architecture:
```
UI Layer
  ↓
Service Layer
  ↓
Data Layer
```

No service depends on UI components.  
No utility depends on services.  
No circular references between services.

---

## Breaking Changes Risk Matrix

| Dependency | Current | Target | Breaking Changes | Risk |
|------------|---------|--------|------------------|------|
| Newtonsoft.Json | 10.0.3 | 13.0.3 | None | Low |
| .NET Framework | 4.6.1 | 4.8.1 | Minimal | Low |
| AForge | 2.2.5 | OpenCvSharp | Complete API change | High |
| MaterialDesignThemes | 2.3.1 | 5.x | Theme API changes | Medium |
| ZXing.Net | 0.16.2 | 0.16.9 | None | Low |

---

## External API Dependencies

### Windows APIs
- DirectShow (via AForge) - ⚠️ Deprecated
- WPF Framework - ✅ Supported
- SQL Server LocalDB - ✅ Supported

### Database
- SQL Server LocalDB
- JSON column storage pattern
- No ORM (direct ADO.NET)

---

## Related Documentation
- [Dependencies](../../architecture/dependencies.md) - Complete dependency analysis
- [Outdated Components](../../technical-debt/outdated-components.md)
- [Component Diagram](component-diagram.md)
- [Migration Order](../../migration/component-order.md)
