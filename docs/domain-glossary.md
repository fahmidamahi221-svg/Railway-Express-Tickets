# Domain Glossary — Railway Express Tickets

## 1. Purpose

This glossary defines the vocabulary used across the product, requirements, architecture, code, and tests. When a term conflicts with everyday usage, the definition here wins.

Positioning note: this is a demo/reference implementation. It is not affiliated with Bangladesh Railway, and synthetic schedules or fares are never presented as real operational data.

## 2. Actors and roles

| Term | Definition |
|---|---|
| Guest | An unauthenticated visitor. May search trains but cannot book. |
| Passenger | An authenticated user who can book for themselves or others and view their own booking history. |
| Operator | Staff role that manages trains and fares and has read-only access to bookings. Cannot change capacity or create manual bookings. |
| Admin | Full-access staff role: user/role management, audit log, manual payment cases, plus operator capabilities. |
| Inspector | Staff role that looks up a booking by reference, read-only, with the lookup audited. |
| RBAC | Role-based access control. Enforced server-side on every protected request; the UI never grants permission. |
| Principal | The authenticated identity (user id + role) resolved from the session for a request. |

## 3. Inventory and scheduling

| Term | Definition |
|---|---|
| Station | A named boarding or alighting point used in search. |
| Train | A service definition: code, name, origin, destination, departure/arrival times, fare. Capacity is fixed and not editable. |
| Train run | A train on a specific service date/time. The **unit that owns capacity**. One document per run. |
| Capacity | The fixed number of seats per train run. Always 100 in the MVP; never accepted from client input. |
| Availability | Seats that can still be reserved: `available = 100 - reserved - confirmed`. |
| `available` | Counter for seats that can still be reserved. |
| `reserved` | Counter for seats held by `PENDING_PAYMENT` bookings. |
| `confirmed` | Counter for seats on confirmed bookings. |
| Invariant | `available + reserved + confirmed = 100`, with no counter below zero. Checked by tests and reconciliation. |
| Fare | Price per seat for a train, entered by an operator. Never computed, guessed, or fabricated. |
| Snapshot | Immutable copy of train code/name/route/times/fare stored on a booking at confirmation, so later train edits do not rewrite issued tickets. |
| Soft deactivate | Hiding a train from new bookings without deleting its record. Trains are never hard-deleted. |
| Booking cutoff | No new booking is accepted after the train run's departure time. |

## 4. Booking and checkout

| Term | Definition |
|---|---|
| Booking | A passenger's purchase record: quantity, passenger names, total, status, reference, and snapshot. |
| Booking reference (PNR) | Public, non-sequential identifier for a booking (for example `RX-...`). Never a raw database id. |
| Quantity | Number of tickets in a booking, 1–100, one passenger name per ticket. |
| Passenger name | The traveller's name for one ticket. An account holder may book for other people. |
| Checkout reservation | Internal seat reservation created atomically with a `PENDING_PAYMENT` booking. Counts against availability. **Not** a user-facing hold. |
| Reservation TTL | Configurable lifetime of a checkout reservation, default 15 minutes (`CHECKOUT_RESERVATION_TTL`). |
| Lazy expiry | Releasing expired reservations when availability is read or inventory is mutated, instead of a scheduled sweep. |
| User-facing hold | A visible timed hold with a countdown. **Deferred** to a future iteration (`docs/requirements/deferred-scope.md`, FS-01). |
| Idempotency key | Client-supplied key that makes a mutating request safe to retry without creating a duplicate booking or charge. |
| Oversell | Selling more seats than capacity. Prevented by a single-document conditional atomic update. |
| Sold out | No seat can be reserved for a run. Returned as a conflict, not a server error. |

## 5. Booking lifecycle

