# Cal.diy Reverse Engineering Prompts for Devin

These prompts are designed to be used sequentially in your work Devin AI platform to recreate the Cal.diy scheduling application. Each prompt builds on the previous one. Use them in order.

---

## Prompt 1: Project Scaffolding & Monorepo Setup

```
Create a Yarn 4 + Turborepo monorepo for a scheduling platform called "Cal.diy" (a self-hosted, MIT-licensed, open-source scheduling platform like Calendly).

Tech stack:
- Node.js >= 18, Yarn 4 (packageManager: yarn@4.12.0)
- Turborepo for build orchestration
- TypeScript 5.9+ (strict mode)
- Biome for linting/formatting (NOT ESLint)
- Husky + lint-staged for pre-commit hooks
- Vitest for unit testing, Playwright for E2E

Monorepo structure with these workspaces:
  "apps/*"           - Applications
  "apps/api/*"       - API apps
  "packages/*"       - Shared packages
  "packages/embeds/*"
  "packages/features/*"
  "packages/app-store"
  "packages/app-store/*"
  "packages/platform/*"

Create these apps:
1. apps/web/          - Main Next.js 13+ app (App Router) with Turbopack
2. apps/api/v2/       - NestJS-based REST API v2

Create these packages:
1. packages/prisma/    - Prisma ORM (PostgreSQL), schema + migrations
2. packages/trpc/      - tRPC API layer (type-safe RPC)
3. packages/ui/        - Shared React UI components (Tailwind CSS)
4. packages/features/  - Feature-specific business logic
5. packages/app-store/ - Third-party calendar/video/CRM integrations
6. packages/lib/       - Shared utilities
7. packages/i18n/      - Internationalization (next-i18next)
8. packages/emails/    - Email templates and services
9. packages/embeds/    - Embeddable booking widgets (embed-core, embed-react, embed-snippet)
10. packages/config/   - Shared config
11. packages/tsconfig/ - Shared TypeScript configs
12. packages/types/    - Shared type definitions
13. packages/dayjs/    - Dayjs configuration with timezone plugins
14. packages/sms/      - SMS notification service

Root package.json scripts should include:
- "dev": "turbo run dev --filter=\"@calcom/web\""
- "build": "turbo run build --filter=@calcom/web..."
- "dx": "turbo run dx"  (quick-start with Docker Compose for local Postgres)
- "test": "TZ=UTC vitest run"
- "type-check:ci": "turbo run type-check:ci --log-prefix=none"
- "lint:fix": "turbo lint:fix"
- "format": "biome format --write ."
- "db-studio": "yarn prisma studio"
- "postinstall": "husky install && turbo run post-install"
- "prisma": "yarn workspace @calcom/prisma prisma"

Create a turbo.json with proper task dependencies:
- build depends on ^build
- type-check depends on @calcom/trpc#build
- dev depends on env-check tasks
- prisma post-install generates the client

Create these config files:
- biome.json for linting/formatting
- .husky/pre-commit running lint-staged
- vitest.config.mts and vitest.workspace.ts
- playwright.config.ts

Create .env.example with these key variables:
- DATABASE_URL (postgresql://postgres:@localhost:5450/calendso)
- NEXT_PUBLIC_WEBAPP_URL (http://localhost:3000)
- NEXTAUTH_URL, NEXTAUTH_SECRET
- CALENDSO_ENCRYPTION_KEY (32 bytes for AES256)
- EMAIL_* settings
- NEXT_PUBLIC_WEBSITE_URL
```

---

## Prompt 2: Database Schema (Prisma)

