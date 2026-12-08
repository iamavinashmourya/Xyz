# MarketPulse — High-Level Architecture

**Project:** B2B Sales & Marketing Intelligence Platform  
**Version:** 1.0  
**Status:** Proposed design (not an assertion that the application has been implemented)

## 1. Overview

MarketPulse helps sales and marketing teams manage prospective business accounts, track website engagement, calculate buying intent, prioritize leads, create targeted campaigns and monitor business performance.

The initial release uses the MERN stack and a layered **modular monolith**. It assumes a single business organization managing multiple prospective customer companies. Multi-tenant SaaS isolation is a future extension.

## 2. High-level design

The architecture below translates the supplied HLD into a GitHub-renderable Mermaid diagram. Modules inside the backend boundary are logical components of one deployable application, not separately deployed microservices.

```mermaid
flowchart TD
    subgraph CLIENT["01 — Client applications"]
        V["Website visitors<br/>Potential customers"] --> WEB["Demo ERP website<br/>JavaScript tracking SDK"]
        U["Internal users<br/>Admin · Sales Manager<br/>Sales Representative · Marketing Manager"] --> UI["React dashboard<br/>Account intelligence and CRM"]
    end

    subgraph BE["02 — Node.js + Express modular monolith"]
        PUB["Public event ingestion API<br/>Validation · Rate limiting"]
        REST["Protected REST API<br/>JWT · RBAC · Input validation"]
        AUTH["Authentication and user management"]
        ACC["Company and account management"]
        LEAD["Contact and lead management"]
        ACT["Website activity tracking"]
        INTENT["Buying intent engine<br/>Weighted score · Cap at 100"]
        CAMP["Marketing campaigns<br/>Audience selection"]
        ANALYTICS["Analytics dashboard<br/>MongoDB aggregations"]
        TASK["Task management<br/>Follow-ups and reminders"]
        NOTIFY["Notification service<br/>Persistent alerts + Socket.IO"]
        SCHED["Background scheduler<br/>Due-date reminders"]
        AI["Optional AI service<br/>Summaries · Sales assistant"]
        DAL["Mongoose data access layer<br/>Schemas · Indexes · Transactions"]

        PUB --> ACT
        REST --> AUTH
        REST --> ACC
        REST --> LEAD
        REST --> ACT
        REST --> CAMP
        REST --> ANALYTICS
        REST --> TASK
        REST --> NOTIFY
        REST -.-> AI
        ACT --> INTENT
        INTENT --> NOTIFY
        LEAD --> NOTIFY
        CAMP --> NOTIFY
        TASK --> NOTIFY
        SCHED --> TASK

        AUTH --> DAL
        ACC --> DAL
        LEAD --> DAL
        ACT --> DAL
        INTENT --> DAL
        CAMP --> DAL
        ANALYTICS --> DAL
        TASK --> DAL
        NOTIFY --> DAL
        AI -.-> DAL
    end

    WEB -->|HTTPS events| PUB
    UI -->|HTTPS authenticated requests| REST
    UI -->|Login and registration| AUTH
    NOTIFY -.->|Authenticated Socket.IO updates| UI
    DAL <-->|Read and write| DB[("MongoDB Atlas<br/>Nine core collections")]
    AI -.-> LLM["External LLM provider<br/>Optional"]
    OPS["03 — Deployment and operations<br/>Vercel frontends · Persistent Node.js host<br/>GitHub Actions · Logs · Backups"]
    OPS -.-> CLIENT
    OPS -.-> BE

    classDef client fill:#143554,stroke:#4385ba,color:#ffffff;
    classDef service fill:#163452,stroke:#4385ba,color:#ffffff;
    classDef engine fill:#16464c,stroke:#38a9b0,color:#ffffff;
    classDef notify fill:#51401f,stroke:#d2a64a,color:#ffffff;
    classDef optional fill:#382c50,stroke:#9e85c9,color:#ffffff,stroke-dasharray: 5 4;
    classDef database fill:#173c36,stroke:#4ab59b,color:#ffffff;
    class V,U,WEB,UI client;
    class PUB,REST,AUTH,ACC,LEAD,ACT,CAMP,ANALYTICS,TASK,DAL service;
    class INTENT engine;
    class NOTIFY,SCHED notify;
    class AI,LLM optional;
    class DB database;
```

