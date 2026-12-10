# ADR-0007: Both client and API on Vercel

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** the "separate API host" proposal in the earlier ADR-0007 draft
- **Related:** ADR-0001 (split deployment), ADR-0002 (MongoDB), ADR-0003 (auth)

## Context

The product owner confirmed:

- the client is a Next.js application deployed on Vercel;
- the API is deployed separately, also on Vercel;
- MongoDB is hosted on MongoDB Atlas.

"Separate" therefore means **two Vercel projects** built from one repository, not two hosting vendors. This keeps one vendor and one billing relationship while preserving the client/server boundary.

## Decision

1. **Client:** Vercel project for `apps/web`, built from the repository root with `apps/web` as the project root.
2. **API:** a second Vercel project for `apps/api`, same repository, separate root and environment variables.
3. **Domains:** both projects use custom subdomains of one registrable domain (`app.example.com`, `api.example.com`). Two `*.vercel.app` projects are cross-site and cannot share first-party cookies, so they are not supported for browser session auth (ADR-0001, ADR-0003).
4. **Region:** run the API functions in the region closest to the MongoDB Atlas cluster. The client may use Vercel's edge/CDN, but domain writes must not cross regions twice.
5. **Runtime:** the API runs as Vercel Functions. Keep callback handlers short; move email sending out of the critical path where possible (`waitUntil` or a post-commit enqueue).
6. **Connections:** cache the Mongo client per function instance; never open a connection per request. Size Atlas connection limits for the expected number of concurrent function instances.
7. **Cron:** no cron is required for correctness; reservation expiry is lazy (ADR-0005). If a sweeper is added later, confirm the plan's minimum interval first.
8. **Timeouts:** verify the Vercel plan's function duration against Atlas transaction latency and the IPN handler. If a callback cannot finish safely, return an error and let the gateway retry; never leave a half-applied confirmation.
9. **Deployments:** each project deploys independently. Preview deployments use separate databases and must not touch production.

## Consequences

### Positive

- One hosting vendor, one billing relationship, two isolated deployments.
- Vercel is a strong fit for Next.js and straightforward for TypeScript functions.
- Lazy expiry removes the cron-plan constraint from the critical path.
- Environment variables and secrets remain separate per project.

### Negative / costs

- Serverless cold starts plus Atlas connection setup can add latency to the first request.
- Function duration limits constrain how much work the IPN handler can do.
- Two projects still mean two sets of logs, environment variables, and rollback actions.
- Custom domains and TLS must be configured on both projects.
- If custom domains are not used, cookie-based auth does not work across `*.vercel.app`.

## Alternatives considered

| Alternative | Why not chosen |
|---|---|
| One Vercel project (modular monolith) | Rejected in ADR-0001; does not meet the split-deployment requirement. |
| API on Render/Fly/Railway | Viable, but the product owner chose Vercel for both. |
| Two `*.vercel.app` origins | Cookies are cross-site and blocked; auth would require tokens or a proxy. |

## Follow-ups

- Configure the two Vercel projects and custom domains.
- Measure client -> API -> Atlas latency from a Bangladesh vantage point.
- Confirm the Vercel plan's function timeout and Atlas connection limits.
- Document the preview-database isolation rule in the runbook.