```
In the packages/prisma/ package, create a comprehensive Prisma schema for a scheduling platform (packages/prisma/schema.prisma). Use PostgreSQL as the provider.

Configure these generators:
1. prisma-client (with preview feature "views", engineType "client", moduleFormat "cjs")
2. zod-prisma-types (output to ./zod, useMultipleFiles: true)
3. prisma-kysely (output to ../kysely, fileName: types.ts)
4. prisma-enum-generator

Create these core models (100 models total, here are the key ones):

USER MANAGEMENT:
- User: id, name, email, emailVerified, password (via UserPassword relation), bio, avatar, timeZone, weekStart, startTime, endTime, bufferTime, hideBranding, theme, defaultScheduleId, locale, timeFormat, brandColor, darkBrandColor, metadata (Json), identityProvider (enum: CAL/GOOGLE/SAML), role (UserPermissionRole enum: USER/ADMIN), completedOnboarding, twoFactorEnabled, twoFactorSecret, createdDate, allowDynamicBooking, allowSEOIndexing
- UserPassword: userId (unique), hash, createdAt, updatedAt
- Profile: id, uid, userId, username, organizationId, movedFromUserId, createdAt, updatedAt
- Account: provider, providerAccountId, type, access_token, refresh_token, token_type, expires_at, userId
- Session: sessionToken (unique), userId, expires

SCHEDULING:
- EventType: id, title, slug, description, position, locations (Json), length (default 15), offsetStart, hidden, metadata (Json), schedulingType (enum: ROUND_ROBIN/COLLECTIVE/MANAGED), price, currency, slotInterval, minimumBookingNotice, beforeEventBuffer, afterEventBuffer, seatsPerTimeSlot, seatsShowAttendees, seatsShowAvailability, bookingLimits (Json), durationLimits (Json), recurringEvent (Json), requiresConfirmation, requiresBookerEmailVerification, lockTimeZoneToggleOnBookingPage, periodType (enum: UNLIMITED/ROLLING/ROLLING_WINDOW/RANGE), periodStartDate, periodEndDate, periodDays, periodCountCalendarDays, userId, teamId, scheduleId, bookingFields (Json), successRedirectUrl, forwardParamsSuccessRedirect, isInstantEvent, instantMeetingParameters (Json), assignAllTeamMembers, useEventTypeDestinationCalendarEmail, hideCalendarNotes, hideCalendarEventDetails, parentId (self-relation for managed types)
- Host: userId + eventTypeId (composite key), isFixed, priority, weight, scheduleId, groupId
- HostGroup: id (uuid), name, eventTypeId
- Schedule: id, userId, name, timeZone, availability (Availability[])
- Availability: id, userId, scheduleId, eventTypeId, days (Int[]), startTime, endTime, date (specific date override)

BOOKINGS:
- Booking: id, uid (unique), idempotencyKey (unique), title, description, startTime, endTime, location, createdAt, updatedAt, status (BookingStatus: CANCELLED/ACCEPTED/PENDING/AWAITING_HOST), paid, cancellationReason, rejectionReason, rescheduled, fromReschedule, recurringEventId, smsReminderNumber, eventTypeId, userId, metadata (Json), responses (Json), isRecorded, iCalUID, iCalSequence, rating, ratingFeedback, noShowHost, cancelledBy, rescheduledBy
- BookingSeat: id, referenceUid (unique), bookingId, attendeeId, data (Json), metadata (Json)
- Attendee: id, email, name, timeZone, locale, bookingId, noShow
- BookingReference: id, type, uid, meetingId, meetingPassword, meetingUrl, bookingId, externalCalendarId, deleted, credentialId

INTEGRATIONS:
- Credential: id, type, key (Json - encrypted), userId, teamId, appId, invalid, delegatedToId
- DestinationCalendar: id, integration, externalId, primaryEmail, userId, bookingId, eventTypeId, credentialId
- SelectedCalendar: userId, integration, externalId, credentialId
- App: slug (id), dirName, keys (Json), categories (AppCategories[]), createdAt, updatedAt, enabled
- DelegationCredential: id, teamId, workspacePlatformId, domain, serviceAccountKey (Json)

PAYMENTS:
- Payment: id, uid (unique), appId, bookingId, amount, fee, currency, success, refunded, data (Json), externalId (unique), paymentOption (enum: HOLD/ON_BOOKING)

TEAMS:
- Team: id, name, slug, logoUrl, calVideoLogo, appLogo, appIconLogo, bio, hideBranding, isPrivate, hideBookATeamMember, metadata (Json), theme, brandColor, darkBrandColor, parentId (self-relation for orgs), timeFormat, timeZone, weekStart, isOrganization, isPlatform, smsLockState, createdAt
- Membership: id, teamId, userId, role (MembershipRole: MEMBER/ADMIN/OWNER), accepted, disableImpersonation

WEBHOOKS & API:
- Webhook: id, userId, teamId, eventTypeId, subscriberUrl, payloadTemplate, createdAt, active, eventTriggers (WebhookTriggerEvents[]), appId, secret
- ApiKey: id, userId, note, createdAt, expiresAt, lastUsedAt, hashedKey (unique), appId

OTHER:
- CalendarCache: key, value, expiresAt, credentialId
- HashedLink: id, link (unique), eventTypeId
- VerificationToken: id, identifier, token (unique), expires, teamId
- Feature: slug (id), enabled, description, type (FeatureType), stale
- OutOfOfficeEntry: id, userId, toUserId, uuid (unique), start, end, reasonId, notes, createdAt, updatedAt
- TravelSchedule: id, userId, startDate, endDate, timeZone, prevTimeZone, createdAt, updatedAt
- Feedback: id, date, rating, comment, userId
- FilterSegment: id, name, tableIdentifier, activeFilters (Json), sorting (Json), columnVisibility (Json), columnSizing (Json), perPage, userId, teamId, scope (FilterSegmentScope)

Key enums: SchedulingType, PeriodType, BookingStatus, UserPermissionRole, MembershipRole, AppCategories, WebhookTriggerEvents, PaymentOption, IdentityProvider, FeatureType, CreditType, AttributeType, WatchlistType, RoleType, BookingAuditType

Add proper indexes on foreign keys, composite unique constraints where appropriate, and cascading deletes on parent relations.
```

---

## Prompt 3: Authentication & NextAuth Setup

