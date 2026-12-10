# AGENTS.md — Railway Express Tickets

> Project-level instructions for humans and AI agents working in this repository.  
> Read this file before planning, coding, reviewing, or running commands.

## 1. Purpose and precedence

| Rule | Instruction |
|---|---|
| AG-01 | This file defines how work is done in this repository. |
| AG-02 | **Plan before code.** For any non-trivial change, state the approach, risks, and affected files before editing. |
| AG-03 | If a request conflicts with this file, follow this file and raise the conflict. |
| AG-04 | When adding a subsystem, also add local instructions close to that code if needed; local instructions must not weaken security, testing, or approval rules here. |
| AG-05 | Do not invent requirements, schedules, fares, payment confirmations, or operational data. |

## 2. Project overview

| Field | Value |
|---|---|
| Product | Railway Express Tickets — a production-minded, Bangladesh-inspired railway ticket booking system. |
| Positioning (MVP) | Demo/reference implementation unless a written operator partnership or lawful inventory agreement exists. Use neutral branding. Do not imply affiliation with Bangladesh Railway. Do not present synthetic schedules or fares as real operational data. |

### 2.1 Personas

| Persona | Description |
|---|---|
| Passenger | Searches trains, books tickets, pays, views own booking history. |
| Operator | Manages routes/trains/schedules/fares and views bookings (read-only). |
| Admin | Full access, manages users and roles, reviews audit log and manual payment cases. |
| Ticket inspector | Looks up and verifies a booking by reference (read-only). |

### 2.2 MVP scope (in)

| ID | In-scope item |
|---|---|
| MVP-01 | Public train search (no login). |
| MVP-02 | Account registration and login (no email/OTP/NID verification gate in MVP). |
| MVP-03 | Booking for self or others; **one passenger name per ticket**. |
| MVP-04 | Capacity-based booking, **fixed 100 seats per train**, not editable; no seat classes, no seat numbers. |
| MVP-05 | **Internal checkout reservation** during payment; no user-facing timed hold. The 10-minute hold is formally deferred to a later iteration (ADR-0005, `docs/requirements/deferred-scope.md` FS-01). |
| MVP-06 | Payment via **SSLCommerz hosted checkout**, BDT (integer poisha), standard methods enabled on the merchant account. |
| MVP-07 | Booking confirmation only after verified SSLCommerz success. |
| MVP-08 | One confirmation email per booking with reference, train details, passenger names, and total paid. |
| MVP-09 | Booking history: reference, train details, passengers, total paid, confirmation status. |
| MVP-10 | Operator train/fare management and read-only booking view. |
| MVP-11 | Admin user/role management, audit log, and manual payment case oversight. |
| MVP-12 | Inspector read-only booking lookup. |

### 2.3 Out of scope (MVP)

| ID | Out-of-scope item |
|---|---|
| OOS-01 | Cancellation, refunds, automatic reversals, waitlists, seat classes, seat maps, seat selection. Refunds are manual and deferred to a future iteration (ADR-0006). |
| OOS-02 | Per-person ticket limits. |
| OOS-03 | Manual booking creation. |
| OOS-04 | Real Bangladesh Railway integration, scraping, or unofficial resale. |
| OOS-05 | Native mobile apps, loyalty, dynamic pricing, check-in/boarding status. |
| OOS-06 | Password reset (deferred because no ownership verification exists in MVP). |
| OOS-07 | NID verification. |
| OOS-08 | Automated refund/reversal execution; only manual resolution records exist. |
| OOS-09 | User-facing 10-minute hold with countdown and sweep (future scope, FS-01). The internal checkout reservation remains in scope. |

## 3. Stack and toolchain

| Area | Choice |
|---|---|
| Client | Next.js (App Router), React, TypeScript, shadcn/ui, Tailwind CSS — deployed on Vercel |
| Server | TypeScript HTTP API, deployed separately from the client; the only writer to the database |
| Auth | Better Auth (API-owned sessions) with server-side RBAC |
| Database | MongoDB (Atlas replica set) via the official `mongodb` driver |
| Validation | Zod (shared request/response contracts) |
| Unit/integration tests | Vitest |
| E2E tests | Playwright |
| Package manager | pnpm (workspace monorepo) |
| Source control | Git + GitHub |
| Email | Resend (adapter) + React Email templates |
| Payment | SSLCommerz hosted checkout behind a `PaymentProvider` interface |
| Deployment target | Client and API as two separate Vercel projects (ADR-0007); MongoDB Atlas |