| Term | Definition |
|---|---|
| `PENDING_PAYMENT` | Booking created and reservation active; awaiting verified payment. |
| `CONFIRMED` | Payment verified and seats secured. Terminal success state; tickets issued. |
| `FAILED` | Payment failed or was cancelled; reservation released. |
| `EXPIRED` | Reservation TTL lapsed without verified payment. |
| `PAID_UNFULFILLED` | Verified payment arrived but no seat could be secured. Creates a manual resolution case; no automatic refund. |
| Terminal state | A state with no further automatic transitions (`CONFIRMED`, `FAILED`, `EXPIRED` unless a late payment arrives, `PAID_UNFULFILLED` except by manual resolution). |
| Late payment | A verified payment that arrives after the reservation expired or the booking left `PENDING_PAYMENT`. |
| Re-reserve | An atomic attempt to reserve seats again for a late payment. Success confirms; failure yields `PAID_UNFULFILLED`. |

## 6. Payments and refunds

| Term | Definition |
|---|---|
| SSLCommerz | The payment gateway used for hosted checkout and server-to-server notification. |
| Hosted checkout | The gateway-owned payment page. The product never handles card data. |
| Payment | A record of one checkout attempt: amount, currency, provider transaction id, status. |
| `INITIATED` | Payment created at the gateway; outcome unknown. |
| `SUCCEEDED` | Payment verified server-side as successful. |
| `FAILED` | Payment failed or was cancelled at the gateway. |
| Provider transaction ID | The gateway's identifier for a payment. Unique; used for idempotent callback processing and reconciliation. |
| IPN / callback | Gateway-to-server notification of a payment result. Must be signature-verified; the browser redirect is never trusted. |
| Verified payment | A payment whose signature, amount, currency, and transaction id have been validated server-side. |
| Poisha | Smallest BDT unit (1/100 taka). All money is stored and computed as integer poisha. |
| BDT | Bangladeshi taka. Display currency. |
| Manual refund | A refund issued by an admin in the provider dashboard, then recorded against the resolution case. The system does not move money. |
| Refund promise | The passenger-facing commitment: a paid-but-unfulfilled booking is refunded within 48 hours. An operational SLA, not an automated feature. |
| `refundDueAt` | Deadline stored on a resolution case: `openedAt + 48 hours`. Drives admin alerts. |
| Resolution case | A tracked manual case for a paid-but-unfulfilled booking: reason, amount, status, deadline, refund reference. |
| Reversal / chargeback | Money movement initiated outside this system. Not implemented in the MVP. |

## 7. Identity and security

| Term | Definition |
|---|---|
| Better Auth | The authentication library running inside the API. Issues and validates sessions. |
| Session | Server-side record of a logged-in user, referenced by a secure cookie. |
| First-party cookie | A cookie scoped to one registrable domain. Required so `app.` and `api.` subdomains can share auth. Two `*.vercel.app` origins cannot. |
| CSRF | Cross-site request forgery. Mitigated by token or origin checks on cookie-based mutations. |
| CORS | Cross-origin resource sharing. Restricted to the client origin, with credentials and no wildcard. |
| Argon2id / scrypt | Memory-hard password hashing functions. One is required with documented parameters; plaintext is never stored. |
| Audit log | Append-only record of privileged actions: role changes, train/fare edits, manual cases, refund references, inspector lookups. |
| PII | Personally identifiable information. Collected minimally (name, email, passenger names); redacted from logs. |

## 8. Architecture and delivery

| Term | Definition |
|---|---|
| Client | The Next.js + shadcn/ui application in `apps/web`, deployed as one Vercel project. |
| API | The TypeScript HTTP application in `apps/api`, deployed as a second Vercel project. The only database writer. |
| Contract | A shared Zod schema and inferred DTO in `packages/contracts` that both apps use for requests and responses. |
| ADR | Architecture Decision Record in `docs/adr/`. One per significant decision. |
| Reconstitution / reconciliation | A read-only report comparing counters with reservations and bookings. Reports drift; never silently repairs it. |
| Sandbox | The gateway's test environment. The default for demos. |
| Deferred scope | Explicitly postponed work tracked in `docs/requirements/deferred-scope.md`. Not an accepted defect. |
| Synthetic data | Clearly labelled fake schedules/fares used only in local or demo environments. Never real operational data. |

## 9. Time and money conventions

| Term | Definition |
|---|---|
| UTC | Storage format for all timestamps. |
| Asia/Dhaka (UTC+06:00) | Display and date-filtering timezone. No DST assumptions. |
| Integer poisha | The only representation of money in code and storage. Floating point is forbidden. |
