# Cal.com Clone - Lite Version (No DB, No Auth)

Simplified prompts to build a Cal.com-style scheduling app using **mock/in-memory data only**. No database, no authentication. Pure frontend + lightweight API routes.

---

## Prompt 1: Project Setup & Scaffolding

```
Create a Next.js 14+ (App Router) scheduling platform called "CalClone" - a simplified Cal.com-style booking app.

Requirements:
- Next.js 14+ with App Router and Turbopack
- TypeScript (strict mode)
- Tailwind CSS for styling
- Radix UI primitives (@radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-popover, @radix-ui/react-select, @radix-ui/react-switch, @radix-ui/react-tabs)
- Lucide React for icons
- date-fns for date manipulation
- react-hook-form + zod for form handling
- NO database - use in-memory mock data
- NO authentication - all pages are open
- NO Prisma, no PostgreSQL, no NextAuth

Project structure:
src/
  app/                    # Next.js App Router pages
    layout.tsx            # Root layout with sidebar nav
    page.tsx              # Dashboard / home (redirect to /event-types)
    event-types/          # Event type management
    bookings/             # Bookings list
    availability/         # Availability schedule editor
    [username]/           # Public booking pages
      [eventSlug]/        # Specific event booking page
    booking/
      [uid]/              # Booking confirmation page
    settings/             # User settings (profile, appearance)
  components/
    ui/                   # Reusable UI components
    booking/              # Booking-specific components
    event-types/          # Event type components
    availability/         # Availability components
    layout/               # Shell, sidebar, navigation
  lib/
    mock-data.ts          # All mock data (users, event types, bookings, schedules)
    types.ts              # TypeScript type definitions
    slots.ts              # Slot calculation logic
    utils.ts              # Utility functions
  hooks/                  # Custom React hooks

Initialize with:
  npx create-next-app@latest calclone --typescript --tailwind --app --src-dir
  Then add dependencies: @radix-ui/* packages, lucide-react, date-fns, react-hook-form, @hookform/resolvers, zod, clsx, tailwind-merge

Create a tailwind.config.ts with:
- Custom colors: --cal-brand (primary blue), status colors
- Dark mode support via "class" strategy
- Cal Sans font (@fontsource/inter as fallback)
```

---

## Prompt 2: Types & Mock Data

