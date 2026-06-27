# Cal.diy DeepWiki

Comprehensive architectural and operational documentation for the Cal.diy open-source scheduling platform.

## Contents

| Section | Description | Primary Audience |
|---------|-------------|-----------------|
| [High Level Design](./hld/) | System architecture, component overview, data flow, deployment topology | All |
| [Low Level Design](./lld/) | Module internals, class diagrams, API contracts, database schema | Developers, Architects |
| [Architectural Diagrams](./diagrams/) | Visual diagrams with official technology icons | All |
| [Developer Persona](./personas/developer/) | Local setup, coding patterns, debugging, contribution guide | Developers |
| [Support Engineer Persona](./personas/support-engineer/) | Troubleshooting, monitoring, incident response, log analysis | Support Engineers |
| [Application Architect Persona](./personas/application-architect/) | Design decisions, integration patterns, scalability, API design | Application Architects |
| [Enterprise Architect Persona](./personas/enterprise-architect/) | Governance, compliance, deployment strategy, capacity planning | Enterprise Architects |

## About Cal.diy

Cal.diy is the community-driven, fully open-source scheduling platform, a fork of Cal.com with all enterprise/commercial code removed. It is 100% MIT-licensed with no proprietary features.

### Core Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 13+ (App Router), React, Tailwind CSS |
| API | tRPC (type-safe RPC), REST API v2 (NestJS) |
| Database | PostgreSQL with Prisma ORM |
| Authentication | NextAuth.js |
| Video Conferencing | Daily.co |
| Build System | Turborepo + Yarn Workspaces |
| Testing | Vitest (unit), Playwright (E2E) |
| Containerization | Docker + Docker Compose |

### Monorepo Structure

```
cal.diy/
  apps/
    web/          -- Main Next.js scheduling application
    api/v2/       -- REST API v2 (NestJS)
    docs/         -- Documentation app
  packages/
    prisma/       -- Database schema, migrations, seed data
    trpc/         -- tRPC routers and procedures
    features/     -- Domain feature modules (bookings, availability, etc.)
    ui/           -- Shared React UI component library
    app-store/    -- Third-party integration adapters (60+ integrations)
    lib/          -- Shared utilities and helpers
    embeds/       -- Embeddable scheduling widgets
    platform/     -- Platform SDK and OAuth
    emails/       -- Email templates and sending
    i18n/         -- Internationalization (locales, translations)
    config/       -- Shared configuration
    types/        -- Shared TypeScript type definitions
```
