# 05 — Business Rules Summary

> Carrel Library Management System — Consolidated Business Rules per Microservice

---

## 1. Business Rules Index by Microservice

### 1.1 Catalog Service
| Rule ID | Description | Enforcement | Original State |
|---------|-------------|-------------|----------------|
| BR1 | ISBN must be exactly 10 digits | API validation + DB CHECK | Client-side only (IsbnLength) |
| BR2 | Required fields must not be empty | API validation + DB NOT NULL | Client-side only (NotEmpty) |
| BR3 | Price must be > 0 | API validation + DB CHECK | No enforcement |
| BR7 | Edit by ISBN updates ALL copies | Service logic (WHERE ISBN=@ISBN) | ✅ Enforced |
| BR-NEW-1 | ISBN is immutable after creation | API design (PUT by ISBN, no ISBN change) | Implicitly enforced |
| BR-NEW-2 | Cannot delete a borrowed book | API returns 409 if available=false | Not enforced |

### 1.2 Circulation Service
| Rule ID | Description | Enforcement | Original State |
|---------|-------------|-------------|----------------|
| BR8 | Borrow/return toggle via same scan | Front-end logic (CheckBookInList) | ✅ Enforced |
| BR13 | **MAXBOOKS limit** (max 2 borrows) | **API enforcement (NEW)** | ❌ NOT ENFORCED |
| BR14 | **DUES tracking** (overdue fees) | **Future capability (NEW)** | ❌ NOT USED |
| BR-NEW-3 | One active borrow per book | DB unique partial index | Not explicitly enforced |
| BR-NEW-4 | Member must exist to borrow | API validation via Member Service | Not validated |

### 1.3 Member Service
| Rule ID | Description | Enforcement | Original State |
|---------|-------------|-------------|----------------|
| BR18 | Semester must be 1-6 | DB CHECK + API validation | No constraint |
| BR4 | Names alpha-only | API validation | Client-side regex |
| BR-NEW-5 | Phone must be 10 digits | API validation + DB CHAR(10) | Client-side regex |
| BR17 | Department must exist | DB FK constraint | No FK (name ref only) |
| BR-NEW-6 | MAXBOOKS default 2 | DB DEFAULT + CHECK > 0 | Column existed, unused |

### 1.4 Identity & Access Service
| Rule ID | Description | Enforcement | Original State |
|---------|-------------|-------------|----------------|
| BR6 | QR must contain 'ADM' prefix | API validation | ✅ Enforced |
| BR9 | PIN minimum 6 digits (upgraded) | API validation | 4 digits, client-side |
| BR12 | Exit via admin QR scan | Front-end + logout API | ✅ Enforced |
| BR-NEW-7 | PIN stored as bcrypt hash | Service logic | ❌ Plain text |
| BR-NEW-8 | Account lockout after 5 failures | Service logic | ❌ No lockout |
| BR-NEW-9 | Session timeout (1 hour JWT) | JWT expiry | ❌ No session mgmt |
| BR-NEW-10 | RBAC (ADMIN, SUPER_ADMIN, READONLY) | JWT claims + API Gateway | ❌ No RBAC |
| BR-NEW-11 | Audit logging for all actions | AuditLog table | ❌ No audit logging |

### 1.5 Academic Operations Service
| Rule ID | Description | Enforcement | Original State |
|---------|-------------|-------------|----------------|
| BR5 | Semester change requires "SEMESTER" text | API validation | ✅ Enforced |
| BR10 | SEM=6 members deleted | Saga → Member Service | ✅ Enforced |
| BR11 | SEM>0 members incremented | Saga → Member Service | ✅ Enforced |
| BR-NEW-12 | Semester change requires SUPER_ADMIN | RBAC + API Gateway | ❌ Any admin could do it |
| BR-NEW-13 | Saga with compensation on failure | Orchestration pattern | ❌ No transaction wrapping |

---

## 2. Unenforced Rules Summary

| Rule | Impact | Resolution Service | Priority |
|------|--------|--------------------|----------|
| **MAXBOOKS limit** | Members can borrow unlimited books | Circulation Service | High |
| **DUES tracking** | No financial accountability for overdue books | Circulation Service | Medium |
| **FK constraints** (BORROWEDBY, AUTHOR, DEPT) | Referential integrity not guaranteed | Catalog, Member | High |
| **CHECK constraints** (SEM, PRICE) | Invalid data possible | Member, Catalog | Medium |
| **Book availability pre-check** on borrow | Double-borrow theoretically possible | Circulation (unique index) | High |

---

## 3. Error Handling Strategy (Replacing Original 6 Patterns)

| Original Pattern | Services Affected | New Pattern |
|-----------------|-------------------|-------------|
| Pattern 1: MsgBox + Return False | AdminService.MatchPin/CheckUser | Structured JSON error response, generic auth errors |
| Pattern 2: MsgBox + Throw (double display) | Most service methods | Single error response; front-end handles display |
| Pattern 3: Throw only | GetAdmin, GetBookById, GetMember | Standard HTTP error codes with correlation IDs |
| Pattern 4: Finally only (no catch) | EditAdmin, EditMember | Global exception handler with structured logging |
| Pattern 5: Empty catch blocks | QRDecoder.ScanQr | Front-end error boundary; QR library handles null frames |
| Pattern 6: User-friendly MsgBox | MemberPopup, AdminPopup, ViewBook | Inline snackbar notifications with retry options |

**All 6 patterns replaced with:**
- Structured JSON error responses with service-specific error codes
- Serilog structured logging to CloudWatch
- Global exception middleware in ASP.NET Core
- Correlation IDs across all requests for tracing
- No raw exceptions exposed to users

---

## 4. Security Rules Summary

| Security Rule | Service | Addresses Vulnerability |
|--------------|---------|----------------------|
| PIN hashing (bcrypt) | Identity & Access | Plain text PIN storage (Critical) |
| Security answer hashing | Identity & Access | Plain text security Q&A (Critical) |
| PIN minimum 6 digits | Identity & Access | Weak 4-digit PIN (Critical) |
| Account lockout | Identity & Access | No rate limiting (Critical) |
| JWT with expiry | Identity & Access | No session management (Medium) |
| RBAC | Identity & Access | No role-based access (Medium) |
| Audit logging | Identity & Access | No audit logging (High) |
| TLS/HTTPS | All services | Encrypt=False connection (Critical) |
| Generic error messages | All services | Raw exception exposure (High) |
| Encrypted QR tokens | Front-End | Plain JSON QR codes (Medium) |
| PII encryption | Identity, Member | Plain text PII (Medium) |

---

> **Previous:** [04 — Frontend Architecture](./04-frontend-architecture.md) | **Next:** [06 — Strangler Fig Plan](./06-strangler-fig-plan.md)

*Generated by AI-Assisted Business Rules Analysis*