```
Create the core type definitions and mock data for the CalClone scheduling app.

In src/lib/types.ts, define these TypeScript types:

type User = {
  id: number;
  name: string;
  username: string;
  email: string;
  bio: string | null;
  avatar: string | null;
  timeZone: string;         // e.g. "America/New_York"
  weekStart: "Sunday" | "Monday" | "Saturday";
  timeFormat: 12 | 24;
  theme: "light" | "dark" | "system";
  brandColor: string;       // hex color
  darkBrandColor: string;
  defaultScheduleId: number;
  locale: string;
}

type EventType = {
  id: number;
  title: string;
  slug: string;
  description: string | null;
  length: number;           // duration in minutes (15, 30, 45, 60)
  locations: Location[];    // where the meeting happens
  hidden: boolean;
  position: number;         // for drag-and-drop ordering
  userId: number;
  schedulingType: null | "roundRobin" | "collective";
  minimumBookingNotice: number;  // minutes
  beforeEventBuffer: number;
  afterEventBuffer: number;
  slotInterval: number | null;   // override slot interval
  bookingFields: BookingField[];
  requiresConfirmation: boolean;
  recurringEvent: { frequency: "weekly" | "monthly"; interval: number; count: number } | null;
  periodType: "unlimited" | "rolling" | "range";
  periodDays: number | null;
  periodStartDate: string | null;
  periodEndDate: string | null;
  seatsPerTimeSlot: number | null;
  metadata: Record<string, unknown>;
  successRedirectUrl: string | null;
  price: number;            // 0 = free
  currency: string;
}

type Location = {
  type: "inPerson" | "link" | "phone" | "integrations:daily" | "integrations:zoom" | "integrations:google:meet";
  address?: string;
  link?: string;
  displayLocationPublicly?: boolean;
}

type BookingField = {
  name: string;
  type: "text" | "textarea" | "email" | "phone" | "number" | "select" | "multiselect" | "checkbox" | "radio" | "boolean";
  label: string;
  placeholder?: string;
  required: boolean;
  options?: { label: string; value: string }[];
}

type Booking = {
  id: number;
  uid: string;              // unique identifier
  title: string;
  description: string | null;
  startTime: string;        // ISO datetime
  endTime: string;
  status: "accepted" | "pending" | "cancelled";
  location: string | null;
  meetingUrl: string | null;
  eventTypeId: number;
  userId: number;
  attendees: Attendee[];
  responses: Record<string, string | string[]>;
  createdAt: string;
  cancellationReason: string | null;
  rescheduledFromUid: string | null;
}

type Attendee = {
  name: string;
  email: string;
  timeZone: string;
  locale: string;
}

type Schedule = {
  id: number;
  userId: number;
  name: string;
  timeZone: string | null;
  isDefault: boolean;
  availability: AvailabilityRule[];
}

type AvailabilityRule = {
  id: number;
  days: number[];         // 0=Sun, 1=Mon, ... 6=Sat
  startTime: string;      // "09:00"
  endTime: string;        // "17:00"
  date?: string;          // specific date override (YYYY-MM-DD)
}

type TimeSlot = {
  time: string;           // ISO datetime
  attendees?: number;     // for seated events
}

In src/lib/mock-data.ts, create mock data:
- 1 user: { name: "John Doe", username: "johndoe", email: "john@example.com", timeZone: "America/New_York", ... }
- 4 event types:
  1. "15 Minute Chat" (15 min, free)
  2. "30 Minute Meeting" (30 min, free)
  3. "60 Minute Consultation" (60 min, free)
  4. "Quick Call" (hidden, 10 min)
- 1 default schedule: Mon-Fri 9:00 AM - 5:00 PM
- 5 sample bookings (mix of upcoming, past, cancelled)
- Export a simple in-memory store with getter/setter functions:
  - getUser(), updateUser()
  - getEventTypes(), getEventType(id), createEventType(), updateEventType(), deleteEventType()
  - getBookings(filter?), getBooking(uid), createBooking(), cancelBooking()
  - getSchedules(), getSchedule(id), updateSchedule()
```

---

## Prompt 3: UI Component Library

```
Create reusable UI components in src/components/ui/ for the CalClone app. Use Tailwind CSS + Radix UI primitives.

Build these components:

1. button.tsx - Button component
   - Variants: default (blue), secondary (gray), destructive (red), outline, ghost, link
   - Sizes: sm, default, lg, icon
   - Loading state with spinner
   - As child support (Radix Slot pattern)

2. input.tsx - Text input with label, error, description support
3. textarea.tsx - Multi-line text input
4. select.tsx - Dropdown select (Radix Select)
5. switch.tsx - Toggle switch (Radix Switch)
6. checkbox.tsx - Checkbox input
7. label.tsx - Form label
8. dialog.tsx - Modal dialog (Radix Dialog) with title, description, close button
9. sheet.tsx - Slide-over panel from right side (for mobile nav, detail panels)
10. dropdown-menu.tsx - Dropdown menu (Radix DropdownMenu)
11. popover.tsx - Popover (Radix Popover)
12. tabs.tsx - Tab navigation (Radix Tabs)
13. badge.tsx - Status badges (success/green, warning/yellow, error/red, gray, blue)
14. avatar.tsx - User avatar with fallback initials, sizes (sm, md, lg)
15. card.tsx - Content card with header, content, footer sections
16. skeleton.tsx - Loading skeleton with pulse animation
17. toast.tsx - Toast notification system (use sonner or react-hot-toast)
18. tooltip.tsx - Hover tooltip (Radix Tooltip)
19. empty-state.tsx - Empty state with icon, title, description, action button
20. separator.tsx - Horizontal/vertical divider line
21. scroll-area.tsx - Scrollable container (Radix ScrollArea)
22. toggle-group.tsx - Segmented control / toggle group

Also create:
- src/lib/cn.ts: Utility combining clsx + tailwind-merge for className merging
  export function cn(...inputs: ClassValue[]) { return twMerge(clsx(inputs)); }

All components should:
- Support dark mode
- Use forwardRef
- Accept className prop for customization
- Have proper TypeScript types
- Follow the shadcn/ui pattern (composable, unstyled base + Tailwind classes)
```

