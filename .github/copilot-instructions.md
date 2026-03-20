# Copilot Instructions For AGENTIC-AUTH-FOUNDATION

## Repository Intent

Treat this repository as a reusable starter/foundation package for Authentication within the Agentic ecosystem. It depends on AGENTIC-IAM and provides authentication architecture patterns, profile-specific recipes, and ADR seeds without prescribing a runtime stack or identity provider.

## Rules

- Preserve architecture agnosticism at the domain layer.
- Do not add provider-specific runtime code unless explicitly requested.
- Keep all documentation and generated content in English.
- Prefer minimal, deterministic, starter-compatible changes.
- Maintain consistency between the domain template, profile recipes, and starter metadata.
- Treat the repository as a manual-adoption starter unless explicit platform-supported installation semantics are documented.
- Use the canonical authentication domain terminology: AuthProvider, IdentityToken, AuthSession, TokenClaims, and AuthEvent.
- Do not introduce assumptions about specific identity providers, backend frameworks, frontend frameworks, persistence models, or infrastructure.
- Keep profile recipes descriptive and decision-oriented, not implementation-prescriptive.
- Maintain the dependency contract with agentic-iam: this starter extends the IDENTITY-ACCESS domain, it does not replace it.
- When proposing enhancements, favor documentation, governance, and starter-consumption clarity over implementation detail.
