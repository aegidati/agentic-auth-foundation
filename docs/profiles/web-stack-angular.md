# Authentication Recipe — web-stack-angular

Profile: web-stack-angular
Stack: Angular SPA + Clean Architecture Backend (Node/TypeScript) + PostgreSQL

## Overview

This recipe describes the recommended authentication architecture for projects using the web-stack-angular profile. The client is an Angular single-page application. The backend is a Node/TypeScript Clean Architecture service. Authentication uses MSAL Angular, which provides an HTTP interceptor for automatic token injection and route guards for protecting navigation.

## Recommended AuthProvider

Azure Entra ID via MSAL Angular (`@azure/msal-angular`, `@azure/msal-browser`).

Rationale: MSAL Angular provides Angular-native integration including an `MsalInterceptor` that automatically injects the bearer token into HTTP requests and an `MsalGuard` for protecting routes, reducing boilerplate compared to manual token management.

## Token Strategy

**IdentityToken (Access Token)**:
- Format: JWT signed by Entra ID
- Lifetime: short (configurable, default ~1 hour)
- Audience: backend API application registration URI
- Injected automatically by `MsalInterceptor` on configured routes

**RefreshCredential (Refresh Token)**:
- Stored in MSAL browser cache (sessionStorage by default)
- Renewed transparently by MSAL Angular via `acquireTokenSilent`

## Session Model

- AuthSession lives in the MSAL browser cache.
- `MsalBroadcastService` provides an observable stream of authentication state changes.
- No server-side session store required.
- Backend is fully stateless.

## Angular-Specific Integration Points

**HTTP Interceptor**: `MsalInterceptor` intercepts outbound HTTP requests matching configured URL patterns and adds the `Authorization: Bearer` header automatically.

**Route Guard**: `MsalGuard` can be applied to Angular routes to redirect unauthenticated users to the Entra ID login page.

**Token Acquisition**: Token acquisition uses `acquireTokenSilent` first; falls back to `acquireTokenPopup` or `acquireTokenRedirect` if the silent attempt fails.

## Backend Validation Pattern

Identical to web-stack:

1. Extract bearer token from `Authorization` header.
2. Verify JWT signature against Entra ID JWKS.
3. Validate `exp`, `aud`, `iss`.
4. Extract `sub` from TokenClaims.
5. Resolve `User` entity.
6. Resolve tenant context.
7. Evaluate `Permission`.

## Client Scaffolding Hints

```
app/web/src/
  app.config.ts              — provide MsalModule, MsalInterceptor, MsalGuard
  auth/
    msal.config.ts           — MSAL PublicClientApplication and interceptor configuration
    auth.service.ts          — wrapper service for login, logout, account state
  guards/
    auth.guard.ts            — MsalGuard wrapper or custom canActivate
  interceptors/
    (handled by MsalInterceptor via app.config.ts)
```

## ADR Seeds Specific To This Profile

In addition to the shared ADR seeds in AUTHENTICATION/ADR-SEEDS.md, resolve these for web-stack-angular:

1. **Entra ID App Registration**: SPA redirect URI must be registered. Single-tenant or multi-tenant?
2. **MsalInterceptor URL Whitelist**: which API base URLs should the interceptor protect? Document scope mapping per URL.
3. **Interactive Flow**: popup or redirect for interactive login? Redirect is recommended for mobile-responsive Angular apps.
4. **MsalGuard Behavior**: redirect to login silently or show a loading state before redirect?
5. **Token Storage**: `sessionStorage` vs `localStorage` — same considerations as web-stack. Document in ADR.
6. **Logout**: `logoutPopup` vs `logoutRedirect`? Clear Entra ID session?

## Integration With IDENTITY-ACCESS Domain

After backend validates the IdentityToken:

- `TokenClaims.subject` → resolves `User.id`
- Tenant context resolved per IDENTITY-ACCESS rules
- `TenantMembership.status` must be `Active`
- `TenantMembership.role` determines permission scope
