# 05. Fleet, Drivers, Calendars, Vehicles, Providers & Carriers (`/api/fleet`)

> Base prefix: `/api/fleet` · Swagger group: `fleet`  
> Source: [`DriverApiEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverApiEndpoints.cs), [`DriverProfileEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverProfileEndpoints.cs), [`DriverCalendarEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverCalendarEndpoints.cs), [`DriverSelfShiftEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverSelfShiftEndpoints.cs), [`ShiftBreakEndpoints.cs`](../../Modules/Fleet/Drivers/Api/ShiftBreakEndpoints.cs), [`DriverBankEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverBankEndpoints.cs), [`DriverDeviceEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverDeviceEndpoints.cs), [`DriverGroupEndpoints.cs`](../../Modules/Fleet/Drivers/Api/DriverGroupEndpoints.cs), [`VehicleEndpoints.cs`](../../Modules/Fleet/Vehicles/Api/VehicleEndpoints.cs), [`VehicleModelEndpoints.cs`](../../Modules/Fleet/Vehicles/Api/VehicleModelEndpoints.cs), [`VehicleTypeEndpoints.cs`](../../Modules/Fleet/Vehicles/Api/VehicleTypeEndpoints.cs), [`ProviderEndpoints.cs`](../../Modules/Fleet/Providers/Api/ProviderEndpoints.cs), [`CarrierEndpoints.cs`](../../Modules/Fleet/Carriers/Api/CarrierEndpoints.cs).

## Implemented Feature Flows

### Flow A: Drivers, Calendars, Work Patterns, Shifts, Breaks & Compliance
1. **Profiles & Lists**: `GET|POST /api/fleet/drivers/` (`pagination` / `archived`), `GET /drivers/{id}` or `/drivers/by-number/{driverNumber}`, `PUT /drivers/by-number/{driverNumber}`, `/drivers/batch`, `/archive`, `/restore`.
2. **Restricted PII & Bank/TFN**:
   - `GET /drivers/{id}/restricted` (`drivers.restricted.view` + `auth.step-up`)
   - `GET /drivers/{id}/bank-details?reveal=true` -> `POST .../bank-change-requests` -> peer `POST /drivers/bank-change-requests/{requestId}/decide` (self-approval blocked).
3. **Availability Calendar & Shifts**:
   - Multi-driver / single-driver calendar views: `GET /drivers/calendar`, `GET /drivers/{id}/calendar`, `GET /driver/me/calendar`.
   - Ad-hoc shifts: `POST /drivers/{id}/shifts` (`Idempotency-Key`), `PUT /drivers/{id}/shifts/{shiftId}`, `POST /drivers/{id}/shifts/{shiftId}/cancel`.
   - Recurring work pattern: `GET|PUT /drivers/{id}/work-pattern` -> `POST .../publish`.
   - Leave & blackouts: `GET|POST /drivers/{id}/unavailability`, `POST .../cancel`.
   - Shift start/end & breaks: `GET /driver/me/shift`, `POST /driver/me/shift/{shiftId}/start`, `/end`, `/breaks`, and staff `GET|POST /shifts/{shiftId}/breaks`.
4. **Holds, Credentials & Conduct**: `/hold/release`, `/credentials/{type}/verify`, `/conduct` + `/conduct/{caseId}/{action}` (`auth.step-up`).
5. **Devices**: Driver self-enrol `POST /driver/me/devices`, `GET /driver/me/devices`, `POST .../heartbeat`, `POST /driver/me/location` (`X-Driver-Device-Token`), and revoke.

### Flow B: Vehicles, Models, Types & Depot Ownership
1. Configure catalog: `/vehicle-types` and `/vehicle-models` (plus `POST /vehicle-models/{id}/cargo-geometry/verify`).
2. Save vehicle: `PUT /api/fleet/vehicles/by-registration/{registration}` (accepts `homeDepotId` + `clearHomeDepot`, devices, equipment codes). Newly registered vehicles are `PENDING_VERIFICATION` until `POST /api/fleet/vehicles/{vehicleId}/verify-capacity`.
3. Assign/clear owning depot directly: `PUT /api/fleet/vehicles/{vehicleId}/home-depot` (validated against Depot module via `IDepotLookupApi`).
4. Link contractor provider: `PUT /fleet/drivers/{driverId}/provider` and `PUT /fleet/vehicles/{vehicleId}/provider`.

### Flow C: Contractor Providers & Partner Carriers
- **Providers**: `GET /providers`, `GET|PUT /providers/by-code/{code}`, `/portal-identity` (`auth.step-up`), and `/providers/{id}/documents` (multipart upload + independent verification + 2-min link).
- **Carriers**: `GET|PUT /carriers/{code}`, `/credentials`, `/credentials/reveal` (`auth.step-up`), `/test`, `/search`, `/lookup/external`, `/lookup/{lookupId}/save/{rankNo}`, `/seed-partners` (`Idempotency-Key` / CSRF if browser).

---

## Endpoints Inventory

