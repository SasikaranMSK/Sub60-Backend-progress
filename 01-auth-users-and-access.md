# 01. Auth, Users, Roles & MFA Flows (`/api/auth`)

> Base prefix: `/api/auth` · Swagger group: `auth`  
> Source: [`AuthModule.cs`](../../Modules/Auth/AuthModule.cs), [`AuthApiEndpoints.cs`](../../Modules/Auth/Auth/Api/AuthApiEndpoints.cs), [`BrowserAuthApiEndpoints.cs`](../../Modules/Auth/Auth/Api/BrowserAuthApiEndpoints.cs), [`MfaApiEndpoints.cs`](../../Modules/Auth/Auth/Api/MfaApiEndpoints.cs), [`UserManagementEndpoints.cs`](../../Modules/Auth/Users/Api/UserManagementEndpoints.cs), [`RoleManagementEndpoints.cs`](../../Modules/Auth/Auth/Api/RoleManagementEndpoints.cs).

## Implemented Feature Flows

### Flow A: Native / Mobile Token Sign-Up, Sign-In & Bootstrap
1. Public sign-up: `POST /api/auth/self-register` (anonymous).
2. Email verification link: `GET /api/auth/verify-email?userId=...&token=...` (anonymous) or resend via `POST /api/auth/resend-verification`.
3. Sign in: `POST /api/auth/login-with-email` (email + password + optional `twoFactorCode`) or `POST /api/auth/login` (accepts **username**, **email**, or a linked **driver code** `fleet.drivers.external_reference` when `driver_user_id` is linked).
4. Registration & user creation (`POST /api/auth/register`, `POST /api/auth/self-register`, `POST /api/auth/users`): ASP.NET Identity validation errors (e.g., invalid username characters, password rules) return `400 Bad Request` (`User.<IdentityErrorCode>`), and duplicate username/email returns `409 Conflict`.
4. Bootstrap session: `GET /api/auth/me` and `GET /api/auth/permissions`.
5. Rotate tokens: `POST /api/auth/refresh-token`.
6. Mobile quick-unlock (PIN, Pattern, Fingerprint, Face ID): see [Mobile Quick-Unlock Guide](MOBILE-QUICK-UNLOCK.md) (`/api/auth/mobile/*`).
7. Sign out: `POST /api/auth/logout` or `POST /api/auth/logout-all`.

### Flow B: Browser Cookie + Antiforgery Session
1. Sign in via `POST /api/auth/browser/login` (sets auth cookies).
2. Fetch CSRF header token via `GET /api/auth/browser/antiforgery/token` and attach `X-CSRF-Token` on state-changing browser requests.
3. Refresh via `POST /api/auth/browser/refresh`; sign out via `POST /api/auth/browser/logout`.

### Flow C: MFA & Recent Step-Up (`auth.step-up`)
Many administrative endpoints (`POST /api/auth/users`, role mutations, restricted driver/customer data) require `"auth.step-up"`.
1. Setup TOTP: `POST /api/auth/mfa/setup` -> returns `sharedKey` and `authenticatorUri`.
2. Enable MFA: `POST /api/auth/mfa/enable` -> returns recovery codes.
3. Obtain step-up access token: `POST /api/auth/mfa/step-up` with password and authenticator code.
4. Disable MFA: `POST /api/auth/mfa/disable`.

### Flow D: Admin User & Role Administration
- Users (`UsersView` / `UsersCreate` / `UsersUpdate` / `UsersDelete` / `UsersManageRoles`): cursor-paginated directory, create, update, toggle active, assign/remove roles.
- Roles (`RolesView` / `RolesCreate` / `RolesUpdate` / `RolesDelete` / `RolesAssignPermission` / `RolesRemovePermission` / `RolesAddClaim` / `RolesRemoveClaim` / `RolesViewClaims`): create/update/delete roles, attach/remove scoped permissions (`Own` or `All`) and custom claims.

---

## Endpoints Inventory