**Commands (once scaffolded):** `pnpm dev:web`, `pnpm dev:api`, `pnpm build`, `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm test:e2e`, `pnpm db:indexes` / `pnpm db:validators` (approval-gated; MongoDB has no Prisma migration history).

Pin dependency versions. Do not install packages without approval (see §12).

## 4. Repository layout and boundaries

```text
Railway-Express-Tickets/
├── .github/                    # workflows, CODEOWNERS, PR template
├── apps/
│   ├── web/                    # Next.js client (shadcn/ui, Tailwind)
│   │   ├── app/                # routing + composition only (thin)
│   │   ├── components/
│   │   │   ├── ui/             # shadcn components, domain-free
│   │   │   └── layout/
│   │   ├── features/           # client-side feature UI and hooks
│   │   └── lib/                # API fetch client, formatting, i18n
│   └── api/                    # TypeScript HTTP API (sole DB writer)
│       ├── routes/             # HTTP endpoints: thin handlers
│       ├── features/           # identity, schedules, booking, payments, notifications, admin
│       ├── server/             # DB client, auth guards, rate limit, logging
│       ├── lib/                # pure utilities (env, money, datetime, errors)
│       ├── db/                 # indexes, validators, schema scripts
│       └── types/
├── packages/
│   ├── contracts/              # shared Zod schemas + inferred DTOs
│   └── config/                 # shared tsconfig / lint / test presets
├── docs/
│   ├── adr/                    # Architecture Decision Records
│   ├── product-discovery/      # discovery report, personas, competitors, validation
│   ├── requirements/           # PRD, SRS, user flows
│   ├── architecture/
│   ├── domain-glossary.md
│   └── runbook.md
├── e2e/                        # Playwright journeys and fixtures
├── scripts/                    # guarded operational scripts
├── .env.example
├── AGENTS.md
└── README.md
```

### 4.1 Dependency direction

```text
apps/web  →  packages/contracts
apps/api  →  packages/contracts
apps/api  →  MongoDB
```

Client code must never import API internals; API code must never import client code. Cross-boundary types come from `packages/contracts`.

| Layer | Rule |
|---|---|
| `apps/web/app/` | Composes pages and calls the API. No business logic, no database access. |
| `apps/web/components/ui/` | shadcn components; zero domain knowledge. |
| `apps/api/features/*` | Own domain logic. A feature may import `lib/` and `server/`, but **not another feature's internals**. Cross-feature use goes through public exports. |
| `apps/api/server/` | Framework wiring (Mongo client, session guards, rate limit, logging). Never imported by client code. |
| `apps/api/lib/` | Pure and framework-free. |
| `packages/contracts/` | Shared Zod schemas and DTO types; no I/O. |
| `apps/api/routes/` | Thin HTTP handlers: parse/validate → authorize → call service → typed response. |

## 5. Architecture rules

| ID | Rule |
|---|---|
| AR-01 | **Server-first client.** Use Server Components by default. Add `"use client"` only for interactivity. |
| AR-02 | **Validate at every boundary** with Zod: API routes, webhooks, env, and forms. |
| AR-03 | **No business logic in components.** Components render; services decide. |
| AR-04 | **API handlers are thin:** parse/validate → authorize → call service → return a typed response. |
| AR-05 | **API routes** are the only HTTP surface; the client calls them through `packages/contracts`. Webhooks and health checks live in the API. |
| AR-06 | **Errors:** use a typed `AppError` taxonomy; never leak stack traces, SQL, Mongo errors, or secrets to clients. Log structured errors server-side. |
| AR-07 | **State machines are explicit.** Booking: `PENDING_PAYMENT → CONFIRMED | FAILED | EXPIRED | PAID_UNFULFILLED`; `PAID_UNFULFILLED → CONFIRMED` only by manual resolution. Payment: `INITIATED → SUCCEEDED | FAILED`. No other transitions (ADR-0005). |
| AR-08 | **Money:** integer poisha (BDT). Never use floating point for money. Format with `Intl.NumberFormat` for `en-BD`/`bn-BD`. |
| AR-09 | **Time:** store UTC in DB. Display and date-filter in **Asia/Dhaka (UTC+06:00)**. No DST assumptions. |
| AR-10 | **IDs:** use non-sequential public booking references (e.g., `RX-` prefix + random/encoded token). Do not expose sequential DB IDs as references. |
| AR-11 | **Idempotency:** payment callbacks, reservation/confirmation moves, and email sends must be idempotent (provider transaction ID / idempotency key). |

