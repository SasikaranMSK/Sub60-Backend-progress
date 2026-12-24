# Implemented user flows

All paths below are relative to `/api`. Use Swagger for exact parameter,
response and authorization metadata. The linked endpoint files contain the
authoritative handler/request names.

## 1. Sign up, sign in and bootstrap

### Public customer sign-up

1. `POST /auth/self-register` with first name, email, phone and password.
2. User follows the verification link; the API serves the email verification
   page and verifies the token through `/auth/verify-email`.
3. If needed, `POST /auth/resend-verification` with the email.
4. Sign in with `POST /auth/login-with-email`; use `/auth/refresh-token` to
   rotate a refresh token.
5. On authenticated app startup call `GET /auth/me` and
   `GET /auth/permissions`.

Password recovery uses `POST /auth/password/forgot` and
`POST /auth/password/reset`. The forgot-password response is intentionally
indistinguishable for known and unknown emails.

### Browser session

Browser UI uses `/auth/browser/login`, `/auth/browser/refresh`,
`/auth/browser/antiforgery/token` and `/auth/browser/logout`. Keep the cookies
and antiforgery token handling in the browser transport; do not substitute the
bearer-token flow.

### Staff access administration

Staff user CRUD and role membership live under `/auth/users`; role and
permission/claim management lives under `/auth/roles`. MFA setup and
step-up/enable/disable operations are under `/auth/mfa/*`. These are
permission-gated admin actions; read endpoint metadata before exposing them.

Implementation: [`AuthApiEndpoints.cs`](../../Modules/Auth/Auth/Api/AuthApiEndpoints.cs),
[`BrowserAuthApiEndpoints.cs`](../../Modules/Auth/Auth/Api/BrowserAuthApiEndpoints.cs),
[`MfaApiEndpoints.cs`](../../Modules/Auth/Auth/Api/MfaApiEndpoints.cs),
[`UserManagementEndpoints.cs`](../../Modules/Auth/Users/Api/UserManagementEndpoints.cs),
[`RoleManagementEndpoints.cs`](../../Modules/Auth/Auth/Api/RoleManagementEndpoints.cs).

## 2. Customer account application and portal access

### Customer registration review

Staff create an application with `POST /customers/registrations`, list/filter
applications with `GET /customers/registrations`, then approve or reject with
`POST /customers/registrations/{id}/approve` or `/reject`. Include the decision
reason in the request. Application submission supports `Idempotency-Key`.
Approval is a staff credit decision; it is not the public sign-up endpoint.

### Customer portal

After sign-in, load `GET /customers/my/profile` to obtain the profile and
granted billing accounts. The portal can:

- browse/create saved addresses at `/customers/my/addresses`;
- list, read and timeline its own bookings at
  `/customers/my/bookings[/{bookingId}]`;
- create a booking draft at `POST /customers/my/bookings`;
- obtain/read a quote at `POST` / `GET
  /customers/my/bookings/{bookingId}/quote`;
- confirm or cancel its own eligible draft at
  `/customers/my/bookings/{bookingId}/confirm` or `/cancel`.

Portal booking ownership and account grants are enforced server-side. The
staff-facing grant lifecycle is
`GET|POST|DELETE /customers/portal-users/{portalUserId}/accounts[/{accountId}]`.

Implementation: [`RegistrationEndpoints.cs`](../../Modules/Customers/Registrations/RegistrationEndpoints.cs),
[`PortalEndpoints.cs`](../../Modules/Customers/Portal/Api/PortalEndpoints.cs).

## 3. Quick quote to booking to checkout

### Quick quote

1. Create a quote with `POST /customers/public/quick-quotes` (anonymous),
   `/customers/my/quick-quotes` (portal) or `/customers/quick-quotes` (staff).
2. Public callers must retain the returned one-time access token and send it as
   `X-Quote-Token` when reading `GET /customers/public/quick-quotes/{quoteId}`.
   Never put that bearer token in a URL or analytics.
3. Portal users list/read quotes, explicitly accept a quote with
   `POST /customers/my/quick-quotes/{quoteId}/accept`, then convert it with
   `/convert`. Staff can reprice, approve manual lines and convert under the
   staff routes.
4. Conversion creates one draft booking; it does not confirm or dispatch it.
   Reuse `Idempotency-Key` if retrying a conversion.

### Staff booking

1. Load `GET /customers/catalog` and, as needed, search contacts with
   `GET /customers/customers`.
2. Create a draft using `POST /customers/bookings` with
   `Idempotency-Key`. Portal drafts use the portal route above.
3. Read the created booking at `GET /customers/bookings/{bookingId}`. A
   customer can edit an unconfirmed draft with
   `PUT /customers/bookings/{bookingId}?expectedRevision={revision}`.
4. Obtain/refresh the quote with
   `POST /customers/bookings/{bookingId}/quote`; read it with
   `GET /customers/bookings/{bookingId}/quote`.
   Confirm only the revision and quote that the user reviewed. The booking
   endpoint also provides duplicate and vehicle-fit previews.
