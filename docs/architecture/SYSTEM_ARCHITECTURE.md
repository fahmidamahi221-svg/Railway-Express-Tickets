# System Architecture — Railway Express Tickets

## 1. Document control

| Field | Value |
|---|---|
| Version | 0.4 (Draft) |
| Date | 2026-12-05 |
| Status | Proposed — pending review; significant choices are recorded in `docs/adr/` |
| Revision | 0.4 replaces the modular-monolith/Postgres/Prisma/Auth.js design with a split Next.js client + TypeScript API, Better Auth, MongoDB, and the pay-before-confirm model. |
| Based on | `AGENTS.md`, PRD v0.2, SRS v0.2, ADR-0001..0007, product-discovery, research docs |
| Scope | Architecture only. No application code. |
| Position | Demo/reference implementation. No Bangladesh Railway integration, no unofficial resale. |

## 2. Purpose and constraints

This document defines the technical shape of the Railway Express Tickets MVP:

- a **Next.js client** with shadcn/ui on Vercel (ADR-0001, ADR-0004);
- a **TypeScript HTTP API** deployed separately as a second Vercel project, owning auth, RBAC, business rules, and all database writes (ADR-0007);
- **Better Auth** sessions with server-side RBAC (ADR-0003);
- **MongoDB Atlas** as the system of record (ADR-0002);
- **pay-before-confirm** checkout with an internal reservation and no user-facing hold (ADR-0005);
- **no automatic refunds**; paid-unfulfilled cases promise a manual refund within 48 hours (ADR-0006);
- the 10-minute hold is **formally deferred** (`docs/requirements/deferred-scope.md`, FS-01).

### 2.1 Inherited constraints

| ID | Constraint | Source |
|---|---|---|
| C1 | Next.js + React + TypeScript + shadcn/ui + Tailwind client; separate TypeScript API; MongoDB; Zod; Vitest; Playwright; pnpm | AGENTS §3 |
| C2 | Fixed capacity of 100 seats per train run; no classes, seat maps, or seat numbers | AGENTS §6 |
| C3 | Internal checkout reservation; no user-facing 10-minute hold | AGENTS §6, ADR-0005 |
| C4 | Money as integer poisha (BDT); no floating point | AGENTS §5 |
| C5 | UTC storage, Asia/Dhaka (UTC+06:00) display and date filtering | AGENTS §5 |
| C6 | Confirm only on verified server-side gateway result, never on browser redirect | AGENTS §6 |
| C7 | Idempotent payment callbacks and email sends | AGENTS §5 |
| C8 | RBAC enforced server-side on every mutation and protected read | AGENTS §9 |
| C9 | Index/validator/schema changes are approval-gated; no Prisma migration history | AGENTS §8, ADR-0002 |
| C10 | No secret committed; env validated in the API's `lib/env.ts` | AGENTS §9 |
| C11 | Client and API share one registrable domain so cookies are first-party | ADR-0001, ADR-0003 |

### 2.2 Non-goals

- Microservices beyond the client/API split; no message broker.
- Real BR inventory integration, scraping, or ticket resale.
- Cancellation, refunds, waitlists, seat selection, manual bookings.
- Automatic refund/reversal execution.
- Native mobile clients; the web app is responsive only.

## 3. Architectural style: two deployables

### 3.1 Decision

Two independently deployed applications in one pnpm workspace (ADR-0001):

```text
apps/web  →  packages/contracts
apps/api  →  packages/contracts
apps/api  →  MongoDB
```

| Layer | Owns | Must not |
|---|---|---|
| `apps/web` | Routing, rendering, shadcn UI, client-side form state, API calls | Contain business rules, hold credentials, or write to MongoDB |
| `apps/api` | HTTP routes, auth, RBAC, domain services, transactions, email | Import client code or return HTML |
| `packages/contracts` | Zod request/response schemas and inferred DTOs | Perform I/O or depend on either app |

The API is the **only writer** to MongoDB. The client never receives a database connection string.

### 3.2 Why a split deployment