## 6. Domain rules

| ID | Rule |
|---|---|
| DR-01 | **Capacity:** per train run, `available = 100 - reserved - confirmed`. Capacity is constant (100) and not editable. |
| DR-02 | **Checkout reservation:** created atomically with the booking. It has an internal TTL (`CHECKOUT_RESERVATION_TTL`, default 15 minutes) and is **not** a user-facing hold. Expired reservations release capacity lazily on read; no cron sweep is required (ADR-0005). |
| DR-03 | **Booking:** requires login. 1–100 tickets per booking, one passenger name per ticket. Account holder may book for others. |
| DR-04 | **Confirmation:** only after verified SSLCommerz success (server-side validation). Browser redirect alone never confirms. |
| DR-05 | **Late payment:** if verified payment arrives after reservation expiry, attempt an atomic re-reserve; on success confirm, otherwise set `PAID_UNFULFILLED`, open a manual resolution case with `refundDueAt = now + 48h`, and show the passenger: "Ticket is not available anymore. Your payment will be refunded within 48 hours." No automatic reversal (ADR-0006). |
| DR-06 | **No cancellation/refund/waitlist** in MVP. **No automatic refunds or reversals.** Paid-unfulfilled bookings promise a manual refund within 48 hours, settled by an admin through the provider dashboard and audited (ADR-0006). |
| DR-07 | **Fares:** fixed per train, operator-entered. Never computed, guessed, or fabricated. |
| DR-08 | **Snapshots:** booking stores train code/name/route/times/fare at confirmation. Later train edits do not rewrite issued tickets. |
| DR-09 | **Train edits:** code, name, origin, destination, departure, arrival, fare editable. Capacity not editable. Soft-deactivate only; never hard delete. Do not move departure into the past. |
| DR-10 | **Booking cutoff:** no new booking after departure. |
| DR-11 | **Manual bookings:** none in MVP. |
| DR-12 | **Verification:** no email/OTP/NID verification gate in MVP. Email must be normalised and unique. Accepted risk; compensating controls required (rate limits, history-as-ticket, checkout email display). |

## 7. Coding standards

| ID | Rule |
|---|---|
| CS-01 | **TypeScript strict mode.** No `any`. Use `unknown` at boundaries and narrow with Zod. |
| CS-02 | **Naming:** files/folders/routes `kebab-case`; route params `[camelCase]`; components `PascalCase.tsx`; hooks `useThing.ts`; functions/variables `camelCase`; constants `UPPER_SNAKE_CASE`; DB collections `snake_case` plural; fields `snake_case`; shared DTO types `PascalCase`; env vars `UPPER_SNAKE_CASE` validated in `src/lib/env.ts`; tests `*.test.ts` / `*.spec.ts`. |
| CS-03 | **Imports:** external → workspace packages (`@/`, `@repo/contracts`) → relative. No circular imports. |
| CS-04 | **Functions:** small, single-purpose. Prefer pure functions in `lib/`. |
| CS-05 | **No dead code, no commented-out blocks, no drive-by refactors.** |
| CS-06 | **Accessibility:** semantic HTML, labels, keyboard support, focus management, visible errors. |
| CS-07 | **UI text:** support Bangla and English; do not hardcode user-facing strings deep in logic. |

## 8. Database and migration rules

