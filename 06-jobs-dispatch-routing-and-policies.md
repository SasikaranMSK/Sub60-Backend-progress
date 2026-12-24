# 06. Jobs, Dispatch Board, Routing, Allocation & Policies (`/api/booking`, `/api/dispatch`, `/api/routing`, `/api/policies`, `/api/demo`)

> Swagger groups: `booking`, `dispatch`, `routing`, `policies`  
> Source: [`JobApiEndpoints.cs`](../../Modules/Booking/Jobs/Api/JobApiEndpoints.cs), [`RouteApiEndpoints.cs`](../../Modules/Routing/Routes/Api/RouteApiEndpoints.cs), [`AllocationPolicyEndpoints.cs`](../../Modules/Policies/Allocation/Api/AllocationPolicyEndpoints.cs), [`DispatchApiEndpoints.cs`](../../Modules/Dispatch/Board/Api/DispatchApiEndpoints.cs), [`RankingApiEndpoints.cs`](../../Modules/Dispatch/Ranking/Api/RankingApiEndpoints.cs), [`AllocationEndpoints.cs`](../../Modules/Dispatch/Allocation/Api/AllocationEndpoints.cs), [`ReassignmentEndpoints.cs`](../../Modules/Dispatch/Reassignment/Api/ReassignmentEndpoints.cs), [`RouteEditEndpoints.cs`](../../Modules/Dispatch/Editing/Api/RouteEditEndpoints.cs), [`StopExceptionEndpoints.cs`](../../Modules/Dispatch/StopExceptions/Api/StopExceptionEndpoints.cs), [`DispatchProblemEndpoints.cs`](../../Modules/Dispatch/Problems/Api/DispatchProblemEndpoints.cs), [`JobLifecycleEndpoints.cs`](../../Modules/Dispatch/Lifecycle/Api/JobLifecycleEndpoints.cs), [`DeadlineEndpoints.cs`](../../Modules/Dispatch/Deadlines/Api/DeadlineEndpoints.cs), [`OperationalEndpoints.cs`](../../Modules/Dispatch/Operations/Api/OperationalEndpoints.cs), [`ReportEndpoints.cs`](../../Modules/Dispatch/Reports/Api/ReportEndpoints.cs), [`SimulationEndpoints.cs`](../../Modules/Dispatch/Simulation/Api/SimulationEndpoints.cs).

## Implemented Feature Flows

### Flow A: Operational Jobs, Manifests & Stop Instructions (`/api/booking`)
Confirmed bookings create dispatch jobs here:
- Page/list jobs: `GET /api/booking/`, `POST /api/booking/pagination`
- Inspect manifest & pieces: `GET /api/booking/{jobId}/manifest`, `GET /api/booking/{jobId}/pieces`
- Append live driver instruction to a stop: `POST /api/booking/{jobId}/stops/{stopId}/instructions`.

### Flow B: Dispatch Board & Two-Step Assignment / Reassignment (`/api/dispatch`)
1. Load board state: `GET /api/dispatch/board/summary`, `/board/drivers`, `/board/drivers/{id}/location`, `/board/jobs`, `/board/routes`, `/board/exceptions`, and `/drivers/{driverId}/route`.
2. Rank / preview candidates: `POST /api/dispatch/ranking/preview` or `POST /api/dispatch/jobs/{jobId}/assign/preview` (or `/reassign/preview`).
3. Commit assignment or reassignment (`Idempotency-Key` required): `POST /api/dispatch/jobs/{jobId}/assign` or `/reassign`.
4. Transfer job between drivers or check third-party carrier handover eligibility: `POST /api/dispatch/jobs/{jobId}/transfer-driver`, `GET /api/dispatch/jobs/{jobId}/carrier-handover-eligibility`.

