# CRUD endpoints and data contracts

This is a frontend-oriented index of the principal resource contracts. Route
prefixes are relative to `/api`. For every request/response field, enum,
validation rule and generated schema, use the referenced request/response type
and the live Swagger document.

## Resource lifecycle summary

| Resource | Create/read/update | Delete or state change | Important semantics |
|---|---|---|---|
| Booking | `POST /customers/bookings`, `GET /customers/bookings/{id}`, `PUT /customers/bookings/{id}?expectedRevision=...` | Confirm, cancel, recipient update; not hard-delete | Draft revision protects edits/confirmation; all edits require a fresh quote |
| Quick quote | `POST /customers/quick-quotes` or `/public/quick-quotes`; list/read under the same channel | Reprice creates a new immutable quote; accept/convert are explicit | Public access token is bearer material; conversion creates a draft |
| Account | `PUT /customers/accounts/by-code/{code}`, `GET /customers/accounts/{id}` | Archive/restore; standing is an audited separate update | Aggregate save does not alter credit or standing |
| Driver | `PUT /fleet/drivers/by-number/{number}`, read by ID or number | Archive/restore; separate credentials, hold, availability and conduct actions | Supplied address/contact collections replace those collections; null leaves them unchanged |
| Vehicle | `PUT /fleet/vehicles/by-registration/{registration}`, read by ID or registration | Archive/restore; capacity verification is a separate action | A newly saved vehicle is pending verification |
| Media | `POST /media`, `GET /media/{id}`, `PUT /media/{id}` | `POST /media/{id}/delete` | Upload is multipart; access/download links are separate operations |
| Portal account grant | `POST /customers/portal-users/{userId}/accounts/{accountId}` | `DELETE` on same path | Scoped grant is the source of portal account ownership |

Several resources use `PUT` upsert endpoints or lifecycle actions rather than
generic `POST/GET/PUT/DELETE` CRUD. Do not create a client abstraction that
assumes a universal CRUD contract.

## Booking draft: create, read, update and transition

### Create

`POST /customers/bookings`

Headers:

```http
Authorization: Bearer <access-token>
Content-Type: application/json
Idempotency-Key: <clientRequestId>
```

Example request (standard one-pickup/one-delivery form):

```json
{
  "serviceTypeCode": "STANDARD",
  "requestedPickupAt": "2026-12-24T09:00:00+10:00",
  "pickupLatestAt": "2026-12-24T10:00:00+10:00",
  "requiredDeliveryAt": "2026-12-24T17:00:00+10:00",
  "customer": {
    "name": "Alex Customer",
    "email": "alex@example.test",
    "phone": "+61730000000",
    "companyName": "Example Co"
  },
  "businessAccountId": null,
  "customerPoReference": "PO-1042",
  "pickup": {
    "label": "Warehouse",
    "formattedAddress": "1 Example Street, Brisbane QLD 4000",
    "suburb": "Brisbane",
    "state": "QLD",
    "postcode": "4000",
    "latitude": -27.4698,
    "longitude": 153.0251,
    "source": "Manual",
    "handling": {},
    "authorityToLeave": false
  },
  "delivery": {
    "label": "Receiving",
    "formattedAddress": "2 Sample Road, Brisbane QLD 4000",
    "suburb": "Brisbane",
    "state": "QLD",
    "postcode": "4000",
    "latitude": -27.4705,
    "longitude": 153.0260,
    "source": "Manual",
    "handling": {},
    "authorityToLeave": false
  },
  "items": [
    {
      "quantity": 1,
      "description": "Carton",
      "length": 40,
      "width": 30,
      "height": 20,
      "lengthUnit": "Cm",
      "weightPerUnit": 5,
      "weightUnit": "Kg",
      "fragile": false,
      "oversized": false,
      "stackable": true,
      "specialHandling": false,
      "freightClasses": []
    }
  ]
}
```

