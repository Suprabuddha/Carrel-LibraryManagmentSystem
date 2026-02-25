# System Architecture Diagram

## High-Level Architecture Overview

This diagram shows the overall architecture of the Carrel Library Management System.

```mermaid
graph TB
    subgraph "Client Tier - WPF Desktop Application"
        subgraph "Presentation Layer"
            Login[Login Form<br/>QR Authentication]
            Dashboard[Dashboard<br/>Statistics & Navigation]
            BookMgmt[Book Management<br/>CRUD Operations]
            MemberMgmt[Member Management<br/>CRUD Operations]
            AdminMgmt[Admin Management<br/>CRUD Operations]
            Search[Search & View<br/>QR Scanning Support]
            IDCard[ID Card Generator<br/>QR Code Generation]
        end
        
        subgraph "Business Logic Layer"
            BookSvc[Book Service]
            MemberSvc[Member Service]
            AdminSvc[Admin Service<br/>⚠️ No password hashing]
            AuthorSvc[Author Service]
            DeptSvc[Department Service]
        end
        
        subgraph "Utility Layer"
            Camera[Camera Utility<br/>🔴 AForge 2.2.5]
            QRDec[QR Decoder<br/>⚠️ ZXing.Net 0.16.2]
            QRGen[QR Generator<br/>⚠️ ZXing.Net 0.16.2]
            Validators[WPF Validators<br/>ISBN, NotEmpty]
        end
    end
    
    subgraph "Data Tier"
        subgraph "Data Access"
            ADO[ADO.NET<br/>SqlConnection<br/>SqlCommand]
            JSON[JSON Serialization<br/>🔴 Newtonsoft.Json 10.0.3<br/>CVE-2024-21907]
        end
        
        subgraph "Database"
            LocalDB[(SQL Server LocalDB<br/>CARREL Database)]
            JSONTable[JSON Table<br/>CATEGORY | DATA | NUMBER]
        end
    end
    
    subgraph "External Systems"
        Camera_HW[Camera Hardware<br/>via DirectShow]
        QR_Physical[Physical QR Codes<br/>Printed ID Cards]
    end
    
    subgraph "Framework & Dependencies"
        Framework[.NET Framework 4.6.1<br/>🔴 Out of Support]
        WPF_FW[WPF Framework]
        MaterialDesign[MaterialDesignThemes 2.3.1<br/>⚠️ 6 versions behind]
    end
    
    %% User interactions
    User((User/Admin)) --> Login
    User --> Dashboard
    User --> BookMgmt
    User --> MemberMgmt
    User --> AdminMgmt
    User --> Search
    User --> IDCard
    
    %% Presentation to Business Logic
    Login --> AdminSvc
    Login --> QRDec
    Dashboard --> BookSvc
    Dashboard --> MemberSvc
    BookMgmt --> BookSvc
    BookMgmt --> AuthorSvc
    MemberMgmt --> MemberSvc
    MemberMgmt --> DeptSvc
    AdminMgmt --> AdminSvc
    Search --> BookSvc
    Search --> QRDec
    IDCard --> MemberSvc
    IDCard --> AdminSvc
    IDCard --> QRGen
    
    %% Business Logic to Data Access
    BookSvc --> JSON
    MemberSvc --> JSON
    AdminSvc --> JSON
    BookSvc --> ADO
    MemberSvc --> ADO
    AdminSvc --> ADO
    AuthorSvc --> ADO
    DeptSvc --> ADO
    
    %% Data Access to Database
    ADO --> LocalDB
    LocalDB --> JSONTable
    
    %% Utility dependencies
    QRDec --> Camera
    Camera --> Camera_HW
    QR_Physical --> Camera_HW
    
    %% Framework dependencies
    Login -.-> WPF_FW
    Dashboard -.-> WPF_FW
    BookMgmt -.-> WPF_FW
    WPF_FW -.-> MaterialDesign
    WPF_FW -.-> Framework
    BookSvc -.-> Framework
    ADO -.-> Framework
    
    %% Styling
    classDef critical fill:#ffcccc,stroke:#ff0000,stroke-width:3px
    classDef warning fill:#ffffcc,stroke:#ffaa00,stroke-width:2px
    classDef safe fill:#ccffcc,stroke:#00aa00
    
    class Framework,Camera,JSON,AdminSvc critical
    class QRDec,QRGen,MaterialDesign warning
    class LocalDB,ADO safe
```

