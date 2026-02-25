# Authentication Sequence Diagram

## QR-Based Admin Authentication Flow

This sequence diagram shows the complete authentication flow using QR code scanning.

```mermaid
sequenceDiagram
    actor User
    participant Login as Login Form
    participant QRDec as QRDecoder
    participant Camera
    participant ZXing as ZXing.Net
    participant AForge as AForge<br/>(⚠️ Unmaintained)
    participant AdminSvc as AdminService
    participant JSON as Newtonsoft.Json<br/>(🔴 CVE-2024-21907)
    participant DB as SQL Server

    User->>Login: Open Application
    Login->>Login: Initialize UI
    Login->>QRDec: new QRDecoder()
    QRDec->>Camera: new Camera()
    Camera->>AForge: Enumerate video devices
    AForge-->>Camera: Device list
    
    alt Camera Available
        Camera->>AForge: new VideoCaptureDevice()
        AForge-->>Camera: Camera initialized
        QRDec->>Camera: Start()
        Camera->>AForge: Start capturing
        
        loop Every frame (~30 FPS)
            AForge->>Camera: NewFrame event (Bitmap)
            Camera->>QRDec: Forward frame
            QRDec->>ZXing: Decode(bitmap)
            
            alt QR Code Detected
                ZXing-->>QRDec: Decoded text (Admin UID)
                QRDec->>Login: QR decoded successfully
                Login->>QRDec: Stop scanning
                QRDec->>Camera: Stop()
                Camera->>AForge: Stop capture
                
                Login->>AdminSvc: Authenticate(uid)
                AdminSvc->>DB: SELECT JSON WHERE UID=?
                DB-->>AdminSvc: Admin JSON data
                AdminSvc->>JSON: DeserializeObject<Admin>()
                JSON-->>AdminSvc: Admin object
                
                alt Valid Admin
                    AdminSvc-->>Login: Admin object
                    Login->>Login: Navigate to Dashboard
                    Login->>User: Show Dashboard
                else Invalid Admin
                    AdminSvc-->>Login: null
                    Login->>User: Show error message
                    Login->>QRDec: Restart scanning
                end
                
            else No QR Code
                ZXing-->>QRDec: null
                Note over QRDec: Continue scanning
            end
        end
        
    else No Camera
        Camera-->>QRDec: Camera not available
        QRDec-->>Login: Error: No camera
        Login->>User: Show error dialog
        Note over User,Login: Alternative: Manual PIN entry<br/>(⚠️ Plain text PIN authentication)
    end
    
    rect rgb(255, 220, 220)
        Note over AForge: 🔴 CRITICAL ISSUE:<br/>AForge unmaintained since 2013<br/>Replace with OpenCvSharp or MediaCapture
    end
    
    rect rgb(255, 220, 220)
        Note over JSON: 🔴 CRITICAL VULNERABILITY:<br/>CVE-2024-21907 (DoS)<br/>Update to 13.0.3+ immediately
    end
    
    rect rgb(255, 240, 200)
        Note over AdminSvc,DB: ⚠️ SECURITY ISSUE:<br/>PIN stored in plain text<br/>Should use password hashing (bcrypt/Argon2)
    end
```

## Authentication Flow Breakdown

### Phase 1: Initialization (Lines 1-10)
1. User opens application (Login form)
2. Login form initializes QRDecoder
3. QRDecoder creates Camera instance
4. Camera enumerates video devices using AForge
5. If camera available, initialize video capture device

**Dependencies**: AForge.Video.DirectShow (🔴 UNMAINTAINED)

---

### Phase 2: QR Scanning Loop (Lines 11-26)
1. Camera starts capturing at ~30 FPS
2. Each frame delivered via NewFrame event
3. QRDecoder receives frame bitmap
4. ZXing.Net attempts to decode QR code
5. Loop continues until QR detected or user cancels

**Performance**: ~30 frames per second processed  
**Dependencies**: AForge.Video, ZXing.Net

---

### Phase 3: Authentication (Lines 27-35)
1. QR code decoded (contains Admin UID)
2. Stop camera capture
3. AdminService queries database for admin by UID
4. Newtonsoft.Json deserializes admin data
5. Check if valid admin

**Security Issues**:
- ⚠️ PIN in plain text (no hashing)
- 🔴 Newtonsoft.Json CVE-2024-21907

---