```
Set up authentication for the Cal.diy scheduling platform using NextAuth.js in the Next.js App Router (apps/web/).

Implementation:
1. In packages/features/auth/lib/, create:
   - getServerSession.ts: A custom slimmed-down version of NextAuth's getServerSession that:
     - Uses JWT tokens (getToken from next-auth/jwt)
     - Caches sessions in an LRU cache (lru-cache package, max 1000 entries)
     - Resolves user from Prisma by email with profile and avatar data
     - Returns Session with user { id, name, email, username, role, avatarUrl }
   - getLocale.ts: Extracts locale from session/cookies for i18n

2. Auth API routes in apps/web/pages/api/auth/[...nextauth].ts:
   - Credentials provider (email + password with bcrypt verification)
   - Google OAuth provider (optional, controlled by GOOGLE_LOGIN_ENABLED env var)
   - SAML/SSO provider (optional, using @boxyhq/saml-jackson)
   - JWT strategy (not database sessions)
   - Custom sign-in page at /auth/login
   - Callbacks: jwt (attach user data), session (expose user fields), redirect

3. Auth pages at apps/web/app/(use-page-wrapper)/auth/:
   - Login page with email/password form
   - Signup page at /signup
   - Forgot password flow
   - Two-factor authentication support
   - Error page

4. Middleware for route protection:
   - Protect /settings/*, /event-types/*, /bookings/*, /availability/* routes
   - Redirect unauthenticated users to /auth/login
   - Allow public access to /[user]/[type] (booking pages), /auth/*, /api/*

5. Session types extending NextAuth's types:
   - User: { id: number, name: string, email: string, username: string, role: UserPermissionRole, avatarUrl: string }

Use NEXTAUTH_SECRET and NEXTAUTH_URL from environment variables.
Use CALENDSO_ENCRYPTION_KEY for encrypting credential keys.
```

---

## Prompt 4: tRPC API Layer

```
Set up the tRPC API layer in packages/trpc/ for the Cal.diy scheduling platform.

Structure packages/trpc/server/routers/ with these sub-routers:

1. viewer/ (authenticated user operations):
   - me/ - Get/update current user profile, timezone, avatar, theme, branding
   - bookings/ - List, get, confirm, reject, cancel bookings with filtering by status (upcoming/recurring/past/cancelled/unconfirmed)
   - eventTypes/ - CRUD for event types (create, update, duplicate, delete, reorder)
   - availability/ - Manage schedules (create/update/delete schedules, set availability windows per day)
   - apps/ - List installed apps, manage integration credentials
   - calendars/ - List connected calendars, toggle calendar selection
   - webhook/ - CRUD webhooks with event triggers
   - apiKeys/ - Create/revoke API keys
   - auth/ - Change password, 2FA setup/verify/disable
   - slots/ - Get available time slots for an event type
   - payments/ - List payments, charge cards
   - admin/ - Admin-only: manage users, apps, feature flags
   - ooo/ - Out of office entries
   - travelSchedules/ - Travel schedule management
   - filterSegments/ - Saved filter/view configurations

2. publicViewer/ (unauthenticated operations):
   - event - Get public event type data by username + slug
   - countryCode - Get user's country from IP
   - timezones - List all timezones
   - checkIfUserEmailVerificationRequired - Check verification requirements
   - submitRating - Submit post-booking rating
   - markHostAsNoShow - Report no-show

3. loggedInViewer/ (logged-in but less-privileged operations)

4. features/ (feature-specific routers grouped separately)

Each router should:
- Use Zod for input validation
- Use Prisma select (never include) for queries
- Follow handler pattern: each procedure has a .handler.ts and .schema.ts file
- Use middleware for auth checks
- Use ErrorWithCode for service errors, TRPCError only in routers
- Type-safe end-to-end with inferred types

Key tRPC middleware:
- isAuthed: Ensures user is authenticated
- isAdmin: Ensures user has ADMIN role
- rateLimiter: Rate limiting per user/IP

The _app.ts should merge all routers into the appRouter type.
Create a React Query integration in apps/web/app/_trpc/ for client-side usage.
```

---

## Prompt 5: Core Booking Engine