Login and permitted registration are routed through public authentication endpoints; the diagram's login arrow denotes that exception, not a bypass of the Express router or validation. All other business APIs require authentication and appropriate permissions.

## 3. Actors and access boundaries

| Actor | Responsibility and scope |
| --- | --- |
| Website visitor | Browse the demonstration ERP site, download brochures and submit enquiries; no access to private CRM data. |
| Admin | Manage users, roles, companies, settings and organization-wide business data. |
| Sales manager | Assign leads and accounts, oversee representatives and review team performance. |
| Sales representative | Access assigned accounts and leads, record interactions and manage follow-up tasks. |
| Marketing manager | Define campaign audiences, manage campaigns and review authorized marketing analytics. |

## 4. Technology stack

| Layer | Technology |
| --- | --- |
| Client applications | React.js dashboard and demo ERP website with JavaScript tracking SDK |
| API and business logic | Node.js, Express.js, REST over HTTPS |
| Authentication and authorization | JWT, bcrypt, role-based and resource-level access control |
| Data access | Mongoose |
| Persistence | MongoDB Atlas |
| Real-time updates | Socket.IO |
| Scheduled operations | Persistent backend scheduler (e.g. Node-cron) |
| Deployment | Vercel frontends and a persistent Node.js backend host |
| CI/CD and operations | GitHub Actions, structured logging, health checks and backups |
| Optional intelligence | Server-side LLM integration |

Specific hosting plans, library versions, service-level objectives and retention policies remain implementation decisions.

## 5. Component responsibilities

| Component | Responsibility |
| --- | --- |
| Demo ERP website | Public homepage, product, pricing, about, contact and brochure download pages; captures visitor engagement. |
| React dashboard | Private interface for account intelligence, CRM, analytics, campaigns, tasks, notifications and administration. |
| Public event ingestion API | Validates permitted events and request sizes, applies rate limits and resolves visitor identity without requiring staff login. |
| Protected REST API | Authenticates requests, checks role and resource permissions, validates inputs and routes to business services. |
| Authentication and user management | Registration, login, logout, password hashing, profile and role management. Privileged roles are assigned by authorized administrators. |
| Company and account management | Company CRUD or archival, assignment, search, filtering, sorting, pagination and account details. |
| Contact and lead management | Company contacts, lead assignments, notes, follow-ups and sales pipeline transitions. |
| Website activity tracking | Records unique events, visitor/session identifiers, timestamps, page and validated metadata; associates activities with identified companies. |
| Buying intent engine | Applies backend-owned activity weights, maintains scores and classifications and detects high-intent transitions. |
| Marketing campaigns | Filters target accounts by industry, location, company size and intent; maintains audience membership and campaign performance. |
| Analytics dashboard | Produces authorized KPIs and chart data using MongoDB aggregations; no hardcoded business metrics. |
| Task management | Assigns tasks to users, associates companies or leads, tracks due dates and completion. |
| Notification service | Persists alerts and emits authorized Socket.IO events after successful database commits. |
| Background scheduler | Checks upcoming or overdue tasks and creates deduplicated reminders. |
| Optional AI service | Produces grounded account summaries, sales recommendations and natural-language search using authorized data only. |
| Mongoose data access layer | Enforces schema validation, indexes, references and transaction boundaries. |

## 6. Backend architecture

```text
HTTP request
  -> Express route
  -> Authentication / authorization (where required)
  -> Input validation
  -> Controller
  -> Domain service
  -> Mongoose model / data access
  -> MongoDB
  -> HTTP response
```

