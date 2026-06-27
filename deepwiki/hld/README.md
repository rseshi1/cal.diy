# High Level Design (HLD)

## 1. System Overview

Cal.diy is a self-hosted, open-source scheduling platform built as a Yarn/Turborepo monorepo. It enables users to create event types, share booking links, manage availability, and integrate with external calendars and video conferencing providers.

```
                         +---------------------------+
                         |      End Users / Guests    |
                         +------------+--------------+
                                      |
                                      | HTTPS
                                      v
                         +---------------------------+
                         |      Load Balancer /       |
                         |      Reverse Proxy         |
                         +------------+--------------+
                                      |
                    +-----------------+-----------------+
                    |                                   |
                    v                                   v
          +-----------------+                 +-----------------+
          |   Next.js Web   |                 |   API v2        |
          |   (apps/web)    |                 |   (NestJS)      |
          |                 |                 |   apps/api/v2   |
          |  - App Router   |                 |  - REST         |
          |  - tRPC client  |                 |  - OpenAPI      |
          |  - SSR / CSR    |                 |  - JWT auth     |
          +---------+-------+                 +--------+--------+
                    |                                   |
                    |         +----------------+        |
                    +-------->|   tRPC Server  |<-------+
                              |   (packages/   |
                              |    trpc/)      |
                              +-------+--------+
                                      |
                    +-----------------+-----------------+
                    |                 |                 |
                    v                 v                 v
          +-----------------+ +-------------+ +-----------------+
          |   PostgreSQL    | |    Redis     | |  External APIs  |
          |   (Prisma ORM)  | |   (Cache /   | |  - Daily.co     |
          |                 | |    Queue)    | |  - Google Cal   |
          +-----------------+ +-------------+ |  - Outlook      |
                                              |  - Stripe       |
                                              |  - 60+ more     |
                                              +-----------------+
```

## 2. Core Components

### 2.1 Web Application (`apps/web`)

The primary user-facing application built with Next.js 13+ using the App Router pattern.

| Responsibility | Details |
|---------------|---------|
| User Interface | React components styled with Tailwind CSS |
| Server-Side Rendering | Next.js SSR for booking pages, SEO |
| Client-Side Navigation | App Router with React Server Components |
| API Communication | tRPC client for type-safe server calls |
| Authentication | NextAuth.js session management |
| Embedding | JavaScript embed SDK for third-party sites |
| Internationalization | next-i18next with 30+ locales |

### 2.2 API v2 (`apps/api/v2`)

A NestJS-based REST API providing programmatic access for platform integrations.

| Responsibility | Details |
|---------------|---------|
| REST Endpoints | CRUD for bookings, event types, availability, users |
| Authentication | JWT tokens, API keys, OAuth2 |
| Documentation | Auto-generated OpenAPI/Swagger spec |
| Rate Limiting | Configurable per-endpoint rate limits |
| Webhooks | Event-driven notifications to external systems |

### 2.3 tRPC Layer (`packages/trpc`)

Type-safe API layer shared between the web app and API v2.

| Router | Purpose |
|--------|---------|
| `viewer` | Authenticated user operations (profile, settings) |
| `publicViewer` | Public data (booking pages, availability) |
| `loggedInViewer` | Dashboard operations (bookings list, event management) |
| `features` | Feature-specific routers (bookings, calendars, apps) |

### 2.4 Feature Modules (`packages/features`)

Domain-driven modules encapsulating business logic:

| Module | Responsibility |
|--------|---------------|
| `bookings` | Booking creation, rescheduling, cancellation, confirmation |
| `availability` | User availability schedules, busy time calculation |
| `eventtypes` | Event type configuration, managed events |
| `calendars` | Calendar sync, conflict detection, cache |
| `auth` | Authentication flows, session management |
| `apps` | App store integration management |
| `webhooks` | Webhook registration and delivery |
| `payments` | Payment processing (Stripe, etc.) |
| `embed` | Embeddable widget rendering |
| `notifications` | Push notifications, email notifications |
| `schedules` | Schedule management and time slot generation |
| `slots` | Available slot calculation engine |
| `conferencing` | Video call provider management |
| `credentials` | Encrypted credential storage and retrieval |
| `crmManager` | CRM integration orchestration |
| `credits` | Usage credit tracking |
| `ooo` | Out-of-office management |

### 2.5 Database Layer (`packages/prisma`)

PostgreSQL database managed through Prisma ORM.

| Aspect | Details |
|--------|---------|
| ORM | Prisma Client with type-safe queries |
| Schema | 90+ models covering users, bookings, events, integrations |
| Migrations | Prisma Migrate for schema versioning |
| Seed Data | Development seed script with test users |
| Views | Database views for denormalized read patterns |
| Code Gen | Zod schemas, Kysely types auto-generated from schema |

### 2.6 App Store (`packages/app-store`)

Plugin architecture supporting 60+ third-party integrations:

