# Authentication Recipe — fullstack-angular-dotnet

Profile: fullstack-angular-dotnet
Stack: Angular SPA + .NET Backend + Flutter Client + PostgreSQL

## Overview

This recipe describes the recommended authentication architecture for projects using the fullstack-angular-dotnet profile. An Angular web client and a Flutter mobile client share a .NET backend. The unified AuthProvider is Azure Entra ID.

## Recommended AuthProvider

Unified Azure Entra ID.

- Angular client: MSAL Angular (`@azure/msal-angular`)
- Flutter client: MSAL Mobile SDK
- .NET backend: `Microsoft.Identity.Web`

All three share the same Entra ID tenant. The backend API audience is registered once and accepted universally.

> **Note on provider portability**: Microsoft.Identity.Web is the recommended
> library when the project uses Azure Entra ID as AuthProvider. If Auth0 is
> chosen as the AuthProvider, replace Microsoft.Identity.Web with standard
> ASP.NET Core JWT Bearer middleware (`Microsoft.AspNetCore.Authentication.JwtBearer`)
> configured with the Auth0 JWKS endpoint and audience. The backend validation
> pattern remains identical.

## Token Strategy

Same unified JWT strategy as fullstack-stack, with .NET-specific backend:

- Angular: `MsalInterceptor` injects bearer token automatically
- Flutter: MSAL Mobile SDK manages tokens in platform secure storage
- .NET backend: `Microsoft.Identity.Web` validates bearer token on every protected request

## Session Model

- Angular: MSAL browser cache (sessionStorage or configured variant)
- Flutter: platform-specific secure storage (Keychain/Keystore)
- .NET backend: fully stateless

## Backend Validation Pattern

Declarative via `Microsoft.Identity.Web` — same as api-stack-dotnet:

```csharp
builder.Services.AddMicrosoftIdentityWebApiAuthentication(
    builder.Configuration, configSectionName: "AzureAd");
```

All controllers or minimal API endpoints requiring authentication apply `[Authorize]`. Tenant context middleware runs after authentication.

## Client Scaffolding Hints

Angular (web) — same as web-stack-angular:
```
app/web/src/
  app.config.ts               — MsalModule, MsalInterceptor, MsalGuard
  auth/msal.config.ts         — MSAL configuration
  auth/auth.service.ts        — login, logout, account state
```

Flutter (mobile) — same as mobile-stack:
```
app/client/lib/auth/
  msal_config.dart
  auth_service.dart
  auth_state.dart
```

.NET backend — same as api-stack-dotnet:
```
app/backend/src/
  Presentation/Middleware/TenantContextMiddleware.cs
  Application/Auth/ICurrentUserService.cs
  Application/Auth/CurrentUserService.cs
```

## ADR Seeds Specific To This Profile

In addition to the shared ADR seeds in AUTHENTICATION/ADR-SEEDS.md, resolve these for fullstack-angular-dotnet:

1. **Unified vs Separate App Registrations**: one registration for both Angular and Flutter, or separate registrations? Unify the backend audience regardless.
2. **Cross-Client Logout Synchronization**: same consideration as fullstack-stack. Angular logout does not automatically invalidate Flutter session.
3. **Tenant Context Consistency**: define business rule for cross-client tenant context differences.
4. **App Roles vs Scopes**: align the authorization model between the .NET backend attributes and the IDENTITY-ACCESS domain — avoid duplicating permission logic in Entra ID App Roles.
5. **Backend Running Behind API Gateway**: if a gateway (APIM or similar) sits in front of .NET, does the gateway forward the original bearer token or issue its own?
6. **Configuration Management**: Entra ID client IDs and tenant IDs must be in Key Vault for production. Define environment variable naming conventions.

## Integration With IDENTITY-ACCESS Domain

Angular and Flutter both produce the same bearer token format accepted by the .NET backend:

- `TokenClaims.subject` → `User.id` (extracted via `ICurrentUserService`)
- Tenant context resolved by `TenantContextMiddleware` using IDENTITY-ACCESS domain
- `TenantMembership.status === Active` enforced before any tenanted operation
- `Permission` evaluation performed in the Application layer, not in the controller