Controllers handle HTTP concerns; domain services own business rules. Modules communicate through explicit service interfaces rather than bypassing one another's business logic. Centralized error handling produces consistent HTTP responses.

## 7. Core workflows

### 7.1 Activity ingestion and intent scoring

```mermaid
sequenceDiagram
    participant W as Demo website / SDK
    participant A as Public ingestion API
    participant S as Activity and intent services
    participant D as MongoDB
    participant N as Notification service
    participant R as React dashboard
    W->>A: POST activity with stable eventId
    A->>A: Validate, rate-limit, resolve identity
    A->>S: Accepted event
    S->>D: Start transaction and insert unique activity
    alt Duplicate event
        D-->>S: Duplicate key
        S-->>A: Already processed, no extra points
    else New event with identified company
        S->>D: Atomically update raw score and capped score
        opt Threshold crossed from below 70 to 70 or above
            S->>D: Persist notification
        end
        S->>D: Commit transaction
        S-->>A: Success
        opt Notification created
            S->>N: Publish committed notification
            N-->>R: Socket.IO alert
        end
    else New anonymous event
        S->>D: Commit activity without scoring an account
        S-->>A: Success
    end
    A-->>W: HTTP response
```

For the educational demo, visitors can be associated with a company via a demonstration form or controlled simulated identity. Anonymous activities remain unattributed until a validated association is available. Backfill must apply each eligible event at most once. Browser-provided company IDs and event scores are not authoritative.

### 7.2 Buying intent business rules

| Activity | Points |
| --- | ---: |
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

`intentScore = min(100, sum(valid attributed activity points))`

| Score | Classification |
| --- | --- |
| 0–39 | Low intent |
| 40–69 | Medium intent |
| 70–100 | High intent |

Example: 5 + 10 + 20 + 15 + 30 = **80 (High intent)**.

- Store the uncapped raw score or retain sufficient activity history to recompute it after corrections.
- Enforce a unique event ID at the database level and use atomic updates and transactions with safe conflict retries.
- Only emit the threshold-crossing notification once per qualifying transition and recipient.
- Baseline scoring is cumulative and rule-based, not machine learning. Recency weighting and score decay are optional enhancements.

### 7.3 Lead management

```mermaid
flowchart LR
    NEW[New] --> CONTACTED[Contacted]
    CONTACTED --> QUALIFIED[Qualified]
    QUALIFIED --> PROPOSAL[Proposal]
    PROPOSAL --> NEGOTIATION[Negotiation]
    NEGOTIATION --> CONVERTED[Converted]
    NEW --> LOST[Lost]
    CONTACTED --> LOST
    QUALIFIED --> LOST
    PROPOSAL --> LOST
    NEGOTIATION --> LOST
```

This illustrates the typical pipeline; exact allowed transitions and reopening policy belong in the low-level design. Lead status is separate from company status.

### 7.4 Campaigns and analytics

Marketing managers define audience filters and preview matching companies. Finalized membership is stored in the campaign-account mapping collection, preserving historical audiences as scores change. Campaign identifiers on tracked interactions or leads support attribution. Dashboard metrics include total companies, contacts, leads, high-intent accounts, active campaigns, converted leads, conversion rate and estimated open revenue pipeline. Lead-based conversion rate is converted campaign leads divided by total attributed campaign leads, with a defined zero-denominator behavior.

### 7.5 Notifications and scheduling

Persist notifications before delivering live alerts. Authenticated Socket.IO connections join server-authorized user rooms. On reconnect, the dashboard retrieves missed or unread notifications through REST. Scheduled reminder checks query incomplete tasks by due date; stable notification keys prevent duplicates. A restart must allow missed reminders to be recovered. Multiple scheduler instances will require coordinated job claims or a dedicated scheduler.

## 8. Logical database design

MongoDB Atlas stores the following nine core collections. References use ObjectIds; the application enforces relationship integrity.

