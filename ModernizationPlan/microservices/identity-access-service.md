# Identity & Access Service — Microservice Implementation Document

> Bounded Context: Identity & Access Management | Carrel Library Management System Modernization

---

## 1. Service Overview

| Property | Value |
|----------|-------|
| **Service Name** | Identity & Access Service |
| **Domain** | Admin management, authentication, authorization, session management, audit logging |
| **Bounded Context** | Identity & Access Management |
| **Team Ownership** | Security / Platform Team |
| **Technology Stack** | C# / .NET 8, ASP.NET Core Web API, Entity Framework Core, PostgreSQL, AWS KMS |
| **Container** | Docker, deployed on AWS ECS Fargate |
| **Source Monolith Components** | AdminService.vb (6 of 7 methods: MatchPin, CheckUser, GetAdmin, AddAdmin, EditAdmin, GetLastUid) |

---

## 2. Domain Model

### 2.1 Aggregates

**Admin Aggregate (Root)** — Original 8 columns + security enhancements (PIN_HASH, ROLE, FAILED_ATTEMPTS, LOCKED_UNTIL)

**Session Entity (New)** — Tracks active admin sessions with JWT tokens

**AuditLog Entity (New)** — Records all admin actions for forensics and compliance

### 2.2 Domain Events Published

| Event | Payload | Topic |
|-------|---------|-------|
| AdminAdded | `{ adminUid, fName, role }` | `identity-events` |
| AdminEdited | `{ adminUid, fieldsChanged }` | `identity-events` |
| AdminAuthenticated | `{ adminUid, fName, timestamp, sessionId }` | `identity-events` |
| AdminAuthenticationFailed | `{ adminUid, reason, timestamp, attemptCount }` | `identity-events` |
| SessionStarted | `{ sessionId, adminUid, expiresAt }` | `identity-events` |
| SessionEnded | `{ sessionId, adminUid, reason }` | `identity-events` |

### 2.3 Domain Events Subscribed
None — Identity & Access is an upstream provider. All other services consume its JWT tokens.

---

## 3. Complete API Design

### 3.1 POST /api/v1/auth/login — Authenticate Admin (QR + PIN)

**Replaces:** `AdminService.CheckUser(uid, name)` + `AdminService.MatchPin(uid, pin)`

**Request Body:**
```json
{
  "qrData": { "uid": "ADM-001", "name": "TestAdmin" },
  "pin": "123456"
}
```

**Processing:**
1. Validate QR data: uid must match `ADM-XXX` pattern, name must be non-empty
2. CheckUser: verify uid + name match in Admin table
3. Check account lockout: if LOCKED_UNTIL > now, reject with lockout message
4. VerifyPin: compare PIN against bcrypt hash
5. On success: reset FAILED_ATTEMPTS=0, create Session, generate JWT + refresh token
6. On failure: increment FAILED_ATTEMPTS, lock account after 5 failures for 15 minutes

**Response (200 OK):**
```json
{
  "token": "eyJhbG...",
  "refreshToken": "uuid-refresh",
  "expiresIn": 3600,
  "admin": { "uid": "ADM-001", "firstName": "TestAdmin", "role": "ADMIN" }
}
```

**Error Responses:**
- `401 Unauthorized` — Invalid credentials (generic message, no detail leakage)
- `423 Locked` — Account locked after too many failed attempts
- `400 Bad Request` — Malformed QR data

### 3.2 POST /api/v1/auth/logout — End Session

**Response (200 OK):**
```json
{ "message": "Session ended successfully" }
```

### 3.3 POST /api/v1/auth/validate — Validate JWT Token

Used by other services to validate tokens (or use JWT signature verification locally).

**Response (200 OK):**
```json
{ "valid": true, "adminUid": "ADM-001", "role": "ADMIN", "expiresAt": "2024-01-15T11:30:00Z" }
```

### 3.4 POST /api/v1/auth/refresh — Refresh JWT Token

**Request Body:**
```json
{ "refreshToken": "uuid-refresh" }
```

**Response (200 OK):** New JWT + refresh token pair.

### 3.5 POST /api/v1/admin — Add Admin

**Replaces:** `AdminService.AddAdmin(admin)`

**Request Body:**
```json
{
  "firstName": "Jane",
  "lastName": "Smith",
  "phone": "9876543210",
  "pin": "123456",
  "securityQuestion": "What is your pet's name?",
  "securityAnswer": "Buddy",
  "role": "ADMIN"
}
```

