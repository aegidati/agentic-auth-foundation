# Authentication Recipe — web-stack

Profile: web-stack
Stack: React SPA + Clean Architecture Backend (Node/TypeScript) + PostgreSQL

## Overview

This recipe describes the recommended authentication architecture for projects using the web-stack profile. The client is a React single-page application. The backend is a Node/TypeScript Clean Architecture service. Both communicate over HTTPS using bearer token authentication.

## Recommended AuthProvider

Azure Entra ID via MSAL React (`@azure/msal-react`, `@azure/msal-browser`).

Rationale: Entra ID provides enterprise-grade identity, supports OIDC and OAuth 2.0, integrates natively with MSAL React, and aligns with the Microsoft ecosystem used for Postgres passwordless authentication and Azure resource access.

## Token Strategy

**IdentityToken (Access Token)**:
- Format: JWT signed by Entra ID
- Lifetime: short (configurable, default ~1 hour)
- Audience: backend API application registration URI (e.g. `api://<client-id>/api`)
- Carried in: `Authorization: Bearer <token>` header on every backend request

**RefreshCredential (Refresh Token)**:
- Lifetime: long (configurable, default ~90 days)
- Storage: MSAL browser cache (sessionStorage or localStorage depending on configuration — see ADR)
- Rotation: configurable at provider level

## Session Model

- AuthSession lives entirely in the MSAL browser cache.
- No server-side session store is required.
- Backend is fully stateless: it validates the IdentityToken on every request, no session lookup.
- Token refresh is handled transparently by MSAL React using `acquireTokenSilent`.

## Token Storage Decision

MSAL React defaults to sessionStorage. Projects should document their choice in an ADR.

Options:
- `sessionStorage`: token lost on tab close, suitable for most applications
- `localStorage`: token persists across sessions, increased XSS risk, document rationale
- `memoryStorage`: most secure, user re-authenticates on page refresh

## Backend Validation Pattern

On every protected request the backend must:

1. Extract the bearer token from the `Authorization` header.
2. Fetch or cache the Entra ID JWKS (JSON Web Key Set) from the well-known endpoint.
3. Verify the JWT signature using the appropriate public key.
4. Validate `exp` (expiry), `aud` (audience matches backend API URI), `iss` (issuer matches tenant).
5. Extract `sub` (subject) from TokenClaims.
6. Resolve `User` entity using `sub`.
7. Resolve tenant context per IDENTITY-ACCESS domain rules.
8. Evaluate `Permission` for the `User`-`Tenant` pair.

Libraries to consider (not prescribed): `jsonwebtoken`, `jose`, `passport-azure-ad`.

## Client Scaffolding Hints

Folder structure to plan as backlog tasks (no implementation prescribed):

```
app/web/src/
  auth/
    msalConfig.ts          — MSAL PublicClientApplication configuration
    AuthContext.tsx         — React context exposing current account and login/logout
    useAuth.ts             — custom hook wrapping MSAL React hooks
    ProtectedRoute.tsx      — route guard redirecting unauthenticated users
  services/
    apiClient.ts           — HTTP client with acquireTokenSilent + Authorization header injection
```

## Backend Scaffolding Hints

```
app/backend/src/
  auth/
    tokenValidator.ts      — JWT signature and claims validation
    authMiddleware.ts      — Express/Fastify middleware applying tokenValidator
    permissionChecker.ts   — Permission evaluation using IDENTITY-ACCESS domain
```

## ADR Seeds Specific To This Profile

In addition to the shared ADR seeds in AUTHENTICATION/ADR-SEEDS.md, resolve these for web-stack:

1. **Entra ID App Registration**: single-tenant or multi-tenant? What redirect URI?
2. **Token Storage**: sessionStorage vs localStorage vs memoryStorage? Document XSS risk posture.
3. **MSAL Cache Location**: align storage choice with organization security policy.
4. **Refresh Token Rotation**: enable at provider level? Rotate on every use?
5. **Silent Authentication Timeout**: what happens when `acquireTokenSilent` fails? Redirect or show error?
6. **Logout Type**: `logoutPopup` vs `logoutRedirect`? Clear provider session?

## Integration With IDENTITY-ACCESS Domain

After backend validates the IdentityToken:

- `TokenClaims.subject` → resolves `User.id`
- `User.id` + tenant context → resolves `TenantMembership`
- `TenantMembership.status` must be `Active` to proceed
- `TenantMembership.role` determines permission scope
