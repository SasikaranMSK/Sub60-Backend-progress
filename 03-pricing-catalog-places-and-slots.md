# 03. Pricing, Quick Quotes, Catalog, Places, Slots & Schedules (`/api/customers`)

> Base prefix: `/api/customers` · Swagger group: `customers`  
> Source: [`ServiceTypeEndpoints.cs`](../../Modules/Customers/Catalog/Api/ServiceTypeEndpoints.cs), [`PalletTypeEndpoints.cs`](../../Modules/Customers/Catalog/Api/PalletTypeEndpoints.cs), [`ReferenceCatalogEndpoints.cs`](../../Modules/Customers/Catalog/Api/ReferenceCatalogEndpoints.cs), [`ServicePolicyEndpoints.cs`](../../Modules/Customers/Services/Api/ServicePolicyEndpoints.cs), [`PricingEndpoints.cs`](../../Modules/Customers/Pricing/Api/PricingEndpoints.cs), [`QuickQuoteEndpoints.cs`](../../Modules/Customers/QuickQuotes/Api/QuickQuoteEndpoints.cs), [`PromoAndSurgeEndpoints.cs`](../../Modules/Customers/Promotions/Api/PromoAndSurgeEndpoints.cs), [`DeliverySlotEndpoints.cs`](../../Modules/Customers/Slots/Api/DeliverySlotEndpoints.cs), [`PlaceEndpoints.cs`](../../Modules/Customers/Places/Api/PlaceEndpoints.cs), [`PickupPointEndpoints.cs`](../../Modules/Customers/PickupPoints/Api/PickupPointEndpoints.cs), [`BookingScheduleEndpoints.cs`](../../Modules/Customers/Schedules/Api/BookingScheduleEndpoints.cs).

## Implemented Feature Flows

### Flow A: Reference Catalog, Service Policies & Pricing Versions
1. Read reference lookups: `GET /api/customers/catalog`, `/service-types`, `/pallet-types`, `/catalog/dg-classes`, `/catalog/failure-reasons` (`POST /catalog/seed-reference-defaults` seeds defaults).
2. Manage service policies: `GET /api/customers/service-policies`, `POST /service-policies/drafts`, `PUT /service-policies/versions/{versionId}`, `POST .../activate`, and `POST .../evaluate`.
3. Manage pricing versions & partner rate drafts:
   - `GET /api/customers/pricing`
   - `POST /api/customers/pricing/seed-partner-draft`
   - `POST /api/customers/pricing/drafts/preview` -> `POST /api/customers/pricing/drafts` (supports `Idempotency-Key`) -> `PUT /api/customers/pricing/versions/{versionId}` -> `POST /api/customers/pricing/versions/{versionId}/activate`
   - Simulation: `POST /api/customers/pricing/versions/{versionId}/preview` or `/quote-preview`.

### Flow B: Quick Quotes (Anonymous, Portal & Staff)
1. **Anonymous**: `POST /api/customers/public/quick-quotes` returns an immutable `QuickQuoteResponse` with a one-time `publicAccessToken`; subsequent reads use `GET /api/customers/public/quick-quotes/{quoteId}` with header `X-Quote-Token`.
2. **Portal**: `POST /api/customers/my/quick-quotes` -> `GET /api/customers/my/quick-quotes` -> `POST .../accept` -> `POST .../convert` (header `Idempotency-Key`) creates one draft booking.
3. **Staff**: `POST /api/customers/quick-quotes` -> `POST .../reprice` (creates superseding immutable quote with optional manual adjustments) -> `POST .../approve` (two-person approval for manual lines) -> `POST .../convert` (creates draft booking).

### Flow C: Promo Codes, Surge Rules, Delivery Slots, Places, Pickup Points & Schedules
1. **Promos & Surge**: Manage `/promos`, apply/remove promo on `/bookings/{id}/promo` or `/my/bookings/{id}/promo`; create capped `/pricing/surge-rules` and approve with `"auth.step-up"` (`POST /pricing/surge-rules/{ruleId}/approve`).
2. **Delivery Slots**: Create `/delivery-slots/patterns` -> `POST /delivery-slots/materialize` -> `GET /delivery-slots?date=...` -> `POST|DELETE /bookings/{bookingId}/slot-reservation`.
3. **Places & Pickup Points**: Manage `/places` (with weekly hours, holiday exceptions, verification, `/availability` check, and `/lookups` geocoding) and `/pickup-points` lockers/agency drop counters.
4. **Recurring Schedules**: Manage `/schedules`, trigger `POST /schedules/{scheduleId}/run`, pause/resume, and inspect `/runs`.

---

## Endpoints Inventory

