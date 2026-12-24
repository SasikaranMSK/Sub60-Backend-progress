# 07. Driver Mobile App, POD, Scans, Lockers, COD, NFC & Offline Sync

> Prefixes: `/api/dispatch`, `/api/customers`, `/api/fleet` · Role: `Driver` (plus device-token header `X-Driver-Device-Token` on device-bound endpoints)  
> Source: [`DriverRunsheetEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverRunsheetEndpoints.cs), [`DriverOffersEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverOffersEndpoints.cs), [`DriverStopProgressEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverStopProgressEndpoints.cs), [`DriverVoiceEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverVoiceEndpoints.cs), [`DriverCommsEndpoints.cs`](../../Modules/Dispatch/DriverComms/Api/DriverCommsEndpoints.cs), [`DriverOfflineEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverOfflineEndpoints.cs), [`DriverSyncConflictEndpoints.cs`](../../Modules/Dispatch/DriverApp/Api/DriverSyncConflictEndpoints.cs), [`AttachmentEndpoints.cs`](../../Modules/Customers/Attachments/Api/AttachmentEndpoints.cs), [`PickupConditionEndpoints.cs`](../../Modules/Customers/Attachments/Api/PickupConditionEndpoints.cs), [`RecipientIdentityEndpoints.cs`](../../Modules/Customers/Attachments/Api/RecipientIdentityEndpoints.cs), [`BookingPieceScanEndpoints.cs`](../../Modules/Customers/Bookings/Api/BookingPieceScanEndpoints.cs), [`PieceMeasurementEndpoints.cs`](../../Modules/Customers/Bookings/Api/PieceMeasurementEndpoints.cs), [`AdjustmentEndpoints.cs`](../../Modules/Customers/Adjustments/Api/AdjustmentEndpoints.cs), [`CashOnDeliveryEndpoints.cs`](../../Modules/Customers/CashOnDelivery/CashOnDeliveryEndpoints.cs), [`LockerEndpoints.cs`](../../Modules/Customers/Lockers/LockerEndpoints.cs), [`NfcEndpoints.cs`](../../Modules/Customers/Nfc/NfcEndpoints.cs).

## Implemented Feature Flows

### Flow A: Online Driver Runsheet, Offers, Progress, Scans & Evidence
1. **Runsheet & Offers**: `GET /api/dispatch/driver/me/runsheet`, `GET /api/dispatch/driver/me/offers`, `POST /api/dispatch/driver/me/offers/{offerId}/respond`.
2. **Stop Arrival & Instruction Ack**:
   - `POST /api/dispatch/driver/me/stops/{stopId}/progress` with `action: "Arrive"` (`verifyGeofence` optional) and `Idempotency-Key`.
   - `POST /api/dispatch/driver/me/stops/{stopId}/instructions/{instructionId}/acknowledge`.
3. **Pickup / Delivery Proof & Compliance**:
   - Barcode scans: `POST /api/customers/driver/me/stops/{stopId}/piece-scans` (`X-Driver-Device-Token`).
   - Pickup condition attestation: `GET|POST /api/customers/driver/me/stops/{stopId}/pickup-condition`.
   - POD / pickup photo upload (`multipart/form-data`): `POST /api/customers/driver/me/stops/{stopId}/pod`.
   - Parcel measurement & variance repricing: `POST /api/customers/driver/me/stops/{stopId}/measurements` -> staff triggers `POST /api/customers/bookings/{bookingId}/measurements/{measurementId}/repricing`.
   - Recipient ID check & OTP: `GET|POST /api/customers/driver/me/stops/{stopId}/recipient-identity-check`, `POST /recipient-otp/send`, `/verify`.
   - NFC delivery verification: `POST /api/customers/driver/me/stops/{stopId}/nfc-taps` (staff administers `/api/customers/nfc/tags`).
   - COD collection: `GET|POST /api/customers/driver/me/stops/{stopId}/cash-on-delivery` (staff sets COD via `POST /api/customers/bookings/{id}/cash-on-delivery` and reconciles via `POST .../reconcile`).
   - Parcel locker deposit/release/recovery: `POST /api/customers/driver/me/stops/{stopId}/locker/door/open`, `/deposit`; portal `/my/bookings/{id}/locker-reservation` & `/collection-pass`; staff `/locker-reservations/{id}/*`.
4. **Stop Completion or Failure**:
   - Standard completion: `POST /api/dispatch/driver/me/stops/{stopId}/progress` (`action: "Complete"`).
   - Safe place: `POST /api/dispatch/driver/me/stops/{stopId}/deliver-safe-place`.
   - Partial delivery: `POST /api/dispatch/driver/me/stops/{stopId}/partial-delivery` (`X-Driver-Device-Token`).
   - Failure report: `/failed-attempt`, `/failed-pickup`, or multipart `/failure-with-evidence`.
5. **Voice Confirmations & Two-Way Driver Comms**: `/driver/me/stops/{stopId}/voice/preview` -> `/confirm`, plus `/driver/me/conversations/*`, `/driver/me/calls/*`, and dispatcher `/pod-photo-checks`.

### Flow B: Disconnected Offline Pack & Sequential Sync
1. Download bounded runsheet pack + device-bound grant: `GET /api/dispatch/driver/me/offline/pack?deviceId=...` (`X-Driver-Device-Token`).
2. Queue events locally in ascending `clientSequence` with stable `clientEventId`.
3. Replay offline evidence uploads (`/offline-pod`, `/offline-failure-photo`) and sync batch: `POST /api/dispatch/driver/me/offline/sync` (up to 25 events per batch).
4. Poll receipt lookup: `POST /api/dispatch/driver/me/offline/receipts/lookup`.
5. Dispatcher conflict inbox (`/api/dispatch/driver-sync/conflicts`) reconciles or dismisses blocked events, plus governance `/api/dispatch/offline/grants`, `/packs`, `/batches`.

---

## Endpoints Inventory Summary

| Domain | Endpoints |
|---|---|
| `/api/dispatch/driver/me` | `GET /runsheet`, `POST /stops/{stopId}/instructions/{instructionId}/acknowledge`, `POST /stops/{stopId}/progress`, `/partial-delivery`, `/deliver-safe-place`, `/failed-attempt`, `/failed-pickup`, `/failure-with-evidence`, `/offline-failure-photo`, `GET /offers`, `POST /offers/{offerId}/respond`, `POST /stops/{stopId}/voice/preview`, `/confirm`, `GET|POST /conversations`, `/conversations/{id}/messages`, `POST /calls`, `/calls/{id}/end`, `GET /offline/pack`, `POST /offline/sync`, `/offline/receipts/lookup` |
| `/api/dispatch` (staff driver-app ops) | `GET /driver-voice-commands`, `GET /driver-conversations`, `/{id}/messages`, `POST /{id}/messages`, `GET /calls`, `GET|POST /pod-photo-checks`, `GET /driver-sync/conflicts`, `POST /conflicts/{id}/dismiss`, `/reconcile`, `POST /driver-sync/conflicts/{id}/evidence` (Customers), `GET /offline/grants`, `POST /offline/grants/{id}/revoke`, `GET /offline/packs`, `GET /offline/batches` |
| `/api/customers/driver/me` | `POST /stops/{stopId}/pod`, `/offline-pod`, `GET|POST /stops/{stopId}/pickup-condition`, `GET|POST /stops/{stopId}/recipient-identity-check`, `POST /stops/{stopId}/recipient-otp/send`, `/verify`, `POST /stops/{stopId}/piece-scans`, `POST /stops/{stopId}/measurements`, `GET|POST /stops/{stopId}/cash-on-delivery`, `GET /stops/{stopId}/locker`, `POST .../locker/door/open`, `POST .../locker/deposit`, `POST /stops/{stopId}/nfc-taps` |
| `/api/customers` (staff / portal evidence) | `GET|POST /bookings/{id}/attachments`, `/delivery-evidence`, `POST .../attachments/{attId}/link|finalize|remove|hold|release-hold`, `PUT .../visibility`, `GET /bookings/{id}/piece-scans`, `/measurements`, `/pickup-proof`, `/adjustments`, `POST .../measurements/{mId}/repricing`, `POST .../adjustments/{aId}/decide`, `GET|POST /bookings/{id}/cash-on-delivery[/reconcile]`, `POST /bookings/{id}/locker-reservations`, `GET /my/bookings/{id}/locker-reservation`, `/collection-pass`, `POST /locker-reservations/{id}/door/open-collection|open-recovery`, `/collect`, `/recover`, `POST /nfc/tags`, `/{uid}/retire` |

---

## Sample Request & Response Models

### `POST /api/dispatch/driver/me/stops/{stopId}/progress` -> Request & Response
```json
{
  "expectedRouteVersionId": "01950000-0000-7000-8000-000000000601",
  "action": "Arrive",
  "verifyGeofence": true
}
```

```json
{
  "stopId": "01950000-0000-7000-8000-000000000701",
  "routeVersionId": "01950000-0000-7000-8000-000000000601",
  "status": "Arrived",
  "recordedAt": "2026-12-24T09:14:22Z"
}
```

### `POST /api/dispatch/driver/me/offline/sync` -> Request (`DriverOfflineBatch`)
```json
{
  "deviceId": "01950000-0000-7000-8000-000000000255",
  "offlineGrant": "v1.grant.token",
  "events": [
    {
      "clientEventId": "550e8400-e29b-41d4-a716-446655440001",
      "clientSequence": 1,
      "stopId": "01950000-0000-7000-8000-000000000701",
      "action": "Arrive",
      "occurredAt": "2026-12-24T09:14:22Z",
      "geofence": {
        "latitude": -27.4698,
        "longitude": 153.0251,
        "accuracyMetres": 8.5
      }
    }
  ]
}
```
