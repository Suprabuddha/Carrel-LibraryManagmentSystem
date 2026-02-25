# Security Vulnerabilities

## Table of Contents
- [Overview](#overview)
- [Critical Security Vulnerabilities](#critical-security-vulnerabilities)
- [High Severity Vulnerabilities](#high-severity-vulnerabilities)
- [Medium Severity Vulnerabilities](#medium-severity-vulnerabilities)
- [Security Best Practices Violations](#security-best-practices-violations)
- [Remediation Roadmap](#remediation-roadmap)

## Overview

This document catalogues all identified security vulnerabilities in the Carrel Library Management System, organized by severity level. Each vulnerability includes description, impact assessment, affected components, and remediation guidance.

### Security Risk Summary

| Severity | Count | Risk Level |
|----------|-------|------------|
| 🔴 Critical | 5 | Immediate action required |
| 🟠 High | 3 | Address urgently |
| 🟡 Medium | 4 | Plan remediation |
| **Total** | **12** | **High overall risk** |

---

## Critical Security Vulnerabilities

### 1. CVE-2024-21907: Newtonsoft.Json Denial of Service 🔴 CRITICAL

**CVE ID**: CVE-2024-21907  
**CVSS Score**: 7.5 (High)  
**Affected Component**: Newtonsoft.Json 10.0.3  
**Fixed In**: Newtonsoft.Json 13.0.1+

#### Vulnerability Description

A high-severity vulnerability in Newtonsoft.Json versions prior to 13.0.1 allows attackers to cause a denial of service (DoS) condition through specially crafted JSON input during deserialization.

#### Attack Vector

```json
// Malicious JSON payload example
{
  "deeply": {
    "nested": {
      "object": {
        // ... extremely deep nesting or circular references
        // causes stack overflow or infinite loop
      }
    }
  }
}
```

#### Affected Code Locations

**BookService.vb - Line 18:**
```vb
query.Parameters.Add(New SqlParameter("@JSONString", 
    JsonConvert.SerializeObject(book)))
```

**MemberService.vb - Line 16:**
```vb
query.Parameters.Add(New SqlParameter("@JSONString", 
    JsonConvert.SerializeObject(member)))
```

**AdminService.vb - Line 127:**
```vb
query.Parameters.Add(New SqlParameter("@JSONString", 
    JsonConvert.SerializeObject(admin)))
```

#### Impact Assessment

**Severity**: 🔴 Critical  
**Exploitability**: High  
**Impact**: Denial of Service, application crash

**Business Impact:**
- Application becomes unresponsive
- Library management operations halted
- Potential data loss if crash occurs during write operations
- Service interruption affecting all users

#### Proof of Exploitation Risk

While serialization (SerializeObject) is primarily used, the vulnerable library version is present in the application. Any future deserialization operations would be vulnerable.

#### Remediation

**Immediate Action Required:**

1. **Update NuGet Package:**
```powershell
Update-Package Newtonsoft.Json -Version 13.0.3
```

2. **Verify Update:**
```powershell
Get-Package Newtonsoft.Json
# Should show version 13.0.3 or later
```

3. **Test Thoroughly:**
- Test all JSON serialization in BookService
- Test all JSON serialization in MemberService
- Test all JSON serialization in AdminService
- Verify database operations complete successfully

4. **Validation:**
- ✅ Package version 13.0.3+
- ✅ All unit tests pass
- ✅ Integration tests with database pass
- ✅ No regression in functionality

**Complexity**: Very Low  
**Risk**: Minimal (backwards compatible update)

---

### 2. Hardcoded Credentials in Database Scripts 🔴 CRITICAL

**Vulnerability Type**: Hardcoded Secrets  
**CWE ID**: CWE-798 (Use of Hard-coded Credentials)

#### Vulnerability Description

Test admin account with hardcoded credentials exists in production database initialization script, creating a known backdoor into the system.

#### Affected Code Location

**File**: CARREL.sql - Line 242

```sql
-- INSERTING TEST ADMIN
INSERT INTO JSON (CATEGORY,DATA) VALUES (
    'ADM',
    '{
        "FName":"TEST",
        "LName":"TEST",
        "Phone":"9876543210",
        "Pin":"0000",
        "SecurityQuestion":"First Phone number",
        "Answer":"1234567890"
    }'
)
```

#### Vulnerability Details

- **Username/ID**: TEST TEST
- **PIN**: 0000 (trivially guessable)
- **Security Answer**: 1234567890 (hardcoded in source control)
- **Visibility**: Exposed in source control history
- **Risk**: Anyone with repository access has admin credentials

#### Impact Assessment

**Severity**: 🔴 Critical  
**Exploitability**: Very High  
**Impact**: Complete system compromise

**Attack Scenario:**
1. Attacker gains access to source repository (ex-employee, repo leak, etc.)
2. Attacker finds test credentials in CARREL.sql
3. Attacker authenticates as admin using PIN "0000"
4. Attacker has full administrative access to system

**Business Impact:**
- Complete system compromise
- Unauthorized access to all data
- Potential data theft or manipulation
- Compliance violations (GDPR, etc.)
- Reputational damage

#### Remediation

**Immediate Actions:**

1. **Remove Test Account from Production:**
```sql
-- Remove test admin from database
DELETE FROM JSON 
WHERE CATEGORY = 'ADM' 
  AND JSON_VALUE(DATA, '$.Pin') = '0000';
```

2. **Remove from Database Scripts:**
```sql
-- Remove the INSERT statement from CARREL.sql
-- DO NOT commit any test credentials to source control
```

3. **Review Source Control History:**
- Consider git history rewrite if credentials were committed
- Notify security team if repository was public
- Rotate any other credentials that may be compromised

4. **Implement Secure Admin Creation:**
```vb
' Use secure password hashing for admin creation
Public Function CreateAdmin(admin As Admin, password As String) As Boolean
    Dim hashedPassword As String = BCrypt.Net.BCrypt.HashPassword(password)
    ' Store only hashed password
End Function
```

**Validation:**
- ✅ Test account removed from database
- ✅ Test account removed from all SQL scripts
- ✅ Source control history reviewed
- ✅ No other hardcoded credentials found
- ✅ Secure admin creation process implemented

---

### 3. No Password Hashing - Plain Text PINs 🔴 CRITICAL

**Vulnerability Type**: Cleartext Storage of Sensitive Information  
**CWE ID**: CWE-312 (Cleartext Storage of Sensitive Information)

#### Vulnerability Description

Admin and member PINs are stored in plain text (or trivially encoded) in the database JSON column, allowing anyone with database access to retrieve all authentication credentials.

#### Database Storage Pattern

```json
{
  "FName": "John",
  "LName": "Doe",
  "Pin": "1234",  // ⚠️ PLAIN TEXT PIN
  "SecurityQuestion": "First Phone number",
  "Answer": "9876543210"  // ⚠️ PLAIN TEXT ANSWER
}
```

#### Impact Assessment

**Severity**: 🔴 Critical  
**Exploitability**: High  
**Impact**: Authentication bypass, credential theft

**Attack Scenarios:**

1. **Database Compromise:**
   - Attacker gains SQL injection access (see vulnerability #4)
   - Attacker queries JSON column
   - Attacker extracts all PINs in plain text

2. **Backup File Exposure:**
   - Database backup file leaked or stolen
   - All credentials exposed in plain text
   - All user accounts compromised

3. **Insider Threat:**
   - DBA or developer with database access
   - Can view all PINs directly
   - No audit trail of PIN access

**Business Impact:**
- All user accounts compromised
- Privacy violation (GDPR, etc.)
- Loss of trust
- Potential identity theft

#### Remediation

**Implement Proper Password Hashing:**

1. **Choose Hashing Algorithm:**
   - **Recommended**: Argon2 (winner of Password Hashing Competition)
   - **Alternative**: bcrypt (widely used, well-tested)
   - **Not Recommended**: MD5, SHA-1, SHA-256 without salt

2. **Install Hashing Library:**
```powershell
# For bcrypt
Install-Package BCrypt.Net-Next

# For Argon2
Install-Package Isopoh.Cryptography.Argon2
```

3. **Implement Hashing in AdminService:**
```vb
Imports BCrypt.Net

Public Class AdminService
    Public Shared Function CreateAdmin(admin As Admin, password As String) As Integer
        ' Hash password with bcrypt (includes salt automatically)
        Dim hashedPassword As String = BCrypt.HashPassword(password, 12)
        
        ' Store only hashed password (never plain text)
        admin.PasswordHash = hashedPassword
        
        ' Insert into database
        ' ...
    End Function
    
    Public Shared Function Authenticate(username As String, password As String) As Admin
        ' Retrieve admin from database
        Dim admin As Admin = GetAdminByUsername(username)
        
        If admin IsNot Nothing Then
            ' Verify password against hash
            If BCrypt.Verify(password, admin.PasswordHash) Then
                Return admin
            End If
        End If
        
        Return Nothing
    End Function
End Class
```

4. **Database Migration:**
```sql
-- Add new column for hashed passwords
ALTER TABLE JSON ADD PasswordHash NVARCHAR(255);

-- Application will need to:
-- 1. Force password reset for all users, OR
-- 2. Migrate PINs by:
--    - Reading plain text PIN
--    - Hashing it
--    - Storing hash in PasswordHash column
--    - Removing plain text PIN from JSON
```

5. **Update Data Model:**
```vb
Public Class Admin
    Public Property FirstName As String
    Public Property LastName As String
    Public Property Phone As String
    Public Property PasswordHash As String  ' Not Pin
    ' Do NOT store plain text PIN
End Class
```

**Validation:**
- ✅ Hashing library installed
- ✅ All passwords hashed before storage
- ✅ Verify() function used for authentication
- ✅ No plain text passwords in database
- ✅ No plain text passwords in logs
- ✅ Database migration completed
- ✅ All users can authenticate with hashed passwords

---

### 4. SQL Injection Vulnerabilities 🔴 CRITICAL

**Vulnerability Type**: SQL Injection  
**CWE ID**: CWE-89 (SQL Injection)

#### Vulnerability Description

While most database operations use parameterized queries correctly, the pattern of string-based SQL command construction creates potential SQL injection risks, especially if code is modified incorrectly in the future.

#### Vulnerable Patterns

**Example 1 - BookService.vb:**
```vb
' Current code uses parameterized queries (GOOD)
Dim query = New SqlCommand("INSERT INTO JSON VALUES ('BOOK',@JSONString,@Number)", connection)
query.Parameters.Add(New SqlParameter("@JSONString", JsonConvert.SerializeObject(book)))

' BUT: String-based construction is risky
' If developer modifies to use string concatenation (BAD):
' Dim query = New SqlCommand("INSERT INTO JSON VALUES ('BOOK','" & bookJson & "'," & number & ")", connection)
```

**Example 2 - Search Functionality:**
```vb
' Potential risk if search uses concatenation
' VULNERABLE (if implemented this way):
Dim query = New SqlCommand("SELECT * FROM JSON WHERE DATA LIKE '%" & searchTerm & "%'", connection)

' SAFE (should be):
Dim query = New SqlCommand("SELECT * FROM JSON WHERE DATA LIKE @SearchTerm", connection)
query.Parameters.AddWithValue("@SearchTerm", "%" & searchTerm & "%")
```

#### Current Risk Assessment

**Current Implementation**: Generally SAFE (uses parameterized queries)  
**Risk**: MEDIUM → HIGH if code modified incorrectly  
**Severity if exploited**: 🔴 Critical

#### Impact Assessment

**If SQL Injection Exploited:**

1. **Data Breach:**
   - Attacker can extract all data from database
   - All books, members, admin credentials exposed

2. **Data Manipulation:**
   - Attacker can modify or delete data
   - Borrow records altered
   - Admin accounts created

3. **Authentication Bypass:**
   - Attacker can bypass authentication
   - Gain admin access without credentials

**Example Attack:**
```vb
' If search uses concatenation (VULNERABLE):
searchTerm = "' OR '1'='1'; DROP TABLE JSON; --"
' Results in: SELECT * FROM JSON WHERE DATA LIKE '%' OR '1'='1'; DROP TABLE JSON; --%'
```

#### Remediation

**Current Code Review Required:**

1. **Audit All SQL Queries:**
```vb
' Search for all SqlCommand instantiations
' Verify all use parameterized queries
' Examples to find:
'   New SqlCommand(...connection)
'   command.CommandText = ...
```

2. **Enforce Parameterized Queries:**
```vb
' ✅ CORRECT PATTERN:
Dim query As New SqlCommand("SELECT * FROM JSON WHERE CATEGORY = @Category", connection)
query.Parameters.AddWithValue("@Category", category)

' ❌ INCORRECT PATTERN (Never use):
Dim query As New SqlCommand("SELECT * FROM JSON WHERE CATEGORY = '" & category & "'", connection)
```

3. **Implement Input Validation:**
```vb
Public Function ValidateInput(input As String) As Boolean
    ' Reject potentially malicious input
    If input.Contains("'") OrElse input.Contains("--") OrElse input.Contains(";") Then
        Throw New ArgumentException("Invalid input detected")
    End If
    Return True
End Function
```

4. **Consider Stored Procedures:**
```sql
-- Create stored procedure for secure database access
CREATE PROCEDURE usp_GetBooksByCategory
    @Category NVARCHAR(50)
AS
BEGIN
    SELECT * FROM JSON WHERE CATEGORY = @Category
END
```

```vb
' Use stored procedure in VB.NET
Dim query As New SqlCommand("usp_GetBooksByCategory", connection)
query.CommandType = CommandType.StoredProcedure
query.Parameters.AddWithValue("@Category", category)
```

5. **Code Review Checklist:**
- ✅ All SQL queries use parameterized queries
- ✅ No string concatenation in SQL commands
- ✅ Input validation on all user inputs
- ✅ Stored procedures considered for critical operations
- ✅ ORM considered as alternative (Entity Framework)

**Validation:**
- ✅ Security audit completed
- ✅ All SQL queries reviewed
- ✅ No string concatenation found
- ✅ Input validation implemented
- ✅ Penetration testing performed

---

### 5. .NET Framework 4.6.1 Out of Support 🔴 CRITICAL

**Vulnerability Type**: Unsupported Software  
**CWE ID**: CWE-1104 (Use of Unmaintained Third Party Components)

#### Vulnerability Description

.NET Framework 4.6.1 reached end of support on April 26, 2022. No security updates or patches are being released, leaving the application vulnerable to any security issues discovered after that date.

#### Support Timeline

```
.NET Framework 4.6.1
├─ Released: November 2015
├─ Mainstream Support Ended: April 26, 2022
└─ Extended Support: None
    Status: ⚠️ UNSUPPORTED
```

#### Impact Assessment

**Severity**: 🔴 Critical  
**Exploitability**: Varies (depends on specific vulnerabilities)  
**Impact**: Framework-level vulnerabilities unpatched

**Risks:**

1. **Known Vulnerabilities:**
   - Security issues discovered after April 2022 remain unpatched
   - Public exploits available for known issues
   - No remediation available from Microsoft

2. **Compliance Violations:**
   - PCI-DSS requires supported software
   - GDPR requires appropriate security measures
   - Industry regulations may prohibit unsupported frameworks

3. **Future Vulnerabilities:**
   - New vulnerabilities will not be patched
   - Risk increases over time

#### Remediation

**Update to Supported Framework:**

**Option 1: .NET Framework 4.8.1 (Recommended Short-term)**
```xml
<TargetFramework>net481</TargetFramework>
```
- Still receives security updates
- Minimal breaking changes
- Can be done quickly

**Option 2: .NET 6 or .NET 8 (Recommended Long-term)**
```xml
<TargetFramework>net8.0-windows</TargetFramework>
```
- Modern platform with long-term support
- Better performance
- Requires more extensive testing

**Validation:**
- ✅ Framework updated
- ✅ Security support restored
- ✅ All functionality tested
- ✅ Compliance requirements met

---

## High Severity Vulnerabilities

### 6. Insufficient Input Validation 🟠 HIGH

**Vulnerability Type**: Improper Input Validation  
**CWE ID**: CWE-20 (Improper Input Validation)

#### Vulnerability Description

Minimal input validation throughout the application allows potentially malicious or malformed data to enter the system.

#### Examples of Missing Validation

**ISBN Validation:**
```vb
' Current: Only checks length, not format or checksum
If value.ToString.Trim.Length = 10 Then
    Return New ValidationResult(True,"")
End If
```

**Phone Number Validation:**
- No format validation
- Accepts any characters
- No length limits enforced

**Email Validation:**
- No email validation present (if email field exists)

**JSON Input:**
- No validation of JSON structure before deserialization
- Could cause exceptions or unexpected behavior

#### Impact Assessment

**Severity**: 🟠 High  
**Exploitability**: Medium  
**Impact**: Data integrity issues, potential injection attacks

**Risks:**
- Invalid data stored in database
- Application errors from malformed input
- Potential for injection attacks
- Data quality degradation

#### Remediation

1. **Enhance ISBN Validation:**
```vb
Public Function ValidateISBN(isbn As String) As Boolean
    isbn = isbn.Replace("-", "").Replace(" ", "")
    
    If isbn.Length = 10 Then
        ' ISBN-10 checksum validation
        Dim sum As Integer = 0
        For i As Integer = 0 To 9
            If i = 9 AndAlso isbn(i) = "X"c Then
                sum += 10
            Else
                sum += Integer.Parse(isbn(i)) * (10 - i)
            End If
        Next
        Return sum Mod 11 = 0
    ElseIf isbn.Length = 13 Then
        ' ISBN-13 checksum validation
        Dim sum As Integer = 0
        For i As Integer = 0 To 12
            Dim digit As Integer = Integer.Parse(isbn(i))
            sum += If(i Mod 2 = 0, digit, digit * 3)
        Next
        Return sum Mod 10 = 0
    End If
    
    Return False
End Function
```

2. **Implement Phone Validation:**
```vb
Public Function ValidatePhone(phone As String) As Boolean
    ' Remove formatting
    Dim cleaned As String = Regex.Replace(phone, "[^0-9]", "")
    ' Validate length (adjust for your region)
    Return cleaned.Length = 10
End Function
```

3. **Add FluentValidation:**
```vb
Public Class BookValidator
    Inherits AbstractValidator(Of Book)
    
    Public Sub New()
        RuleFor(Function(x) x.Title).NotEmpty().MaximumLength(200)
        RuleFor(Function(x) x.ISBN).Must(AddressOf ValidateISBN)
        RuleFor(Function(x) x.Author).NotEmpty()
    End Sub
End Class
```

---

### 7. Plaintext Connection Strings 🟠 HIGH

**Vulnerability Type**: Cleartext Storage of Sensitive Information  
**CWE ID**: CWE-312

#### Vulnerability Description

Database connection strings stored in plain text in App.config file.

**App.config:**
```xml
<connectionStrings>
    <add name="Carrel"
         connectionString="Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=CARREL;Integrated Security=True;..." />
</connectionStrings>
```

#### Remediation

1. **Encrypt Connection Strings:**
```powershell
# Encrypt connectionStrings section
aspnet_regiis -pef "connectionStrings" "C:\Path\To\App"
```

2. **Use Environment Variables:**
```vb
Dim connectionString As String = Environment.GetEnvironmentVariable("CARREL_DB_CONNECTION")
```

3. **Use Azure Key Vault (if applicable)**

---

### 8. No Logging of Security Events 🟠 HIGH

**Vulnerability Type**: Insufficient Logging  
**CWE ID**: CWE-778 (Insufficient Logging)

#### Vulnerability Description

No security event logging implemented. Failed authentication attempts, data access, and errors not logged.

#### Impact

- Cannot detect security breaches
- No audit trail
- Difficult to investigate incidents

#### Remediation

Implement comprehensive logging (see Maintenance Burden document for logging framework recommendations).

---

## Medium Severity Vulnerabilities

### 9. Exception Information Disclosure 🟡 MEDIUM

**Vulnerability Type**: Information Exposure Through an Error Message  
**CWE ID**: CWE-209

#### Vulnerability Description

Exceptions displayed directly to users via MsgBox reveal technical details.

```vb
Catch ex As Exception
    MsgBox(ex.ToString())  ' ⚠️ Exposes stack traces, file paths, etc.
End Try
```

#### Remediation

```vb
Catch ex As Exception
    Logger.Error(ex)  ' Log technical details
    MessageBox.Show("An error occurred. Please contact support.")  ' User-friendly message
End Try
```

---

### 10-12. Additional Medium Severity Issues

- **Session Management**: No session timeout or management
- **CSRF Protection**: No anti-CSRF tokens (if web-based)
- **Clickjacking Protection**: No X-Frame-Options (if web-based)

---

## Remediation Roadmap

### Immediate Actions (Week 1)

1. ✅ Update Newtonsoft.Json to 13.0.3+
2. ✅ Remove hardcoded test admin from database and scripts
3. ✅ Implement password hashing for admin authentication

### Short-term Actions (Weeks 2-4)

4. ✅ Update .NET Framework to 4.8.1
5. ✅ Audit all SQL queries for injection vulnerabilities
6. ✅ Implement comprehensive input validation
7. ✅ Encrypt connection strings

### Medium-term Actions (Months 2-3)

8. ✅ Implement security event logging
9. ✅ Update error handling to avoid information disclosure
10. ✅ Conduct security penetration testing
11. ✅ Implement security monitoring

---

## Related Documentation

- [Technical Debt Summary](summary.md)
- [Outdated Components](outdated-components.md)
- [Maintenance Burden](maintenance-burden.md)
- [Remediation Plan](remediation-plan.md)

---

*This security analysis is based on static code review and industry best practices. A comprehensive security audit including penetration testing is recommended before production deployment.*
