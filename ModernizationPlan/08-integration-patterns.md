# 08 — Integration Patterns

> Carrel Library Management System — Inter-Service Communication Architecture

---

## 1. Event Bus Architecture

### 1.1 Technology: AWS SNS + SQS

| Component | Purpose |
|-----------|---------|
| **SNS Topics** | Event publishing (fan-out to multiple subscribers) |
| **SQS Queues** | Per-service event consumption (durable, ordered) |
| **Dead Letter Queues** | Failed message capture for investigation |

### 1.2 Topic & Queue Structure

| SNS Topic | Publisher | SQS Subscribers |
|-----------|----------|-----------------|
| `catalog-events` | Catalog Service | `circ-svc-catalog-q` (Circulation) |
| `circulation-events` | Circulation Service | `catalog-svc-circ-q` (Catalog) |
| `member-events` | Member Service | `circ-svc-member-q` (Circulation) |
| `identity-events` | Identity & Access Service | `audit-q` (optional monitoring) |
| `academic-events` | Academic Operations Service | `member-svc-academic-q` (Member) |

### 1.3 Message Schema

```json
{
  "messageId": "uuid",
  "eventType": "BookBorrowed",
  "source": "circulation-service",
  "timestamp": "2024-01-15T10:30:00Z",
  "correlationId": "uuid-request",
  "version": "1.0",
  "data": {
    "bookUid": "BOOK-0000001",
    "memberUid": "MEM-0001",
    "borrowedOn": "2024-01-15"
  }
}
```

### 1.4 Event Catalog

| Event | Source | Subscribers | Delivery Guarantee |
|-------|--------|-------------|-------------------|
| BookAdded | Catalog | — (no subscriber currently) | At-least-once |
| BookEdited | Catalog | — | At-least-once |
| BookDeleted | Catalog | Circulation | At-least-once |
| BookBorrowed | Circulation | Catalog | At-least-once |
| BookReturned | Circulation | Catalog | At-least-once |
| MemberAdded | Member | — | At-least-once |
| MemberEdited | Member | — | At-least-once |
| MemberDeleted | Member | Circulation | At-least-once |
| MemberGraduated | Member | Circulation | At-least-once |
| SemesterChanged | Academic | Member | At-least-once |
| AdminAuthenticated | Identity | — (audit only) | At-least-once |

### 1.5 Dead Letter Queue Configuration

| DLQ | Source Queue | Max Receives | Retention |
|-----|-------------|-------------|-----------|
| `circ-svc-catalog-dlq` | `circ-svc-catalog-q` | 3 | 14 days |
| `circ-svc-member-dlq` | `circ-svc-member-q` | 3 | 14 days |
| `catalog-svc-circ-dlq` | `catalog-svc-circ-q` | 3 | 14 days |
| `member-svc-academic-dlq` | `member-svc-academic-q` | 3 | 14 days |

### 1.6 Message Versioning
- Version field in message envelope
- Consumers handle unknown versions gracefully (log and skip)
- Schema registry recommended for production (AWS Glue Schema Registry)

---

## 2. API Gateway Configuration

### 2.1 Routing Rules

| Route Pattern | Target Service | Auth Required | Rate Limit |
|--------------|---------------|---------------|-----------|
| `/api/v1/auth/*` | Identity & Access Service | No (login) / Yes (others) | 10/min (login) |
| `/api/v1/admin/*` | Identity & Access Service | Yes (ADMIN+) | 30/min |
| `/api/v1/catalog/*` | Catalog Service | Yes (ADMIN+) | 60/min |
| `/api/v1/circulation/*` | Circulation Service | Yes (ADMIN+) | 60/min |
| `/api/v1/members/*` | Member Service | Yes (ADMIN+) | 60/min |
| `/api/v1/academic/*` | Academic Operations Service | Yes (SUPER_ADMIN) | 5/min |

### 2.2 Authentication Enforcement
- API Gateway validates JWT signature using Identity Service's public key (JWKS)
- Expired tokens rejected at gateway level (no downstream processing)
- Role-based access enforced per route pattern

### 2.3 BFF (Backend for Frontend) — Statistics Aggregation

The Dashboard requires statistics from 3 services. Instead of 3 API calls from the front-end:

```
GET /api/v1/dashboard/stats (BFF endpoint)
  → Parallel calls:
    GET /api/v1/catalog/books/stats
    GET /api/v1/circulation/stats
    GET /api/v1/members/stats
  → Aggregated response:
    { totalBooks: 150, booksIssued: 23, totalMembers: 150 }
```

Implemented as a lightweight Lambda function or API Gateway response aggregation.

