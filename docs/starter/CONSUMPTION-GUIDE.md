# Consumption Guide

## Purpose

This guide explains how downstream projects should adopt AGENTIC-AUTH-FOUNDATION as a reusable Authentication foundation.

This guide assumes the authoritative supported consumption model is manual copy or subtree-style vendoring.

## Prerequisites

Before adopting this starter, confirm:

1. AGENTIC-IAM is already adopted in the target repository.
2. `project.profile` is explicitly set in PROJECT-BOOTSTRAP.yaml.

## Step-By-Step Adoption

1. Review [docs/starter/STARTER-SCOPE.md](STARTER-SCOPE.md) to confirm that a documentation-first authentication foundation is what the project needs.
2. Copy the Authentication documentation set into the target repository using a copy-based or subtree approach.
3. Keep the core terms AuthProvider, IdentityToken, AuthSession, TokenClaims, and AuthEvent stable unless a project decision documents intentional divergence.
4. Read [docs/domain-templates/AUTHENTICATION/DOMAIN-MODEL.md](../domain-templates/AUTHENTICATION/DOMAIN-MODEL.md) and align the project's authentication language with it.
5. Open the profile recipe matching the project's `project.profile` from [docs/profiles/](../profiles/).
6. Convert [docs/domain-templates/AUTHENTICATION/FEATURES-CATALOG.md](../domain-templates/AUTHENTICATION/FEATURES-CATALOG.md) into project-specific feature work (backlog items, feature lifecycle documents).
7. Promote the seeds in [docs/domain-templates/AUTHENTICATION/ADR-SEEDS.md](../domain-templates/AUTHENTICATION/ADR-SEEDS.md) plus the profile-specific ADR seeds from the recipe into project ADRs.
8. Use the scaffolding hints in the profile recipe to create implementation backlog tasks.
9. Derive runtime implementation work only after the business model, profile recipe, and key ADRs are explicit.

## How To Map Feature Seeds Into Project Work

Each entry in FEATURES-CATALOG.md should become a tracked work item in the project:

- AUTH-001 Authentication Entry Point → feature or task in the authentication epic
- AUTH-002 Token Validation Middleware → backend implementation task
- AUTH-003 Session Management → client-side implementation task (profile-specific)
- AUTH-004 Token Refresh Flow → client-side + backend endpoint task (where applicable)
- AUTH-005 Logout And Session Termination → cross-cutting task (client + backend)
- AUTH-006 Provider-Specific Integration Wiring → ADR-gated task (resolve ADR first)
- AUTH-007 Authentication Audit Trail → logging and observability task

## How To Resolve ADR Seeds

For each ADR seed:

1. Read the decision question.
2. Evaluate the options in the context of the project's profile recipe.
3. Create a project ADR (e.g. `docs/adr/ADR-002-AUTHENTICATION-STRATEGY.md`).
4. Document the chosen option, rationale, and constraints.
5. Reference the ADR from the implementation backlog tasks that depend on it.

## How To Keep The Domain Template Architecture-Agnostic

- Avoid replacing business terms with framework-specific labels in shared domain documents.
- Avoid embedding provider-specific configuration in domain-level files.
- Document runtime choices (Entra ID client IDs, scopes, redirect URIs) in project ADRs and environment variables, not in shared documentation baselines.
- Preserve the separation between domain guidance and implementation details.
