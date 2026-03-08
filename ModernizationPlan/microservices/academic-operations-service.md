# Academic Operations Service — Microservice Implementation Document

> Bounded Context: Academic Operations | Carrel Library Management System Modernization

---

## 1. Service Overview

| Property | Value |
|----------|-------|
| **Service Name** | Academic Operations Service |
| **Domain** | Semester lifecycle and academic calendar operations |
| **Bounded Context** | Academic Operations |
| **Team Ownership** | Academic / Platform Team |
| **Technology Stack** | C# / .NET 8, ASP.NET Core Web API, Entity Framework Core, PostgreSQL |
| **Container** | Docker, deployed on AWS ECS Fargate |
| **Source Monolith Components** | AdminService.vb (1 method: ChangeSem) |

---

## 2. Domain Model

### 2.1 Aggregates

**SemesterOperation Aggregate (New — Orchestration/Audit)**
- Fields: ID, TriggeredBy, TriggeredAt, MembersDeleted, MembersIncremented, Status, CompletedAt, ErrorDetails
- Lifecycle: PENDING → IN_PROGRESS → COMPLETED | FAILED → ROLLED_BACK

### 2.2 Domain Events Published

| Event | Payload | Topic |
|-------|---------|-------|
| SemesterChanged | `{ operationId, triggeredBy, timestamp }` | `academic-events` |
| MemberGraduated | `{ memberUid, operationId }` (relayed from Member Service) | `academic-events` |
| MemberSemesterIncremented | `{ memberUid, oldSem, newSem, operationId }` (relayed) | `academic-events` |

### 2.3 Domain Events Subscribed

| Event | Source | Action |
|-------|--------|--------|
| SemesterChangeCompleted | Member Service (confirmation) | Update SemesterOperation status to COMPLETED |
| SemesterChangeFailed | Member Service (failure) | Update status to FAILED, trigger compensation |

---

## 3. Complete API Design

### 3.1 POST /api/v1/academic/semester/change — Change Semester

**Replaces:** `AdminService.ChangeSem()`

| Property | Value |
|----------|-------|
| **Auth** | JWT Bearer (role: SUPER_ADMIN) |

**Request Body:**
```json
{
  "confirmationText": "SEMESTER",
  "triggeredBy": "ADM-001"
}
```

**Validation:** `confirmationText` must be exactly "SEMESTER" (BR5: SEM_CHANGE_CONFIRM preserved from original)

**Processing (Saga):**
1. Create SemesterOperation record with status=PENDING
2. Publish SemesterChanged event to `academic-events` topic
3. Member Service receives event and executes:
   - Step A: Identify SEM=6 members → Publish list to Circulation for borrowed book returns
   - Step B: Delete SEM=6 members → Publish MemberGraduated for each
   - Step C: Increment SEM for SEM>0 AND SEM<6 → Publish MemberSemesterIncremented for each
4. Member Service publishes SemesterChangeCompleted or SemesterChangeFailed
5. Academic Operations updates SemesterOperation record

**Response (202 Accepted):**
```json
{
  "operationId": "uuid-op",
  "status": "PENDING",
  "message": "Semester change initiated. Check status for progress.",
  "statusUrl": "/api/v1/academic/semester/status/uuid-op"
}
```

**Error Responses:**
- `400 Bad Request` — confirmationText != "SEMESTER"
- `401 Unauthorized` — Missing JWT
- `403 Forbidden` — Role not SUPER_ADMIN
- `409 Conflict` — Another semester change already in progress

### 3.2 GET /api/v1/academic/semester/status/{operationId} — Get Operation Status

**Response (200 OK):**
```json
{
  "operationId": "uuid-op",
  "status": "COMPLETED",
  "triggeredBy": "ADM-001",
  "triggeredAt": "2024-06-15T10:00:00Z",
  "completedAt": "2024-06-15T10:00:05Z",
  "membersDeleted": 18,
  "membersIncremented": 132
}
```

### 3.3 GET /api/v1/academic/semester/history — Get Semester Change History

**Response (200 OK):**
```json
{
  "operations": [
    { "operationId": "uuid-1", "status": "COMPLETED", "triggeredAt": "2024-06-15T10:00:00Z", "membersDeleted": 18, "membersIncremented": 132 },
    { "operationId": "uuid-2", "status": "COMPLETED", "triggeredAt": "2024-01-10T10:00:00Z", "membersDeleted": 15, "membersIncremented": 140 }
  ],
  "total": 2
}
```

---

## 4. Database Schema

### 4.1 SemesterOperation Table

