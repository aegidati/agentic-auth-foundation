# Starter Scope

## What This Starter Provides

AGENTIC-AUTH-FOUNDATION provides a reusable Authentication foundation for the Agentic ecosystem.

It includes:

- standardized authentication domain terminology
- a baseline authentication domain model (AuthProvider, IdentityToken, AuthSession, TokenClaims, AuthEvent)
- profile-specific authentication architecture recipes for all seven official project profiles
- feature catalog seeds for common authentication capabilities
- ADR seeds for unresolved authentication design decisions
- domain event sequences for the authentication lifecycle
- starter-consumption and installation guidance

## What This Starter Intentionally Does Not Provide

This starter does not provide:

- runtime backend authentication middleware or services
- frontend authentication library code
- provider-specific configuration code (Entra ID app registrations, client IDs, secrets)
- persistence schemas for token storage or audit logs
- infrastructure templates
- API contracts

## Dependency On AGENTIC-IAM

This starter depends on AGENTIC-IAM being adopted first. AGENTIC-IAM defines the User, Tenant, TenantMembership, TenantRole, Permission, and AuditEvent model. AGENTIC-AUTH-FOUNDATION builds on top of that foundation by defining how identity is established before the authorization model is applied.

Do not adopt AGENTIC-AUTH-FOUNDATION without AGENTIC-IAM in place.

## How Downstream Projects Should Use It

Downstream projects should treat this repository as a domain/foundation starter:

1. Confirm AGENTIC-IAM is already adopted.
2. Copy or vendor the documentation set.
3. Read the matching profile recipe for the project's declared `project.profile`.
4. Convert feature seeds into backlog items.
5. Convert ADR seeds into project decisions.
6. Derive runtime implementation from the chosen profile recipe.

## Scope Statement

AGENTIC-AUTH-FOUNDATION is a domain/foundation starter, not a runtime stack starter. Its purpose is to standardize Authentication architecture patterns and surface design decisions before implementation choices are made, in a way that is consistent and portable across all supported project profiles.
