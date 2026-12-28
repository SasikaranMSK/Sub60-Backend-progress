# Frontend API guide

This folder documents the backend API that is implemented in this repository,
organized around the user flows and module areas that call it. It is not a
promise that every screen or endpoint in the product Blueprint is implemented.
The API itself is the source of truth; use the running Swagger UI (`/swagger`)
for the complete operation list, parameter constraints, and response schemas.

## Start here

- [User flows](USER-FLOWS.md) gives an overview of cross-module journeys.
- [CRUD and data contracts](CRUD-AND-DATA.md) summarizes key write/read
  semantics, aggregate rules, and error handling.
- [Seed and sample data](SEED-AND-SAMPLE-DATA.md) documents the reference seed
  and sample records currently loaded in `sub60_dev`.
- [Mobile quick-unlock guide](MOBILE-QUICK-UNLOCK.md) covers Fingerprint, Face ID,
  PIN, and Pattern authentication (`/api/auth/mobile`).

## Feature flow guides (all currently implemented modules)

| Guide | Covered Modules / Prefixes | Focus |
|---|---|---|
| [01. Auth, Users, Roles & MFA](01-auth-users-and-access.md) | `/api/auth` | Self-register, email verify, login, browser CSRF, MFA step-up, users & roles |
| [02. Customer Accounts, Registrations & Portal](02-accounts-portal-and-crm.md) | `/api/customers` | Registrations, accounts CRUD, approval & standing, preferred payment type, portal `/my` & grants |
| [03. Pricing, Quick Quotes, Catalog, Places & Slots](03-pricing-catalog-places-and-slots.md) | `/api/customers` | Service/pallet types, pricing versions, public/portal/staff quick quotes, promos, surge, slots, places, schedules |
| [04. Bookings, Checkout, Tracking, Comms & Claims](04-bookings-checkout-and-tracking.md) | `/api/customers` | Drafts, vehicle fit, quotes, confirm/checkout, tracking links, change requests, comms, notifications, chat, claims |
| [05. Fleet, Drivers, Calendars, Vehicles & Carriers](05-fleet-drivers-vehicles-and-carriers.md) | `/api/fleet` | Drivers, availability calendar, shifts, breaks, unavailability, work patterns, vehicles + `homeDepotId`, providers, carriers |
| [06. Jobs, Dispatch, Routing & Allocation Policies](06-jobs-dispatch-routing-and-policies.md) | `/api/booking`, `/api/dispatch`, `/api/routing`, `/api/policies`, `/api/demo` | Operational jobs, dispatch board, preview/assign, route editing, stop exceptions, problem inbox, simulator |
| [07. Driver App, POD, Scans, Lockers, COD, NFC & Offline](07-driver-app-pod-offline-and-custody.md) | `/api/dispatch`, `/api/customers`, `/api/fleet` | Runsheet, offers, stop progress, POD/condition photos, barcode scans, measurements, lockers, COD, NFC, voice, offline sync |
| [08. Depot Network, Custody & Line-Haul](08-depot-custody-and-linehaul.md) | `/api/depot` | Depots, bays/locations, piece custody scans, dwell inventory & alerts, manifests, containers, transfers |
| [09. Finance, Invoicing, Pay Runs & Profitability](09-finance-invoicing-payruns-and-profitability.md) | `/api/finance` | Invoice runs, invoices, credit notes, payments, cash recon, pay runs, contractor compliance/TPAR, job costs, margins, size adjustments |
| [10. Integrations, Reporting, Governance, Media & System](10-integrations-reporting-governance-media-system.md) | `/api/integrations`, `/api/reporting`, `/api/governance`, `/api/media`, `/api/system` | Carrier bookings, AI/voice intake, CSV imports, ops/finance/CO2/audit reports, policies/privacy/SSO, media library, outbox |

## Base URL and module prefixes

Every HTTP endpoint is under `/api` (mounted in [`Api/Program.cs`](../../Api/Program.cs)):

| API prefix | Swagger group | User area |
|---|---|---|
| `/api/auth` | `auth` | Sign-in, sign-up, browser CSRF session, MFA step-up, users and roles |
| `/api/customers` | `customers` | Accounts, registrations, portal, booking, pricing, quick quotes, checkout, tracking, support |
| `/api/fleet` | `fleet` | Drivers, shift calendars, vehicles (`homeDepotId`), models/types, providers, partner carriers |
| `/api/booking` | `booking` | Jobs, manifests, stop instructions, piece custody lookup |
| `/api/dispatch` | `dispatch` | Dispatch board, assignment, route editing, exceptions, problems, driver app, offline sync |
| `/api/routing` | `routing` | Route versions and stop locks |
| `/api/policies` | `policies` | Allocation policy versions |
| `/api/finance` | `finance` | Invoicing, payments, statements, pay runs, contractor compliance, job profitability, size adjustments |
| `/api/depot` | `depot` | Depots, locations, piece custody scans, dwell alerts, manifests, containers, line-haul transfers |
| `/api/integrations` | `integrations` | External carrier quotes/bookings/tracking, AI & voice intake, flights, API clients, webhooks, CSV imports |
| `/api/reporting` | `reporting` | Operations, finance ledger, provider/driver/claims, CO2 emissions, and audit reports (JSON + CSV) |
| `/api/governance` | `governance` | Runtime settings, sequences, policy documents, OAIC privacy/NDB, backups/DR, security/SSO, branding |
| `/api/demo` | `dispatch` | Simulation clock and road-closure demo controls (when enabled) |
| `/api/media` | `media` | Media library upload, metadata, signed links, public/private content |
| `/api/system` | `system` | Service info, health/outbox inspection and requeue |

## Frontend integration rules

- **Authentication is not interchangeable.** Native/API clients use `/api/auth`
  bearer + refresh tokens. Browser clients should use `/api/auth/browser` cookie
  endpoints, fetching `/api/auth/browser/antiforgery/token` and attaching
  `X-CSRF-Token` on protected writes.
- **Authorization is enforced by endpoint.** Bootstrap with `GET /api/auth/me`
  and `GET /api/auth/permissions`; elevated admin/restricted actions additionally
  require `"auth.step-up"` (obtain via `POST /api/auth/mfa/step-up`).
- **Use the shared error contract.** Errors return `application/problem+json`
  with `code`, `message`, optional `fieldErrors`, and `traceId`.
- **Use an idempotency key on retryable writes.** Send one client-generated
  value in `Idempotency-Key` per user action; reuse only when retrying that exact
  intent.
- **Cursor pagination is opaque.** Omit `cursor` on page 1; resend `nextCursor`
  verbatim with the exact same actor and query filters.
- **Use UTC / explicit-offset ISO-8601 timestamps.** Business dates in
  Australia/Brisbane apply where documented (shifts, slots, ops reports).
- **No real payment is processed.** Checkout uses simulated outcomes only;
  never collect or transmit card numbers, expiry, or CVV.
