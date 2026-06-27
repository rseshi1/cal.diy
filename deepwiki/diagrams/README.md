# Architectural Diagrams

Rich visual diagrams for the Cal.diy platform using Mermaid with official technology representations.

## Table of Contents

1. [System Context Diagram](#1-system-context-diagram)
2. [Container Diagram](#2-container-diagram)
3. [Component Diagram - Web Application](#3-component-diagram---web-application)
4. [Component Diagram - API v2](#4-component-diagram---api-v2)
5. [Database Entity Relationship Diagram](#5-database-entity-relationship-diagram)
6. [Booking Flow Sequence Diagram](#6-booking-flow-sequence-diagram)
7. [Calendar Sync Sequence Diagram](#7-calendar-sync-sequence-diagram)
8. [Authentication Flow Diagram](#8-authentication-flow-diagram)
9. [Deployment Architecture Diagram](#9-deployment-architecture-diagram)
10. [Monorepo Dependency Graph](#10-monorepo-dependency-graph)
11. [App Store Integration Architecture](#11-app-store-integration-architecture)
12. [Data Flow Diagram](#12-data-flow-diagram)

---

## 1. System Context Diagram

Shows Cal.diy in the context of its external actors and systems.

```mermaid
graph TB
    subgraph External Actors
        Guest["fa:fa-user Guest / Invitee"]
        Host["fa:fa-user-tie Host / Organizer"]
        Admin["fa:fa-user-shield Admin"]
        Developer["fa:fa-code Developer"]
    end

    subgraph "Cal.diy Platform"
        CalDiy["fa:fa-calendar-check Cal.diy<br/>Scheduling Platform"]
    end

    subgraph "External Services"
        GoogleCal["fa:fa-google Google Calendar"]
        OutlookCal["fa:fa-microsoft Outlook / Office 365"]
        AppleCal["fa:fa-apple Apple Calendar"]
        Daily["fa:fa-video Daily.co<br/>Video Conferencing"]
        Zoom["fa:fa-video Zoom"]
        Stripe["fa:fa-credit-card Stripe<br/>Payments"]
        SMTP["fa:fa-envelope SMTP<br/>Email Server"]
        HubSpot["fa:fa-address-book HubSpot CRM"]
        Zapier["fa:fa-bolt Zapier<br/>Automation"]
    end

    Guest -->|"Book meetings<br/>via shared link"| CalDiy
    Host -->|"Manage availability<br/>& event types"| CalDiy
    Admin -->|"System configuration<br/>& user management"| CalDiy
    Developer -->|"API integration<br/>& embed widgets"| CalDiy

    CalDiy -->|"Sync events<br/>& check availability"| GoogleCal
    CalDiy -->|"Sync events<br/>& check availability"| OutlookCal
    CalDiy -->|"Sync events"| AppleCal
    CalDiy -->|"Create video rooms"| Daily
    CalDiy -->|"Create video rooms"| Zoom
    CalDiy -->|"Process payments"| Stripe
    CalDiy -->|"Send notifications"| SMTP
    CalDiy -->|"Sync contacts"| HubSpot
    CalDiy -->|"Trigger automations"| Zapier

    style CalDiy fill:#6366f1,stroke:#4f46e5,color:#fff
    style Guest fill:#10b981,stroke:#059669,color:#fff
    style Host fill:#3b82f6,stroke:#2563eb,color:#fff
    style Admin fill:#f59e0b,stroke:#d97706,color:#fff
    style Developer fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style GoogleCal fill:#4285f4,stroke:#3367d6,color:#fff
    style OutlookCal fill:#0078d4,stroke:#005a9e,color:#fff
    style AppleCal fill:#333,stroke:#000,color:#fff
    style Daily fill:#1a1a2e,stroke:#16213e,color:#fff
    style Zoom fill:#2d8cff,stroke:#1a73e8,color:#fff
    style Stripe fill:#635bff,stroke:#5046e5,color:#fff
    style SMTP fill:#ef4444,stroke:#dc2626,color:#fff
    style HubSpot fill:#ff7a59,stroke:#e0654a,color:#fff
    style Zapier fill:#ff4a00,stroke:#cc3b00,color:#fff
```

---

## 2. Container Diagram

Major runtime containers and their interactions.

```mermaid
graph TB
    subgraph "Client Layer"
        Browser["fa:fa-globe Web Browser"]
        EmbedWidget["fa:fa-code Embed Widget<br/>(iframe / Web Component)"]
        APIClient["fa:fa-terminal API Client<br/>(REST / SDK)"]
    end

    subgraph "Application Layer"
        subgraph "Next.js Web App [:3000]"
            AppRouter["fa:fa-route App Router<br/>(React Server Components)"]
            TRPCClient["fa:fa-plug tRPC Client"]
            NextAuth["fa:fa-lock NextAuth.js"]
        end

        subgraph "API v2 [:80]"
            NestJS["fa:fa-server NestJS<br/>REST Controllers"]
            Swagger["fa:fa-book Swagger/OpenAPI"]
            JWTAuth["fa:fa-key JWT Auth"]
        end

        subgraph "tRPC Server"
            Routers["fa:fa-sitemap tRPC Routers"]
            Procedures["fa:fa-cogs Procedures<br/>(query / mutation)"]
        end
    end

    subgraph "Domain Layer"
        Features["fa:fa-puzzle-piece Feature Modules<br/>(bookings, availability,<br/>calendars, payments)"]
        AppStore["fa:fa-store App Store<br/>(60+ integrations)"]
        Emails["fa:fa-envelope Email Templates"]
    end

    subgraph "Data Layer"
        PG["fa:fa-database PostgreSQL<br/>Primary Database"]
        Redis["fa:fa-bolt Redis<br/>Cache & Queues"]
        PrismaORM["fa:fa-layer-group Prisma ORM"]
    end

    Browser --> AppRouter
    EmbedWidget --> AppRouter
    APIClient --> NestJS

    AppRouter --> TRPCClient
    TRPCClient --> Routers
    NestJS --> Routers
    AppRouter --> NextAuth

    Routers --> Procedures
    Procedures --> Features
    Features --> AppStore
    Features --> Emails

    Features --> PrismaORM
    PrismaORM --> PG
    Features --> Redis

    style AppRouter fill:#000,stroke:#333,color:#fff
    style NestJS fill:#e0234e,stroke:#c41e3a,color:#fff
    style PG fill:#336791,stroke:#2a5478,color:#fff
    style Redis fill:#dc382d,stroke:#b82e25,color:#fff
    style PrismaORM fill:#2d3748,stroke:#1a202c,color:#fff
    style Features fill:#6366f1,stroke:#4f46e5,color:#fff
    style AppStore fill:#10b981,stroke:#059669,color:#fff
```

---

## 3. Component Diagram - Web Application

Internal structure of the Next.js web application.

```mermaid
graph TB
    subgraph "apps/web - Next.js Application"
        subgraph "Presentation Layer"
            Pages["fa:fa-file App Router Pages<br/>(booking, dashboard,<br/>settings, event-types)"]
            Layouts["fa:fa-columns Layouts<br/>(page wrappers,<br/>nav, sidebar)"]
            UILib["fa:fa-palette packages/ui<br/>Component Library"]
        end

        subgraph "State & Data Layer"
            TRPCHooks["fa:fa-plug tRPC React Hooks<br/>(useQuery, useMutation)"]
            I18N["fa:fa-globe i18n Provider<br/>(next-i18next)"]
            EmbedCtx["fa:fa-code Embed Context"]
        end

        subgraph "API Routes"
            AuthAPI["fa:fa-lock /api/auth/*<br/>(NextAuth handlers)"]
            TRPCAPI["fa:fa-plug /api/trpc/*<br/>(tRPC HTTP handler)"]
            WebhookAPI["fa:fa-bell /api/webhooks/*"]
            CronAPI["fa:fa-clock /api/cron/*"]
        end

        subgraph "Server Components"
            SSR["fa:fa-server SSR Data Fetching"]
            Middleware["fa:fa-filter Middleware<br/>(auth, i18n, redirects)"]
        end
    end

    Pages --> UILib
    Pages --> TRPCHooks
    Pages --> I18N
    TRPCHooks --> TRPCAPI
    Layouts --> Pages
    SSR --> Pages
    Middleware --> SSR

    style Pages fill:#000,stroke:#333,color:#fff
    style UILib fill:#06b6d4,stroke:#0891b2,color:#fff
    style TRPCHooks fill:#398ccb,stroke:#2980b9,color:#fff
    style AuthAPI fill:#f59e0b,stroke:#d97706,color:#fff
```

---

## 4. Component Diagram - API v2

Internal structure of the NestJS REST API.

```mermaid
graph TB
    subgraph "apps/api/v2 - NestJS Application"
        subgraph "Entry"
            Main["fa:fa-play main.ts<br/>Bootstrap"]
            AppModule["fa:fa-cube app.module.ts"]
        end

        subgraph "HTTP Layer"
            Controllers["fa:fa-route Controllers<br/>(bookings, events,<br/>slots, users)"]
            Guards["fa:fa-shield-alt Guards<br/>(Auth, Rate Limit)"]
            Pipes["fa:fa-filter Pipes<br/>(Validation, Transform)"]
            Filters["fa:fa-exclamation-triangle Exception Filters"]
        end

        subgraph "Module Layer"
            AuthMod["fa:fa-lock Auth Module<br/>(JWT, API Key, OAuth)"]
            BookingsMod["fa:fa-calendar Bookings Module"]
            EventTypesMod["fa:fa-list Event Types Module"]
            SlotsMod["fa:fa-clock Slots Module"]
            UsersMod["fa:fa-users Users Module"]
            OrgsMod["fa:fa-building Organizations Module"]
            CalendarsMod["fa:fa-calendar-alt Calendars Module"]
            WebhooksMod["fa:fa-bell Webhooks Module"]
        end

        subgraph "Infrastructure"
            PrismaModule["fa:fa-database Prisma Module"]
            RedisModule["fa:fa-bolt Redis Module"]
            StripeModule["fa:fa-credit-card Stripe Module"]
            SwaggerGen["fa:fa-book Swagger Generator"]
        end
    end

    Main --> AppModule
    AppModule --> Controllers
    Controllers --> Guards
    Controllers --> Pipes
    Controllers --> Filters
    Controllers --> AuthMod
    Controllers --> BookingsMod
    Controllers --> EventTypesMod
    Controllers --> SlotsMod
    BookingsMod --> PrismaModule
    BookingsMod --> RedisModule
    EventTypesMod --> PrismaModule

    style Main fill:#e0234e,stroke:#c41e3a,color:#fff
    style Controllers fill:#e0234e,stroke:#c41e3a,color:#fff
    style PrismaModule fill:#2d3748,stroke:#1a202c,color:#fff
    style RedisModule fill:#dc382d,stroke:#b82e25,color:#fff
```

---

## 5. Database Entity Relationship Diagram

Core entities and their relationships (simplified view of 90+ models).

```mermaid
erDiagram
    User ||--o{ EventType : "owns"
    User ||--o{ Booking : "hosts"
    User ||--o{ Credential : "has"
    User ||--o{ Schedule : "defines"
    User ||--o{ SelectedCalendar : "selects"
    User ||--o{ Membership : "belongs to"
    User ||--o{ ApiKey : "creates"
    User ||--o{ Webhook : "registers"
    User ||--o{ Profile : "has"
    User ||--o{ NotificationsSubscriptions : "subscribes"

    EventType ||--o{ Booking : "booked as"
    EventType ||--o{ Host : "assigned to"
    EventType ||--o{ HashedLink : "shared via"
    EventType ||--o{ Webhook : "triggers"
    EventType ||--o{ EventTypeCustomInput : "has custom"

    Booking ||--o{ Attendee : "has"
    Booking ||--o{ BookingReference : "references"
    Booking ||--o{ Payment : "requires"
    Booking ||--o{ BookingSeat : "has seats"
    Booking ||--o{ BookingAudit : "audited by"

    Team ||--o{ Membership : "has"
    Team ||--o{ EventType : "owns"
    Team ||--o{ Webhook : "registers"

    Schedule ||--o{ Availability : "contains"

    Credential ||--o{ DestinationCalendar : "used by"

    App ||--o{ Credential : "provides"
    App ||--o{ Webhook : "triggers"

    User {
        int id PK
        string email UK
        string username UK
        string name
        string password
        string timeZone
        string locale
        enum role
        string avatarUrl
    }

    EventType {
        int id PK
        string title
        string slug
        int length
        boolean hidden
        string locations
        enum schedulingType
        int userId FK
        int teamId FK
    }

    Booking {
        int id PK
        string uid UK
        string title
        datetime startTime
        datetime endTime
        string status
        int eventTypeId FK
        int userId FK
    }

    Schedule {
        int id PK
        string name
        string timeZone
        int userId FK
    }

    Credential {
        int id PK
        string type
        json key
        int userId FK
        int appId FK
    }

    Team {
        int id PK
        string name
        string slug
        boolean isOrganization
        int parentId FK
    }
```

---

## 6. Booking Flow Sequence Diagram

End-to-end booking creation sequence.

```mermaid
sequenceDiagram
    participant G as fa:fa-user Guest
    participant W as fa:fa-globe Web App
    participant T as fa:fa-plug tRPC Server
    participant F as fa:fa-puzzle-piece Features
    participant DB as fa:fa-database PostgreSQL
    participant Cal as fa:fa-calendar External Calendar
    participant Vid as fa:fa-video Video Provider
    participant Pay as fa:fa-credit-card Payment Provider
    participant Mail as fa:fa-envelope Email Service
    participant WH as fa:fa-bell Webhook

    G->>W: Visit booking page (/[user]/[event-type])
    W->>T: publicViewer.eventType.get()
    T->>DB: Query EventType + User + Schedule
    DB-->>T: Event type data
    T-->>W: Event type details

    W->>T: slots.getSchedule()
    T->>F: Calculate available slots
    F->>DB: Get user's schedules & availability
    F->>Cal: Fetch busy times from connected calendars
    Cal-->>F: Busy time ranges
    F->>DB: Check existing bookings
    F-->>T: Available time slots
    T-->>W: Slot list
    W-->>G: Display calendar with available slots

    G->>W: Select slot + submit booking form
    W->>T: bookings.create()
    T->>F: Validate & process booking

    alt Payment Required
        F->>Pay: Create payment intent
        Pay-->>F: Payment confirmed
    end

    F->>DB: Insert Booking record
    F->>Cal: Create calendar event on host calendar
    Cal-->>F: Calendar event created
    F->>Vid: Create video conference room
    Vid-->>F: Meeting URL
    F->>DB: Insert BookingReference records
    F->>Mail: Send confirmation emails
    F->>WH: Dispatch BOOKING_CREATED webhooks

    T-->>W: Booking confirmation
    W-->>G: Show confirmation page
```

---

## 7. Calendar Sync Sequence Diagram

How Cal.diy synchronizes with external calendar providers.

```mermaid
sequenceDiagram
    participant U as fa:fa-user-tie Host
    participant W as fa:fa-globe Web App
    participant T as fa:fa-plug tRPC
    participant CS as fa:fa-sync Calendar Service
    participant DB as fa:fa-database PostgreSQL
    participant GC as fa:fa-google Google Calendar API
    participant OC as fa:fa-microsoft Outlook API

    Note over U,OC: Calendar Connection Flow

    U->>W: Navigate to Settings > Calendars
    U->>W: Click "Connect Google Calendar"
    W->>GC: OAuth2 Authorization redirect
    GC-->>W: Authorization code
    W->>T: calendars.connect()
    T->>DB: Store encrypted OAuth credentials
    T-->>W: Calendar connected

    Note over U,OC: Availability Check Flow

    W->>T: slots.getSchedule()
    T->>CS: getBusyTimes()
    CS->>DB: Check CalendarCache (TTL-based)

    alt Cache Miss
        CS->>GC: GET /calendars/events (OAuth token)
        GC-->>CS: Events list
        CS->>OC: GET /calendar/events (OAuth token)
        OC-->>CS: Events list
        CS->>DB: Update CalendarCache
    end

    CS-->>T: Aggregated busy times
    T-->>W: Available slots (excluding busy times)
```

---

## 8. Authentication Flow Diagram

Authentication methods and their flows.

```mermaid
graph TB
    subgraph "Authentication Methods"
        EmailPass["fa:fa-envelope Email + Password"]
        GoogleOAuth["fa:fa-google Google OAuth"]
        SAMLAuth["fa:fa-shield-alt SAML / SSO"]
        APIKeyAuth["fa:fa-key API Key"]
        JWTAuth["fa:fa-lock JWT Token"]
    end

    subgraph "NextAuth.js (Web App)"
        SessionMgr["fa:fa-id-card Session Manager"]
        CredProvider["fa:fa-user-check Credentials Provider"]
        OAuthProvider["fa:fa-sign-in-alt OAuth Providers"]
        CSRF["fa:fa-shield-alt CSRF Protection"]
    end

    subgraph "API v2 Guards"
        APIGuard["fa:fa-shield-alt API Key Guard"]
        JWTGuard["fa:fa-lock JWT Guard"]
        RateLimiter["fa:fa-tachometer-alt Rate Limiter"]
    end

    subgraph "Session Store"
        JWTSession["fa:fa-file-code JWT Cookie"]
        DBSession["fa:fa-database DB Session"]
    end

    EmailPass --> CredProvider
    GoogleOAuth --> OAuthProvider
    SAMLAuth --> OAuthProvider
    CredProvider --> SessionMgr
    OAuthProvider --> SessionMgr
    SessionMgr --> CSRF
    SessionMgr --> JWTSession
    SessionMgr --> DBSession

    APIKeyAuth --> APIGuard
    JWTAuth --> JWTGuard
    APIGuard --> RateLimiter
    JWTGuard --> RateLimiter

    style EmailPass fill:#6366f1,stroke:#4f46e5,color:#fff
    style GoogleOAuth fill:#4285f4,stroke:#3367d6,color:#fff
    style SAMLAuth fill:#f59e0b,stroke:#d97706,color:#fff
    style APIKeyAuth fill:#10b981,stroke:#059669,color:#fff
    style JWTAuth fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style SessionMgr fill:#1e293b,stroke:#0f172a,color:#fff
```

---

## 9. Deployment Architecture Diagram

Docker Compose self-hosted deployment topology.

```mermaid
graph TB
    subgraph "Internet"
        Users["fa:fa-users Users"]
        ExtAPI["fa:fa-cloud External API Clients"]
    end

    subgraph "Reverse Proxy / CDN"
        Nginx["fa:fa-shield-alt Nginx / Caddy<br/>TLS Termination<br/>:443"]
    end

    subgraph "Docker Host"
        subgraph "Application Containers"
            WebContainer["fa:fa-globe Cal.diy Web<br/>Next.js<br/>:3000<br/><br/>Node.js 20<br/>SSR + CSR"]
            APIContainer["fa:fa-server Cal.diy API v2<br/>NestJS<br/>:80<br/><br/>Node.js 20<br/>REST API"]
        end

        subgraph "Data Containers"
            PGContainer["fa:fa-database PostgreSQL<br/>:5432<br/><br/>Persistent Volume<br/>database-data"]
            RedisContainer["fa:fa-bolt Redis<br/>:6379<br/><br/>Persistent Volume<br/>redis-data"]
        end

        subgraph "Optional Containers"
            Studio["fa:fa-wrench Prisma Studio<br/>:5555<br/>DB Admin UI"]
            MailHog["fa:fa-envelope MailHog<br/>:8025<br/>Dev Email Viewer"]
        end
    end

    Users -->|HTTPS :443| Nginx
    ExtAPI -->|HTTPS :443| Nginx
    Nginx -->|HTTP :3000| WebContainer
    Nginx -->|HTTP :80| APIContainer
    WebContainer -->|TCP :5432| PGContainer
    WebContainer -->|TCP :6379| RedisContainer
    APIContainer -->|TCP :5432| PGContainer
    APIContainer -->|TCP :6379| RedisContainer
    Studio -->|TCP :5432| PGContainer

    style Nginx fill:#009639,stroke:#007530,color:#fff
    style WebContainer fill:#000,stroke:#333,color:#fff
    style APIContainer fill:#e0234e,stroke:#c41e3a,color:#fff
    style PGContainer fill:#336791,stroke:#2a5478,color:#fff
    style RedisContainer fill:#dc382d,stroke:#b82e25,color:#fff
    style Studio fill:#2d3748,stroke:#1a202c,color:#fff
```

---

## 10. Monorepo Dependency Graph

How packages depend on each other within the Turborepo monorepo.

```mermaid
graph TB
    subgraph "Applications"
        Web["fa:fa-globe apps/web<br/>Next.js"]
        APIv2["fa:fa-server apps/api/v2<br/>NestJS"]
    end

    subgraph "Core Packages"
        TRPC["fa:fa-plug packages/trpc<br/>tRPC Routers"]
        Features["fa:fa-puzzle-piece packages/features<br/>Domain Logic"]
        Prisma["fa:fa-database packages/prisma<br/>ORM + Schema"]
        Lib["fa:fa-tools packages/lib<br/>Shared Utils"]
        Types["fa:fa-code packages/types<br/>Type Definitions"]
    end

    subgraph "UI & Presentation"
        UI["fa:fa-palette packages/ui<br/>Components"]
        Embeds["fa:fa-code packages/embeds<br/>Embed SDK"]
        Emails["fa:fa-envelope packages/emails<br/>Templates"]
        I18N["fa:fa-globe packages/i18n<br/>Translations"]
    end

    subgraph "Integration"
        AppStore["fa:fa-store packages/app-store<br/>60+ Integrations"]
        Platform["fa:fa-plug packages/platform<br/>SDK + OAuth"]
    end

    subgraph "Infrastructure"
        Config["fa:fa-cog packages/config<br/>Shared Config"]
        TSConfig["fa:fa-file-code packages/tsconfig<br/>TS Base Config"]
        DayJS["fa:fa-clock packages/dayjs<br/>Date Utils"]
    end

    Web --> TRPC
    Web --> UI
    Web --> Features
    Web --> I18N
    Web --> Embeds
    Web --> Lib

    APIv2 --> Platform
    APIv2 --> Prisma

    TRPC --> Features
    TRPC --> Prisma
    TRPC --> Lib

    Features --> Prisma
    Features --> AppStore
    Features --> Emails
    Features --> Lib
    Features --> DayJS

    Platform --> Features
    Platform --> TRPC

    UI --> Config

    AppStore --> Lib
    AppStore --> Prisma

    Prisma --> Types

    style Web fill:#000,stroke:#333,color:#fff
    style APIv2 fill:#e0234e,stroke:#c41e3a,color:#fff
    style TRPC fill:#398ccb,stroke:#2980b9,color:#fff
    style Features fill:#6366f1,stroke:#4f46e5,color:#fff
    style Prisma fill:#2d3748,stroke:#1a202c,color:#fff
    style UI fill:#06b6d4,stroke:#0891b2,color:#fff
    style AppStore fill:#10b981,stroke:#059669,color:#fff
```

---

## 11. App Store Integration Architecture

Plugin architecture for third-party integrations.

```mermaid
graph TB
    subgraph "App Store Framework"
        Registry["fa:fa-list App Registry<br/>_appRegistry.ts"]
        Metadata["fa:fa-info-circle App Metadata<br/>(name, category, logo)"]
        Installer["fa:fa-download Install Flow<br/>(OAuth / API Key)"]
    end

    subgraph "Integration Categories"
        subgraph "Calendar Providers"
            GCal["fa:fa-google Google Calendar"]
            OCal["fa:fa-microsoft Outlook Calendar"]
            ACal["fa:fa-apple Apple Calendar"]
            CalDAV["fa:fa-calendar CalDAV"]
        end

        subgraph "Video Providers"
            DailyVideo["fa:fa-video Daily.co"]
            GoogleMeet["fa:fa-google Google Meet"]
            ZoomVideo["fa:fa-video Zoom"]
            Jitsi["fa:fa-video Jitsi Meet"]
        end

        subgraph "Payment Providers"
            StripeApp["fa:fa-credit-card Stripe"]
            PayPalApp["fa:fa-paypal PayPal"]
            BTCPay["fa:fa-bitcoin BTCPay Server"]
        end

        subgraph "CRM Providers"
            HubSpotApp["fa:fa-address-book HubSpot"]
            SalesforceApp["fa:fa-cloud Salesforce"]
            CloseApp["fa:fa-handshake Close.com"]
        end

        subgraph "Analytics & Other"
            GA4["fa:fa-chart-line Google Analytics 4"]
            Zapier["fa:fa-bolt Zapier"]
            Discord["fa:fa-comments Discord"]
        end
    end

    subgraph "App Interface Contract"
        CalService["fa:fa-calendar Calendar Service<br/>getAvailability()<br/>createEvent()<br/>updateEvent()<br/>deleteEvent()"]
        VidService["fa:fa-video Video Service<br/>createMeeting()<br/>updateMeeting()<br/>deleteMeeting()"]
        PayService["fa:fa-credit-card Payment Service<br/>createPayment()<br/>chargeCard()<br/>refund()"]
        CRMService["fa:fa-users CRM Service<br/>createContact()<br/>createEvent()<br/>getContacts()"]
    end

    Registry --> Metadata
    Registry --> Installer

    GCal --> CalService
    OCal --> CalService
    ACal --> CalService
    CalDAV --> CalService

    DailyVideo --> VidService
    GoogleMeet --> VidService
    ZoomVideo --> VidService
    Jitsi --> VidService

    StripeApp --> PayService
    PayPalApp --> PayService
    BTCPay --> PayService

    HubSpotApp --> CRMService
    SalesforceApp --> CRMService
    CloseApp --> CRMService

    style Registry fill:#6366f1,stroke:#4f46e5,color:#fff
    style CalService fill:#3b82f6,stroke:#2563eb,color:#fff
    style VidService fill:#10b981,stroke:#059669,color:#fff
    style PayService fill:#f59e0b,stroke:#d97706,color:#fff
    style CRMService fill:#ec4899,stroke:#db2777,color:#fff
```

---

## 12. Data Flow Diagram

How data flows through the system layers.

```mermaid
graph LR
    subgraph "Client Tier"
        Browser["fa:fa-globe Browser"]
        Embed["fa:fa-code Embed"]
        ExtClient["fa:fa-terminal API Client"]
    end

    subgraph "Edge Tier"
        CDN["fa:fa-cloud CDN<br/>(Static Assets)"]
        Proxy["fa:fa-shield-alt Reverse Proxy<br/>(TLS, Rate Limit)"]
    end

    subgraph "Application Tier"
        NextSSR["fa:fa-server Next.js SSR"]
        TRPCLayer["fa:fa-plug tRPC"]
        NestAPI["fa:fa-server NestJS API"]
    end

    subgraph "Service Tier"
        BookingSvc["fa:fa-calendar Booking<br/>Service"]
        SlotSvc["fa:fa-clock Slot<br/>Engine"]
        CalSvc["fa:fa-sync Calendar<br/>Sync"]
        AuthSvc["fa:fa-lock Auth<br/>Service"]
        NotifSvc["fa:fa-bell Notification<br/>Service"]
    end

    subgraph "Data Tier"
        PG["fa:fa-database PostgreSQL"]
        RedisCache["fa:fa-bolt Redis"]
        ExtAPIs["fa:fa-cloud External<br/>APIs"]
    end

    Browser --> CDN
    Browser --> Proxy
    Embed --> Proxy
    ExtClient --> Proxy

    CDN --> NextSSR
    Proxy --> NextSSR
    Proxy --> NestAPI

    NextSSR --> TRPCLayer
    NestAPI --> TRPCLayer

    TRPCLayer --> BookingSvc
    TRPCLayer --> SlotSvc
    TRPCLayer --> CalSvc
    TRPCLayer --> AuthSvc
    TRPCLayer --> NotifSvc

    BookingSvc --> PG
    SlotSvc --> PG
    SlotSvc --> RedisCache
    CalSvc --> PG
    CalSvc --> ExtAPIs
    AuthSvc --> PG
    NotifSvc --> ExtAPIs

    style Browser fill:#3b82f6,stroke:#2563eb,color:#fff
    style PG fill:#336791,stroke:#2a5478,color:#fff
    style RedisCache fill:#dc382d,stroke:#b82e25,color:#fff
    style NextSSR fill:#000,stroke:#333,color:#fff
    style NestAPI fill:#e0234e,stroke:#c41e3a,color:#fff
    style TRPCLayer fill:#398ccb,stroke:#2980b9,color:#fff
```