| Method | Path (relative to `/api/auth`) | Auth / Permission | Notes |
|---|---|---|---|
| `POST` | `/self-register` | Anonymous | Public registration; requires email + `phoneNo` |
| `GET` | `/verify-email` | Anonymous | Query: `userId`, `token` |
| `POST` | `/resend-verification` | Anonymous | Always returns uniform success |
| `POST` | `/password/forgot` | Anonymous | Uniform response |
| `POST` | `/password/reset` | Anonymous | Body: `userId`, `token`, `newPassword` |
| `POST` | `/login` | Anonymous | Credential login |
| `POST` | `/login-with-email` | Anonymous | Email login + optional `includePermissions`, `twoFactorCode` |
| `POST` | `/refresh-token` | Anonymous | Rotates refresh token |
| `POST` | `/logout` | `auth.logout` | Revokes refresh token |
| `POST` | `/logout-all` | `auth.logout` | Revokes all sessions for current user |
| `GET` | `/me` | Authenticated | Profile, roles, permissions, field-policy & pending-policy counts |
| `GET` | `/permissions` | Authenticated | Effective permission strings |
| `POST` | `/register` | `users.create` + `auth.step-up` | Staff user creation |
| `POST` | `/browser/login` | Anonymous | Cookie-based login |
| `POST` | `/browser/refresh` | Cookie | Rotates browser session |
| `GET` | `/browser/antiforgery/token` | Authenticated | Issues CSRF token for browser writes |
| `POST` | `/browser/logout` | Authenticated | Clears browser session cookies |
| `POST` | `/mfa/setup` | Authenticated | Starts TOTP enrolment |
| `POST` | `/mfa/enable` | Authenticated | Confirms code and returns recovery codes |
| `POST` | `/mfa/disable` | Authenticated | Password + code required |
| `POST` | `/mfa/step-up` | Authenticated | Returns elevated short-lived `accessToken` |
| `POST` | `/users/` | `users.create` + `auth.step-up` | Admin create user |
| `GET` | `/users/` | `users.view` | Query: `limit` (1–200, default 50), `cursor`, `search`, `role`, `lockedOut` |
| `GET` | `/users/{id}` | `users.view` | User detail |
| `PUT` | `/users/{id}` | `users.update` + `auth.step-up` | Update user profile |
| `DELETE` | `/users/{id}` | `users.delete` + `auth.step-up` | Delete user |
| `POST` | `/users/{id}/toggle-active` | `users.update` + `auth.step-up` | Enable/disable user |
| `POST` | `/users/{id}/roles` | `users.manage_roles` + `auth.step-up` | Assign role |
| `DELETE` | `/users/{id}/roles/{roleName}` | `users.manage_roles` + `auth.step-up` | Remove role |
| `POST` | `/roles/` | `roles.create` + `auth.step-up` | Create role |
| `GET` | `/roles/` | `roles.view` | List roles |
| `GET` | `/roles/{roleName}` | `roles.view` | Role detail |
| `PUT` | `/roles/{roleName}` | `roles.update` + `auth.step-up` | Rename role |
| `DELETE` | `/roles/{roleName}` | `roles.delete` + `auth.step-up` | Delete role |
| `POST` | `/roles/{roleName}/permissions` | `roles.assign_permission` + `auth.step-up` | Assign permission + scope |
| `DELETE` | `/roles/{roleName}/permissions` | `roles.remove_permission` + `auth.step-up` | Remove permission + scope |
| `POST` | `/roles/{roleName}/claims` | `roles.add_claim` + `auth.step-up` | Add role claim |
| `DELETE` | `/roles/{roleName}/claims` | `roles.remove_claim` + `auth.step-up` | Remove role claim |
| `GET` | `/roles/{roleName}/claims` | `roles.view_claims` | List role claims |
| `POST` | `/mobile/passcode/setup` | Authenticated | Configure mobile PIN (4–8 digits) or Pattern (`0–8` nodes) |
| `POST` | `/mobile/biometric/register` | Authenticated | Register hardware-backed ECDSA SPKI public key (Fingerprint / Face ID) |
| `POST` | `/mobile/unlock/passcode` | Anonymous | Unlock mobile session with PIN or Pattern (5-attempt lockout) |
| `POST` | `/mobile/biometric/challenge` | Anonymous | Request 60-second single-use biometric challenge |
| `POST` | `/mobile/unlock/biometric` | Anonymous | Unlock mobile session with ECDSA-SHA256 signature |
| `GET` | `/mobile/credentials` | Authenticated | List registered quick-unlock devices |
| `DELETE` | `/mobile/credentials/{deviceId}` | Authenticated | Revoke quick-unlock (`?method=all\|passcode\|biometric`) |

---

## Sample Request & Response Models

### `POST /api/auth/self-register` -> Request
```json
{
  "firstName": "Alex",
  "lastName": "Morgan",
  "email": "alex@example.com",
  "phoneNo": "+61412345678",
  "password": "StrongPassword!123",
  "username": "alex.morgan"
}
```

### `POST /api/auth/login-with-email` -> Request & Response
```json
{
  "email": "alex@example.com",
  "password": "StrongPassword!123",
  "includePermissions": true,
  "twoFactorCode": null
}
```

```json
{
  "id": "01950000-0000-7000-8000-000000000001",
  "firstName": "Alex",
  "lastName": "Morgan",
  "email": "alex@example.com",
  "phoneNo": "+61412345678",
  "username": "alex.morgan",
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "def50200...",
  "refreshTokenExpiresAt": "2026-12-31T00:00:00Z",
  "permissions": ["portal.own.access"],
  "roles": ["Customer"]
}
```

### `GET /api/auth/me` -> Response (`CurrentUserResponse`)
```json
{
  "id": "01950000-0000-7000-8000-000000000001",
  "username": "alex.morgan",
  "email": "alex@example.com",
  "firstName": "Alex",
  "lastName": "Morgan",
  "roles": ["Customer"],
  "permissions": ["portal.own.access"],
  "fieldPolicyRulesCount": 3,
  "pendingPoliciesCount": 1
}
```

### `POST /api/auth/mfa/step-up` -> Request & Response
```json
{
  "password": "StrongPassword!123",
  "code": "123456"
}
```

```json
{
  "accessToken": "eyJhbGciOi...",
  "expiresAt": "2026-12-24T06:00:00Z"
}
```

### `POST /api/auth/roles/` & `POST /api/auth/roles/{roleName}/permissions`
```json
{
  "roleName": "OperationsLead",
  "level": 30
}
```

```json
{
  "permission": "dispatch.manage",
  "scope": "All"
}
```