| Group Prefix (under `/api/fleet`) | Key Endpoints |
|---|---|
| `/drivers` | `GET /`, `POST /pagination`, `/archived`, `GET /{driverId}`, `/by-number/{driverNumber}`, `PUT /by-number/{driverNumber}`, `POST /batch`, `/{driverId}/archive`, `/restore`, `PUT /{driverId}/driver-account` |
| `/drivers` (compliance & PII) | `GET /{driverId}/restricted`, `POST /restricted/encrypt-legacy`, `/{driverId}/credentials/{type}/verify`, `/{driverId}/hold/release`, `/{driverId}/conduct[/{caseId}/{action}]` |
| `/drivers` (bank & devices) | `GET /{driverId}/bank-details`, `GET|POST /{driverId}/bank-change-requests`, `POST /bank-change-requests/{requestId}/decide`, `GET /{driverId}/devices`, `POST /{driverId}/devices/{deviceId}/revoke` |
| `/drivers` & `/shifts` (calendars) | `GET /drivers/calendar`, `GET /drivers/{driverId}/calendar`, `POST /drivers/{driverId}/shifts`, `PUT /drivers/{driverId}/shifts/{shiftId}`, `POST /drivers/{driverId}/shifts/{shiftId}/cancel`, `GET|PUT /drivers/{driverId}/work-pattern[/publish]`, `GET|POST /drivers/{driverId}/unavailability[/{periodId}/cancel]`, `GET|POST /shifts/{shiftId}/breaks` |
| `/driver/me` | `GET /calendar`, `GET /shift`, `POST /shift/{shiftId}/start`, `/end`, `/breaks`, `GET|POST /devices`, `POST /devices/{deviceId}/revoke`, `/heartbeat`, `POST /location` |
| `/driver-groups` | `GET /`, `POST /`, `PUT /{code}/earning-target` |
| `/vehicles` | `GET /`, `POST /pagination`, `/archived`, `GET /summary`, `GET /{vehicleId}`, `GET|PUT /by-registration/{registration}`, `POST /batch`, `/archive`, `/restore`, `POST /{vehicleId}/verify-capacity`, `PUT /{vehicleId}/home-depot`, `PUT /{vehicleId}/provider` |
| `/vehicle-models` & `/vehicle-types` | `GET|POST /vehicle-types`, `PUT|DELETE /vehicle-types/{code}`, `GET /vehicle-models/{id}`, `PUT /by-name/{name}`, `/{id}/name`, `DELETE /{id}`, `POST /batch`, `/{id}/cargo-geometry/verify` |
| `/providers` | `GET /`, `GET|PUT /by-code/{code}`, `GET|PUT /{providerId}/portal-identity`, `GET|POST /{providerId}/documents`, `PUT .../documents/{docId}/review`, `GET .../documents/{docId}/link`, `PUT /drivers/{id}/provider`, `PUT /vehicles/{id}/provider` |
| `/carriers` | `GET /`, `GET /{codeOrId}`, `PUT /{code}`, `PUT /{id}/credentials`, `GET /{id}/credentials/reveal`, `POST /{id}/test`, `POST /search`, `POST /lookup/external`, `POST /lookup/{lookupId}/save/{rankNo}`, `DELETE /{id}`, `POST /seed-partners` |

---

## Sample Request & Response Models

### `PUT /api/fleet/vehicles/by-registration/{registration}` -> Request (`SaveVehicleRequest`)
```json
{
  "vehicleModelId": "01950000-0000-7000-8000-000000000501",
  "homeDepotId": "01950000-0000-7000-8000-000000000801",
  "clearHomeDepot": false,
  "fleetNumber": "FL-102",
  "dispatchNumber": "102",
  "make": "Toyota",
  "model": "HiAce LWB",
  "manufactureYear": 2024,
  "registrationExpiresOn": "2027-06-30",
  "gvmKg": 3300,
  "tareKg": 2100,
  "declaredPayloadKg": 1200,
  "equipmentCodes": ["TROLLEY", "BLANKETS"],
  "skills": ["CITY"],
  "siteRestrictionCodes": []
}
```

### `PUT /api/fleet/vehicles/{vehicleId}/home-depot` -> Request (`SetVehicleHomeDepotRequest`)
```json
{
  "homeDepotId": "01950000-0000-7000-8000-000000000801"
}
```

### `PUT /api/fleet/carriers/{code}` -> Request (`SaveCarrierRequest`)
```json
{
  "name": "TNT Express Australia",
  "adapter": "MANUAL",
  "status": "Active",
  "abn": "41000495269",
  "suburb": "Brisbane Airport",
  "state": "QLD",
  "postcode": "4008",
  "services": ["EXPRESS", "OVERNIGHT"],
  "vehicleTypes": ["VAN", "PANTECH"],
  "pricingMethod": "RateTable",
  "preferred": true,
  "serviceAreas": [
    { "postcode": "4000", "suburb": "Brisbane", "state": "QLD", "transitDays": 1 }
  ],
  "reason": "Partner onboarding"
}
```
