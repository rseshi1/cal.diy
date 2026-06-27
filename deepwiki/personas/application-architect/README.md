# Application Architect Persona Wiki

Design decisions, integration patterns, scalability strategies, and API design for Cal.diy architects.

## Table of Contents

1. [Architecture Decision Records](#1-architecture-decision-records)
2. [System Design Principles](#2-system-design-principles)
3. [Integration Architecture](#3-integration-architecture)
4. [API Design & Contracts](#4-api-design--contracts)
5. [Data Architecture](#5-data-architecture)
6. [Scalability Patterns](#6-scalability-patterns)
7. [Security Architecture](#7-security-architecture)
8. [Extensibility & Plugin System](#8-extensibility--plugin-system)
9. [Event-Driven Architecture](#9-event-driven-architecture)
10. [Performance Architecture](#10-performance-architecture)
11. [Technology Decisions](#11-technology-decisions)
12. [Migration & Evolution Strategy](#12-migration--evolution-strategy)

---

## 1. Architecture Decision Records

### ADR-001: Monorepo with Turborepo

**Decision**: Use a monorepo architecture managed by Turborepo with Yarn Workspaces.

**Context**: Cal.diy has multiple applications (web, API, docs) sharing significant code (Prisma schema, tRPC definitions, UI components, business logic).

**Rationale**:
- Shared code changes are atomic across consumers
- Type safety guaranteed across package boundaries
- Turborepo provides intelligent caching and parallel builds
- Single CI/CD pipeline manages all packages

**Consequences**:
- Longer initial clone/install time
- Build system complexity (turbo.json pipeline configuration)
- Must manage inter-package dependency graph carefully

### ADR-002: tRPC for Type-Safe APIs

**Decision**: Use tRPC as the primary API layer for the web application.

**Context**: Need type-safe communication between React frontend and Node.js backend.

**Rationale**:
- End-to-end type safety from Zod schema to React hooks
- No code generation or schema synchronization needed
- Automatic input validation via Zod
- Seamless integration with React Query for caching

**Trade-offs**:
- Couples frontend and backend at the TypeScript level
- REST API v2 (NestJS) still needed for external consumers
- tRPC procedures sometimes duplicated as REST endpoints

### ADR-003: Plugin Architecture for Integrations

**Decision**: Build integrations as self-contained packages in `packages/app-store/`.

**Context**: Support 60+ third-party service integrations (calendars, video, payments, CRM).

**Rationale**:
- Each integration is isolated with its own dependencies
- Standard interface contracts (CalendarService, VideoApiAdapter)
- Dynamic registration via generated registry files
- Community can contribute integrations independently

**Consequences**:
- Generated files (`*.generated.ts`) must be rebuilt after changes
- Code generation adds build step complexity
- Interface contracts must be stable (breaking changes affect all providers)

### ADR-004: Prisma ORM with PostgreSQL

**Decision**: Use Prisma as the ORM with PostgreSQL as the database.

**Context**: Need a relational database with strong typing and migration support.

**Rationale**:
- Schema-first approach generates TypeScript types automatically
- Declarative migrations with rollback support
- Prisma Studio for visual database management
- Additional generators: Zod schemas, Kysely types for raw queries

**Trade-offs**:
- Prisma's query engine adds overhead vs raw SQL
- Complex queries sometimes require Kysely or raw SQL
- Schema changes require migration + regeneration step

### ADR-005: Dual API Strategy (tRPC + REST)

**Decision**: Maintain both tRPC (internal) and REST API v2 (external).

```mermaid
graph LR
    subgraph "Internal Clients"
        WebApp["fa:fa-globe Web App"]
    end

    subgraph "External Clients"
        ThirdParty["fa:fa-terminal Third-Party Apps"]
        Platform["fa:fa-plug Platform Integrations"]
    end

    subgraph "API Layer"
        TRPC["fa:fa-plug tRPC<br/>(Type-safe, Internal)"]
        REST["fa:fa-server REST API v2<br/>(NestJS, External)"]
    end

    subgraph "Shared"
        Features["fa:fa-puzzle-piece Feature Modules"]
    end

    WebApp --> TRPC
    ThirdParty --> REST
    Platform --> REST
    TRPC --> Features
    REST --> Features

    style TRPC fill:#398ccb,stroke:#2980b9,color:#fff
    style REST fill:#e0234e,stroke:#c41e3a,color:#fff
    style Features fill:#6366f1,stroke:#4f46e5,color:#fff
```

**Rationale**: tRPC gives the web app type safety; REST gives external consumers a standard API with OpenAPI docs.

---

## 2. System Design Principles

### Layered Architecture

```
Presentation Layer    apps/web (React, Next.js App Router)
                      packages/ui (Shared components)
        |
        v
API Layer             packages/trpc (tRPC routers + procedures)
                      apps/api/v2 (NestJS REST controllers)
        |
        v
Domain Layer          packages/features/* (Business logic services)
                      packages/app-store/* (Integration adapters)
        |
        v
Data Access Layer     packages/prisma (Prisma ORM, schema, migrations)
                      packages/kysely (Type-safe raw SQL when needed)
        |
        v
Infrastructure        PostgreSQL, Redis, External APIs
```

### Key Principles

| Principle | Implementation |
|-----------|---------------|
| Separation of Concerns | Business logic in `packages/features/`, not in routes or repositories |
| Single Source of Truth | Prisma schema defines all data types (generates TS, Zod, Kysely) |
| Dependency Inversion | Integration services implement abstract interfaces |
| Don't Repeat Yourself | Shared code in `packages/lib/`, shared UI in `packages/ui/` |
| Fail Fast | Zod validation on all inputs; early returns in handlers |
| Secure by Default | `select` (not `include`) in Prisma; encrypted credential storage |

---

## 3. Integration Architecture

### Integration Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Discovered: App in registry
    Discovered --> Installing: User clicks Install
    Installing --> Authenticating: OAuth / API key flow
    Authenticating --> Connected: Credentials stored
    Connected --> Active: Used in bookings
    Active --> Refreshing: Token expired
    Refreshing --> Active: Token refreshed
    Active --> Disconnected: User removes
    Disconnected --> [*]
    Refreshing --> Error: Refresh failed
    Error --> Authenticating: User re-authenticates
```

### Interface Contracts

```typescript
// Calendar Provider Contract
interface CalendarService {
  createEvent(event: CalendarEvent): Promise<NewCalendarEventType>;
  updateEvent(uid: string, event: CalendarEvent): Promise<NewCalendarEventType>;
  deleteEvent(uid: string, event: CalendarEvent): Promise<void>;
  getAvailability(
    dateFrom: string,
    dateTo: string,
    selectedCalendars: SelectedCalendar[]
  ): Promise<EventBusyDate[]>;
}

// Video Provider Contract
interface VideoApiAdapter {
  createMeeting(event: CalendarEvent): Promise<VideoCallData>;
  updateMeeting(bookingRef: PartialReference, event: CalendarEvent): Promise<VideoCallData>;
  deleteMeeting(uid: string): Promise<void>;
  getAvailableRooms?(dateFrom?: string, dateTo?: string): Promise<Room[]>;
}

// Payment Provider Contract
interface PaymentService {
  createPayment(payment: PaymentData): Promise<PaymentResult>;
  chargeCard(payment: PaymentData): Promise<PaymentResult>;
  refund(paymentId: string): Promise<void>;
  getPaymentStatus(paymentId: string): Promise<PaymentStatus>;
}

// CRM Provider Contract
interface CRMService {
  createContact(contact: ContactData): Promise<CRMContact>;
  createEvent(event: CRMEvent): Promise<CRMEventResult>;
  getContacts(query: ContactQuery): Promise<CRMContact[]>;
}
```

### Credential Management

```mermaid
graph TB
    subgraph "Credential Lifecycle"
        Store["fa:fa-lock Store Credential<br/>AES-256 encrypted"]
        Decrypt["fa:fa-unlock Decrypt at Use<br/>In-memory only"]
        Refresh["fa:fa-sync Auto-Refresh<br/>OAuth token rotation"]
        Revoke["fa:fa-trash Revoke<br/>Delete on disconnect"]
    end

    subgraph "Security Boundary"
        EncKey["fa:fa-key CALENDSO_ENCRYPTION_KEY<br/>(32 bytes, AES-256)"]
    end

    Store --> EncKey
    Decrypt --> EncKey

    Store --> Decrypt
    Decrypt --> Refresh
    Refresh --> Store
    Decrypt --> Revoke

    style EncKey fill:#ef4444,stroke:#dc2626,color:#fff
    style Store fill:#10b981,stroke:#059669,color:#fff
```

---

## 4. API Design & Contracts

### tRPC API Design Patterns

```
Router hierarchy:  appRouter.{namespace}.{operation}

Examples:
  viewer.bookings.list          -- List user's bookings
  viewer.bookings.get           -- Get single booking
  viewer.eventTypes.create      -- Create event type
  publicViewer.slots.getSchedule -- Public slot availability
  publicViewer.booking.create    -- Guest creates booking
```

### REST API v2 Design

| Convention | Example |
|-----------|---------|
| Resource naming | `GET /v2/bookings`, `POST /v2/event-types` |
| Pagination | `?take=10&skip=0` |
| Filtering | `?status=ACCEPTED&afterStart=2024-01-01` |
| Versioning | URL prefix `/v2/` |
| Auth header | `Authorization: Bearer <token>` or `cal-api-version: 2024-08-13` |
| Error format | `{ status: "error", error: { message, code } }` |

### OpenAPI Specification

- Auto-generated from NestJS decorators (`@ApiQuery`, `@ApiOperation`, etc.)
- Located at `docs/api-reference/v2/openapi.json`
- Swagger UI available at `/api/v2/docs` when running API v2

### Webhook Event Contract

```typescript
// Webhook payload structure
interface WebhookPayload {
  triggerEvent: string;           // e.g., "BOOKING_CREATED"
  createdAt: string;              // ISO 8601 timestamp
  payload: {
    type: string;                 // Event type slug
    title: string;                // Booking title
    startTime: string;            // ISO 8601
    endTime: string;              // ISO 8601
    organizer: {
      email: string;
      name: string;
      timeZone: string;
    };
    attendees: Array<{
      email: string;
      name: string;
      timeZone: string;
    }>;
    location?: string;
    metadata?: Record<string, unknown>;
  };
}
```

---

## 5. Data Architecture

### Schema Design Principles

| Principle | Application |
|-----------|------------|
| Normalization | Separate tables for Users, EventTypes, Bookings, etc. |
| Selective Denormalization | `BookingDenormalized` view for read-heavy queries |
| Encrypted at Rest | `Credential.key` encrypted with AES-256 |
| Soft References | `BookingReference` links bookings to external calendar/video IDs |
| Audit Trail | `BookingAudit` tracks booking state changes |

### Data Model Relationships

```mermaid
graph LR
    User -->|"1:N"| EventType
    User -->|"1:N"| Booking
    User -->|"1:N"| Schedule
    User -->|"1:N"| Credential

    EventType -->|"1:N"| Booking
    EventType -->|"1:N"| Host

    Booking -->|"1:N"| Attendee
    Booking -->|"1:N"| BookingReference
    Booking -->|"1:N"| Payment

    Schedule -->|"1:N"| Availability

    Team -->|"1:N"| Membership
    Team -->|"1:N"| EventType
    Membership -->|"N:1"| User

    App -->|"1:N"| Credential

    style User fill:#3b82f6,stroke:#2563eb,color:#fff
    style EventType fill:#10b981,stroke:#059669,color:#fff
    style Booking fill:#f59e0b,stroke:#d97706,color:#fff
    style Team fill:#8b5cf6,stroke:#7c3aed,color:#fff
```

### Organizations & Teams Model

```
Team table (dual purpose):
  |-- isOrganization = true  --> Organization (top-level)
  |-- isOrganization = false --> Team (belongs to org via parentId)

Organization
  |-- parentId: null
  |-- isOrganization: true
  |-- OrganizationSettings (1:1)
  |
  +-- Team (child)
        |-- parentId: Organization.id
        |-- isOrganization: false
        |-- Membership[] (team members)
        |-- EventType[] (team events)
```

---

## 6. Scalability Patterns

### Horizontal Scaling Architecture

```mermaid
graph TB
    subgraph "Load Balancer"
        LB["fa:fa-balance-scale Nginx / ALB"]
    end

    subgraph "Application Tier (Stateless)"
        W1["fa:fa-globe Web Instance 1"]
        W2["fa:fa-globe Web Instance 2"]
        W3["fa:fa-globe Web Instance N"]
        A1["fa:fa-server API Instance 1"]
        A2["fa:fa-server API Instance 2"]
    end

    subgraph "Data Tier"
        PG["fa:fa-database PostgreSQL<br/>(Primary)"]
        PGR["fa:fa-database PostgreSQL<br/>(Read Replica)"]
        Redis["fa:fa-bolt Redis Cluster"]
    end

    LB --> W1
    LB --> W2
    LB --> W3
    LB --> A1
    LB --> A2

    W1 --> PG
    W2 --> PG
    W3 --> PGR
    A1 --> PG
    A2 --> PGR

    W1 --> Redis
    A1 --> Redis

    PG -->|Replication| PGR

    style LB fill:#f59e0b,stroke:#d97706,color:#fff
    style PG fill:#336791,stroke:#2a5478,color:#fff
    style PGR fill:#336791,stroke:#2a5478,color:#fff
    style Redis fill:#dc382d,stroke:#b82e25,color:#fff
```

### Scaling Strategies

| Component | Strategy |
|-----------|---------|
| Web App | Horizontal scaling (stateless Next.js instances behind LB) |
| API v2 | Horizontal scaling (stateless NestJS instances) |
| PostgreSQL | Read replicas (`DATABASE_READ_URL`), connection pooling (PgBouncer) |
| Redis | Redis Cluster for high availability |
| Calendar Sync | CalendarCache reduces external API calls |
| Static Assets | CDN for Next.js static files, images |
| Slot Calculation | Redis caching for computed availability |

### Connection Pooling

```
Application --> PgBouncer (DATABASE_URL) --> PostgreSQL
                   |
                   +-- Transaction mode: short-lived connections
                   +-- Pool size: configured per deployment

Direct connections (DATABASE_DIRECT_URL) for:
  - Migrations
  - Long-running operations
  - Prisma's interactive transactions
```

---

## 7. Security Architecture

### Defense in Depth

```mermaid
graph TB
    subgraph "Layer 1: Network"
        TLS["fa:fa-lock TLS 1.3<br/>At Reverse Proxy"]
        FW["fa:fa-shield-alt Firewall<br/>Only 443 exposed"]
    end

    subgraph "Layer 2: Application"
        CSRF["fa:fa-shield-alt CSRF Tokens<br/>(NextAuth.js)"]
        RateLimit["fa:fa-tachometer-alt Rate Limiting"]
        CSP["fa:fa-file-code Content Security Policy"]
        InputVal["fa:fa-check-circle Input Validation<br/>(Zod schemas)"]
    end

    subgraph "Layer 3: Authentication"
        Sessions["fa:fa-id-card Session Management<br/>(JWT + cookies)"]
        MFA["fa:fa-mobile-alt 2FA (optional)"]
        OAuth["fa:fa-key OAuth 2.0<br/>(provider connections)"]
    end

    subgraph "Layer 4: Authorization"
        RBAC["fa:fa-user-tag Role-Based Access<br/>(USER, ADMIN)"]
        TeamPerm["fa:fa-users Team Permissions<br/>(MEMBER, ADMIN, OWNER)"]
        ResourceOwn["fa:fa-lock Resource Ownership<br/>(userId checks)"]
    end

    subgraph "Layer 5: Data"
        Encrypt["fa:fa-key AES-256 Encryption<br/>(Credential.key)"]
        SelectOnly["fa:fa-filter Select-only Queries<br/>(No credential.key exposure)"]
        Hashing["fa:fa-hashtag bcrypt Password Hashing"]
    end

    TLS --> CSRF
    CSRF --> Sessions
    Sessions --> RBAC
    RBAC --> Encrypt

    style TLS fill:#10b981,stroke:#059669,color:#fff
    style CSRF fill:#3b82f6,stroke:#2563eb,color:#fff
    style Sessions fill:#f59e0b,stroke:#d97706,color:#fff
    style RBAC fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style Encrypt fill:#ef4444,stroke:#dc2626,color:#fff
```

### Security Checklist

| Area | Requirement |
|------|------------|
| Credential Storage | AES-256 encrypted, never returned in API responses |
| Password Storage | bcrypt with salt (separate UserPassword table) |
| Session Security | HTTP-only cookies, SameSite=Lax, Secure flag |
| Input Validation | Zod schemas on all tRPC inputs |
| SQL Injection | Parameterized queries via Prisma ORM |
| XSS Prevention | React's built-in escaping + CSP headers |
| CSRF Protection | NextAuth.js built-in tokens |
| Rate Limiting | Per-endpoint limits on API v2 |
| Webhook Security | HMAC-SHA256 signatures on payloads |
| Secret Management | Environment variables, never committed to git |

---

## 8. Extensibility & Plugin System

### Extension Points

```mermaid
graph TB
    subgraph "Extension Points"
        AppStore["fa:fa-store App Store<br/>New integrations"]
        Webhooks["fa:fa-bell Webhooks<br/>Event notifications"]
        API["fa:fa-server REST API v2<br/>External automation"]
        Embed["fa:fa-code Embed SDK<br/>Widget embedding"]
        I18N["fa:fa-globe i18n<br/>New languages"]
    end

    subgraph "What You Can Build"
        CalInt["Calendar integrations"]
        VidInt["Video providers"]
        PayInt["Payment processors"]
        CRMInt["CRM connectors"]
        Automation["Workflow automations"]
        CustomUI["Custom booking UIs"]
        Analytics["Analytics integrations"]
    end

    AppStore --> CalInt
    AppStore --> VidInt
    AppStore --> PayInt
    AppStore --> CRMInt
    Webhooks --> Automation
    Embed --> CustomUI
    AppStore --> Analytics

    style AppStore fill:#6366f1,stroke:#4f46e5,color:#fff
    style Webhooks fill:#10b981,stroke:#059669,color:#fff
    style API fill:#e0234e,stroke:#c41e3a,color:#fff
    style Embed fill:#3b82f6,stroke:#2563eb,color:#fff
```

### Adding a New Feature Module

```
1. Create feature package:
   packages/features/my-feature/
     |-- lib/          -- Business logic
     |-- components/   -- React components (if UI)
     |-- index.ts      -- Public exports

2. Add tRPC router:
   packages/trpc/server/routers/viewer/myFeature.handler.ts
   packages/trpc/server/routers/viewer/myFeature.schema.ts

3. Register router in viewer/_router.ts

4. Add REST endpoints (if needed):
   apps/api/v2/src/modules/my-feature/

5. Add database model (if needed):
   packages/prisma/schema.prisma
   Run: yarn workspace @calcom/prisma db-migrate
```

---

## 9. Event-Driven Architecture

### Event Flow

```mermaid
graph LR
    subgraph "Event Sources"
        BookingCreate["Booking Created"]
        BookingCancel["Booking Cancelled"]
        BookingReschedule["Booking Rescheduled"]
        MeetingEnd["Meeting Ended"]
    end

    subgraph "Event Bus"
        Dispatcher["fa:fa-broadcast-tower Webhook Dispatcher"]
    end

    subgraph "Consumers"
        ExtWebhook["fa:fa-bell External Webhooks<br/>(HTTP POST)"]
        EmailSvc["fa:fa-envelope Email Service"]
        CalSync["fa:fa-calendar Calendar Sync"]
        CRMSync["fa:fa-address-book CRM Sync"]
        Analytics["fa:fa-chart-line Analytics"]
    end

    BookingCreate --> Dispatcher
    BookingCancel --> Dispatcher
    BookingReschedule --> Dispatcher
    MeetingEnd --> Dispatcher

    Dispatcher --> ExtWebhook
    Dispatcher --> EmailSvc
    Dispatcher --> CalSync
    Dispatcher --> CRMSync
    Dispatcher --> Analytics

    style Dispatcher fill:#6366f1,stroke:#4f46e5,color:#fff
```

### Webhook Delivery Guarantees

| Aspect | Implementation |
|--------|---------------|
| Delivery | At-least-once (retries on failure) |
| Ordering | Best-effort (no strict ordering guarantee) |
| Retry | Stored in `WebhookScheduledTriggers` table for retry |
| Signature | HMAC-SHA256 for payload verification |
| Timeout | Configurable per webhook endpoint |

---

## 10. Performance Architecture

### Caching Layers

```
Request --> CDN Cache (static assets, 1h)
  --> Redis Cache (slots, 5min; sessions)
    --> CalendarCache DB (calendar events, configurable TTL)
      --> PostgreSQL (source of truth)
        --> External APIs (live fetch on cache miss)
```

### Critical Path Optimization

| Path | Optimization |
|------|-------------|
| Slot calculation | Redis-cached busy times, batched calendar API calls |
| Booking page load | SSR with cached event type data |
| Dashboard | Pagination, select-only queries |
| Calendar sync | Background refresh via CalendarCache |
| Build time | Turborepo remote caching, parallel task execution |

### Database Query Optimization

```
Performance rules enforced by architecture:
  1. Always use `select` (not `include`) -- reduces data transfer
  2. Proper indexing on foreign keys and query predicates
  3. Connection pooling via PgBouncer for high concurrency
  4. Read replicas for analytics/reporting queries
  5. BookingDenormalized view for complex read queries
```

---

## 11. Technology Decisions

### Technology Radar

| Technology | Ring | Rationale |
|-----------|------|-----------|
| Next.js 13+ (App Router) | Adopt | React Server Components, SSR, file-based routing |
| tRPC | Adopt | End-to-end type safety, excellent DX |
| Prisma | Adopt | Type-safe ORM, declarative migrations |
| Tailwind CSS | Adopt | Utility-first CSS, design system consistency |
| NestJS (API v2) | Adopt | Enterprise REST API with dependency injection |
| Vitest | Adopt | Fast unit testing, Vite-based |
| Playwright | Adopt | Reliable E2E testing |
| Biome | Adopt | Fast, unified linter + formatter |
| Redis | Adopt | Caching, rate limiting |
| Turborepo | Adopt | Monorepo build orchestration |
| Zod | Adopt | Runtime type validation |
| React Email | Trial | JSX-based email templates |
| Kysely | Trial | Type-safe raw SQL when Prisma insufficient |

---

## 12. Migration & Evolution Strategy

### Version Upgrade Path

```
Schema changes:
  1. Add migration (packages/prisma/migrations/)
  2. Run dev migration (db-migrate) or prod migration (db-deploy)
  3. Regenerate clients (prisma generate)
  4. Update consuming code
  5. Release

API versioning:
  - REST API v2 uses URL versioning (/v2/)
  - Breaking changes require new version
  - tRPC has no explicit versioning (monorepo guarantees compatibility)
```

### Data Migration Patterns

| Pattern | When to Use |
|---------|------------|
| Prisma Migrate | Schema changes (add table, add column, etc.) |
| Data migration script | Backfill data, transform existing records |
| Dual-write | Transitioning between schema shapes |
| Feature flag | Gradual rollout of new data model |