| Reason | Detail |
|---|---|
| Product-owner requirement | The client and server must deploy separately. |
| Explicit trust boundary | Server-side RBAC and payment verification are enforced in one place. |
| Independent release cadence | UI changes do not redeploy the domain API. |
| Reusable API | A future mobile or partner client can consume the same endpoints. |
| Client simplicity | No database driver, no service secrets in the Vercel project. |

### 3.3 Costs accepted

| Cost | Mitigation |
|---|---|
| Cross-origin cookies | Custom `app.` + `api.` subdomains of one registrable domain; no `*.vercel.app` pair for cookie auth. |
| CORS and CSRF | Explicit allowlist, credentials only for the client origin, CSRF token on cookie-based mutations. |
| Contract drift | `packages/contracts` as the single source of truth; contract tests in CI. |
| Two pipelines | Separate CI jobs, environments, and rollback paths. |
| No Server Actions for mutations | Typed fetch client with shared schemas and a common error envelope. |

## 4. System context and container view

### 4.1 System context

```mermaid
flowchart LR
    Passenger([Passenger]) --> Web
    Operator([Operator]) --> Web
    Admin([Admin]) --> Web
    Inspector([Inspector]) --> Web

    Web["Next.js client<br/>app.example.com on Vercel"] -->|"HTTPS JSON /v1<br/>first-party cookies"| API["TypeScript API<br/>api.example.com"]
    API --> DB[("MongoDB Atlas<br/>replica set")]
    API -->|"Hosted checkout<br/>+ signature validation / IPN"| SSL["SSLCommerz"]
    API -->|"Transactional email"| Resend["Resend"]
    API -.->|"structured logs / metrics"| Obs["Observability<br/>host logs + alerts"]

    classDef person fill:#eef6ff,stroke:#4a7dbd,stroke-width:1px;
    classDef sys fill:#f6f8fa,stroke:#6e7781,stroke-width:1px;
    class Passenger,Operator,Admin,Inspector person;
    class Web,API,DB,SSL,Resend,Obs sys;
```

| Actor / system | Responsibility | Trust boundary |
|---|---|---|
| Browser | Renders UI; never trusted for amounts, roles, or state | Untrusted |
| Next.js client (Vercel) | Rendering, forms, API calls; holds no database credentials | Untrusted runtime, trusted code |
| TypeScript API | Auth, validation, RBAC, transactions, provider calls | Trusted server |
| MongoDB Atlas | System of record: users, trains, runs, bookings, payments, audit | Trusted, private network |
| SSLCommerz | Hosted payment page + gateway validation/IPN | External, verified per callback |
| Resend | Transactional email delivery | External, best-effort |
| Observability | Logs, metrics, alerts | Trusted, redacted |

### 4.2 C4-style container view

```mermaid
flowchart TB
    subgraph People["People"]
        direction LR
        P(["Passenger"])
        O(["Operator / Admin"])
        I(["Inspector"])
    end

    subgraph Client["Client deployment - Vercel"]
        WEB["Next.js App Router<br/>Server Components + client forms<br/>shadcn/ui + Tailwind"]
    end

    subgraph Server["API deployment - Vercel project 2"]
        ROUTES["HTTP routes /v1<br/>Zod validation + typed errors"]
        ID["Identity<br/>Better Auth + RBAC"]
        SCH["Schedules<br/>trains, runs, fares"]
        BOOK["Booking<br/>reservation + confirmation"]
        PAY["Payments<br/>SSLCommerz adapter"]
        NOTIF["Notifications<br/>email adapter"]
        ADMIN["Admin<br/>roles, audit, manual cases"]
    end

    subgraph Data["Data"]
        DB[("MongoDB Atlas<br/>replica set")]
    end

    subgraph External["External systems"]
        direction LR
        SSL["SSLCommerz<br/>hosted checkout"]
        MAIL["Resend<br/>email"]
    end

    P -->|"HTTPS"| WEB
    O -->|"HTTPS"| WEB
    I -->|"HTTPS"| WEB

    WEB -->|"JSON + cookies"| ROUTES
    ROUTES --> ID
    ROUTES --> SCH
    ROUTES --> BOOK
    ROUTES --> PAY
    ROUTES --> NOTIF
    ROUTES --> ADMIN

    ID -->|"read/write"| DB
    SCH -->|"read/write"| DB
    BOOK -->|"read/write"| DB
    PAY -->|"read/write"| DB
    NOTIF -->|"read/write"| DB
    ADMIN -->|"read/write"| DB

    BOOK -->|"atomic reserve / confirm"| SCH
    PAY -->|"verified confirmation"| BOOK
    NOTIF -->|"booking lookup"| BOOK

    PAY -->|"create hosted checkout"| SSL
    SSL -.->|"IPN / callback"| ROUTES
    NOTIF -->|"confirmation email"| MAIL

    classDef person fill:#eef6ff,stroke:#4a7dbd,stroke-width:2px,color:#0b2a4a;
    classDef container fill:#ffffff,stroke:#1f6feb,stroke-width:2px,color:#0b2a4a;
    classDef module fill:#f1f8ff,stroke:#4a7dbd,stroke-width:1px,color:#0b2a4a;
    classDef database fill:#f3f0ff,stroke:#6639ba,stroke-width:2px,color:#0b2a4a;
    classDef external fill:#fff8e6,stroke:#bf8700,stroke-width:2px,color:#3d2b00;
    class P,O,I person;
    class WEB container;
    class ROUTES,ID,SCH,BOOK,PAY,NOTIF,ADMIN module;
    class DB database;
    class SSL,MAIL external;
```

