# ADR-0001: Split client and server deployments

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** the single-deployable modular-monolith decision in `AGENTS.md` v0.1 and `SYSTEM_ARCHITECTURE.md` v0.3
- **Hosting:** both apps on Vercel as two separate projects (ADR-0007)
- **Domain plan:** custom subdomains are mandatory for cookie auth; `*.vercel.app` origins are documented as unsupported

## Context

The product owner directed that the client be a Next.js (React) application with shadcn/ui on Vercel, and the server be a TypeScript API deployed separately from the client. The earlier architecture used one Next.js deployment with Server Actions.

The booking domain is small (fixed 100 seats per train) but money-bearing. Splitting the deployment adds a network boundary between the UI and the domain, so session handling, contract versioning, and CORS become first-class concerns rather than incidental configuration.

## Decision

1. Use a **pnpm workspace monorepo** with two deployables:
   - `apps/web` — Next.js App Router client, deployed on Vercel.
   - `apps/api` — TypeScript HTTP API, deployed independently of the client as a second Vercel project (ADR-0007).
2. Both projects are built from this repository but have separate roots, environment variables, and deployments.
3. Add `packages/contracts` for shared Zod request/response schemas and inferred types. Both apps depend on it; neither imports the other's internals.
3. The **API is the only writer** to MongoDB. The client never receives database credentials or connects to the database.
4. Browser mutations go **client → API**, not through Server Actions. Server Components may fetch read-only data from the API on the server.
5. Serve the client and API from **custom subdomains of one registrable domain** (for example `app.example.com` and `api.example.com`) so Better Auth session cookies are first-party.
6. If custom domains are not available, browser cookie auth is **not** supported across `*.vercel.app` origins, because `vercel.app` is on the Public Suffix List. In that case the only supported fallback is short-lived bearer tokens for non-browser clients; it must be recorded in a new ADR before use.

### Planned repository shape

```text
apps/
  web/            Next.js client (shadcn/ui, Tailwind)
  api/            TypeScript HTTP API, RBAC, domain services
packages/
  contracts/      Zod schemas + inferred DTOs shared by web and api
  config/         Shared tsconfig, lint, and test presets (optional)
```

### Dependency direction

```text
apps/web  →  packages/contracts
apps/api  →  packages/contracts
apps/api  →  MongoDB
```

`apps/web` must not import from `apps/api`. Cross-boundary types come from `packages/contracts`.

## Consequences

### Positive

- Client and API can be released independently.
- The API boundary makes server-side RBAC and payment verification explicit and testable.
- The client cannot accidentally bypass authorization by calling the database directly.
- A future mobile or partner client can reuse the same API.

### Negative / costs

- No Server Actions for domain mutations; forms need explicit fetch calls, error mapping, and loading states.
- Two CI pipelines, two environment sets, two observability configurations, and two rollback paths.
- Contract drift is possible; mitigated by `packages/contracts`, API versioning, and contract tests.
- CORS and CSRF must be configured deliberately.
- Server-rendered pages that need private data must call the API server-side and forward the session safely.
- Cross-site cookie bugs are the most likely auth failure; see ADR-0003.

### Mitigations

- Single source of truth for request/response shapes in `packages/contracts`.
- Contract tests run in CI against the API.
- Explicit CORS allowlist; no wildcard with credentials.
- Health endpoint and a shared `AppError` envelope across the API.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| One Next.js modular monolith | Rejected by product owner; would avoid CORS/contract costs but does not meet the split-deployment requirement. |
| Two public `*.vercel.app` origins | Cookies are cross-site and blocked; auth would rely on tokens or a proxy. Unacceptable as an unplanned default. |
| Separate API behind a reverse proxy on the client domain | Keeps cookies first-party, but adds proxy infrastructure and hides the split. Revisit only if custom domains are impossible. |

## Follow-ups

- Configure the two Vercel projects and custom subdomains before auth work starts.
- Add contract tests and an API version prefix (for example `/v1`) before the first client release.
- Document the preview-database isolation rule in the runbook.
