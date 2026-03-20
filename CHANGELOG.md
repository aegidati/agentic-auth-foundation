# Changelog

All notable changes to AGENTIC-AUTH-FOUNDATION should be documented in this file.

## 0.1.0 - 2026-03-20

Initial release of AGENTIC-AUTH-FOUNDATION as a documentation-first, architecture-agnostic, profile-driven authentication foundation starter for the Agentic ecosystem.

### Added

- root repository positioning and publish-readiness guidance in README.md
- reusable Authentication domain template covering AuthProvider, IdentityToken, AuthSession, TokenClaims, and AuthEvent
- reusable feature catalog for authentication capability planning
- ADR seed set for unresolved authentication design decisions
- domain event sequences for the authentication lifecycle
- profile-specific architecture recipes for all seven official project profiles: web-stack, api-stack, mobile-stack, fullstack-stack, web-stack-angular, api-stack-dotnet, fullstack-angular-dotnet
- starter scope, installation strategy, and consumption guidance for downstream projects
- audit placeholder for pre-publish review
- repository guardrails for preserving architecture agnosticism and terminology consistency

### Publication Posture

- published as a manual-adoption foundation starter dependent on agentic-iam
- does not claim automated installation semantics
- does not ship runtime backend, frontend, or infrastructure code
- intended to be copied or vendored into downstream projects after agentic-iam is adopted

### Notes For Consumers

- adopt agentic-iam before adopting this starter
- confirm project.profile before selecting a profile recipe
- promote ADR seeds into project ADRs before any implementation work begins
