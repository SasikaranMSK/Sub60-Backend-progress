# 04. Bookings, Checkout, Tracking, Comms & Claims (`/api/customers`)

> Base prefix: `/api/customers` · Swagger group: `customers`  
> Source: [`BookingEndpoints.cs`](../../Modules/Customers/Bookings/Api/BookingEndpoints.cs), [`PricingEndpoints.cs`](../../Modules/Customers/Pricing/Api/PricingEndpoints.cs), [`CheckoutEndpoints.cs`](../../Modules/Customers/Checkout/Api/CheckoutEndpoints.cs), [`TrackingEndpoints.cs`](../../Modules/Customers/Tracking/Api/TrackingEndpoints.cs), [`ChangeRequestEndpoints.cs`](../../Modules/Customers/ChangeRequests/Api/ChangeRequestEndpoints.cs), [`CommunicationEndpoints.cs`](../../Modules/Customers/Communications/Api/CommunicationEndpoints.cs), [`NotificationAndQuoteSendEndpoints.cs`](../../Modules/Customers/Communications/Api/NotificationAndQuoteSendEndpoints.cs), [`PortalCommsEndpoints.cs`](../../Modules/Customers/PortalComms/Api/PortalCommsEndpoints.cs), [`ClaimEndpoints.cs`](../../Modules/Customers/Claims/Api/ClaimEndpoints.cs).

## Implemented Feature Flows

### Flow A: Draft Booking -> Vehicle Fit -> Quote -> Confirm / Checkout
1. Load catalog & customers: `GET /api/customers/catalog`, `GET /api/customers/customers`.
2. Create draft (`Idempotency-Key` supported): `POST /api/customers/bookings` (or `POST /api/customers/my/bookings` for portal).
3. Optional draft checks & edits:
   - Edit draft: `PUT /api/customers/bookings/{bookingId}?expectedRevision={rev}`
   - Duplicate check: `GET /api/customers/bookings/{bookingId}/duplicates`
   - Vehicle fit check: `POST /api/customers/bookings/{bookingId}/vehicle-fit`
   - Multi-stop manifest issuance & read: `POST|GET /api/customers/bookings/{bookingId}/manifest` and `/manifest/pieces`
   - Consignment dangerous goods: `GET|POST /api/customers/consignments/{consignmentId}/dg-items`
4. Price booking quote:
   - `POST /api/customers/bookings/{bookingId}/quote` -> `GET /api/customers/bookings/{bookingId}/quote`
   - Staff manual quote adjustments: `POST .../quote/manual-lines` -> `POST .../quotes/{quoteId}/approve-manual`
   - Send quote email: `POST /api/customers/bookings/{bookingId}/quotes/{quoteId}/send`
5. Confirm / Checkout (creates dispatch `Job` in `/api/booking`):
   - Staff confirmation: `POST /api/customers/bookings/{bookingId}/confirm` (or credit-hold / duplicate-override `/preview` + override endpoints if flagged).
   - Or checkout flow: `GET /api/customers/bookings/{bookingId}/checkout-options` -> `POST .../quotes/{quoteId}/accept` -> `POST /api/customers/bookings/{bookingId}/checkout` (requires single `Idempotency-Key`; simulated demo payment only).

### Flow B: Live Tracking Links, Recipient Updates & Delivery Change Requests
1. Issue tracking link: `POST /api/customers/bookings/{bookingId}/tracking-links` (staff or portal `/my/bookings/...`). Token is returned once on creation.
2. Anonymous recipient tracking: `GET /api/customers/tracking/{token}`.
3. Delivery change requests: submitted via `POST /api/customers/tracking/{token}/change-requests` or `/my/bookings/{bookingId}/change-requests`, then approved/rejected by staff at `POST /api/customers/change-requests/{id}/decide`. Direct staff recipient update: `POST /api/customers/bookings/{bookingId}/stops/{stopId}/recipient`.

### Flow C: Communications, Notifications, Chat, Push, Feedback & Claims
- **Templates & outbound comms**: `/communications/templates`, `/events/{code}`, `/send`, `/retry`, `/inbound`, `/consents`, `/my/consents`, plus HMAC webhooks at `/webhooks/communications/{provider}/events` and `/inbound`.
- **In-app notifications & push**: `/notifications/me`, `/read`, `/read-all`, `/preferences/{eventCode}`, `/push-devices/me`.
- **Live chat**: `/my/chat/*` (portal) and `/chat-sessions/*` (staff reply & handover).
- **Feedback & claims**: `/my/bookings/{bookingId}/feedback`, `/tracking/{token}/feedback`, `/feedback/{feedbackId}/follow-up`, and `/claims` / `/my/claims` (+ `/media`, `/timeline`, `/decide`).

---

## Endpoints Inventory