5. Confirm with `POST /customers/bookings/{bookingId}/confirm`, sending
   `expectedRevision` and `expectedQuoteId` where applicable. If confirmation
   requires a credit-hold or duplicate override, call the corresponding
   `.../preview` endpoint first, then submit its confirmation token with the
   same inputs. A successful confirmation creates/links the dispatch job.
6. Checkout users first read
   `GET /customers/bookings/{bookingId}/checkout-options`, accept a READY quote
   with `POST /customers/bookings/{bookingId}/quotes/{quoteId}/accept`, then
   submit `/checkout` with the quote ID, booking revision, mode and accepted
   terms version. `Idempotency-Key` is required. The demo never charges money.

### Tracking

Authorized staff or a portal owner issues a revocable link through
`POST /customers/bookings/{bookingId}/tracking-links`; listing returns link
metadata, not the bearer token. Revoke with
`POST /customers/tracking-links/{linkId}/revoke`. The anonymous consumer reads
`GET /customers/tracking/{token}` and receives only customer-safe milestones
and masked stop summaries.

Implementation: [`QuickQuoteEndpoints.cs`](../../Modules/Customers/QuickQuotes/Api/QuickQuoteEndpoints.cs),
[`BookingEndpoints.cs`](../../Modules/Customers/Bookings/Api/BookingEndpoints.cs),
[`PortalEndpoints.cs`](../../Modules/Customers/Portal/Api/PortalEndpoints.cs),
[`CheckoutEndpoints.cs`](../../Modules/Customers/Checkout/Api/CheckoutEndpoints.cs),
[`TrackingEndpoints.cs`](../../Modules/Customers/Tracking/Api/TrackingEndpoints.cs).

## 4. Staff customer/account management

Use `GET /customers/accounts/search` for the cursor-paged directory and
`GET /customers/accounts/{accountId}` for details. Save/create by account code
with `PUT /customers/accounts/by-code/{accountCode}`. This save does **not**
change standing, credit limit or book-on-account; those use the separate
audited `/standing` action. Archive/restore are explicit actions and preserve
history. Address books, contacts, pricing agreement review, balances and
monthly activity are separate subresources/actions.

Configuration and lookup flows also include:

- services, pallet types and booking reference catalog under `/customers`;
- versioned pricing and service policy operations;
- delivery-slot patterns, materialization, availability and booking
  reservation;
- recurring booking schedules;
- pickup points and places/operating hours;
- promotions and surge rules.

Implementation: [`AccountEndpoints.cs`](../../Modules/Customers/Accounts/Api/AccountEndpoints.cs),
[`ServicePolicyEndpoints.cs`](../../Modules/Customers/Services/Api/ServicePolicyEndpoints.cs),
[`PricingEndpoints.cs`](../../Modules/Customers/Pricing/Api/PricingEndpoints.cs),
[`DeliverySlotEndpoints.cs`](../../Modules/Customers/Slots/Api/DeliverySlotEndpoints.cs),
[`BookingScheduleEndpoints.cs`](../../Modules/Customers/Schedules/Api/BookingScheduleEndpoints.cs),
[`PlaceEndpoints.cs`](../../Modules/Customers/Places/Api/PlaceEndpoints.cs),
[`PickupPointEndpoints.cs`](../../Modules/Customers/PickupPoints/Api/PickupPointEndpoints.cs).

## 5. Dispatch and route operations

Dispatcher clients load the board summary, drivers, jobs, routes and exceptions
from `GET /dispatch/board/*`. Assignment and reassignment are preview-then-write:

1. `POST /dispatch/jobs/{jobId}/assign/preview` or
   `/reassign/preview` to review candidates and constraints.
2. Submit the corresponding `/assign` or `/reassign` write with the reviewed
   identifiers and `Idempotency-Key`.
3. Route editing uses reorder/optimize/restore preview endpoints before
   `POST /dispatch/routes/{routeId}/publish`; publish the returned expected
   route version, and reuse the idempotency key on retry.
4. Exceptions and operational problems use their own acknowledge, resolve,
   replan, snooze, dismiss or apply-fix actions. Do not model these as generic
   CRUD deletes.

Read route history and manage stop locks under `/routing/routes/{routeId}`.
Allocation policy is versioned under `/policies/allocation`; draft, activate
and approve operations have distinct state transitions.

Implementation: [`DispatchApiEndpoints.cs`](../../Modules/Dispatch/Board/Api/DispatchApiEndpoints.cs),
[`AllocationEndpoints.cs`](../../Modules/Dispatch/Allocation/Api/AllocationEndpoints.cs),
[`ReassignmentEndpoints.cs`](../../Modules/Dispatch/Reassignment/Api/ReassignmentEndpoints.cs),
[`RouteEditEndpoints.cs`](../../Modules/Dispatch/Editing/Api/RouteEditEndpoints.cs),
[`StopExceptionEndpoints.cs`](../../Modules/Dispatch/StopExceptions/Api/StopExceptionEndpoints.cs),
[`DispatchProblemEndpoints.cs`](../../Modules/Dispatch/Problems/Api/DispatchProblemEndpoints.cs),
[`RouteApiEndpoints.cs`](../../Modules/Routing/Routes/Api/RouteApiEndpoints.cs),
[`AllocationPolicyEndpoints.cs`](../../Modules/Policies/Allocation/Api/AllocationPolicyEndpoints.cs).