---

## Prompt 4: App Layout & Navigation Shell

```
Create the main app layout with sidebar navigation for CalClone.

src/components/layout/shell.tsx:
- Responsive layout: sidebar (desktop) + top bar + main content area
- Sidebar (left, 240px on desktop, drawer on mobile):
  - App logo at top ("CalClone" text + calendar icon)
  - Navigation items with icons (Lucide):
    - Event Types (LinkIcon)
    - Bookings (CalendarIcon)
    - Availability (ClockIcon)
    - Apps (GridIcon) - placeholder/coming soon
    - Settings (SettingsIcon)
  - Active item highlighted with brand color background
  - User info at bottom: avatar, name, dropdown with "Settings" and "Sign out" (sign out is a no-op)
- Top bar (mobile only): hamburger menu + logo
- Main content area with padding and max-width container

src/app/layout.tsx:
- Import Inter font from next/font/google
- Set up Tailwind CSS globals
- Wrap children in Shell component
- Include a Toaster component for notifications
- Meta tags: title "CalClone - Scheduling Made Simple"

Routes structure:
  /                        -> redirect to /event-types
  /event-types             -> Event types list (dashboard home)
  /event-types/[id]        -> Edit event type
  /event-types/new         -> Create new event type
  /bookings                -> Bookings list (default: upcoming)
  /availability            -> Availability schedule editor
  /settings                -> User settings (profile, appearance)
  /[username]              -> Public profile page
  /[username]/[eventSlug]  -> Public booking page
  /booking/[uid]           -> Booking confirmation/details

The Shell component should NOT wrap public routes (/[username]/* and /booking/*).
Use a route group: (dashboard) for Shell-wrapped routes and (public) for booking pages.

In src/app/(dashboard)/layout.tsx - wrap with Shell
In src/app/(public)/layout.tsx - minimal layout without sidebar (just centered content with logo header)
```

---

## Prompt 5: Event Types Pages

```
Build the event types management pages for CalClone.

src/app/(dashboard)/event-types/page.tsx - Event Types List:
- Page title "Event Types" with "New" button (top right)
- List of event type cards, each showing:
  - Color indicator bar on left (based on position/index)
  - Title and duration badge (e.g., "30 min")
  - Slug shown as shareable link: "calclone.app/johndoe/30-min-meeting"
  - Copy link button (copies to clipboard + toast notification)
  - Toggle switch to show/hide (hidden events have "Hidden" badge)
  - Three-dot dropdown menu: Edit, Duplicate, Delete
- Empty state if no event types: "Create your first event type" with CTA button
- Cards should be reorderable (drag handle icon, using a simple state reorder or a library)

src/app/(dashboard)/event-types/new/page.tsx - Create Event Type:
- Form with fields:
  - Title (required)
  - Slug (auto-generated from title, editable)
  - Description (textarea, optional)
  - Duration: preset buttons (15, 30, 45, 60) + custom input
  - Location: dropdown to add locations (In-person address, Phone call, Cal Video, Zoom, Google Meet, Link)
- Save button creates the event type (via mock-data store) and redirects to edit page

src/app/(dashboard)/event-types/[id]/page.tsx - Edit Event Type:
- Tabbed interface with tabs:
  1. "Event Details" tab:
     - Title, slug, description, duration
     - Locations (add/remove/reorder)
  2. "Availability" tab:
     - Select which schedule to use (from user's schedules)
     - Override: minimum booking notice (hours/minutes)
     - Before/after event buffer (minutes)
     - Slot interval override
  3. "Limits" tab:
     - Period type: Unlimited / Rolling X days / Date range
     - Booking frequency limits (placeholder UI)
     - Requires confirmation toggle
  4. "Booking Form" tab:
     - Show default fields: Name (required), Email (required), Notes (optional)
     - Add custom field button: select type (text, phone, select, etc.), set label, required toggle
     - Drag to reorder fields
  5. "Recurring" tab:
     - Enable recurring toggle
     - Frequency: weekly/monthly
     - Max occurrences
  6. "Advanced" tab:
     - Success redirect URL
     - Hide calendar notes toggle
     - Seats per time slot (enable group bookings)
- Save and Cancel buttons
- Delete button (with confirmation dialog)

Use react-hook-form for all forms. Validate with zod schemas.
All changes persist to the in-memory mock-data store.
```