| Method | Path (relative to `/api/customers`) | Permission / Auth | Notes |
|---|---|---|---|
| `GET` | `/catalog`, `/customers` | `customers.bookings.view` | Reference catalog & contact search |
| `GET` | `/bookings`, `/bookings/page`, `/bookings/{bookingId}` | `customers.bookings.view` | `/page` uses opaque `cursor` + `limit` (1–200) |
| `POST` / `PUT` | `/bookings`, `/bookings/{bookingId}?expectedRevision=...` | `bookings.create` / `edit` | `POST` uses `Idempotency-Key` |
| `GET` | `/bookings/{bookingId}/timeline`, `/timeline/page`, `/duplicates` | `customers.bookings.view` | Timeline supports `audience=Customer` |
| `POST` | `/bookings/{bookingId}/vehicle-fit` | `bookings.view` + Fleet view | Validates load vs selected vehicle |
| `POST` / `GET` | `/bookings/{bookingId}/manifest`, `/manifest/pieces` | Booking permissions | Multi-stop consignment manifest |
| `POST` | `/bookings/{bookingId}/rebook`, `/confirm`, `/cancel` | Booking lifecycle permissions | `/confirm` creates/links dispatch job |
| `POST` | `/bookings/{bookingId}/credit-hold-override[/preview]`, `/duplicate-override[/preview]` | Override permissions | Two-step token override |
| `POST` | `/bookings/{bookingId}/stops/{stopId}/recipient` | `customers.bookings.edit` | Staff recipient update (`Idempotency-Key`) |
| `POST` / `GET` | `/bookings/{bookingId}/quote`, `/manual-lines`, `/quotes/{quoteId}/approve-manual` | Pricing / Quotes permissions | Immutable quote per revision |
| `POST` / `GET` | `/bookings/{bookingId}/quotes/{quoteId}/send`, `/sends` | Comms / Bookings permissions | Emailable quote history |
| `GET` / `POST` | `/bookings/{bookingId}/checkout-options`, `/quotes/{quoteId}/accept`, `/checkout` | `customers.bookings.confirm` | `/checkout` requires `Idempotency-Key` |
| `GET` / `POST` | `/bookings/{bookingId}/tracking-links`, `/tracking-links/{linkId}/revoke` | Staff / Portal permissions | Also under `/my/bookings/{id}/tracking-links` |
| `GET` | `/tracking/{token}` | Anonymous | Customer-safe stops + timeline |
| `POST` / `GET` | `/tracking/{token}/change-requests`, `/my/bookings/{bookingId}/change-requests`, `/change-requests` | Anonymous token / Portal / Staff | Staff decides `/change-requests/{id}/decide` |
| `GET` / `PUT` | `/change-request-rules`, `/change-request-rules/{kind}` | Change request admin | Configurable cutoff minutes |
| `GET`/`POST`/`PUT` | `/communications/*`, `/consents`, `/my/consents`, `/webhooks/communications/{provider}/*` | `communications.*` / Portal / HMAC | Messaging, consents, webhooks |
| `GET`/`POST`/`PUT` | `/notifications/me`, `/{id}/read`, `/read-all`, `/events`, `/preferences/{eventCode}` | Authenticated | Personal inbox & preferences |
| `GET`/`POST`/`DELETE` | `/my/chat/*`, `/chat-sessions/*`, `/push-devices/me/*` | Portal / Staff / Authenticated | Live chat & push registration |
| `POST` / `GET` | `/my/bookings/{id}/feedback`, `/tracking/{token}/feedback`, `/feedback`, `/{id}/follow-up` | Portal / Token / Staff | 1–5 rating + staff follow-up |
| `POST` / `GET` | `/bookings/{id}/claims`, `/my/bookings/{id}/claims`, `/claims/*`, `/my/claims/*` | Staff / Portal | Claim submission, media, timeline, decision |

---

## Sample Request & Response Models

### `POST /api/customers/bookings/{bookingId}/confirm` -> Request (`ConfirmBookingRequest`)
```json
{
  "expectedRevision": 1,
  "expectedQuoteId": "01950000-0000-7000-8000-000000000401",
  "note": null,
  "enforceDuplicateBlock": false
}
```

### `POST /api/customers/bookings/{bookingId}/quotes/{quoteId}/accept` & `POST .../checkout`
```json
{
  "expectedBookingRevision": 1,
  "termsVersion": "2026.1"
}
```

```json
{
  "quoteId": "01950000-0000-7000-8000-000000000401",
  "expectedBookingRevision": 1,
  "mode": "MockCard",
  "simulatedOutcome": "Success",
  "acceptedTermsVersion": "2026.1",
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440000"
}
```

### `POST /api/customers/bookings/{bookingId}/tracking-links` -> Request & `GET /tracking/{token}` Response
```json
{
  "linkScope": "Full",
  "allowChanges": true,
  "recipientName": "Taylor Warehouse",
  "recipientEmail": "receiving@example.com",
  "recipientPhone": "+61400999888",
  "expiresInHours": 72
}
```

```json
{
  "bookingReference": "S60-20261224-0001",
  "status": "Confirmed",
  "serviceTypeCode": "STANDARD",
  "linkScope": "Full",
  "allowChanges": true,
  "requestedPickupAt": "2026-12-24T09:00:00+10:00",
  "requiredDeliveryAt": "2026-12-24T17:00:00+10:00",
  "isStaleEta": false,
  "totalPieces": 2,
  "stops": [
    {
      "sequence": 1,
      "kind": "Pickup",
      "suburb": "Brisbane",
      "state": "QLD",
      "postcode": "4000",
      "windowFrom": "2026-12-24T09:00:00+10:00",
      "windowTo": "2026-12-24T10:00:00+10:00",
      "operationalStatus": "Completed",
      "arrivedAt": "2026-12-24T09:12:00+10:00",
      "completedAt": "2026-12-24T09:20:00+10:00"
    }
  ],
  "timeline": []
}
```
