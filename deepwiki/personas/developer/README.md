# Developer Persona Wiki

A comprehensive guide for developers contributing to, extending, or integrating with Cal.diy.

## Table of Contents

1. [Quick Start](#1-quick-start)
2. [Development Environment](#2-development-environment)
3. [Monorepo Navigation](#3-monorepo-navigation)
4. [Coding Patterns & Conventions](#4-coding-patterns--conventions)
5. [Working with tRPC](#5-working-with-trpc)
6. [Working with Prisma](#6-working-with-prisma)
7. [Building Integrations (App Store)](#7-building-integrations-app-store)
8. [UI Component Development](#8-ui-component-development)
9. [Testing Strategy](#9-testing-strategy)
10. [Debugging Guide](#10-debugging-guide)
11. [Deployment & Docker](#11-deployment--docker)
12. [Common Pitfalls](#12-common-pitfalls)

---

## 1. Quick Start

### Prerequisites

| Tool | Minimum Version |
|------|----------------|
| Node.js | >= 18.x |
| PostgreSQL | >= 13.x |
| Yarn | Latest (via corepack) |
| Docker | Latest (for `yarn dx` quick start) |

### Fastest Setup (Docker)

```bash
git clone https://github.com/rseshi1/cal.diy.git
cd cal.diy
cp .env.example .env

# Generate secrets
openssl rand -base64 32  # -> NEXTAUTH_SECRET in .env
openssl rand -base64 24  # -> CALENDSO_ENCRYPTION_KEY in .env

# Start everything (DB + app + seed data)
yarn dx
```

Access at `http://localhost:3000`. Default credentials:

| Email | Password |
|-------|----------|
| `pro@example.com` | `pro` |
| `free@example.com` | `free` |
| `admin@example.com` | `ADMINadmin2022!` |

### Manual Setup (No Docker)

```bash
yarn install
cp .env.example .env
# Edit .env with your PostgreSQL DATABASE_URL

yarn workspace @calcom/prisma db-migrate   # Run migrations
yarn workspace @calcom/prisma db-seed      # Seed test data
yarn dev                                    # Start dev server
```

---

## 2. Development Environment

### Key Commands

```bash
# Development
yarn dev                        # Start Next.js dev server (hot reload)
yarn dev:api                    # Start web + API v2
yarn db-studio                  # Prisma Studio (DB browser at :5555)

# Quality Checks
yarn type-check:ci --force      # Full TypeScript type check (REQUIRED before push)
yarn biome check --write .      # Lint + format with Biome
TZ=UTC yarn test                # Run unit tests (Vitest)
yarn e2e                        # Run E2E tests (Playwright)

# Database
yarn prisma generate            # Regenerate Prisma Client after schema changes
yarn workspace @calcom/prisma db-migrate  # Create + apply migration
yarn workspace @calcom/prisma db-seed     # Seed development data

# App Store
yarn app-store:build            # Rebuild app store generated files
yarn create-app                 # Scaffold new integration
```

### Environment Variables

Key variables in `.env`:

```bash
DATABASE_URL="postgresql://postgres:@localhost:5450/calendso"
NEXTAUTH_SECRET="<generated>"           # openssl rand -base64 32
CALENDSO_ENCRYPTION_KEY="<generated>"   # openssl rand -base64 24
NEXT_PUBLIC_WEBAPP_URL="http://localhost:3000"
NEXTAUTH_URL="http://localhost:3000"
```

### IDE Setup

**VS Code** (recommended):
- Workspace settings in `.vscode/`
- Biome extension for inline linting
- Prisma extension for schema highlighting
- Tailwind CSS IntelliSense

---

## 3. Monorepo Navigation

### Where Things Live

```
apps/web/                    -- Main Next.js app
  app/                       -- App Router pages
    (use-page-wrapper)/      -- Pages using standard layout
      event-types/           -- Event type management
      bookings/              -- Booking management
      availability/          -- Schedule settings
      settings/              -- User settings
      apps/                  -- App store UI
    api/                     -- API routes (tRPC handler, auth, webhooks)
  modules/                   -- Page-specific view components

apps/api/v2/                 -- NestJS REST API
  src/
    modules/                 -- Feature modules (NestJS pattern)
    platform/                -- Platform-specific endpoints

packages/trpc/               -- tRPC API definitions
  server/routers/
    viewer/                  -- Authenticated user routers
    publicViewer/            -- Public routers (no auth)
    loggedInViewer/          -- Dashboard routers

packages/features/           -- Domain logic modules
  bookings/                  -- Booking creation, cancellation
  availability/              -- Schedule management
  slots/                     -- Available time calculation
  calendars/                 -- Calendar sync
  eventtypes/                -- Event type CRUD
  apps/                      -- App store logic
  auth/                      -- Authentication helpers
  embed/                     -- Embed widget logic
  webhooks/                  -- Webhook management
  notifications/             -- Push notifications
  credits/                   -- Usage credits
  ooo/                       -- Out-of-office

packages/prisma/             -- Database
  schema.prisma              -- THE source of truth for DB schema
  migrations/                -- SQL migration files
  seed.ts                    -- Development seed script

packages/ui/                 -- Shared React components
packages/lib/                -- Shared utilities
packages/app-store/          -- Integration plugins (60+)
packages/emails/             -- Email templates (React Email)
packages/i18n/               -- Translation files
packages/embeds/             -- Embed SDK
```

### Package Dependency Rules

```
apps/web    --> packages/trpc, packages/ui, packages/features, packages/i18n
apps/api/v2 --> packages/platform (re-exports from features/trpc)
packages/trpc     --> packages/features, packages/prisma, packages/lib
packages/features --> packages/prisma, packages/app-store, packages/lib
packages/app-store --> packages/lib, packages/prisma
```

---

## 4. Coding Patterns & Conventions

### TypeScript

```typescript
// Use type imports
import type { User } from "@prisma/client";
import type { TRPCContext } from "@calcom/trpc";

// Use direct imports, not barrel exports
import { Button } from "@calcom/ui/components/button";
// NOT: import { Button } from "@calcom/ui";

// Use early returns
async function getBooking(id: number) {
  const booking = await prisma.booking.findFirst({ where: { id }, select: { id: true, title: true } });
  if (!booking) return null;
  return booking;
}

// Never use `as any`
```

### Prisma Queries

```typescript
// ALWAYS use `select` (never `include` for sensitive data)
const user = await prisma.user.findFirst({
  where: { id: userId },
  select: {
    id: true,
    name: true,
    email: true,
    // NEVER select credential.key
  },
});
```

### Error Handling

```typescript
// In tRPC routers -> TRPCError
throw new TRPCError({
  code: "NOT_FOUND",
  message: `Booking ${bookingId} not found for user ${userId}`,
});

// In services/utilities -> ErrorWithCode
throw new ErrorWithCode(
  `Unable to create booking: no available slots for ${date}`,
  "NO_AVAILABLE_SLOTS"
);
```

### Commits

Follow conventional commits:
```
feat(bookings): add reschedule confirmation email
fix(slots): correct timezone offset in availability calc
refactor(auth): extract session validation to shared util
docs(api): update webhook event documentation
```

---

## 5. Working with tRPC

### Adding a New Procedure

1. Define the input schema (Zod):
```typescript
// packages/trpc/server/routers/viewer/myFeature.schema.ts
import { z } from "zod";

export const myFeatureInput = z.object({
  name: z.string().min(1),
  enabled: z.boolean(),
});
```

2. Create the router:
```typescript
// packages/trpc/server/routers/viewer/myFeature.handler.ts
import { authedProcedure, router } from "../../trpc";
import { myFeatureInput } from "./myFeature.schema";

export const myFeatureRouter = router({
  get: authedProcedure.query(async ({ ctx }) => {
    return ctx.prisma.myModel.findMany({
      where: { userId: ctx.user.id },
      select: { id: true, name: true },
    });
  }),
  create: authedProcedure
    .input(myFeatureInput)
    .mutation(async ({ ctx, input }) => {
      return ctx.prisma.myModel.create({
        data: { ...input, userId: ctx.user.id },
        select: { id: true },
      });
    }),
});
```

3. Register in the viewer router:
```typescript
// packages/trpc/server/routers/viewer/_router.ts
import { myFeatureRouter } from "./myFeature.handler";
// Add to the router merge
```

4. Use in the frontend:
```typescript
// apps/web/...
const { data } = trpc.viewer.myFeature.get.useQuery();
const mutation = trpc.viewer.myFeature.create.useMutation();
```

---

## 6. Working with Prisma

### Schema Changes

1. Edit `packages/prisma/schema.prisma`
2. Generate migration:
   ```bash
   yarn workspace @calcom/prisma db-migrate
   ```
3. Regenerate client:
   ```bash
   yarn prisma generate
   ```
4. Verify types resolve:
   ```bash
   yarn type-check:ci --force
   ```

### Common Patterns

```typescript
// Transaction pattern
const result = await prisma.$transaction(async (tx) => {
  const booking = await tx.booking.create({ data: {...}, select: { id: true } });
  await tx.attendee.create({ data: { bookingId: booking.id, ... } });
  return booking;
});

// Pagination
const bookings = await prisma.booking.findMany({
  where: { userId },
  select: { id: true, title: true, startTime: true },
  take: 10,
  skip: page * 10,
  orderBy: { startTime: "desc" },
});
```

---

## 7. Building Integrations (App Store)

### Scaffold a New App

```bash
yarn create-app
# Follow prompts: name, category (calendar/video/payment/other)
```

### App Metadata

```typescript
// packages/app-store/myapp/_metadata.ts
export const metadata = {
  name: "My App",
  description: "Integration with My Service",
  type: "myapp_calendar",        // {slug}_{category}
  category: "calendar",
  logo: "icon.svg",
  publisher: "Your Name",
  url: "https://myapp.com",
  dirName: "myapp",
};
```

### Calendar Integration Template

```typescript
// packages/app-store/myapp/lib/CalendarService.ts
export class MyAppCalendarService implements CalendarService {
  private credential: CredentialPayload;

  constructor(credential: CredentialPayload) {
    this.credential = credential;
  }

  async createEvent(event: CalendarEvent) { /* ... */ }
  async updateEvent(uid: string, event: CalendarEvent) { /* ... */ }
  async deleteEvent(uid: string) { /* ... */ }
  async getAvailability(dateFrom: string, dateTo: string, calendars: SelectedCalendar[]) { /* ... */ }
}
```

### Rebuild Generated Files

After adding/modifying an app:
```bash
yarn app-store:build
# Regenerates: apps.metadata.generated.ts, apps.server.generated.ts, etc.
# NEVER edit *.generated.ts files directly
```

---

## 8. UI Component Development

### Component Location
`packages/ui/`

### Design System

- **Styling**: Tailwind CSS with custom design tokens
- **Icons**: Lucide React icon set
- **Forms**: React Hook Form with Zod validation
- **Data Tables**: Custom DataTable component (`packages/features/data-table/`)

### Creating Components

```typescript
// packages/ui/components/my-component/MyComponent.tsx
import { cn } from "@calcom/lib/cn";

interface MyComponentProps {
  title: string;
  variant?: "default" | "destructive";
  className?: string;
}

export function MyComponent({ title, variant = "default", className }: MyComponentProps) {
  return (
    <div className={cn(
      "rounded-md border p-4",
      variant === "destructive" && "border-red-500 bg-red-50",
      className
    )}>
      <h3 className="text-sm font-medium">{title}</h3>
    </div>
  );
}
```

### Translations

All user-facing strings must go through i18n:

```typescript
import { useLocale } from "@calcom/lib/hooks/useLocale";

function MyComponent() {
  const { t } = useLocale();
  return <p>{t("my_string_key")}</p>;
}
```

Add the key to `packages/i18n/locales/en/common.json`:
```json
{
  "my_string_key": "My translated string"
}
```

---

## 9. Testing Strategy

### Unit Tests (Vitest)

```bash
TZ=UTC yarn test                      # Run all unit tests
TZ=UTC yarn test -- --watch           # Watch mode
TZ=UTC yarn test -- path/to/file      # Specific file
```

Test files: `*.test.ts` / `*.test.tsx` colocated with source.

### E2E Tests (Playwright)

```bash
yarn e2e                              # All E2E tests
yarn e2e -- --grep "booking"          # Filter by name
npx playwright install                # Install browsers first time
```

Test files: `apps/web/app/e2e/`, `apps/web/playwright/`

### Test Patterns

```typescript
// Unit test example
import { describe, it, expect, vi } from "vitest";
import { getLuckyUser } from "./getLuckyUser";

describe("getLuckyUser", () => {
  it("should select the user with fewest recent bookings", async () => {
    const users = [
      { id: 1, weight: 100, bookingCount: 5 },
      { id: 2, weight: 100, bookingCount: 2 },
    ];
    const result = await getLuckyUser(users);
    expect(result.id).toBe(2);
  });
});
```

---

## 10. Debugging Guide

### Logging

Set `NEXT_PUBLIC_LOGGER_LEVEL` in `.env`:
- `0` = silly, `1` = trace, `2` = debug, `3` = info (default), `4` = warn, `5` = error

### Database Inspection

```bash
yarn db-studio                    # Prisma Studio at http://localhost:5555
# Or use psql directly:
psql $DATABASE_URL
```

### tRPC Debugging

Open browser DevTools > Network tab. tRPC calls appear as:
- `GET /api/trpc/<router>.<procedure>` (queries)
- `POST /api/trpc/<router>.<procedure>` (mutations)

### Common Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Missing type` errors | Prisma client outdated | `yarn prisma generate` |
| Module not found | Turborepo cache stale | `yarn clean && yarn install` |
| Auth redirect loop | `NEXTAUTH_URL` mismatch | Ensure it matches `NEXT_PUBLIC_WEBAPP_URL` |
| Calendar sync fails | Expired OAuth token | Check Credential table, re-authenticate |

---

## 11. Deployment & Docker

### Docker Build

```bash
# Build the Docker image
DOCKER_BUILDKIT=0 docker compose build calcom

# Start full stack
docker compose up -d

# Start with remote DB
docker compose up -d calcom
```

### Multi-Stage Build

```
Stage 1 (builder):     Install deps, build Next.js, build tRPC
Stage 2 (builder-two): Copy build artifacts, minimal node_modules
Stage 3 (runner):      Minimal Node.js 20 runtime, non-root user
```

### Environment for Production

```bash
NODE_ENV=production
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="<strong-secret>"
CALENDSO_ENCRYPTION_KEY="<32-byte-key>"
NEXT_PUBLIC_WEBAPP_URL="https://your-domain.com"
```

---

## 12. Common Pitfalls

| Pitfall | Solution |
|---------|---------|
| Importing from barrel files (`@calcom/ui`) | Import directly: `@calcom/ui/components/button` |
| Using `include` in Prisma queries | Use `select` for performance and security |
| Editing `*.generated.ts` files | Run `yarn app-store:build` instead |
| Skipping type check before push | Always run `yarn type-check:ci --force` |
| Using `as any` for type casting | Find proper type-safe solution |
| Large PRs (>500 lines) | Split into multiple focused PRs |
| Exposing `credential.key` in responses | Never select or return credential keys |
| Business logic in repositories | Keep it in Service layer |
| Comments that restate code | Only comment to explain "why" |