---

## Prompt 6: Availability / Schedule Editor

```
Build the availability schedule editor page for CalClone.

src/app/(dashboard)/availability/page.tsx:
- Page title "Availability" with schedule name dropdown (if multiple schedules)
- Show current timezone with a timezone selector dropdown (searchable list of IANA timezones)
- Weekly schedule editor:
  - 7 rows, one for each day of the week (Mon-Sun, based on user's weekStart preference)
  - Each row has:
    - Checkbox to enable/disable that day
    - Time range inputs: start time and end time (dropdown selects with 15-min intervals, e.g., 9:00 AM, 9:15 AM, ...)
    - "+" button to add another time range for the same day (split hours, e.g., 9-12 and 1-5)
    - Trash icon to remove additional time ranges
    - Copy-to-other-days button (apply this day's schedule to selected other days)
  - Default: Mon-Fri 9:00 AM - 5:00 PM, Sat-Sun disabled

- Date-specific overrides section:
  - "Add date override" button opens a date picker
  - Select a specific date, then set custom hours for that day (or mark as unavailable)
  - List of existing overrides with edit/delete

- Save button updates the schedule in mock-data store
- "Set as default" button if viewing a non-default schedule

src/lib/slots.ts - Slot calculation logic:
  function getAvailableSlots(params: {
    eventType: EventType;
    schedule: Schedule;
    startDate: string;     // start of date range to check
    endDate: string;       // end of date range to check
    timeZone: string;      // viewer's timezone
    existingBookings: Booking[];
    duration?: number;     // override event duration
  }): Record<string, TimeSlot[]>

  Algorithm:
  1. For each date in the range:
     a. Get the day of week (0-6)
     b. Check if there's a date-specific override -> use those hours
     c. Otherwise use the regular weekly hours for that day
     d. Convert schedule times from schedule timezone to UTC
  2. Generate discrete time slots based on slotInterval or event duration
  3. Filter out slots that conflict with existing bookings (check overlap)
  4. Filter out slots within buffer times of existing bookings
  5. Filter out slots that violate minimum booking notice (< now + notice)
  6. For period restrictions: exclude slots outside the allowed date range
  7. Return slots grouped by date: { "2024-01-15": [{ time: "2024-01-15T09:00:00Z" }, ...] }

Create helper functions:
- getWorkingHours(schedule, date): Get available time ranges for a date
- isSlotAvailable(slot, bookings, buffers): Check if a slot is free
- generateTimeSlots(startTime, endTime, interval): Create discrete slots
```

---

## Prompt 7: Public Booking Pages