### Phase 4: Navigation (Lines 36-41)
1. If valid admin: Navigate to Dashboard
2. If invalid: Show error, restart scanning

---

## Alternative Flows

### Alternative 1: No Camera Available
```mermaid
sequenceDiagram
    participant User
    participant Login
    participant Camera
    
    User->>Login: Open application
    Login->>Camera: Initialize
    Camera-->>Login: No camera available
    Login->>User: Show error dialog
    Note over User,Login: User must use alternative authentication<br/>or connect camera
```

### Alternative 2: Manual PIN Entry (Fallback)
```mermaid
sequenceDiagram
    participant User
    participant Login
    participant AdminSvc
    participant DB
    
    User->>Login: Enter PIN manually
    Login->>AdminSvc: Authenticate(pin)
    AdminSvc->>DB: SELECT WHERE Pin = ?
    Note over AdminSvc,DB: ⚠️ Plain text comparison<br/>Should use password hashing
    DB-->>AdminSvc: Admin data
    AdminSvc-->>Login: Admin object or null
    
    alt Valid
        Login->>User: Navigate to Dashboard
    else Invalid
        Login->>User: Show error
    end
```

---

## Security Vulnerabilities in Flow

### 🔴 Critical: Newtonsoft.Json CVE-2024-21907
**Location**: AdminService deserialization (Line 30)  
**Risk**: Denial of Service attack via malicious JSON  
**Impact**: Application crash, authentication bypass potential  
**Remediation**: Update to Newtonsoft.Json 13.0.3+

### 🔴 Critical: Plain Text PIN Storage
**Location**: Database JSON column (Line 29)  
**Risk**: All admin passwords exposed if database accessed  
**Impact**: Complete system compromise  
**Remediation**: Implement bcrypt/Argon2 password hashing

### 🔴 Critical: AForge Unmaintained
**Location**: Camera initialization (Lines 7-8)  
**Risk**: No security updates for 12 years  
**Impact**: Unknown vulnerabilities, compatibility issues  
**Remediation**: Replace with OpenCvSharp or Windows MediaCapture API

---

## Performance Considerations

### Frame Processing Rate
- **Current**: ~30 FPS
- **QR Decode Time**: ~10-50ms per frame
- **CPU Usage**: Moderate (camera + QR decoding)

### Optimization Opportunities
1. Reduce frame rate to 10-15 FPS (sufficient for QR scanning)
2. Process every 2nd or 3rd frame (reduce CPU)
3. Add timeout for QR scanning (currently infinite)

---

## Error Handling

### Current Error Handling
```vb
Catch ex As Exception
    MsgBox(ex.ToString())  ' ⚠️ Exposes technical details to user
End Try
```

### Recommended Error Handling
```vb
Catch ex As CameraException
    Logger.Error(ex, "Camera initialization failed")
    MessageBox.Show("Unable to access camera. Please check camera connection.")
Catch ex As QRDecodingException
    Logger.Error(ex, "QR decoding failed")
    MessageBox.Show("Unable to read QR code. Please try again.")
Catch ex As AuthenticationException
    Logger.Warn(ex, "Authentication failed for UID: {0}", uid)
    MessageBox.Show("Authentication failed. Please try again.")
Catch ex As Exception
    Logger.Fatal(ex, "Unexpected error during authentication")
    MessageBox.Show("An unexpected error occurred. Please contact support.")
End Try
```

---

## Timing Diagram

```
User Opens App     QR Scan Start    QR Detected     DB Query    Navigation
     |                  |                |              |             |
     |<-- 100ms  -->|   |                |              |             |
     |                  |<--  2-5 sec -->|              |             |
     |                  |                |<-- 50ms  -->|             |
     |                  |                |              |<-- 200ms -->|
     |                  |                |              |             |
     0ms              100ms           2-5s          2.05-5.05s    2.25-5.25s
```

**Total Authentication Time**: 2-5 seconds (depends on QR presentation)

---

## Related Diagrams
- [Book Borrow Sequence](book-borrow-sequence.md)
- [ID Card Generation Sequence](id-card-sequence.md)
- [Component Diagram](../structural/component-diagram.md)

---

## Related Documentation
- [Security Vulnerabilities](../../technical-debt/security-vulnerabilities.md)
- [Outdated Components](../../technical-debt/outdated-components.md)
- [Business Logic](../../behavior/business-logic.md)