| Collection | Principal fields (illustrative) |
| --- | --- |
| `users` | name, email, passwordHash, role, managerId |
| `companies` | name, website, industry, location, employeeCount, annualRevenue, companySize, status, assignedTo, intentScore, rawIntentPoints |
| `contacts` | companyId, firstName, lastName, email, phone, designation |
| `leads` | companyId, contactId, assignedTo, status, estimatedValue, campaignId (optional), notes |
| `activities` | eventId, visitorId, sessionId, companyId (nullable), eventType, page, timestamp, metadata |
| `campaigns` | name, description, audienceFilters, status, startDate, endDate, createdBy |
| `campaignAccounts` | campaignId, companyId |
| `tasks` | assignedTo, companyId, leadId, dueDate, status |
| `notifications` | userId, type, message, isRead, deduplicationKey, createdAt |

Use creation/update timestamps as appropriate. The detailed schema, visitor mapping strategy and retention policy are to be specified in LLD.

```mermaid
erDiagram
    USERS ||--o{ COMPANIES : assigned
    USERS ||--o{ LEADS : owns
    USERS ||--o{ CAMPAIGNS : creates
    USERS ||--o{ TASKS : assigned
    USERS ||--o{ NOTIFICATIONS : receives
    COMPANIES ||--o{ CONTACTS : contains
    COMPANIES ||--o{ LEADS : has
    COMPANIES o|--o{ ACTIVITIES : attributed
    CONTACTS o|--o{ LEADS : associated
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : contains
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : targets
    CAMPAIGNS o|--o{ LEADS : attributed
    LEADS o|--o{ TASKS : followup
    COMPANIES o|--o{ TASKS : related
```

Recommended initial indexes:

| Collection | Index |
| --- | --- |
| users | email (unique) |
| companies | assignedTo; intentScore; industry + intentScore |
| contacts | companyId |
| leads | assignedTo + status; companyId |
| activities | eventId (unique); companyId + timestamp; visitorId + timestamp |
| campaignAccounts | campaignId + companyId (unique) |
| tasks | assignedTo + status + dueDate; status + dueDate |
| notifications | userId + isRead + createdAt; deduplicationKey (unique) |

Use query plans and actual usage to refine indexes. Critical multi-document writes require a transaction-capable MongoDB deployment.

## 9. API boundaries

Representative endpoints; full HTTP contracts and authorization matrices belong in API documentation.

| Method and path | Access / purpose |
| --- | --- |
| POST /api/auth/register | Public or invite-controlled registration; no self-assigned privileged roles |
| POST /api/auth/login | Public, rate-limited authentication |
| GET /api/users | Authorized user management |
| GET, POST /api/companies | Authorized account listing and creation |
| GET, PUT, DELETE /api/companies/:id | Scoped details, updates and archive/deletion |
| GET, POST /api/contacts | Scoped contact management |
| GET, POST /api/leads | Scoped lead management |
| PUT /api/leads/:id | Authorized lead update |
| POST /api/activities | Public restricted event ingestion |
| GET /api/activities | Protected activity history |
| GET, POST /api/campaigns | Authorized campaign management |
| GET, POST /api/tasks | Authorized task management |
| GET /api/notifications | Current user's notification history |
| GET /api/analytics/dashboard | Role-scoped analytics |

Use suitable 2xx, 4xx and 5xx response codes. Validate ObjectIds, pagination, sort/filter fields and request bodies. Add profile, logout, notification-read, campaign preview and other CRUD endpoints during detailed API design.

## 10. Security and reliability

