# 08. Depot Network, Custody Scans, Containers, Manifests & Line-Haul (`/api/depot`)

> Base prefix: `/api/depot` · Swagger group: `depot`  
> Source: [`DepotCustodyEndpoints.cs`](../../Modules/Depot/Custody/Api/DepotCustodyEndpoints.cs), [`OperationsEndpoints.cs`](../../Modules/Depot/Operations/Api/OperationsEndpoints.cs).

## Implemented Feature Flows

### Flow A: Depots, Bays/Locations & Piece Custody Scans
1. Manage depot sites & storage locations (used by Fleet vehicles' `HomeDepotId`):
   - `GET /api/depot/depots`, `GET /api/depot/depots/{depotId}`
   - `POST /api/depot/depots` (`Idempotency-Key`), `PUT /api/depot/depots/{depotId}` (`expectedVersion`)
   - `PUT /api/depot/depots/{depotId}/locations` (`Bay`, `Staging`, `Cage`, `Dock`, `Quarantine`)
2. Scan pieces into/around depot custody (`Idempotency-Key`):
   - `POST /api/depot/custody/scan` (`Receive`, `Locate`, `ReturnToSender`, etc.)
   - `GET /api/depot/pieces/{pieceId}/custody`
   - `GET /api/depot/depots/{depotId}/inventory?locationCode=...&overDwellOnly=...`
3. Dwell alerts: `POST /api/depot/alerts/evaluate-dwell`, `GET /api/depot/alerts`, `POST /api/depot/alerts/{alertId}/acknowledge`, `POST /api/depot/alerts/{alertId}/resolve`.

### Flow B: Manifests, Containers & Inter-Depot Line-Haul Transfers
1. **Manifests**: `POST /api/depot/manifests` -> `POST /api/depot/manifests/{manifestId}/scan` -> `POST /api/depot/manifests/{manifestId}/sign-off`.
2. **Containers / Cages / ULDs**: `POST /api/depot/containers` -> `POST .../items` (scan pieces in/out) -> `POST .../seal` -> `POST .../open`.
3. **Line-haul transfers**: `POST /api/depot/transfers` -> `POST .../dispatch` -> `POST .../receive` -> if mismatched, `POST .../resolve-discrepancy`.
4. **Offline depot scan replay**: `POST /api/depot/sync/offline-events` (`Idempotency-Key`).

---

## Endpoints Inventory

| Method | Path (relative to `/api/depot`) | Permission | Notes |
|---|---|---|---|
| `GET` | `/depots`, `/depots/{depotId}` | `depot.inventory.view` | Depots + configured bays/locations |
| `POST` / `PUT` | `/depots`, `/depots/{depotId}`, `/depots/{depotId}/locations` | `depot.manage` | `POST /depots` accepts `Idempotency-Key` |
| `POST` | `/custody/scan` | `depot.custody.scan` | Updates `depot_inventory` & custody log |
| `GET` | `/pieces/{pieceId}/custody`, `/depots/{depotId}/inventory` | `depot.inventory.view` | Audit chain & current dwell inventory |
| `GET` / `POST` | `/alerts`, `/alerts/evaluate-dwell`, `/alerts/{id}/acknowledge`, `/resolve` | `depot.inventory.view` / `depot.manage` | Dwell & exception alerts |
| `GET` / `POST` | `/manifests`, `/manifests/{id}`, `/manifests/{id}/scan`, `/sign-off` | `depot.manifests.*` | Depot outward/inward manifest check-off |
| `GET` / `POST` | `/containers`, `/containers/{id}`, `/items`, `/seal`, `/open` | `depot.containers.*` | Load, seal number & movement events |
| `GET` / `POST` | `/transfers`, `/transfers/{id}`, `/dispatch`, `/receive`, `/resolve-discrepancy` | `depot.transfers.*` | Multi-leg road/carrier/air line-haul |
| `POST` | `/sync/offline-events` | `depot.driver_transfer.scan` | Idempotent offline batch scan replay |

---

## Sample Request & Response Models

### `POST /api/depot/depots` -> Request & `DepotResponse`
```json
{
  "code": "BNE",
  "name": "Brisbane Eagle Farm Depot",
  "address": "10 Depot Rd, Eagle Farm QLD 4009",
  "latitude": -27.4310,
  "longitude": 153.0890,
  "timeZoneId": "Australia/Brisbane",
  "dwellAlertMinutes": 240,
  "acceptsHazardous": true,
  "maxDailyReceivingPieces": 5000
}
```

### `POST /api/depot/custody/scan` -> Request (`RecordPieceCustodyScanRequest`)
```json
{
  "depotId": "01950000-0000-7000-8000-000000000801",
  "pieceId": "01950000-0000-7000-8000-000000000450",
  "barcode": "S60-BNE-0001",
  "eventType": "Receive",
  "locationCode": "BAY-01",
  "clientEventId": "550e8400-e29b-41d4-a716-446655440010",
  "notes": "Scanned at inward dock"
}
```

### `POST /api/depot/transfers` -> Request (`CreateDepotTransferRequest`)
```json
{
  "fromDepotId": "01950000-0000-7000-8000-000000000801",
  "toDepotId": "01950000-0000-7000-8000-000000000802",
  "plannedDeparture": "2026-12-24T20:00:00+10:00",
  "containerIds": ["01950000-0000-7000-8000-000000000820"],
  "legs": [
    {
      "mode": "PartnerCarrier",
      "carrierId": "01950000-0000-7000-8000-000000000550",
      "vehicleId": null,
      "driverId": null,
      "eta": "2026-12-25T06:00:00+10:00"
    }
  ]
}
```