| Container / component | Responsibility | Approved technology |
|---|---|---|
| People | Passenger searches, books, pays; staff manage and verify | Responsive web UI |
| Client container | Rendering, forms, API calls, i18n | Next.js App Router, React, shadcn/ui, Tailwind |
| HTTP routes | Parse/validate, authorize, delegate, serialize | TypeScript API, Zod contracts |
| Identity | Registration, login, sessions, roles, RBAC guard | Better Auth, MongoDB sessions |
| Schedules | Trains, runs, fares, availability reads | API services, MongoDB |
| Booking | Internal reservation, confirmation, snapshots, history | API services, Mongo transactions |
| Payments | Hosted checkout, callback verification, idempotency | `PaymentProvider` interface + SSLCommerz adapter |
| Notifications | Confirmation and resend delivery | Resend behind an adapter |
| Admin | Role management, audit, manual payment cases | API services |
| MongoDB Atlas | System of record | MongoDB replica set |
| SSLCommerz | Hosted checkout and server-to-server IPN | External gateway |
| Resend | Email delivery | External provider |

## 5. Modules and responsibilities

### 5.1 API feature modules

| Module | Owns | Public surface |
|---|---|---|
| `identity` | Users, credentials, sessions, roles, audit of role changes | `authRoutes`, `requireRole`, `currentUser` |
| `schedules` | Stations, trains, train runs, fares, availability reads | `searchRuns`, `getRun`, `createTrain`, `updateTrain` |
| `booking` | Reservations, bookings, references, snapshots, history | `reserveAndCreateBooking`, `confirmBooking`, `releaseReservation`, `listBookings` |
| `payments` | Payment records, checkout sessions, callback verification, idempotency | `PaymentProvider`, `initiatePayment`, `handleCallback` |
| `notifications` | Email log, templates, retries | `sendConfirmation`, `resendConfirmation` |
| `admin` | User/role administration, audit queries, manual resolution cases | `changeRole`, `listAudit`, `openCase`, `closeCase` |

### 5.2 Client features

| Feature | Owns |
|---|---|
| `search` | Public search form and results |
| `auth` | Login/register forms, session display |
| `booking` | Train selection, passenger names, checkout handoff |
| `history` | Passenger booking list and detail |
| `ops` | Operator train management, read-only booking view |
| `admin` | Role management, audit view, manual case view |
| `inspector` | Reference lookup |

`apps/web/components/ui` holds shadcn primitives and stays domain-free.

### 5.3 Cross-module contract rules

- A feature imports another feature only through its public module entry point.
- `booking` may call `schedules` to reserve seats; `payments` may call `booking` to confirm; `notifications` may read a confirmed booking. No cycles.
- All cross-boundary data uses `packages/contracts` schemas.
- The client never imports from `apps/api`.

## 6. Client/API boundaries