## Architecture Layers

### 1. Presentation Layer (UI)
**Technology**: WPF (Windows Presentation Foundation)  
**Pattern**: Code-behind (⚠️ Should be MVVM)  
**Components**: 14 XAML forms

**Key Forms:**
- Login: Entry point with QR authentication
- Dashboard: Statistics and navigation hub
- Management Forms: CRUD operations for books, members, admins
- Utility Forms: Search, ID card generation

**Issues:**
- ⚠️ Business logic mixed in code-behind
- ⚠️ No ViewModel layer
- ⚠️ Direct service instantiation (no dependency injection)

---

### 2. Business Logic Layer (Services)
**Pattern**: Service Layer Pattern  
**Components**: 5 service classes

**Services:**
- BookService: Book inventory and borrowing logic
- MemberService: Member management
- AdminService: Authentication and admin management
- AuthorService: Author reference data
- DepartmentService: Department reference data

**Issues:**
- ⚠️ Static methods (difficult to test)
- ⚠️ No interfaces (tight coupling)
- ⚠️ Direct database access (no repository pattern)
- 🔴 No password hashing in AdminService

---

### 3. Utility Layer
**Components**: Camera, QR processing, validators

**Utilities:**
- Camera: Video capture for QR scanning
- QRDecoder: Decodes QR from camera frames
- QRGenerator: Generates QR code images
- Validators: WPF validation rules (ISBNLength, NotEmpty)

**Critical Issues:**
- 🔴 Camera uses AForge 2.2.5 (unmaintained since 2013)
- ⚠️ QR components use ZXing.Net 0.16.2 (outdated)

---

### 4. Data Access Layer
**Technology**: ADO.NET (SqlConnection, SqlCommand)  
**Pattern**: Direct database access (no ORM)

**Components:**
- SqlConnection: Database connectivity
- SqlCommand: Query execution
- Newtonsoft.Json: Object serialization

**Issues:**
- 🔴 Newtonsoft.Json 10.0.3 has CVE-2024-21907
- ⚠️ No repository pattern
- ⚠️ No unit of work pattern
- ⚠️ Limited transaction handling

---

### 5. Data Storage Layer
**Database**: SQL Server LocalDB  
**Schema**: Simple JSON storage pattern

**Schema:**
```sql
JSON (
    CATEGORY NVARCHAR(50),  -- 'BOOK', 'MEMBER', 'ADM'
    DATA NVARCHAR(MAX),     -- Serialized JSON object
    NUMBER INT              -- Quantity or UID
)
```

**Issues:**
- ⚠️ Non-normalized schema (all in JSON column)
- ⚠️ Limited query capabilities
- ⚠️ No referential integrity constraints
- ⚠️ Difficult to index or optimize

---

## Architecture Patterns

### Current Patterns

✅ **Layered Architecture**
- Clear separation of UI, business logic, and data access
- Dependency flow: UI → Services → Data Access → Database

✅ **Service Layer Pattern**
- Business logic encapsulated in service classes
- Reusable across multiple UI forms

❌ **No MVVM Pattern**
- Code-behind contains business logic
- Difficult to unit test UI behavior

❌ **No Repository Pattern**
- Services directly use SqlConnection
- Tight coupling to database implementation

❌ **No Dependency Injection**
- All dependencies directly instantiated
- Cannot mock for testing

---

## Architectural Concerns

### 1. Tight Coupling 🟠
**Issue**: Direct instantiation throughout  
**Example**:
```vb
' In form code-behind
Dim service = New BookService()  ' ⚠️ Tight coupling
```