```
Implement the core booking engine in packages/features/bookings/.

Structure:
packages/features/bookings/
  lib/
    handleNewBooking/       - New booking creation (multi-file module)
    handleCancelBooking/    - Booking cancellation
    handleSeats/           - Seated event handling
    reschedule/            - Rescheduling logic
    handleConfirmation.ts  - Booking confirmation for requires-confirmation events
    handleBookingRequested.ts - Handle pending booking requests
    conflictChecker/       - Check for scheduling conflicts
    EventManager.ts        - Orchestrates calendar event creation/update/deletion across providers
    create-booking.ts      - Core booking creation in database
    create-recurring-booking.ts - Handle recurring booking series
    getBookingFields.ts    - Dynamic booking form field configuration
    getBookingResponsesSchema.ts - Zod schema for booking responses
    getBookingDataSchema.ts - Validate incoming booking data
    getLuckyUser.ts        - Round-robin assignment algorithm
    handlePayment.ts       - Payment processing integration
    checkBookingLimits.ts  - Enforce booking limits per time period
    checkDurationLimits.ts - Enforce duration limits
    doesBookingRequireConfirmation.ts - Confirmation logic
    BookingEmailSmsHandler.ts - Send booking emails & SMS
    handleWebhookTrigger.ts - Fire webhook events
  services/
    BookingAccessService.ts - Authorization checks for booking operations
    BookingDetailsService.ts - Fetch booking details with proper joins
    BookingAttendeesService.ts - Manage booking attendees
  Booker/                  - React booking widget
    components/            - Calendar, time slots, form UI
    hooks/                 - useBookingForm, useAvailableTimeSlots, useBookerLayout, useBookerTime
    config.ts              - Booker layout configuration
  repositories/
  di/                      - Dependency injection setup

handleNewBooking flow:
1. Parse and validate booking data (getBookingData)
2. Load event type from DB (getEventType, getEventTypesFromDB)
3. Load and validate available users (loadUsers, loadAndValidateUsers)
4. Ensure users have availability (ensureAvailableUsers)
5. Check booking limits and duration limits
6. Validate booking time bounds (validateBookingTimeIsNotOutOfBounds)
7. Validate event length (validateEventLength)
8. Check if booker email is blocked (checkIfBookerEmailIsBlocked)
9. Handle custom inputs and booking fields
10. For round-robin: select host using getLuckyUser algorithm (weighted, with priority)
11. Create booking record in database (createBooking)
12. Create calendar events via EventManager
13. Handle payment if required (handlePayment)
14. Send confirmation emails/SMS (BookingEmailSmsHandler)
15. Fire webhooks (handleWebhookTrigger)
16. Schedule no-show triggers
17. Return booking details including video call link

EventManager should:
- Create/update/delete events across multiple connected calendars
- Get video conferencing links (Daily.co, Zoom, Google Meet, etc.)
- Handle destination calendar selection
- Manage booking references for each integration
```

---

## Prompt 6: Availability & Slots System

```
Implement the availability and time slots system in packages/features/availability/ and packages/trpc/server/routers/viewer/slots/.

Availability system:
1. Schedule model: Users can have multiple named schedules with a default
2. Each schedule has Availability records:
   - Regular weekly hours: days[] (0-6), startTime, endTime
   - Date-specific overrides: date, startTime, endTime (override regular hours)
3. Buffer times: beforeEventBuffer, afterEventBuffer on EventType
4. Minimum booking notice: minimumBookingNotice (minutes before event can be booked)
5. Slot interval: custom interval override (15/30/60 min slots vs event duration)
6. Period restrictions: UNLIMITED, ROLLING (X days ahead), ROLLING_WINDOW, RANGE (specific date range)

Slot calculation (packages/trpc/server/routers/viewer/slots/):
1. Input: eventTypeId or username+slug, startTime, endTime, timeZone
2. Process:
   a. Load event type with hosts and their schedules
   b. For each host, compute available time ranges from their schedule
   c. Apply date overrides (replace regular hours for specific dates)
   d. Subtract existing bookings (query Booking table for conflicts)
   e. Subtract calendar busy times (from connected calendars via CalendarService)
   f. Apply buffer times (before/after event)
   g. Apply minimum booking notice
   h. Apply booking limits (max bookings per day/week/month/year)
   i. Apply duration limits
   j. For COLLECTIVE: intersect all hosts' availability
   k. For ROUND_ROBIN: union all hosts' availability
   l. Slice into discrete time slots based on slotInterval or event duration
   m. Check selected slots (temporary reservations)
3. Output: { slots: { [date: string]: { time: string, attendees?: number, bookingUid?: string }[] } }

Availability UI (packages/features/availability/components/):
- Weekly schedule editor with day toggles and time range inputs
- Date-specific override calendar
- Timezone selector
- Preview of available slots

Create the CalendarService in packages/lib/CalendarService.ts:
- Interface for calendar providers (getAvailability, createEvent, updateEvent, deleteEvent)
- Aggregate busy times from all connected calendars
- CalendarCache model for caching busy times with TTL
```

---

## Prompt 7: Event Types Management

```
Implement event type management in packages/features/eventtypes/ and the corresponding UI.

Event type features:
1. Basic settings: title, slug, description, length (duration), locations
2. Location types: In-person, Phone, Video (Daily.co, Zoom, Google Meet, MS Teams), Link, Custom
3. Scheduling types:
   - Individual (default): One host
   - Round Robin: Rotate among team members with weights/priorities
   - Collective: All team members must be available
   - Managed: Template managed by admin, assigned to team members
4. Booking form customization:
   - Default fields: name, email, location, notes
   - Custom fields via form-builder (text, textarea, number, select, multiselect, radio, checkbox, phone, address)
   - Booking fields stored as bookingFields JSON
5. Recurring events: frequency (daily/weekly/monthly), interval, count
6. Seats: seatsPerTimeSlot for group events
7. Advanced settings:
   - Booking limits (per day/week/month/year)
   - Duration limits
   - Requires confirmation
   - Requires booker email verification
   - Buffer times
   - Minimum notice
   - Period restrictions
   - Success redirect URL
   - Hide calendar notes
8. Hashed links: Generate unique shareable links
9. Instant meetings: Walk-in style bookings

tRPC router (packages/trpc/server/routers/viewer/eventTypes/):
- list: Get all event types for user (with team event types)
- get: Get single event type by id
- create: Create new event type with validation
- update: Update event type fields
- delete: Delete event type
- duplicate: Clone an event type

Event type page UI should be at apps/web/app/(use-page-wrapper)/(main-nav)/event-types/
- List view with drag-and-drop reordering
- Edit view with tabbed settings (Event Details, Availability, Limits & Booking Frequency, Advanced, Recurring, Apps)

The form-builder (packages/features/form-builder/) should support:
- Drag-and-drop field ordering
- Field types: text, textarea, number, select, multiselect, radio, checkbox, phone, email, address, boolean
- Required/optional toggle
- Placeholder text
- Field-specific validation rules
```