| ID | Rule |
|---|---|
| DB-01 | MongoDB validators and versioned index scripts are the schema source of truth. |
| DB-02 | Every index/validator change is a reviewed script committed with the PR. MongoDB has no Prisma migration history. |
| DB-03 | **Schema/index/validator changes require approval before applying** to any shared/staging/production database. |
| DB-04 | No destructive schema change (drop collection/field, data rewrite) without an explicit rollback/backup plan and approval. |
| DB-05 | Use MongoDB sessions/transactions for booking + reservation + payment state changes. |
| DB-06 | Prevent oversell with a single-document **conditional atomic update** (`findOneAndUpdate` guarded by `available >= quantity`) inside the booking transaction. Verify `available + reserved + confirmed = 100`. |
| DB-07 | Index foreign keys and lookup fields: booking reference (unique), user id, train run, payment provider transaction id (unique), reservation expiry, audit actor. |
| DB-08 | Seed data is synthetic, local/dev only, and clearly labelled. Never seed real schedules, fares, or PII. |
| DB-09 | Prefer soft-delete/deactivation for operational records. |

## 9. Security requirements

| ID | Rule |
|---|---|
| SEC-01 | **Never commit secrets.** `.env*` (except `.env.example`) must be gitignored. No credentials in code, logs, tests, or screenshots. |
| SEC-02 | **AuthN/AuthZ:** server-side checks on every mutation and protected read. Never trust client role claims. |
| SEC-03 | **Passwords:** memory-hard KDF with explicit, documented parameters — Argon2id preferred, otherwise tuned scrypt that is at least equivalent. Never store plaintext. Better Auth defaults must not be accepted silently (ADR-0003). |
| SEC-04 | **Sessions:** secure, httpOnly, sameSite cookies; rotate on login and privilege change. Client and API must be on the same registrable domain so cookies stay first-party (ADR-0001). |
| SEC-05 | **Rate limiting:** login, signup, booking creation, payment initiation, resend email. |
| SEC-06 | **Input validation:** Zod at boundaries; parameterised/typed queries only. |
| SEC-07 | **Webhooks:** verify SSLCommerz signatures/validation server-side; reject invalid payloads; idempotent processing. |
| SEC-08 | **PII:** collect minimum (name, email, passenger names). No NID in MVP. Redact PII from logs. |
| SEC-09 | **Headers:** CSP, HSTS, X-Content-Type-Options, frame protection, referrer policy; explicit CORS allowlist with no wildcard credentials. |
| SEC-10 | **Dependencies:** review before install; no abandoned or unlicensed packages; keep lockfile committed. |
| SEC-11 | **Audit:** log role changes, train/fare changes, manual payment cases and refund references, admin actions, inspector lookups. |

## 10. Testing requirements

### 10.1 Required layers

| Layer | Scope |
|---|---|
| Vitest unit tests | Money, datetime, availability, state transitions, schema validation, reference generation. |
| Vitest integration tests | Reservation/confirmation transaction, lazy expiry, payment confirmation, `PAID_UNFULFILLED`, authz, idempotent webhooks (real test MongoDB database). |
| Playwright E2E | Search, register/login, book/pay sandbox, confirmation, history, operator train CRUD, admin role change. |

### 10.2 Mandatory test cases

| ID | Test case |
|---|---|
| TC-01 | No oversell under concurrent reservation attempts (e.g., 200 attempts for 100 seats). |
| TC-02 | Expired reservation releases capacity lazily. |
| TC-03 | Late payment after expiry: confirm if re-reserve succeeds, else `PAID_UNFULFILLED` manual case (no auto refund). |
| TC-04 | Duplicate webhook does not double-confirm or double-send email. |
| TC-05 | Unauthorised role cannot access operator/admin/inspector actions. |
| TC-06 | Passenger cannot see another passenger's bookings. |
| TC-07 | Booking snapshot survives train edit. |
| TC-08 | Fixed capacity cannot be changed by API/action. |
| TC-09 | Role change takes effect server-side without requiring re-login. |
| TC-10 | Inventory reconciliation reports `available + reserved + confirmed = 100`. |

### 10.3 Rules

| ID | Rule |
|---|---|
| TR-01 | Tests must be deterministic; no real external network in unit/integration tests. Mock providers. |
| TR-02 | Use factories/fixtures; no real PII. |
| TR-03 | Fix flakes; do not skip. |
| TR-04 | New behaviour or bug fix requires a test. |

## 11. Documentation rules