**Processing:** PIN is hashed with bcrypt before storage. Security answer is hashed. PIN transmitted over HTTPS only.

**Response (201 Created):**
```json
{ "uid": "ADM-002", "firstName": "Jane", "lastName": "Smith", "role": "ADMIN" }
```

### 3.6 GET /api/v1/admin/{uid} — Get Admin Details

**Replaces:** `AdminService.GetAdmin(uid)`

**Response (200 OK):**
```json
{
  "uid": "ADM-001",
  "firstName": "Jane",
  "lastName": "Smith",
  "phone": "9876543210",
  "securityQuestion": "What is your pet's name?",
  "role": "ADMIN"
}
```

**Note:** PIN hash, security answer hash, and internal fields are NEVER returned in API responses.

### 3.7 PUT /api/v1/admin/{uid} — Edit Admin

**Replaces:** `AdminService.EditAdmin(admin, uid)`

**Request Body:** Same as POST (fields to update). If PIN provided, it is re-hashed.

### 3.8 GET /api/v1/admin/latest — Get Last Added Admin

**Replaces:** `AdminService.GetLastUid()`

---

## 4. Database Schema

### 4.1 Admin Table (Enhanced)

```sql
CREATE TABLE identity.admins (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    uid                 VARCHAR(7) UNIQUE NOT NULL,     -- ADM-XXX
    first_name          VARCHAR(50) NOT NULL,
    last_name           VARCHAR(50),
    phone               CHAR(10) NOT NULL,
    pin_hash            VARCHAR(128) NOT NULL,          -- bcrypt hash (was: PIN NCHAR(4) plain text)
    security_question   VARCHAR(200) NOT NULL,
    answer_hash         VARCHAR(128) NOT NULL,          -- bcrypt hash (was: ANSWER plain text)
    role                VARCHAR(20) NOT NULL DEFAULT 'ADMIN'
                        CHECK (role IN ('ADMIN', 'SUPER_ADMIN', 'READONLY')),
    failed_attempts     SMALLINT NOT NULL DEFAULT 0,
    locked_until        TIMESTAMP,
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### 4.2 Session Table (New)

```sql
CREATE TABLE identity.sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    admin_uid       VARCHAR(7) NOT NULL REFERENCES identity.admins(uid),
    refresh_token   VARCHAR(256) UNIQUE NOT NULL,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMP NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_sessions_admin ON identity.sessions(admin_uid);
CREATE INDEX idx_sessions_refresh ON identity.sessions(refresh_token);
```

### 4.3 AuditLog Table (New)

```sql
CREATE TABLE identity.audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp       TIMESTAMP NOT NULL DEFAULT NOW(),
    admin_uid       VARCHAR(7),
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(20),
    entity_uid      VARCHAR(15),
    details         JSONB,
    ip_address      VARCHAR(45),
    user_agent      VARCHAR(256)
);

CREATE INDEX idx_audit_timestamp ON identity.audit_log(timestamp);
CREATE INDEX idx_audit_admin ON identity.audit_log(admin_uid);
CREATE INDEX idx_audit_action ON identity.audit_log(action);
```

---

## 5. Business Rules & Decision Logic

### 5.1 Authentication Flow (Preserved from Login.xaml.vb State Machine)

```
State: QR_SCAN
  → Receive QR data {uid, name}
  → Validate uid matches ADM-XXX pattern (BR6: QR_ADM_PREFIX)
  → Call CheckUser(uid, name) — verify exists in Admin table
  → Failure: "Invalid card" or "Admin not found"
  → Success: → State PIN_ENTRY

State: PIN_ENTRY
  → Receive PIN (6+ digits, upgraded from 4)
  → Check LOCKED_UNTIL (account lockout)
  → VerifyPin: bcrypt.verify(pin, pin_hash)
  → Failure: increment FAILED_ATTEMPTS, lock after 5 (BR_LOCKOUT)
  → Success: reset FAILED_ATTEMPTS, generate JWT → State AUTHENTICATED

State: AUTHENTICATED
  → JWT issued with claims: {uid, name, role, exp}
  → Session record created
  → AdminAuthenticated event published
