# 09. Finance, Invoicing, Pay Runs, Contractor Compliance & Profitability (`/api/finance`)

> Base prefix: `/api/finance` · Swagger group: `finance`  
> Source: [`InvoicingEndpoints.cs`](../../Modules/Finance/Invoicing/Api/InvoicingEndpoints.cs), [`PayRunEndpoints.cs`](../../Modules/Finance/PayRuns/Api/PayRunEndpoints.cs), [`ProfitabilityEndpoints.cs`](../../Modules/Finance/Profitability/Api/ProfitabilityEndpoints.cs).

## Implemented Feature Flows

### Flow A: Invoice Runs, Invoices, Credit Notes, Payments & Customer Portal
1. **Batch invoicing**: `POST /api/finance/invoice-runs/preview` -> `POST /api/finance/invoice-runs/{runId}/commit` (both require `Idempotency-Key`; safe against duplicate booking billing).
2. **Ad-hoc invoices, voids & credit notes**: `GET /api/finance/invoices` (cursor-paged), `GET /invoices/{id}`, `POST /invoices`, `POST /invoices/{id}/void` (`expectedVersion`), `POST /invoices/{id}/credit-notes` (proportional GST).
3. **Payments, gateway sessions & webhooks**: `POST /payments`, `POST /payments/{id}/reverse`, `POST /payment-sessions`, `POST /webhooks/payments/{provider}` (`X-Webhook-Signature`, `X-Webhook-Timestamp`).
4. **Statements, COD cash & exceptions**: `POST /statements/build`, `GET /accounts/{accountId}/statements`, `POST /cash-reconciliations`, `POST /cash-reconciliations/{id}/resolve`, `POST /credit-exceptions`, `GET|POST /accounting-sync`.
5. **Customer Portal**: `GET /api/finance/my/invoices`, `GET /api/finance/my/invoices/{invoiceId}`, `GET /api/finance/my/statements`.

### Flow B: Driver Pay Items, Earnings, Pay Runs & Contractor Compliance (AU)
1. **Standing items & earnings**: `GET /pay-item-types`, `GET /drivers/{driverId}/pay-items`, `POST /driver-pay-items`, `POST .../pause|resume|end`, `POST /driver-earnings`, `POST /driver-earnings/{id}/confirm`.
2. **Pay runs**: `POST /pay-runs/build` (`Idempotency-Key`; never alters Approved/Paid rows) -> `GET /driver-payments` -> `POST .../adjustments` -> `POST .../approve` -> `POST .../mark-paid`. Driver self-service: `GET /api/finance/driver/me/payments`.
3. **Subcontractor & ATO compliance**: `GET|PUT /contractors/{driverId}/profile`, `POST .../abn-verify`, `POST .../super-decision`, `POST /contractor-documents/issue` (RCTI or Recipient Invoice) / `POST .../void`, `GET /contractor-super`, `POST /contractor-super/{id}/mark-paid`, `POST /tpar/{financialYear}/generate` & `/lodge`, plus `/provider-invoices[/reconcile]`.

### Flow C: Job Costing, Operating Expenses, Profitability & Size Adjustments
1. **Direct costs & expenses**: `POST /job-costs` -> `/void`; `GET|POST /expenses` -> `/delete`.
2. **Contribution & margin**: `GET /profitability/bookings/{bookingId}?targetMarginPercent=15`, `GET /profitability`.
3. **Size-adjustment review**: `GET /size-adjustments`, `POST /size-adjustments`, two-step `POST .../preview` -> `POST .../decide` (`expectedVersion` + `confirmToken`).

---

## Endpoints Inventory Summary

| Domain | Endpoints (under `/api/finance`) |
|---|---|
| Receivables & Invoices | `POST /invoice-runs/preview`, `/invoice-runs/{runId}/commit`, `GET|POST /invoices`, `GET /invoices/{id}`, `POST /invoices/{id}/void`, `/credit-notes`, `POST /statements/build`, `GET /accounts/{id}/statements`, `POST /credit-exceptions`, `GET|POST /accounting-sync` |
| Payments & Cash Recon | `POST /payments`, `/payments/{id}/reverse`, `POST /payment-sessions`, `POST /webhooks/payments/{provider}`, `POST /cash-reconciliations`, `/cash-reconciliations/{id}/resolve` |
| Portal (`/my`) | `GET /my/invoices`, `GET /my/invoices/{invoiceId}`, `GET /my/statements` |
| Driver Pay & Compliance | `GET /pay-item-types`, `GET /drivers/{id}/pay-items`, `POST /driver-pay-items[/{id}/pause\|resume\|end]`, `POST /driver-earnings[/{id}/confirm]`, `POST /pay-runs/build`, `GET /driver-payments`, `GET /driver/me/payments`, `POST /driver-payments/{id}/adjustments\|approve\|mark-paid`, `POST /provider-invoices[/{id}/reconcile]`, `GET|PUT /contractors/{id}/profile`, `POST .../abn-verify\|super-decision`, `POST /contractor-documents/issue`, `/contractor-documents/{id}/void`, `GET /contractor-super`, `POST .../mark-paid`, `POST /tpar/{fy}/generate\|lodge` |
| Profitability & Adjustments | `POST /job-costs[/{id}/void]`, `GET|POST /expenses[/{id}/delete]`, `GET /profitability`, `/profitability/bookings/{id}`, `GET|POST /size-adjustments[/{id}/preview\|decide]` |

---

## Sample Request & Response Models

### `POST /api/finance/invoices` -> Request (`CreateInvoiceRequest`)
```json
{
  "accountId": "01950000-0000-7000-8000-000000000099",
  "issueDate": "2026-12-24",
  "dueDate": "2027-01-07",
  "lines": [
    {
      "bookingId": "01950000-0000-7000-8000-000000000400",
      "description": "Same-day Brisbane courier (S60-20261224-0001)",
      "quantity": 1,
      "amountExGst": 120.00,
      "gst": 12.00
    }
  ]
}
```

### `POST /api/finance/size-adjustments/{sizeAdjustmentId}/decide` -> Request (`DecideSizeAdjustmentRequest`)
```json
{
  "approve": true,
  "expectedVersion": 1,
  "note": "Verified oversize carton photo & dimension scan",
  "confirmToken": "sa_confirm_tok_abc123"
}
```
