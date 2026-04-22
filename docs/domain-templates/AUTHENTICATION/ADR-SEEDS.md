# Authentication ADR Seeds

These ADR seeds are intended to be promoted into project ADRs by downstream teams. They identify decisions that materially affect authentication behavior but are intentionally left unresolved in this starter. Each seed should be resolved before implementation work begins.

## Identity Provider Selection

Question: Which AuthProvider will the project use to issue and vouch for IdentityTokens?

Options to consider:

- **Auth0** (recommended default for non-Microsoft stacks — OIDC/OAuth 2.0, free tier up to 7.500 MAU, official SDKs for React, React Native, Flutter, Angular, Node, .NET)
- Azure Entra ID (recommended for Microsoft ecosystem, multi-tenant B2B, .NET stacks)
- Self-hosted OIDC provider (e.g. Keycloak)
- LDAP or Active Directory (enterprise federation)
- Internal platform-managed identity store

Decision point: Document the chosen AuthProvider, the protocol used, and the rationale. Record whether provider portability is a concern.

Profile guidance: See the matching profile recipe in docs/profiles/ for the recommended default provider per stack. Auth0 is the default for Node/TypeScript and React/React Native stacks. Microsoft.Identity.Web / Entra ID remains recommended for .NET stacks.

## Token Storage Strategy

Question: Where should the IdentityToken and RefreshCredential be stored on the client?

Options to consider:

- In-memory only (most secure, lost on page refresh)
- Browser sessionStorage (tab-scoped, lost on close)
- Browser localStorage (persistent, accessible to JS)
- HttpOnly cookie managed by a backend session endpoint
- Platform-specific secure storage (iOS Keychain, Android Keystore for mobile)

Decision point: Choose the storage strategy consistent with the client type and threat model. Document the accepted risks. Browser-based apps should avoid storing tokens in localStorage where XSS is a realistic threat.

## Token Refresh Strategy

Question: Should the project implement silent token refresh, and if so, how?

Options to consider:

- Automatic background refresh triggered by the client SDK before expiry
- Explicit refresh endpoint on the backend exchanging RefreshCredential for a new IdentityToken
- No refresh (short-lived tokens, re-authentication on expiry)
- Server-side session model with token managed outside the client

Decision point: Choose the refresh strategy based on security requirements and user experience goals. Document the RefreshCredential rotation policy.

## RefreshCredential Rotation Policy

Question: Should RefreshCredentials rotate on each use?

Options to consider:

- Rotate on every use (more secure, requires client to handle new credential on each refresh)
- Fixed credential until expiry or revocation (simpler, higher risk if credential is leaked)
- Rotation with a short grace period for in-flight requests

Decision point: Choose based on security posture and provider capabilities. Auth0 and Entra ID both support rotation.

## Logout And Token Revocation

Question: When a User logs out, should the project revoke the token at the AuthProvider?

Options to consider:

- Client-only logout: clear local storage and AuthSession, no server call
- Provider-side logout: redirect to AuthProvider termination endpoint, clearing provider session
- Backend revocation: backend marks IdentityToken as revoked in a denylist until expiry
- Combination: client clear + provider logout endpoint

Decision point: Choose based on security requirements. Single-page apps often use client-only logout. Shared devices or high-sensitivity scenarios may require provider-side revocation.

## Token Audience And Scope Configuration

Question: What audience and scopes will the IdentityToken carry for the backend API?

Options to consider:

- Single audience: one backend API per application
- Multi-audience: shared token across multiple backend services
- Scope-based: fine-grained OAuth scopes per endpoint category
- App role-based: Entra ID app roles embedded in token claims

Decision point: Document the audience URI and scope list. Ensure the backend validates audience on every request.

## Authentication Event Persistence

Question: Where and how are authentication events (AuthenticationSucceeded, TokenValidationFailed, SessionTerminated) stored?

Options to consider:

- Application-level structured logs (stdout / log aggregator)
- Dedicated security audit store (append-only)
- Provider-side audit logs only (e.g. Entra ID sign-in logs)
- Combination of application logs and provider audit

Decision point: Ensure at minimum that authentication failures, token validation failures, and privileged role resolution attempts are captured and retainable for security incident analysis. Raw tokens and full unfiltered claim payloads should not be logged.

## Platform Superadmin Resolution From Verified Signals

Question: How should verified claims or groups contribute to resolving platform-level Superadmin privileges?

Options to consider:

- claim-based mapping from one or more verified token claims
- group-based mapping from one or more verified external groups
- hybrid mapping using both claims and groups
- no external privileged mapping; Superadmin resolved only from internal IAM state

Decision point: Define whether external signals are used, how they are normalized into a provider-agnostic form, and how the final Superadmin decision remains owned by the IDENTITY-ACCESS domain rather than by the Authentication domain.

## Missing Or Incomplete Privileged Signals

Question: What happens when the expected verified claim or group needed for privileged platform access is missing, ambiguous, or malformed?

Options to consider:

- fail-closed for privileged access while allowing ordinary authenticated identity resolution to continue
- deny the entire request when privileged access was explicitly required
- ignore external privileged signals entirely and rely only on internal IAM state

Decision point: Select the fallback behavior for missing or incomplete privileged signals. The recommended baseline for Superadmin-sensitive actions is fail-closed.

## Security Logging For Privileged Resolution

Question: What minimum security logging is required when resolving privileged platform access from verified signals?

Options to consider:

- log normalized subject, issuer, signal type, resolution outcome, and correlation id
- log only failures for privileged resolution attempts
- require both application-side and provider-side audit correlation

Decision point: Define the minimum structured logging payload for privileged resolution while avoiding raw token persistence and unnecessary claim disclosure.

## Tenant Context From Token Claims

Question: Should the IdentityToken carry a tenant hint, and if so, how is it used?

Options to consider:

- Token carries a tenantHint claim used as default tenant context for the request
- Tenant context always resolved explicitly from the IDENTITY-ACCESS domain (TenantMembership lookup)
- Hybrid: tenantHint used only when the User belongs to a single tenant, explicit selection otherwise

Decision point: Align with the Tenant Context Resolution Strategy ADR from the IDENTITY-ACCESS domain (AGENTIC-IAM). Do not duplicate the authorization model inside token claims.