### 6.1 Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant W as Next.js client
    participant A as TypeScript API
    participant Auth as Better Auth
    participant D as MongoDB

    B->>W: Request page or submit form
    W->>A: /v1 request with cookies (and CSRF token on mutations)
    A->>Auth: Resolve session
    Auth->>D: Read session + user
    D-->>Auth: Session and role
    Auth-->>A: Authenticated principal
    A->>A: Zod validate + requireRole
    A->>D: Domain query or transaction
    D-->>A: Result
    A-->>W: JSON success or typed error envelope
    W-->>B: Rendered UI or updated state
```

### 6.2 Contract and error envelope

| Concern | Rule |
|---|---|
| Versioning | All routes live under `/v1`. Breaking changes require `/v2` or an additive migration. |
| Schemas | Request and response shapes come from `packages/contracts` (Zod). |
| Errors | `{ error: { code, message, details? } }`; no stack traces, Mongo errors, or secrets. |
| Status codes | `400` validation, `401` unauthenticated, `403` forbidden, `404` not found, `409` conflict/sold out, `429` rate limited, `500` internal. |
| Idempotency | Mutating requests accept an `Idempotency-Key`; payment and booking creation require one. |
| CORS | Allow only the client origin; `Access-Control-Allow-Credentials: true`; never `*`. |
| CSRF | Cookie-based mutations require a CSRF token or an equivalent SameSite + origin check. |

### 6.3 Server rendering

Server Components may fetch read-only data from the API on the server. Private data must forward the user's session cookie explicitly and must not be cached across users. Mutations are client-side calls to the API.

## 7. Authentication and authorization

### 7.1 Authentication

| Aspect | Decision |
|---|---|
| Provider | Better Auth, running inside `apps/api` (ADR-0003). |
| Credentials | Email + password; no verification gate in MVP. |
| Password hashing | Argon2id preferred; otherwise tuned scrypt with documented parameters meeting the memory-hard requirement. |
| Sessions | Database-backed in MongoDB; `Secure`, `HttpOnly`, `SameSite=Lax`; rotated on login and privilege change. |
| Domain | `app.example.com` and `api.example.com` so cookies are first-party. |
| Rate limits | Signup, login, password attempts, and session-sensitive endpoints. |
| Revocation | Session delete on logout; role change invalidates or re-checks authorization on the next request. |

### 7.2 Authorization matrix

| Capability | Guest | Passenger | Operator | Inspector | Admin |
|---|---|---|---|---|---|
| Search trains | Yes | Yes | Yes | Yes | Yes |
| Create booking / pay | No | Yes (own) | Yes (own) | Yes (own) | Yes (own) |
| View own bookings | No | Yes | Yes | Yes | Yes |
| View all bookings | No | No | Read-only | No | Yes |
| Create/edit/deactivate train | No | No | Yes | No | Yes |
| Change capacity | No | No | No | No | No |
| Lookup booking by reference | No | No | No | Yes (audited) | Yes |
| Manage users/roles | No | No | No | No | Yes |
| View audit log | No | No | No | No | Yes |
| Review manual payment cases | No | No | No | No | Yes |

### 7.3 Authorization rules

- Every protected route calls `requireRole(...)` in the API; UI hiding is not authorization.
- Roles come from the database on each request, not from a client header or token claim.
- Operators and admins can read bookings but cannot create manual bookings.
- Capacity is not writable by any role; it is a constant in the domain model.
- Inspector lookups are audited with actor, reference, and timestamp.

## 8. Booking and inventory workflow

### 8.1 Inventory model

Availability lives in one document per **train run**:

```json
{
  "_id": "run_...",
  "trainId": "train_...",
  "departureAt": "2026-12-10T04:30:00.000Z",
  "arrivalAt": "2026-12-10T09:00:00.000Z",
  "farePaisa": 120000,
  "capacity": 100,
  "available": 100,
  "reserved": 0,
  "confirmed": 0,
  "isActive": true
}
```

Invariant: `available + reserved + confirmed = capacity` (always 100).

| Counter | Meaning |
|---|---|
| `available` | Seats that can still be reserved |
| `reserved` | Seats held by `PENDING_PAYMENT` bookings |
| `confirmed` | Seats on confirmed bookings |

### 8.2 Reservation and booking creation

```mermaid
sequenceDiagram
    autonumber
    participant U as Passenger
    participant W as Web client
    participant A as API
    participant D as MongoDB

    U->>W: Select train, quantity, passenger names
    W->>A: POST /v1/bookings + Idempotency-Key
    A->>A: Validate session, Zod input, departure cutoff
    A->>D: Start transaction
    A->>D: findOneAndUpdate(run, available >= q, inc available -q, reserved +q)
    alt seats available
        D-->>A: Updated counters
        A->>D: Insert booking PENDING_PAYMENT + reservation ACTIVE
        A->>D: Commit transaction
        A-->>W: bookingId + reference + checkout URL
        W-->>U: Redirect to SSLCommerz hosted checkout
    else sold out
        D-->>A: null
        A->>D: Abort transaction
        A-->>W: 409 SOLD_OUT
        W-->>U: Show sold-out message
    end
