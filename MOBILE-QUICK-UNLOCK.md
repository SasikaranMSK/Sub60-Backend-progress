# Mobile Quick-Unlock Guide (Fingerprint, Face ID, PIN & Pattern)

> Base prefix: `/api/auth/mobile` · Swagger group: `auth`  
> Source: [`MobileAuthEndpoints.cs`](../../Modules/Auth/Auth/Api/MobileAuthEndpoints.cs), [`MobileAuthCommandsAndQueries.cs`](../../Modules/Auth/Auth/Application/MobileAuthCommandsAndQueries.cs), [`MobileDeviceCredential.cs`](../../Modules/Auth/Auth/Domain/MobileDeviceCredential.cs)

Mobile users can unlock the app and obtain fresh JWT `accessToken` + `refreshToken` pairs using **PIN**, **Pattern**, **Fingerprint**, or **Face ID** without entering their email/username and password again.

---

## Security Model

- **First-time enrollment requires an authenticated session**: The user signs in once with `POST /api/auth/login` or `POST /api/auth/login-with-email`, stores `userId` and a stable app-generated `deviceId` (e.g. UUID stored in Keychain / EncryptedSharedPreferences), and registers their chosen unlock method(s).
- **PIN & Pattern**:
  - `Pin`: 4 to 8 ASCII digits (`^\d{4,8}$`).
  - `Pattern`: 4 to 9 unique grid nodes (`0`–`8`) joined by `-` (for example, `"0-1-2-5-8"`).
  - Stored hashed on the server using ASP.NET Core `IPasswordHasher<MobileDeviceCredential>` (PBKDF2).
  - **Brute-force protection**: 5 consecutive failed unlock attempts lock the device's quick-unlock for **15 minutes** (`MOBILE_PASSCODE_LOCKED`). The user can still sign in with their password at any time.
- **Fingerprint & Face ID (Hardware-Backed Challenge-Response)**:
  - The mobile app generates an **ECDSA P-256** keypair inside **iOS Secure Enclave** or **Android Keystore**, gated by Face ID / Touch ID / `BiometricPrompt`.
  - Only the **SubjectPublicKeyInfo (SPKI) public key** is sent to the backend during registration.
  - On unlock, the app requests a single-use **60-second CSPRNG challenge**, signs the UTF-8 challenge bytes with the biometric-unlocked private key, and exchanges the signature for fresh tokens. Both **IEEE P1363** (`r||s`) and **ASN.1 DER** signatures are accepted.

---

## Endpoints

### 1. Setup PIN or Pattern *(Authenticated)*
`POST /api/auth/mobile/passcode/setup`

**Request**
```json
{
  "deviceId": "ios-9f2c1b4e-8a11-4d30-9c22-112233445566",
  "deviceName": "Driver iPhone 15",
  "platform": "iOS",
  "kind": "Pin",
  "passcode": "482910"
}
```
> For a Pattern, set `"kind": "Pattern"` and `"passcode": "0-1-2-5-8"`.

**Response (`200 OK`)**
```json
{
  "id": "019b6500-0000-7000-8000-000000000001",
  "deviceId": "ios-9f2c1b4e-8a11-4d30-9c22-112233445566",
  "deviceName": "Driver iPhone 15",
  "platform": "iOS",
  "passcodeKind": "Pin",
  "hasBiometric": false,
  "biometricType": "None",
  "isLocked": false,
  "lockedUntil": null,
  "lastUsedAt": null,
  "createdAt": "2026-12-28T06:00:00Z"
}
```

---

### 2. Unlock with PIN or Pattern *(Anonymous)*
`POST /api/auth/mobile/unlock/passcode`

**Request**
```json
{
  "userId": "019b2a6e-0000-7000-8000-000000000001",
  "deviceId": "ios-9f2c1b4e-8a11-4d30-9c22-112233445566",
  "kind": "Pin",
  "passcode": "482910"
}
```

**Response (`200 OK`)**
```json
{
  "userId": "019b2a6e-0000-7000-8000-000000000001",
  "deviceId": "ios-9f2c1b4e-8a11-4d30-9c22-112233445566",
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "c7a8f2a1-...",
  "refreshTokenExpiresAt": "2027-01-27T06:00:00Z"
}
```

---

### 3. Register Fingerprint or Face ID *(Authenticated)*
`POST /api/auth/mobile/biometric/register`

**Request**
```json
{
  "deviceId": "android-7a3e9c10-...",
  "deviceName": "Pixel 8 Pro",
  "platform": "Android",
  "biometricType": "Fingerprint",
  "publicKeySpki": "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE..."
}
```
> `biometricType`: `"Fingerprint"` | `"FaceId"` | `"Biometric"`.  
> `publicKeySpki`: Base64-encoded ECDSA SubjectPublicKeyInfo (PEM headers/newlines are automatically stripped if present).

---

### 4. Unlock with Fingerprint or Face ID *(Anonymous — 2-Step)*

#### Step 4a: Request Single-Use Challenge
`POST /api/auth/mobile/biometric/challenge`

```json
{
  "userId": "019b2a6e-0000-7000-8000-000000000001",
  "deviceId": "android-7a3e9c10-..."
}
```

**Response (`200 OK`)**
```json
{
  "challenge": "9xK2mP7q...",
  "expiresAt": "2026-12-28T06:01:00Z"
}
```

#### Step 4b: Sign Challenge Locally & Exchange for Tokens
Prompt the user with `BiometricPrompt` (Android) or `LAContext` / Face ID (iOS), sign `Encoding.UTF8.GetBytes(challenge)` with the private key using `SHA256withECDSA`, and send:

`POST /api/auth/mobile/unlock/biometric`

```json
{
  "userId": "019b2a6e-0000-7000-8000-000000000001",
  "deviceId": "android-7a3e9c10-...",
  "challenge": "9xK2mP7q...",
  "signature": "MEUCIQDx..."
}
```

Returns the same `MobileUnlockResponse` (`accessToken`, `refreshToken`, `refreshTokenExpiresAt`).

---

### 5. List & Revoke Registered Devices *(Authenticated)*
- `GET /api/auth/mobile/credentials` — returns `List<MobileCredentialSummaryResponse>` for the current user.
- `DELETE /api/auth/mobile/credentials/{deviceId}?method=all|passcode|biometric` — disables a specific unlock method or revokes the entire device credential.

---

## Error Codes

| Code | HTTP | Meaning |
|---|---|---|
| `MOBILE_PIN_INVALID` | `400` | PIN is not 4–8 digits |
| `MOBILE_PATTERN_INVALID` | `400` | Pattern is not 4–9 unique nodes (`0–8` joined by `-`) |
| `MOBILE_BIOMETRIC_KEY_INVALID` | `400` | Public key is not a valid ECDSA SPKI key |
| `MOBILE_UNLOCK_NOT_CONFIGURED` | `401` | No active credential for `(userId, deviceId)` |
| `MOBILE_PASSCODE_INVALID` | `401` | Wrong PIN or pattern |
| `MOBILE_PASSCODE_LOCKED` | `400` | 5 failed attempts reached; locked for 15 minutes |
| `MOBILE_CHALLENGE_EXPIRED` | `401` | Challenge missing, already used, or >60s old |
| `MOBILE_BIOMETRIC_SIGNATURE_INVALID` | `401` | ECDSA-SHA256 signature verification failed |
| `MOBILE_ACCOUNT_DISABLED` | `401` | User account is locked out |
