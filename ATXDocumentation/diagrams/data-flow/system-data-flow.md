# Data Flow Diagram

## System Data Flow Overview

This diagram shows how data flows through the Carrel Library Management System.

```mermaid
graph TD
    subgraph "User Interactions"
        User[User/Admin/Member]
    end
    
    subgraph "Presentation Layer"
        LoginUI[Login Form]
        DashboardUI[Dashboard]
        BookUI[Book Management]
        MemberUI[Member Management]
        CardUI[ID Card Generator]
    end
    
    subgraph "Business Logic Layer"
        BookLogic[Book Service<br/>JSON Serialization]
        MemberLogic[Member Service<br/>JSON Serialization]
        AdminLogic[Admin Service<br/>Authentication Logic]
        QRLogic[QR Processing<br/>Encode/Decode]
    end
    
    subgraph "Data Access Layer"
        ADO[ADO.NET<br/>SqlConnection/SqlCommand]
    end
    
    subgraph "Data Storage"
        DB[(SQL Server LocalDB<br/>CARREL Database)]
        JSONCol[(JSON Column<br/>Stores serialized objects)]
    end
    
    subgraph "External Input"
        Camera[Camera<br/>Video Frames]
        QRCode[QR Code<br/>Printed/Displayed]
    end
    
    %% User to UI
    User -->|Interact| LoginUI
    User -->|Interact| DashboardUI
    User -->|Enter Book Data| BookUI
    User -->|Enter Member Data| MemberUI
    User -->|Request ID Card| CardUI
    
    %% External Input
    Camera -->|Video Stream| QRLogic
    QRCode -->|Scan| Camera
    
    %% UI to Business Logic
    LoginUI -->|Authentication Request| AdminLogic
    LoginUI -->|QR Data| QRLogic
    BookUI -->|Book CRUD| BookLogic
    MemberUI -->|Member CRUD| MemberLogic
    CardUI -->|Member/Admin UID| QRLogic
    DashboardUI -->|Request Statistics| BookLogic
    DashboardUI -->|Request Statistics| MemberLogic
    
    %% Business Logic processing
    BookLogic -->|Serialize to JSON| BookLogic
    MemberLogic -->|Serialize to JSON| MemberLogic
    AdminLogic -->|Serialize to JSON| AdminLogic
    QRLogic -->|Encode UID to QR| QRLogic
    QRLogic -->|Decode QR to UID| QRLogic
    
    %% Business Logic to Data Access
    BookLogic -->|SQL Commands + JSON| ADO
    MemberLogic -->|SQL Commands + JSON| ADO
    AdminLogic -->|SQL Commands + JSON| ADO
    
    %% Data Access to Database
    ADO -->|Execute Query| DB
    DB -->|Store| JSONCol
    JSONCol -->|Retrieve| DB
    DB -->|Return Results| ADO
    
    %% Data Access to Business Logic
    ADO -->|JSON Strings| BookLogic
    ADO -->|JSON Strings| MemberLogic
    ADO -->|JSON Strings| AdminLogic
    
    %% Business Logic deserialization
    BookLogic -->|Deserialize from JSON| BookLogic
    MemberLogic -->|Deserialize from JSON| MemberLogic
    AdminLogic -->|Deserialize from JSON| AdminLogic
    
    %% Business Logic to UI
    BookLogic -->|Book Objects| BookUI
    BookLogic -->|Statistics| DashboardUI
    MemberLogic -->|Member Objects| MemberUI
    MemberLogic -->|Statistics| DashboardUI
    AdminLogic -->|Admin Object| LoginUI
    QRLogic -->|QR Image| CardUI
    QRLogic -->|Decoded UID| LoginUI
    
    %% UI to User
    LoginUI -->|Authentication Result| User
    DashboardUI -->|Display Stats| User
    BookUI -->|Confirmation| User
    MemberUI -->|Confirmation| User
    CardUI -->|Display/Print QR| User
    
    %% Styling
    classDef userClass fill:#e1f5ff,stroke:#01579b
    classDef uiClass fill:#fff9c4,stroke:#f57f17
    classDef logicClass fill:#c8e6c9,stroke:#2e7d32
    classDef dataClass fill:#ffccbc,stroke:#d84315
    classDef storageClass fill:#f3e5f5,stroke:#6a1b9a
    classDef externalClass fill:#ffe0b2,stroke:#e65100
    
    class User userClass
    class LoginUI,DashboardUI,BookUI,MemberUI,CardUI uiClass
    class BookLogic,MemberLogic,AdminLogic,QRLogic logicClass
    class ADO dataClass
    class DB,JSONCol storageClass
    class Camera,QRCode externalClass
```

## Data Flow Details

### Flow 1: Book Management (CRUD)

```
User → BookUI → BookLogic → ADO → DB
         ↓          ↓         ↓     ↓
    [Input]   [Validation] [SQL] [Store]
                [JSON.Serialize]
```

**Data Transformation:**
1. User enters: `{Title, ISBN, Author, Quantity}`
2. BookLogic validates input
3. BookLogic serializes: `Book → JSON string`
4. ADO executes: `INSERT INTO JSON VALUES ('BOOK', '<json>', number)`
5. Database stores JSON in JSON column

