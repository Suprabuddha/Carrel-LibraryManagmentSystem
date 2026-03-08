# Member Service — Microservice Implementation Document

> Bounded Context: Member Management | Carrel Library Management System Modernization

---

## 1. Service Overview

| Property | Value |
|----------|-------|
| **Service Name** | Member Service |
| **Domain** | Library member and department lifecycle management |
| **Bounded Context** | Member Management |
| **Team Ownership** | Member Team |
| **Technology Stack** | C# / .NET 8, ASP.NET Core Web API, Entity Framework Core, PostgreSQL |
| **Container** | Docker, deployed on AWS ECS Fargate |
| **Source Monolith Components** | MemberService.vb (7 methods), DepartmentService.vb (2 methods) |

---

## 2. Domain Model

### 2.1 Aggregates

**Member Aggregate (Root)** — 9 columns, lifecycle: Created → Active(SEM 1-5) → Graduated(SEM=6, deleted)

**Department Aggregate (Reference Data)** — 2 columns, lifecycle: Created (immutable)

### 2.2 Domain Events Published

| Event | Payload | Topic |
|-------|---------|-------|
| MemberAdded | `{ memberUid, fName, lName, phone, dept, sem }` | `member-events` |
| MemberEdited | `{ memberUid, fName, lName, phone, dept, sem }` | `member-events` |
| MemberDeleted | `{ memberUid }` | `member-events` |
| MemberSemesterIncremented | `{ memberUid, oldSem, newSem }` | `member-events` |
| MemberGraduated | `{ memberUid, fName }` | `member-events` |
| DepartmentAdded | `{ deptId, name }` | `member-events` |

### 2.3 Domain Events Subscribed

| Event | Source | Queue | Action |
|-------|--------|-------|--------|
| SemesterChanged | Academic Operations Service | `member-svc-academic-q` | Execute: delete SEM=6 members (publish MemberGraduated for each), increment SEM for SEM>0 (publish MemberSemesterIncremented for each) |

---

## 3. Complete API Design

### 3.1 POST /api/v1/members — Add Member

**Replaces:** `MemberService.AddMember(member)`

