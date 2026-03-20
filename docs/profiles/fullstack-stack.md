# Authentication Recipe — fullstack-stack

Profile: fullstack-stack
Stack: React SPA + Flutter Client + Clean Architecture Backend (Node/TypeScript) + PostgreSQL + Composition Layer

## Overview

This recipe describes the recommended authentication architecture for projects using the fullstack-stack profile. Both a React web client and a Flutter mobile client exist, sharing the same backend and the same AuthProvider. Authentication architecture must be unified so both clients use the same IdentityToken format and the same backend validation path.

## Recommended AuthProvider

Unified Azure Entra ID via MSAL React (web) and MSAL Mobile SDK (mobile).

Rationale: A single Entra ID application registration (or two related registrations sharing the same backend audience) ensures identical JWT validation on the backend regardless of which client issued the request.

## Token Strategy

**Common to both clients**:
- IdentityToken: JWT signed by Entra ID, same audience, same issuer
- Backend validation: identical path for web and mobile requests
- Tenant context: carried in request header `X-Tenant-Context: <tenantId>`

**Web client (React)**:
- RefreshCredential stored in MSAL browser cache (sessionStorage or configured variant)
- Token refresh via `acquireTokenSilent`

**Mobile client (Flutter)**:
- RefreshCredential stored in platform-specific secure storage (Keychain/Keystore)
- Token refresh via MSAL mobile SDK

## Session Model

- Two independent AuthSessions exist: one per client type.
- Sessions are not synchronized: logging out on web does not terminate the mobile session unless explicit cross-session logout is implemented (see ADR).
- Backend is fully stateless and does not distinguish client type.

## Backend Validation Pattern

Identical to web-stack validation. The backend validates the bearer token on every protected request regardless of whether the caller is the React SPA or the Flutter app.

## Tenant Context Across Clients

Both clients must implement consistent tenant context handling:

- React SPA: store active tenant in memory or sessionStorage, send in `X-Tenant-Context` header.
- Flutter app: store active tenant in memory, send in `X-Tenant-Context` header.

Tenant switching is available on both clients. When a User switches tenant on web, the mobile session retains the previous tenant context until the user explicitly switches there too (unless cross-client sync is implemented — see ADR).

## Client Scaffolding Hints

Web (React) — same as web-stack profile:
```
app/web/src/auth/           — msalConfig, AuthContext, useAuth, ProtectedRoute
app/web/src/services/       — apiClient with token injection
```

Mobile (Flutter) — same as mobile-stack profile:
```
app/client/lib/auth/        — msal_config, auth_service, auth_state
app/client/lib/services/    — api_client with token injection
```

Backend (shared):
```
app/backend/src/auth/       — tokenValidator, authMiddleware, permissionChecker
```

## ADR Seeds Specific To This Profile

In addition to the shared ADR seeds in AUTHENTICATION/ADR-SEEDS.md, resolve these for fullstack-stack:

1. **Unified vs Separate App Registrations**: one Entra ID app registration for both clients, or separate registrations sharing the same backend audience?
2. **Cross-Client Logout Synchronization**: if User logs out on web, should the mobile session also be invalidated? Requires server-side token revocation or push notification.
3. **Tenant Context Consistency**: can web and mobile sessions be active in different tenants simultaneously? Document the business rule.
4. **Composition Layer Auth**: if a composition layer (e.g. API gateway) sits in front of the backend, where does token validation occur? At the gateway or at each service?
5. **Device Registration For Audit**: should mobile devices be registered as known devices in the User model for cross-client audit visibility?

## Integration With IDENTITY-ACCESS Domain

Both clients resolve identity and tenant context through the same backend:

- `TokenClaims.subject` → `User.id`
- `X-Tenant-Context` header → tenant context candidate
- Backend validates `TenantMembership.status === Active` before evaluating permissions
- Same `Permission` evaluation logic regardless of client origin
