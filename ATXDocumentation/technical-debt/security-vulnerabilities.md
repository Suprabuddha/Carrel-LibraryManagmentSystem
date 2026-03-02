# Security Vulnerabilities

> [← Outdated Components](./outdated-components.md) | [Maintenance Burden →](./maintenance-burden.md)

---

## 1. Authentication Weaknesses

### 1.1 Plain Text PIN Storage 🔴 Critical
- **Location:** `Admin` table, `PIN` column (`NCHAR(4)`)
- **Issue:** Admin PINs are stored as plain text in the database
- **Impact:** Anyone with database access can read all admin PINs
- **Remediation:** Implement bcrypt, scrypt, or PBKDF2 hashing; store salted hash instead of raw PIN
- **Source Reference:** `Database/CARREL.sql`, line 80; `AdminService.MatchPin` compares plain text

### 1.2 Weak Authentication Factor 🔴 Critical
- **Location:** `Login.xaml.vb`, `TxtPIN_TextChanged()`
- **Issue:** 4-digit numeric PIN = only 10,000 possible combinations
- **Impact:** Trivially brute-forceable; no rate limiting or lockout mechanism
- **Remediation:** Increase PIN length; add lockout after N failed attempts; consider stronger authentication

### 1.3 Plain Text Security Questions 🔴 Critical
- **Location:** `Admin` table, `SECURITYQUESTION` and `ANSWER` columns
- **Issue:** Security questions and answers stored as NVARCHAR(MAX) plain text
- **Impact:** Compromise of one admin's security Q&A enables account recovery attack
- **Remediation:** Hash security answers; consider eliminating security questions entirely (known weak pattern)

### 1.4 Default Test Credentials 🟠 High
- **Location:** `Database/CARREL.sql`, line 186
- **Issue:** Seed data includes TEST admin with PIN "0000" and known security Q&A
- **Impact:** Default credentials left in production; phone "9876543210" and answer "1234567890" are guessable
- **Remediation:** Remove test data from production scripts; require admin setup on first launch

---

## 2. Data Protection Weaknesses

### 2.1 Unencrypted Database Connection 🔴 Critical
- **Location:** `App.config`, connection string
- **Issue:** `Encrypt=False;TrustServerCertificate=True`
- **Impact:** Database traffic is unencrypted; man-in-the-middle attack possible on network
- **Remediation:** Set `Encrypt=True` and configure proper server certificate

### 2.2 Connection String Exposure 🟡 Medium
- **Location:** `App.config`
- **Issue:** Connection string stored in plain text configuration file
- **Impact:** Accessible to anyone who can read the application directory
- **Remediation:** Use DPAPI encryption for connection strings; use Windows credential management

### 2.3 No Data Encryption at Rest 🟡 Medium
- **Location:** All database tables
- **Issue:** No Transparent Data Encryption (TDE) or column-level encryption
- **Impact:** Database files on disk contain all data in plain text
- **Remediation:** Enable TDE for the CARREL database; encrypt sensitive columns

---

## 3. Information Disclosure

### 3.1 Raw Exception Messages to Users 🟠 High
- **Location:** Multiple files — all service classes, `Login.xaml.vb`, `DashBoard.xaml.vb`
- **Issue:** `MsgBox(ex.ToString())` shows full stack traces, SQL queries, connection details
- **Impact:** Exposes internal architecture, database schema, and file paths to users
- **Remediation:** Show generic error messages; log detailed exceptions to a file/service
- **Examples:**
  - `AdminService.MatchPin` (line 27): `MsgBox(ex.ToString())`
  - `BookService.AddBook` (line 22): `MsgBox(ex.ToString())`
  - `DashBoard.SendImage_Tick` (line 58): `MsgBox(ex.ToString)`

### 3.2 QR Code Contains Sensitive Data 🟡 Medium
- **Location:** QR code generation and scanning throughout
- **Issue:** QR codes contain admin UID and first name in plain JSON
- **Impact:** Anyone who photographs an admin card can extract credentials
- **Remediation:** Encrypt QR code content; use signed tokens instead of plain data

---

## 4. Input Validation Gaps

### 4.1 Client-Side Only Validation 🟡 Medium
- **Location:** `BookForm.xaml.vb`, `MemberForm.xaml.vb`, `AdminForm.xaml.vb`
- **Issue:** Input validation uses only client-side `PreviewTextInput` regex and `ValidationRule` subclasses
- **Impact:** Validation can be bypassed; no server-side (database constraint) validation for many fields
- **Remediation:** Add CHECK constraints in database; validate in service layer
- **Positive Note:** ✅ All SQL queries use parameterized values — SQL injection is mitigated

### 4.2 No MAXBOOKS Enforcement 🟡 Medium
- **Location:** `MemberPopup.xaml.vb`, borrow logic
- **Issue:** The `MAXBOOKS` column (default 2) exists in the database but is never checked in the application before allowing a borrow
- **Impact:** Members can borrow unlimited books despite the configured limit
- **Remediation:** Check borrowed count against MAXBOOKS before allowing `BookService.Borrowed()`

---

## 5. Missing Security Controls

### 5.1 No Audit Logging 🟠 High
- **Issue:** No logging of admin logins, data modifications, or deletions
- **Impact:** Cannot trace who performed what action; no forensics capability
- **Remediation:** Implement audit trail table; log all CRUD operations with timestamp and admin UID

### 5.2 No Session Management 🟡 Medium
- **Issue:** Once authenticated, the admin session never expires; no re-authentication required
- **Impact:** Unattended terminals remain authenticated indefinitely
- **Remediation:** Implement idle timeout; require re-authentication for sensitive operations (delete, semester change)

### 5.3 No Role-Based Access Control 🟡 Medium
- **Issue:** All admins have identical permissions; no roles or privilege levels
- **Impact:** Any admin can delete members, change semesters, add other admins
- **Remediation:** Implement role system (e.g., Admin, Librarian, ReadOnly)

---

## Severity Summary

| Severity | Count | Key Areas |
|----------|-------|-----------|
| 🔴 Critical | 5 | PIN storage, weak auth, unencrypted connection, security Q&A |
| 🟠 High | 3 | Exception exposure, default creds, no audit logging |
| 🟡 Medium | 6 | Client-only validation, QR data, connection string, session, RBAC, MAXBOOKS |

---

> [← Outdated Components](./outdated-components.md) | [Maintenance Burden →](./maintenance-burden.md)

*Generated by ATX Comprehensive Codebase Analysis*
