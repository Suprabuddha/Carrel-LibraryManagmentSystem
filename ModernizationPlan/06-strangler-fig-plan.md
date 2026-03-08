# 06 — Strangler Fig Migration Plan

> Carrel Library Management System — Phased Microservice Extraction

---

## Phase 0: Foundation (Weeks 1-4)

### Objective
Establish the infrastructure that all microservices will depend on.

### Components
| Component | Technology | Purpose |
|-----------|-----------|---------|
| API Gateway | AWS API Gateway / Kong | Facade routing, JWT enforcement, rate limiting |
| Event Bus | AWS SNS + SQS | Asynchronous inter-service communication |
| Container Orchestration | AWS ECS Fargate | Microservice deployment |
| Observability | CloudWatch + X-Ray + Serilog | Logging, metrics, distributed tracing |
| CI/CD | AWS CodePipeline / GitHub Actions | Build, test, deploy pipelines |
| Secret Management | AWS Secrets Manager + KMS | Connection strings, encryption keys |
| Container Registry | AWS ECR | Docker image storage |

### Facade Routing Strategy
API Gateway deployed in front of the monolith. Initially, all traffic passes through to the monolith unchanged. As services are extracted, routes are incrementally redirected.

### Data Sync Infrastructure
- AWS DMS (Database Migration Service) configured for change data capture
- Event bridge for monolith-to-service data propagation during transition

### Validation Criteria
- [ ] API Gateway accepting traffic and routing to monolith
- [ ] SNS topics and SQS queues provisioned
- [ ] ECS cluster running with health checks
- [ ] CI/CD pipeline deploying to staging environment
- [ ] Observability dashboards active

### Rollback Plan
Remove API Gateway; direct traffic back to monolith.

---

## Phase 1: Identity & Access Service Extraction (Weeks 5-8)

### Rationale
Authentication is foundational — all other services depend on JWT tokens from this service.

