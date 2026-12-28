# 10. Integrations, Reporting, Governance, Media & System

> Prefixes: `/api/integrations`, `/api/reporting`, `/api/governance`, `/api/media`, `/api/system`  
> Source: [`ExternalCommandsAndQueries.cs`](../../Modules/Integrations/External/Application/ExternalCommandsAndQueries.cs), [`IntakeCommandsAndQueries.cs`](../../Modules/Integrations/Intake/Application/IntakeCommandsAndQueries.cs), [`ReportingEndpoints.cs`](../../Modules/Reporting/Analytics/Api/ReportingEndpoints.cs), [`GovernanceEndpoints.cs`](../../Modules/Governance/Platform/Api/GovernanceEndpoints.cs), [`MediaApiEndpoints.cs`](../../Modules/Media/Media/Api/MediaApiEndpoints.cs), [`MediaContentEndpoints.cs`](../../Modules/Media/Media/Api/MediaContentEndpoints.cs), [`SystemEndpoints.cs`](../../Api/System/SystemEndpoints.cs), [`OutboxEndpoints.cs`](../../Api/System/OutboxEndpoints.cs).

## Implemented Feature Flows

### Flow A: External Integrations, Carrier Handoffs, AI Intake & Imports (`/api/integrations`)
1. **External carrier quoting & booking**: `POST /carrier-quotes`, `POST /carrier-bookings` (`Idempotency-Key`), `POST /carrier-bookings/{id}/tracking`.
2. **External providers, API keys & webhooks**: `GET|PUT /providers`, `POST /api-clients` (returns plaintext key once) / `/revoke`, `POST /webhooks/subscriptions`, `POST /webhooks/deliveries`, `POST /webhooks/deliveries/{id}/requeue`.
3. **CSV / Batch imports**: `POST /imports` (stage rows + validation) -> `POST /imports/{batchId}/commit` (creates bookings).
4. **AI email/text intake, voice & flights**:
   - `POST /intake/parse` (detects prompt-injection & extracts booking JSON), `GET|POST /intake/inbox`, `POST /intake/inbox/{id}/decide`.
   - Voice intake state machine: `POST /voice/sessions` -> `.../consent` -> `.../transcript` -> `.../confirm`.
   - Airport/flight updates: `POST /flights/status`.

### Flow B: Operational, Finance, CO2 Emissions & Audit Reporting (`/api/reporting`)
All tabular reports accept `?csv=true` for UTF-8 CSV export:
- Operational (no margin/finance leak): `GET /operations`, `/jobs`, `/providers`, `/drivers`, `/claims`.
- Ledger-reconciled finance: `GET /finance`.
- CO2 emissions (NGER / GLEC): `GET|POST /emissions/factors`, `POST /emissions/factors/{id}/verify`, `POST /emissions/calculate`, `GET /emissions`.
- Cross-module audit search: `GET /audit` (keyset-paged, redacts sensitive fields).

### Flow C: Governance, Lookups, Privacy/NDB, Security & UX (`/api/governance`)
- **Settings & Number Sequences**: `GET|PUT /settings`, `GET|POST /settings/sequences`, `POST /settings/sequences/{name}/allocate`.
- **Lookup Lists & Versioning**: `GET /lookups`, `GET /lookups/versions`, `PUT /lookups/{listName}`, `POST /lookups/{listName}/bump`.
- **Policy documents**: `GET /policies`, `GET /policies/me/pending`, `POST /policies`, `POST /{id}/publish`, `POST /{id}/accept`, `GET /{id}/acceptances`.
- **OAIC Privacy / Backups / DR**: `/privacy/incidents` (`assess`, `contain`, `notify-oaic`, `close`), `/privacy/backups[/{id}/restore-test]`, `/privacy/dr-tests`.
- **Security Centre & SSO**: `/security/classifications`, `/field-policies`, `/data-scopes`, `/role-scopes`, `/user-scopes`, `/sensitive-access-logs`, `/keys`, `/key-rotations`, `/sso-providers`, `/external-logins`.
- **Branding, Locales & UI Preferences**: `GET|PUT /experience/preferences/me`, `GET|PUT /experience/branding`, `GET /experience/locales`.

### Flow D: Media Library & System / Outbox (`/api/media`, `/api/system`)
- **Media**: `GET /media/`, `POST /media/pagination`, `GET /media/{id}`, `POST /media/` (private multipart), `POST /media/public` (public multipart), `PUT /media/{id}`, `POST /media/{id}/link`, `POST /media/{id}/delete`, `GET /media/content/{id}` (signed download), `GET /media/public/{year}/{month}/{name}`.
- **System & Outbox**: `GET /api/system/info`, `GET /api/system/outbox`, `POST /api/system/outbox/{module}/{messageId}/requeue`.

---

## Sample Request & Response Models

### `POST /api/integrations/carrier-bookings` -> Request (`CreateCarrierBookingRequest`)
```json
{
  "carrierId": "01950000-0000-7000-8000-000000000550",
  "bookingId": "01950000-0000-7000-8000-000000000400",
  "jobId": "01950000-0000-7000-8000-000000000410",
  "carrierQuoteId": "01950000-0000-7000-8000-000000000560",
  "externalRef": "TNT-991042",
  "costExGst": 68.50
}
```

### `POST /api/reporting/emissions/calculate` -> Request (`CalculateJobEmissionRequest`)
```json
{
  "jobId": "01950000-0000-7000-8000-000000000410",
  "bookingId": "01950000-0000-7000-8000-000000000400",
  "accountId": "01950000-0000-7000-8000-000000000099",
  "completedDate": "2026-12-24",
  "vehicleId": "01950000-0000-7000-8000-000000000210",
  "fuelType": "Diesel",
  "stateCode": "QLD",
  "distanceKm": 24.5,
  "distanceSource": "Odometer",
  "usePer100Km": 10.5
}
```

### `PUT /api/governance/lookups/{listName}` -> Request (`UpsertLookupListRequest`)
```json
{
  "kind": "Reference",
  "sourceTable": "customers.service_types",
  "audience": "Authenticated",
  "permissionCodes": ["booking:read"],
  "needsParent": false,
  "needsAccount": false,
  "cacheSeconds": 300,
  "maxRows": 500,
  "description": "Active courier service types"
}
```

### `PUT /api/governance/experience/preferences/me` -> Request (`SaveUserPreferenceRequest`)
```json
{
  "theme": "Dark",
  "homeRoute": "/dispatch",
  "locale": "en-AU"
}
```