- Hash passwords with bcrypt; validate JWT signature, expiry and claims; support session revocation or revalidation for permission changes.
- Enforce backend RBAC and resource-level access on every protected operation, including analytics and sockets.
- Use HTTPS, controlled CORS, rate limits, bounded payloads and allowlisted input fields/operators to reduce abuse and NoSQL injection.
- Keep secrets out of source control and frontend bundles. Use environment configuration, least-privilege database credentials and sanitized logs.
- Apply appropriate visitor consent, data minimization and retention controls. A public tracking identifier is not a secret and does not prove event authenticity.
- Make activity processing idempotent and transactional. Retry transient errors safely; never report failed database writes as successful.
- Archive company records by default when history needs to be retained; explicitly handle dependencies during permitted permanent deletion.
- Persist notifications and make scheduler reminders retry-safe. Use health checks, backups and tested recovery procedures.
- Optional AI failures must not prevent CRM, scoring or reporting from working.

## 11. Performance and scalability

Start with one modular backend deployment, indexed database queries, server-side pagination, frontend query caching and targeted invalidation. Use MongoDB aggregation pipelines and bounded projections for dashboards.

Scale incrementally after measuring traffic and bottlenecks:

1. Optimize database queries and aggregation pipelines; load-test representative activity ingestion and dashboard workloads.
2. Increase backend resources or add instances behind a load balancer when needed.
3. Introduce shared Socket.IO coordination, distributed rate limiting and scheduler coordination for multiple instances.
4. Add a durable queue and independent workers if activity ingestion requires buffering or asynchronous processing.
5. Evaluate archival, pre-aggregated analytics, sharding and selective service extraction only when justified.

Redis, Kafka, Kubernetes and microservices are not required for the initial HLD. No throughput or availability target has been verified.

## 12. Deployment and operations

```mermaid
flowchart TD
    GH[GitHub repository] --> CI[GitHub Actions<br/>Lint · Test · Build]
    CI --> FE[Vercel<br/>React dashboard and demo website]
    CI --> API[Persistent Node.js host<br/>Express · Socket.IO · Scheduler]
    FE -->|HTTPS / Socket.IO| API
    API <-->|Secure DB connection| DB[(MongoDB Atlas)]
    API --> LOGS[Logs · Metrics · Health checks]
    DB --> BACKUP[Backups · Restore testing]
```

Separate development, staging and production configuration. Run automated tests before deployment, perform smoke tests after release and retain a rollback path. Use backward-compatible database changes. The backend is hosted persistently to simplify real-time connections and scheduling.

## 13. Optional AI extension

The core intent engine remains deterministic. An optional AI service may provide account summaries, sales recommendations, natural-language search, campaign content or advanced scoring. Retrieve only authorized business context; validate generated filters and outputs, and never execute arbitrary LLM-generated database queries. Keep provider credentials server-side and provide a non-AI fallback.

## 14. Verification and acceptance

| Scenario | Expected outcome |
| --- | --- |
| Duplicate or retried event | One activity and one scoring effect |
| Concurrent pricing events, starting score 50 | Two distinct +20 events result in 90 |
| Database failure before commit | No partial activity/score update |
| Score changes from 60 to 80 | Persistent high-intent alert |
| Recipient offline | Unread notification available on reconnect |
| Unauthorized company or lead access | Backend denies access |
| Finalized campaign audience | Membership retained despite later score changes |
| Analytics requests | Actual, authorized database-derived metrics |
| Repeated scheduler execution | No duplicate logical reminder |
| AI provider unavailable | Core application remains operational |

These are planned acceptance tests, not results of tests executed against an implementation.

## 15. Design decisions and open items

The modular monolith reduces distributed-system complexity while preserving clear module boundaries. Public event ingestion is separated from protected CRM operations. MongoDB is the shared source of truth, and scores and notifications are maintained consistently. Real-time delivery supplements rather than replaces durable notification records.

Before implementation, finalize detailed schemas and API contracts, role permissions, visitor identification/backfill, event deduplication rules, lead transitions, campaign attribution and KPI definitions, reminder timing, retention, deployment sizing and measurable non-functional targets. Confirm these decisions in the SRS/LLD and review them with the project team.

---
Source: MarketPulse project requirements and the supplied high-level architecture diagram. This document records the intended architecture, with future enhancements explicitly identified.