**Impact**: Difficult to test, cannot swap implementations

---

### 2. No Separation of Concerns 🟠
**Issue**: Mixed responsibilities in forms  
**Example**: Business logic in code-behind

**Impact**: Code duplication, difficult maintenance

---

### 3. Monolithic Design 🟡
**Issue**: Single desktop application  
**Limitations**:
- Cannot scale horizontally
- Single point of failure
- Difficult to update without downtime

---

### 4. No API Layer 🟡
**Issue**: No REST API or web service layer  
**Limitation**: Cannot support:
- Mobile clients
- Web interface
- Third-party integrations

---

## Security Architecture

### Current Security Measures
❌ **Authentication**: QR-based + PIN (⚠️ PINs in plain text)  
❌ **Authorization**: No role-based access control  
❌ **Encryption**: No data encryption  
❌ **Audit Logging**: No security event logging  
❌ **Input Validation**: Minimal validation

### Security Vulnerabilities
1. 🔴 Plain text PINs in database
2. 🔴 Newtonsoft.Json CVE-2024-21907
3. 🔴 No password hashing
4. ⚠️ Potential SQL injection risks
5. ⚠️ No input sanitization

---

## Deployment Architecture

### Current Deployment
```
Windows Desktop (Win 10/11)
    └─ Carrel.exe (.NET Framework 4.6.1)
        └─ SQL Server LocalDB (embedded)
```

**Deployment Model**: Standalone desktop application  
**Distribution**: MSI or ClickOnce installer

### Deployment Issues
- ⚠️ Requires .NET Framework 4.6.1 (out of support)
- ⚠️ LocalDB requires SQL Server installation
- ⚠️ Windows-only (no cross-platform support)
- ⚠️ Each client has own database (no centralization)

---

## Recommended Architecture (Future State)

### Modernized Architecture

```mermaid
graph TB
    subgraph "Client Tier"
        WPF[WPF Client<br/>.NET 8]
        Web[Web Client<br/>Blazor/React]
        Mobile[Mobile App<br/>MAUI]
    end
    
    subgraph "API Tier"
        API[REST API<br/>.NET 8<br/>ASP.NET Core]
        Auth[Identity Service<br/>OAuth/JWT]
    end
    
    subgraph "Business Tier"
        Services[Business Services<br/>Dependency Injection<br/>Repository Pattern]
    end
    
    subgraph "Data Tier"
        EF[Entity Framework Core]
        SQLDB[(SQL Server<br/>Normalized Schema)]
    end
    
    WPF --> API
    Web --> API
    Mobile --> API
    API --> Auth
    API --> Services
    Services --> EF
    EF --> SQLDB
```

**Benefits:**
- ✅ Cross-platform support
- ✅ Centralized database
- ✅ Multiple client types
- ✅ Modern authentication
- ✅ Testable architecture
- ✅ Scalable design

---

## Technology Stack Summary

### Current Stack
| Component | Technology | Version | Status |
|-----------|-----------|---------|--------|
| Framework | .NET Framework | 4.6.1 | 🔴 Out of support |
| UI | WPF | N/A | ✅ Supported |
| UI Theme | MaterialDesignThemes | 2.3.1 | ⚠️ 6 versions behind |
| Data Access | ADO.NET | N/A | ✅ Supported |
| Serialization | Newtonsoft.Json | 10.0.3 | 🔴 Vulnerable |
| Database | SQL Server LocalDB | N/A | ✅ Supported |
| Camera | AForge | 2.2.5 | 🔴 Unmaintained |
| QR Code | ZXing.Net | 0.16.2 | ⚠️ Outdated |
| Language | VB.NET | N/A | ⚠️ Declining support |

---

## Related Documentation
- [Component Diagram](../structural/component-diagram.md)
- [Dependencies](../../architecture/dependencies.md)
- [Technical Debt](../../technical-debt-report.md)
- [System Overview](../../architecture/system-overview.md)