**Reverse Flow (Retrieve):**
1. Database returns: `JSON string`
2. ADO passes: `JSON string → BookLogic`
3. BookLogic deserializes: `JSON string → Book object`
4. BookUI displays: Book properties

---

### Flow 2: Authentication via QR Code

```
QR Code → Camera → QRDecoder → LoginUI → AdminService → DB
   ↓         ↓          ↓          ↓           ↓         ↓
[Printed] [Capture] [Decode]  [Verify]   [Query]   [Lookup]
```

**Data Transformation:**
1. QR Code contains: `Admin UID (string)`
2. Camera captures: `Video frame (Bitmap)`
3. ZXing decodes: `Bitmap → UID string`
4. AdminService queries: `SELECT JSON WHERE UID = ?`
5. Database returns: `JSON string with admin data`
6. AdminService deserializes: `JSON → Admin object`
7. LoginUI verifies: `PIN comparison (⚠️ plain text)`

---

### Flow 3: ID Card Generation

```
User → CardUI → MemberService → DB → MemberService → QRGenerator → CardUI → User
                      ↓           ↓         ↓             ↓           ↓       ↓
                  [Query UID] [Retrieve] [Deserialize] [Encode]  [Display] [Print]
```

**Data Transformation:**
1. User selects: `Member ID`
2. MemberService retrieves: `Member data from DB`
3. QRGenerator encodes: `Member UID → QR Bitmap`
4. CardUI displays: `QR image + Member info`

---

## Data Format: JSON Storage Pattern

### Database Schema
```sql
CREATE TABLE JSON (
    CATEGORY NVARCHAR(50),    -- 'BOOK', 'MEMBER', 'ADM'
    DATA NVARCHAR(MAX),        -- Serialized JSON
    NUMBER INT                 -- Quantity/UID
)
```

### JSON Examples

**Book Entry:**
```json
{
  "Title": "The Great Gatsby",
  "ISBN": "0743273565",
  "Author": "F. Scott Fitzgerald",
  "Category": "Fiction"
}
```

**Member Entry:**
```json
{
  "FName": "John",
  "LName": "Doe",
  "Phone": "1234567890",
  "Department": "Computer Science",
  "Semester": "4"
}
```

**Admin Entry (⚠️ Security Issue):**
```json
{
  "FName": "Admin",
  "LName": "User",
  "Phone": "9876543210",
  "Pin": "0000",  // ⚠️ PLAIN TEXT - Should be hashed
  "SecurityQuestion": "First Phone number",
  "Answer": "1234567890"  // ⚠️ PLAIN TEXT
}
```

---

## Data Flow Security Issues

### 🔴 Critical: JSON Serialization Vulnerability
**Location**: All Service classes (BookService, MemberService, AdminService)  
**Issue**: Newtonsoft.Json 10.0.3 has CVE-2024-21907  
**Risk**: Denial of Service via malicious JSON  
**Data Affected**: All book, member, and admin data

### 🔴 Critical: Plain Text Credentials
**Location**: AdminService → Database  
**Issue**: PINs stored in plain text JSON  
**Risk**: All admin credentials exposed if database accessed  
**Data Affected**: Admin authentication data

### ⚠️ High: No Input Validation
**Location**: UI → Business Logic  
**Issue**: Minimal validation before database storage  
**Risk**: Invalid data stored, potential SQL injection  
**Data Affected**: All user-entered data

---

## Data Volume & Performance

### Estimated Data Volumes
- **Books**: ~1,000-10,000 entries
- **Members**: ~500-5,000 entries
- **Admins**: ~5-20 entries
- **Borrow Records**: ~5,000-50,000 entries

### Data Flow Performance
- **Book CRUD**: ~100-200ms per operation
- **Search**: ~200-500ms (depends on result size)
- **QR Authentication**: ~2-5 seconds (includes camera)
- **Dashboard Statistics**: ~500ms-1s (multiple queries)

### Performance Bottlenecks
1. **JSON Serialization/Deserialization**: ~10-50ms per object
2. **Database Query**: ~50-200ms per query
3. **QR Scanning**: ~2-5 seconds (user-dependent)
4. **No Caching**: Every query hits database

---

## Data Consistency & Integrity

### Current State
- ✅ Referential integrity via application logic (not database constraints)
- ✅ Transaction handling in some operations
- ❌ No ACID guarantees for complex operations
- ❌ No data validation constraints in database

### Recommendations
1. Add database constraints (foreign keys, check constraints)
2. Implement unit of work pattern for transactions
3. Add data validation at multiple layers (UI, business logic, database)
4. Consider migrating from JSON column to normalized tables

---

## Data Backup & Recovery

### Current State
- Uses SQL Server LocalDB
- Backup depends on SQL Server backup schedules
- No application-level backup strategy

### Recommendations
1. Implement automated database backups
2. Add export functionality (CSV, Excel)
3. Document recovery procedures
4. Test backup restoration regularly

---

## Related Documentation
- [Data Models](../../reference/data-models.md)
- [Database Schema](../../architecture/system-overview.md)
- [Security Vulnerabilities](../../technical-debt/security-vulnerabilities.md)