```
Build the public-facing booking pages where visitors book time.

src/app/(public)/[username]/page.tsx - User Profile Page:
- Clean, centered layout (max-width 600px)
- User avatar, name, bio
- List of visible (non-hidden) event types as clickable cards:
  - Event title
  - Duration badge
  - Description (truncated)
  - Arrow icon indicating it's clickable
- Each card links to /[username]/[eventSlug]

src/app/(public)/[username]/[eventSlug]/page.tsx - Booking Page:
This is the main booking widget. Three-step flow:

Step 1 - Select Date:
- Left panel: Event info (title, duration, location type, description)
- Right panel: Calendar month view
  - Navigate months with arrow buttons
  - Days with available slots are highlighted/clickable
  - Days in the past are grayed out
  - Selected date is highlighted with brand color
  - Respect timezone of the viewer (auto-detect from browser with Intl.DateTimeFormat)

Step 2 - Select Time (appears after date selection):
- Show available time slots for the selected date as a scrollable list of buttons
- Each slot shows the time in viewer's timezone (e.g., "9:00am", "9:30am")
- Clicking a slot selects it and moves to step 3
- Time format respects 12h/24h setting
- Display timezone selector at bottom so viewer can switch timezones

Step 3 - Booking Form (appears after time selection):
- Show selected date/time at the top with "Back" button
- Form fields based on eventType.bookingFields:
  - Name (text input, required)
  - Email (email input, required)
  - Notes/Additional notes (textarea, optional)
  - Any custom fields from the event type
  - "Add guests" expandable section: additional email inputs
- "Confirm Booking" button
- On submit: create booking in mock-data store, redirect to /booking/[uid]

Use the getAvailableSlots() function from src/lib/slots.ts to calculate slots.
Detect viewer timezone with: Intl.DateTimeFormat().resolvedOptions().timeZone

src/app/(public)/booking/[uid]/page.tsx - Booking Confirmation:
- Success icon (checkmark in circle) with "This meeting is scheduled" heading
- Booking details:
  - What: event type title
  - When: formatted date + time with timezone (e.g., "Tuesday, January 15, 2025 at 9:00 AM (EST)")
  - Where: location (video link, address, or phone)
  - Who: organizer name + attendee name/email
  - Notes: any additional notes submitted
- Action buttons:
  - "Add to Calendar" dropdown: Google Calendar link, Outlook link, Download .ics file
  - "Reschedule" button (links back to booking page with reschedule param)
  - "Cancel" button (opens confirmation dialog, then cancels the booking)

Add to Calendar link generation:
- Google Calendar: https://calendar.google.com/calendar/r/eventedit?text=...&dates=...&details=...
- Outlook: https://outlook.live.com/calendar/0/action/compose?subject=...&startdt=...&enddt=...
- .ics file: Generate and download ICS file with VCALENDAR/VEVENT content
```

---

## Prompt 8: Bookings List Page

```
Build the bookings management page for CalClone.

src/app/(dashboard)/bookings/page.tsx:
- Page title "Bookings"
- Tab navigation for booking filters:
  - "Upcoming" (default): future bookings with status accepted/pending
  - "Past": bookings where endTime < now
  - "Cancelled": bookings with status cancelled
- Each tab shows a list of booking cards:

Booking card layout:
  - Left: Date/time block
    - Day of week (e.g., "Tue")
    - Date (e.g., "Jan 15")
    - Time range (e.g., "9:00 AM - 9:30 AM")
    - Timezone abbreviation
  - Center: Booking details
    - Event type title
    - Attendee name + email
    - Status badge (Accepted=green, Pending=yellow, Cancelled=red)
    - Location info
  - Right: Action buttons
    - For upcoming/accepted: "Reschedule" button, "Cancel" button
    - For pending: "Confirm" button, "Reject" button
    - For cancelled: "Rebook" link
    - Three-dot menu: View details, Copy meeting link

- Cancel flow: Click cancel -> confirmation dialog with optional reason textarea -> update booking status to cancelled
- Confirm flow: Click confirm -> update booking status to accepted
- Empty state per tab: "No upcoming bookings" / "No past bookings" / "No cancelled bookings"

- Clicking a booking card opens a detail sheet/panel (or navigates to /booking/[uid]) showing:
  - Full booking details
  - Attendee info
  - Responses to custom fields
  - Booking metadata (created at, booking ID)
  - Action buttons

All state changes use the mock-data store functions and show toast notifications.
```

---

## Prompt 9: Settings Page

```
Build a simple settings page for CalClone (no auth needed - directly edits the mock user).

src/app/(dashboard)/settings/page.tsx:
- Tab or sidebar navigation with sections:

1. "Profile" section:
   - Avatar upload area (just preview, can use a placeholder image)
   - Full name input
   - Username input (updates the public URL preview: calclone.app/username)
   - Bio textarea
   - Save button

2. "General" section:
   - Timezone: Searchable timezone dropdown (all IANA timezones)
   - Time format: 12-hour / 24-hour radio toggle
   - Week starts on: Sunday / Monday / Saturday select
   - Language: English (just show dropdown with English selected, as a placeholder)
   - Save button

3. "Appearance" section:
   - Theme toggle: Light / Dark / System (three-way segmented control)
   - Brand color picker: hex input + color swatch preview
   - Dark mode brand color picker
   - "Hide branding" toggle (removes "Powered by CalClone" from booking pages)
   - Live preview panel showing how the booking page looks with current theme/colors

All changes update the mock user data and reflect immediately in the UI.
Use React context or a simple store to propagate theme/brand color changes across the app.

Also create a ThemeProvider that:
- Reads theme from user settings
- Applies "dark" class to <html> element when dark mode
- Sets CSS variables for brand colors: --cal-brand-color, --cal-brand-color-dark
- Handles "system" theme by listening to prefers-color-scheme media query
```

