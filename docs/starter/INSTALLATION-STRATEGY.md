# Installation Strategy

## Purpose

This document describes realistic ways to consume AGENTIC-AUTH-FOUNDATION in downstream repositories.

Authoritative supported consumption model: manual copy or subtree-style vendoring.

## Prerequisite

AGENTIC-IAM must already be adopted in the target repository before adopting AGENTIC-AUTH-FOUNDATION. This starter extends the IDENTITY-ACCESS domain; it does not replace it.

## Recommended Consumption Patterns

- Copy-based adoption for selected files or folders.
- Subtree-style adoption when teams want to retain a visible upstream relationship.
- Manual promotion of starter content into project-owned documentation and backlog artifacts.

## Practical Adoption Guidance

Because AGENTIC-AUTH-FOUNDATION is documentation-first and architecture-agnostic, adoption is a documentation and governance exercise before becoming a runtime implementation concern.

Teams should:

1. Confirm `project.profile` is set in PROJECT-BOOTSTRAP.yaml.
2. Copy the relevant domain template, profile recipe, and starter guidance files into the target repository.
3. Read the matching profile recipe under docs/profiles/.
4. Preserve terminology consistency (AuthProvider, IdentityToken, AuthSession, TokenClaims, AuthEvent) unless an explicit project decision documents a change.
5. Adapt the feature catalog into project planning artifacts.
6. Promote ADR seeds into approved project ADRs before any implementation work begins.
7. Use the profile recipe's scaffolding hints to create implementation backlog tasks.

## Integration With Bootstrap Runbook

AGENTIC-AUTH-FOUNDATION adoption fits naturally after step 02b of the BOOTSTRAP-RUNBOOK.md:

- Step 02b: Adopt AGENTIC-IAM.
- Step 02c (to add if using this starter): Adopt AGENTIC-AUTH-FOUNDATION.
  - Read profile recipe.
  - Promote ADR seeds.
  - Create feature backlog from FEATURES-CATALOG.md.

## Current Platform Limitation

There is no automated installation tooling for this starter. All adoption steps are manual. This is consistent with the manual-adoption posture declared in the starter manifest.