| Category | Examples |
|----------|---------|
| Calendars | Google Calendar, Outlook, Apple Calendar, CalDAV |
| Video | Daily.co, Google Meet, Zoom, Huddle01, Jitsi |
| Payment | Stripe, PayPal, BTCPay Server, Alby |
| CRM | HubSpot, Salesforce, Close.com, Attio |
| Analytics | Google Analytics 4, Fathom, Plausible |
| Messaging | Discord, Slack, Campfire |
| Automation | Zapier, Make.com |

### 2.7 UI Component Library (`packages/ui`)

Shared, reusable React components for consistent UX:

| Aspect | Details |
|--------|---------|
| Styling | Tailwind CSS with design tokens |
| Components | Buttons, forms, modals, calendars, data tables |
| Accessibility | ARIA patterns, keyboard navigation |
| Theming | Light/dark mode support |

## 3. Data Flow

### 3.1 Booking Creation Flow

```
Guest visits booking page
        |
        v
  Load Event Type & Host Availability (tRPC: publicViewer)
        |
        v
  Calculate Available Slots (busy time aggregation from all calendars)
        |
        v
  Guest selects time slot + fills booking form
        |
        v
  Create Booking (tRPC: bookings.create)
        |
        +--> Validate against availability
        +--> Check for conflicts across connected calendars
        +--> Process payment (if required)
        +--> Create calendar event on host's calendar
        +--> Create video conference link (Daily.co / Zoom / etc.)
        +--> Send confirmation emails (host + guest)
        +--> Fire webhooks to subscribed endpoints
        +--> Store booking in PostgreSQL
        |
        v
  Booking confirmed, confirmation page displayed
```

### 3.2 Calendar Sync Flow

```
  Host connects calendar (OAuth flow)
        |
        v
  Store encrypted credentials in DB
        |
        v
  Periodic sync / On-demand check
        |
        +--> Fetch events from external calendar API
        +--> Update CalendarCache for fast lookups
        +--> Calculate busy times for slot availability
        |
        v
  Availability reflects across all connected calendars
```

## 4. Authentication Architecture

| Method | Used By | Implementation |
|--------|---------|---------------|
| Session-based (NextAuth.js) | Web app users | Cookie + JWT, supports email/password, OAuth providers |
| API Key | API v2 consumers | Bearer token in Authorization header |
| JWT | Platform OAuth clients | Short-lived access tokens with refresh |
| OAuth2 | Third-party app connections | Per-provider OAuth flows (Google, Outlook, etc.) |

## 5. Deployment Architecture

### Docker Compose (Default Self-Host)

```
  +-------------------------------------------+
  |            Docker Host                     |
  |                                            |
  |  +-------------+  +-------------------+   |
  |  |  PostgreSQL  |  |     Redis         |   |
  |  |  :5432       |  |     :6379         |   |
  |  +------+------+  +--------+----------+   |
  |         |                   |              |
  |  +------+-------------------+----------+   |
  |  |         Cal.diy Web (:3000)         |   |
  |  |         Next.js + tRPC              |   |
  |  +------------------------------------+   |
  |                                            |
  |  +------------------------------------+   |
  |  |       Cal.diy API v2 (:80)         |   |
  |  |       NestJS REST API              |   |
  |  +------------------------------------+   |
  +-------------------------------------------+
```

### Environment Variables

Key configuration categories:
- **Database**: `DATABASE_URL`, `DATABASE_DIRECT_URL`
- **Auth**: `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `CALENDSO_ENCRYPTION_KEY`
- **App URLs**: `NEXT_PUBLIC_WEBAPP_URL`, `NEXT_PUBLIC_API_V2_URL`
- **Video**: `DAILY_API_KEY`
- **Email**: SMTP configuration
- **Push Notifications**: VAPID keys

## 6. Security Model

| Layer | Mechanism |
|-------|-----------|
| Transport | HTTPS/TLS termination at reverse proxy |
| Authentication | NextAuth.js sessions, JWT, API keys |
| Authorization | Role-based (USER, ADMIN), permission checks in page.tsx |
| Data Encryption | AES-256 for stored credentials (`CALENDSO_ENCRYPTION_KEY`) |
| Input Validation | Zod schemas on all tRPC procedures |
| CSRF Protection | NextAuth.js built-in CSRF tokens |
| Rate Limiting | Per-endpoint rate limiting on API v2 |
| Content Security | Configurable CSP headers |

## 7. Build & CI Pipeline

```
  Developer pushes code
        |
        v
  Turborepo detects affected packages (dependency graph)
        |
        v
  Parallel execution:
    +-- Type checking (TypeScript strict mode)
    +-- Linting (Biome)
    +-- Unit tests (Vitest)
    +-- E2E tests (Playwright)
        |
        v
  Build artifacts (Next.js static + server bundles)
        |
        v
  Docker image build (multi-stage)
        |
        v
  Deploy
```