| ID | Rule |
|---|---|
| DOC-01 | Update docs in the same PR as code. |
| DOC-02 | `README.md`: setup, env vars, commands, architecture summary. |
| DOC-03 | `docs/adr/`: one ADR per significant architectural decision (format: context, decision, consequences). |
| DOC-04 | `docs/architecture/SYSTEM_ARCHITECTURE.md`: system overview and data flow; diagrams are inline Mermaid blocks, not separate image files. |
| DOC-05 | `docs/domain-glossary.md`: domain terms. |
| DOC-06 | `docs/runbook.md`: deploy, rollback, incident basics. |
| DOC-07 | `CHANGELOG.md`: user-visible changes. |
| DOC-08 | Do not document secrets or real credentials. |
| DOC-09 | `docs/requirements/deferred-scope.md`: explicitly deferred items and their MVP guards. |

## 12. Approval gates (must ask before acting)

Obtain explicit human approval before:

| ID | Action requiring approval |
|---|---|
| AP-01 | Installing or upgrading dependencies. |
| AP-02 | Applying database index/validator/schema changes (especially on shared/staging/production). |
| AP-03 | Destructive commands (`rm -rf`, force-push, DB reset/drop, history rewrite). |
| AP-04 | Major architectural changes (new service, auth model change, queue system, new deployment target). |
| AP-05 | Adding external services, paid APIs, or new infrastructure. |
| AP-06 | Changing CI/CD, secrets, DNS, or production config. |
| AP-07 | Committing or pushing on behalf of the user when policy is unclear. |

## 13. Agent operating rules

| ID | Rule |
|---|---|
| AO-01 | **Read before editing.** Understand existing code and docs first. |
| AO-02 | **No invented data.** Never fabricate schedules, fares, seat availability, payment confirmations, or operator actions. |
| AO-03 | **No fake confirmations.** Never claim a payment, booking, email, migration, test, or deployment succeeded unless it actually did. |
| AO-04 | **No secrets.** Never print, log, or commit secrets. |
| AO-05 | **Smallest safe change.** No unrelated refactors. |
| AO-06 | **Be explicit about uncertainty.** If blocked or ambiguous, state the assumption and ask. |
| AO-07 | **No destructive git actions** without approval. |
| AO-08 | **Do not bypass hooks** (`--no-verify`) unless explicitly requested. |
| AO-09 | **If the user asks to implement during planning mode,** stop and tell them to switch agents. |

## 14. Definition of done

A change is done when:

| ID | Criterion |
|---|---|
| DOD-01 | Requirements/acceptance criteria are met. |
| DOD-02 | Validation, authz, and error handling are in place. |
| DOD-03 | Tests cover the change and pass. |
| DOD-04 | No secrets, no debug junk, no unrelated files. |
| DOD-05 | Docs/ADR updated if behaviour or architecture changed. |
| DOD-06 | Index/validator/schema change reviewed and approved if the data model changed. |
| DOD-07 | Lint/typecheck/tests pass. |

## 15. Glossary

| Term | Meaning |
|---|---|
| PNR / Booking reference | Public identifier for a booking (e.g., `RX-...`) |
| Train run | A train on a specific service date/time; the unit that owns capacity |
| Checkout reservation | Internal seat reservation during payment with a configurable TTL; not a user-facing hold (ADR-0005) |
| Reserved | Seats held by a `PENDING_PAYMENT` booking and counted against availability |
| Confirmed | Booking paid and verified; tickets issued |
| Expired | Reservation ended without verified payment |
| Paid unfulfilled | Verified payment with no seat; manual resolution case with a 48-hour refund deadline; no auto refund (ADR-0006) |
| Refund / reversal | Manual; paid-unfulfilled cases promise a refund within 48 hours and are settled by an admin through the provider dashboard. No automatic money movement in MVP (ADR-0006) |
| Snapshot | Immutable copy of train/fare details stored on the booking |
| Poisha | Smallest BDT unit (1/100 of a taka); used for money storage |
| Operator | Staff role that manages trains/fares and views bookings |
| Inspector | Staff role that verifies bookings read-only |
| RBAC | Role-based access control |
| ADR | Architecture Decision Record |