| Method | Path (relative to `/api/customers`) | Auth / Permission | Notes |
|---|---|---|---|
| `GET` | `/service-types`, `/pallet-types` | Public / Auth per catalog policy | Versioned lookup responses |
| `POST` | `/service-types/batch`, `/pallet-types/batch` | Catalog manage | Bulk save service / pallet types |
| `GET` / `PUT` | `/catalog/dg-classes`, `/catalog/failure-reasons` | Booking / Catalog permissions | Reference compliance & failure codes |
| `POST` | `/catalog/seed-reference-defaults` | Catalog manage | Idempotent reference catalog seed |
| `GET` | `/service-policies` | `customers.pricing.view` | Policy versions list |
| `POST` / `PUT` | `/service-policies/drafts`, `/service-policies/versions/{versionId}` | `customers.pricing.edit` | Draft policy configuration |
| `POST` | `/service-policies/versions/{versionId}/activate` | `customers.pricing.activate` | Activate service policy |
| `POST` | `/service-policies/versions/{versionId}/evaluate` | `customers.pricing.view` | Dry-run service eligibility |
| `GET` | `/pricing` | `customers.pricing.view` | Pricing rules & rate card versions |
| `POST` | `/pricing/drafts/preview`, `/pricing/drafts` | `customers.pricing.edit` | Create draft (`Idempotency-Key` supported) |
| `PUT` | `/pricing/versions/{versionId}` | `customers.pricing.edit` | Edit draft |
| `POST` | `/pricing/versions/{versionId}/activate` | `customers.pricing.activate` | Activate version |
| `POST` | `/pricing/versions/{versionId}/preview`, `/quote-preview` | `customers.pricing.view` | Deterministic calculation preview |
| `POST` | `/pricing/seed-partner-draft` | `customers.pricing.edit` | Seeds partner pricing draft |
| `POST` | `/public/quick-quotes` | Anonymous | Returns `publicAccessToken` once |
| `GET` | `/public/quick-quotes/{quoteId}` | Anonymous + `X-Quote-Token` | Reads public quote |
| `POST` / `GET` | `/my/quick-quotes`, `/my/quick-quotes/{quoteId}` | `customers.portal.own.access` | Portal user quick quotes |
| `POST` | `/my/quick-quotes/{quoteId}/accept`, `/convert` | `customers.portal.own.access` | `/convert` accepts `Idempotency-Key` |
| `POST` / `GET` | `/quick-quotes`, `/quick-quotes/{quoteId}` | `customers.quick_quotes.*` | Staff quick quote directory & read |
| `POST` | `/quick-quotes/{quoteId}/reprice` | `customers.quick_quotes.manage` | Superseding quote + manual lines |
| `POST` | `/quick-quotes/{quoteId}/approve` | `customers.quotes.manual_approve` | Second-person approval |
| `POST` | `/quick-quotes/{quoteId}/convert` | `customers.bookings.create` | Creates draft booking (`Idempotency-Key`) |
| `POST`/`GET`/`PUT`/`DELETE` | `/promos`, `/promos/{promoId}`, `/promos/{promoId}/status` | `customers.pricing.*` | Promo code catalog |
| `POST` / `DELETE` | `/bookings/{bookingId}/promo`, `/my/bookings/{bookingId}/promo` | `bookings.create` / `portal.own.access` | Apply/remove promo & recalc GST |
| `GET`/`POST`/`DELETE` | `/pricing/surge-rules`, `/{ruleId}/approve`, `/{ruleId}/deactivate`, `/pricing/surge-logs` | `pricing.*` (+ `auth.step-up` on `/approve`) | Capped surge rules (`1.00 < x <= 2.50`) |
| `GET` / `POST` | `/delivery-slots/patterns`, `/delivery-slots/materialize`, `/delivery-slots` | Slot / Booking permissions | Weekly slot capacity patterns & slots |
| `POST` / `DELETE` | `/bookings/{bookingId}/slot-reservation` | Booking permissions | Reserve or release slot for booking |
| `GET`/`POST`/`PUT` | `/places`, `/places/{placeId}`, `/verify`, `/archive`, `/exceptions`, `/availability`, `/lookups` | Places / Bookings permissions | Facility operating hours & lookup log |
| `GET`/`POST`/`PUT` | `/pickup-points`, `/pickup-points/{pickupPointId}` | `bookings.view` / `accounts.manage` | Lockers, counters & agency drop points |
| `GET` / `POST` | `/schedules`, `/schedules/{scheduleId}/pause`, `/resume`, `/run`, `/runs` | Schedule / Booking permissions | Recurring booking automation |

---

## Sample Request & Response Models

### `POST /api/customers/public/quick-quotes` -> Request (`CreateQuickQuoteRequest`)
```json
{
  "serviceCode": "STANDARD",
  "accountId": null,
  "accountCode": null,
  "customerName": "Jordan Lee",
  "contactName": "Jordan Lee",
  "contactPhone": "+61400111222",
  "contactEmail": "jordan@example.com",
  "pickup": {
    "postcode": "4000",
    "suburb": "Brisbane",
    "state": "QLD",
    "latitude": -27.4698,
    "longitude": 153.0251,
    "tailgate": false,
    "palletJack": false,
    "driverHandles": false
  },
  "delivery": {
    "postcode": "4007",
    "suburb": "Eagle Farm",
    "state": "QLD",
    "latitude": -27.4310,
    "longitude": 153.0890,
    "tailgate": true,
    "palletJack": false,
    "driverHandles": false
  },
  "items": [
    {
      "description": "Std Carton",
      "itemType": "Carton",
      "palletTypeCode": null,
      "palletCount": 0,
      "quantity": 2,
      "weightKgPerUnit": 12.5,
      "lengthCm": 45,
      "widthCm": 35,
      "heightCm": 30,
      "fragile": false,
      "oversized": false,
      "stackable": true,
      "specialHandling": false
    }
  ]
}
```

### `POST /api/customers/quick-quotes/{quoteId}/convert` -> Request (`ConvertQuickQuoteRequest`)
```json
{
  "customerPoReference": "PO-QQ-881",
  "pickupFormattedAddress": "100 Queen St, Brisbane QLD 4000",
  "deliveryFormattedAddress": "10 Depot Rd, Eagle Farm QLD 4007"
}
```

### `POST /api/customers/delivery-slots/patterns` & `POST /api/customers/bookings/{bookingId}/slot-reservation`
```json
{
  "zoneCode": "BNE-METRO",
  "weekday": 1,
  "slotFrom": "09:00:00",
  "slotTo": "12:00:00",
  "capacity": 20,
  "cutoffHours": 2,
  "feeExGst": 15.00
}
```

```json
{
  "slotId": "01950000-0000-7000-8000-000000000301",
  "bookingStopId": null
}
```