`stops`, when supplied, is the ordered manifest stop list and replaces the
`pickup`/`delivery` inputs. Items may specify pickup/delivery sequence against
that list. Use the exact units/enums exposed by Swagger. Do not infer an
airport stop from an address; airport fields are explicit.

### Read and update

- Read: `GET /customers/bookings/{bookingId}`.
- Update a draft: `PUT /customers/bookings/{bookingId}?expectedRevision={draftRevision}`
  with the same request schema as create. Only unconfirmed bookings are
  editable; after a change, obtain a new quote.
- List: `GET /customers/bookings/page` with filters and optional `limit` /
  `cursor`. The current list contract documents `limit` 1–200, default 50;
  first request omits cursor and subsequent requests reuse `nextCursor` with
  the same filters and login.

The read DTO includes identity/status, channel, service, customer/account,
revision, quote ID, dispatch handoff, timestamps, locations, ordered stops and
items. Create returns a booking resource DTO, not only an ID. See
[`CreateBookingRequest`](../../Modules/Customers/Bookings/Api/Requests/CreateBookingRequest.cs)
and [`BookingResponse`](../../Modules/Customers/Bookings/Api/Responses/BookingResponse.cs).

### Lifecycle writes

| Intent | Endpoint | Client must preserve |
|---|---|---|
| Confirm | `POST /customers/bookings/{id}/confirm` | `expectedRevision`, reviewed `expectedQuoteId`, `Idempotency-Key` |
| Cancel pre-confirmation | `POST /customers/bookings/{id}/cancel` | Required cancellation reason |
| Rebook into a new draft | `POST /customers/bookings/{id}/rebook` | One idempotency key per rebook intent |
| Issue manifest | `POST /customers/bookings/{id}/manifest?expectedRevision=...` | Revision and same idempotency key on retry |
| Update recipient on unfinished stop | `POST /customers/bookings/{id}/stops/{stopId}/recipient` | Stop ID and idempotency key |
| Read timeline | `GET /customers/bookings/{id}/timeline` | `audience=Customer` when using customer-visible view |

The backend has separate preview/confirm endpoints for credit-hold and duplicate
overrides. Never skip the preview or reuse its token after changing the reviewed
booking inputs.

Implementation: [`BookingEndpoints.cs`](../../Modules/Customers/Bookings/Api/BookingEndpoints.cs).

## Quick quote data

Quick quote creation requires `serviceCode`, `pickup`, `delivery` and `items`.
Stops use postcode or suburb (postcode must be four digits); coordinates must
be supplied as a pair. Items carry quantity, dimensions in cm, kg weight,
pallet information and handling flags. Optional account, pickup/delivery
windows, vehicle type, dangerous-goods flag and notes are channel-dependent.

The response is an immutable priced snapshot: quote number/status/channel,
account/service, stop summaries, price basis, totals, validity, reason codes,
assumptions, item lines and pricing lines. Repricing produces a superseding
quote; it does not mutate an accepted booking price. Public responses may
include a bearer access token once.

See the request and response records in
[`QuickQuoteHandlers.cs`](../../Modules/Customers/QuickQuotes/Application/QuickQuoteHandlers.cs).

## Account data

`PUT /customers/accounts/by-code/{accountCode}` saves the account aggregate.
The request includes `companyName` and optional kind/legal/ABN/customer group,
addresses, contacts, billing, pricing agreements, sales, dispatch preferences,
balance snapshot and monthly activity. Semantics are intentionally mixed:

- `null` section leaves that section untouched;
- provided `addresses` and `contacts` replace their sets;
- pricing agreements merge by start date; monthly activity merges by month;
- status, credit limit and `canBookOnAccount` are not changed by this endpoint.

Read account details from `GET /customers/accounts/{accountId}`. Use
`PUT /customers/accounts/{accountId}/standing` for a separate, audited credit
decision, and `/archive` or `/restore` for archival. Batch import has separate
`/accounts/batch/preview` and `/accounts/batch` endpoints.