```

The conditional update is the only place that decrements `available`. There is no read-then-write availability check in application code.

### 8.3 Invariants

| ID | Invariant |
|---|---|
| INV-01 | `available >= 0` and `reserved >= 0` and `confirmed >= 0`. |
| INV-02 | `available + reserved + confirmed = 100`. |
| INV-03 | A booking has at most one active reservation. |
| INV-04 | A reservation is consumed at most once. |
| INV-05 | Confirmation requires a verified payment record. |
| INV-06 | A confirmed booking's snapshot never changes. |
| INV-07 | Capacity is never accepted from client input. |

### 8.4 Concurrency strategy

- Single-document conditional update with `available >= quantity`.
- Multi-document transaction for `reservation + booking` creation and for `reservation + booking + payment` confirmation.
- Retry on `TransientTransactionError` and `UnknownTransactionCommitResult` with bounded attempts.
- Idempotency key on booking creation and on provider transaction ID for callbacks.
- No distributed lock and no Redis dependency for the MVP.

### 8.5 Lazy reservation expiry

There is no cron sweep in this iteration (ADR-0005).

1. A reservation stores `expiresAt = createdAt + CHECKOUT_RESERVATION_TTL` (default 15 minutes).
2. Availability reads and inventory mutations first release reservations where `status = ACTIVE` and `expiresAt <= now`.
3. Release is a guarded update: only an `ACTIVE` reservation can move to `EXPIRED`, and the matching `$inc: { reserved: -q, available: +q }` runs once.
4. If the API crashes between the reservation update and the booking insert, the transaction rolls back; if a partial state is ever detected, reconciliation flags it rather than silently fixing it.

## 9. Payment and notification workflow

### 9.1 End-to-end

```mermaid
sequenceDiagram
    autonumber
    participant U as Passenger
    participant W as Web client
    participant A as API
    participant D as MongoDB
    participant G as SSLCommerz
    participant M as Email provider

    U->>W: Continue to payment
    W->>A: POST /v1/payments/initiate
    A->>D: Read booking + reservation, verify amount
    A->>G: Create hosted checkout session
    G-->>A: Session id + redirect URL
    A->>D: Insert payment INITIATED
    A-->>W: Redirect URL
    W-->>U: SSLCommerz hosted page

    G-->>A: IPN / callback
    A->>A: Validate signature, amount, currency, transaction id
    alt invalid payload
        A-->>G: 400 reject
    else verified
        A->>D: Find payment by providerTxnId
        alt already processed
            A-->>G: 200 idempotent no-op
        else new result
            A->>D: Transaction: reservation ACTIVE -> CONSUMED, booking -> CONFIRMED, payment -> SUCCEEDED
            alt confirmed
                A->>D: Insert email log QUEUED
                A->>M: Send confirmation email
                A-->>G: 200
            else no seat at confirmation
                A->>D: Booking PAID_UNFULFILLED + case OPEN, refundDueAt = now + 48h
                A-->>G: 200
            end
        end
    end

    U->>W: Return from gateway
    W->>A: GET /v1/bookings/{id}
    A-->>W: Status from database (redirect alone never confirms)