```

### 5.2 Security Remediation Details

| Original Vulnerability | Severity | Remediation |
|-----------------------|----------|-------------|
| Plain text PIN (NCHAR(4)) | 🔴 Critical | bcrypt hash stored in pin_hash VARCHAR(128) |
| Plain text security Q&A | 🔴 Critical | bcrypt hash stored in answer_hash VARCHAR(128) |
| Weak 4-digit PIN (10K combos) | 🔴 Critical | Minimum 6 digits, complexity requirements |
| No rate limiting | 🔴 Critical | Account lockout after 5 failures for 15 minutes |
| Raw exceptions exposed | 🟠 High | Generic error messages, structured logging |
| No audit logging | 🟠 High | AuditLog table captures all actions |
| No session management | 🟡 Medium | JWT with expiry + Session table |
| No RBAC | 🟡 Medium | Role column: ADMIN, SUPER_ADMIN, READONLY |
| Default test credentials | 🟠 High | Removed from production seed data |
| Unencrypted connection | 🔴 Critical | TLS required (Encrypt=True equivalent), HTTPS enforced |

### 5.3 RBAC Implementation (New)

| Role | Permissions |
|------|------------|
| READONLY | View books, members, statistics |
| ADMIN | All CRUD operations on books, members |
| SUPER_ADMIN | Admin management, semester change, system configuration |

---

## 6. Error Handling Strategy

| Code | Description |
|------|-------------|
| AUTH-001 | Invalid credentials (generic — no detail leakage) |
| AUTH-002 | Account locked |
| AUTH-003 | Session expired |
| AUTH-004 | Invalid refresh token |
| AUTH-005 | Admin not found |
| AUTH-006 | Insufficient permissions |

---

## 7. Integration Patterns

### 7.1 Published Language: JWT Token Format

All services validate JWT tokens issued by this service. Token verification via public key (asymmetric RS256).

**JWT Claims:**
```json
{
  "sub": "ADM-001",
  "name": "TestAdmin",
  "role": "ADMIN",
  "iat": 1705312200,
  "exp": 1705315800,
  "iss": "carrel-identity-service"
}
```

**Key Distribution:** Public key available via JWKS endpoint: `GET /api/v1/auth/.well-known/jwks.json`

### 7.2 All Services → Identity (Token Validation)
Each microservice validates JWT locally using the public key. No synchronous call to Identity Service needed for most requests.

---

## 8. Legacy Method Mapping

| # | Original Method | Original Service | New Endpoint | HTTP |
|---|----------------|------------------|--------------|------|
| 1 | `AdminService.CheckUser(uid, name)` | AdminService.vb | `/api/v1/auth/login` (step 1) | POST |
| 2 | `AdminService.MatchPin(uid, pin)` | AdminService.vb | `/api/v1/auth/login` (step 2) | POST |
| 3 | `AdminService.GetAdmin(uid)` | AdminService.vb | `/api/v1/admin/{uid}` | GET |
| 4 | `AdminService.AddAdmin(admin)` | AdminService.vb | `/api/v1/admin` | POST |
| 5 | `AdminService.EditAdmin(admin, uid)` | AdminService.vb | `/api/v1/admin/{uid}` | PUT |
| 6 | `AdminService.GetLastUid()` | AdminService.vb | `/api/v1/admin/latest` | GET |

**✅ All 6 AdminService auth/admin methods mapped (ChangeSem → Academic Operations Service).**

---

## 9. Test Specifications

| Test | Expected | Priority |
|------|----------|----------|
| Login with valid QR + valid PIN → JWT issued | Token + refresh token returned | High |
| Login with invalid QR (no ADM prefix) → 400 | Bad request | High |
| Login with valid QR + wrong PIN → 401 | FAILED_ATTEMPTS incremented | High |
| 5 failed PINs → account locked | 423 Locked for 15 minutes | High |
| Login after lockout expires → allowed | Success if correct PIN | Medium |
| GetAdmin returns profile (no PIN/hash) | 6 fields minus security data | High |
| AddAdmin stores PIN as bcrypt hash | pin_hash is bcrypt, not plain text | High |
| EditAdmin with new PIN re-hashes | New bcrypt hash stored | High |
| JWT validation with valid token → success | Claims extracted | High |
| JWT validation with expired token → 401 | Token rejected | High |
| Audit log captures login attempt | Record in audit_log table | Medium |
| RBAC: READONLY cannot delete members | 403 Forbidden | Medium |

---

> **Previous:** [Member Service](./member-service.md) | **Next:** [Academic Operations Service](./academic-operations-service.md)

*Generated by AI-Assisted Microservice Design*