---

## Prompt 8: UI Component Library

```
Create a comprehensive UI component library in packages/ui/ using React, Tailwind CSS, and Radix UI primitives.

Components to build (in packages/ui/components/):

Layout:
- Shell: Main app layout with sidebar navigation, topbar, and content area
- navigation/: Sidebar nav with collapsible items, mobile drawer
- layout/: Page layouts (SettingsLayout, WizardLayout)

Forms:
- button/: Button variants (primary, secondary, destructive, minimal, icon), sizes (sm, md, lg), loading state
- form/: Form wrapper with react-hook-form integration, TextField, TextArea, Select, Checkbox, RadioGroup, Switch, DatePicker, TimePicker, PhoneInput, ColorPicker, NumberInput, PasswordField, InputField with label/error/description
- editor/: Rich text editor
- file-uploader/: File upload with drag & drop
- image-uploader/: Image upload with crop

Display:
- avatar/: User avatar with fallback initials, sizes, group display
- badge/: Status badges (success, warning, error, info, gray)
- card/: Content cards
- empty-screen/: Empty state illustrations with action buttons
- skeleton/: Loading skeleton placeholders
- tooltip/: Hover tooltips (Radix)
- top-banner/: Dismissible notification banners

Overlay:
- dialog/: Modal dialogs (Radix Dialog) with confirm/cancel variants
- sheet/: Slide-in panels from right/left
- dropdown/: Dropdown menus (Radix DropdownMenu)
- popover/: Popovers (Radix Popover)
- command/: Command palette (cmdk-style)
- toast/: Toast notifications (react-hot-toast or sonner)
- hover-card/: Rich hover previews

Navigation:
- breadcrumb/: Breadcrumb trails
- pagination/: Page navigation
- segmented-control/: Tab-like segmented selector
- scrollable/: Horizontal scrollable container

Data:
- table/: Data table with sorting, filtering, pagination (TanStack Table)
- data-table/: Enhanced data table with column visibility, bulk actions
- list/: List items with actions
- calendar-switch/: Toggle calendar on/off

Specialized:
- icon/: Icon system using SVG sprites (Lucide-based)
- logo/: Cal.diy logo component
- credits/: Credit display
- organization-banner/: Org branding banner
- editable-heading/: Click-to-edit headings
- filter-select/: Filter dropdown with search
- disconnect-calendar-integration/: Calendar disconnect UI

All components should:
- Support dark mode (Tailwind dark: variants)
- Use CSS variables for theming (--cal-brand, etc.)
- Export from individual paths (e.g., @calcom/ui/components/button)
- NOT use barrel exports from index.ts
- Use forwardRef for DOM element components
- Include proper TypeScript types
```

---

## Prompt 9: App Store / Integrations Framework