```

### 9.2 Gateway adapter

`PaymentProvider` isolates the gateway:

| Method | Purpose |
|---|---|
| `createCheckout(input)` | Create a hosted session; return provider session id and redirect URL. |
| `verifyCallback(payload)` | Validate signature and return a normalized result. |
| `getTransaction(providerTxnId)` | Optional reconciliation lookup. |

The MVP adapter implements SSLCommerz. There is **no** `refund` method in the MVP interface (ADR-0006).

### 9.3 Rules

- The server computes `amount = farePaisa * quantity`; client amounts are ignored.
- Confirmation happens only in the callback path after server-side verification.
- The browser redirect is a UI hint, not a confirmation.
- Callbacks are idempotent by `providerTxnId`; a duplicate returns `200` and does nothing.
- Email is attempted after confirmation commits; email failure never rolls back a booking.
- No refund or reversal call is made in the MVP.

### 9.4 Failure scenarios

| Scenario | Behaviour |
|---|---|
| Payment fails or is cancelled | Payment `FAILED`; booking `FAILED`; reservation released. |
| Callback never arrives | Booking stays `PENDING_PAYMENT` until TTL; reservation expires lazily. |
| Callback is invalid or forged | Rejected `400`; no state change; logged and alerted. |
| Duplicate callback | Idempotent `200`; no double confirm and no second email. |
| Callback arrives before redirect | Confirmation proceeds normally; the redirect page reads the DB. |
| Reservation expired, payment succeeds, seats remain | Atomic re-reserve succeeds; booking `CONFIRMED`. |
| Reservation expired, payment succeeds, no seats | Booking `PAID_UNFULFILLED`; passenger sees "Ticket is not available anymore. Your payment will be refunded within 48 hours."; manual case with `refundDueAt`; no automatic refund. |
| Email provider outage | Email log `FAILED`; retried; booking remains confirmed. |
| Transaction transient error | Bounded retry; if exhausted, return a safe error and let the callback retry. |

### 9.5 Idempotency and ordering

| Operation | Key | Effect of replay |
|---|---|---|
| Booking creation | `Idempotency-Key` + user id | Returns the existing booking, no second reservation. |
| Callback processing | `providerTxnId` | No-op after the first terminal result. |
| Reservation release | reservation id + status guard | Releases once. |
| Email send | booking id + template + attempt | One logical email per booking; resend is explicit. |
| Manual refund recording | resolution case id | Refund reference stored once and audited; no provider refund call. |

## 10. State machines

### 10.1 Booking

```mermaid
stateDiagram-v2
    state "PENDING_PAYMENT" as BPending
    state "CONFIRMED" as BConfirmed
    state "FAILED" as BFailed
    state "EXPIRED" as BExpired
    state "PAID_UNFULFILLED" as BPaidUnfulfilled

    [*] --> BPending: checkout + reservation
    BPending --> BConfirmed: verified payment
    BPending --> BFailed: gateway failure / cancel
    BPending --> BExpired: reservation TTL
    BPending --> BPaidUnfulfilled: paid, re-reserve failed
    BExpired --> BPaidUnfulfilled: late paid, re-reserve failed
    BExpired --> BConfirmed: late paid, re-reserve succeeds
    BPaidUnfulfilled --> BConfirmed: manual resolution (future)
    BConfirmed --> [*]
    BFailed --> [*]
    BExpired --> [*]
```

### 10.2 Payment and reservation

```mermaid
stateDiagram-v2
    state "Payment INITIATED" as PInit
    state "Payment SUCCEEDED" as POk
    state "Payment FAILED" as PFail
    state "Reservation ACTIVE" as RActive
    state "Reservation CONSUMED" as RConsumed
    state "Reservation EXPIRED" as RExpired
    state "Reservation RELEASED" as RReleased

    [*] --> PInit: checkout
    PInit --> POk: verified
    PInit --> PFail: failed / cancelled
    POk --> [*]
    PFail --> [*]

    [*] --> RActive: booking created
    RActive --> RConsumed: payment confirmed
    RActive --> RExpired: TTL lapsed
    RActive --> RReleased: booking failed
    RConsumed --> [*]
    RExpired --> [*]
    RReleased --> [*]
```

### 10.3 Email

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> SENT: provider accepts
    QUEUED --> FAILED: delivery error
    FAILED --> QUEUED: retry
    SENT --> [*]
    FAILED --> [*]
```

