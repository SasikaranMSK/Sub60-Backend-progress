# 02. Customer Registrations, Business Accounts & Portal (`/api/customers`)

> Base prefix: `/api/customers` · Swagger group: `customers`  
> Source: [`RegistrationEndpoints.cs`](../../Modules/Customers/Registrations/RegistrationEndpoints.cs), [`AccountEndpoints.cs`](../../Modules/Customers/Accounts/Api/AccountEndpoints.cs), [`PortalEndpoints.cs`](../../Modules/Customers/Portal/Api/PortalEndpoints.cs).

## Implemented Feature Flows

### Flow A: Business Account Application & Credit Approval
1. Staff record an application: `POST /api/customers/registrations` with `Idempotency-Key`.
2. Credit reviewer lists pending applications: `GET /api/customers/registrations?status=Pending`.
3. Decision:
   - Approve and provision an approved `BusinessAccount`: `POST /api/customers/registrations/{id}/approve`.
   - Or reject with reason: `POST /api/customers/registrations/{id}/reject`.

### Flow B: Staff Account Lifecycle, Approval Standing & Preferred Payment Type
1. Directory search: `GET /api/customers/accounts/search` (cursor-paginated) or `GET /api/customers/accounts` / `/archived`.
2. Create or update aggregate by stable code: `PUT /api/customers/accounts/by-code/{accountCode}`. Null sections remain untouched; provided `addresses`/`contacts` replace their sets; `pricingAgreements` and `monthlyActivity` merge by key. Does **not** alter `status`, `creditLimit`, or `canBookOnAccount`.
3. Standing & credit decision: `PUT /api/customers/accounts/{accountId}/standing` (sets `Status`: `Pending=0`, `Approved=1`, `Rejected=2`, `Suspended=3`, `ApprovedAt`/`NotApprovedAt`, `CreditLimit`, `CanBookOnAccount`, `PreferredPaymentType`, and audit reason). Bulk pending approval: `POST /api/customers/accounts/approve-pending`.
4. Preferred payment type: `PUT /api/customers/accounts/{accountId}/preferred-payment-type` (`Unspecified=0`, `Card=1`, `OnAccount=2`, `BankTransfer=3`, `DirectDebit=4`, `CashOnDelivery=5`). `OnAccount` requires an approved account with `CanBookOnAccount = true`.
5. Measurement tolerance: `PUT /api/customers/accounts/{accountId}/measurement-tolerance` (requires `accounts.manage` + `auth.step-up` + `Idempotency-Key`).
6. Sub-resources: `/contacts`, `/saved-addresses`, `/pricing-agreements/{agreementId}/review`, `/balances`, `/monthly-activity`, `/archive`, `/restore`, `/batch`.

### Flow C: Customer Portal (`/api/customers/my`) & Staff Access Grants
1. Staff link a portal user to a `BusinessAccount`: `POST /api/customers/portal-users/{portalUserId}/accounts/{accountId}`.
2. Customer loads bootstrap profile and granted accounts: `GET /api/customers/my/profile`.
3. Customer manages preferred payment type for a granted account: `PUT /api/customers/my/accounts/{accountId}/preferred-payment-type`.
4. Customer manages saved addresses: `GET/POST /api/customers/my/addresses`.
5. Customer manages own bookings (`/my/bookings`, `/quote`, `/confirm`, `/cancel`) and portal comms (`/my/bookings/{id}/messages`, etc.; see files 03 and 04).

---

## Endpoints Inventory

