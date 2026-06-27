# Low Level Design (LLD)

Detailed module-level design, API contracts, database schema details, and internal component interactions for Cal.diy.

## Table of Contents

1. [Booking Engine](#1-booking-engine)
2. [Slot Calculation Engine](#2-slot-calculation-engine)
3. [Calendar Integration Layer](#3-calendar-integration-layer)
4. [tRPC Router Architecture](#4-trpc-router-architecture)
5. [Database Schema Details](#5-database-schema-details)
6. [App Store Plugin System](#6-app-store-plugin-system)
7. [Authentication & Authorization](#7-authentication--authorization)
8. [Email & Notification System](#8-email--notification-system)
9. [Embed SDK Architecture](#9-embed-sdk-architecture)
10. [Webhook Delivery System](#10-webhook-delivery-system)
11. [Error Handling Patterns](#11-error-handling-patterns)
12. [Caching Strategy](#12-caching-strategy)

---

## 1. Booking Engine

### Location
`packages/features/bookings/`

### Core Components

```
bookings/
  lib/
    handleNewBooking.ts          -- Main booking creation orchestrator
    handleCancelBooking.ts       -- Cancellation logic
    handleConfirmBooking.ts      -- Confirmation for approval-required bookings
    getLuckyUser.ts              -- Round-robin / weighted host selection
    getBookingResponsesSchema.ts -- Zod validation for booking form
  components/
    BookerComponent.tsx          -- Main booking UI widget
    AvailableTimes.tsx           -- Time slot display
    BookEventForm.tsx            -- Guest information form
```

### Booking Creation Sequence (Internal)

```mermaid
sequenceDiagram
    participant Router as tRPC Router
    participant Handler as handleNewBooking
    participant Validator as Zod Validator
    participant Slots as Slot Engine
    participant CalMgr as Calendar Manager
    participant VidMgr as Video Manager
    participant PayMgr as Payment Manager
    participant Prisma as Prisma Client
    participant Webhooks as Webhook Dispatcher

    Router->>Handler: bookings.create(input)
    Handler->>Validator: Validate booking responses schema
    Validator-->>Handler: Validated input

    Handler->>Slots: Verify slot still available
    Slots-->>Handler: Slot confirmed

    alt Has multiple hosts (Round Robin)
        Handler->>Handler: getLuckyUser() - select host by weight/priority
    end

    Handler->>Prisma: BEGIN transaction
    Handler->>Prisma: INSERT Booking
    Handler->>Prisma: INSERT Attendee records

    alt Payment required
        Handler->>PayMgr: createPayment()
        PayMgr-->>Handler: Payment intent
        Handler->>Prisma: INSERT Payment record
    end

    Handler->>CalMgr: createEvent() on host calendar
    CalMgr-->>Handler: Calendar event ID
    Handler->>Prisma: INSERT BookingReference (calendar)

    Handler->>VidMgr: createMeeting()
    VidMgr-->>Handler: Meeting URL + ID
    Handler->>Prisma: INSERT BookingReference (video)

    Handler->>Prisma: COMMIT transaction

    Handler->>Webhooks: dispatch(BOOKING_CREATED)
    Handler-->>Router: Booking response
```

### Booking States

```mermaid
stateDiagram-v2
    [*] --> PENDING: Guest submits booking
    PENDING --> ACCEPTED: Auto-confirmed or host approves
    PENDING --> REJECTED: Host rejects
    PENDING --> CANCELLED: Guest cancels before confirmation

    ACCEPTED --> CANCELLED: Host or guest cancels
    ACCEPTED --> RESCHEDULED: Guest reschedules

    RESCHEDULED --> ACCEPTED: New time confirmed

    ACCEPTED --> AWAITING_HOST: No-show detection
    AWAITING_HOST --> ACCEPTED: Host marks attended
    AWAITING_HOST --> CANCELLED: Host marks no-show

    CANCELLED --> [*]
    REJECTED --> [*]
```

### Round-Robin Host Selection (`getLuckyUser`)

```
Input: list of eligible hosts with weights + priorities
  |
  v
1. Group hosts by priority level
2. Select highest-priority group
3. Within group:
   a. Check each host's recent booking count
   b. Apply weight multiplier
   c. Calculate weighted fairness score
   d. Select host with lowest score (least recently booked, weight-adjusted)
  |
  v
Output: selected host User
```

---

## 2. Slot Calculation Engine

### Location
`packages/features/slots/`

### Algorithm

```
getSchedule(eventTypeId, dateRange) -> AvailableSlots[]
  |
  v
1. Load EventType configuration (duration, buffer, limits)
2. Load host's Schedule + Availability rules
3. Generate candidate slots from availability windows
  |
  v
4. Subtract busy times:
   a. Existing Cal.diy bookings (DB query)
   b. External calendar events (CalendarCache or live fetch)
   c. Out-of-office entries
   d. Buffer times (before/after events)
  |
  v
5. Apply business rules:
   a. Minimum booking notice (e.g., no bookings < 2 hours from now)
   b. Booking limits per day/week/month
   c. Date range restrictions (rolling window, fixed range)
   d. Slot interval alignment
  |
  v
6. Return available slots with timezone conversion
```

### Schedule Model

```
Schedule
  |-- name: string
  |-- timeZone: string
  |-- Availability[] (one-to-many)
        |-- days: int[] (0=Sun, 1=Mon, ..., 6=Sat)
        |-- startTime: Date (time-only, e.g., 09:00)
        |-- endTime: Date (time-only, e.g., 17:00)
        |-- date: Date? (specific date override)
```

---

## 3. Calendar Integration Layer

### Location
`packages/features/calendars/`, `packages/app-store/*/`

### Interface Contract

Each calendar provider implements:

```typescript
interface CalendarService {
  createEvent(event: CalendarEvent): Promise<NewCalendarEventType>;
  updateEvent(uid: string, event: CalendarEvent): Promise<NewCalendarEventType>;
  deleteEvent(uid: string): Promise<void>;
  getAvailability(dateFrom: string, dateTo: string, selectedCalendars: SelectedCalendar[]): Promise<EventBusyDate[]>;
}
```

### Provider Implementations

| Provider | Package | Auth Method |
|----------|---------|------------|
| Google Calendar | `packages/app-store/googlecalendar` | OAuth 2.0 |
| Outlook/Office365 | `packages/app-store/office365calendar` | OAuth 2.0 (Microsoft Graph) |
| Apple Calendar | `packages/app-store/applecalendar` | App-specific password |
| CalDAV | `packages/app-store/caldavcalendar` | Basic auth / OAuth |
| Exchange 2013/2016 | `packages/app-store/exchange*calendar` | Basic auth / OAuth |

### Calendar Cache (`CalendarCache` model)

```
CalendarCache
  |-- key: string (composite: credentialId + calendar ID)
  |-- value: JSON (cached event data)
  |-- expiresAt: DateTime
  |-- credentialId: int (FK -> Credential)
```

Purpose: Reduces API calls to external calendar providers. TTL-based expiration ensures freshness.

---

## 4. tRPC Router Architecture

### Location
`packages/trpc/server/routers/`

### Router Hierarchy

```
appRouter
  |
  |-- viewer (authenticated user context)
  |     |-- me (profile info)
  |     |-- updateProfile
  |     |-- eventTypes (CRUD)
  |     |-- bookings (list, get, cancel)
  |     |-- availability (schedules)
  |     |-- apps (installed integrations)
  |     |-- webhooks (CRUD)
  |     |-- apiKeys (CRUD)
  |     |-- slots (availability check)
  |     |-- workflows (automation rules)
  |
  |-- publicViewer (no auth required)
  |     |-- event (public event type details)
  |     |-- slots (public slot query)
  |     |-- booking (create, reschedule)
  |     |-- cityTimezones (timezone list)
  |
  |-- loggedInViewer (dashboard context)
        |-- bookings (dashboard booking list)
        |-- integrations (connected apps)
        |-- credentials (manage credentials)
```

### Procedure Pattern

```typescript
// Standard tRPC procedure pattern used throughout
export const createBooking = authedProcedure
  .input(createBookingSchema)    // Zod validation
  .mutation(async ({ input, ctx }) => {
    // ctx.user - authenticated user from session
    // ctx.prisma - Prisma client instance
    // input - validated and typed input
    return handleNewBooking({ ...input, userId: ctx.user.id });
  });
```

### Middleware Chain

```
Request
  --> CSRF check (for mutations)
  --> Session extraction (NextAuth)
  --> Rate limiting
  --> Input validation (Zod)
  --> Procedure handler
  --> Response serialization
```

---

## 5. Database Schema Details

### Core Models (90+ total)

#### User Model
```
User
  id              Int          @id @default(autoincrement())
  email           String       @unique
  username        String?      @unique
  name            String?
  password        UserPassword? (hashed, separate table)
  timeZone        String       @default("America/New_York")
  weekStart       String       @default("Sunday")
  locale          String?      @default("en")
  role            UserPermissionRole @default(USER)
  avatarUrl       String?
  completedOnboarding Boolean  @default(false)
  
  -- Relations --
  eventTypes      EventType[]
  bookings        Booking[]
  credentials     Credential[]
  schedules       Schedule[]
  memberships     Membership[]
  apiKeys         ApiKey[]
  webhooks        Webhook[]
  profiles        Profile[]
```

#### EventType Model
```
EventType
  id              Int          @id @default(autoincrement())
  title           String
  slug            String
  length          Int          (duration in minutes)
  hidden          Boolean      @default(false)
  locations       Json?        (array of location configs)
  schedulingType  SchedulingType? (ROUND_ROBIN, COLLECTIVE, MANAGED)
  requiresConfirmation Boolean @default(false)
  price           Int          @default(0) (in smallest currency unit)
  currency        String       @default("usd")
  minimumBookingNotice Int     @default(120) (minutes)
  beforeEventBuffer Int        @default(0)
  afterEventBuffer  Int        @default(0)
  slotInterval     Int?        (custom interval, defaults to length)
  periodType       PeriodType  @default(UNLIMITED)
  
  userId          Int?         (FK -> User, for personal events)
  teamId          Int?         (FK -> Team, for team events)
  scheduleId      Int?         (FK -> Schedule)
  
  -- Relations --
  bookings        Booking[]
  hosts           Host[]
  webhooks        Webhook[]
  hashedLink      HashedLink?
  customInputs    EventTypeCustomInput[]
```

#### Booking Model
```
Booking
  id              Int          @id @default(autoincrement())
  uid             String       @unique @default(cuid())
  title           String
  startTime       DateTime
  endTime         DateTime
  status          BookingStatus @default(ACCEPTED)
  cancellationReason String?
  rejectionReason String?
  rescheduled     Boolean?
  
  eventTypeId     Int?         (FK -> EventType)
  userId          Int?         (FK -> User, the host)
  
  -- Relations --
  attendees       Attendee[]
  references      BookingReference[]
  payment         Payment[]
  seats           BookingSeat[]
```

### Key Database Indexes

```sql
-- Performance-critical indexes
@@index([eventTypeId])          on Booking
@@index([userId])               on Booking  
@@index([startTime, endTime])   on Booking  -- slot availability queries
@@index([status])               on Booking
@@index([eventTypeId])          on Host
@@index([userId])               on Host
@@index([email])                on User
@@index([username])             on User
```

### Migration Strategy

- Prisma Migrate generates SQL migrations from schema changes
- Development: `yarn workspace @calcom/prisma db-migrate` (may reset data)
- Production: `yarn workspace @calcom/prisma db-deploy` (safe, no data loss)
- Schema location: `packages/prisma/schema.prisma`

---

## 6. App Store Plugin System

### Location
`packages/app-store/`

### App Structure (per integration)

```
packages/app-store/<app-name>/
  |-- _metadata.ts          -- App metadata (name, description, category, logo)
  |-- api/                  -- API route handlers (OAuth callbacks, webhooks)
  |-- lib/                  -- Core integration logic
  |     |-- CalendarService.ts   -- Calendar adapter (if calendar app)
  |     |-- VideoApiAdapter.ts   -- Video adapter (if video app)
  |     |-- PaymentService.ts    -- Payment adapter (if payment app)
  |-- components/           -- React UI components (setup forms, config)
  |-- zod.ts                -- Input validation schemas
  |-- index.ts              -- Exports
```

### Registration Flow

```
1. Developer creates app directory with _metadata.ts
2. Run `yarn app-store:build` -> generates registry files:
   - apps.metadata.generated.ts
   - apps.server.generated.ts
   - apps.browser.generated.tsx
   - apps.keys-schemas.generated.ts
3. App appears in App Store UI
4. User installs -> OAuth flow / API key entry
5. Credential stored (encrypted) in Credential table
6. App active for user's bookings
```

### Credential Encryption

```
Credential.key (JSON field)
  |-- Encrypted with AES-256 using CALENDSO_ENCRYPTION_KEY
  |-- Contains OAuth tokens (access_token, refresh_token, expiry)
  |-- NEVER exposed in API responses or tRPC queries
  |-- Token refresh handled transparently by each provider's service
```

---

## 7. Authentication & Authorization

### NextAuth.js Configuration

```
Location: apps/web/app/api/auth/[...nextauth]/
  |
  |-- Providers:
  |     |-- CredentialsProvider (email + bcrypt password)
  |     |-- Google OAuth (optional)
  |     |-- SAML/SSO (optional)
  |
  |-- Session Strategy: JWT (default) or Database
  |-- Session contents: { user: { id, email, name, role, username } }
  |-- CSRF: Built-in token validation on mutations
```

### Authorization Model

```
UserPermissionRole enum:
  USER    -- Standard user (manage own events, bookings)
  ADMIN   -- System admin (manage all users, system config)

Team-level access:
  Membership.role: MEMBER | ADMIN | OWNER
  
Event-level access:
  EventType.userId  -- Personal event owner
  EventType.teamId  -- Team event (team members can manage)
  Host table        -- Assigned hosts for team events
```

### API v2 Auth Guards

```typescript
// JWT Guard - validates Bearer token
@UseGuards(JwtAuthGuard)

// API Key Guard - validates X-Cal-Api-Key header
@UseGuards(ApiKeyGuard)

// Combined - accepts either method
@UseGuards(ApiKeyOrJwtAuthGuard)
```

---

## 8. Email & Notification System

### Location
`packages/emails/`

### Email Templates

```
packages/emails/
  |-- templates/
  |     |-- BookingConfirmation.tsx    -- React Email template
  |     |-- BookingCancellation.tsx
  |     |-- BookingRescheduled.tsx
  |     |-- OrganizerRequestEmail.tsx
  |     |-- AttendeeScheduledEmail.tsx
  |     |-- ForgotPasswordEmail.tsx
  |-- lib/
        |-- sendEmail.ts              -- SMTP transport
```

### Notification Flow

```
Booking Event (create/cancel/reschedule)
  |
  v
Email Service
  |-- Render React Email template to HTML
  |-- Send via SMTP (nodemailer)
  |-- To: host email, attendee emails
  |
  v
Push Notification Service (if enabled)
  |-- Web Push via VAPID keys
  |-- NotificationsSubscriptions table tracks subscriptions
```

---

## 9. Embed SDK Architecture

### Location
`packages/embeds/`

### Components

```
packages/embeds/
  |-- embed-core/       -- Core embed JavaScript library
  |     |-- embed.ts    -- Main embed class
  |     |-- ModalBox    -- Popup modal booking widget
  |     |-- InlineEmbed -- Inline iframe booking widget
  |
  |-- embed-snippet/    -- Lightweight loader script
  |-- embed-react/      -- React wrapper component
```

### Embed Modes

| Mode | Description | Implementation |
|------|------------|---------------|
| Inline | Embedded directly in page | `<div>` with iframe |
| Popup | Modal overlay | Floating iframe with backdrop |
| Element Click | Opens on element click | Event listener + popup |

### Communication

```
Host Page <--postMessage--> Cal.diy iframe
  |
  |-- Theme/styling overrides
  |-- Booking completion callbacks
  |-- Resize events
  |-- Route change notifications
```

---

## 10. Webhook Delivery System

### Location
`packages/features/webhooks/`

### Webhook Events

| Event | Trigger |
|-------|---------|
| `BOOKING_CREATED` | New booking confirmed |
| `BOOKING_RESCHEDULED` | Booking time changed |
| `BOOKING_CANCELLED` | Booking cancelled |
| `BOOKING_REJECTED` | Booking request rejected |
| `BOOKING_REQUESTED` | Booking pending approval |
| `BOOKING_PAYMENT_INITIATED` | Payment started |
| `MEETING_ENDED` | Video meeting ended |
| `RECORDING_READY` | Meeting recording available |

### Delivery Pattern

```
Event occurs
  |
  v
Build webhook payload (JSON)
  |
  v
Query subscribed webhooks (Webhook table, filtered by event + user/team)
  |
  v
For each subscriber:
  |-- POST payload to subscriber URL
  |-- Include signature header (HMAC-SHA256)
  |-- Retry on failure (WebhookScheduledTriggers table)
  |-- Log delivery status
```

---

## 11. Error Handling Patterns

### Error Classes

| Context | Error Class | Example |
|---------|------------|---------|
| tRPC routers | `TRPCError` | `throw new TRPCError({ code: "NOT_FOUND", message: "Event type not found" })` |
| Services / Utilities | `ErrorWithCode` | `throw new ErrorWithCode("No available slots", "NO_AVAILABLE_SLOTS")` |
| API v2 | NestJS `HttpException` | `throw new NotFoundException("Booking not found")` |

### Error Response Format

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "The requested booking does not exist",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

---

## 12. Caching Strategy

### Redis Cache

| Use Case | Key Pattern | TTL |
|----------|------------|-----|
| Slot availability | `slots:{eventTypeId}:{date}` | 5 minutes |
| Calendar busy times | `calendar:{credentialId}:{dateRange}` | Configurable |
| Rate limiting | `ratelimit:{ip}:{endpoint}` | Per-window |
| Session data | `session:{sessionId}` | Session lifetime |

### CalendarCache (Database)

```
CalendarCache table
  |-- Stores serialized calendar event data
  |-- TTL-based expiration (expiresAt column)
  |-- Reduces external API calls for busy time checks
  |-- Invalidated on credential update or manual refresh
```

### Turborepo Build Cache

```
.turbo/ directory
  |-- Remote caching supported (Vercel Remote Cache)
  |-- Task-level caching based on file hashes
  |-- Significantly speeds up CI/CD builds
  |-- Cache key: task name + input file hashes + env vars
```