## 11. External integrations

| Integration | Purpose | Adapter | Failure handling |
|---|---|---|---|
| SSLCommerz | Hosted checkout, IPN | `PaymentProvider` | Verify, reject invalid, idempotent, retry-safe |
| Resend | Confirmation and resend email | `EmailProvider` | Log, retry, never block confirmation |
| MongoDB Atlas | System of record | `server/db` | Bounded retries, connection caching, reconciliation |
| Observability | Logs and alerts | Structured logger | Redact PII and secrets |

## 12. Error handling and monitoring

### 12.1 Error taxonomy

| Code | Meaning | Typical HTTP |
|---|---|---|
| `VALIDATION_ERROR` | Input failed Zod validation | 400 |
| `UNAUTHENTICATED` | No valid session | 401 |
| `FORBIDDEN` | Role lacks permission | 403 |
| `NOT_FOUND` | Entity missing or not visible | 404 |
| `SOLD_OUT` | Not enough seats | 409 |
| `CONFLICT` | State transition not allowed | 409 |
| `PAYMENT_INVALID` | Callback failed verification | 400 |
| `RATE_LIMITED` | Too many attempts | 429 |
| `INTERNAL` | Unexpected server error | 500 |

Rules: never leak Mongo errors or stack traces; log a correlation id; return the same envelope shape from every route.

### 12.2 Signals to monitor

| Signal | Why |
|---|---|
| `PAID_UNFULFILLED` count | Any occurrence is a customer-impacting defect in the sandbox. |
| Cases past `refundDueAt` | A broken 48-hour refund promise is an operational incident. |
| Inventory reconciliation drift | `available + reserved + confirmed != 100`. |
| Sold-out rate by run | Capacity and demand signal. |
| Callback latency and error rate | Gateway or transaction health. |
| Transaction retry rate | Atlas contention or hot documents. |
| Auth failure and rate-limit rate | Abuse or broken cookies. |
| Email failure and retry backlog | Notification health. |
| API p95 by route | Performance regressions. |

### 12.3 Reconciliation

A read-only report compares counters with reservations/bookings and flags mismatches. It **reports, never silently repairs**. Repairs require an approval-gated operational script and an audit entry.

## 13. Scalability strategy

| Concern | Approach |
|---|---|
| Fixed inventory | 100 seats per run bounds contention; no sharding needed for the MVP. |
| Hot document | One counter document per run; conditional updates are short and indexed by `_id`. |
| Stateless API | Any instance can serve any request; sessions live in MongoDB. |
| Connections | One cached Mongo client per instance; Atlas connection limits sized to instance count. |
| Reads | Availability reads are indexed and projected; search filters by origin, destination, date. |
| Writes | Only the API writes; client traffic cannot bypass validation. |
| Cron | Not required; expiry is lazy. A future sweeper must respect the host's minimum interval. |
| Load target | 1,000 concurrent users for the MVP; document the path beyond that without changing the domain model. |

## 14. Deployment topology

```mermaid
flowchart TB
    U["Passengers / staff"] --> CDN["Vercel edge / CDN"]
    CDN --> WEB
    subgraph Vercel["Vercel - two separate projects"]
        direction TB
        WEB["apps/web<br/>Next.js + shadcn/ui"]
        API["apps/api<br/>TypeScript HTTP API"]
    end
    WEB -->|"HTTPS /v1<br/>first-party cookie"| API
    API -->|"TLS, same region"| DB[("MongoDB Atlas<br/>replica set")]
    API -->|"hosted checkout"| SSL["SSLCommerz"]
    SSL -.->|"IPN"| API
    API -->|"email"| MAIL["Resend"]
    API -.->|"logs / metrics"| OBS["Observability"]

    classDef client fill:#eef6ff,stroke:#4a7dbd,stroke-width:1px;
    classDef server fill:#f1f8ff,stroke:#4a7dbd,stroke-width:1px;
    classDef data fill:#f3f0ff,stroke:#6639ba,stroke-width:1px;
    classDef ext fill:#fff8e6,stroke:#bf8700,stroke-width:1px;
    class WEB,CDN client;
    class API server;
    class DB data;
    class SSL,MAIL,OBS ext;
```