## 6. Driver app

Driver endpoints are authenticated and commonly require both the driver role
and a specific permission. The normal online flow is:

1. Enroll the device with `/fleet/driver/me/devices`, retaining the returned
   device token securely; send it as `X-Driver-Device-Token` to device-token
   endpoints.
2. Fetch `/dispatch/driver/me/runsheet` and `/fleet/driver/me/shift` /
   `/fleet/driver/me/calendar` as needed.
3. Respond to offers using `/dispatch/driver/me/offers/{offerId}/respond`.
4. Record stop progress through `/dispatch/driver/me/stops/{stopId}/progress`
   and the specific partial-delivery, safe-place, failed-attempt or failed-
   pickup action as appropriate.
5. Upload POD and other evidence as multipart form data through
   `/customers/driver/me/stops/{stopId}/pod`, then use stop scan, pickup
   condition, recipient identity/OTP, locker and cash-on-delivery actions where
   the run requires them.

For disconnected operation, obtain a bounded sync pack, persist each client
event's idempotency key, submit the batch to `/dispatch/driver/me/offline/sync`,
and reconcile the returned receipts/conflicts. Do not treat queued events as
committed until the server returns their receipt.

Implementation: [`DriverRunsheetEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverRunsheetEndpoints.cs),
[`DriverStopProgressEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverStopProgressEndpoints.cs),
[`DriverOfflineEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverOfflineEndpoints.cs),
[`DriverDeviceEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverDeviceEndpoints.cs),
[`AttachmentEndpoints.cs`](../../Modules/Customers/Attachments/Api/AttachmentEndpoints.cs).

## 7. Fleet administration and lifecycle

Driver and vehicle lists use bounded cursor pagination. Read details, save by
stable driver number or vehicle registration, and use explicit archive/restore
actions. Vehicle capacity is not operational until verified; declared payload
values alone do not enable assignment. Driver availability, shift calendars,
credentials, groups, work patterns, providers and carrier configuration have
their own endpoints and permissions.

Implementation: [`DriverProfileEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverProfileEndpoints.cs),
[`DriverApiEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverApiEndpoints.cs),
[`VehicleEndpoints.cs`](../../Modules/Fleet/Vehicles/Api/VehicleEndpoints.cs),
[`VehicleModelEndpoints.cs`](../../Modules/Fleet/Vehicles/Api/VehicleModelEndpoints.cs),
[`ProviderEndpoints.cs`](../../Modules/Fleet/Providers/Api/ProviderEndpoints.cs),
[`CarrierEndpoints.cs`](../../Modules/Fleet/Carriers/Api/CarrierEndpoints.cs).

## 8. Other implemented customer and support operations

The following are also part of the current registered API; consult their
endpoint source and Swagger contracts when implementing the matching screens:

- Claims, change requests, communications, notification inbox and consent:
  [`ClaimEndpoints.cs`](../../Modules/Customers/Claims/Api/ClaimEndpoints.cs),
  [`ChangeRequestEndpoints.cs`](../../Modules/Customers/ChangeRequests/Api/ChangeRequestEndpoints.cs),
  [`CommunicationEndpoints.cs`](../../Modules/Customers/Communications/Api/CommunicationEndpoints.cs),
  [`NotificationAndQuoteSendEndpoints.cs`](../../Modules/Customers/Communications/Api/NotificationAndQuoteSendEndpoints.cs).
- Booking attachments, POD, scans, piece measurements, COD and locker/NFC:
  [`AttachmentEndpoints.cs`](../../Modules/Customers/Attachments/Api/AttachmentEndpoints.cs),
  [`BookingPieceScanEndpoints.cs`](../../Modules/Customers/Bookings/Api/BookingPieceScanEndpoints.cs),
  [`PieceMeasurementEndpoints.cs`](../../Modules/Customers/Bookings/Api/PieceMeasurementEndpoints.cs),
  [`CashOnDeliveryEndpoints.cs`](../../Modules/Customers/CashOnDelivery/CashOnDeliveryEndpoints.cs),
  [`LockerEndpoints.cs`](../../Modules/Customers/Lockers/LockerEndpoints.cs),
  [`NfcEndpoints.cs`](../../Modules/Customers/Nfc/NfcEndpoints.cs).
- Media library/content: [`MediaApiEndpoints.cs`](../../Modules/Media/Media/Api/MediaApiEndpoints.cs),
  [`MediaContentEndpoints.cs`](../../Modules/Media/Media/Api/MediaContentEndpoints.cs).
- Job and system operations: [`JobApiEndpoints.cs`](../../Modules/Booking/Jobs/Api/JobApiEndpoints.cs),
  [`SystemEndpoints.cs`](../../Api/System/SystemEndpoints.cs),
  [`OutboxEndpoints.cs`](../../Api/System/OutboxEndpoints.cs).

These operations are not interchangeable with the booking/account CRUD
endpoints. Follow their own multipart, ownership, retention and lifecycle
contracts.