### 2.4 Health Check Endpoints

| Service | Health Endpoint | Checks |
|---------|----------------|--------|
| Each service | GET /health | Application running, database connected |
| Each service | GET /health/ready | Full readiness (DB + dependencies) |

---

## 3. Service-to-Service Communication Patterns

### 3.1 Synchronous REST (Request-Response)

| Caller | Callee | Endpoint | Purpose | Caching |
|--------|--------|----------|---------|---------|
| Circulation | Catalog | GET /api/v1/catalog/books/{uid} | Book details for borrow | 5-min TTL |
| Circulation | Member | GET /api/v1/members/{uid} | Member validation, MAXBOOKS | 5-min TTL |
| Front-End BFF | All services | Various stats endpoints | Dashboard statistics | 30s TTL |

### 3.2 Asynchronous Events (Fire-and-Forget with Guaranteed Delivery)

All domain events listed in Section 1.4 use this pattern. Publishers don't wait for subscriber acknowledgment.

### 3.3 Saga (Orchestrated Async)

**Semester Change Saga** — the only saga in the system:
- Orchestrator: Academic Operations Service
- Participants: Member Service, Circulation Service
- Pattern: Orchestration (Academic Operations drives the flow)
- Communication: Events via SNS/SQS
- Compensation: Member Service transaction rollback on failure

---

## 4. Service Discovery & Configuration

### 4.1 Service Discovery
- **AWS Cloud Map** for service registration
- **DNS-based discovery** — each service has a DNS name (e.g., `catalog-service.carrel.local`)
- Internal communication via private VPC DNS, not public internet

### 4.2 Configuration Management
- **AWS Systems Manager Parameter Store** for non-secret config
- **AWS Secrets Manager** for database credentials, API keys
- Environment-specific configuration (dev/staging/prod) via parameter hierarchies

---

## 5. Circuit Breaker & Retry Configuration

### 5.1 Circuit Breaker (per service-to-service call)

| Parameter | Value |
|-----------|-------|
| Failure threshold | 5 consecutive failures |
| Open duration | 30 seconds |
| Half-open: allowed requests | 1 |
| Success threshold to close | 3 consecutive successes |

### 5.2 Retry Policy

| Parameter | Value |
|-----------|-------|
| Max retries | 3 |
| Backoff strategy | Exponential (1s, 2s, 4s) |
| Jitter | ±500ms |
| Timeout per request | 5 seconds |
| Idempotency | Required for all write operations |

### 5.3 Implementation
- **Polly** library (.NET) for circuit breaker + retry
- Configured via `IHttpClientFactory` named clients

---

## 6. JWT Published Language

### 6.1 Token Format (Shared Across All Services)

```json
{
  "sub": "ADM-001",           // Admin UID
  "name": "TestAdmin",        // Display name
  "role": "ADMIN",            // ADMIN | SUPER_ADMIN | READONLY
  "iat": 1705312200,          // Issued at
  "exp": 1705315800,          // Expires (1 hour)
  "iss": "carrel-identity"    // Issuer
}
```

### 6.2 Token Verification
- Algorithm: RS256 (asymmetric)
- Public key: Available via JWKS endpoint on Identity Service
- Each service caches the public key locally (refresh every 24 hours)
- No synchronous call to Identity Service needed for token validation

### 6.3 Inter-Service Authentication
- Service-to-service calls use mTLS (mutual TLS) via AWS Certificate Manager
- API Gateway handles external JWT validation
- Internal calls authenticated via mTLS certificates + service identity

---

## 7. Cross-Context Communication Summary

| From Context | To Context | Pattern | Channel | Purpose |
|-------------|-----------|---------|---------|---------|
| Catalog → Circulation | Async Event | SNS/SQS | BookDeleted: cleanup borrows |
| Circulation → Catalog | Async Event | SNS/SQS | BookBorrowed/Returned: update availability cache |
| Member → Circulation | Async Event | SNS/SQS | MemberDeleted/Graduated: return active borrows |
| Academic → Member | Async Event | SNS/SQS | SemesterChanged: delete/increment members |
| Circulation → Catalog | Sync REST | HTTP | Get book details for borrow |
| Circulation → Member | Sync REST | HTTP | Validate member, check MAXBOOKS |
| Identity → All | Published Language | JWT | Authentication tokens |
| All → Identity | Local Validation | JWKS | Token signature verification |

---

> **Previous:** [07 — Database Strategy](./07-database-strategy.md) | **Next:** [09 — API Design](./09-api-design.md)

*Generated by AI-Assisted Integration Architecture*
