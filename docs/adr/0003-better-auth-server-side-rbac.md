# ADR-0003: Better Auth with server-side RBAC

- **Status:** Accepted (pilot; security review before release)
- **Date:** 2026-12-05
- **Supersedes:** Auth.js v5 in `AGENTS.md` v0.1 and `SYSTEM_ARCHITECTURE.md` v0.3

## Context

Authentication was previously assigned to Auth.js v5 with database sessions and Argon2id hashing. The product owner chose Better Auth. The deployment is split (ADR-0001), so session cookies cross an origin boundary, and roles (passenger, operator, admin, inspector) must be enforced by the API on every protected request.

`AGENTS.md` SEC-03 requires Argon2id "or equivalent memory-hard" hashing. Better Auth defaults to scrypt, so the hashing choice must be explicit rather than assumed.

## Decision

1. **Better Auth lives in `apps/api` only.** The client never verifies sessions or roles itself.
2. Use email + password in the MVP. No email/OTP/NID verification gate (`AGENTS.md` DR-12).
3. **Password hashing:** configure a memory-hard KDF explicitly.
   - Preferred: Argon2id, if the chosen runtime and Better Auth configuration support it.
   - Otherwise: scrypt with parameters documented in the API README and reviewed to be at least equivalent to the project's Argon2id baseline. Parameters are stored in configuration, not hardcoded per call.
   - At no point is the default, undocumented scrypt configuration accepted silently.
4. **Sessions:** database-backed sessions in MongoDB. Session cookie is `Secure`, `HttpOnly`, `SameSite=Lax` (or `None` only if a cross-site deployment is forced, which requires its own review). Rotate the session on login and on privilege change.
5. **RBAC:** roles are stored server-side and re-read for protected operations. A role change (for example demoting an operator) takes effect within the session's authorization check, not only at next login. The API exposes a single `requireRole(...)` guard used by every protected route.
6. The client may cache the current user for rendering, but **never** sends a role claim that the API trusts. Every mutation and protected read re-checks the session and role in the API.
7. Audit privileged actions (`AGENTS.md` SEC-11) from the API, including role changes and inspector lookups.

## Consequences

### Positive

- One auth implementation, owned by the API, consistent with the split deployment.
- RBAC is centralized in one guard rather than duplicated across pages.
- Sessions can be revoked server-side.

### Negative / costs

- Cross-origin cookies are the main failure mode. If the client and API are on different `*.vercel.app` origins, cookies are blocked. Custom domains on one registrable domain are required (ADR-0001).
- Better Auth is younger than Auth.js; APIs may change. Pin the version and review upgrades.
- Better Auth ships features the MVP does not need; disable them explicitly.
- CSRF protection must be configured for cookie-based requests from the client origin.

### Mitigations

- Auth integration test: login on the client origin, call a protected API route, assert the session is accepted; then revoke and assert rejection.
- Test that a role change is enforced without requiring re-login.
- Threat model covering token theft, CSRF, session fixation, and enumeration before release.

## Alternatives considered

| Alternative | Why not chosen |
|---|---|
| Auth.js v5 | Previous decision; replaced by product-owner direction. Still a viable fallback if the Better Auth pilot fails. |
| Hand-rolled sessions | More control, more security surface, and no reason to build it. |
| JWT-only stateless auth | Harder to revoke; role changes would not take effect promptly. |

## Follow-ups

- Run the pilot against SEC-03 and SEC-04 and record the result here.
- Document the exact hashing parameters and the review date.
- Confirm the production domain plan before auth integration tests are written.