| Method | Path (relative to `/api/customers`) | Permission / Policy | Notes |
|---|---|---|---|
| `GET` | `/registrations` | `customers.accounts.manage` (`All`) | Query: `status`, `search`, `limit`, `cursor` |
| `POST` | `/registrations` | `customers.accounts.manage` (`All`) | Header: `Idempotency-Key` |
| `POST` | `/registrations/{id}/approve` | `customers.accounts.credit` (`All`) | Creates approved account + reason |
| `POST` | `/registrations/{id}/reject` | `customers.accounts.credit` (`All`) | Records rejection reason |
| `GET` | `/accounts/search` | `customers.accounts.view` (`All`) | Cursor-paginated account directory |
| `GET` | `/accounts` | `customers.accounts.view` (`All`) | Active accounts list |
| `GET` | `/accounts/archived` | `customers.accounts.view` (`All`) | Archived accounts list |
| `GET` | `/accounts/{accountId}` | `customers.accounts.view` (`All`) | Includes approval timestamps & `preferredPaymentType` |
| `GET` | `/accounts/by-code/{accountCode}` | `customers.accounts.view` (`All`) | Lookup by account code |
| `PUT` | `/accounts/by-code/{accountCode}` | `customers.accounts.manage` (`All`) | Idempotent aggregate upsert |
| `PUT` | `/accounts/{accountId}/standing` | `customers.accounts.credit` (`All`) | Credit & approval decision |
| `PUT` | `/accounts/{accountId}/preferred-payment-type` | `customers.accounts.manage` (`All`) | Staff sets default payment method |
| `POST` | `/accounts/approve-pending` | `customers.accounts.credit` (`All`) | Header: `Idempotency-Key` |
| `POST` | `/accounts/{accountId}/archive` | `customers.accounts.manage` (`All`) | Soft archive |
| `POST` | `/accounts/{accountId}/restore` | `customers.accounts.manage` (`All`) | Restore archived account |
| `POST` | `/accounts/batch` | `customers.accounts.manage` (`All`) | Bulk save |
| `POST` | `/accounts/batch/preview` | `customers.accounts.manage` (`All`) | Dry-run validation |
| `GET` | `/accounts/{accountId}/contacts` | `customers.accounts.view` (`All`) | Optional `role` filter |
| `GET` | `/accounts/{accountId}/saved-addresses` | `customers.accounts.view` (`All`) | Query: `search`, `postcode` |
| `PUT` | `/accounts/{accountId}/saved-addresses/{number}/location` | `customers.accounts.manage` (`All`) | Sets coordinates / place |
| `POST` | `/accounts/saved-addresses/batch` | `customers.accounts.manage` (`All`) | Bulk saved addresses |
| `POST` | `/accounts/pricing-agreements/approve-review-required` | `customers.pricing.activate` (`All`) | Bulk pricing review |
| `POST` | `/accounts/{accountId}/pricing-agreements/{agreementId}/review` | `customers.pricing.activate` (`All`) | Approve/reject custom agreement |
| `GET` | `/accounts/{accountId}/balances` | `customers.accounts.finance.view` (`All`) | Balance snapshots |
| `GET` | `/accounts/{accountId}/monthly-activity` | `customers.accounts.finance.view` (`All`) | Query: `from`, `to` |
| `PUT` | `/accounts/{accountId}/measurement-tolerance` | `customers.accounts.manage` + `auth.step-up` | Header: `Idempotency-Key` |
| `GET` | `/portal-users/{portalUserId}/accounts` | `customers.portal.manage` (`All`) | List granted accounts |
| `POST` | `/portal-users/{portalUserId}/accounts/{accountId}` | `customers.portal.manage` (`All`) | Grant portal user access |
| `DELETE` | `/portal-users/{portalUserId}/accounts/{accountId}` | `customers.portal.manage` (`All`) | Revoke access (`reason` query) |
| `GET` | `/my/profile` | `customers.portal.own.access` | Portal user + granted accounts summary |
| `PUT` | `/my/accounts/{accountId}/preferred-payment-type` | `customers.portal.own.access` | Self-service preferred payment type |
| `GET` | `/my/addresses` | `customers.portal.own.access` | Optional `accountId` query |
| `POST` | `/my/addresses` | `customers.portal.own.access` | Create saved portal address |

---

## Sample Request & Response Models

### `POST /api/customers/registrations` -> Request & Decision
```json
{
  "companyName": "Acme Logistics Pty Ltd",
  "contactName": "Sam Taylor",
  "email": "accounts@acmelogistics.com.au",
  "phone": "+61730001234",
  "abn": "51824753556",
  "requestedTerms": "14D"
}
```

```json
{
  "accountCode": "ACME01",
  "reason": "Verified ABN and trade references"
}
```

### `PUT /api/customers/accounts/by-code/{accountCode}` -> Request (`SaveAccountRequest`)
```json
{
  "kind": "Business",
  "companyName": "Acme Logistics Pty Ltd",
  "legalName": "Acme Logistics Holdings Pty Ltd",
  "abn": "51824753556",
  "customerGroupCode": "CORP",
  "preferredPaymentType": "Card",
  "addresses": [
    {
      "kind": "Billing",
      "address": {
        "line1": "100 Eagle St",
        "suburb": "Brisbane",
        "state": "QLD",
        "postcode": "4000",
        "country": "AU"
      }
    }
  ],
  "contacts": [
    {
      "role": "Accounts",
      "name": "Sam Taylor",
      "email": "accounts@acmelogistics.com.au",
      "phone": "+61730001234"
    }
  ]
}
```

### `PUT /api/customers/accounts/{accountId}/standing` -> Request (`ChangeAccountStandingRequest`)
```json
{
  "status": "Approved",
  "creditLimit": 15000.00,
  "canBookOnAccount": true,
  "reason": "14-day trade facility approved",
  "preferredPaymentType": "OnAccount"
}
```

### `GET /api/customers/my/profile` -> Response (`PortalProfileResponse`)
```json
{
  "userId": "01950000-0000-7000-8000-000000000001",
  "customerProfileId": "01950000-0000-7000-8000-000000000010",
  "name": "Alex Morgan",
  "email": "alex@acmelogistics.com.au",
  "phoneE164": "+61412345678",
  "companyName": "Acme Logistics Pty Ltd",
  "accounts": [
    {
      "accountId": "01950000-0000-7000-8000-000000000099",
      "accountCode": "ACME01",
      "companyName": "Acme Logistics Pty Ltd",
      "kind": "Business",
      "status": "Approved",
      "canBookOnAccount": true,
      "isApproved": true,
      "approvedAt": "2026-12-23T04:15:00Z",
      "notApprovedAt": null,
      "preferredPaymentType": "OnAccount"
    }
  ],
  "savedAddressCount": 12,
  "activeConsentCount": 2
}
```
