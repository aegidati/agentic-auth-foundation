# Authentication Recipe — mobile-stack

Profile: mobile-stack
Stack: Flutter Client + Clean Architecture Backend (Node/TypeScript) + PostgreSQL

## Overview

This recipe describes the recommended authentication architecture for projects using the mobile-stack profile. The client is a Flutter mobile application running on iOS and/or Android. The backend is a Node/TypeScript Clean Architecture service. Authentication uses a native mobile SDK delegating to the platform identity system.

## Recommended AuthProvider

Azure Entra ID via MSAL for Flutter or Microsoft Authentication Library Mobile SDK.

Rationale: MSAL Mobile integrates with the platform-native broker (Microsoft Authenticator on iOS and Android), provides secure token storage via platform-specific mechanisms, and produces the same JWT format validated by the backend.

## Token Strategy

**IdentityToken (Access Token)**:
- Format: JWT signed by Entra ID
- Lifetime: short (configurable, default ~1 hour)
- Audience: backend API application registration URI
- Carried in: `Authorization: Bearer <token>` header on every backend request

**RefreshCredential (Refresh Token)**:
- Lifetime: long
- Storage: platform-specific secure storage (iOS Keychain, Android Keystore)
- Accessed only by the MSAL Mobile SDK, not by application code directly

## Session Model

- AuthSession lives in the MSAL mobile cache backed by platform secure storage.
- No HTTP session or server-side session store is required.
- Backend is fully stateless: validates the IdentityToken on every request.
- Token refresh is handled by MSAL mobile SDK using the cached RefreshCredential.
- On app restart, MSAL restores the AuthSession from secure storage silently.

## Token Storage

Platform-specific secure storage is used by the MSAL SDK automatically:

- iOS: iOS Keychain
- Android: Android Keystore / Encrypted SharedPreferences

Application code must not attempt to read or write tokens directly to non-secure storage locations.

## Backend Validation Pattern

Identical to web-stack validation. On every protected request:

1. Extract bearer token from `Authorization` header.
2. Verify JWT signature against Entra ID JWKS.
3. Validate `exp`, `aud`, `iss`.
4. Extract `sub` from TokenClaims.
5. Resolve `User` entity.
6. Resolve tenant context.
7. Evaluate `Permission`.

The backend does not differentiate between a mobile client and a web client at the token validation level.

## Client Scaffolding Hints

```
app/client/lib/
  auth/
    msal_config.dart           — MSAL initialization with client ID and redirect URI
    auth_service.dart          — acquireTokenSilent, acquireTokenInteractive, logout
    auth_state.dart            — AuthSession state model (logged in / logged out / loading)
  services/
    api_client.dart            — HTTP client injecting bearer token on protected calls
```

## ADR Seeds Specific To This Profile

In addition to the shared ADR seeds in AUTHENTICATION/ADR-SEEDS.md, resolve these for mobile-stack:

1. **Broker Usage**: use Microsoft Authenticator broker for SSO across apps, or embedded browser only?
2. **Platform Secure Storage**: confirm MSAL handles Keychain/Keystore, or is additional wrapping needed?
3. **Silent Auth Failure**: what is the UX when `acquireTokenSilent` fails on app foreground? Re-authenticate immediately or show a dismissable prompt?
4. **Logout Behavior**: clear local cache only, or redirect to provider logout and clear Authenticator session?
5. **Device Registration**: should device registration be tracked in the User or TenantMembership model for audit?
6. **Offline Mode**: can the app function with a cached token when offline? What is the expiry tolerance?

## Integration With IDENTITY-ACCESS Domain

After backend validates the IdentityToken:

- `TokenClaims.subject` → resolves `User.id`
- Tenant context resolved per IDENTITY-ACCESS rules
- `TenantMembership.status` must be `Active`
- `TenantMembership.role` determines permission scope

Mobile clients sending tenant-scoped requests should include `X-Tenant-Context: <tenantId>` header when the User belongs to more than one tenant.