```
Create the app store / integrations framework in packages/app-store/.

Architecture:
- Each integration is a directory under packages/app-store/<app-name>/
- Each app directory contains:
  - _metadata.ts: App metadata (name, slug, type, category, description, logo, publisher, url, etc.)
  - config.json: Static configuration
  - api/: API route handlers (add, callback for OAuth)
  - lib/: App-specific business logic
  - components/: React components (settings UI, event type config)
  - pages/: Full pages (setup wizard)
  - static/: Static assets (icon.svg)
  - package.json: App-specific dependencies (workspace:*)
  - zod.ts: Validation schemas for app keys

- App Store CLI (packages/app-store-cli/): Generates registry files:
  - apps.metadata.generated.ts: All app metadata
  - apps.server.generated.ts: Server-side app imports
  - apps.browser.generated.tsx: Client-side app components
  - apps.keys-schemas.generated.ts: Zod schemas for app credentials
  - calendar.services.generated.ts: Calendar service factory
  - Never edit *.generated.ts files directly

App categories (AppCategories enum):
- calendar: Google Calendar, Outlook/Office365, Apple Calendar, CalDAV, Exchange, Lark, Feishu, ICS Feed
- video: Daily.co (default), Zoom, Google Meet, MS Teams, Jitsi, Huddle01, Webex, Campfire, Around, etc.
- crm: Salesforce, HubSpot, Close.com, Pipedrive, Attio, Zoho CRM, Zoho Bigin
- payment: Stripe, PayPal, BTCPay Server, HitPay, Alby
- messaging: Slack, Discord, Telegram, WhatsApp, Signal
- analytics: Google Analytics, Fathom, Matomo, Plausible, PostHog, Umami
- automation: Zapier, Make, n8n, Pipedream
- other: Giphy, Cal Video Settings, Autocheckin, etc.

Calendar integration interface (CalendarService):
- getAvailability(dateFrom, dateTo, selectedCalendars): Promise<EventBusyDate[]>
- createEvent(calEvent): Promise<NewCalendarEventType>
- updateEvent(uid, calEvent, externalCalendarId): Promise<Event>
- deleteEvent(uid, calEvent, externalCalendarId): Promise<void>
- listCalendars(selectedCalendars): Promise<IntegrationCalendar[]>

Video conferencing interface:
- createMeeting(calEvent): Promise<VideoCallData>
- updateMeeting(bookingRef, calEvent): Promise<VideoCallData>
- deleteMeeting(uid): Promise<void>
- getAvailableRooms?(): Promise<Room[]>

OAuth flow for integrations:
1. User clicks "Connect" on app page
2. Redirect to provider's OAuth consent screen (api/add handler)
3. Provider redirects back with auth code (api/callback handler)
4. Exchange code for tokens, store encrypted in Credential model
5. Credential.key stores encrypted JSON with access_token, refresh_token, etc.

Default video provider: Daily.co (dailyvideo app)
- Auto-creates a Daily.co room for each booking
- Room URL becomes the booking location

Build 3-4 example integrations:
1. Google Calendar (OAuth2, calendar category)
2. Daily.co Video (API key, video category)
3. Stripe Payments (OAuth + webhook, payment category)
4. Zoom Video (OAuth2, video category)
```

---

## Prompt 10: Booking Pages (Public-Facing UI)

```
Implement the public-facing booking pages - these are the pages where external users book time with Cal.diy users.

Routes in apps/web/app/(booking-page-wrapper)/:
1. /[user]/ - User's public profile page listing their event types
2. /[user]/[type]/ - Booking page for specific event type
3. /[user]/[type]/embed - Embeddable version
4. /booking/[uid]/ - Booking detail/confirmation page
5. /booking-successful/[uid]/ - Success page after booking
6. /d/[link]/ - Hashed link booking (anonymous shareable link)
7. /d/[link]/[slug]/ - Hashed link with specific event

Booker Component (packages/features/bookings/Booker/):
The main booking widget with multiple layout options:
- MONTH_VIEW: Full calendar month view with time slots on the side
- WEEK_VIEW: Week calendar view
- COLUMN_VIEW: Compact single-column layout

Booker flow:
1. Display event type info (title, description, duration, locations)
2. Show calendar with available dates (highlighted)
3. User selects a date -> show available time slots for that date
4. User selects a time slot -> show booking form
5. Booking form collects: name, email, notes, custom fields, location choice
6. Optional: guests (additional attendees), reschedule reason
7. Submit -> handleNewBooking -> confirmation page

Key hooks:
- useAvailableTimeSlots: Fetches slots from tRPC, handles timezone conversion
- useBookingForm: React Hook Form setup with dynamic fields from bookingFields
- useBookerLayout: Manages which layout view to show
- useBookerTime: Selected date/time state management
- useInitialFormValues: Pre-populate form from URL params or reschedule data

Booking success page shows:
- Booking confirmation details (what, when, where, who)
- Add to calendar links (Google Calendar, Outlook, Apple Calendar, ICS download)
- Option to cancel or reschedule
- Rating widget (if enabled)

Embed system (packages/embeds/):
- embed-core: Vanilla JS embed (iframe-based)
- embed-react: React component wrapper
- embed-snippet: Lightweight loader script
- Support inline, popup-modal, and floating-button embed modes
- PostMessage-based communication between host page and iframe
- Theme customization (brandColor, custom CSS)
```

---

## Prompt 11: Settings Pages & User Dashboard

```
Implement the authenticated user dashboard and settings pages.

Dashboard routes in apps/web/app/(use-page-wrapper)/(main-nav)/:
- /event-types/ - List all event types with create/edit/delete/reorder
- /bookings/[status]/ - Bookings list filtered by: upcoming, recurring, past, cancelled, unconfirmed
- /booking/[uid]/ - Individual booking detail
- /availability/ - Manage availability schedules
- /members/ - Team member management (if team context)

Settings routes in apps/web/app/(use-page-wrapper)/settings/:
- /(settings-layout)/my-account/ - Profile, general settings, calendars, conferencing, password, appearance
  - Profile: name, username, bio, avatar upload
  - General: timezone, time format (12/24h), week start day, language
  - Calendars: Connect calendars, select which to check for conflicts, set destination calendar
  - Conferencing: Default video app selection
  - Password: Change password, 2FA setup
  - Appearance: Theme (light/dark/system), brand colors, hide branding
- /(settings-layout)/security/ - Two-factor auth, active sessions, password
- /(settings-layout)/developer/ - API keys, webhooks
  - API keys: Create/revoke API keys with notes and expiry
  - Webhooks: Create webhooks with URL, events to trigger, secret, payload template
- /(admin-layout)/admin/ - Admin panel (for ADMIN role users)
  - Users management
  - Apps management (enable/disable integrations)
  - Feature flags

Other authenticated routes:
- /onboarding/ - New user onboarding wizard (set timezone, connect calendar, create first event type)
- /getting-started/ - Getting started guide
- /apps/ - App store browse/install
- /video/ - In-app video call room (using Daily.co)
- /payment/ - Payment pages (Stripe checkout)

Shell component (main layout):
- Collapsible sidebar with navigation items: Event Types, Bookings, Availability, Apps, Settings
- Top bar with user avatar dropdown (profile, settings, sign out)
- Mobile-responsive with hamburger menu
- Support for team/org context switching
```