### Flow C: Route Editing, Vehicle Handover, Locks & Re-optimization
1. Manage stop locks: `GET /api/routing/routes/{routeId}/versions`, `POST /api/routing/routes/{routeId}/locks`, `DELETE .../locks/{lockId}`.
2. Preview edit: `POST /api/dispatch/routes/{routeId}/reorder/preview`, `/optimize/preview`, or `/restore/preview`.
3. Publish route edit (`Idempotency-Key`): `POST /api/dispatch/routes/{routeId}/publish`.
4. Reconcile / swap vehicle on active route: `POST /api/dispatch/routes/{routeId}/reconcile-vehicle` or `/handover-vehicle`.

### Flow D: Job Hold/Cancel, Deadlines, Stop Exceptions, Problems & Simulation
- **Lifecycle & Deadlines**: `PUT /api/dispatch/jobs/{jobId}/deadline`, `POST /jobs/{jobId}/hold`, `/release-hold`, `/cancel` (`Idempotency-Key`).
- **Stop Exceptions & Auto-Replan**: `POST /stops/{jobStopId}/exceptions`, `GET /exceptions[/page]`, `POST /exceptions/{id}/acknowledge`, `/evidence/link`, `/return-to-sender`, `/schedule-return`, `/fail-scheduled-return`, `/resolve`, and `POST /routes/{routeId}/auto-replan`.
- **Operational Problem Inbox**: `GET|PUT /problems/rules`, `POST /problems/scan`, `GET /problems/`, `POST /problems/{id}/snooze`, `/dismiss`, `/fixes/{fixId}/apply`.
- **Allocation Policies (`/api/policies`)**: `GET /allocation`, `POST /allocation/drafts`, `PUT /allocation/versions/{id}`, `POST .../activate`, `POST .../approve`.
- **Simulation (`/api/demo`)**: `GET /state`, `POST /pause`, `/resume`, `/reset`, `/speed`, `/advance`, `/tick`, `PUT /drivers/{id}/position`, `POST /events`, `GET|POST|DELETE /closures`.

---

## Endpoints Inventory

| Prefix | Endpoints |
|---|---|
| `/api/booking` | `GET /`, `POST /pagination`, `GET /{jobId}/manifest`, `GET /{jobId}/pieces`, `POST /{jobId}/stops/{stopId}/instructions` |
| `/api/routing` | `GET /routes/{routeId}/versions`, `POST /routes/{routeId}/locks`, `DELETE /routes/{routeId}/locks/{lockId}` |
| `/api/policies` | `GET /allocation`, `POST /allocation/drafts`, `PUT /allocation/versions/{versionId}`, `POST .../activate`, `POST .../approve` |
| `/api/dispatch` | Board (`/board/summary`, `/drivers`, `/drivers/{id}/location`, `/jobs`, `/routes`, `/exceptions`, `/drivers/{id}/route`), Allocation (`/ranking/preview`, `/jobs/{id}/assign[/preview]`, `/offers/{id}/respond`, `/offers/expire-due`), Reassignment (`/jobs/{id}/reassign[/preview]`), Route edit (`/routes/{id}/reorder|optimize|restore/preview`, `/publish`, `/reconcile-vehicle`, `/handover-vehicle`, `/auto-replan`), Lifecycle (`/jobs/{id}/deadline|hold|release-hold|cancel|carrier-handover-eligibility|transfer-driver|geofence-events`), Exceptions (`/stops/{id}/exceptions`, `/exceptions/*`), Problems (`/problems/*`), Ops/Reports (`/planning-runs`, `/closures/persisted`, `/closures/sync`, `/earnings/history`, `/planning-history`) |
| `/api/demo` | `GET /state`, `POST /pause`, `/resume`, `/reset`, `/speed`, `/advance`, `/tick`, `PUT /drivers/{id}/position`, `POST /events`, `GET|POST /closures`, `DELETE /closures/{id}` |

---

## Sample Request & Response Models

### `POST /api/dispatch/jobs/{jobId}/assign` -> Request (`AssignJobRequest`)
```json
{
  "driverId": "01950000-0000-7000-8000-000000000201",
  "expectedLockVersion": 3,
  "expectedPolicyVersionId": "01950000-0000-7000-8000-000000000901",
  "previewToken": "tok_assign_preview_123",
  "reason": "Highest ranked available driver within 10 mins"
}
```