**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "phone": "9876543210",
  "department": "BCA",
  "semester": 1
}
```

**Validation Rules:**
- `firstName`: Required, alpha-only, max 50 chars
- `lastName`: Optional, alpha-only, max 50 chars
- `phone`: Required, exactly 10 digits
- `department`: Required, must exist in departments table
- `semester`: Required, integer 1-6

**Response (201 Created):**
```json
{
  "uid": "MEM-0001",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "9876543210",
  "department": "BCA",
  "semester": 1,
  "maxBooks": 2,
  "dues": 0
}
```

### 3.2 GET /api/v1/members/{uid} — Get Member Details

**Replaces:** `MemberService.GetMember(uid)`

**Response (200 OK):**
```json
{
  "uid": "MEM-0001",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "9876543210",
  "department": "BCA",
  "semester": 3,
  "maxBooks": 2,
  "dues": 0
}
```

### 3.3 GET /api/v1/members/{uid}/name — Get Member Name

**Replaces:** `MemberService.GetMemberById(memberId)`

**Response (200 OK):**
```json
{ "uid": "MEM-0001", "firstName": "John" }
```

### 3.4 PUT /api/v1/members/{uid} — Edit Member

**Replaces:** `MemberService.EditMember(uid, member)`

**Request Body:** Same schema as POST (all fields updatable except UID)

**Response (200 OK):** Updated member object

### 3.5 DELETE /api/v1/members/{uid} — Delete Member

**Replaces:** `MemberService.Delete(uid)`

**Response (200 OK):**
```json
{ "uid": "MEM-0001", "deleted": true, "message": "Member deleted successfully" }
```

**Side Effects:** Publishes MemberDeleted event → Circulation Service returns active borrows.

### 3.6 GET /api/v1/members/stats — Get Member Statistics

**Replaces:** `MemberService.TotalMembers()`

**Response (200 OK):**
```json
{ "totalMembers": 150, "membersBySemester": { "1": 30, "2": 28, "3": 25, "4": 27, "5": 22, "6": 18 } }
```

### 3.7 GET /api/v1/members/latest — Get Last Added Member

**Replaces:** `MemberService.GetLastUid()`

**Response (200 OK):** Member object of the most recently added member.

### 3.8 GET /api/v1/members/departments — Get All Departments

**Replaces:** `DepartmentService.GetDept()`

**Response (200 OK):**
```json
{ "departments": [ { "id": "uuid-1", "name": "BCA" }, { "id": "uuid-2", "name": "MBA" } ], "total": 10 }
```

### 3.9 POST /api/v1/members/departments — Add Department

**Replaces:** `DepartmentService.AddDepatment(dept)` (typo corrected)

**Request Body:**
```json
{ "name": "BCA" }
```

**Response (201 Created):**
```json
{ "id": "uuid-new", "name": "BCA" }
```

---

## 4. Database Schema

### 4.1 Member Table

```sql
CREATE TABLE member.members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    uid             VARCHAR(9) UNIQUE NOT NULL,    -- MEM-XXXX
    first_name      VARCHAR(50) NOT NULL,
    last_name       VARCHAR(50),
    phone           CHAR(10) NOT NULL,
    dept_id         UUID NOT NULL REFERENCES member.departments(id),
    semester        SMALLINT NOT NULL CHECK (semester BETWEEN 1 AND 6),
    max_books       SMALLINT NOT NULL DEFAULT 2 CHECK (max_books > 0),
    dues            INTEGER NOT NULL DEFAULT 0 CHECK (dues >= 0),
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_members_uid ON member.members(uid);
CREATE INDEX idx_members_semester ON member.members(semester);
CREATE INDEX idx_members_dept ON member.members(dept_id);
```

### 4.2 Department Table

```sql
CREATE TABLE member.departments (
    id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name  VARCHAR(10) UNIQUE NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### 4.3 Migration Notes

| Monolith | New | Transformation |
|----------|-----|----------------|
| Member.DEPT (NVARCHAR(5) name) | member.dept_id (UUID FK) | Lookup department by name → use ID as FK |
| Member.SEM (TINYINT, no CHECK) | member.semester (SMALLINT, CHECK 1-6) | Enforced constraint |
| Member.MAXBOOKS (TINYINT, unenforced) | member.max_books (SMALLINT, CHECK > 0) | Now enforced via Circulation Service |
| Member.DUES (NVARCHAR(MAX), unused) | member.dues (INTEGER, CHECK >= 0) | Proper type, future use |
| PII fields (plain text) | PII fields (application-level encryption) | Encrypt phone via AWS KMS |
| JSON intermediary INSERT | Direct INSERT via EF Core | JSON table/trigger eliminated |

---

## 5. Business Rules & Decision Logic

### 5.1 Member Creation
- Default MAXBOOKS=2, DUES=0 applied at database level
- Department must exist (FK constraint) — if new department needed, call POST /departments first
- Semester must be 1-6 (CHECK constraint)
- Phone must be 10 digits (API validation + DB constraint)

### 5.2 Add vs Edit Decision
- Original: Hidden LblUID in MemberForm.xaml.vb determines mode
- New: POST = create, PUT = update (explicit HTTP semantics)

### 5.3 Semester Change Event Handler
When SemesterChanged event received from Academic Operations Service:

```
1. BEGIN TRANSACTION
2. SELECT all members WHERE semester = 6
3. For each: DELETE member, publish MemberGraduated event
4. UPDATE members SET semester = semester + 1 WHERE semester > 0 AND semester < 6
5. For each affected: publish MemberSemesterIncremented event
6. COMMIT TRANSACTION
7. Publish confirmation to Academic Operations
```

**Improvement over monolith:** Original had two separate SQL statements without transaction wrapping. New version uses database transaction for atomicity.

### 5.4 Department Inline Addition
- MemberForm allows adding departments inline (dropdown + "add new")
- POST /departments creates department → response ID used in member creation

---

## 6. Error Handling Strategy

| Code | Description |
|------|-------------|
| MEM-001 | Member not found |
| MEM-002 | Department not found |
| MEM-003 | Invalid semester (not 1-6) |
| MEM-004 | Duplicate phone number |
| MEM-005 | Invalid request body |
| MEM-006 | Semester change failed |

---

## 7. Integration Patterns

### 7.1 Called By (Inbound REST)
- **Circulation Service** — GET /api/v1/members/{uid} for member validation and MAXBOOKS check
- **Front-End** — All member endpoints

### 7.2 Events Published → Subscribers
- MemberDeleted → Circulation Service (return active borrows)
- MemberGraduated → Circulation Service (return active borrows)
- DepartmentAdded → Front-End (dropdown refresh via WebSocket/polling)

### 7.3 Events Subscribed
- SemesterChanged from Academic Operations → Execute semester change logic

---

## 8. Legacy Method Mapping

| # | Original Method | Original Service | New Endpoint | HTTP |
|---|----------------|------------------|--------------|------|
| 1 | `MemberService.AddMember(member)` | MemberService.vb | `/api/v1/members` | POST |
| 2 | `MemberService.GetMember(uid)` | MemberService.vb | `/api/v1/members/{uid}` | GET |
| 3 | `MemberService.GetMemberById(memberId)` | MemberService.vb | `/api/v1/members/{uid}/name` | GET |
| 4 | `MemberService.EditMember(uid, member)` | MemberService.vb | `/api/v1/members/{uid}` | PUT |
| 5 | `MemberService.Delete(uid)` | MemberService.vb | `/api/v1/members/{uid}` | DELETE |
| 6 | `MemberService.TotalMembers()` | MemberService.vb | `/api/v1/members/stats` | GET |
| 7 | `MemberService.GetLastUid()` | MemberService.vb | `/api/v1/members/latest` | GET |
| 8 | `DepartmentService.GetDept()` | DepartmentService.vb | `/api/v1/members/departments` | GET |
| 9 | `DepartmentService.AddDepatment(dept)` | DepartmentService.vb | `/api/v1/members/departments` | POST |

**✅ All 7 MemberService + 2 DepartmentService = 9 methods mapped.**

---

## 9. Test Specifications

| Test | Expected | Priority |
|------|----------|----------|
| AddMember with valid data → member created | UID generated, defaults applied | High |
| AddMember with invalid semester (7) → 400 | Validation error | High |
| GetMember returns all 7 fields | Complete member object | Medium |
| EditMember updates fields by UID | Updated record | Medium |
| DeleteMember removes record | MemberDeleted event published | High |
| TotalMembers returns count | Integer count | Medium |
| GetLastUid returns MEM-XXXX format | Pattern match | Medium |
| SemesterChanged event: SEM=6 deleted | Members removed, MemberGraduated published | High |
| SemesterChanged event: SEM 1-5 incremented | Semester+1, MemberSemesterIncremented published | High |
| SemesterChanged event: SEM=0 not affected | No change for SEM=0 | Medium |
| AddDepartment → department created | No duplicates | Medium |

---

> **Previous:** [Circulation Service](./circulation-service.md) | **Next:** [Identity & Access Service](./identity-access-service.md)

*Generated by AI-Assisted Microservice Design*