---

## Prompt 12: Email System

```
Implement the email notification system in packages/emails/.

Email service architecture:
- email-manager.ts: Central email dispatcher that routes to appropriate templates
- Templates use React Email (@react-email/components) for rendering
- Support for multiple email providers: SMTP (default), SendGrid
- Configuration via EMAIL_SERVER_HOST, EMAIL_SERVER_PORT, EMAIL_SERVER_USER, EMAIL_SERVER_PASSWORD, EMAIL_FROM

Email templates (packages/emails/templates/):
1. Booking-related:
   - booking-confirmation: Sent to attendee + organizer after successful booking
   - booking-cancelled: Sent when booking is cancelled (by either party)
   - booking-rescheduled: Sent when booking is rescheduled
   - booking-requested: Sent when booking requires confirmation (pending)
   - booking-declined: Sent when organizer declines pending booking
   - booking-reminder: Pre-event reminder
   - booking-no-show: No-show notification

2. Auth-related:
   - verify-email: Email verification link
   - forgot-password: Password reset link
   - account-verify-email: New account verification

3. Team-related:
   - team-invite: Invite to join team

4. Each template includes:
   - .ics calendar attachment (for booking emails)
   - Organizer and attendee details
   - Event type info (title, duration, location)
   - Booking link for managing the booking
   - Custom notes/responses
   - Branded header/footer

Email service files:
- auth-email-service.ts
- billing-email-service.ts
- integration-email-service.ts
- organization-email-service.ts
- workflow-email-service.ts
- recording-email-service.ts
- daily-video-emails.ts (video recording notifications)
- oauth-email-service.ts

For development, integrate with Mailhog for local email testing:
- docker run -d -p 8025:8025 -p 1025:1025 mailhog/mailhog
- View emails at http://localhost:8025
```

---

## Prompt 13: Docker & Deployment Configuration

```
Set up Docker and deployment configuration for the Cal.diy scheduling platform.

Dockerfile (multi-stage build):
Stage 1 (builder): Node 20
  - Copy package files, install dependencies
  - Build tRPC, embed-core, copy app-store static files
  - Build the Next.js web app
  - Remove caches to reduce image size

Stage 2 (builder-two): Node 20
  - Copy built artifacts
  - Handle NEXT_PUBLIC_WEBAPP_URL placeholder replacement (for runtime URL changes)
  - Set NODE_ENV=production

Stage 3 (runner): Node 20
  - Install netcat + wget for health checks
  - Copy from builder-two
  - Expose port 3000
  - Health check: wget --spider http://localhost:3000
  - Entrypoint: scripts/start.sh

docker-compose.yml services:
1. database: PostgreSQL container
   - Volume: database-data
   - Credentials: POSTGRES_USER/PASSWORD/DB from env

2. redis: Redis for caching and rate limiting
   - Volume: redis-data
   - Port: 6379

3. calcom: Main web application
   - Build from Dockerfile
   - Port: 3000
   - Depends on: database
   - env_file: .env
   - Build args for NEXT_PUBLIC_* variables

4. calcom-api: API v2 (NestJS)
   - Build from apps/api/v2/Dockerfile
   - Port: configurable (API_PORT, default 80)
   - Depends on: database, redis

5. studio: Prisma Studio (optional, for DB inspection)
   - Port: 5555
   - Depends on: database

scripts/:
- start.sh: Entry point that runs migrations then starts the app
- replace-placeholder.sh: Replaces build-time URL placeholder with runtime URL
- wait-for-it.sh: Wait for database to be ready before starting

Procfile for Heroku/Railway:
  web: npx turbo run @calcom/web#start

Quick start command (yarn dx):
- Starts local Postgres via docker compose
- Runs database migrations
- Seeds the database with test users
- Starts the dev server

Default seed users:
  - free@example.com / free (Free user)
  - pro@example.com / pro (Pro user)
  - trial@example.com / trial (Trial user)
  - admin@example.com / ADMINadmin2022! (Admin user)
```

---

## Prompt 14: API v2 (NestJS REST API)