| Environment | Client | API | Database |
|---|---|---|---|
| Local | `pnpm dev:web` | `pnpm dev:api` | Local MongoDB or Atlas dev cluster |
| Preview | Vercel preview project 1 | Vercel preview project 2 | Separate dev database |
| Production | Vercel project 1 | Vercel project 2 | Atlas production cluster |

Deployment rules:

- Client and API have separate environment variables; neither shares secrets.
- `API_ORIGIN` is configured on the client; `WEB_ORIGIN` is configured on the API for CORS.
- `/health` on the API checks process and database connectivity without leaking details.
- Rollback is per deployment: redeploy the previous client or API build; database changes are backward-compatible.
- Custom domains: `app.example.com` and `api.example.com`, both first-party.

## 15. Security

| Area | Control |
|---|---|
| Transport | HTTPS only; HSTS; secure cookies. |
| Sessions | `HttpOnly`, `Secure`, `SameSite`; rotation on login and privilege change. |
| CSRF | Token or origin check on cookie-based mutations. |
| CORS | Explicit client origin only; credentials allowed, wildcard forbidden. |
| AuthZ | Server-side `requireRole` on every protected route; no client role trust. |
| Passwords | Memory-hard KDF with documented parameters; rate-limited login. |
| Webhooks | Signature verification, amount/currency check, idempotency. |
| Input | Zod at every boundary; typed Mongo queries; no string-built queries. |
| PII | Minimal collection; redacted logs; no NID. |
| Headers | CSP, frame protection, referrer policy, `X-Content-Type-Options`. |
| Audit | Role changes, train/fare changes, manual cases and refund references, inspector lookups. |
| Refunds | Manual only; no provider refund API; `refundDueAt` and the refund reference are audited. |
| Secrets | Env-only; `.env*` gitignored except `.env.example`; never logged. |

## 16. Testing strategy

| Layer | Scope |
|---|---|
| Unit | Money, datetime, availability arithmetic, state transitions, reference generation, Zod schemas. |
| Integration | Reservation/confirmation transaction, lazy expiry, duplicate callbacks, `PAID_UNFULFILLED`, RBAC, auth session crossover. |
| Concurrency | 200 parallel reservations for 100 seats: exactly 100 succeed, never negative availability. |
| Contract | Client and API agree on `packages/contracts`; error envelope shape. |
| E2E | Search, register/login, book/pay sandbox, confirmation, history, operator CRUD, admin role change, inspector lookup. |
| Reconciliation | Seeded data reports zero drift; a deliberately corrupted counter is detected, not silently fixed. |

## 17. Decisions

| ID | Decision | ADR |
|---|---|---|
| D-01 | Split client/server deployments | ADR-0001 |
| D-02 | MongoDB system of record and atomic inventory | ADR-0002 |
| D-03 | Better Auth with server-side RBAC | ADR-0003 |
| D-04 | shadcn/ui | ADR-0004 |
| D-05 | Pay-before-confirm, internal reservation, no user-facing hold | ADR-0005 |
| D-06 | No automatic refunds | ADR-0006 |
| D-07 | Both client and API on Vercel as separate projects | ADR-0007 |

## 18. Diagram index

| ID | Diagram | Type | Section |
|---|---|---|---|
| D1 | System context | `flowchart LR` | §4.1 |
| D2 | C4-style container view | `flowchart TB` | §4.2 |
| D3 | Request and authorization flow | `sequenceDiagram` | §6.1 |
| D4 | Reservation and booking creation | `sequenceDiagram` | §8.2 |
| D5 | Payment and notification | `sequenceDiagram` | §9.1 |
| D6 | Booking state machine | `stateDiagram-v2` | §10.1 |
| D7 | Payment and reservation state machines | `stateDiagram-v2` | §10.2 |
| D8 | Email state machine | `stateDiagram-v2` | §10.3 |
| D9 | Deployment topology | `flowchart TB` | §14 |

Every diagram is editable Mermaid source inside a fenced `mermaid` block. No image files, screenshots, base64 data, or external diagram URLs are embedded in this document.