---

## Prompt 10: Polish, Responsiveness & Final Touches

```
Add final polish to the CalClone scheduling app.

1. Responsive design:
   - Mobile-first layouts for all pages
   - Booking page: stack panels vertically on mobile (calendar above, slots below, form below)
   - Sidebar collapses to hamburger menu on screens < 768px
   - Event type cards stack vertically on mobile
   - Settings tabs become a dropdown on mobile
   - Touch-friendly tap targets (min 44px)

2. Loading states:
   - Add skeleton loaders on all pages while "data loads" (simulate 300ms delay)
   - Button loading spinners during form submissions
   - Calendar month transition animations

3. Error handling:
   - Form validation errors shown inline (red text below fields)
   - Toast notifications for: booking created, booking cancelled, settings saved, link copied, event type created/deleted
   - 404 page for invalid usernames or event slugs: "This page could not be found" with link home

4. Animations & transitions:
   - Page transitions (subtle fade-in)
   - Sidebar open/close animation on mobile (slide from left)
   - Dialog/sheet slide-in animations
   - Booking step transitions (slide left/right between date->time->form)
   - Hover effects on cards and buttons
   - Focus-visible outlines for keyboard navigation

5. SEO & Meta:
   - Dynamic page titles: "Event Types | CalClone", "Book with John Doe | CalClone"
   - Open Graph meta tags on public booking pages
   - Proper heading hierarchy (h1 on each page)

6. Keyboard accessibility:
   - Tab order through all interactive elements
   - Escape to close dialogs/dropdowns
   - Enter to submit forms
   - Arrow keys to navigate calendar dates
   - Proper ARIA labels on icon buttons

7. Time display consistency:
   - All times shown in viewer's timezone on public pages
   - All times shown in user's configured timezone on dashboard pages
   - Clear timezone labels (e.g., "9:00 AM EST" not just "9:00 AM")
   - Relative time for recent bookings ("2 hours ago", "yesterday")
```

---

## How to Use These Prompts

Give these prompts to Devin **one at a time, in order**:

1. **Prompt 1** - Project setup (Next.js + Tailwind + dependencies)
2. **Prompt 2** - Types + mock data (the "database" layer)
3. **Prompt 3** - UI components (button, dialog, input, etc.)
4. **Prompt 4** - App layout with sidebar navigation
5. **Prompt 5** - Event types CRUD pages
6. **Prompt 6** - Availability schedule editor + slot calculation
7. **Prompt 7** - Public booking pages (the core booking flow)
8. **Prompt 8** - Bookings list page
9. **Prompt 9** - Settings page (profile, appearance, theme)
10. **Prompt 10** - Polish, responsiveness, accessibility

### What This Builds:
A fully functional **frontend-only** Cal.com clone where:
- All data lives in memory (resets on page refresh)
- No login required - you're always "logged in" as the mock user
- Full booking flow works end-to-end (select date -> select time -> fill form -> confirmation)
- Event types can be created, edited, deleted
- Availability schedules can be configured
- Bookings can be viewed, confirmed, cancelled
- Settings can be changed (theme, timezone, profile)

### What's NOT Included (by design):
- No database / Prisma / PostgreSQL
- No authentication / NextAuth
- No real calendar integrations (Google, Outlook)
- No real video conferencing (Zoom, Daily.co)
- No email notifications
- No payment processing
- No teams / organizations
- No API v2 (NestJS)
- No internationalization
- No embed system

### To Add Real Persistence Later:
Replace `src/lib/mock-data.ts` with:
- A simple SQLite database (via better-sqlite3 or Drizzle ORM)
- Or localStorage for client-side persistence
- Or Supabase/Firebase for a quick backend
