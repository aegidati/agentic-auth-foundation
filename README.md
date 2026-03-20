# AGENTIC-AUTH-FOUNDATION

AGENTIC-AUTH-FOUNDATION is an optional authentication foundation starter for the Agentic ecosystem. It standardizes authentication domain language, architecture patterns, profile-specific recipes, and ADR seeds so downstream projects can establish a consistent authentication foundation without inheriting a fixed runtime stack or provider.

This repository is intentionally architecture-agnostic. It does not ship backend services, frontend applications, API handlers, persistence models, or provider-specific integration code. Its purpose is to provide a reusable, documentation-first, profile-driven foundation that derived projects can adopt and then implement according to their own architecture, profile, and delivery constraints.

## Relationship To AGENTIC-IAM

AGENTIC-AUTH-FOUNDATION depends on AGENTIC-IAM being adopted first.

AGENTIC-IAM answers: who is the user, what tenant do they belong to, what role do they hold.
AGENTIC-AUTH-FOUNDATION answers: how does the user prove their identity, what token strategy applies, how does the backend validate that proof.

The two starters are complementary. Together they cover the full identity and access establishment flow from authentication through authorization.

## Why This Starter Exists

Authentication concerns drift significantly across projects, especially when multiple frontend stacks and backend technologies are in use. AGENTIC-AUTH-FOUNDATION provides:

- a common authentication domain baseline independent of provider or stack
- profile-specific architecture recipes aligned to the official project profile list
- ADR seeds that surface decisions before implementation starts
- integration guidance between the authentication layer and the IDENTITY-ACCESS domain

## What Is Included

- a reusable Authentication domain template centered on AuthProvider, IdentityToken, AuthSession, TokenClaims, and AuthEvent
- feature catalog seeds for common authentication capabilities
- ADR seeds for unresolved authentication design decisions
- profile-specific architecture recipes for all seven supported project profiles
- starter-consumption and installation guidance
- descriptive starter metadata for review and publication alignment

## What Is Intentionally Excluded

- runtime backend authentication middleware
- frontend authentication libraries or SDK configuration code
- provider-specific integration code (Entra ID, Auth0, LDAP, etc.)
- persistence schemas for token storage or audit logs
- infrastructure templates
- enforcement code of any kind

## Supported Project Profiles

| Profile | Recommended Provider | Token Model |
|---|---|---|
| web-stack | Entra ID / MSAL React | JWT + Refresh Token |
| api-stack | Entra ID Service Principal | JWT (stateless) |
| mobile-stack | MSAL Mobile SDK | JWT + Secure Storage |
| fullstack-stack | Unified Entra ID | JWT (web + mobile) |
| web-stack-angular | Entra ID / MSAL Angular | JWT + HTTP Interceptor |
| api-stack-dotnet | Microsoft.Identity.Web | JWT (stateless) |
| fullstack-angular-dotnet | Unified Entra ID | JWT (.NET + Angular) |

See [docs/profiles/](docs/profiles/) for detailed recipes per profile.

## How To Use This Starter

1. Confirm AGENTIC-IAM is already adopted and `project.profile` is set in PROJECT-BOOTSTRAP.yaml.
2. Copy or vendor this starter documentation into the target repository.
3. Read [docs/domain-templates/AUTHENTICATION/DOMAIN-MODEL.md](docs/domain-templates/AUTHENTICATION/DOMAIN-MODEL.md).
4. Open the matching profile recipe in [docs/profiles/](docs/profiles/).
5. Promote [docs/domain-templates/AUTHENTICATION/ADR-SEEDS.md](docs/domain-templates/AUTHENTICATION/ADR-SEEDS.md) into project ADRs.
6. Convert [docs/domain-templates/AUTHENTICATION/FEATURES-CATALOG.md](docs/domain-templates/AUTHENTICATION/FEATURES-CATALOG.md) into backlog items.
7. Implement the chosen provider integration according to the recipe.

See [docs/starter/CONSUMPTION-GUIDE.md](docs/starter/CONSUMPTION-GUIDE.md) for detailed adoption instructions.