```sql
CREATE TABLE academic.semester_operations (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    triggered_by          VARCHAR(7) NOT NULL,     -- Admin UID
    triggered_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    members_deleted       INTEGER DEFAULT 0,
    members_incremented   INTEGER DEFAULT 0,
    status                VARCHAR(15) NOT NULL DEFAULT 'PENDING'
                          CHECK (status IN ('PENDING','IN_PROGRESS','COMPLETED','FAILED','ROLLED_BACK')),
    completed_at          TIMESTAMP,
    error_details         JSONB,
    created_at            TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_semop_status ON academic.semester_operations(status);
```

---

## 5. Business Rules & Decision Logic

### 5.1 Semester Change Safety Check (Preserved)
- BR5: Confirmation text must be exactly "SEMESTER" — prevents accidental triggering
- Only SUPER_ADMIN role can execute (new RBAC restriction)
- Only one semester change can be in progress at a time (status check)

### 5.2 Saga Pattern Implementation

```
┌─────────────────────┐
│ Academic Operations  │
│     Service          │
│                      │      SemesterChanged event
│  1. Create Op        │──────────────────────────────►┌───────────────┐
│     (PENDING)        │                                │ Member Service│
│                      │                                │               │
│  2. Wait for         │◄──── SemesterChangeCompleted ──│ 3. Delete     │
│     confirmation     │  OR  SemesterChangeFailed      │    SEM=6      │
│                      │                                │ 4. Increment  │
│  5. Update Op        │                                │    SEM>0      │
│     (COMPLETED/      │                                │ 5. Confirm    │
│      FAILED)         │                                └───────┬───────┘
└─────────────────────┘                                         │
                                                                │ MemberGraduated events
                                                                ▼
                                                       ┌───────────────┐
                                                       │ Circulation   │
                                                       │ Service       │
                                                       │               │
                                                       │ Return all    │
                                                       │ active borrows│
                                                       │ for graduated │
                                                       │ members       │
                                                       └───────────────┘
```

### 5.3 Compensating Transactions

**If Member Service fails during delete/increment:**
1. Member Service reports SemesterChangeFailed with details (e.g., how many deleted before failure)
2. Academic Operations marks operation as FAILED
3. If partial deletion occurred: Member Service restores deleted members from event log
4. If increment occurred partially: Member Service decrements affected members

**Original monolith risk:** Two sequential SQL statements without transaction — first (DELETE) could succeed while second (UPDATE) fails. The saga pattern with compensation fixes this by making the entire operation atomic across services.

---

## 6. Error Handling Strategy

| Code | Description |
|------|-------------|
| ACAD-001 | Invalid confirmation text |
| ACAD-002 | Another semester change in progress |
| ACAD-003 | Semester change failed — see operation status |
| ACAD-004 | Operation not found |

---

## 7. Integration Patterns

### 7.1 Saga Orchestration
- **Outbound:** Publishes SemesterChanged to `academic-events` SNS topic
- **Inbound:** Subscribes to `academic-svc-member-q` SQS queue for confirmation/failure from Member Service
- **Coordination:** Stateful saga with SemesterOperation table tracking progress

### 7.2 Cross-Service Dependencies
- Member Service: executes the actual member deletion/increment (async via events)
- Circulation Service: handles borrowed book returns for graduating members (via MemberGraduated events from Member Service)
- Identity & Access Service: JWT validation for admin authentication

---

## 8. Legacy Method Mapping

| # | Original Method | Original Service | New Endpoint | HTTP |
|---|----------------|------------------|--------------|------|
| 1 | `AdminService.ChangeSem()` | AdminService.vb | `/api/v1/academic/semester/change` | POST |

**✅ AdminService.ChangeSem mapped with saga orchestration enhancement.**

---

## 9. Test Specifications

| Test | Expected | Priority |
|------|----------|----------|
| ChangeSemester with "SEMESTER" confirmation → saga initiated | Operation created, SemesterChanged published | High |
| ChangeSemester with wrong text → 400 | Bad request, safety check | High |
| SEM=6 members deleted during semester change | MemberGraduated events published, members deleted count | High |
| SEM 1-5 incremented to 2-6 | MemberSemesterIncremented events, correct counts | High |
| SEM=0 not affected | No change for inactive members | Medium |
| Saga failure → FAILED status | Operation marked failed, compensation triggered | High |
| Concurrent semester change → 409 Conflict | Only one at a time | Medium |
| Operation status endpoint returns progress | Correct status, counts, timestamps | Medium |
| History endpoint returns past operations | Ordered list of operations | Low |
| Graduated members' borrows returned | Circulation Service processes MemberGraduated | High |

---

> **Previous:** [Identity & Access Service](./identity-access-service.md) | **Back to:** [03 — Microservice Designs](../03-microservice-designs.md)

*Generated by AI-Assisted Microservice Design*
