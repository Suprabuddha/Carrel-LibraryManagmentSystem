# Dependencies

> [← Back to README](../README.md) | [← Components](./components.md) | [Patterns →](./patterns.md)

---

## 1. External NuGet Dependencies

| Package | Version | Latest Known | Status | Purpose |
|---------|---------|-------------|--------|---------|
| AForge | 2.2.5 | 2.2.5 (final) | 🔴 **Abandoned** (last update ~2013) | Core imaging framework |
| AForge.Video | 2.2.5 | 2.2.5 (final) | 🔴 **Abandoned** | Video capture abstraction |
| AForge.Video.DirectShow | 2.2.5 | 2.2.5 (final) | 🔴 **Abandoned** | DirectShow webcam integration |
| MaterialDesignColors | 1.1.3 | ~3.1.0+ | 🟠 **Major version behind** | Material Design color palettes |
| MaterialDesignThemes | 2.3.1.953 | ~5.x+ | 🔴 **Very outdated** (3+ major versions behind) | WPF Material Design controls |
| Newtonsoft.Json | 10.0.3 | 13.0.3+ | 🟠 **Outdated** (3 major versions behind) | JSON serialization |
| ZXing.Net | 0.16.2 | 0.16.9+ | 🟡 **Minor version behind** | QR code encode/decode |

### Dependency Graph (NuGet)
```
AForge.Video.DirectShow 2.2.5
  └── AForge.Video 2.2.5
       └── AForge 2.2.5

MaterialDesignThemes 2.3.1.953
  └── MaterialDesignColors 1.1.3

ZXing.Net 0.16.2 (standalone)

Newtonsoft.Json 10.0.3 (standalone)
```

---

## 2. .NET Framework Dependencies

| Assembly | Usage | Referenced By |
|----------|-------|--------------|
| `System.Configuration` | `ConfigurationManager.ConnectionStrings()` | All service classes, `StartUp.xaml.vb` |
| `System.Data` | `SqlConnection`, `SqlCommand`, `SqlDataReader`, `SqlDataAdapter` | All service classes |
| `System.Drawing` | `Bitmap`, `Image` manipulation | `Camera.vb`, `QRDecoder.vb`, `QrGenerator.vb` |
| `System.Windows.Forms` | `MsgBox` (via Microsoft.VisualBasic), `AudioPlayMode` | All files with error handling |
| `PresentationCore` | WPF core rendering | All XAML files |
| `PresentationFramework` | WPF controls and framework | All XAML files |
| `WindowsBase` | WPF base classes, `DispatcherTimer` | `Login.xaml.vb`, `DashBoard.xaml.vb` |
| `System.Xaml` | XAML parsing engine | All XAML files |

---

## 3. Internal Dependency Map

### DashBoard (Central Hub)
```
DashBoard.xaml.vb
  ├── Camera (instance field)
  ├── QrDecoder (created per tick)
  ├── MemberPopup (embedded instance)
  ├── AdminPopup (embedded)
  ├── ViewBook (created on demand)
  ├── BookForm (embedded)
  ├── MemberForm (embedded)
  ├── BookService (static calls)
  ├── MemberService (static calls)
  ├── AdminService (via AdminPopup)
  ├── Newtonsoft.Json (JsonConvert)
  └── MaterialDesignThemes.Wpf (SnackbarMessageQueue)
```

### Login
```
Login.xaml.vb
  ├── Camera (instance field)
  ├── QrDecoder (created per tick)
  ├── AdminService (instance for auth)
  ├── Admin class (QR deserialization)
  ├── Newtonsoft.Json (JsonConvert)
  └── DashBoard (creates on auth success)
```

### Service Layer → External
```
AdminService.vb    → System.Configuration, System.Data.SqlClient, Newtonsoft.Json
BookService.vb     → System.Configuration, System.Data.SqlClient, Newtonsoft.Json
MemberService.vb   → System.Configuration, System.Data.SqlClient, Newtonsoft.Json
AuthorService.vb   → System.Configuration, System.Data.SqlClient
DepartmentService.vb → System.Configuration, System.Data.SqlClient
```

### QR Infrastructure
```
Camera.vb      → AForge.Video, AForge.Video.DirectShow, System.Drawing
QRDecoder.vb   → ZXing, System.Drawing
QrGenerator.vb → ZXing, System.Drawing, WPF Interop.Imaging
```

---

## 4. Database Connection Dependency

**Connection String** (`App.config`):
```
Data Source=(localdb)\MSSQLLocalDB;
Initial Catalog=CARREL;
Integrated Security=True;
Connect Timeout=30;
Encrypt=False;
TrustServerCertificate=True;
ApplicationIntent=ReadWrite;
MultiSubnetFailover=False
```

| Property | Value | Security Concern |
|----------|-------|-----------------|
| Data Source | `(localdb)\MSSQLLocalDB` | Local-only, no network exposure |
| Integrated Security | `True` | Uses Windows authentication |
| Encrypt | `False` | ⚠️ No transport encryption |
| TrustServerCertificate | `True` | ⚠️ Accepts any certificate |
| Connect Timeout | `30` seconds | Standard timeout |

---

## 5. Coupling Analysis

| Component | Afferent Coupling (depended on by) | Efferent Coupling (depends on) | Instability |
|-----------|----------------------------------|-------------------------------|-------------|
| `BookService` | DashBoard, BookForm, ViewBook, MemberPopup, Delete | SqlClient, ConfigurationManager, Json | 0.50 |
| `MemberService` | DashBoard, MemberForm, MemberPopup, ViewBook, Delete | SqlClient, ConfigurationManager, Json | 0.56 |
| `AdminService` | DashBoard, Login, AdminPopup, AdminForm, ChangeSem | SqlClient, ConfigurationManager, Json | 0.56 |
| `Camera` | Login, DashBoard | AForge.Video, AForge.Video.DirectShow | 0.67 |
| `QrDecoder` | Login, DashBoard | ZXing, System.Drawing | 0.67 |
| `DashBoard` | Login (creates it) | ALL components | 0.95 |

> **DashBoard** is the highest-coupling component, depending on virtually every other component in the system.

---

> [← Components](./components.md) | [Patterns →](./patterns.md)

*Generated by ATX Comprehensive Codebase Analysis*
