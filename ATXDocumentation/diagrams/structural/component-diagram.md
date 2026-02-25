# Component Diagram

## System Components

This diagram shows the major components of the Carrel Library Management System and their relationships.

```mermaid
graph TB
    subgraph "Presentation Layer"
        Login[Login Form]
        Dashboard[Dashboard]
        BookForm[Book Management]
        MemberForm[Member Management]
        AdminForm[Admin Management]
        ViewBook[Search/View Books]
        Card[ID Card Generator]
    end
    
    subgraph "Service Layer"
        BookService[Book Service]
        MemberService[Member Service]
        AdminService[Admin Service]
        AuthorService[Author Service]
        DeptService[Department Service]
    end
    
    subgraph "Utility Layer"
        Camera[Camera]
        QRDecoder[QR Decoder]
        QRGenerator[QR Generator]
        Book[Book Model]
    end
    
    subgraph "Validation Layer"
        ISBNLength[ISBN Validator]
        NotEmpty[NotEmpty Validator]
        None[None Validator]
    end
    
    subgraph "Data Layer"
        DB[(SQL Server LocalDB)]
    end
    
    subgraph "External Dependencies"
        AForge[AForge 2.2.5<br/>⚠️ Unmaintained]
        ZXing[ZXing.Net 0.16.2<br/>⚠️ Outdated]
        JSON[Newtonsoft.Json 10.0.3<br/>🔴 Vulnerable CVE-2024-21907]
        Material[MaterialDesignThemes 2.3.1<br/>⚠️ 6 versions behind]
    end
    
    %% Presentation to Service
    Login --> Camera
    Login --> QRDecoder
    Login --> AdminService
    Dashboard --> BookService
    Dashboard --> MemberService
    BookForm --> BookService
    BookForm --> AuthorService
    MemberForm --> MemberService
    MemberForm --> DeptService
    AdminForm --> AdminService
    ViewBook --> BookService
    ViewBook --> QRDecoder
    Card --> QRGenerator
    Card --> MemberService
    Card --> AdminService
    
    %% Service to Data
    BookService --> DB
    MemberService --> DB
    AdminService --> DB
    AuthorService --> DB
    DeptService --> DB
    
    %% Utility to External
    Camera --> AForge
    QRDecoder --> ZXing
    QRDecoder --> Camera
    QRGenerator --> ZXing
    
    %% Service to External
    BookService --> JSON
    MemberService --> JSON
    AdminService --> JSON
    
    %% Forms to Validation
    BookForm -.-> ISBNLength
    BookForm -.-> NotEmpty
    MemberForm -.-> ISBNLength
    MemberForm -.-> NotEmpty
    
    %% Styling
    classDef critical fill:#ffcccc,stroke:#ff0000,stroke-width:3px
    classDef warning fill:#ffffcc,stroke:#ffaa00,stroke-width:2px
    classDef safe fill:#ccffcc,stroke:#00aa00
    
    class JSON critical
    class AForge,ZXing,Material warning
    class DB safe
```

## Component Descriptions

### Presentation Layer (14 Forms)
- **Login**: QR-based authentication entry point
- **Dashboard**: Statistics and navigation hub
- **BookForm/MemberForm/AdminForm**: CRUD operations
- **ViewBook**: Search and view functionality
- **Card**: ID card generation with QR codes

### Service Layer (5 Services)
- **BookService**: Book CRUD, borrow/return operations
- **MemberService**: Member CRUD operations
- **AdminService**: Admin CRUD and authentication
- **AuthorService**: Author lookup for book form
- **DepartmentService**: Department lookup for member form

### Utility Layer (4 Components)
- **Camera**: Video capture for QR scanning (uses AForge ⚠️)
- **QRDecoder**: QR code scanning (uses ZXing)
- **QRGenerator**: QR code generation (uses ZXing)
- **Book**: Domain model for book entities

### Validation Layer (3 Validators)
- **ISBNLength**: ISBN validation (currently length-only, needs checksum)
- **NotEmpty**: Required field validation
- **None**: Placeholder validator

### Critical Dependencies
- **AForge 2.2.5**: 🔴 CRITICAL - Unmaintained since 2013
- **Newtonsoft.Json 10.0.3**: 🔴 CRITICAL - CVE-2024-21907 vulnerability
- **MaterialDesignThemes 2.3.1**: ⚠️ HIGH - 6 versions behind
- **ZXing.Net 0.16.2**: ⚠️ MEDIUM - 7 versions behind

---

## Dependency Flow

```
User Interaction
    ↓
Presentation Layer (WPF Forms)
    ↓
Service Layer (Business Logic)
    ↓
Data Layer (SQL Server LocalDB with JSON storage)
```

**Cross-cutting:**
- Validation Layer validates user input
- Utility Layer provides QR functionality
- External Dependencies provide infrastructure

---

## Related Diagrams
- [Dependency Graph](dependency-graph.md)
- [Class Diagram](class-diagram.md)
- [Sequence Diagrams](../behavioral/)