```
Implement the REST API v2 in apps/api/v2/ using NestJS framework.

Structure:
apps/api/v2/
  src/
    main.ts           - Bootstrap NestJS app
    app.module.ts     - Root module
    app.controller.ts - Health check endpoint
    config/           - Configuration module
    modules/          - Feature modules (NestJS modules)
    middleware/        - Request middleware
    filters/          - Exception filters
    lib/              - Shared utilities
    swagger/          - OpenAPI/Swagger documentation
    platform/         - Platform-specific endpoints

API modules (apps/api/v2/src/modules/):
1. auth/        - JWT authentication, API key auth, OAuth2 for platform
2. users/       - User CRUD operations
3. event-types/ - Event type management
4. bookings/    - Booking creation, listing, cancellation
5. slots/       - Available slots query
6. calendars/   - Calendar connections and management
7. schedules/   - Availability schedule management (mapped as "availability" in API)
8. teams/       - Team management
9. memberships/ - Team membership management
10. webhooks/   - Webhook CRUD
11. conferencing/ - Video conferencing integrations
12. apps/       - App store management
13. credentials/ - Credential management
14. organizations/ - Organization management
15. ooo/        - Out of office
16. selected-calendars/ - Calendar selection
17. destination-calendars/ - Destination calendar config
18. profiles/   - User profiles
19. stripe/     - Stripe integration endpoints
20. tokens/     - Token management
21. prisma/     - Prisma service (database access)
22. redis/      - Redis service (caching)
23. kysely/     - Kysely query builder service

Each module follows NestJS conventions:
- module.ts: Module definition
- controller.ts: HTTP endpoint definitions with decorators
- service.ts: Business logic
- dto/: Request/Response DTOs with class-validator decorators
- guard/: Auth guards (API key, JWT, OAuth)

API authentication supports:
1. Bearer token (JWT) from NextAuth
2. API key via cal-api-key header or apiKey query param
3. OAuth2 (for platform/third-party integrations)

OpenAPI/Swagger docs at /api/v2/docs

Rate limiting:
- Configurable per auth type (API key, access token, OAuth client)
- Using @nestjs/throttler or custom implementation
- Env vars: RATE_LIMIT_DEFAULT_TTL_MS, RATE_LIMIT_DEFAULT_LIMIT, etc.

Important: When importing from @calcom/features or @calcom/trpc, re-export from packages/platform/libraries/index.ts and import from @calcom/platform-libraries (the API v2 tsconfig doesn't have path mappings for those packages).
```

---

## Prompt 15: Internationalization (i18n)

```
Set up internationalization in packages/i18n/ for the Cal.diy scheduling platform.

Implementation:
1. Use next-i18next for the Next.js app
2. Translation files in packages/i18n/locales/<lang>/common.json
3. Primary language: English (en)
4. Support for 30+ languages

i18n configuration:
- Default locale: "en"
- Fallback locale: "en"
- Namespace: "common" (single namespace for simplicity)
- Load translations server-side for SSR

Key areas requiring translations:
- UI labels (buttons, form fields, navigation)
- Email templates
- Booking page content
- Error messages
- Settings page labels
- Onboarding wizard text

Translation loading:
- Server components: Use loadTranslations() from @calcom/i18n/server
- Client components: Use useTranslation() hook via AppRouterI18nProvider

In the root layout (apps/web/app/layout.tsx):
- Detect locale from session user preferences or browser Accept-Language
- Wrap app in AppRouterI18nProvider
- Set HTML dir attribute based on locale (for RTL support)

Rules:
- ALL user-facing strings must go through translation
- Add new translations to packages/i18n/locales/en/common.json
- Use interpolation for dynamic values: t("booking_with_user", { user: name })
- Use pluralization: t("booking_count", { count: n })
```

---

## How to Use These Prompts

1. **Start with Prompt 1** to scaffold the monorepo
2. **Run Prompt 2** to set up the database schema
3. **Work through Prompts 3-8** for core features (auth, API, bookings, availability, event types, UI)
4. **Use Prompts 9-12** for integrations, booking pages, settings, and emails
5. **Use Prompts 13-15** for deployment, API v2, and i18n

Each prompt can be given to Devin as a standalone task. The prompts are designed to be self-contained but build upon each other.

### Tips for Using with Devin:
- Give one prompt at a time and verify the output before moving to the next
- If a prompt is too large for Devin, split it into sub-tasks (e.g., "do the database models only" then "do the tRPC routers")
- Reference the GitHub source (https://github.com/rseshi1/cal.diy) when Devin needs to look up specific implementation details
- After each prompt, commit the changes before proceeding to the next

### Key Technical Decisions to Preserve:
- **Yarn 4 workspaces** (not npm/pnpm)
- **Turborepo** for build orchestration
- **Biome** for linting (not ESLint)
- **Prisma select** over include (security)
- **tRPC** for type-safe internal APIs
- **NestJS** for external REST API v2
- **Tailwind CSS** for styling
- **Radix UI** for accessible primitives
- **Daily.co** as default video provider
- **NextAuth.js** with JWT strategy
- **React Email** for email templates
- **Vitest** for unit tests, **Playwright** for E2E