See [`SaveAccountRequest`](../../Modules/Customers/Accounts/Api/Requests/SaveAccountRequest.cs)
and [`AccountEndpoints.cs`](../../Modules/Customers/Accounts/Api/AccountEndpoints.cs).

## Fleet data

### Driver

`PUT /fleet/drivers/by-number/{driverNumber}` accepts a `SaveDriverRequest`
containing `displayName`, group/name/badge/starting suburb and optional hold,
addresses, contact points, credentials, engagements, pay profile, personal
details, notes and current vehicle registration. Omitted/null sections are
left unchanged; supplied address/contact collections replace their sets;
credentials and engagements merge by their keys; notes append (duplicate notes
are ignored). The write returns a driver resource. Detail reads are available
by driver ID or driver number. Use explicit archive/restore and separate
credential/hold/availability actions.

See [`SaveDriverRequest`](../../Modules/Fleet/Drivers/Api/Requests/SaveDriverRequest.cs)
and [`DriverProfileEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverProfileEndpoints.cs).

### Vehicle

`PUT /fleet/vehicles/by-registration/{registration}` accepts optional model ID,
fleet/dispatch numbers, make/model/year, registration expiry, declared weight
and volume, equipment codes and devices. Null model/equipment/device sections
leave their existing values unchanged; provided collections replace them.
New vehicles remain `PENDING_VERIFICATION` until capacity verification.
Read detail by vehicle ID or registration; archive/restore are explicit actions.

See [`SaveVehicleRequest`](../../Modules/Fleet/Vehicles/Api/Requests/SaveVehicleRequest.cs)
and [`VehicleEndpoints.cs`](../../Modules/Fleet/Vehicles/Api/VehicleEndpoints.cs).

## Checkout data

Checkout options include the active quote, terms version/text, acceptance,
available modes and blockers. The accept body is
`{ "expectedBookingRevision": 1, "termsVersion": "<version from options>" }`.
Checkout body shape:

```json
{
  "quoteId": "00000000-0000-0000-0000-000000000001",
  "expectedBookingRevision": 1,
  "mode": "MockCard",
  "simulatedOutcome": "Success",
  "acceptedTermsVersion": "<version from checkout options>",
  "idempotencyKey": "<same value as Idempotency-Key header>"
}
```

Send exactly one `Idempotency-Key` header and reuse it for retries of that
action. `simulatedOutcome` is only for the mock-card path. There is no card
number, expiry or CVV field. `realMoneyCharged` is always false in the response.

See [`CheckoutRequests.cs`](../../Modules/Customers/Checkout/Api/Requests/CheckoutRequests.cs)
and [`CheckoutResponses.cs`](../../Modules/Customers/Checkout/Api/Responses/CheckoutResponses.cs).

## Files and multipart requests

Media/POD upload operations use `multipart/form-data`, not JSON. Follow the
endpoint-specific names for `file`, `category`, title/description and related
form fields. Media content links are separate from metadata reads; signed links
may expire. Customer attachments enforce visibility/retention rules. Do not
persist signed URLs as durable identifiers.

See [`AttachmentEndpoints.cs`](../../Modules/Customers/Attachments/Api/AttachmentEndpoints.cs),
[`MediaApiEndpoints.cs`](../../Modules/Media/Media/Api/MediaApiEndpoints.cs).

## API-wide error handling

Expected validation, authorization, missing-resource and conflict outcomes
return problem responses. Typical client behavior:

- `400`: show field validation errors; preserve `fieldErrors` when present.
- `401`: refresh/sign in using the appropriate native or browser flow.
- `403`: show access denied; do not retry unchanged.
- `404`: handle missing or out-of-scope resource without exposing data.
- `409`: reload the resource and ask the user to review before resubmitting.
- `422`: show the endpoint's business-rule message and keep the form state.
- `500`: show a generic failure and provide `traceId` for support.

Use the stable `code`, not HTTP message text, for branching. See
[`docs/CONVENTIONS.md`](../CONVENTIONS.md#api-error-contract).