### Extraction Steps
1. **Identify seam:** AdminService.MatchPin, CheckUser, GetAdmin, AddAdmin, EditAdmin, GetLastUid
2. **Deploy new service:** Identity & Access Service with PostgreSQL database
3. **Migrate Admin table data:** Copy Admin rows, hash all plain-text PINs with bcrypt, hash security answers
4. **Data sync:** Dual-write period — monolith writes to both old and new Admin tables
5. **Route traffic:** API Gateway redirects /api/v1/auth/* and /api/v1/admin/* to new service
6. **Validate:** All test specs for AdminService pass against new endpoints
7. **Decommission:** Remove AdminService auth methods from monolith (keep ChangeSem for Phase 5)

### Facade Routing
| Route Pattern | Target |
|--------------|--------|
| /api/v1/auth/* | Identity & Access Service (NEW) |
| /api/v1/admin/* | Identity & Access Service (NEW) |
| Everything else | Monolith (unchanged) |

### Data Synchronization
- One-time migration: Admin table → identity.admins (with PIN hashing)
- During transition: Dual-write adapter in monolith for new admin operations
- After cutover: Remove dual-write, new service is authoritative

### Validation Criteria (from validation-criteria.md)
- [ ] Login flow authenticates valid admin and rejects invalid
- [ ] QR code scanning correctly identifies ADM entities
- [ ] PIN stored as hash not plain text (verify admin table)
- [ ] Error messages are generic (no stack traces shown)
- [ ] Audit log captures operations

### Rollback Plan
Revert API Gateway routes to monolith. Admin table in monolith remains unchanged as source of truth during dual-write period.

---

## Phase 2: Catalog Service Extraction (Weeks 9-12)

### Extraction Steps
1. **Identify seam:** BookService (8 catalog methods), AuthorService (2 methods)
2. **Deploy new service:** Catalog Service with PostgreSQL
3. **Migrate data:** Book table (catalog fields) + Author table → catalog schema
4. **Eliminate JSON intermediary:** New AddBook inserts directly via EF Core
5. **Route traffic:** /api/v1/catalog/* → Catalog Service
6. **Validate:** All BookService catalog tests pass

### Facade Routing
| Route Pattern | Target |
|--------------|--------|
| /api/v1/catalog/* | Catalog Service (NEW) |
| /api/v1/auth/*, /api/v1/admin/* | Identity & Access Service |
| Everything else | Monolith |

### Data Synchronization
- Initial: Full Book + Author table copy to PostgreSQL
- During transition: Catalog Service writes trigger events; monolith reads from old DB for non-migrated UI
- Circulation fields (AVAILABLE, BORROWEDBY, BORROWEDON) remain in both until Phase 4

### Validation Criteria
- [ ] All 30 SQL queries for book catalog produce identical results
- [ ] Book add creates correct number of copies
- [ ] Book edit updates all copies by ISBN
- [ ] QR code generation produces scannable images

### Rollback Plan
Revert /api/v1/catalog/* routes to monolith. PostgreSQL catalog data can be discarded.

---

## Phase 3: Member Service Extraction (Weeks 13-16)

### Extraction Steps
1. **Identify seam:** MemberService (7 methods), DepartmentService (2 methods)
2. **Deploy:** Member Service with PostgreSQL
3. **Migrate data:** Member + Dept tables with FK constraint addition
4. **Route traffic:** /api/v1/members/* → Member Service

### Data Synchronization
- Member and Dept tables copied to member schema with FK constraints added
- During transition: Dual-write for member CRUD operations

### Validation Criteria
- [ ] Member CRUD operations produce identical results
- [ ] Semester values correctly constrained 1-6
- [ ] Department inline addition works
- [ ] Form validations work (not empty, numeric phone)

### Rollback Plan
Revert routes; monolith Member table unchanged.

---

## Phase 4: Circulation Service Extraction (Weeks 17-20)

### Prerequisite
Catalog Service and Member Service must be operational (sync REST dependencies).

### Extraction Steps
1. **Identify seam:** BookService (4 circulation methods: Borrowed, Returned, GetBooksBorrowed, TotalBooksIssued)
2. **Deploy:** Circulation Service with new circulation_records table
3. **Migrate data:** Create ACTIVE circulation records from current Book.BORROWEDBY data
4. **MAXBOOKS enforcement:** Implement the previously unenforced business rule
5. **Route traffic:** /api/v1/circulation/* → Circulation Service

### Data Synchronization
- One-time: Create circulation records from current Book borrow state
- Ongoing: Circulation events update Catalog Service's availability cache

### Validation Criteria
- [ ] Book borrow/return correctly updates AVAILABLE flag
- [ ] CheckBookInList (borrow/return toggle) works correctly
- [ ] MAXBOOKS now enforced (NEW validation)
- [ ] Statistics accurate: total books issued count matches

### Rollback Plan
Revert routes; remove circulation_records table; monolith Book.BORROWEDBY remains authoritative.

---

## Phase 5: Academic Operations Service Extraction (Weeks 21-22)

### Extraction Steps
1. **Identify seam:** AdminService.ChangeSem (1 method)
2. **Deploy:** Academic Operations Service with saga orchestration
3. **Implement saga:** Replace two sequential SQL statements with orchestrated saga
4. **Route traffic:** /api/v1/academic/* → Academic Operations Service

### Validation Criteria
- [ ] Semester change deletes SEM=6 and increments others
- [ ] Semester change safety check ("SEMESTER" text) preserved
- [ ] Member counts before/after are correct
- [ ] Graduated members' borrowed books returned

### Rollback Plan
Revert route; monolith ChangeSem still functional.

---

## Phase 6: Front-End Modernization (Weeks 23-28)

### Strategy
Deploy React SPA alongside monolith using feature flags.

1. **Deploy SPA:** React application served from CDN/S3
2. **Feature flags:** Toggle between WPF monolith and web SPA per user/admin
3. **Incremental migration:** Login → Dashboard → BookForm → MemberForm → etc.
4. **Camera modernization:** Replace AForge with browser MediaDevices API

### Validation Criteria
- [ ] All UI components render correctly
- [ ] Material Design theming matches original
- [ ] QR scanning works via browser camera
- [ ] All form validations preserved
- [ ] Statistics cards update on dialog close
- [ ] Performance: operations within 5 seconds

---

## Phase 7: Decommission (Weeks 29-32)

### Steps
1. **Remove facade routing:** API Gateway points directly to microservices (no monolith routes)
2. **Remove data synchronization:** Disable DMS, remove dual-write adapters
3. **Final data verification:** Reconcile all tables across services
4. **Archive monolith:** Tag final VCS state, archive codebase
5. **Cleanup:** Remove SQL Server LocalDB, JSON trigger, sequences

### Validation Criteria
- [ ] No traffic reaching monolith
- [ ] All data reconciled across microservice databases
- [ ] Monolith archived in version control
- [ ] All 30 original service methods covered by new API endpoints

---

> **Previous:** [05 — Business Rules](./05-business-rules.md) | **Next:** [07 — Database Strategy](./07-database-strategy.md)

*Generated by AI-Assisted Migration Planning*
