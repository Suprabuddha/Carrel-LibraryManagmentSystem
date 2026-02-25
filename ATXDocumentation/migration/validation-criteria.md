# Validation Criteria

## Table of Contents
- [Overview](#overview)
- [Acceptance Criteria by Phase](#acceptance-criteria-by-phase)
- [Component Validation Criteria](#component-validation-criteria)
- [Quality Gates](#quality-gates)
- [Sign-off Requirements](#sign-off-requirements)

## Overview

This document defines the validation criteria and acceptance standards for each migration phase and component. All criteria must be met before proceeding to the next phase or considering a component migration complete.

### Validation Principles

1. **Objective Criteria**: All criteria must be measurable and verifiable
2. **Incremental Validation**: Validate after each component migration
3. **No Regression**: Existing functionality must be preserved
4. **Quality Standards**: Code quality must meet or exceed original implementation
5. **Documentation Required**: All changes must be documented

---

## Acceptance Criteria by Phase

### Phase 1: Infrastructure & Foundation

**Overall Phase Goal**: Establish secure, well-typed foundation with no external dependencies

#### Exit Criteria

✅ **EC1.1**: Configuration Management
- Connection strings externalized from code
- No hardcoded credentials in any file
- Configuration values loaded from secure source (environment variables or key vault)
- Connection factory provides valid SqlConnection instances
- All configuration access is centralized

✅ **EC1.2**: Data Models
- All data models properly typed with Option Strict On
- Book, Member, and Admin classes have explicit type definitions
- INotifyPropertyChanged implemented for WPF binding support
- Data annotations present for validation
- JSON serialization/deserialization functional
- Unit tests pass (15+ tests minimum)

✅ **EC1.3**: Validation Framework
- ISBN-10 validation with checksum verification
- ISBN-13 validation with checksum verification
- Phone number format validation
- Email format validation (if applicable)
- All validation rules have unit tests
- Validation errors provide clear user feedback
- Unit tests pass (15+ tests minimum)

**Phase 1 Completion Checklist:**
- [ ] All configuration externalized
- [ ] No hardcoded credentials detected
- [ ] All data models fully typed
- [ ] Validation framework enhanced
- [ ] 30+ unit tests passing
- [ ] Code review completed
- [ ] Documentation updated

---

### Phase 2: Core Services & Data Access

**Overall Phase Goal**: Secure, testable service layer with no critical vulnerabilities

#### Exit Criteria

✅ **EC2.1**: Security Vulnerabilities Resolved
- **CRITICAL**: Newtonsoft.Json updated to 13.0.3 or later (CVE-2024-21907 fixed)
- **CRITICAL**: All admin passwords hashed with bcrypt or Argon2
- **CRITICAL**: No plain text passwords or PINs in database or code
- **CRITICAL**: No hardcoded credentials anywhere in codebase
- **CRITICAL**: All SQL queries use parameterized queries
- **CRITICAL**: SQL injection vulnerability audit completed and passed
- **CRITICAL**: No test accounts in production database scripts

✅ **EC2.2**: Service Architecture
- All 5 services have defined interfaces (IBookService, IMemberService, etc.)
- Repository pattern implemented for data access
- Dependency injection configured and functional
- All service methods use async/await consistently
- No direct SqlConnection instantiation in service methods
- Connection management uses using statements or equivalent

✅ **EC2.3**: Logging and Error Handling
- Logging framework implemented (NLog, Serilog, or log4net)
- All exceptions logged with appropriate severity levels
- User-friendly error messages replace technical MsgBox dialogs
- Structured logging implemented (not just ToString())
- Log files stored in appropriate location
- Sensitive data excluded from logs (passwords, PINs, etc.)

✅ **EC2.4**: Testing
- Unit tests for all 5 services (minimum 50 tests)
- All service methods have test coverage
- Mocking framework used for database dependencies
- Integration tests with test database (minimum 10 tests)
- All tests pass
- Code coverage ≥80% for service layer

✅ **EC2.5**: Authentication Security
- AdminService authentication uses hashed passwords
- Password complexity requirements enforced
- Failed login attempts logged
- No timing attacks possible (constant-time comparison)
- Session management implemented securely

**Phase 2 Completion Checklist:**
- [ ] CVE-2024-21907 resolved
- [ ] All passwords hashed (verified in database)
- [ ] SQL injection audit passed
- [ ] All service interfaces defined
- [ ] Dependency injection working
- [ ] Logging framework operational
- [ ] 60+ tests passing (50 unit + 10 integration)
- [ ] Code coverage ≥80%
- [ ] Security review completed
- [ ] Code review completed
- [ ] Documentation updated

---

### Phase 3: Business Logic & Utilities

**Overall Phase Goal**: Modern, maintainable utility layer with no unmaintained dependencies

#### Exit Criteria

✅ **EC3.1**: AForge Replacement (CRITICAL)
- **CRITICAL**: AForge completely removed from project
- **CRITICAL**: Modern camera API integrated (OpenCvSharp, MediaCapture, or equivalent)
- **CRITICAL**: Camera enumeration functional
- **CRITICAL**: Frame capture operational
- **CRITICAL**: No runtime dependencies on AForge DLLs
- Camera abstraction (ICamera interface) defined
- Resource disposal implemented correctly
- Error handling for no-camera scenarios
- Unit tests for camera operations (8+ tests)

✅ **EC3.2**: ZXing.Net Updates
- ZXing.Net updated to 0.16.9 or later
- QR generation functional
- QR scanning functional
- QrGenerator interface defined
- QRDecoder interface defined
- Unit tests pass (14+ tests for both components)

✅ **EC3.3**: Integration Testing
- End-to-end QR flow functional (generation → scanning → authentication)
- Camera + QRDecoder integration tested
- Performance acceptable (QR scan within 3 seconds)
- Memory management verified (no leaks during continuous scanning)

✅ **EC3.4**: Dependency Injection
- All utilities registered in DI container
- UI forms receive utilities via constructor injection
- No direct instantiation of Camera, QRDecoder, or QrGenerator in forms

**Phase 3 Completion Checklist:**
- [ ] AForge completely removed
- [ ] Modern camera API functional
- [ ] ZXing.Net updated
- [ ] All utility interfaces defined
- [ ] 22+ utility tests passing
- [ ] Integration tests passing
- [ ] No memory leaks detected
- [ ] Performance benchmarks met
- [ ] Code review completed
- [ ] Documentation updated

---

### Phase 4: Presentation Layer

**Overall Phase Goal**: Modern, maintainable UI with MVVM pattern and updated dependencies

#### Exit Criteria

✅ **EC4.1**: MaterialDesignThemes Update
- MaterialDesignThemes updated to 5.x
- MaterialDesignColors updated to latest version
- All 14 forms display correctly
- No rendering issues on Windows 10/11
- Theme applies consistently across all forms
- Color schemes functional

✅ **EC4.2**: MVVM Pattern Implementation
- All 14 forms converted to MVVM pattern
- ViewModels implement INotifyPropertyChanged
- Data binding functional (two-way where appropriate)
- Commands implemented for all user actions
- No code-behind business logic (only view logic)
- ViewModels testable in isolation

✅ **EC4.3**: Dependency Injection in UI
- All forms receive services via constructor injection
- No direct service instantiation in code-behind
- DI container configured in Application.xaml.cs
- All services, utilities, and ViewModels registered
- Lifetime management configured correctly

✅ **EC4.4**: Async Operations
- All service calls use async/await
- UI remains responsive during operations
- Loading indicators displayed during async operations
- Cancel operations supported where appropriate
- No UI freezing during database operations

✅ **EC4.5**: Validation and Error Handling
- WPF validation rules functional
- Validation errors display in UI
- User-friendly error messages
- Error dialogs replace technical MsgBox popups
- All validation scenarios tested

✅ **EC4.6**: Critical Path Functionality
- Login form functional with QR scanning
- Dashboard loads and displays statistics
- Book CRUD operations functional
- Member CRUD operations functional
- Admin CRUD operations functional
- Borrow/return workflow operational
- ID card generation functional
- All navigation flows working

**Phase 4 Completion Checklist:**
- [ ] MaterialDesignThemes 5.x integrated
- [ ] All 14 forms migrated to MVVM
- [ ] Dependency injection throughout UI
- [ ] All UI functional tests passing (15+ tests)
- [ ] No regression in functionality
- [ ] Performance acceptable (UI responsive)
- [ ] User acceptance testing completed
- [ ] Code review completed
- [ ] Documentation updated

---

## Component Validation Criteria

### Service Layer Components

#### BookService Validation

**Functional Criteria:**
- ✅ AddBook inserts book with correct JSON serialization
- ✅ GetBookById retrieves and deserializes correctly
- ✅ GetAllBooks returns complete collection
- ✅ UpdateBook persists changes
- ✅ DeleteBook removes book (with referential integrity checks)
- ✅ SearchBooks returns accurate results
- ✅ BorrowBook decrements quantity
- ✅ ReturnBook increments quantity
- ✅ GetBooksBorrowedByMember returns accurate list

**Technical Criteria:**
- ✅ IBookService interface defined
- ✅ All methods async
- ✅ Parameterized queries throughout
- ✅ No SQL injection vulnerabilities
- ✅ Logging implemented
- ✅ Error handling comprehensive
- ✅ Unit tests ≥90% coverage
- ✅ Integration tests pass

---

#### MemberService Validation

**Functional Criteria:**
- ✅ AddMember inserts with JSON serialization
- ✅ GetMemberById retrieves correctly
- ✅ GetAllMembers returns collection
- ✅ UpdateMember persists changes
- ✅ DeleteMember handles referential integrity
- ✅ SearchMembers returns accurate results

**Technical Criteria:**
- ✅ IMemberService interface defined
- ✅ All methods async
- ✅ Parameterized queries
- ✅ Logging implemented
- ✅ Unit tests ≥90% coverage

---

#### AdminService Validation

**Functional Criteria:**
- ✅ Authenticate verifies hashed passwords
- ✅ CreateAdmin hashes password before storage
- ✅ UpdateAdmin re-hashes password on change
- ✅ GetAdminById does not expose password hash
- ✅ GetAllAdmins excludes password hashes

**Security Criteria:**
- ✅ **CRITICAL**: No plain text passwords in database
- ✅ **CRITICAL**: Password hashing uses bcrypt or Argon2
- ✅ **CRITICAL**: No hardcoded credentials
- ✅ **CRITICAL**: No test accounts in production scripts
- ✅ Password complexity enforced
- ✅ Failed authentication logged
- ✅ No timing attacks possible
- ✅ Passwords never appear in logs

**Technical Criteria:**
- ✅ IAdminService interface defined
- ✅ All methods async
- ✅ Security audit passed
- ✅ Unit tests ≥95% coverage

---

### Utility Layer Components

#### Camera Validation

**Functional Criteria:**
- ✅ Enumerates available cameras
- ✅ Starts camera successfully
- ✅ Captures frames
- ✅ NewFrame event fires with valid Bitmap
- ✅ Stops camera cleanly
- ✅ Handles no-camera scenario gracefully

**Technical Criteria:**
- ✅ **CRITICAL**: AForge removed completely
- ✅ **CRITICAL**: Modern API integrated
- ✅ ICamera interface defined
- ✅ IDisposable implemented correctly
- ✅ Resource cleanup verified
- ✅ No memory leaks
- ✅ Unit tests pass

---

#### QRDecoder Validation

**Functional Criteria:**
- ✅ Decodes valid QR codes
- ✅ Returns null for invalid images
- ✅ Integrates with Camera
- ✅ StartScanning begins capture
- ✅ StopScanning stops cleanly
- ✅ Timeout handling functional

**Technical Criteria:**
- ✅ IQRDecoder interface defined
- ✅ Works with new Camera implementation
- ✅ ZXing.Net updated
- ✅ IDisposable implemented
- ✅ No memory leaks
- ✅ Unit tests pass

---

#### QrGenerator Validation

**Functional Criteria:**
- ✅ Generates valid QR codes
- ✅ Handles special characters
- ✅ Returns valid Bitmap
- ✅ Converts to WPF ImageSource

**Technical Criteria:**
- ✅ IQrGenerator interface defined
- ✅ ZXing.Net updated
- ✅ Memory management verified
- ✅ Unit tests pass

---

### UI Layer Components

#### Login Form Validation

**Functional Criteria:**
- ✅ QR scanning operational
- ✅ Valid QR authenticates and navigates
- ✅ Invalid QR shows error
- ✅ No camera scenario handled
- ✅ Error messages user-friendly

**Technical Criteria:**
- ✅ MVVM pattern implemented
- ✅ Dependencies injected
- ✅ Async authentication
- ✅ UI responsive
- ✅ MaterialDesignThemes 5.x

---

#### BookForm Validation

**Functional Criteria:**
- ✅ Add book functionality works
- ✅ Update book functionality works
- ✅ Author dropdown populates
- ✅ ISBN validation displays
- ✅ Save persists to database
- ✅ Error messages clear

**Technical Criteria:**
- ✅ MVVM pattern implemented
- ✅ IBookService injected
- ✅ Data binding functional
- ✅ Validation UI working
- ✅ Async operations

---

#### MemberForm Validation

**Functional Criteria:**
- ✅ Add member works
- ✅ Update member works
- ✅ Department dropdown populates
- ✅ Phone validation displays
- ✅ Save persists to database

**Technical Criteria:**
- ✅ MVVM pattern implemented
- ✅ IMemberService injected
- ✅ Data binding functional
- ✅ Validation UI working

---

## Quality Gates

### Code Quality Standards

**Mandatory Requirements:**
- ✅ Option Strict On for all VB.NET files
- ✅ No compiler warnings
- ✅ No code analysis warnings (critical or high)
- ✅ All public methods documented with XML comments
- ✅ Consistent naming conventions
- ✅ No magic strings or numbers (use constants)
- ✅ Proper error handling (no empty catch blocks)
- ✅ Async methods suffixed with "Async"

**Code Metrics:**
- ✅ Cyclomatic complexity ≤15 per method
- ✅ Method length ≤100 lines
- ✅ Class length ≤500 lines
- ✅ Code duplication ≤5%

---

### Test Coverage Standards

**Unit Test Coverage:**
- Service Layer: ≥90%
- Utility Layer: ≥85%
- Validation Layer: ≥95%
- ViewModel Layer: ≥80%
- Overall: ≥80%

**Integration Test Coverage:**
- All critical paths tested
- Database integration verified
- End-to-end workflows validated

**UI Test Coverage:**
- All forms have basic functional tests
- Critical workflows automated
- Minimum 15 UI tests

---

### Security Standards

**Mandatory Security Requirements:**
- ✅ **CRITICAL**: No SQL injection vulnerabilities
- ✅ **CRITICAL**: No plain text passwords
- ✅ **CRITICAL**: No hardcoded credentials
- ✅ **CRITICAL**: All authentication secure
- ✅ **CRITICAL**: CVE-2024-21907 resolved
- ✅ Input validation on all user inputs
- ✅ Output encoding where applicable
- ✅ Sensitive data excluded from logs
- ✅ Connection strings encrypted or externalized

**Security Testing:**
- ✅ SQL injection testing passed
- ✅ Authentication testing passed
- ✅ Authorization testing passed
- ✅ Penetration testing completed (if applicable)
- ✅ Security code review completed

---

### Performance Standards

**Response Time Requirements:**
- Dashboard load: ≤2 seconds
- Form load: ≤1 second
- Search operations: ≤1 second
- CRUD operations: ≤500ms
- QR scanning: ≤3 seconds

**Resource Usage:**
- Memory usage stable (no leaks)
- CPU usage reasonable (≤50% during normal operation)
- Database connections properly pooled
- No UI freezing during operations

---

## Sign-off Requirements

### Phase Sign-off

Each phase requires sign-off from:
1. **Development Lead**: Code quality, completeness
2. **QA Lead**: All tests passing, validation criteria met
3. **Security Lead**: Security vulnerabilities resolved (Phase 2)
4. **Product Owner**: Functionality preserved, acceptance criteria met

### Phase Sign-off Checklist Template

```
Phase: [Phase Number and Name]
Date: [Date]

✅ All exit criteria met
✅ All tests passing
✅ Code review completed
✅ Security review completed (if applicable)
✅ Documentation updated
✅ No known critical bugs
✅ Performance benchmarks met

Sign-offs:
- Development Lead: [Name] [Date]
- QA Lead: [Name] [Date]
- Security Lead: [Name] [Date] (Phase 2 only)
- Product Owner: [Name] [Date]

Notes: [Any additional notes or concerns]
```

---

### Final Migration Sign-off

Before considering migration complete, final sign-off required:

✅ **All 4 Phases Completed**
- Phase 1 signed off
- Phase 2 signed off
- Phase 3 signed off
- Phase 4 signed off

✅ **Complete System Validation**
- All 200+ tests passing
- User acceptance testing completed
- Performance testing completed
- Security audit completed

✅ **Documentation Complete**
- Technical documentation updated
- User documentation updated
- Deployment guide created
- Rollback plan documented

✅ **Production Readiness**
- Deployment tested in staging
- Rollback tested
- Monitoring and logging operational
- Support team trained

---

## Related Documentation

- [Component Migration Order](component-order.md)
- [Test Specifications](test-specifications.md)
- [Technical Debt Report](../technical-debt-report.md)
- [Dependencies](../architecture/dependencies.md)

---

*These validation criteria ensure that each component and phase meets quality, security, and functionality standards before proceeding with migration.*
