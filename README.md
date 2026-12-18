# Relay — Agent-Ready Service Business Platform

> Configure once. Serve humans and AI agents from one shared source of truth.

[Live demo](https://webmcp-business-platform.vercel.app) · [Overview](#overview) · [How it works](#how-it-works) · [Routes](#routes) · [Getting started](#getting-started) · [WebMCP tools](#webmcp-tools)

## Overview

**Relay** is an open-source, multi-tenant platform for service businesses (such as salons and wellness studios). Instead of maintaining a separate booking website and a separate AI-agent integration, a business configures its services, staff, hours, and capabilities once.

Relay uses that single configuration to power:
1. A **customer-facing website** (browsing, booking, lookup, rescheduling, cancellation).
2. A **structured WebMCP surface** so AI browser agents can call the exact same verified booking actions.

The MVP includes two reference businesses rendered by the same reusable engine: **Aria Hair Studio** (`elegant` theme) and **Luna Wellness** (`clean` theme).

## How it works

```mermaid
flowchart LR
    Config["Merchant config & capability registry\n(Supabase Postgres)"] --> Website["Customer website\n(Next.js App Router)"]
    Config --> WebMCP["WebMCP client provider\n(document.modelContext)"]
    Website --> API["Same-origin server routes"]
    Agent["Browser AI agent"] --> WebMCP
    WebMCP -->|"JSON tool calls"| API
    API --> Booking["Shared booking & validation layer\n(src/features/bookings)"]
    Booking -->|"GiST exclusion guard"| DB[("Supabase Postgres\n(RLS + service role)")]
```

### Key design choices

- **Single capability registry** (`src/features/capabilities/capabilities.ts`): Controls which website sections render, which backend operations are allowed, and which WebMCP tools register. Disabling a capability removes its tool completely instead of exposing a broken one.
- **Derived availability (no silent config overwrites)**: For example, if `booking = true` while `services = false`, new bookings and rescheduling are automatically hidden/rejected, while existing customers can still look up or cancel appointments.
- **Concurrency-safe bookings**: Migration `20260827000400_booking_integrity.sql` enforces a partial GiST exclusion constraint on confirmed staff booking ranges so overlapping bookings can never both commit (cancelled bookings free the slot).
- **Graceful browser fallback**: If a visitor's browser does not support `document.modelContext` (WebMCP), the website works normally with no warning or UI change.
- **Deterministic recommendations**: `recommend_service` ranks services using ownership, budget, staff eligibility, availability, tag/text match, and stable tie-breakers without calling an LLM.

## Routes

| Route | Description |
| --- | --- |
| `/` | Platform overview |
| `/templates` | Available theme/template overview |
| `/business/aria-hair` | Reference business (`elegant` theme) |
| `/business/aria-hair/booking` | Public service, staff, date, slot, and confirmation flow |
| `/business/aria-hair/my-booking` | Reference/contact lookup, rescheduling, and cancellation |
| `/business/luna-wellness` | Second reference business (`clean` theme, same engine) |
| `/business/hidden-draft` | Intentionally returns `404` (draft gating example) |

## Getting started

**Prerequisites:** Node.js, npm, and either a local Supabase setup (Docker + Supabase CLI) or a cloud Supabase project. *(You can also run with bundled mock data.)*

```bash
git clone https://github.com/ETHAN071104/webmcp-business-platform.git
cd webmcp-business-platform
npm install
```

### Option A: Quick start with mock data

```bash
npm run dev:mock
```

### Option B: Full setup with Supabase

1. Start local Supabase and apply migrations + seed (or apply the same migrations to a cloud Supabase project):

   ```bash
   npx supabase start
   npx supabase db reset
   ```

2. Copy `.env.example` to `.env.local` and fill in your values (never commit `.env.local`):

   ```dotenv
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   ```

   `SUPABASE_SERVICE_ROLE_KEY` is only used server-side for booking and admin writes; it is never sent to the browser.

3. Start the dev server:

   ```bash
   npm run dev
   ```

### Validation

```bash
npm test
npm run lint
npm run build
```

## WebMCP tools

Published business pages register enabled tools via `document.modelContext.registerTool()` using one shared `AbortController` (so tools unregister cleanly on unmount or capability changes). Tool calls post validated JSON to `/api/business/[slug]/agent/tools/[tool]` and force `created_via = 'webmcp'`.

| Category | Tools |
| --- | --- |
| **Discovery** | `get_business_info`, `list_services`, `get_service_details`, `recommend_service`, `list_staff`, `get_available_slots` |
| **Booking** | `create_booking`, `update_booking`, `cancel_booking` |

### Testing WebMCP locally in Chrome

1. Open `chrome://flags/#enable-webmcp-testing`.
2. Enable the flag and relaunch Chrome.
3. Open `/business/aria-hair` and inspect the registered tools with a WebMCP-capable browser agent or Chrome's Model Context Tool Inspector.

*(Production WebMCP verification requires HTTPS or the Chrome origin trial.)*

<details>
<summary><strong>Theme tokens & capability gating verification</strong></summary>

### Theme presets

Businesses pick `elegant`, `clean`, or `bold` and may override up to four validated 3- or 6-digit hex colors: `brand_primary`, `brand_accent`, `brand_background`, and `brand_dark`. Invalid or null values fall back to the preset.

### Test database-driven capability gating

Run this in the Supabase SQL editor to hide Services and Staff on `/business/aria-hair`:

```sql
update public.business_capabilities
set services_enabled = false,
    staff_enabled = false
where business_id = (
  select id from public.businesses where slug = 'aria-hair'
);
```

Refresh `/business/aria-hair`, then set both back to `true` to restore them.

</details>

## Tech stack

- **Frontend** — Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Radix UI Themes
- **Backend & DB** — Next.js route handlers, Supabase Postgres (RLS, GiST exclusion constraints)
- **Agent integration** — WebMCP (`document.modelContext`)
- **Testing & tooling** — Vitest, ESLint 9
- **Deployment** — Vercel (Next.js) + Supabase (mock mode is never used in production)

## Project structure

```text
webmcp-business-platform/
├── src/
│   ├── app/            Next.js App Router pages and API routes
│   ├── components/     Shared UI components
│   ├── features/       Domain modules (bookings, capabilities, etc.)
│   ├── lib/            Supabase clients and utilities
│   ├── themes/         Theme presets (elegant, clean, bold)
│   └── types/          Shared TypeScript types
├── supabase/
│   └── migrations/     Database schema, RLS, and booking integrity constraints
├── public/demo/        Reference business assets
├── scripts/            Dev server helper (supports --mock)
└── tests/              Vitest unit and visual tests
```

## Current limitations

- WebMCP is an experimental browser capability and is not yet universally supported.
- **Aria Hair Studio** and **Luna Wellness** are reference businesses, not live production tenants.
- The Admin Console covers business setup, capabilities, services, staff, availability, content, appearance, Human/Agent View, and publish readiness; authentication, payments, messaging, analytics, custom domains, and extra business engines are intentionally deferred.
- Production use requires deployment-specific authentication, monitoring, and abuse controls.

## License

Released under the [MIT License](LICENSE).
