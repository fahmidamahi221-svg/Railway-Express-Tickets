# Railway Express Tickets

A production-minded, Bangladesh-inspired railway ticket booking system. Public train search, authenticated booking, SSLCommerz payment, booking history, and operator/admin/inspector tools — built as a **demo/reference implementation**.

> **Positioning.** This project is not affiliated with Bangladesh Railway. It does not resell tickets, scrape official systems, or present synthetic schedules and fares as real operational data. Real use requires a written operator partnership or lawful inventory agreement.

## Status

**Documentation phase.** The repository currently contains planning, requirements, architecture, and decision records only. There is **no application code, no `package.json`, and no installed dependencies yet.** Scaffolding `apps/web` and `apps/api` requires explicit approval (see `AGENTS.md` §12).

## Stack

| Area | Choice |
|---|---|
| Client | Next.js (App Router), React, TypeScript, shadcn/ui, Tailwind CSS — Vercel project 1 |
| API | TypeScript HTTP API — Vercel project 2; the only database writer |
| Auth | Better Auth with server-side RBAC |
| Database | MongoDB Atlas (replica set) via the official `mongodb` driver |
| Validation | Zod contracts shared through `packages/contracts` |
| Money | Integer poisha (BDT); no floating point |
| Time | UTC storage; Asia/Dhaka (UTC+06:00) display |
| Payments | SSLCommerz hosted checkout behind a `PaymentProvider` interface |
| Email | Resend behind an `EmailProvider` adapter |
| Tests | Vitest (unit/integration), Playwright (E2E) |
| Tooling | pnpm workspace monorepo |

Decisions are recorded in [`docs/adr/`](docs/adr/README.md).

## Key product rules

- Fixed capacity of **100 seats per train run**; no classes, seat maps, or seat numbers.
- **Pay before confirm:** checkout creates an internal reservation; the booking is confirmed only after a verified server-side payment result.
- **No user-facing 10-minute hold** in this iteration; it is formally deferred (FS-01).
- **No automatic refunds.** A paid-but-unfulfilled booking becomes a manual case and the passenger is told the payment will be refunded within 48 hours.
- One passenger name per ticket; an account holder may book for others.
- Booking history is the authoritative ticket record; email is a courtesy copy.

## Planned repository layout

```text
Railway-Express-Tickets/
├── apps/
│   ├── web/            # Next.js client: routing, shadcn UI, API calls
│   └── api/            # TypeScript API: routes, features, server, db
├── packages/
│   ├── contracts/      # shared Zod schemas + inferred DTOs
│   └── config/         # shared tsconfig / lint / test presets
├── docs/               # ADRs, requirements, architecture, runbook
├── e2e/                # Playwright journeys and fixtures
├── scripts/            # guarded operational scripts
├── .env.example
├── AGENTS.md
└── README.md
```

Dependency direction: `apps/web → packages/contracts`, `apps/api → packages/contracts`, `apps/api → MongoDB`. The client never imports API internals and never holds database credentials.

## Environment variables

Copy `.env.example` to the appropriate local file and fill in real values. Never commit real secrets.

| Variable | Used by | Purpose |
|---|---|---|
| `MONGODB_URI` | API | Atlas or local MongoDB connection string |
| `MONGODB_DB_NAME` | API | Database name |
| `BETTER_AUTH_SECRET` | API | Session signing secret |
| `BETTER_AUTH_URL` | API | Public API origin for auth |
| `WEB_ORIGIN` | API | Allowed client origin for CORS/CSRF |
| `NEXT_PUBLIC_API_ORIGIN` | Client | API base URL |
| `CHECKOUT_RESERVATION_TTL_MINUTES` | API | Internal reservation lifetime (default 15) |
| `SSLCOMMERZ_STORE_ID` | API | Gateway store id |
| `SSLCOMMERZ_STORE_PASSWORD` | API | Gateway store password |
| `SSLCOMMERZ_SANDBOX` | API | `true` for sandbox |
| `RESEND_API_KEY` | API | Email provider key |
| `EMAIL_FROM` | API | Verified sender address |

The authoritative list and validation live in the API's `src/lib/env.ts` once scaffolded.

## Commands (after scaffold)

These commands are planned, not available yet:

| Command | Purpose |
|---|---|
| `pnpm dev:web` | Run the Next.js client |
| `pnpm dev:api` | Run the TypeScript API |
| `pnpm build` | Build all workspace packages |
| `pnpm lint` | Lint |
| `pnpm typecheck` | TypeScript check |
| `pnpm test` | Vitest unit/integration |
| `pnpm test:e2e` | Playwright E2E |
| `pnpm db:indexes` | Apply index scripts (approval-gated) |
| `pnpm db:validators` | Apply validator scripts (approval-gated) |

## Documentation

| Document | Purpose |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Binding repository rules, conventions, approval gates |
| [`docs/requirements/PRD.md`](docs/requirements/PRD.md) | Product requirements |
| [`docs/requirements/SRS.md`](docs/requirements/SRS.md) | Functional and non-functional requirements |
| [`docs/requirements/user-flows.md`](docs/requirements/user-flows.md) | Role flows and state diagrams |
| [`docs/requirements/deferred-scope.md`](docs/requirements/deferred-scope.md) | Explicitly deferred scope and MVP guards |
| [`docs/architecture/SYSTEM_ARCHITECTURE.md`](docs/architecture/SYSTEM_ARCHITECTURE.md) | System design and data flow |
| [`docs/domain-glossary.md`](docs/domain-glossary.md) | Domain vocabulary |
| [`docs/runbook.md`](docs/runbook.md) | Deploy, rollback, incident response |
| [`docs/adr/`](docs/adr/README.md) | Architecture Decision Records |
| [`docs/product-discovery/`](docs/product-discovery/discovery-report.md) | Discovery, personas, competitors, validation |
| [`CHANGELOG.md`](CHANGELOG.md) | User-visible changes |

## Contributing

1. Read `AGENTS.md` before changing anything.
2. Plan before code; state approach, risks, and affected files.
3. Validate at boundaries, enforce RBAC server-side, and add tests for new behaviour.
4. Ask before installing dependencies, applying schema/index changes, running destructive commands, or making major architectural changes.
5. Update docs and the changelog in the same change.
