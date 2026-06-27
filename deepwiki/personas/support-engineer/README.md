# Support Engineer Persona Wiki

Operational guide for support engineers responsible for maintaining, monitoring, and troubleshooting Cal.diy instances.

## Table of Contents

1. [System Health Overview](#1-system-health-overview)
2. [Common User Issues & Resolutions](#2-common-user-issues--resolutions)
3. [Log Analysis Guide](#3-log-analysis-guide)
4. [Database Operations](#4-database-operations)
5. [Calendar Integration Troubleshooting](#5-calendar-integration-troubleshooting)
6. [Video Conferencing Troubleshooting](#6-video-conferencing-troubleshooting)
7. [Email Delivery Issues](#7-email-delivery-issues)
8. [Booking Flow Troubleshooting](#8-booking-flow-troubleshooting)
9. [Performance Diagnostics](#9-performance-diagnostics)
10. [Incident Response Playbook](#10-incident-response-playbook)
11. [User Account Management](#11-user-account-management)
12. [Configuration Reference](#12-configuration-reference)

---

## 1. System Health Overview

### Architecture at a Glance

```mermaid
graph TB
    subgraph "Health Check Points"
        HC1["fa:fa-heartbeat Web App<br/>GET /api/health"]
        HC2["fa:fa-heartbeat API v2<br/>GET /api/v2/health"]
        HC3["fa:fa-database PostgreSQL<br/>pg_isready"]
        HC4["fa:fa-bolt Redis<br/>PING"]
    end

    subgraph "Monitoring Targets"
        Web["fa:fa-globe Web App :3000"]
        API["fa:fa-server API v2 :80"]
        DB["fa:fa-database PostgreSQL :5432"]
        Redis["fa:fa-bolt Redis :6379"]
        ExtCal["fa:fa-calendar External Calendars"]
        ExtVid["fa:fa-video Video Providers"]
        SMTP["fa:fa-envelope SMTP Server"]
    end

    HC1 --> Web
    HC2 --> API
    HC3 --> DB
    HC4 --> Redis

    Web --> DB
    Web --> Redis
    API --> DB
    API --> Redis
    Web --> ExtCal
    Web --> ExtVid
    Web --> SMTP

    style HC1 fill:#10b981,stroke:#059669,color:#fff
    style HC2 fill:#10b981,stroke:#059669,color:#fff
    style HC3 fill:#336791,stroke:#2a5478,color:#fff
    style HC4 fill:#dc382d,stroke:#b82e25,color:#fff
```

### Key Services & Ports

| Service | Default Port | Health Endpoint |
|---------|-------------|-----------------|
| Web App (Next.js) | 3000 | `GET /api/health` |
| API v2 (NestJS) | 80 | `GET /api/v2/health` |
| PostgreSQL | 5432 | `pg_isready -h localhost` |
| Redis | 6379 | `redis-cli PING` |
| Prisma Studio | 5555 | Browser UI |
| MailHog (dev) | 8025 | Browser UI |

### Docker Status Check

```bash
# Check all containers
docker compose ps

# Check logs for a specific service
docker compose logs -f calcom      # Web app
docker compose logs -f calcom-api  # API v2
docker compose logs -f database    # PostgreSQL
docker compose logs -f redis       # Redis

# Restart a service
docker compose restart calcom
```

---

## 2. Common User Issues & Resolutions

### Issue: "No available times" displayed

```mermaid
graph TD
    A["User reports 'No available times'"] --> B{Is user's schedule configured?}
    B -->|No| C["Guide user to Settings > Availability<br/>to set working hours"]
    B -->|Yes| D{Are calendars connected?}
    D -->|Yes| E{External calendar showing<br/>all-day events?}
    E -->|Yes| F["All-day events block slots.<br/>Remove or modify in external calendar"]
    E -->|No| G{Check buffer time settings}
    G --> H["Reduce beforeEventBuffer /<br/>afterEventBuffer in EventType"]
    D -->|No| I{Is minimumBookingNotice too high?}
    I -->|Yes| J["Reduce minimumBookingNotice<br/>in EventType settings"]
    I -->|No| K["Check Booking table for<br/>overlapping bookings"]
```

**Database query to diagnose:**
```sql
-- Check user's availability schedule
SELECT s.id, s.name, s."timeZone",
       a.days, a."startTime", a."endTime"
FROM "Schedule" s
JOIN "Availability" a ON a."scheduleId" = s.id
WHERE s."userId" = <USER_ID>;

-- Check for existing bookings blocking the slot
SELECT id, title, "startTime", "endTime", status
FROM "Booking"
WHERE "userId" = <USER_ID>
  AND "startTime" >= NOW()
  AND status IN ('ACCEPTED', 'PENDING')
ORDER BY "startTime";
```

### Issue: Booking confirmation emails not received

| Check | Command / Action |
|-------|-----------------|
| SMTP configured? | Verify `EMAIL_SERVER_*` vars in `.env` |
| Email in spam? | Ask user to check spam/junk |
| MailHog running (dev)? | Check `http://localhost:8025` |
| Email logs | `docker compose logs calcom \| grep -i email` |
| Attendee email valid? | Query `Attendee` table for the booking |

### Issue: Calendar events not syncing

| Step | Action |
|------|--------|
| 1 | Check `Credential` table for user's calendar credential |
| 2 | Verify OAuth token hasn't expired (check `key` field expiry) |
| 3 | Ask user to reconnect calendar (Settings > Calendars > Disconnect + Reconnect) |
| 4 | Check `CalendarCache` for stale entries |
| 5 | Verify `SelectedCalendar` entries for the user |

### Issue: Video conferencing link not generated

| Step | Action |
|------|--------|
| 1 | Verify video app is installed (check `Credential` table) |
| 2 | Check `DAILY_API_KEY` (or provider-specific keys) in `.env` |
| 3 | Check `BookingReference` for the booking |
| 4 | Look for video provider errors in logs |

### Issue: User can't log in

| Step | Action |
|------|--------|
| 1 | Verify `NEXTAUTH_URL` matches `NEXT_PUBLIC_WEBAPP_URL` |
| 2 | Check `User` table for the email |
| 3 | Reset password via DB if needed (bcrypt hash) |
| 4 | Check `NEXTAUTH_SECRET` hasn't changed (invalidates sessions) |

---

## 3. Log Analysis Guide

### Log Levels

| Level | Value | When |
|-------|-------|------|
| silly | 0 | Extremely verbose |
| trace | 1 | Function entry/exit |
| debug | 2 | Detailed diagnostic info |
| info | 3 | Normal operations (default) |
| warn | 4 | Potential issues |
| error | 5 | Failures requiring attention |
| fatal | 6 | System-critical failures |

Set via `NEXT_PUBLIC_LOGGER_LEVEL` in `.env`.

### Viewing Logs

```bash
# Docker Compose
docker compose logs -f --tail 100 calcom        # Last 100 lines, follow
docker compose logs --since 1h calcom            # Last hour

# Filter for errors
docker compose logs calcom 2>&1 | grep -i "error\|exception\|fail"

# Filter for specific booking
docker compose logs calcom 2>&1 | grep "booking-uid-here"
```

### Key Log Patterns

| Pattern | Meaning |
|---------|---------|
| `BOOKING_CREATED` | Successful booking creation |
| `BOOKING_CANCELLED` | Booking cancellation |
| `credential refresh` | OAuth token refresh attempt |
| `calendar sync` | Calendar sync operation |
| `webhook delivery` | Webhook dispatch attempt |
| `TRPCError` | API error in tRPC handler |
| `Prisma query error` | Database query failure |

---

## 4. Database Operations

### Connecting to the Database

```bash
# Via Docker
docker compose exec database psql -U unicorn_user -d calendso

# Via Prisma Studio (GUI)
yarn db-studio
# Opens at http://localhost:5555
```

### Essential Queries

```sql
-- Count bookings by status
SELECT status, COUNT(*)
FROM "Booking"
GROUP BY status;

-- Recent bookings for a user
SELECT b.id, b.uid, b.title, b."startTime", b.status,
       e.title as event_type
FROM "Booking" b
JOIN "EventType" e ON b."eventTypeId" = e.id
WHERE b."userId" = <USER_ID>
ORDER BY b."startTime" DESC
LIMIT 20;

-- Check user's connected integrations
SELECT c.id, c.type, a.slug, a."dirName"
FROM "Credential" c
JOIN "App" a ON c."appId" = a.slug
WHERE c."userId" = <USER_ID>;

-- Find orphaned bookings (no event type)
SELECT b.id, b.uid, b.title
FROM "Booking" b
WHERE b."eventTypeId" IS NULL;

-- Database size
SELECT pg_size_pretty(pg_database_size('calendso'));

-- Table sizes
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;
```

### Backup & Restore

```bash
# Backup
docker compose exec database pg_dump -U unicorn_user calendso > backup_$(date +%Y%m%d).sql

# Restore
docker compose exec -T database psql -U unicorn_user calendso < backup_20240115.sql
```

---

## 5. Calendar Integration Troubleshooting

### Diagnostic Flow

```mermaid
graph TD
    A["Calendar sync issue"] --> B{Check Credential table}
    B --> C{Token expired?}
    C -->|Yes| D["Token refresh should happen automatically.<br/>If failing, user must reconnect."]
    C -->|No| E{CalendarCache populated?}
    E -->|No| F["Trigger manual sync.<br/>Check network to provider API."]
    E -->|Yes| G{Cache expired?}
    G -->|Yes| H["Wait for next sync cycle<br/>or clear cache"]
    G -->|No| I["Check SelectedCalendar<br/>for correct calendar IDs"]
```

### Provider-Specific Notes

| Provider | API | Common Issues |
|----------|-----|--------------|
| Google Calendar | Google Calendar API v3 | Rate limits (10 req/s), OAuth consent screen expiry |
| Outlook/O365 | Microsoft Graph API | Token refresh requires different endpoint, B2C tenant issues |
| Apple Calendar | CalDAV | App-specific passwords required, no OAuth |
| CalDAV | WebDAV protocol | Self-signed cert issues, varied server implementations |

### Check CalendarCache

```sql
-- View cache status for a credential
SELECT key, "expiresAt",
       CASE WHEN "expiresAt" < NOW() THEN 'EXPIRED' ELSE 'VALID' END as status
FROM "CalendarCache"
WHERE "credentialId" = <CREDENTIAL_ID>;

-- Clear stale cache
DELETE FROM "CalendarCache"
WHERE "expiresAt" < NOW();
```

---

## 6. Video Conferencing Troubleshooting

### Daily.co (Default Provider)

| Check | Action |
|-------|--------|
| API Key valid? | Verify `DAILY_API_KEY` in `.env` |
| Room created? | Check `BookingReference` for `type = 'daily_video'` |
| Meeting URL working? | Test the URL from `BookingReference.meetingUrl` |
| Webhook configured? | Check `DAILY_WEBHOOK_SECRET` |

### General Video Issues

```sql
-- Check video references for a booking
SELECT br.type, br."meetingId", br."meetingUrl", br."meetingPassword"
FROM "BookingReference" br
WHERE br."bookingId" = <BOOKING_ID>
  AND br.type LIKE '%video%';
```

---

## 7. Email Delivery Issues

### SMTP Configuration

Required `.env` variables:
```bash
EMAIL_FROM="noreply@yourdomain.com"
EMAIL_SERVER_HOST="smtp.yourdomain.com"
EMAIL_SERVER_PORT=587
EMAIL_SERVER_USER="your-email@yourdomain.com"
EMAIL_SERVER_PASSWORD="your-password"
```

### Debugging Checklist

| Step | Action |
|------|--------|
| 1 | Verify SMTP credentials are correct |
| 2 | Test SMTP connectivity: `telnet smtp.host 587` |
| 3 | Check for TLS/SSL requirements |
| 4 | Review email logs in application output |
| 5 | Check SPF/DKIM/DMARC records for deliverability |
| 6 | For development, use MailHog: `docker run -d -p 8025:8025 -p 1025:1025 mailhog/mailhog` |

---

## 8. Booking Flow Troubleshooting

### End-to-End Booking Diagnostic

```mermaid
graph TD
    A["Booking issue reported"] --> B{What step fails?}

    B -->|"Can't see event page"| C["Check EventType exists<br/>Check 'hidden' field<br/>Check user is active"]

    B -->|"No time slots"| D["Check Schedule + Availability<br/>Check calendar busy times<br/>Check minimumBookingNotice<br/>Check periodType restrictions"]

    B -->|"Form submission fails"| E["Check browser console for errors<br/>Check tRPC endpoint response<br/>Check required custom inputs"]

    B -->|"Payment fails"| F["Check Stripe keys in .env<br/>Check EventType.price > 0<br/>Check Stripe dashboard"]

    B -->|"No confirmation email"| G["Check SMTP config<br/>Check attendee email valid<br/>Check spam folder"]

    B -->|"No calendar event"| H["Check SelectedCalendar<br/>Check destination calendar<br/>Check credential validity"]

    B -->|"No video link"| I["Check video app installed<br/>Check provider API key<br/>Check BookingReference"]
```

### Booking Record Inspection

```sql
-- Full booking details
SELECT b.*, 
       e.title as event_title, e.length, e."schedulingType",
       u.email as host_email, u.name as host_name
FROM "Booking" b
JOIN "EventType" e ON b."eventTypeId" = e.id
JOIN "User" u ON b."userId" = u.id
WHERE b.uid = '<BOOKING_UID>';

-- Attendees for a booking
SELECT a.email, a.name, a."timeZone", a.locale
FROM "Attendee" a
WHERE a."bookingId" = <BOOKING_ID>;

-- Payment status
SELECT p.id, p.amount, p.currency, p.success, p."refunded"
FROM "Payment" p
WHERE p."bookingId" = <BOOKING_ID>;
```

---

## 9. Performance Diagnostics

### Slow Page Loads

| Area | Investigation |
|------|-------------- |
| Database | Run `EXPLAIN ANALYZE` on slow queries |
| Redis | Check `redis-cli INFO stats` for hit/miss ratio |
| Calendar API | External API latency (check CalendarCache hit rate) |
| Next.js SSR | Check server-side render time in logs |
| Bundle size | Analyze with `ANALYZE=true yarn build` |

### Database Performance

```sql
-- Long-running queries
SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active'
  AND now() - pg_stat_activity.query_start > interval '5 seconds';

-- Missing indexes (tables with high sequential scan count)
SELECT schemaname, relname, seq_scan, idx_scan
FROM pg_stat_user_tables
WHERE seq_scan > 1000
ORDER BY seq_scan DESC;

-- Table bloat
SELECT relname, n_dead_tup, last_vacuum, last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 10000
ORDER BY n_dead_tup DESC;
```

### Docker Resource Usage

```bash
docker stats --no-stream
```

---

## 10. Incident Response Playbook

### Severity Levels

| Level | Description | Response Time |
|-------|------------|--------------|
| P1 - Critical | System completely down, no bookings possible | < 15 min |
| P2 - Major | Key feature broken (calendar sync, emails) | < 1 hour |
| P3 - Minor | Non-critical feature issue, workaround exists | < 4 hours |
| P4 - Low | Cosmetic issue, documentation | Next business day |

### P1 Response Steps

1. **Identify**: Check Docker container status (`docker compose ps`)
2. **Diagnose**: Review recent logs (`docker compose logs --since 5m`)
3. **Quick Fix**:
   - Container crashed -> `docker compose restart calcom`
   - DB connection issues -> `docker compose restart database`
   - Out of memory -> Increase `NODE_OPTIONS=--max-old-space-size=16384`
4. **Communicate**: Notify users of issue and ETA
5. **Root Cause**: After resolution, investigate logs for root cause
6. **Prevent**: Implement monitoring/alerting for the failure mode

### Rollback Procedure

```bash
# Stop current deployment
docker compose down

# Switch to previous version
docker compose pull calcom:v<previous-version>

# Start with previous version
docker compose up -d
```

---

## 11. User Account Management

### User Lookup

```sql
-- Find user by email
SELECT id, email, username, name, role, "completedOnboarding", "createdAt"
FROM "User"
WHERE email = 'user@example.com';

-- Find user by username
SELECT id, email, username, name, role
FROM "User"
WHERE username = 'johndoe';
```

### Account Operations

```sql
-- Disable a user account (set to locked)
UPDATE "User" SET locked = true WHERE id = <USER_ID>;

-- Reset user's onboarding
UPDATE "User" SET "completedOnboarding" = false WHERE id = <USER_ID>;

-- Change user role
UPDATE "User" SET role = 'ADMIN' WHERE id = <USER_ID>;
```

### Session Management

```sql
-- View active sessions
SELECT * FROM "Session"
WHERE "userId" = <USER_ID>
  AND expires > NOW();

-- Invalidate all sessions for a user
DELETE FROM "Session" WHERE "userId" = <USER_ID>;
```

---

## 12. Configuration Reference

### Critical Environment Variables

| Variable | Purpose | Impact if Wrong |
|----------|---------|----------------|
| `DATABASE_URL` | PostgreSQL connection | App won't start |
| `NEXTAUTH_SECRET` | Session encryption | All sessions invalidated |
| `CALENDSO_ENCRYPTION_KEY` | Credential encryption | Can't read stored OAuth tokens |
| `NEXT_PUBLIC_WEBAPP_URL` | Base URL | Broken links, OAuth redirects fail |
| `NEXTAUTH_URL` | Auth callback URL | Login fails |

### Optional Feature Flags

| Variable | Purpose |
|----------|---------|
| `CALCOM_TELEMETRY_DISABLED` | Disable anonymous telemetry |
| `NEXT_PUBLIC_LOGGER_LEVEL` | Log verbosity (0-6) |
| `CSP_POLICY` | Content Security Policy header |
| `E2E_TEST_MAILHOG_ENABLED` | Enable MailHog for testing |

### Docker Compose Service Names

| Service | Container Name | Purpose |
|---------|---------------|---------|
| `calcom` | calcom | Main web application |
| `calcom-api` | calcom-api | REST API v2 |
| `database` | database | PostgreSQL |
| `redis` | redis | Cache & queues |
| `studio` | (via web) | Prisma Studio (DB admin) |
